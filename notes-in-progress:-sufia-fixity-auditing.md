It took me a while to figure out that existing sufia had existing tools for fixity auditing (thanks Hydra slack), and to figure out how they worked. While normally I live with using hydra components without fully understanding them, fixity checking seems like something we want to fully understand what it's doing for confidence. 

Hydra component write-ups seem to be very sensitive. This was investigated under Sufia 7.3.0, CurationConcerns 1.7.7, ActiveFedora 11.1.6. I _believe_ it has not changed substantially in hyrax as of this date, except for class name changes, but am not totally sure. 

There is an existing service to fixity audit a single FileSet, in [CurationConcerns at FileSetAuditService](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/services/curation_concerns/file_set_audit_service.rb).

    CurationConcerns::FileSetAuditService.new(fs).audit

So you might run that on every fileset to do a bulk audit, like `FileSet.find_each { |fs| CurationConcerns::FileSetAuditService.new(f).audit }` — which is just what ([in Sufia](https://github.com/projecthydra/sufia/blob/8bb451451a492e443687f8c5aff4882cac56a131/app/services/sufia/repository_audit_service.rb) rather than CC) `Sufia::RepositoryAuditService` does, nothing more nothing less. 

`CurationConcerns::FileSetAuditService` actually uses several other objects to do the actual work, but the final outcome will be:

* an ActiveRecord ChecksumAuditLog row created -- I believe one for every _file_ checked, in cases where a fileset has multiple files. It seems to have a `pass` (integer column) of `1` if the object had a good checksum, or a `0` if not. 
    * It cleans up after itself in that table, not leaving infinitely growing historical ChecksumAuditLog rows there; generally I think only the most recent two are kept, although may be more if there are failures. [AuditJob calls](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/jobs/audit_job.rb#L34) [ChecksumAuditJob.prune_history](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/models/checksum_audit_log.rb#L10)
    * While the ChecksumAuditLog record has columns for `expected_result` and `actual_result`, nothing in sufia/CC stack fills these out, all you get is the `pass` value, a `file_set_id`, a `file_id`, and `version` string. 
       * I at present do not understand how the `version` string is used -- does the `file_id` not fully identify an asset, multi-versioned assets share the same `file_id` maybe?  The `version` string looks like `http://127.0.0.1:8080/rest/dev/37/72/0c/72/37720c723/files/214f68af-e5ed-41bd-9898-b8923fd6d018/fcr:versions/version1`. Not completely sure how to go from this info to the actual asset that is not matching it's checksum. 
* On cases of _failure_, it sends an internal app message to the person listed as the _depositor_ of the fileset -- assuming the fixed email address of the depositor still matches the email address of Sufia account. This is set up by [Sufia registering a CurationConcerns callback](https://github.com/projecthydra/sufia/blob/8bb451451a492e443687f8c5aff4882cac56a131/config/initializers/curation_concern_events.rb#L26-L28) to run the [Sufia::AuditFailureService](https://github.com/projecthydra/sufia/blob/8bb451451a492e443687f8c5aff4882cac56a131/app/services/sufia/audit_failure_service.rb); that callback is triggered by the [CurationConcerns::AuditJob](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/jobs/audit_job.rb#L14-L18) (AuditJob gets run by the FileSetAuditService). 
   * The internal message does includes the FileSet title and `file_set.original_file.uri.to_s`. If the file set had multiple versions, which one (or how to get to it in UI) that failed the checksum is not included. 
   * This probably isn't the failure callback we'd want (not clear who would want this, honestly, the original depositor does not seem the right person to get a notification for a fixity failure, which is an infrastructure problem), but the architecture makes it easy to register your own `after_audit_failure`. Perhaps to send an email, or register an error with an error service like Bugsnag or Honeybadger. 
   * The callback is using [CurationConcerns::Callback::Registry](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/lib/curation_concerns/callbacks/registry.rb) which only supports one callback per event, so `set`ing another one will replace the one by default set by Sufia. Which is fine. 

*I did intentionally corrupt a file* on my dev copy, and then verify it was caught and these things happened. 

While all the ChecksumAuditLog objects are created, there is no built-in UI for viewing them at all. They're just there as a sort of record that can be manually accessed by a developer or whatever.

## So what's going on

Some notes on implementation, what classes are involved and what they are doing, including how fixity is actually being checked. 

The CurationConcerns::FileSetAuditService actually [calls out](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/services/curation_concerns/file_set_audit_service.rb#L91) to [CurationConcerns::AuditJob](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/jobs/audit_job.rb) to do the bulk of it's work. 
   * It insists on calling AuditJob as `perform_later`, there is no way to configure it to run synchronously. 
      * When I ran an audit of every file on staging (with a hand-edit to do them synchronously so I could time it more easily and clearly), it took about 3.8 hours to check 8077 FileSets on staging. 
      * This means a bulk audit, using Resque bg jobs to do it -- could clog up the resque job queue for up to 3.8 hours, making other jobs (like derivatives creation) take a long time to complete, perhaps at the end of the queue 3.8 hours later. Perhaps less if we have more than 1 worker in our resque job pool, but clogging up the job queue for a bulk fixity audit seems problematic. 
      * It's unclear to me the logic of what things are separated between FileSetAuditService and AuditJob, I would architect this somewhat differently with a single service object that can easily be run synchronously or as a bg job. 

The CurationConcerns::AuditJob actually calls out to 
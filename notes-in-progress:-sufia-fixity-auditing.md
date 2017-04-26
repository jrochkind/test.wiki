It took me a while to figure out that existing sufia had existing tools for fixity auditing (thanks Hydra slack), and to figure out how they worked. While normally I live with using hydra components without fully understanding them, fixity checking seems like something we want to fully understand what it's doing for confidence. 

Hydra component write-ups seem to be very sensitive. This was investigated under Sufia 7.3.0, CurationConcerns 1.7.7, ActiveFedora 11.1.6. I _believe_ it has not changed substantially in hyrax as of this date, except for class name changes (including generally using 'fixity' instead of 'audit' in class names), but am not totally sure. 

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

**I did intentionally corrupt a file** on my dev copy, and then verify it was caught and these things happened. 

While all the ChecksumAuditLog objects are created, there is no built-in UI for viewing them at all. They're just there as a sort of record that can be manually accessed by a developer or whatever.

## So what's going on

Some notes on implementation, what classes are involved and what they are doing, including how fixity is actually being checked. 

The CurationConcerns::FileSetAuditService actually [calls out](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/services/curation_concerns/file_set_audit_service.rb#L91) to [CurationConcerns::AuditJob](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/jobs/audit_job.rb) to do the bulk of it's work. 
   * It insists on calling AuditJob as `perform_later`, there is no way to configure it to run synchronously. 
      * When I ran an audit of every file on staging (with a hand-edit to do them synchronously so I could time it more easily and clearly), it took about 3.8 hours to check 8077 FileSets on staging. 
      * This means a bulk audit, using Resque bg jobs to do it -- could clog up the resque job queue for up to 3.8 hours, making other jobs (like derivatives creation) take a long time to complete, perhaps at the end of the queue 3.8 hours later. Perhaps less if we have more than 1 worker in our resque job pool, but clogging up the job queue for a bulk fixity audit seems problematic. 
      * It's unclear to me the logic of what things are separated between FileSetAuditService and AuditJob, I would architect this somewhat differently with a single service object that can easily be run synchronously or as a bg job. 

The CurationConcerns::AuditJob actually calls out to [ActiveFedora::FixityService](https://github.com/jrochkind/active_fedora/blob/fae7df019337506b53fc721b22414fdc45830f9b/lib/active_fedora/fixity_service.rb) to actually do the fixity check. 
  * How is the fixity check done?
    * ActiveFedora::FixityService simply asks Hydra for a fixity check on a URL (for an individual File, I think). The asset is _not_ downloaded or examined by Hydra stack code, a simple HTTP request "do a fixity check on this file and tell me the result" is sent to Hydra. 
    * This means we are trusting that A) even if the asset has been corrupted, Fedora's stored checksum for the asset is still okay, and B) that the Fedora fixity service actually works.  I guess these are safe assumptions for a reliable fixity service? 
    * It looks at the RDF body returned by the hydra fixity service to interpret if the fixity check was good or not
  * While I _think_ the Hydra fixity service RDF body response includes some additional information (original and current checksum?), this information is not captured and sent up to the stack to be reported or logged. 

## Misc outstanding questions and issues

* I don't really understand why ChecksumAuditLog records success/failure as an _integer_, with 0 and 1... and maybe other numbers? Not sure what this is trying to accomplish, I'd have expected a boolean. The code in FileSetAuditService confuses me a bit, with the way it's saving stuff in a 'log' variable, and doing... something with it.

* The Sufia UI for a FileSet displays a line `Audit Status: Audits have not yet been run on this file`.  This line is not ever updated, even when you've run audits, at least with `CurationConcerns::FileSetAuditService.new(fs).audit`. Not sure what's supposed to be updating it how, or what's broken. Known reported issue https://github.com/projecthydra/sufia/issues/2886 https://github.com/projecthydra-labs/hyrax/issues/188

* Someone told me Sufia intends to run an audit every time a file is viewed (or downloaded?).  I am not sure if this is actually happening or not, I didn't find any evidence of it, or track down code that looks like it's doing it. I'm not sure why this is a desired function anyway -- it seems to me you need to be running periodic bulk/mass audits anyway (you don't want to avoid checking files that haven't been viewed), and if you doing so, additional checking on-the-fly checking when viewed/downloaded seems superfluous. 

* Once you've found a fixity failure (a rare occurence) -- what do you _do_?  Doing nothing but now knowing about a corrupted file does not seem useful, you're doing fixity checks because you're going to do something about it, right?
 Presumably you have backups, and look for one with a matching checksum. If you've found one, how do you restore it in fedora? Do you overwrite the existing file, or add a new 'version', with the former one destined to fail fixity checks forever? How does Fedora intend you to do this (if any), and exactly what info do we need logged to do it succesfully, and do we have this info logged in `ChecksumAuditLog`? (I _think_ so, with the file_id, is probably enough?)

## Ways forward if we want fixity checking

This logic is kind of messy. We could try to use it as best we can; or we could rewrite it/write our own, in whole or in part; if writing our own (in whole or part), we could try to submit changes upstream. The challenge with submitting changes upstream is ideally, especially if spending that time, I kind of want to change how things work drastically, but I'm not sure what current behavior people are relying on, or if there are un-documented reasons unknown to me behind some of the choices made. 

One question is verifying that we're okay with trusting Hydra's fixity service for the fixity check, that this is high enough confidence of fixity. I am guessing it probably is. 

### Minimal choice

We use the existing code, periodically running an audit of every FileSet, **but** we set our own `after_audit_failure` hook to send us (infrastructure admins) an email on fixity failure (instead of sending an internal app message to the depositor). (And/Or log an error with bugsnag or honeybadger or something). 

This would mean it's potentially clogging up the resque job queue though. 

### Slightly more than minimal choice

Above, but we copy-and-paste create a local copy of `CurationConcerns::FileSetAuditService`, that we modify _only_ enough to be able to run the auditjobs synchronously (at least as an option), to avoid clogging up the bg job queue. (Is this possible/easy? Is it enough to run `AuditJob.perform_now`? Not sure). 

And/or submit that change upstream, to give FileSetAuditService a synchronous option. Upstream to hydra I guess. 

### Maximal choice

We rewrite this all, or significantly refactor and add to it, to get:

* Simpler documented code with fewer classes
* Synchronous or optionally synchronous auditing, instead of insisting on using job queue. 
* Log more info than just 'failed', save what hydra fixity service is telling you, possibly including original and current checksum, etc. 
* A UI for viewing the ChecksumAuditLog, or at least any failed ones -- perhaps with a way to mark failed ones as 'resolved'. (although we don't want to rewrite what a bugtracking service like bugsnag or honeybadger does, instead of just using one). 
* Fix the lack of updating the 'Audit status' in FileSet show UI. Possibly by having it consult the AR ChecksumAuditLog instead of requiring an attribute to be synchronized in the fedora object (which is currently apparently buggily not happening).  (unless we want the fixity check status in the fedora object for federation).  An updated 'audit status' might show you more of that info hydra reports, not just 'failed' or 'success'. 

If we do any or all of this, we could try to submit some or all of it back upstream, or keep it local. If submitting back upstream, to be responsible we'd have to figure out what changes can be made without backwards incompat problems, or what existing code that looks 'weird' to me may be neccesary for someone elses case -- can be challenging and/or time-consuming to figure out in hydraland. 

### Don't forget restore

Regardless of what we do, we either need to figure out (and practice/demonstrate) restoring a known-good backup, or decide fixity failure is unlikely to happen so we won't worry about it, and figure it out when it happens. (That's very not good backup practice though, it's best to practice restores to make sure they are in fact _possible_ before you need them.) 

If we figure out how to restore a known-good backup, we could leave it with manual instructions, or write scripts to automate it. If writing scripts to automate it especially, we may want to periodically test the process, perhaps by intentionally corrupting a file on staging, perhaps in an automated cron-like schedule. 
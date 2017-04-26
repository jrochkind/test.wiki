It took me a while to figure out that existing sufia had existing tools for fixity auditing (thanks Hydra slack), and to figure out how they worked. While normally I live with using hydra components without fully understanding them, fixity checking seems like something we want to fully understand what it's doing for confidence. 

Hydra component write-ups seem to be very sensitive. This was investigated under Sufia 7.3.0, CurationConcerns 1.7.7, ActiveFedora 11.1.6. I _believe_ it has not changed substantially in hyrax as of this date, except for class name changes, but am not totally sure. 

There is an existing service to fixity audit a single FileSet, in [CurationConcerns at FileSetAuditService](https://github.com/projecthydra/curation_concerns/blob/1d5246ebb8bccae0a385280eda10a7dbdc1d517d/app/services/curation_concerns/file_set_audit_service.rb).

    CurationConcerns::FileSetAuditService.new(fs).audit

So you might run that on every fileset to do a bulk audit, like `FileSet.find_each { |fs| CurationConcerns::FileSetAuditService.new(f).audit }` — which is just what ([in Sufia](https://github.com/projecthydra/sufia/blob/8bb451451a492e443687f8c5aff4882cac56a131/app/services/sufia/repository_audit_service.rb) rather than CC) `Sufia::RepositoryAuditService` does, nothing more nothing less. 


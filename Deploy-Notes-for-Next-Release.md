## For 4.3.0

### The Day Before

Do everything up until [deploy](https://github.com/psu-stewardship/scholarsphere/wiki/Production-Deployment#deploy)

### During the Maintenance Window

Put app in read-only mode

    vault login -method oidc
    vault kv patch secret/app/scholarsphere/prod READ_ONLY=true
    k rollout restart deployment/scholarsphere

Verify we're in read-only mode and merge the PR in scholarsphere-config

Verify 4.3 is deployed: https://scholarsphere.psu.edu/health/version.json

Login in to the pod

    k exec -it deployment/scholarsphere -- /app/bin/vaultshell

Launch the rails console

    bundle exec rails c

### Migrate file versions

Grab an example record:

    work_version = WorkVersion.where('version_number > 1').last
    work_version.file_version_memberships[0].versions

Should be an empty set, or have no records with a `:create` action.

Run the migration:

    AuthorshipMigration::FileVersionMembershipMigration.migrate_all_file_version_memberships

Reload the example record and there should now be versions with a `:create` action.

### Remove Unidentified Actors

    AuthorshipMigration::RemoveBadActors.call

Verify:

    Actor.where(psu_id: nil, orcid: nil)

### Delete and Reindex

    require 'scholarsphere/cleaner'
    Scholarsphere::Cleaner.clean_solr

From the shell, reindex everything

    bundle exec rake solr:reindex_all

Wait for reindexing to finish: https://scholarsphere.psu.edu/admin/sidekiq

Turn off read-only mode

    vault kv patch secret/app/scholarsphere/prod READ_ONLY=false
    k rollout restart deployment/scholarsphere

Verify things are working.




## For 4.2.0

### The Day Before

Do everything up until [deploy](https://github.com/psu-stewardship/scholarsphere/wiki/Production-Deployment#deploy)

### During the Maintenance Window

Put app in read-only mode

    vault login -method oidc
    vault kv patch secret/app/scholarsphere/prod READ_ONLY=true
    k rollout restart deployment/scholarsphere

Verify we're in read-only mode and merge the PR in scholarsphere-config to deploy 4.2.

Verify 4.2 is deployed: https://scholarsphere.psu.edu/health/version.json

Login in to the pod

    k exec -it deployment/scholarsphere -- /app/bin/vaultshell

Launch the rails console

    bundle exec rails c

Migrate authorships

    AuthorshipMigration::WorkVersionCreationMigration.migrate_all_work_versions
    AuthorshipMigration::CollectionCreationMigration.migrate_all_collections

Verify there were no errors and authorships were created with `Authorship.count`. Check the urls for duplicate creators, such as https://scholarsphere.psu.edu/resources/eb0c7fc5-4ea5-49db-aac3-40260e83f500

Truncate the searches table

    ActiveRecord::Base.connection.execute('TRUNCATE searches')
    quit

From the shell, reindex everything

    bundle exec rake solr:reindex_all

Wait for reindexing to finish: https://scholarsphere.psu.edu/admin/sidekiq

Turn off read-only mode

    vault kv patch secret/app/scholarsphere/prod READ_ONLY=false
    k rollout restart deployment/scholarsphere

Verify things are working.




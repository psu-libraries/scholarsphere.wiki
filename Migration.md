Migration from Scholarsphere, version 3, to version 4.

## Overview

Borrowing on our previous experience with migrating to Fedora 4, and other migrations, the basic strategy is:

* perform an inventory of works and collections in Scholarsphere 3
* migrate data by pushing from the Scholarsphere 3 application into Scholarsphere 4, most likely via an API
* check the inventory against the content in Scholarsphere 4 to verify all content has been transferred

## Testing

Local testing can be done by running instances of both SS v.3 and SS v.4 locally and creating sample records in one to be migrated over to the other. Once the initial steps are complete, and migration works in a local context, we can move into the QA environment and use duplicated content from production.

## Prep

### Scholarsphere 3

If necessary, sync the latest production data to QA or Stage. You will also need to set the `REPOSITORY_FILESTORE_HOST` under `application.yml` to the production location, "https://scholarsphere.psu.edu/binaries". This is so the synced data will resolve to the prod location and not qa.

Configure `scholarsphere-client.yml`

    SHRINE_CACHE_PREFIX:   "cache"
    S3_ENDPOINT:           "https://s3.amazonaws.com"
    SS_CLIENT_SSL:         "false"
    SS_CLIENT_KEY:         "xxxxxxx"
    AWS_REGION:            "us-east-1"
    SS4_ENDPOINT:          "https://scholarsphere-migration.dsrd.libraries.psu.edu/api/v1"
    AWS_SECRET_ACCESS_KEY: "xxxxxxx"
    AWS_ACCESS_KEY_ID:     "xxxxxxx"
    AWS_BUCKET:            "edu.psu.libraries.scholarsphere.migration"

### Scholarsphere 4

Clear out the database data from the previous migration:

    DISABLE_DATABASE_ENVIRONMENT_CHECK=1 bundle exec rake db:schema:load

Clear out Solr, from the rails console:

    > Blacklight.default_index.connection.delete_by_query('*:*')
    > Blacklight.default_index.connection.commit

Restart the Rails app:

    kubectl delete po scholarsphere-migration-xxxxxxx-yyyy

Create a migration app using a token from the current `scholarsphere-client.yml` file on Scholarsphere 3. If none is present, generate a new token and yaml config on the server. You can also copy the AWS keys to this file from the Scholarsphere 4 instance.

``` ruby
ExternalApp.find_or_create_by(name: 'Scholarsphere 4 Migration') do |app|                                                             
  app.api_tokens.build(token: token)
  app.contact_email = 'no_reply@scholarsphere.psu.edu'                                                                                    
end
```

### Running Migrations

#### Update Resources

From the console of the v.3 application, update the list of works and collections to be migrated:

``` ruby
ActiveFedora::SolrService.query('{!terms f=has_model_ssim}GenericWork,Collection', rows: 20_000, fl: ['id', 'has_model_ssim']).map do |hit|
  Scholarsphere::Migration::Resource.find_or_create_by(pid: hit.id, model: hit.model)
end
```

#### Remove Previous States

Clear out any or all previous runs:

``` ruby
Scholarsphere::Migration::Resource.update_all(client_status: nil, client_message: nil, exception: nil, started_at: nil, completed_at: nil)
```

Queue up the jobs, with works first, then collections:

``` ruby
Scholarsphere::Migration::Resource.where(model: 'GenericWork').map do |resource|
  Scholarsphere::Migration::Job.perform_later(resource)
end

Scholarsphere::Migration::Resource.where(model: 'Collection').map do |resource|
  Scholarsphere::Migration::Job.perform_later(resource)
end
```

## Migrating Statistics

From the v.3 source application's console:

    > Scholarsphere::Migration::Statistics.call

Copy the resulting csv file to the v.4 instance and run

    bundle exec rake migration:statistics[statistics.csv]



## API Considerations

In order to migrate content, certain features would need to be enabled in the API that would not be a part of typical operations by standard users. These features would overriding the depositor's name and setting creation dates that are different than the default "now" time.

We could make these features available in the API but possibly restrict them to admin users only.

### API discussion outcomes for Metadata Database (MDDB aka Unicorn)

Based on discussions to get data from MDDB and transfer data back to MDDB today (12/4). We would like to have a form on MDDB that allows PSU researchers to upload a document from their website with additional metadata to ScholarSphere. ScholarSphere would then store that data and send back a URL for where that content will be stored openly accessible. This is a use case for single file and metadata uploads and how that would be handled by ScholarSphere and return a URL.
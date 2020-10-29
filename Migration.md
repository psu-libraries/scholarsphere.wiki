Migration from Scholarsphere, version 3, to version 4.

## Overview

Borrowing on our previous experience with migrating to Fedora 4, and other migrations, the basic strategy is:

* perform an inventory of works and collections in Scholarsphere 3
* migrate data by pushing from the Scholarsphere 3 application into Scholarsphere 4, most likely via an API
* check the inventory against the content in Scholarsphere 4 to verify all content has been transferred

### Dates

In order to preserve the original creation dates from Scholarsphere 3, each resource's creation date in Scholarsphere 3 will be migrated to a new field in Scholarsphere 4. These fields are as follows:

* GenericWork: `date_uploaded`
* FileSet: `date_uploaded`
* Collection: `create_date`

Each of these fields will be migrated to the `deposited_at` field of the Work, FileResource, and Collection objects respectively. Rails will still apply the `created_at` and `modified_at` timestamps as it normally does, and any new resources will also have their `deposited_at` field set to the current time.

In the search and display interfaces, any references to a "creation date" or "deposit date" will always refer to the database's `deposited_at` field.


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

#### Users

In some cases, there are depositors who do not have an associate user record. To find this, get a list of depositors from Solr and check for any missing user records:

``` ruby
users = {}

ActiveFedora::SolrService.query('depositor_ssim:*', fl: ['depositor_ssim'], rows: 100000).map do |hit|
  users[hit['depositor_ssim'].first] = nil
end

users.map { |user, value| users[user] = User.find_by(login: user) }
```

Create new user records for those depositors that don't have one:

``` ruby
users.select { |user, value| value.nil? }.keys.map do |user|
  u = User.create(login: user, email: user)
  u.populate_attributes
end
```


#### Depositors Report

All depositors should be linked to their corresponding Agent record. This is should be done via their Penn State id. In some cases, there is a depositor id that will NOT have an Agent record. These are proxy deposit-type situations and are acceptable. However, there are some cases where the depositor is the actual creator Agent, and they need to be linked via their Penn State id, if they aren't already. This happens if the user omits or removes their Penn State id from creators form when adding a work.

As of April 24, all of the depositors with missing links between their User and Agent records have been updated. When running a migration, we need to re-run the depositor's report to ensure there aren't any new depositors that need to have this link made to their Agent record.

To run the report, go to the console of the jobs server

    report = Scholarsphere::Migration::DepositorsReport.new

It will take a few moments to generate the report for all depositors. Alternatively, if you only need to check a specific list of depositors, you can supply one:

    report = Scholarsphere::Migration::DepositorsReport.new('abc123', 'xyx456')

Once complete, you can see which users do not have linked agent record:

    report.missing

This may also take a few moments while it searches for the Agents that might match a given depositor. Check the count of those missing their links with `report.missing.count` and you can save the report to json and examine the missing agents:

    report.missing_depositors_report

Copy the resulting `missing_depositors.json` file to your computer and look through the results. Those depositors that are proxies for other users will have a name completely different than the names associated with the works or collections they have deposited. However, if a user has an agent identical or very similar to their user name, then it is likely that their agent record needs to be updated with their Penn State id.

As of Oct. 29, there are only 27 "missing" depositors, but these are acceptable because either we can't tell which creators is associated with the Penn State access id, or it was a proxy deposit and the proxy depositor was never indicated as such.

See [Updating Agents](Updating-Agents) for information about how to update agent records with their Penn State ids.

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
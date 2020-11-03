Migration from Scholarsphere, version 3, to version 4.

## Overview

Borrowing on our previous experience with migrating to Fedora 4, and other migrations, the basic strategy is:

* perform an inventory of works and collections in Scholarsphere 3
* migrate data by pushing from the Scholarsphere 3 application into Scholarsphere 4, most likely via an API
* check the inventory against the content in Scholarsphere 4 to verify all content has been transferred

## Testing

Local testing can be done by running instances of both SS v.3 and SS v.4 locally and creating sample records in one to be migrated over to the other. Once the initial steps are complete, and migration functions in a local context, we can move into the QA environment and use duplicated content from production. The procedures developed in the QA environment will then be replicated in Scholarsphere production, with version 4 resources that will ultimately become the version 4 production instance.

## Phase 1: Preparation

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

## Phase 2: Migration

Timing: From 16 Nov. at 7 pm until 17 Nov. at 7 am

### Prepare Version 4

Open a new terminal window or tmux session and obtain a list of production pods:

    KUBECONFIG=~/.kube/config-oidc-prod && export KUBECONFIG
    kubens scholarsphere
    kubectl get pods

Login to one of the two Rails pods, ex. `scholarsphere-xxxxxxxxxxxx-yyyyy`. Either one will work:

    kubectl exec -it scholarsphere-xxxxxxxxxxxx-yyyyy /bin/bash

From the pod's shell run:

    source /vault/secrets/config

Remove any database data from any previous tests. **This will completely delete all data from the database**

    DISABLE_DATABASE_ENVIRONMENT_CHECK=1 bundle exec rake db:schema:load

Start a new Rails console session:

    bundle exec rails c

From the console, remove any Solr index data:

    Blacklight.default_index.connection.delete_by_query('*:*')
    Blacklight.default_index.connection.commit

Exit out both the Rails console and pod shell, returning to your local shell, and restart the application by deleting both the running Rails pods:

    kubectl delete po scholarsphere-xxxxxxxxxxxx-yyyyy
    kubectl delete po scholarsphere-xxxxxxxxxxxx-zzzzz

Verify that the pods have been restarted:

    kubectl get pods

You should see two new pods in the list with a recent value for `AGE`.

Login to one of the newly restarted Rails pods:

    kubectl exec -it scholarsphere-xxxxxxxxxxxx-zzzzz /bin/bash

Create a new Rails console session:

    source /vault/secrets/config
    bundle exec rails c

Leave the Rails session open.

### Prepare Version 3

Login to the psu-access terminal, and being a new tmux session to login to the Scholarpshere 3 production jobs server.

Start a new Rails console session on the jobs server:

    sudo su - deploy
    cd scholarsphere/current
    bundle exec rails c production

Verify Scholarsphere client configration:

    ENV['S3_ENDPOINT']
    ENV['AWS_REGION']
    ENV['SS4_ENDPOINT']
    ENV['AWS_SECRET_ACCESS_KEY']
    ENV['AWS_ACCESS_KEY_ID']
    ENV['AWS_BUCKET']

Take note of the client key:

    ENV['SS_CLIENT_KEY']
    
Return to the Rails console for the **version 4 instance**

Create an external application record using the token you copied from the version 3 console:

``` ruby
token = [paste token here]

ExternalApp.find_or_create_by(name: 'Scholarsphere 4 Migration') do |app|                                                             
  app.api_tokens.build(token: token)
  app.contact_email = 'no_reply@scholarsphere.psu.edu'                                                                                    
end
```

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

## Phase 3: Post-Migration

Timing: From 17 Nov. at 7 am until TBD

### Updating Work Types

See https://github.com/psu-stewardship/scholarsphere-4/issues/670

### Migrate Statistics

From the v.3 source application's console:

    > Scholarsphere::Migration::Statistics.call

Copy the resulting csv file to the v.4 instance and run

    bundle exec rake migration:statistics[statistics.csv]

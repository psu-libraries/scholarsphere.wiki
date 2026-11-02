We have dockerized a lot of the parts of the ScholarSphere stack. A developer can run the entire stack (presently postgres, seaweedfs, rails, and solr) or any combination of components via docker-compose 

## Setup (OS X)
OrbStack is used for docker. Download it from [here](https://orbstack.dev/download).

## Configure the app 
All of scholarsphere's configuration is done via environment variables. the minimal set of variables to get up and running is in `.envrc.sample` copy this into .envrc, fill in the variables (values are in vault) and source it. `source .envrc` You can also use direnv to automagically source your .envrc files (https://direnv.net/)

 [Setup Vault](vault-setup) 


## Running Scholarsphere

Starting up the whole stack:

```bash
docker compose up 
```

Starting up the whole stack (rebuild the container):
If you make changes to the Dockerfile, you may want to rebuild. use the `--build` flag to accomplish this 

```bash
docker compose up --build
```

Starting up bits of the stack (lets say you want to run rails locally, and run solr and seaweedfs in docker)

```bash
docker compose up solr seaweedfs
```

docker-compose commands will run foregrounded, you can shoot them to the background by using the  `-d` flag. For example:

```bash
docker compose up -d solr
```

## Seed the database

```bash
docker compose exec web bundle exec rails db:seed
```

## Running Commands

If you need to run commands in the context of the rails application, you can do so by running the following prefix

```bash
docker compose exec web {{ command }}
```

Examples of things you might want to do 

```bash    
docker compose exec web bundle install
```

```bash    
docker compose exec web rails c
```

### RSpec

You can run the entire test suite within a container:

```bash
docker compose exec web bash
exec rake solr:init
export RAILS_ENV=test
bundle exec rspec
```

To run a specific test outside of the container:

```bash
docker compose exec -e RAILS_ENV=test web bundle exec rspec path/to/spec
```

Note: you may need to run `rake solr:init` prior to this.

## Attach to web container 
Attach to the web container to do things like use `binding.pry` 
If you Ctrl-C an attached session, you will need to restart the container 

```bash
docker attach scholarsphere-web-1
```

## Logs

By default docker-compose will run foregrounded, and all the logs will be smashed together. I like to run in daemon mode, and then look at the logs on a service by service basis.

```bash
docker-compose logs solr 
```

and to follow the logs 

```bash
docker-compose logs -f solr
```

## Stopping running containers

Shut it all down!

```bash    
docker-compose down
```

Shut only bits down

```bash    
docker-compose down seaweedfs
```

## Stateful data
Stateful data is handled via docker volumes. Seaweedfs, solr, and postgres all house their data on named volumes. This allows a developer to maintain databases, indexes, and files between reboots of the application. 

To delete all data for a component of the stack, for example, seaweedfs, make sure seaweedfs is turned off:

```bash    
docker-compose down seaweedfs
```

then remove the volume

```bash
docker volume ls | grep seaweedfs # make note of the volume name. (this name should be deterministic)
docker volume rm scholarsphere-4_seaweedfs-data
```

If you just want to poke around at the data you can mount the volume in a container.

Get a listing of containers:

```bash
docker-compose images
```

Then use the name of the solr container to mount its data at the /data path:
    
```bash
docker run -it -v scholarsphere-4_solr-data:/data ubuntu bash
```

From within the new shell:

```bash
cd /data
```
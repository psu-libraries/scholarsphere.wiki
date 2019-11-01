We have dockerized a lot of the parts of the ScholarSphere stack. A developer can run the entire stack (presently postgres, minio, rails, and solr) or any combination of components via docker-compose 

# Setup (OS X)
If you don't have docker installed, you can install Docker via the following commands
```
brew cask install docker --appdir=~/Applications
open ~/Applications/Docker.app
```

### Starting up the whole stack
```
docker-compose up --build
```

### Starting up bits of the stack (lets say you want to run rails locally, and run minio and solr in docker)
```
docker-compose up solr minio
```

docker-compose commands will run foregrounded, you can shoot them to the background by using the  `-d` flag. For example:
```
docker-compose up -d solr
```

### Logs
By default docker-compose will run foregrounded, and all the logs will be smashed together. I like to run in daemon mode, and then look at the logs on a service by service basis.

```
docker-compose logs solr 
# and to follow the logs 
docker-compose logs -f solr
```

### Stopping running containers
Shut it all down!
```
docker-compose down
```

Shut only bits down
```
docker-compose down minio
```

### Stateful data
Stateful data is handled via docker volumes. minio, solr, and postgres all house their data on named volumes. this allows a developer to maintain databases, indexes, and files between reboots of the application. 

To delete all data for a component of the stack ( to remove minio data, for example)
make sure minio is turned off 
```
docker-compose down minio
```
then remove the volume
```
docker volume ls | grep minio # make note of the volume name. (this name should be deterministic)
docker volume rm scholarsphere-4_minio-data
```

If you just want to poke around at the data you can mount the volume in a container

This will run an ubuntu container, and mount scholarsphere's solr data at the path /data
```
docker run -it -v scholarsphere-4_solr-data:/data ubuntu bash
root@3638aa52a9c8:/# cd /data
root@3638aa52a9c8:/data# ls
data  log4j2.xml  logs
```

## Service Reference 
nearly all configuration is sent to the containers via environment variables, for the most up to date information look at the `environment` blocks in `docker-compose.yml`

### Mino
Exposes minio on localhost:9002
MINIO_ACCESS_KEY: scholarsphere
MINIO_SECRET_KEY: scholarsphere

### Solr
Exposes solr on localhost:8983

### Postgres
Exposes postgres on localhost:5432
POSTGRES_PASSWORD: scholarsphere
POSTGRES_USER: scholarsphere
POSTGRES_DB: scholarsphere

### Adminier
as a convenience we ship adminer to run on port 8080, when running adminer you can connect to your database via http://localhost:8080 and the credentials above.




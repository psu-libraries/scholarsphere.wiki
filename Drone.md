Running drone locally

We can run locally exactly what Drone would do, if we have the desire to.

1.) download the drone CLI (https://docs.drone.io/cli/install/) 

2.) Configure the drone CLI
```
export DRONE_SERVER=https://drone-test.dsrd.libraries.psu.edu
export DRONE_TOKEN=<token> # you can fetch your token from https://drone-test.dsrd.libraries.psu.edu/account
```

3.) any ENV variable that the system needs, we need to emulate in our local environment. if you put a drone.sec file into your 

Example:
```
# drone.sec
DRONE_BUILD_NUMBER=9999
```

Now you can run any stage in the pipeline, or all stages with the CLI 
Examples
```
drone exec --trusted --secret-file drone.sec --env-file drone.sec --exclude push
drone exec --trusted --secret-file drone.sec --env-file drone.sec --exclude push --include niftany
```

I usually --exclude push in my local testing, as we probably don't want to push image 9999 to the docker registry
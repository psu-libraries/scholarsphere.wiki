given the following is failing in Drone CI; here is how we'd debug it

```
- name: niftany
  <<: *test_common
  commands:
    - cd /app
    - bundle exec niftany
```

First, we build a fresh throwaway container.
This builds a container with the tag `foo` in the current directory `.`
```
docker build -t foo . --target base
```

Once built, we run the container with an interactive terminal, so we can look around.
This runs the container with an interactive terminal `-it` but overides it's command with `/bin/bash` so we can look around
```
docker run -it foo /bin/bash
```
Once in the container we can run the commands just as Drone CI would. 

```
bundle exec niftany
```
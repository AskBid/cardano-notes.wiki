```
doker ps
docker ps -a #also lists stopped containers
docker ps -l #last created containers


docker exec -it <container-name> <command>
docker exec -it cardano-graphql_cardano-graphql_1 /bin/bash
```

careful when you stop a container because it doesn't stop properly, it may continue working causing problems down the line.

Docker creates isolated environments on the same machine, creating an high level of virtualization through containers.
Containers are as old as Linux itself, they were closed environment, used for applications to be tested without access to resources that should not be touched. But they were hard to set up, container are complex to configure.
Docker deals with all the heavy lifting, supplying a ready to use container to you.
A container is the physical place where the application is stored, Docker image is what fills that container. Docker image is the basis of a container, is where all the files that a program running inside a container needs.
One image can be used to create as many containers as you want.
Docker Hub is where images are stored to make them publicly available.
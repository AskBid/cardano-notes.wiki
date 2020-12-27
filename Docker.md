## Introduction to Docker

Docker creates isolated environments on the same machine, creating an high level of virtualization through containers.
Containers are as old as Linux itself, they were closed environment, used for applications to be tested without access to resources that should not be touched. But they were hard to set up, container are complex to configure.
Docker deals with all the heavy lifting, supplying a ready to use container to you.
A container is the physical place where the application is stored, Docker image is what fills that container. Docker image is the basis of a container, is where all the files that a program running inside a container needs.
One image can be used to create as many containers as you want.
Docker Hub is where images are stored to make them publicly available.

## Stopping a Docker Container

Careful when you stop a container because it doesn't stop properly, it may continue working causing problems down the line.
A stopped container is not returned by docker ps. To stop a container you use the docker stop command and pass the name of the container and the number of seconds before a container is killed. The default number of seconds the command will wait before the killing is 10 seconds.
Before we demonstrate how to kill a container, let us check if there are containers running. The command below will do that.
```
sudo docker ps
```


```
doker ps
docker ps -a #also lists stopped containers
docker ps -l #last created containers


docker exec -it <container-name> <command>
docker exec -it cardano-graphql_cardano-graphql_1 /bin/bash
```


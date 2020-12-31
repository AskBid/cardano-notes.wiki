### How you connected to graphql postgres:
Apparently docker instances have files to configure the docker environment.
in particular cardano-graphql has a `Dockerfile` (repo root directory) in which I added a line as:
```
EXPOSE 5432:5432
```
where `<host_port>:<container_port>` host as in the computer that is hosting the docker instance I think.
After this you simply restarted the instance and connected to the postgres database in the docker instance as in [this article of yours](https://github.com/AskBid/cardano-notes/wiki/postgress#connect-to-external-server).

You will have to use a Username, a Password and a Database Name. You found this information (and also edited them) in those files:
```
config/secrets/postgres_db
config/secrets/postgres_password
config/secrets/postgres_user
```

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
For example let's say we downloaded from the Docker Hub a WordPress image, we can then start a container with this command:
```
sudo docker create --name containerToKill bitnami/wordpress
```
after we check the ID of the process just created by typing `sudo docker ps` we can run the container:
```
sudo docker run fe1f71042611
```
to stop and kill the container, use the following:
```
docker stop fe1f71042611
docker kill fe1f71042611
```
The main differences between `kill` and `stop` commands is that stop sends `SIGTERM`, and after a grace period, SIGKILL.
`kill` instead sends straight away a `SIGKILL`.
So `stop` attempts to trigger a graceful shutdown by sending the standard POSIX signal SIGTERM, whereas `kill` just kills the process by default (but also allows to send any other signal).

With Docker all containers that were running at shut down will be restarted on a reboot.
That is why we can use `-a` to list all docker containers that are shut down but still could run at reboot.
```
docker ps -a
```
the column `status` is important as is shows us if errors occurred to our container when exited. When a container exits with code 0 there are no errors.
To kill a container you use docker kill command and pass the container ID. You can pass any Unix signal when calling the kill command. When you kill a container you can start it again just like you start a container that was properly stopped.
When you do not need a container momentarily to perform administrative functions, it is convenient to pause other than stop containers. 
A key difference between pausing and stopping containers is in the persistence of state. When a container is stopped any resources allocated to it such as memory are released while a paused container does not release its allocated resources.

The commands below start a container by its ID (returned by `sudo docker ps -a`.), pause it and check its status.
```
sudo docker run fe1f71042611

sudo docker pause fe1f71042611

sudo docker ps -a
```
The actions of creating and manipulating containers result in many image layers and container-specific folders. Cleaning up these resources is important. 
The docker images command returns a list of all images on your host. To delete an image pass the ID returned by docker images to docker rmi command. 
```
sudo docker images
sudo docker rmi <container ID>
```
If a container is running you won't be able to delete its image. We should always remove a container before we can remove an image. The error gives you the ID of the container making it very simple to remove the container.



```
doker ps
docker ps -a #also lists stopped containers
docker ps -l #last created containers


docker exec -it <container-name> <command>
docker exec -it cardano-graphql_cardano-graphql_1 /bin/bash
```


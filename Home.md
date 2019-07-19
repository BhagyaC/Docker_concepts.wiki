Welcome to the Docker_concepts wiki!

## Docker basic commands
1. `docker version`   : Gives details about the client , server details.

2.`docker -v` : gives the details about the version of the installed version

3.`docker info` : gives more info about the docker that installed on your system

4. `docker --help` : To get any helps on the docker commands

## docker images

1.`docker images`: gives the list of all images

2.`docker pull` : help to pull a image

3.`docker images -q` : gives the image id

4.`docker images  -a` : gives all details about the images

5. `docker rmi <docker id>` : delete the existing docker image

## docker containers
1. `docker ps` : to get the details about the containers

2.`docker run` : to run a docker container for example `docker run -it ubuntu` which run the  docker command for ubuntu image

3. `docker start` : to start the docker container

4. `docker stop ` : to stop running the docker container

## Docker system 
1.`docker system prune` : to remove the unused data . It will remove - all stopped containers
        - all networks not used by at least one container
        - all dangling images
        - all build cache




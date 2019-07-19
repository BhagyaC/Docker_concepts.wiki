##What is docker compose and why we need it.

Docker compose is tool for defining and running multi- container docker application. It can be understand well from the concept of a micro services. Consider an example of amazon for them each sales and accounts have separate database and service . We have to use yaml file to configure application services (docker-compose.yml). With the help of docker-compose can start and stop all the services in one command with `docker-compose up` and `docker-compose down` and also can scale selected services when required.

 ## Docker compose commands

1.`docker-compose -v` : gives the version number of the docker-compose installed in our system.
   `docker-compose version ` and `docker-compose --version` almost works same

2. In order to implement the docker compose command create a docker compose file(yml file) any where in the system

3.In the yml file have to explain about the services like web and databases and add corresponding images also. One thing should remember is that the version should match the file (check the version here https://docs.docker.com/compose/compose-file/)

4.Then check the validity of the docker file : `docker-compose config`

5. to run the docker compose command `docker-compose up` if the command is `docker-compose up -d` it will run in a detached mode

6.If you want to stop it `docker-compose down` everything will be stopped

7.In the yml file we have defines a port number once the docker compose is up we can run it in the local host using that port number

6. If we want to scale particular container is scale option `docker-compose up -d --scale databases =4`
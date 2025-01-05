> # 12. Create  Docker network:-


12.1 crate network using command -> docker network create <network name>

    Example-> docker network create mynet

12.2  print all network using command ->  docker network ls

12.4 run the image using command ->  docker run -d --rm --name <container name> --network <network name>  -p 8080:8081 <imageName:version>

Example->  docker run -d --rm --name projectA --network mynet -p 8081:8080 myimg

12.5 Set the database container's name in the Dockerfile: When both the project container and the database container are running on the same network, set the container name (mysqldb) as the value of the DB_HOST environment variable in the project Dockerfile. This ensures that the project container uses the database container's name instead of localhost in the database connection URL.
Example-


ENV DB_HOST=mysqldb

12.4.1 build the project and run the image using command:

  Build  the project using command-> docker build -t <image name> <dot>  

  Example: docker build -t myimg .

 Run image using command->  docker run -d --rm --name <container name>--network <network name >-p 8081:8080 <project image name>

Example-> docker run -d --rm --name projectA --network mynet -p 8081:8080 myimg




# 13. Docker Compose:-Docker Compose is a tool that simplifies running multi-container Docker applications. It uses a docker-compose.yml file to define and manage services (e.g., databases, web servers) together, enabling seamless communication and orchestration.
### Why Use Docker Compose?
* Simplifies multi-container setups: Runs multiple containers as a single application.
* Centralized configuration: All services are defined in a single YAML file.
* Automates networking: Creates a network for containers to communicate easily.
* Portable and scalable: Easy to share and scale applications.
### How It Works
Parses the docker-compose.yml file.

Pulls specified Docker images.

Creates containers and a network.

Manages state (e.g., restarts if configured).

How to Use Docker Compose?

Create a docker-compose.yml file: Define services, configurations, and dependencies.

### docker-compose.yml


**  Key docker compose Commands:**
* Start services:-> docker-compose up -d
* Stop services:-> docker-compose down
* Stop services with remove volume and network:-> docker-compose down -v
* View logs:-> docker-compose logs
* Rebuild the Docker images before start:-> docker-compose up --build

## docker-compose.yml
#services defines all the different containers we will create.
services:

 > mysqldb: # This is the name of database service

  > >  image: 'mysql:latest'  # this is image pull from docker hub and run

   > > environment:  # user and password set in docker container database

   > > >   `- MYSQL_ROOT_PASSWORD=root`

   > > >   `- MYSQL_DATABASE=dockerLearnDatabase`

  > >  container_name: "mysqldb" # it is container name

 > >  healthcheck: # this will check the health of mysql services

 > > >  test: ['CMD','mysqladmin','ping','-h','localhost']

   > > >  timeout: 20s

   > > >  retries: 10



> docker-my-project:  # services name of docker demo project

  > >  build: ./

   > > container_name: my-spring-project

  > >  ports:

  > > >   `- "8081:8080"`

  > >  depends_on:

  > > >  mysqldb:

  > > > >  condition: service_healthy












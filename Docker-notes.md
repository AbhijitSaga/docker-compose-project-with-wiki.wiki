[Docker complete notes](https://docs.google.com/document/d/14aYd3iu3sOVnMnXBsJdabzBPU7-quz65EUBRu1Dp29A/edit?usp=sharing)
#  1. What is Docker?
* Docker is a containerization platform for developing, packaging, shipping , running applications.
* It provides the ability to run an application in an isolated environment called a container.
* Makes deployment and development efficient.
# 2. Why do we need Docker?
 Docker helps you package an application along with everything it needs (like libraries and    dependencies) into a container. This ensures the application runs the same way on any machine, eliminating environment-related issues. It simplifies deployment, reduces resource usage, and makes it easier to manage multiple services in an application.
# 3. What is a container
* A way to package an application with all the necessary dependencies and configuration.
* It can be easily shared
* Makes deployment and development efficient.
### Key Features of Docker Containers:
i. **Isolation:** Containers run independently from each other and the host system, preventing conflicts.
ii. **Portability:** Once created, a container can be run anywhere—on different machines or cloud platforms.
iii. **Efficiency:** Containers share the host operating system's kernel, making them faster and more lightweight compared to virtual machines.
iv. **Consistency:** Containers ensure that an application will behave the same way in any environment because it includes all the necessary dependencies.

# 4. Main components of Docker
* DockerFile - it is a simple text file that contains instructions for building docker image.
* Docker Image - single file that includes everything needed to run a piece of software.
* Docker Container - Instance of an Image
* Docker Registry (Docker Hub)- it is a service that stores Docker images. It can be public or private.
# 5. creating a Dockerfile for your project, the file should be named exactly Dockerfile (case-sensitive) and should contain instructions to define how to build the Docker image.
`#it's base image for dockerfile base image for building your custom image. `

FROM openjdk:17

`# it create folder with name myapp in container`

WORKDIR /myapp

COPY target/docker-demo-project.jar /myapp/docker-demo-project.jar

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "/myapp/docker-demo-project.jar"]


# 6. docker build command:
6.1 Create image Using Command:    docker build -t myimg:01  {dot}

 -t myimg:01 -> -t is used for tagging, which allows naming and versioning the image. myimg is the name of the image, and 01 is the version of the image.

6.2 delete the image using command- docker rmi <imageName:versinId or imageId>

6.3. Print the  all image using command:   docker image ls or docker images

6.4  change the docker image name using command->  docker tag {imageName:verionId or imageId }  { newImageName:versionId}

 # 7. docker run command:
:- Docker to use the specified image to create and start a new container using command: docker run -d --rm --name "abc" -p 8083:8080  <imageName:versionId or image Id>

-p 8083:8080 -> p is  persist for Port binding. The first 8083 is the port on the host machine that will be accessible outside the container. The second 8080 is the port that the Docker container will use internally.

-d  -> Run a container in detached mode, it means start a container in the background, allowing your terminal to remain free for other tasks.

–rm -> Once the container stops (for example, if the app exits or you stop it), Docker deletes the container

7.1. Show the only running container using command-> docker ps 

7.2. Show the all running and stop  docker container using command-> docker ps -a

7.3. stop the Docker run container using commend: docker stop <containerName/imageName>

7.4. Remove the container using command -> docker rm <containerName/imageName>

7.5: check log of container using command-> docker logs  <volumeName>

# 8. Docker Hub is a cloud-based registry service provided by Docker Inc. It allows you to:
* A central place to store your Docker images.
* Public and private repositories are available.
* Public images can be accessed by anyone, while private repositories are accessible only to authorized users.

8.1  download the image  from repository using command: docker pull {imageName}:{versionId}

* abhijitsagar/demo-docker:02 -> imageName:versionId

* Example->  docker pull abhijitsagar/demo-docker:02

8.2 upload a Docker image to a Docker Hub repository:

docker push {imageName}:{imageId}

* tagName and imageId both are same thing
* The imageName should be the repository name you created on Docker Hub.
* The tagName represents the version ID of the image.
* Example->  docker push abhijitsagar/demo-docker:02   



# 9. Docker volume is a persistent storage mechanism(permanent storage mechanism) that allows you to store and share data between containers or between the host and containers. Volumes are managed by Docker and are the preferred way to persist data generated or used by Docker containers.
## Types of Docker Volumes 
### 9.1:  Anonymous Volumes:
* Created automatically without a name.
* Tied to the container's lifecycle.
* Can become unused ("dangling") when the container is removed.
* commend-> docker run -d --rm -v /<workingDirectoryNameDefinedInDockerfile>/ --name <containerName> <imageNameOrImageID>
* Example commend->  docker run -d --rm -v /myapp/  --name abcd -p 8012:8080 83e50503838d
### 9.2: Named Volumes:
* Explicitly created with a name.
* Persist independently of container lifecycle.
* Must be manually deleted if no longer needed.
* command-> commend-> docker run -d --rm -v <volumeName>:/<workingDirectoryNameDefinedInDockerfile>/ --name <containerName> <imageNameOrImageID>
* Example command->  docker run -d --rm -v myvolumeab:/myapp/  --name abcd -p 8012:8080 83e50503838d

* In the above example, the -v flag (-v myvolumeab:/myapp/) creates or uses a Docker volume named myvolumeab, which is mapped to the /myapp/ directory * * inside the container. The /myapp/ directory corresponds to the working directory specified in the Dockerfile or defined within the project’s dockerfile configuration.
### 9.3: Bind Mounts:
* Maps a host directory to a container directory.
* Useful for development.
* Not managed by Docker (not a true volume).
* command ->  docker run -d  --rm --name myvol -v  <absoluteFilePath>:/<directory name present in dockerfile>/<fileName WhatEver Project> -p 8081:8080  mydock:01
* example command-> docker run -d  --rm --name myvol -v  C:\Projects\test\dockerDemoProject\dockerDemoProject\client_data.txt:/myapp/client_data.txt -p 8081:8080  mydock:01

# 10. Dockerignore:
 The .dockerignore file is used to specify which files and directories should be ignored when building a Docker image. This helps reduce the image size and prevents unnecessary files from being included.
### To create it:
* Create a file named .dockerignore in the root directory of your project (where your Dockerfile is located).
* Add the paths of the files or directories you want to ignore



# 11. Communication from/to Containers:

###   11.1 communication between docker container to Local host Database:
       To allow the project Docker container to connect to a local host database , you need to set an environment variable in the Dockerfile
     ENV DB_HOST=host.docker.internal

   * Setting Up the Database Connection URL in application.properties
### spring.datasource.url=jdbc:mysql://${DB_HOST:localhost}:3306/dockerLearnDatabase 
* ${DB_HOST:localhost}->  It defaults to localhost, which works when running the  application locally (outside Docker).


###    11.2:  communication between docker containers:
     11.2.1: Pulling the MySQL Image from Docker Hub:- The first step is to pull the official MySQL Docker image from Docker Hub. Docker Hub is    a 
      repository that stores Docker images, including official images like MySQL.  (  mysql command for download the image from local machine -> docker 
      pull mysql:latest)

     11.2.2: Running the MySQL Docker Container:- Once the image is pulled, you can run a container from the MySQL image. When running the container, you 
    need to set the MySQL root password and specify the name of the database to create inside the container.
    
     Using command->  docker run -d --env MYSQL_ROOT_PASSWORD="root"  --env MYSQL_DATABASE="dockerLearnDatabase" --name mysqldb   MySQL

    11.2.3: Set the IP address of the database container in the project’s database connection URL in place of localhost To get the IP address and other details of the container, use the following command: docker inspect <container_name>
     Set the Environment Variable in the Dockerfile: Add the following line to the Dockerfile to set the database host IP address as an environment 
        variable:
         ENV DB_HOST=172.17.0.3

*  Setting Up the Database Connection URL in application.properties

spring.datasource.url=jdbc:mysql://${DB_HOST:localhost}:3306/dockerLearnDatabase

* Note- Data will remain intact in the database even if the database container is removed, as long as the database is backed by a persistent volume.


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


# 6. docker command:
6.1 Create image Using Command:    docker build -t myimg:01  {dot}

 -t myimg:01 -> -t is used for tagging, which allows naming and versioning the image. myimg is the name of the image, and 01 is the version of the image.

6.2 delete the image using command- docker rmi <imageName:versinId or imageId>

6.3. Print the  all image using command:   docker image ls or docker images

6.4  change the docker image name using command->  docker tag {imageName:verionId or imageId }  { newImageName:versionId}






# 12. Create  Docker network:-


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


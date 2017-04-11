### Docker command
* docker ps : shows only currently running containers.
* docker ps -a : list all docker containers.
* docker images : lists all the images on your local system
* docker build -t docker-whale : command reads the Dockerfile in the current directory and processes its instructions one by one to build an image called docker-whale on your local machine.
* docker tag 7d9495d03763 maryatdocker/docker-whale:latest : 
* docker login : Before you can push the image to Docker Hub, you need to log in
* docker push : Push your tagged image to Docker Hub
* docker rmi -f 7d9495d03763 : Remove image. You can refer to an image by its ID or its name. 
* docker run yourusername/docker-whale :  pull and run the docker-whale image, substituting your Docker Hub username.
* 
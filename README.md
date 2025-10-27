#  TP1 Docker – Exercise 1: Discovering Docker

##  Objective
This exercise introduces the **basic Docker commands** and helps understand the difference between an **image** and a **container**.

##  Steps Performed

###   1 : Verify Docker installation
```bash
docker --version
docker info
```
![e1](./images/e1.png)
Docker Desktop is installed correctly, and the Docker daemon is running.
### 2 :Run your first container
```bash
docker run hello-world
```
**run**downloads the hello-world image (if not already present) and runs a container based on it.
![e2](./images/e2.png)
###  3 : Download an image without running it
```bash
docker pull nginx:alpine
```
**pull** only downloads the nginx image, specifically the lightweight alpine version.
![e3](./images/e3.png)
###  4 : List all images
```bash
docker images
```
![e4](./images/e4.png)
### 5 : Run an NGINX container on port 8080
```bash
docker run -d -p 8080:80 --name mynginx nginx:alpine
```
-  **-d** : detached mode (run in the background)

-  **-p** : maps port 8080 on your host to port 80 inside the container

-  **--name** : assigns a custom name to the container
![e5](./images/e5.png)
### 6 : Verification using a web browser
![e6](./images/e6.png)
### 7: Check container logs
```bash
docker logs mynginx
```
![e7](./images/e7.png)
### 8 : List all containers
```bash
docker ps -a
```
![e8](./images/e8.png)
### 9: Stop and remove the container
```bash
docker stop mynginx
docker rm mynginx
```
![e9](./images/e9.png)
### 10 : Clean up unused images
```bash
docker image prune -a
```
### Reflection Questions
####  What is the difference between an image and a container?
- An image is a static template or blueprint used to create containers.
- A container is a running instance of that image — like an object created from a class in programming.

#### Why use the -d option?
- To run the container in the background without blocking your terminal.

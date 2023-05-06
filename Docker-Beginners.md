## Why Docker?
- We are using docker to run our multiple apps which have different apps and dependencies on the same OS.

***

## Docker Architecture
![Docker_1](https://user-images.githubusercontent.com/131476637/236394424-6738f0fd-ae04-4014-a5f6-b64e47a5c73d.png)

- As you can see in the architecture there is underlying hardware infrastructure
- On that we have installed one OS
- On that OS we have installed the Docker
- In that Docker host we have created the different containers, each container has its own app and dependencies.
- So now we can run the different apps in a different container with its apps and dependencies on a single OS.

***
## Docker V/S Virtual Machine

![container_vs_VM](https://user-images.githubusercontent.com/131476637/236395333-d9ee9692-aad7-477e-97b9-45504e99b003.png)

![difference](https://user-images.githubusercontent.com/131476637/236404708-c2bae67d-e9ab-4104-a92e-f5bab814d253.png)


***
## Container and Virtual Machine

![container_and_VM](https://user-images.githubusercontent.com/131476637/236404876-632c65b6-281d-4b1a-b56f-87c1e84276f3.png)

- As you can see in the image in a large organization for 1000 containers we need 100s of docker, so they are using both technologies to get 
  the advantage of both the technology.
- For VM we can use multiple OS on single hardware and from docker we can run different applications with different containers on a single OS.

***

## Container vs Image
![container_vs_Image](https://user-images.githubusercontent.com/131476637/236409115-2f170e54-dc37-4933-a2c5-a1187c5713a1.png)

- Image is a template or a packet just like a VM template which is used to create one or more containers.
- Containers running instances of images that are isolated having their own environment and set of processes.
- As we mentioned earlier there are so many products dockerized already.
- If you couldn't find any image you want then you can create your own image and push it to the docker hub and make it available for 
  the public.

***
## Docker in DevOps -

- Developer provides a build to the Operation team install on the production environment with a set of instructions like how to install the 
  host. what prerequisites should be installed before installing the build or how to resolve the dependencies.
- As the operation team has not built the app on their own they might do some mistakes in the installation or also when any hidden issues  
  came they need to work with the developer to resolve it.
- So what docker helps in this is the developer creates one docker file and makes an image of it then gives it to the Ops team and they can 
  install it as it is.  It will work the same as it is working on the dev environment as the ops team hasn't made any changes in it.
- This gives a guarantee that the image will work the same way in any docker.
- So like this way developer and operation teams work hand in hand and it is called the DevOps team.

***

## Install Docker

- you can install the docker by using the below URL - 
 
  URL - https://docs.docker.com/engine/install/

- You just need to select the OS on which you want to install the docker.

***
## Docker Command
1. docker run

![how_it_done](https://user-images.githubusercontent.com/131476637/236405609-3e806caf-b354-43c2-95ec-304477a1ebbb.png)

- In docker, there is multiple dockerized images are stored on the docker hub so we do not need to install any application or software.
- We can access any application by the docker run command with the image name.
- So once we run the docker run command it will first check into the local repository if the image is there or not and it's not 
  found then it will go to the docker hub and bring the image and run it.
- It will happen only once when we run the image the first time, then it will get from the local storage.
- you can download the same instance multiple times and it will work as a redundant instance or load balancer.
- We can install/run any instances by the docker run command.

2. docker pull image_name -- By using this command the image will not run it is just downloaded to the local storage from the docker hub.
3. docker ps  -- This command will list out all the running containers and some basic information of it.
4. docker ps -a -- This command will list our all the containers which are not running with some basic information of it
5. docker stop container_name/id -- This command will stop the running container.
6. docker start container_name/id -- This will start the container which is existed.
7. docker rm container_name/id  -- This command will remove the container permanently
8. docker images -- This command will list out all the imaages.
9. docker rmi image_name/id  -- This command will remove the image permanantly.

- When we run any os let's say ubuntu with docker run command and then check with 'docker ps -a' command it will show into the exceed state because 
  unlike VM containers are not meant to host the OS, as it meant to run any specific task or a process such as to host the instance of webserver or a 
  application or a DB, once the task will done it will get exceeded.

- Containers only leaves as long as the process inside it is alive, if the service inside it is stopped or crashed then the container will get stopped or 
  exceeded. This is why when you run the container with ubuntu image it will stops immediatly as inside it there is not any process is running by default

- If a image like ubuntu is not running by default then we can instruct the docker to run the process with a docker run command, for example, we can run 
  the sleep command for 5 sec as below -

  docker run ubuntu sleep 5

- So it will go to sleep for 5 sec and once the sleep command gets exceeded the container will stop.

***
## Attach and Detach with Docker run

###  Attach mode
- By default a container runs in a attach mode so when we run any command with the 'docker run' command we cannot do anything except see the output 
  until the process is not get exceeded because when the process will get exceeded only then we will get the terminal.

- if we want to run any stop container in attach mode we can run the below command -

  docker attach container_id/name

### Detach mode -
- Detach mode is used to run any app or process in background so when the process is running on same time we can also do the another task.
  
  docker run -d kodekloud/simple-webapp

- we need to use the '-d' with docker run command to run any process or image in background.

***
## Tag

- If we want to run any container with some specific things let's say with specific version we need to tag that with container.
  
  docker run redis:4.0

- here we are running redis image with it's older version 4.0. If we are not mentioning any tag docker by default run any process or image with the 
  latest tag.
- As a used we can find all the supported tag and version into docker hub. Each version has a short and long tag.

***
## Standerd input - stdin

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
### docker run

![how_it_done](https://user-images.githubusercontent.com/131476637/236405609-3e806caf-b354-43c2-95ec-304477a1ebbb.png)

- In docker, there is multiple dockerized images are stored on the docker hub so we do not need to install any application or software.
- We can access any application by the docker run command with the image name.
- So once we run the docker run command it will first check into the local repository if the image is there or not and it's not 
  found then it will go to the docker hub and bring the image and run it.
- It will happen only once when we run the image the first time, then it will get from the local storage.
- you can download the same instance multiple times and it will work as a redundant instance or load balancer.
- We can install/run any instances by the docker run command.

### docker pull
- By using this command the image will not run it is just downloaded to the local storage from the docker hub.




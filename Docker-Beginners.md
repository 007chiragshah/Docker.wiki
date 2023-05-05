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
## Docker Command
### docker run

![how_it_done](https://user-images.githubusercontent.com/131476637/236405609-3e806caf-b354-43c2-95ec-304477a1ebbb.png)

- In docker, there is multiple dockerized images are stored on the docker hub so we do not need to install any application or software.
- We can access any application by the docker run command with instance/container name.
- So once we run the docker run the command it will first check into the local repository if the instance is there or not and it's not 
  found then it will go to the docker hub and bring the instance and run it.
- It will happen only once when we install the instance the first time, then it will get from the local storage.
- you can download the same instance multiple times and it will work as a redundant instance or load balancer.
- We can install/run any instances by the docker run command.

***

## 


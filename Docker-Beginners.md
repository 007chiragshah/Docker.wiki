## Why Docker?
- We are using docker to run our multiple apps which have different apps and dependencies on the same OS.
- Suppose we are making one web application in which we need different components like a webserver node JS, databases like MongoDB, messaging tool like 
  reddis, and orchestration like Ansible.
- So each of these components has its own dependencies and it's possible that all or not compatible with the running OS so we need to find the OS which 
  is compatible with each of these components or do we need to install the tools version which is supported to OS.
- Then if something changed then we had to go through the same process of checking the compatibility between these various components and the 
  underlying infrastructure.  
- If any new developer is onboarded we found it very difficult to set up a new environment. The new developer had to follow a large set of instructions 
  and run hundreds of commands to finally set up their environments. They have to make sure they are using the right OS, and the right version of each 
  of these components, and each developer had to set all that up by himself each time.
- We have different environments for development, testing, and production, and each developer is comfortable with different OS so we could not be 
  guaranteed that the application we are building will behave the same in different environments.
- So all of this made our life in developing, building, and shipping the application really difficult.
- So we need something that could help us with the compatibility issue. Something that would allow us to modify or change these components without 
  affecting the other components and even modifying the underlying OS.

  ![docker](https://github.com/007chiragshah/Kubernetes/assets/131476637/f787c7c3-d1ec-4812-af54-bb9e5062b44d)

- Here Docker comes into the picture, So with Docker, we are able to run different applications in different containers with their own library and 
  dependencies on the same VM or OS.
- Now we only need to make a docker configuration only once and then any developer can now be started by simply running the docker run command.
- No matter what underlying OS is running all they need to confirm is docker is installed on it.

### Now what are containers?
- Containers are completely isolated environments with their own processes or services, their own network 
  interfaces, and their own mounts just like the VM except they all share the same OS kernel.

![containers](https://github.com/007chiragshah/Kubernetes/assets/131476637/441e99f9-e69b-4384-91ee-bac7bc01c69a)

- There are different types of containers like LXC, LXD, LXCFS, etc. Docker utilizes LXC containers.
- setting up the containers is very difficult as they are at a low level but the docker provides some powerful tools that make setting up this container 
  very easy for end users like us.

### How docker Works?
- To understand this first we need to understand some basic concepts of the OS.
- If you see OS like Ubuntu, Linux, Fedora, etc. they all consist of 2 things, 1. OS kernel, and 2. set of software.
- OS Kernal is responsible for interacting with the underlying hardware while the OS kernel remains the same which is Linux in this case. It's the 
  software above this that makes these OS different.
- So we have a common Linux kernel shared across all OS and some custom software that differentiates OS from each other.

### Sharing the kernel
 
![sharing the kernal](https://github.com/007chiragshah/Kubernetes/assets/131476637/9e4e1c2e-8193-4f06-aae9-1802bff15a83)

- Suppose we have Ubuntu OS with docker installed in it. Docker can run any flavor of OS on top of it as long as they are based on the same kernel in 
  this case it is Linux.
- Each docker container only has additional software that makes this OS different & docker is utilizing the underline Kernal of the docker host which 
  will work with all the OS above.
- So here which OS is not sharing the same kernel as Windows, so we cannot run the Windows-based container on the docker which has Linux as the kernel 
  for this, we need a docker installed on a Windows server.
- when you installed the docker on a Windows machine and run the software or a kernel that is Linux-based then in actuality you are not running that on a 
  Windows machine but you are running it in a VM that has the Linux-based kernel.
- So it's not a disadvantage that we cannot run the different kernels on a single OS because unlike hypervisor docker is not meant to virtualize and run 
  different OS and kernels on the same system. The main purpose of docker is to containerize the application and ship them and run them.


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
- So once we run the docker run the command it will first check into the local repository if the image is there or not and it's not 
  found then it will go to the docker hub and bring the image and run it.
- It will happen only once when we run the image the first time, then it will get from the local storage.
- you can download the same instance multiple times and it will work as a redundant instance or load balancer.
- We can install/run any instances by the docker run command.

 2. docker pull image_name -- By using this command the image will not run it is just downloaded to the local storage from the docker hub.
 3. docker ps  -- This command will list out all the running containers and some basic information about them.
 4. docker ps -a -- This command will list out all the containers which are not running with some basic information about it
 5. docker stop container_name/id -- This command will stop the running container.
 6. docker start container_name/id -- This will start the container which is existed.
 7. docker rm container_name/id  -- This command will remove the container permanently
 8. docker images -- This command will list out all the images.
 9. docker rmi image_name/id  -- This command will remove the image permanently.
10. docker run -it ubuntu /bin/bash  -- It will land you into the container
    Note: if you want to come out from the container and want that container runs in the background then you can press 'ctrl+pq', it will 
          take you out of the container but it will still run in the background 

### New way of running the commands
- As there were lots of docker commands so they have made the directory for commands which you can see by the 'docker --help' command

![docker_command](https://user-images.githubusercontent.com/131476637/236745356-a684a144-1d9e-4a7e-b36c-4f864e01d2b2.png)

- Here you can see we have gotten the parent command, and child commands and also got the global option.
- with a combination of these we can run any command easily, for example -
   docker container(from parent) ls(from chile)

11. docker container ls -aq -- This will list out the id of all the containers
12. docker container rm $(docker container ls -aq) -- This will remove all the containers together
13. docker container inspect container_name/id -- this will use to check all the details related container like path,network,ip,name,etc
14. docker container log container_name/id -- To check the container logs
15. docker container stats -- To check the CPU/Memory etc information of the containers
16. docker container top container_name/id -- to check the process of container
17. docker container rename container_name/id new_name -- It is used to rename the container name
18. docker container wait container_name/id -- This will wait container to stop and once it stops it will give you the exit status of that container
19. docker container kill container_name/id -- This will kill the container
20. docker container pause container_name/id -- This will pause the container, same verify by checking the status and once it pause you can not access it 
                                                from browser
21. docker container unpause container_name/id -- it's vice versa of docker pause
22. docker container praun -f -- This will delete all the containers which are not in use, -f is used to give by default yes to permission
23. docker container port container_name/id -- it will give you the information of the port of that particular container.
24. docker create container image_name -- It will create the container only and will see its status as created
25. docker container diff container_id/name -- It will show what changes happened in that container c= Some file created, A=some file was added,  
                                              d=some file is deleted
26. docker container cp source container_id:/dest_path/  -- It will copy the files and folder from the local system to the docker
27. docker container export container_id/name > my_container.tar  #here you can give any name or path on which you want to save it with '.tar' extension.
                                                                #here we also can use '-o-' instaed of '>' sign.
28. docker image import my_container.tar my_container  #here we have imported the tar file and at the end, we have given the name.
29. docker image rm -f image_name  -- Remove the image 
30. docker image ls --formaat '{{.ID}} , {{.Repository}} - {{.Tag}}'  -- To get the formatted output
31. docker container commit --author "Chirag Shah" -m "This is test commit" container_id Image_name  -- To get the image from running container
32. docker image save image_name > image_name_you_want_to_give.tar  #to save the image in local system
33. docker image load < image_name.tar   #To load the image from local system
34. docker image build -t image_name Path_Dockerfile -- This command is to build an image from docker file
35. docker image tag image_name account_name/tag_name  --To give the tag name
36. docker image history jenkins -- to check the history of that image
37. docker volume create Vol_name_want_create -- It will create the volume
38. docker volume inspect -- to check the details of that volume
39. docker run container_name network_name'  -- To change the network
***
## docker container life

- When we run any os let's say ubuntu with the docker run command and then check with the 'docker ps -a' command it will show into the exceed state because 
  unlike VM containers are not meant to host the OS, as it meant to run any specific task or process such as to host the instance of a web server or an application or a DB, once the task will be done it will get exceeded.

- Containers only leave as long as the process inside it is alive, if the service inside it is stopped or crashed then the container will get stopped or 
  exceeded. This is why when you run the container with Ubuntu image it will stop immediately as inside it there is not any process is running by default

- If an image like ubuntu is not running by default then we can instruct the docker to run the process with a docker run command, for example, we can run 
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
- Detach mode is used to run any app or process in the background so when the process is running at the same time we can also do another task.
  
  docker run -d kodekloud/simple-webapp

- we need to use the '-d' with the docker run command to run any process or image in the background.

***
## Tag

- If we want to run any container with some specific things let's say with a specific version we need to tag that with the container.
  
  docker run redis:4.0

- here we are running Redis image with its older version 4.0. If we are not mentioning any tag docker by default run any process or image with the 
  latest tag.
- As a user, we can find all the supported tags and versions in the docker hub. Each version has a short and long tag.

***
## Inspect Container

![inspect_container](https://user-images.githubusercontent.com/131476637/236749851-6f5b280c-82f4-4cad-a509-a193728ce2e3.png)

- We need to run 'docker container inspect container_name/id' in this case we check for Ubuntu and will see all the details related to 
  ubuntu we can see as shown in the above image.

***

## What going on inside the container

- We can check the logs of the container by using the command 'docker container log container_name/id'.
- We can check the process of the particular container by command 'docker container top container_name/id'.
- Also if we have multiple instances and if we want to check the stats of it we can run the command 'docker container stats'.

***
## Standard Input - stdin

***

## Port Mapping

![port_maping](https://user-images.githubusercontent.com/131476637/236807720-43b43d6a-49fa-464c-a0bc-fc930a40949d.png)

- When we run the containerized web app we can see that server is running but how the user will access the application? Forex, if my-app is listening on 
  port 5000 so I can access the app on port 5000 but what ip I need to access it from a web browser?

- We need to use the IP of the docker container, as every container gets the IP assigned by default and in this case IP is 172.17.0.2.

- This is the internal IP but it is only accessible within the docker host by simply writing in the browser - http://172.17.0.2:5000

- Users outside of the network is not able to access this IP. For this, we need to use the IP of the docker host which is 192.168.1.5 in this case but 
  for this, we also need to bind the port of the inside docker container to the free port of the docker host.

- for example, if we need to use the free port 5000 of the docker host then we need to bind that port with the port 80 of the container using '-p' option 
  in the run command, so all the requests on port 5000 will be diverted to port 80.
 
  docker run -p 80:5000 kodekcloud/simple-webapp

- In this way, we can bind the multiple instances with the docker host, But we cannot bind the instance on the same port which is already used.

***
## Activity with the docker instances

- docker container attach container_name/id
- docker container stop container_id/name
- docker container wait container_name/id -- This will wait for the container to stop and once it stops it will give you the exit status of that container
- docker container kill container_name/id -- This will kill the container
- docker container pause container_name/id -- This will pause the container, same verify by checking the status and once it pause you can not access it 
                                              from browser.
- docker container unpause container_name/id -- it's viceversa of docker pause
- docker container praun -f -- This will delete all the containers which are not in use, -f is used to give by default yes to permission
- docker container port container_name/id -- it will give you the information of the port of that particular container.

***
## Container Create, Container Diff, Copy the file to the container

- docker create container image_name -- It will create the container only and will see its status as created
- docker container diff container_id/name -- It will show what changes happened in that container c= Some file created, A=some file was added,  
                                              d=some file is deleted
- docker container cp source container_id:/dest_path/  -- It will copy the files and folder from local system to docker

***
## Export/Import The container
- If we have installed any software or created any docker files in any container and if we need to give that container to anyone we can export it with 
  tar and can give to anyone

  docker container export container_id/name > my_container.tar  #here you can give any name or path on which you want to save it with '.tar' extension.
                                                                #here we also can use '-o-' instaed of '>' sign.

- Now if we want to import any container we need to import it as an image with the below command
  
   docker image import my_container.tar my_container  #here we have imported the tar file and at the end, we have given the name.

***
## Image from running container

- If we want to create an image from a running container we can do that by using the below command

  docker container commit --author "Chirag Shah" -m "This is test commit" container_id Image_name

- Explanation
  1. docker container commit -- It is used to create an image
  2. --author -- this is used to provide the author's name beside it, it's an optional
  3. -m -- this is used to give the message
  4. container_id  -- provide the container id from which we want to create an image
  5. Image_name -- provide an image name you want to give

- once it is done you can check by first deleting that running container then creating a container and entering into that container and checking.

***
## How to push image on docker hub, image tag, image pull, docker login
### Docker pull with tag
- To check if the image is officially available or not on the docker hub you can simply log in to the docker hub, search the image name then go into that 
  the image you can see the details below

![Image_on_docker_hub](https://github.com/007chiragshah/Docker/assets/131476637/189ae577-300b-48c0-b564-cdf939d68946)

- You can see that we can see the pull command for that image, the Supported version of that image, etc
- Command: docker pull ubuntu:18.04   --Here we have used the 18:04 as a tag because by default it will pull the latest one so tag will used for this

### How to give the tag to the image
- You can tag the image by using the below command
- command: docker image tag image_name account_name/tag_name
- Explanation - 
  1. docker image tag -- this command used to tag the image
  2. image_name - give the image name you want to tag
  3. account_name - account name of you docker hub account
  4. tag_name - Give any name you want to give as a tag

### Push Image to Docker Hub
- If you don't find the image you want you can create your image and then push it to the docker hun for making it publically available.
- First, you need to log in to the docker hub by below command -
- command: docker login
- Once you run the above command it will ask you for the username and password
- once you successfully log in then run the below command to push your image
- command: docker push 007chiragshah/tag_image_name

![docker_push](https://github.com/007chiragshah/Docker/assets/131476637/ad9a3bd7-e38b-48d4-859c-b5d26536c651)

- As you can see in the above image our image is successfully pushed to the docker hub
- Same you can varify by login to hub.docker.com

***
## Play With Image
### formatted output
- We can format the output we want by using the format in the docker command
  command: docker image ls --formaat '{{.ID}} , {{.Repository}} - {{.Tag}}'
- Explanation:
  1. --formate is used to format the output
  2. Here we need to mention the details we need in output in {{.Column_we_want}} between ''
  3. Separator we can use any here I have used 2 between the first two columns ',' and between the 2nd and third '-'

  ![formate_image](https://github.com/007chiragshah/Docker/assets/131476637/8f601623-8c89-4c27-b613-58c6404eef4f)

### History of the image
- We can get the history of the image by the below command
  command: docker image history Jenkins
  
  ![history_image](https://github.com/007chiragshah/Docker/assets/131476637/a1951f95-5c54-4f85-89bd-c65a1ddf2fc5)

 ### Untag and remove the image
- We can untag and remove the image by the below command
  docker image rm -f image_name
  #or docker rmi image:tag

***
## Docker save/docker load 
- To save and load the image use the below command
  docker image save image_name > image_name_you_want_to_give.tar  #to save the image in the local system
  docker image load < image_name.tar   #To load the image from the local system

***
## Difference between Export & save and Import & Load
- The main difference between save and Export is when we say docker image save without mentioning the tag it will save all the images of the same name, 
  let's say we have downloaded an Ubuntu image with different versions 18.04, 20.04, etc so when we run the command 'docker save ubuntu' instead of  
  'docker saves ubuntu:18.04' or any specific version will save all the files with the name ubuntu. When we run the command 'docker container import 
  container_name/id it will only save the data of the image they made off.
- The vice versa for Import & load.

***
## Dockerfile, Docker Image, and Layered Architecture of Docker

### Dockerfile
- Dockerfile is a text file written in a specific format that a docker can understand if is an instruction and argument format.
- Dockerfile should be saved as 'Dockerfile', this is because if you save the file with any other name you need to specify that name while building the 
  image with the flag '-f' but with this name you no need to mention that as docker will automatically search for this file.

![DockerFile](https://github.com/007chiragshah/Docker/assets/131476637/208ffba3-dc42-4ba8-b8de-8ebf45738552)

- As you can see in the docker file everything on the left is an instruction. Each of these will instruct the docker to perform some specific actions 
  while creating the image.
- Everything on a right is an argument of that instruction.
- Every docker image is the base of another image, it is either the OS image or the image which is created before. We can find the official releases of 
  the OS on the docker hub.
- It's important to note that every docker file must start with the From instruction. The run will instruct the docker to run particular command to those 
  base images. So the apt will get updated and install all the dependencies.
- Copy will copy the code from the local system to the docker image.
- Entrypoint allows us to specify the command that will be run on the ### image of a container.

### Docker Image

- In this case, we will go to containerize an application which is a simple web app that we have built.
- Before creating the image first we need to understand what we are containerizing or what application we are creating an image for & how the app is 
  built.

![My_Own_Image](https://github.com/007chiragshah/Docker/assets/131476637/cc0435c4-1fad-44ab-ab16-8c84f94cb3b4)

- Need to write down the steps requires in a command order.
- Image for a simple web application.
- Steps: 
    1. OS - Ubuntu
    2. Update apt repo
    3. Install dependencies using apt
    4. Install Python dependencies using pip
    5. Copy the source code to /opt folder
    6. Run the web service using the flask command
- Now we have these instructions so based on this we will create a docker file named Dockerfile.
- Once the file is created then write down the instruction to set up the app.
- Once it is done, build the docker file by using the docker build command with the docker file as input as well as the tag name.
  docker image build -f dockerfile_name -t app_name path_of_directory
  Ex - docker image build -f Ubuntu_file -t my-webapp .  -- For different docker file names, here '.' is saying the current directory
  Ex - docker image build -t my-app .   -- For the docker file name as 'Dockerfile', here '.' is saying the current directory
- This will create an image on your local system. Make sure this image is ### available publically on the docker hub
  docker push chirag/my-web-app

### Layered Architecture

![Layered Architecture](https://github.com/007chiragshah/Docker/assets/131476637/802a85b6-74d3-4760-8cb2-6dc6a98ad1b9)

- We have specified the instruction in a docker file, so while creating the image each instruction will create the layer in the image with just a change 
  from the previous layer.
- Each layer is followed by another layer and only stored the changes from the previous layer. The same is specified in the size as well.
- We can see all this we run the docker history command followed by the image name as shown in an image.

### Docker build output

![Docker_Build_output](https://github.com/007chiragshah/Docker/assets/131476637/4181c476-17d5-46d6-8bb9-128019a97106)

- When we run the docker build command we could see that it creates various steps in the output of each task.
- All the layers build the cache so the layered architecture will help you to start from that particular step from it fails in case or also if you add 
  the new steps you no need to start all over again, it just updates the newly added steps.

### Failure

![failure](https://github.com/007chiragshah/Docker/assets/131476637/afb0091f-18fe-4240-bc6b-ca7b38a97c3a)

- For example, if we run the docker file and it fails at layer 3 and once we fixed the issue and restart then it will run the build from layer 3 by 
  getting the information from the cache, so it will run the build where it failed.
- Same is true if you want to add some additional tasks to your docker file.
- This way rebuilding your image is faster as docker doesn't have to build all over again.
- This will be helpful when you update your source code as it may change more frequently, so only layers above the updated layer need to be built.

***
## Dockerfile (Label, Run, Env, Workdir)
- We can mention the label in the docker file like name, email, any information etc as shown in the below image.

![dockerfile_label](https://github.com/007chiragshah/Docker/assets/131476637/7bcc23b7-2b71-47d4-8e76-0a65c6555c0a)

![Inspect_Label](https://github.com/007chiragshah/Docker/assets/131476637/21cada8d-8764-4423-b523-c2065389dfda)

- Once we are done then save the file then build the image and then inspect the image then you can see the labels in inspect output as below.
- We can also assign the environment variable in the docker file. The benefit of environment variable is we can change the value by runnig the docker run 
  command with '-e' flag without opening the file.

![Environment_variable](https://github.com/007chiragshah/Docker/assets/131476637/1e7395b8-8857-474a-b070-e491437d7c08)

- We can check the environment variable by running the command 'env' in the container host.
- We can change the working directory by using 'WORKDIR /directory_name' in the docker file, by default Working directory is root.

***
## CMD v/s Entry Point

### CMD

- Let's take a simple scenario, say we have to run the docker container from the Ubuntu image.
- When we run the docker run ubuntu command, it will run ubuntu and exceeds immediately. It is because the container not meant to host the OS, it meant 
  to host some app, processes, etc.
- Container leaves as long as the process leaves in it, once the process stops or exceeded inside the container, the container will exceed too.
- So when you check the docker file of the nginx so you can see there is a process defined with the command as shown in the below image.
- It is CMD["nginx"] for nginx and CMD["mysqld"] for mysql.

 ![CMD_in_Dockerfile](https://github.com/007chiragshah/Docker/assets/131476637/b2863ccc-9e1a-4e11-8c51-2c5bad5d1546)

- Now what we will try to do is run the plain Ubuntu image in which you can see that CMD["bash"] for this file.
- Now bash is not really a process like a web server or a DB server, it is a shell that listens to the input from the terminal so when it's not find the 
  terminal exceeds.
- Now what if we want to change the command from bash to "sleep 5" then we can do it as "docker run ubuntu sleep 5" where sleep 5 is the new command but 
  this way we cannot store the command permanently.
- So we will create our own image as below -

  ![CMD_Image](https://github.com/007chiragshah/Docker/assets/131476637/38029740-91bb-48b2-a224-238c737e8ad7)

- Now we will build and run the image file & it will give the same result as "docker run ubuntu sleep 5".
- As shown in the image we can write the command in 2 ways. This command is in JSON format so remember that the first parameter always be executable in 
  this case it is "sleep".
- Make a note that if we have written two CMD commands in Dockerfile then the last will be executed and the first will be run and exceeded immediately.

### Entry point
- Now what if we want to change the seconds for sleep from 5 to 10 then we need to run "docker run ubuntu-sleeper sleep 10" as shown in the image but it 
  will be awkward as for the sleeper image we need to mention the whole command "sleep 10" What if we only need to write it as "docker run ubuntu 10".
- This is the place where the entry point comes to the picture. So we can write in a docker file as shown in the below image

  ![docker_entry_point](https://github.com/007chiragshah/Docker/assets/131476637/7ebbfa26-e321-471c-b1e3-b26496774d04)

- So this is the difference between CMD and Entrypoint, In CMD when we run the image with an additional command it will change the whole from "sleep 5" 
  to "sleep 10" while with the entry point, only the operand needs to change and will add a new operand with the command "sleep".

### Entrypoint and CMD

- What if in the entry point if the user runs the command as 'docker run ubuntu' means without operand then we will get an error in this case we need to 
  specify both 'Entrypoint" and "CMD" in the docker file. So if the user missed mentioning the operand while running the docker run command it will take 
  the value from CMD and will add to the command from Entrypoint.

  ![Entry_With_CMD](https://github.com/007chiragshah/Docker/assets/131476637/bc9a7feb-fe18-4e5c-a8df-c21f053ac362)

- If we specify the operand while running the docker run command then it will overwrite the CMD value. But remember to make this happen we need to 
  mention Entrypoint and CMD in JSON format.

***

## Expose ports in Dockerfile

- We can directly expose the ports of services within the docker file as below-
  EXPOSE 80
- So by mentioning this in the docker file it will expose that port on you machine port so whenever we make the request on the machine port it will redirect 
  it to the container.
- For example, the port is exposed on Machine's port 32789, so when we make a request for ssh on port 32789 it will land you in the container.
- We can expose the multiple ports by space separated as below
  EXPOSE 80 22

***
## Docker Storage
### File System
- First, we understand the file system of the docker container.
- A new installed container creates the folder architecture at /var/lib/docker.
- We have multiple folders in it like aufs, container, images, etc. where it stores all the data by default like all files related to container will 
  stored in the container, all files related to images are stored in the image folder.
- Any volume created by the docker container will created under the volume folder.

### Layered Architecture
   
![storage](https://github.com/007chiragshah/Docker/assets/131476637/c2d324b6-ed74-4c2c-9523-74110fb84949)

- We have specified the instruction in a docker file, so while creating the image each instruction will create the layer in the image with just a change 
  from the previous layer.
- Each layer is followed by another layer and only stored the changes from the previous layer. The same is specified in the size as well.
- We can see all this we run the docker history command followed by the image name as shown in an image.
- We have one app and layers are created as you can see in the image, now if we create the another image same as the previous one with just a change of 
  the source code then when we build the image it will not create the first 3 layers as it is the same as the previous one and only creates the last 2 
  layers, where we made the changes, are the source code and entry point. Same you can verify its memory size as shown in the image.
- This way images are built fast and also save disk space.
- Same will be helpful when we rebuilt the application, it will use the previous layers and will built only updated layers.

 ![Image_Container_Layers](https://github.com/007chiragshah/Docker/assets/131476637/a60b3ae9-07ec-4196-b910-4b9a911f1056)

- Image layers are created when we first run the docker built command to create an image. Once we built the image completely we cannot modify anything in 
  it as it is readable layers only and if we want to make some changes we need to rebuild the image./
- When we run the 'docker container run' commands based on that image then it will create the new layers called container layer above the image layers 
  and this layer is readable and writable.
- It stores the data of the container such as log files used by the app, temp files used by the container, and any file which is modified by the user.
- The life of this layer is until the container lives when the container destroys the data of this layer and the layer itself gets destroyed.
- Same image layer is shared among the different container which is created from that image. When we create any file say temp.txt in the container it 
  will be stored in the container layer.
- As discussed earlier the image layer is readable only and the source code is part of the image layer so what if want to make the change in the source 
  code of that image layer which is shared among the different containers is this possible ???? and the answer is yes when we make any changes in the 
  source so before saving the container creates a copy of it and stored it in the container layer so the modified source code is saved in the container 
  layer and it is called copy on write mechanism.
  
  ![copy_on_write](https://github.com/007chiragshah/Docker/assets/131476637/1c02164c-5c74-4324-b631-e77aa3fd0e9b)

- The image layer is readable only so we cannot make any modifications in the image layer so it will remain the same all the time until we rebuild the 
  image.
- What if the container gets crashed or destroyed then all the modifications we did, the temp files all the data will also be gone.

### Volumes
- To persist the data we need to do the mapping of the volume.
- Suppose we are running the mysql and after some work the container got crashed then our data also will lost, so what we need to do is to map the mysql 
  directory with the directory of the local host.
- To do so we first need to create the mysql_volume directory with the help of "docker volume create" command.
  docker volume create data_volume
- Then we can mount the sql directory.
  docker run -v data_vol:/var/lib/mysql mysql
- So the data which is in /var/lib/mysql will same replicate to data_vol so if the container got trashed our data will be safe.
  
 ![volume](https://github.com/007chiragshah/Docker/assets/131476637/7bf59e00-f9eb-4a5d-a361-988f1213d2d3)

- There is 2 types of maping: 1. Volume Maping and 2. Bind Maping
  
  1. Volume Maping:
    - What if we didn't run docker volumer create command and directly run the volume maping command then docker will automatically create the directory 
      and mount it unde /var/lib/docker/volume and map it with mysql.
    - This is called volume maping as it will mount the mysql with the default volume.

  2. Bind Maping:
    - If we don't want to map the mysql with the default directory and want to map it will directory from any other location then we need to provide the 
      complete path with 'docker mount -v' command. 
    - This is called bind maping as we can map the directory from any location with the mysql.

- Now days '-v' is becaoume the old way to mount the directory, now '--mount' option is in use as it will give you the proper keys=value format while 
  mounting the volume.
  docker run \ --mount type=bind,source=/data/mysql,target=/var/lib/mysql  mysql

### Storage Drivers
- Docker uses storage drives to enable layered architecture. It is responsible for copying, moving files, mapping volumes, etc.
- One of the common storage drivers is:
  1. AUFS, 
  2. ZFS, 
  3. BTRFS, 
  4. Device mapper,
  5. Overlay
  6. Overlay2
- The selection of these storage drivers is dependent on the underline OS used. For example, for Ubuntu default storage driver is AUFS whre as this storage driver is not available on other OS like Fedora and cent os. In that, Device-mapper is the better option.
- Docker will choose the best storage driver availability based on the operating system.
- Different storage drives also provide different performance, stability, and characteristics.

***
## Networking

![default_network](https://github.com/007chiragshah/Docker/assets/131476637/e2a80159-c8c6-4469-8e9f-aead45e04245)

- By default, there are 3 networks in docker: 1. Bridge Network, 2. Host NEtwork, and 3. None Network.
- When we create the docker container it creates the by default 3 networks mentioned above.
- By default containers are attached to the bridge network, which can get by 'docker run container_name' command and if we want to change the network we 
  can do it by running 'docker run container_name network_name'.

### Bridge Network:
- It is a private internal network created by docker on the host. All containers are attached to this network by default.
- All the containers get the internal IP in the range of 172.17.0. series.
- So the containers which are assigned to the same network can access each other by calling their internal IP if required.
- To access any of these containers from outside the network map the port of this container to the port of the docker host as we have seen in port 
  mapping.

### Host Network:
- Another way to access the container externally is to associate the container with the host network.
- This takes out any network isolation between the docker host and the docker container. Meaning if we run the web app on port 5000 then it will be 
  accessible on the same port externally automatically without requiring any port mapping as the web container uses the host network.
- It also means that unlike before you cannot run multiple applications on the same host as the ports are common for container and host.

### None Network:
- With this network containers are not attached to any network and not be able to access the other container and external network as well. 

### User-Defined Network:
- Default network containers are having the IP series 172.17.0, so all containers are associated with the default network and able to communicate with 
  each other.
- But what if we want to isolate the networks as 2 containers are on the 172.17 series and the other 2 are on the 182.18 series as by default docker only 
  creates one internal bridge network.
- We can create our own internal network by command 'docker network create -d bridge -subnet 182.18.0.0/16 custom-isolated-network'
 
 ![user_defined_network](https://github.com/007chiragshah/Docker/assets/131476637/57fda8fd-d665-44bf-887c-0a6b50ca7280)

- Now run the 'docker network ls' command to list all the networks.

### Inspect Network:
- We can inspect the network by using the command 'docker inspect network network_name'.

### Enable DNS:
- Containers can also reach each other by using their names.
- For example, mysql and the webserver are running on the same node.

  ![DNS](https://github.com/007chiragshah/Docker/assets/131476637/1ecb177a-506e-45be-bd6a-e42c72475088)

- One way to connect the containers is by using their IP but it's not ideal as it is not guaranteed that the container will get the same IP on the system 
  reboot.
- The right way to use the container name and all containers in the docker can resolve each other by using their names.
- Docker has a built-in DNS server that helps containers to resolve each other by their names.
- DNS is by default enabled in customer-created networks.
- By default DNS server will run on a 127.0.0.11

### Network connect/disconnect
- When we create the container by default it is attached to one network which is a bridge. 
- So now I have created one customer network named test and I want that container also attach to this network.
- So we can connect or disconnect the network as below:
  docker network connect network_name container_id
  docker network disconnect network_name container_id

### How does docker implement networking?
- One technology behind it that cover the container isolated within the host. Docker uses the network namespace that creates a separate namespace for 
  each container & then it uses the virtual ethernet pairs to connect containers together.

### Network rm and prune
- We can remove and prune the network but take note that we can only remove and prune the network which customer networks.
  1. docker network rm network_name  --- Removes that particular network 
  2. docker network prune -- Removes all the custom networks

***
## Docker Registry
### Insecure
- If we created a new image and if we push that image it goes to the docker hub repository by default.
- If you want that image pushed to the local repository that you have created then it will be available locally.
- For that you need to create the registry locally or when you run the below command it will automatically create the registry.
- To achieve that you need to perform below steps:
  1. pull the image of the registry - 'docker image pull registry'.
  2. create the container from that registry image and host that container to port 5000 - 
     'docker container run -d -p 5000:5000 --name simple_registry registry'
  3. Tag the image with the local IP and port that you want to push to the local registry - 'docker image tag nginx:alpine localhost:5000/nginx:alpine'
  4. Now push that image as we have tagged it with the local server it will go to the local registry - 'docker image push localhost:5000/nginx
  5. Now remove the image from docker  - 'docker image rm localhost:5000/nginx'
  6. Now make internet off and pull the same image from the local registry - 'docker pull localhost:5000/nginx'
- By default, all that images push and pull from https as it has allowed our local host which is http to push and pull the image from https.
- We can verify it by tagging and pushing the image with another IP that is not in the range of 127.0.0
  'docker image tag rabbitmq 199.199.50.192:5000/rabbitmq'
  'docker image push 199.199.50.192:5000/rabbitmq'
- Once you run the docker push command it will give you the below error because the IP 199.199.50.192 is not permitted to push/pull image from https:
  "Get "https://199.199.50.192:5000/v2/": http: server gave HTTP response to HTTPS client"
- If we want that this IP can also push and pull the images from/to https then we need to make change in configuration.
- create one 'daemon.json' file at location /etc/docker/
- Do the below configuration in that json file:
  {
      "insecure-repositories" : ["199.199.50.192:5000"]
  }
- Once it is done then restart the repository by: 'service docker restart'
- Start the container of simple_registery again and then try to push the image then you will able to push the image with IP 199.199.50.192 to https ans 
  The same will be true for pulling the images.

### Secure registry
- First we need to create the directory as cert in which we will to store the certificates
- Then run the below opensssl command to create the certificates
  openssl req  -newkey rsa:4096 -nodes -sha256 -keyout certs/domain.key -x509 -days 365 -out certs/domain.crt
- press enter for every question just need to give name for fields 'Common Name' for example we have given repo.docker.local.
- So whoever want to communicate can communicate on this URL.
- Once it done we will have certs one is domain.key and the other is domain.cert in our certs forlder.
- Then we need to create one folder 'certs.d' under '/etc/docker/'.
- Then create another directory with the name we have given while creating certs and bind the port 5000 with it 'repo.docker.local:5000'.
- Then move the domain.crt from /certs/ to this directory as name 'ca.crt'.
- Then start the container 'simple-registry'
- Then run the below command:
  docker container run -d -p 5000:5000 --name secure_registry -v $(pwd)/certs/:/certs -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt -e 
  REGISTRY_HTTP_TLS_KEY=/certs/domain.key registry
- Then make the entry of the IP of your machine in to /etc/hosts for name 'repo.docker.local' to resolve the host.
- then if you try to push the image without URL 'repo.docker.local' it will give you certificate error.
- then first tag the image to this URL as: 'docker image tag image_name repo.docker.local:5000/image_name'.

### Docker Registry with Basic Authentication
- Now the issue whoever has the URL they can directly push the image to that URL as we did not have any authentication as username and password.
- So will create the username and password and assign it to url repo.docker.local
- create the directory name 'auth'.
- Now run the below command to crate the username and password
  docker container run -entrypoint htpasswd registry -bnB username password >auth/htpasswd
  Explanation:
   1. docker container run -- is to run the container
   2. -entrypoint htpasswd -- We have set the entrypoint as htpasswd so user can enter the username and password as operand
   3. registry -- Image name from which we are creating the container
   4. -bnB -- b = run in a batch mode, n = To display the output, B = to store password in encrypted mode, mode is - bcrypt
   5. In place of username, password you can keep the username and password you want to give
   6. >auth/htpasswd -- Whichever username and password we give will be stored in htpasswd file under auth as name in plain text and password in bcrypt 
                        mode.
- Now need to create registry container by using below command:
  docker container run -d -p 5000:5000 -v "$(pwd)"/auth:/auth -v "$(pwd)"/certs:/certs -e REGISTRY_AUTH=htpasswd  REGISTRY_AUTH_HTPASSWD_REALM=Registry 
  Realm" -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key 
  registry
- Now if you try to push the image it will be failed as we haven't login yet.
- So use the 'docker login' to login into that registry.
- Once login is done you can able to push the image.

***
## Docker Compose
###  Why docker-compose?
- With docker-compose, we can create the configuration file in .yml format and put the different services and options specific to this to run the 
  file.
- Then we can simply run the 'docker-compose up'  command to up the entire application stake.
- This is easier to implement, run, and maintain as all changes are always stored in the single docker-compose configuration file.
- However, this is the only application to run the container on a single docker file.
  ![docker-compose](https://github.com/007chiragshah/Docker/assets/131476637/0f21ac8e-b2aa-4bb9-8b43-e939baaaa025)

### How to install docker-compose?
- To install the docker-compose we need to run the below commands:
  curl -SL https://github.com/docker/compose/releases/download/v2.17.3/docker-compose-linux-x86_64 -o /usr/local/bin/docker-compose
  sudo chmod +x /usr/local/bin/docker-compose
  sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
  docker-compose --version      -- This command is used to verify the docker is installed or not

### How to create yml file?
- create directory with the project name for which we are writing the yml files.
- then run 'vim docker-compose.yml' to make the configuration in the yml file, Below is the simple yml file configuration.
  Version: 3
    service:
      webapp1:
        images:nginx
        port:
          - "8000:80"
- Then simply run the 'docker-compose up' command to make the all app stake up.
- Then we can check the container status by the 'docker container ls' command and we can see that port mapping and network creation are also done as in 
  docker we need to run a separate command for the port mapping.
- As we have not mentioned volume creation in yml file that's why volume is not created.
- Now we will create the yml file for 2 different applications as below:
  Version: 3
    service:
      webapp1:
        images:nginx
        port:
          - "8000:80"
      webapp2:
        image:ubuntu
        port:
         - "8081:80"
- Then run the simple 'docker-compose up' command to make the entire app up.
- As you can see when we run the docker-compose up command it only creates the 2nd application which we have added additionally. So take note that 
  docker-compose always creates additional services not create the whole services again.- 
- Prefer to make the yml file with the name docker-compose.yml file as you can run the 'docker-compose up' command it will look for the docker- 
  compose.yml file and if you have created yml file with any other name then it will give the error. So if you are creating the file with another name 
  then need to mention that file name while running the up command with flag -f as the 'docker-compose -f file_name.yml up' command.

### docker-compose basic commands
- Same as docker we can see the commands for docker-compose as 'docker-compose --help'.
 1. docker-compose up   -- to up the entire application. with -d flag it will up in the backend
 2. docker-compose down  -- to down the entire application
 3. docker-compose create -- To create the container but it will only create the container but not create a network, so if you run this command you will 
                            get the warning: the create command is deprecated. Use the up command instead with the --no-start flag 
 4. docker-compose rm  -- to remove the container, but before removing make sure the container is not running. It only removes the container but network 
                         remains as it is.
 5. docker-compose start  -- to start the stop or created container
 6. docker-compose stop   -- to stop the running container.
 7. docker-compose ps  -- it will list all the docker containers.
 8. docker-compose pause/unpause -- to pause/unpause the docker-compose containers.
 9. docker-compose kill -- This will kill the process of the container so the container will get exceeded
10. docker-compose port container_name port_num  -- To check the port mapping
11. docker-compose log -- it will display all the logs, with '-f' flag you will get the logs as it starts coming 'docker-compose -f'
12. docker-compose exec webapp ls -- This will execute the command in the running container. here command is 'ls'
13. docker-compose run webapp ls -- This will create the new container and run the ls command in it and then container get exceeded.
14. docker-compose restart  -- This will restart the container
15. docker-compose images -- to list out the images
16. docker-compose pull -- It will pull the images of docker-compose
17. docker-compose scale service_name=scale_val -- it will create the numb of service as scale_val and you can scale multiple app by space seperated
    ex -- docker-compose scale web_app1=4 webapp2=2  -- so it will create total 6 containers.
18. docker-compose top -- it will list out the running processes

### docker bind mount
- The bind mount is the same as we are doing in the docker which will bind the docker-compose container's directory to the docker host directory which 
   will be created at any location.
- To do bind mount in the docker-compose file we need to mention the below configuration in the yml file. 
  volumes:
      - ./ot/:/usr/local/apache2/htdocs/  -- here '.' is referred current directory.

### Links
 ![votting_app](https://github.com/007chiragshah/Docker/assets/131476637/f5b7aeff-6162-47b1-84a6-db5412e9eea7)

- Let's take an example of a simple voting app that has multiple services like Python, redis, .net, PostgreSQL, nodejs as shown in the image.
- Now if we run these apps individually they will run successfully but when we try to access it from browser it will give an server error as we haven't 
  merge them together.
- As we haven't told the voting app to use the particular reddis server as there are so many reddis apps running, we have not told the resulting app to 
  use the pgsql database as shown in the below image.
  
  ![docker_run_without_link](https://github.com/007chiragshah/Docker/assets/131476637/5066876a-0268-4394-af09-de576ea20c59)

- To do so we need to use the '--links' flag to link it together in the docker run command and also if we are creating the docker-compose.yml file then 
  in that file as below.
  
  ![with_links](https://github.com/007chiragshah/Docker/assets/131476637/75b8610a-a63e-4128-9950-6e6704963e04)

  docker run -d --name=vote -p 5000:80 --line redis:redis voting_app
  Explanation: docker run -d -- to run the container in the backend
               --name =vote    --- to give the name of the container
               -p 5000:80  --- bind the port 5000 of the docker host to the container port 80
- This command will make the entry of the redis into the voting app host file with its internal IP 172.17.0.2 as shown in the image.
- Same we can make the k=links between other apps. These is the commands for the docker, now we can do the same in yml file as shown in the below image.
  
  ![docker-compose_lin](https://github.com/007chiragshah/Docker/assets/131476637/ec71ad7e-e2a1-4a69-aa45-74533ee97b6b)

- As shown in the image we will use the container name same we used while running the docker run command & create the key under these items specify with 
  Its image name as key is the image:value pair.
- Then we created the property named port and mentioned the port under this property which we are going to use. And then finally provide the links under 
  the property name link, then runs the 'docker-compose up' command to bring the entire app up.

### docker-compose build
  ![docker_build](https://github.com/007chiragshah/Docker/assets/131476637/b29201fc-6b71-455a-8b47-e5ad93cc1eee)

- When we make the docker-compose file we assume that all the images are already built.
- out of the 5 different components in the voting app 3 of them redis & postgres images which are already available on the docker hub but the remaining 
  are our own app and it is not necessary that these images are already built.
- So we can replace the image line with the building line & specifying the directory path in which the application code & docker file with instructions 
  that build the docker image.
- So now if we run the 'docker-compose up' command so first it will build the image with a temporary name.

### docker-compose version
- This is important to know because we can see the different formats at different places and wonder why some are different.
- There are 3 different versions:
  
![docker_Version](https://github.com/007chiragshah/Docker/assets/131476637/a9fe9492-a1d3-4b31-87d1-c256a460b474)

1. Version: 1
- There are a few limitations in version 1 as below:
  - If we want to use another network rather than the default root network then this option is not available.
  - Order dependency like the db image comes first then voting-app.
  - With this version docker-compose run with the default network and attach all the container with it and then use the link to communicate the container 
    with each other.

2. Version: 2
- The limitations of version 1 are overcome in version 2 and the format of the file is also changed.
- In that, we cannot directly mention the stack information as first we need to define the property as a service. of it and then we can provide all the 
  services under that property.
- How docker-compose will know which version we are using as we are free to use any version so need to provide the 'version: 2' on the top of the file.
- With version 2 docker will create the dedicated bridge network and then attach all the containers to that network.
- All containers are then able to communicate with each other by using their service name and no need to use the links.
- We can get rid of all the links which we have mentioned in version 1 when we convert version 1 to version 2.
- If we want to specify the dependency, suppose the voting app depends on the redis then redis comes first then the voting app comes and we can add the 
  property for dependency as below:
  depends_on:
       -redis

3. Version: 3
- Version 3 is the same configuration as version 2 the only difference is it supports the docker swarm.

***
## docker-compose network
- Suppose we have the app created and attached to the default network.
- As of now all the traffic is coming on the same network but now we want to divert the traffic as the traffic generated by the user will come to the 
  front-end network and the traffic generated by the application will come to the back-end network.
  ![docker_compose_network](https://github.com/007chiragshah/Docker/assets/131476637/e43a6db2-a5b0-48b2-b67b-58bbed10ba30)
 
- As you can see in the image for this we need to create one property called networking and under that, we need to mention the networks name which we are 
  going to use then we also need to create the property network under the image as need to mention which service will be going to use which network.

***
## docker engine
- When we installed the docker on the host it will also install the 3 other components:
  1. docker daemon
  2. rest-API
  3. docker CLI
 
![docker-engine](https://github.com/007chiragshah/Docker/assets/131476637/4c4e8638-6378-456e-b7d9-97a1c189cd4c)

1. docker daemon:
   - It is the backend process that manages the docker objects such as images, containers, networks, and volumes.
2. rest-API:
   - It is the API interface that programs can use to talk with the daemon and provide the instruction. we can create our own tool using the rest-API.
3. docker CLI:
   - It is nothing but the command line on which we are performing the different operations. It uses the rest-API to talk with the daemon.
   - Note that the docker CLI is not required to be installed on the same host it will install on any machine say a laptop and then we can remotely 
     access the docker engine by using -H flag with its address.
   - Suppose we have the nginx is installed on the remote host then we can access it by the command: 'docker -H=10.123.2.1:2375 run nginx'.

***
## Containerization
- docker uses the namespace to isolate the namespace.
- Here processID, network, interprocess, mount, and unix time-sharing systems are created in their own namespaces there by providing the isolation 
  between containers.

- namespace - PID:
  - Let's take one of the namespace isolation techniques.
  - When the Linux systems boot up it starts with the one process name PID 1 and it called root process which kicks off all other processes in the 
    system.
  - By the time system boot up completely we have a handful of processes running in the system.
  - This can be seen by the running docker ps command which will show all the running processes.
  - The PIDs are unique so different processes cannot have the same PID.
  
    ![name-space](https://github.com/007chiragshah/Docker/assets/131476637/77370657-4dd5-4926-a74b-8aa1d9de9c93)
   
   - Now we have installed one container on the host which will be the child system. It is an independent system that has its own set of processes 
     originating from the root process with PID 1.
   - Now there is not any hard isolation between the host and container so the processes running in the container are the processes under the host.
   - So the two processes cannot have the same PID of 1 this is the place where the namespace comes into the picture.
   - With the PID namespace each process has multiple PIDs associated with it.
   - For example, the process starts under the container it is actually just another process under the base Linux and it will get the next available PID 
     which is 5 & 6 in this case.
   - However, it will also get another PID in the container starting with PID 1 which is only visible under the container. So if you run the ps 
     command in the container PID will be 1 and the same if you run the ps command under host the PID will be 5.
   -  So same process running with the different PIDs. So the same process running in the different containers are isolated by the namespace.

***
## Control groups - cgroups
- Containers and underlying hosts are sharing the same resources like CPU and Memory.
- By default, there is no limit for containers for using memory and CPU, It end up by using all the resources by the underlying host.
  
  ![cgroups](https://github.com/007chiragshah/Docker/assets/131476637/bf9e63c0-58c1-4101-9cae-4a4268ed040a)

- docker using the control groups to make the container restrict on using the memory and CPU it will be done by using the flags '--cpu' and '--memory' 
  with the docker run command while creating the container.
  - docker run --cpu=0.5 --memory=100mb ubuntu
- The value for CPU is 0.5 and memory is 100mb make sure that the container will not use more than 50% of cpu and 100Mb memory of the host at any given 
  time.

***
## Container Orchestration
- We have seen that we can run the single instance by running the simple docker run command but it will be the single instance on the single host.
- What happens if the number of users increases then that single instance is not able to handle the load and we need to deploy multiple instances by 
  running the 'docker run command multiple times.
- This is what we need to do manually and also we need to keep watch on the load and performance and need to increase the instance as required.
- What if the host is not accessible or destroyed then the containers of that host also get inaccessible or destroyed. To resolve this issue we need to 
  keep one dedicated engineer to keep an eye on this who can check performance and health and also can take action in such a situation.
- But when we have large no of apps of 1000's containers then this resolution is also not possible. Then we can build some script that can help in this 
  type of situation.
- container orchestration is just a solution for that. It is the solution that consists of a set of tools & scripts that can help host containers in a 
  production environment.
- Typically containers consist of multiple docker hosts so even if one host fails application is still accessible to others.
- container orchestration allows you to create 1000's of instance of your application with a single command: 'docker service create replicas=1000 nodejs'
- Some orchestration helps you to scale your instance automatically when the user increases and scale down when the user decreases also helps to add some 
  additional hosts.
- It will also support for advance networking between this container across the different hosts.
- Also provide support for sharing the same storage between hosts.
- Multiple solutions available: 1. Docker Swarm, 2. Kubernetes from Google, and 3. mesos.

***
## Docker Swarm
### Swarm Architechture
- docker swarm architecture provide you with the cluster architecture which consists of multiple docker hosts. It will take care of your service or 
  application instances into separate hosts for high availability and load balancing across the different systems.
- So if there are multiple containers running on one host and that host failed then docker swarm will take care of that running container and will 
  shift all the running containers to another host.
  
  ![docker-swarm](https://github.com/007chiragshah/Docker/assets/131476637/938c4be9-096b-47ef-b9f5-caabbae7f523)

- Docker swarm will also take care of the performance, if any service is running or not, any container is destroyed or inaccessible everything will be 
  taken care of by the docker swarm. As it will give o downtime.
- In the docker swarm service will be in two states either in the manager state or in the worker state. If we made any machine by default master then it 
  will also work as a worker, so in single node service will work as master and worker. So we can create the single-node swarm.
- Our master node will work as a master alone but the worker node can not work alone as it will need at least one master who will assign a task.
- Now if we want to create any service or want to deploy any container and there are supposed 10 nodes running then we cannot go to any node and run the 
  command and it will start working. So we need to ask any node that to create any service or app then that node will be the master node, we will ask the 
  master node and then the master will assign that task to the worker node.
- Suppose we have asked the master to create the replica for one instance then the master will assign a task to different workers to create the replicas 
  for example, if the master can ask 7 workers to create 1 replica each or asks 2 workers to create replicas of 4 and 3 respectively.
- The work of maintaining the state is of the master for example we have created 4 replicas of one instance and after some time 1 will be inaccessible or 
  destroyed if the master has checked that for this instance he has asked to create 4 replicas but as of now only 3 is there then the master will create 
  a new replica and will maintain the state. This activity will happen within seconds means if one replica is destroyed or becomes inaccessible master 
  will create the new replicas within seconds of time. 
- Suppose there are more than 1 master like 3,5,7 as we have discussed earlier then all master will do an election and make one master a master leader so 
  if the lead master will destroy the docker swarm and will take care of it and the remaining master will again make any one master as a lead master.
- All the masters will take care of each other and they all know what is going on in the orchestration not like that only leader will know everything and 
  this thing is managed by the Raft Consensus Algorithm (https://www.geeksforgeeks.org/raft-consensus-algorithm/).
- Here we have created the 3 master nodes and others as a worker. Making more manager nodes will not improve the performance instead it will lower your 
  performance Docker Swarm suggest making a maximum of 7 master node and also the count of the master node should be in odd numbers like 1, 3, 5, etc.
  Formula 

- swarm setup:
- To set up the swarm we need to have multiple docker hosts and also docker install on it.
- Then you designate one host to be a manager or master or a swarm manager and another as a slave or worker. 
 
  ![docker-swarm architecture](https://github.com/007chiragshah/Docker/assets/131476637/e863fb1f-c10a-4aea-998a-4e7aaef8c0c4)

- 
### docker swarm commands:


- docker service scale service_id=scale number  -- This will scale up the service as the number of valuses
- docker service create -d -p 8090:80 nginx   -- It will map the port 80 to 8090
- docker service create --mode=global alpine ping 8.8.8.8  -- This will create a service on each node and also will be added if you add any node later
- docker service create --replicas=3 --constraint="node.role==manager" alpine ping 8.8.8.8  -- We have added the label in command so it will create the 
                                                                                               replicas on the manager node only
- docker node update --label-add-"ssd=true" worker01  -- It will crate the label ssd=true on worker01
- docker node update --avaibility=pause node_name -- To update the node avaibility
- 'docker secret create name_for_which_secrete_create -'  = This command is to create the secrete on the command line, and '-' is used to read the 
                                                            standard i/p.
- docker secret create secrete_name file_name -- This will create the secret from the file.
- docker service create -d --secret dbpass alpine ping 8.8.8.8 -- This command is used to assign the secret to service
- docker stack deploy -c docker-compose.yml wordpressstack  -- This command is to run compose file on the entire cluster
- docker stack ls  --- To list out all the stacks we have created
- docker stack ps stack_name -- to check the basic details of that stack
- docker stack rm stack_name -- to remoe the perticular stack
- docker stack service stack_name  -- To list out the services in the stack

***
### docker swarm services:


- Scaling:
- Suppose we have services with replica 3 and after some days load will increase then we need to scale up the instances and that we can do by the simple 
  'docker service scale' command as 'docker service scale service_id=scale_num' for example, 'docker service scale 9mvfgth=7'.
- We can also scale up the multiple services in single command separated by space as 'docker service scale service1_id=scale_val service2_id=scale_val'

- Port Mapping:
- If we have created one service on the master and if we have done the port mapping then we can access that service from any node IP from the cluster 
  with the port which is exposed.
- Suppose we have an nginx service created as: 'docker service create -d -p 8090:80 nginx'.
- Now we have 3 node cluster created so we can access this service from any node IP from the cluster with port 8090.

###  docker service mode
- There are two modes of service: 1. Replicated 2. Global
1. Replicated:
  - This mode of service is used when we need to create replicas of our services then the swarm manager will manage and assign them to workers. This will 
    be done by simply adding '--replicas' while running the service create command and this will be helpful to create the 100's of 1000's containers 
    within the single command: 'docker service create --replicas=3 alpine ping 8.8.8.8'

2. Global mode:
  - If you want that when you create any service 1 instance will run on each node of the cluster as of now if you have 3 node cluster and then you create 
    the service then it will be run on every node and when you add the new node in the cluster then that service is automatically added to that node.
  - This will be achieved by the global service mode, so when we create the service we need to specify --mode=global in the service create command.
    docker service create --mode=global alpine ping 8.8.8.8

### docker swarm Label and constraint
- There are 2 types of labels: 1. Node Label, and 2. Engine Label
1. Node Label
- If we want to create the service on a particular node then we will use the label and constraint in the command as shown as below:
  - docker service create --replicas=3 --constraint="node.role==manager" alpine ping 8.8.8.8   -- This will create all the replica in manager node
  - docker service create --replicas=7 --constraint="node.role==worker" alpine ping 8.8.8.8   -- This will create all the replica in workers node 
- Now the manage and worker are the default nodes of the docker swarm, now if we want to create user define labels and constraints
- So to do that we need to create the label that we can use: 'docker node update --label-add-"ssd=true" worker01'
- the above command will create the label ssd=true on the worker01 node.
- Now we can verify the same by command: 'docker create service --replicas=3 --constraint="node.role.ssd==true" -d alpine ping 8.8.8.8'
- So the above command will add the replicas in a node which have the label ssd=true which is worker01 in this case.
- Now if we also add the same label in worker02 then the container created in worker01 will shift to worker02 or not then the answer is no because it 
  will not do the work of management for us so if we want to add some containers in worker02 then we need to mention the label in starting only.

2. Engine Label
- Now what if we want to assign the labels when the service is started then we need to use the engine labels and to create the engine labels need to 
  follow the below steps:
  1. Login to the node in which need to create the engine label
  2. Go to /etc/docker
  3. create the daemon.json file
  4. Do the configuration as below:
    {
       "labels" : [ "name=chiragshah" ]
    }
  5. restart the docker service
  6. Then check this run the command 'docker node inspect' and we can see the labels are added.
- Now create the service which will create the replicas which have engine labels as name=chiragshah
  docker service create --constraints="engine.labels.name==chiragshah" --replicas=3 -d alpine ping 192.168.25.30 
- Once the command will run it will create the replicas in worker02.

### docker node availability
- There are 3 availabilities for nodes: 1. active, 2. Pause, and 3. Drain
 1. Active: Node is active means it is ready to take the tasks from the manager. 
 2. Pause: It means there are already many containers are running but it will not take the new tasks from the manager.
 3. Drain: if there are already many containers running and now need to perform some tasks on that node like OS patch-up then we need to move the 
           running containers to the other node. In that case, the drain will use.
1. Active- This we have already seen from the start it is taking the tasks from the manager.
2. Pause- Command: 'docker node update --avaibility=pause worker02' then we can check the availability by running the command: docker node ls
          - Then create one service with 5 replicas and check single instance will not be assigned to worker02 and that all the load will be shared by 
            the manager and worker01
3. Drain- Command: 'docker node update --avaibility=drain worker02' Once you run this command all the containers from the worker02 will be shifted 
          between manager and worker01.

### docker swarm service creates options
- There are different options available for service creation that we can check by running as below:
  
   ![swarm_Create_Option](https://github.com/007chiragshah/Docker/assets/131476637/7064bb91-9a02-488a-9df7-258a84fe376c)

  - docker service create --help | grep resources
    - by using this we can mention the resources
  - docker service create --help | grep reserve
    - by using this we can reserver the space and memory for the service
  - docker service create --help | grep limit
    - By using this we can set the limit for CPU and memory 
  - docker service create --help | grep update
    - There are multiple update commands for fields.

### docker swarm - docker secret
- How to create a secret?

  - We are using docker secret where we have sensitive data and do not want to transfer it over the network.
  - We can create the secrete by using the command: 'docker secrete create'.
  - We can create the secrete in 2 ways: 1. from the command line and 2. from the file
  - For example, if we want to create the secrete for MySQL password then the command will be: 'docker secrete create dbpass -'
  - Here '-' is used to read the standard input. Once we enter the command it will ask for the DB password then enter it and press the ctrl+d.
  - Then we can check whether the secrete created or not by command: 'docker secrete ls'
  - We can also inspect the created docker secrete but it will not show any information.
  - Another way to create the secrete is we need to create one file and need to write in the file what we need to create the secrete Let's say we want 
    to create the secrete for 'myfile' and then write this in the file and then run the below command: 'docker secrete create myfile file_name'
  - Then we can same verify by running the 'docker service ls'
  - So we can create passwords for different sites like ssh passwords, AWS passwords, TLS certificates, etc. 
  
- How to use a secret?
  - Remember when we assign the secret to any service then only it can use the secret so to assign the secret to service run the below command:
    'docker service create -d --secret secret_name alpine ping 8.8.8.8'
  - So now all the container which is under this service can use the secret.
  - Same we can verify by login in the container as: 'docker container exec -it container_id sh' 
  - Once we login then need to go to the path '/run/secrets/', Here you will find the file with that secret name and when you cat that file you will see 
    the data which we have entered while creating the secret here is 'mydbpass' in this case. 
 
### docker swarm overlay networking
 
  ![Screenshot 2023-05-15 070122overay](https://github.com/007chiragshah/Docker/assets/131476637/3bd616ca-c5ce-4ac2-b3e7-91d97b111e6c)

- Suppose we have 3 hosts and on host1 and host3 nginx containers are installed and on host2 mysql containers are installed. As of now, they are 
  connected with a bridge network in their respective domain.
- Now if nginx from host 1 or 2 wants to communicate with mysql or each other they cannot because they are not connected with each other as we have not 
  set such a network so they can communicate with each other.
- Overlay network is such that all the host of your cluster is connected to this single network so they can communicate with each other and if you add 
  any new host assign this network to that host that host also can able to communicate with this and the same is true for new service also.
  
  ![overlay_net](https://github.com/007chiragshah/Docker/assets/131476637/ab2b794c-3ce1-4f64-8e57-3e2b20b2ec07)

- We can create this network the same as we have created in docker as 'docker create network overlay' and also we can create this with the docker run 
  the command just needs to give "bridge=overlay".
- By default, the communication between worker and manager is encrypted but with this network data will not be encrypted. We can do that with this 
  network but we need to take care of latency because when we made our network an encrypted network there might be the possibility of latency so need to 
  take care of this before making an encrypted network.
- Overlay network encryption will not support Windows machines. 

### Ingres Network
- Suppose we have one simple instance of nginx which is connected to port 80 of the host and now we have make that instance replica and that replica 
  also, try to connect with that port 80 but it will get an error "Port is already in use" so it will not be able to connect to that port.
- But we want to do that and for that, we need to create one ingress network. There will be an inbuilt load balancer available on the ingress network.

  ![ingress_network](https://github.com/007chiragshah/Docker/assets/131476637/f46b0ef5-0282-472b-b39b-1ab057d8802a)

- So as seen in the image now our port 80 is connected to load balancer and now when the traffic will come to port 80 it will be diverted between two 
  instances.

- So now what happened with the case of the docker swarm
- Ingress network is the same as an overlay network with the difference of an inbuilt load balancer.
- Suppose we have 3 node clusters and we have installed nginx with 2 replicas which are in node 1 and node 2 now we have to bind the ip of node 3 with 
  port 80 of the host. Someone has requested on node 3 so even though there is not any nginx instance running it is listening on port 80 and will divert 
  the traffic to node 1 and node 2 with the help of a load balancer.

  ![ingress_Swarm](https://github.com/007chiragshah/Docker/assets/131476637/9b9352fc-315b-460e-a175-b6c4f12a873f)

- This is the feature of the docker swarm and on any host of the docker swarm you have requested for service and it is not installed on that host even 
  though it will redirect you to the proper place if that host is connected with the same ingress network.
- So whenever we are creating the docker swarm ingress network will automatically be created.

- When you will check the network you will find one  network docker_gwbridge and this network will attach to all the containers whom we have given the 
  overlay or ingress overlay network.
- If we did not specify the network while creating the service it will by default attach the ingress overlay network and the docker_gwbridge is connected 
  to all the containers. Now if we want to attach containers to the overlay network we need to create a new overlay network as we are not able to attach 
  containers to the existing overlay network.
- To create a new Overlay network and attach containers to that network then go into that containers and check 'ifconfig' then we can see there are 2 
  network assigned one is eth0 which is the overlay network and another is eth1 which is the docker_gwbridge network.

***
## docker swarm - docker stack
- Suppose you are in one of the nodes of a docker swarm and you run the command "docker-compose up" to make the entire app up but it will give you a 
  warning that this is a docker swarm and compose cannot be run on the swarm.
- Then it will create the 2 containers on a single node even though if you give 4-5 replicas it will create on a single node.
- Now if we need to run the docker-compose file on the docker swarm then we need to use the docker stack because docker-compose is for the single node 
  and if you want to run your service on the entire cluster then need to use the docker stack
  
  ![docker_stack](https://github.com/007chiragshah/Docker/assets/131476637/c6e0c551-c851-4489-93db-b67cc1a3bbdb)

- Now we will think that the same file we are using in docker-compose is the same as we can use in docker stack, so the answer is yes we can use the same 
  file but there are few components that can be supported on docker-compose but not on docker stack and vise versa. We can get that details from 
  docs.docker.com
- So need to run the command: 'docker stack deploy -c docker-compose.yml wordpressstack'
  Explanation: docker stack deploy -c  == To deploy compose file, here '-c' stands for compose
               docker-compose.yml  === compose configuration file
               wordpresstack  == Name of the stack
- There are different commands for a stack which you can see by 'docker stack --help'
   - docker stack deploy
   - docker stack ls 
   - docker stack ps stack_name
   - docker stack rm stack_name
   - docker stack service stack_name

***
## docker swarm - docker events
- Whenever we are creating any service or running any container it will create an events abd to know on which node which event is generated we can see 
  that by using 'docker event' command. It will give you the event logs.
- We can monitor all the events on the manager nodes like service creation. But when any container created or any network or volume assign to that 
  container that we can see on the node on which it is created.
- So if any node has network disconnected or any container or service destroyed we can see that in the events log.
- We can perform the different operations with docker event as below:
  1. docker events --since '10m'    -- it will show you events from 10 minutes
  2. docker events --since '2013-09-03T15:49:29'  
  3. docker events --since '2013-09-03T15:49:29' --untill --since '2013-09-07T15:49:29'
  4. docker events --filter 'event=stop'
  5. docker events --filter 'image=alpine'
- We can see the mote filter types on link 'https://docs.docker.com/engine/reference/commandline/events/'


=========================================================End of Docker===================================================================================
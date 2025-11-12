# DevOps Project 8 Brief – Use Docker for App Deployment
- [DevOps Project 8 Brief – Use Docker for App Deployment](#devops-project-8-brief--use-docker-for-app-deployment)
  - [Overview](#overview)
  - [Installing Docker](#installing-docker)
  - [Research microservices, containers and Docker](#research-microservices-containers-and-docker)
    - [Microservices](#microservices)
    - [Containers](#containers)
    - [Docker](#docker)
    - [Relationship Between Microservices, Containers, and Docker](#relationship-between-microservices-containers-and-docker)
  - [Managing Docker containers locally:](#managing-docker-containers-locally)
    - [a. Task: Run and pull your first image](#a-task-run-and-pull-your-first-image)
    - [b. Task: Run nginx web server in a Docker container](#b-task-run-nginx-web-server-in-a-docker-container)
    - [c. Task: Remove a container](#c-task-remove-a-container)
    - [d. Task: Modify our nginx default page in our running container](#d-task-modify-our-nginx-default-page-in-our-running-container)
    - [e. Task: Run different container on different port](#e-task-run-different-container-on-different-port)
  - [Task: Push host-custom-static-webpage container image to Docker Hub](#task-push-host-custom-static-webpage-container-image-to-docker-hub)
  - [Task: Automate docker image creation using a Dockerfile](#task-automate-docker-image-creation-using-a-dockerfile)
  - [Task: Run Sparta test app in a container](#task-run-sparta-test-app-in-a-container)
  - [Task: Research Docker Compose](#task-research-docker-compose)
    - [What is it?](#what-is-it)
    - [Why use it?](#why-use-it)
    - [How to use it](#how-to-use-it)
      - [What do you need to install for it to work?](#what-do-you-need-to-install-for-it-to-work)
      - [How to store your docker compose file?](#how-to-store-your-docker-compose-file)
      - [Find out about these docker compose commands to:](#find-out-about-these-docker-compose-commands-to)
        - [Manage your application](#manage-your-application)
          - [start the application (without detached mode)](#start-the-application-without-detached-mode)
          - [start the application (in detached mode)](#start-the-application-in-detached-mode)
          - [stop the application](#stop-the-application)
        - [run your application in detached mode](#run-your-application-in-detached-mode)
        - [check services running with docker compose](#check-services-running-with-docker-compose)
        - [view logs in real-time](#view-logs-in-real-time)
        - [view docker compose images](#view-docker-compose-images)
  - [Task: Use Docker Compose to run app and database containers](#task-use-docker-compose-to-run-app-and-database-containers)
  - [Bonus Task: Run the containers on an EC2 instance](#bonus-task-run-the-containers-on-an-ec2-instance)
  - [Deliverables:](#deliverables)


## Overview
- This goal of this project is to containerise the deployment of the Sparta test app (which uses Node JS v20) and database using Docker and AWS.

## Installing Docker

## Research microservices, containers and Docker

### Microservices

- Microservices are an architectural style that structures an application as a collection of small, independent services, each responsible for a specific business function.

- Key Characteristics

  - Independently deployable: Each service can be developed, tested, and deployed separately.
  - Loosely coupled: Services interact through APIs (usually REST or gRPC).
  - Technology agnostic: Different services can use different programming languages or databases.
  - Scalable: Each service can be scaled based on its specific resource needs.

- Advantages

  - Faster deployments and easier maintenance
  - Enhanced fault isolation — one service failing doesn’t crash the entire system
  - Easier scalability and CI/CD integration

- Limitations

  - Requires robust communication and monitoring setup
  - More complex networking and service discovery
  - Data consistency across services can be tricky

### Containers

- A container packages an application and its dependencies together into a lightweight, portable unit that can run consistently across environments.

- How It Works
  - Containers share the host operating system kernel, making them much lighter than virtual machines (VMs).
  - They contain everything needed to run an app — code, runtime, libraries, and environment variables.

- Benefits

  - Consistency: Works on all machines.
  - Portability: Run the same container anywhere — local machine, server, or cloud.
  - Efficiency: Uses fewer resources than full VMs.
  - Scalability: Ideal for orchestrators like Kubernetes or AWS ECS.

- Example

  - If Node.js app (Test Sparta App) requires Node v20 and MongoDB, you can define both in container images so that anyone can deploy them without dependency issues.

### Docker

- Docker is the most widely used containerization platform. It automates the deployment of applications inside containers.

- Core Concepts / Components

  - Dockerfile: Script that defines how to build a container image (e.g., base image, dependencies, and commands).
  - Image: A read-only template used to create containers.
  - Container: A running instance of an image.
  - Docker Hub: Registry where you can store and share images.
  - Docker Compose: Tool for defining and running multi-container applications (like app + database)

- Typical Workflow
  1. Write a Dockerfile for your app
  2. Build an image using docker build
  3. Run the app in a container using docker run
  4. Use docker-compose to run multiple services together

- Benefits

  - Simplifies deployment
  - Ensures consistent environments across development, testing, and production
  - Integrates easily with AWS ECS, ECR, and CI/CD pipelines

### Relationship Between Microservices, Containers, and Docker

- Together, they form a powerful DevOps approach 
  - Microservices define how apps are structured
  - Containers define how they’re packaged
  - Docker defines how they’re run


## Managing Docker containers locally:

### a. Task: Run and pull your first image

1. Images are uses to run containers

   - In this guide, you create an image using a Dockerfile and a sample application.

2. Get the sample application

   - Clone the repository at https://github.com/docker/welcome-to-docker⁠.
   ```
   git clone https://github.com/docker/welcome-to-docker
   ```

   - Navifate to new project directory.

   ```
   cd welcome-to-docker
   ```

3. You can build an image using the following docker build command via a CLI in your project folder.

   ```
   docker build -t welcome-to-docker .
   ```

   - The -t flag tags your image with a name. (welcome-to-docker in this case). 
   - The . lets Docker know where it can find the Dockerfile.

![alt text](<images/Screenshot 2025-10-23 at 12.37.23.png>)

1. Once the build is complete, an image will appear in the Images tab. 

   ![alt text](<images/Screenshot 2025-10-23 at 12.38.55.png>)

   - Select the image name to see its details.

     ![alt text](<images/Screenshot 2025-10-23 at 12.40.51.png>)

2. Select Run to run it as a container.

   - In the Optional settings remember to specify a port number (something like 8089).
     ![alt text](<images/Screenshot 2025-10-23 at 12.41.57.png>)

3. View the frontend

   - You now have a running container
   - If you don't have a name for your container, Docker provides one. 
   - View your container live by selecting the link below the container's name.

   ![alt text](<images/Screenshot 2025-10-23 at 12.45.15.png>)

   ```
   http://localhost:8088/
   ```

   ![alt text](<images/Screenshot 2025-10-23 at 12.47.30.png>)


### b. Task: Run nginx web server in a Docker container

1. Pull the NGINX Image

   ```
   docker pull nginx
   ```

   ![alt text](<images/Screenshot 2025-10-23 at 13.12.56.png>)


2. Run the container

   ```
   docker run -d -p 8080:80 --name my-nginx nginx
   ```

   ![alt text](<images/Screenshot 2025-10-23 at 13.14.24.png>)

   ![alt text](<images/Screenshot 2025-10-23 at 13.14.45.png>)


3. Test the Server

   - Open your web browser and visit: `http://localhost:8080`

     ![alt text](<images/Screenshot 2025-10-23 at 13.14.59.png>)

4. Verify Container Status

   ![alt text](<images/Screenshot 2025-10-23 at 13.18.14.png>)

### c. Task: Remove a container


- Blocker: Trying to remove container before stopping it 

  ![alt text](<images/Screenshot 2025-10-23 at 13.24.44.png>)

1. Stop it

   ```
   docker stop my-nginx
   ```

2. Remove it 

   ```
   docker rm my-nginx
   ```

   ![alt text](<images/Screenshot 2025-10-23 at 13.19.51.png>)

### d. Task: Modify our nginx default page in our running container

1. Re-run the NGINX Container on Port 80

   ```
   docker run -d -p 80:80 --name my-nginx nginx
   ```

2. Check the Default Webpage

   - Should see the default “Welcome to nginx!” webpage.

   ![alt text](<images/Screenshot 2025-10-23 at 13.40.59.png>)

   - This confirms that:
     - The container is running
     - The port mapping is correct 
     - The NGINX service is active inside the container


3. Access the Container Shell

   - You can open a shell session inside the running container to explore or modify files

     ```
     docker exec -it my-nginx /bin/bash
     ```

     `exec`: Run a command in a running container
     `-it`: Interactive terminal mode
     `my-nginx`: Name of the running container
     `/bin/bash`: Opens a Bash shell inside the container

   ![alt text](<images/Screenshot 2025-10-23 at 13.59.43.png>)


4. Update and Upgrade Packages Inside the Container

   - Once inside the container shell `root@<container-id>:/#`, update the package lists:

   ```
   apt update && apt upgrade -y
   ```
   ![alt text](<images/Screenshot 2025-10-23 at 14.09.27.png>)  

   - This brings all installed packages up to date

5. Using sudo

   - Blocker: Error

     ```
     bash: sudo: command not found
     ```

     - Why? 
       - Because the NGINX image is based on a minimal Debian/Ubuntu environment that doesn’t include sudo

     ![alt text](<images/Screenshot 2025-10-23 at 14.11.23.png>)

   - Solution: Install sudo & verify installation

     ```
     apt install sudo -y
     ```
     ![alt text](<images/Screenshot 2025-10-23 at 14.15.52.png>)

     ```
     sudo --version
     ```
     ![alt text](<images/Screenshot 2025-10-23 at 14.16.35.png>)


6. Find the Default NGINX Web Directory

   - Check your current working directory:

     ```
     pwd
     ```
     ![alt text](<images/Screenshot 2025-10-23 at 14.17.55.png>)

   - Navigate to the default NGINX HTML folder:

     ```
     cd /usr/share/nginx/html
     ```

   - List files

     ```
     ls
     ```

     ![alt text](<images/Screenshot 2025-10-23 at 14.22.23.png>)

7. Use nano to edit index.html – notice the problem, then fix it so you can use nano

   ```
   nano index.html
   ```

   - Blocker: Error

     ```
     bash: nano: command not found
     ```
     ![alt text](<images/Screenshot 2025-10-23 at 14.24.13.png>)


   - Solution: Install nano & verify installation

     ```
     apt install nano -y

     ```

     ![alt text](<images/Screenshot 2025-10-23 at 14.25.24.png>)

     ```
     nano --version
     ```

     ![alt text](<images/Screenshot 2025-10-23 at 14.25.42.png>)

8. Edit the Default HTML Page

   - Open the file:

     ```
     nano index.html
     ```

     ![alt text](<images/Screenshot 2025-10-23 at 14.28.59.png>)

   - Find the line:

     ```
     <h1>Welcome to nginx!</h1>
     ```

   - Change to:

     ```
     <h1>Welcome to the Tech 511 nginx Dreamteam!</h1>
     ```

     ![alt text](<images/Screenshot 2025-10-23 at 14.30.26.png>)

   - Save and exit nano using `ctrl + x`, then press `enter` on keyboard


9. Verify changes in Browser

   - Go back to your open browser tab (`http://localhost` or `http://127.0.0.1)` & refresh the page

   ![alt text](<images/Screenshot 2025-10-23 at 14.42.37.png>)



### e. Task: Run different container on different port

1. Carrying on from the last task, you should already have running the nginx container that you modified

   - Check with:
     ```
     docker ps
     ```


   ![alt text](<images/Screenshot 2025-10-23 at 14.47.42.png>)



2. Try to run another container exposed on port 80 on your local machine (connect to port 80 inside the container) – here is the endpoint for the image to use: daraymonsta/nginx-257:dreamteam


   ```
   docker run -d -p 80:80 --name dreamteam-nginx daraymonsta/nginx-257:dreamteam
   ```


3. Document the Error and Explain Why It Happens

   - Blocker: ERROR

      ```
      docker: Error response from daemon: Conflict. The container name "/dreamteam-nginx" is already in use by container
      ```
      ![alt text](<images/Screenshot 2025-10-23 at 14.55.33.png>)

      ![alt text](<images/Screenshot 2025-10-23 at 14.51.51.png>)

        - Why?
          - Each port on your local machine can only be used by one container (or service) at a time.
          - Already have one container (my-nginx) listening on port 80, so Docker cannot bind another container to the same external port.
          - Two containers cannot share the same host port unless you use different IP addresses or networks.


4. Remove the Failed Container

   - The failed container might still exist in a “created” or “exited” state.

   - Run:

     ```
     docker ps -a
     ```
     ![alt text](<images/Screenshot 2025-10-23 at 15.01.03.png>)

   - Remove:

     ```
     docker rm dreamteam-nginx
     ```

     ![alt text](<images/Screenshot 2025-10-23 at 15.02.55.png>)


5. Run the Container on port 90

   - Use port 90 on your local machine while still mapping to port 80 inside the container:

   - Run:

     ```
     docker run -d -p 90:80 --name dreamteam-nginx daraymonsta/nginx-257:dreamteam
     ```


6. Test in browesr

   ```
   http://localhost:90
   ```

   ![alt text](<images/Screenshot 2025-10-23 at 15.05.24.png>)

7. Both containers live and running

   ```
   docker ps
   ```
   ![alt text](<images/Screenshot 2025-10-23 at 15.08.00.png>)



## Task: Push host-custom-static-webpage container image to Docker Hub

1. Create an image from your running container which is running nginx with the index.html file we already modified earlier

   - Command

     ```
     docker commit my-nginx Dennisab2/nginx-dreamteam:latest
     ```

     - `my-nginx`	The name of your running container
     - `yourdockerhubusername`	Your actual Docker Hub username (`DennisAB2`)
     - `nginx-dreamtea`m	The name of your new image
     - `:latest`	The tag (you can also use :v1 or :custom)

   - This creates a new Docker image locally that includes all changes made to your container — including your updated HTML file.

<br>

1. Check it was created:

   ```
   docker images
   ```

   - Should see new image listed:

     ![alt text](<images/Screenshot 2025-10-23 at 15.14.55.png>)


2. Push the image to your Docker Hub account


   1. Login to Docker Hub

      - Enter your Docker Hub username and password (or personal access token, if enabled)

        ```
        docker login
        ```

      - Output 

        ```
        Login Succeeded

        ```
        ![alt text](<images/Screenshot 2025-10-23 at 15.17.09.png>)


   2. Push Your Image to Docker Hub

      ```
      docker push dennisab2/nginx-dreamteam:latest
      ```

      - Docker will upload your image layers to your Docker Hub account.

      ![alt text](<images/Screenshot 2025-10-23 at 15.21.20.png>)




   3. Run a Container from Your Pushed Image. The container image referenced should contain your username on Docker Hub.

      ```
      docker run -d -p 91:80 --name dreamteam-final dennisab2/nginx-dreamteam:latest
      ```

      ![alt text](<images/Screenshot 2025-10-23 at 15.25.06.png>)


## Task: Automate docker image creation using a Dockerfile

1. Open your terminal and create a new directory

   ```
   mkdir techdream-mod-nginx-dockerfile
   ```

2. Navigate `cd` into new folder

   ```
   cd techdream-mod-nginx-dockerfile
   ```

3. Create an index.html you'd like to use instead of the nginx default page

   ```
   nano index.html
   ```

- Add your custom page content, for example:

  ![alt text](<images/Screenshot 2025-10-24 at 11.52.00.png>)

4. Create a Dockerfile to use the nginx base image and copy your index.html to the location of the nginx default page in the container 

   ```
   nano Dockerfile
   ```

   ```
   # Use the official NGINX base image
   FROM nginx:latest

   # Copy our custom index.html to the NGINX web root
   COPY index.html /usr/share/nginx/html/index.html

   # Expose the default NGINX port
   EXPOSE 80

   # Start NGINX in the foreground (default CMD from base image)
   CMD ["nginx", "-g", "daemon off;"]
   ```

5. Use a docker build command to build your custom image

   - Run this command inside the folder

     ```
     docker build -t techdream-nginx-auto:v1 .
     ```
     ![alt text](<images/Screenshot 2025-10-24 at 11.57.11.png>)


   - When it completes, check your local images:

     ```
     docker images
     ```
   - Should see your created image

     ![alt text](<images/Screenshot 2025-10-24 at 11.57.30.png>)



6. Run the container

   ```
   docker run -d -p 94:80 --name techdream-auto techdream-nginx-auto:v1
   ```

   - Now open your browser and visit:

     ![alt text](<images/Screenshot 2025-10-24 at 11.58.38.png>)

7. Push your custom image to Docker Hub


   1. Tag your image with your Docker Hub username, so you can push it:

      ```
      docker tag techdream-nginx-auto:v1 yourdockerhubusername/techdream-nginx-auto:v1
      ```

      ```
      docker tag techdream-nginx-auto:v1 dennisab2/techdream-nginx-auto:v1
      ```

   2. Then push: 

      ```
      docker push yourdockerhubusername/techdream-nginx-auto:v1
      ```

      ```
      docker push dennisab2/techdream-nginx-auto:v1
      ```

   ![alt text](<images/Screenshot 2025-10-24 at 12.03.32.png>)


   - Verify at:

     ```
     https://hub.docker.com/r/yourdockerhubusername/techdream-nginx-auto
     ```

   ![alt text](<images/Screenshot 2025-10-24 at 12.04.50.png>)


8. Use a docker command to run the container with uses your pushed custom image

   ```
   docker run -d -p 96:80 --name dreamhub dennisab2/techdream-nginx-auto:v1
   ```

   ![alt text](<images/Screenshot 2025-10-24 at 12.09.26.png>)

9.  Remove the local copy of your custom image


    ```
    docker stop dreamhub
    docker rm dreamhub
    docker rmi techdream-nginx-auto:v1
    docker rmi dennisab2/techdream-nginx-auto:v1
    ```


10. Re-run your container and force docker to pull the custom image from Docker Hub


    ```
    docker run -d -p 96:80 --name dreamhub-remote dennisab2/techdream-nginx-auto:v1
    ```
    ![alt text](<images/Screenshot 2025-10-24 at 12.15.55.png>)


    ![alt text](<images/Screenshot 2025-10-24 at 12.16.13.png>)


## Task: Run Sparta test app in a container

1. Create a Project Folder

   ```
   mkdir tech511-sparta-app-dockerfile
   cd tech511-sparta-app-dockerfile
   ```

2. Copy Sparta `/app` file and place inside `tech511-sparta-app-dockerfile` folder

   ![alt text](<images/Screenshot 2025-10-24 at 14.21.53.png>)

3. Create a new Dockerfile

   ```
   nano Dockerfile
   ```

4. Steps for the Dockerfile:

   ```
   # Base image
   FROM node:20

   # Label (metadata)
   LABEL maintainer="dennisbbh@gmail.com"
   LABEL description="Sparta Node.js v20 test app (frontend)"

   # Set working directory inside the container
   WORKDIR /usr/src/app

   # Copy app files into the container
   COPY app/ .

   RUN npm install

   # Expose app port (default: 3000)
   EXPOSE 3000

   # Start command
   CMD ["npm", "start"]
   ```

5. You should be able to run three docker commands to get the app running at port 3000 (as well as get the container image which is build pushed to Docker Hub):

- In your terminal (still inside `tech511-sparta-app-dockerfile` folder):


  ![alt text](<images/Screenshot 2025-10-24 at 14.24.17.png>)


   - docker build

     ```
     docker build -t dennisab2/sparta-node-app:v1 .
     ```
      ![alt text](<images/Screenshot 2025-10-24 at 14.28.33.png>)

   - docker run

     ```
     docker run -d -p 3000:3000 --name sparta-app dennisab2/sparta-node-app:v1
     ```
    ![alt text](<images/Screenshot 2025-10-24 at 14.29.09.png>)

    - Visit site at:

      ![alt text](<images/Screenshot 2025-10-24 at 14.30.37.png>)

   - docker push

     ```
     docker push dennisab2/sparta-node-app:v1
     ```
    ![alt text](<images/Screenshot 2025-10-24 at 14.31.29.png>)


1. Force docker to pull a fresh image from Docker Hub to re-run your own app image


   - Stop container:

     ```
     docker stop sparta-app
     ```

   - Remove container:

     ```
     docker rm sparta-app
     ```

   - Remove local image:

     ```
     docker rmi dennisab2/sparta-node-app:v1
     ```

     ![alt text](<images/Screenshot 2025-10-24 at 14.32.19.png>)


   - Re-run (forces Docker to pull image from DockerHub):

     ```
     docker run -d -p 3000:3000 --name sparta-app dennisab2/sparta-node-app:v1
     ```

     ![alt text](<images/Screenshot 2025-10-24 at 14.32.55.png>)

   - Visit site at:

     ```
     http://localhost:3000
     ```
     ![alt text](<images/Screenshot 2025-10-24 at 14.33.37.png>)



## Task: Research Docker Compose

### What is it? 

- Docker Compose is a tool that lets you define and run multi-container Docker applications using a single configuration file called `docker-compose.yml`

- Instead of running multiple docker run commands manually, you describe all your services (like web app, database, cache) in one YAML file — and Compose handles the orchestration for you.

### Why use it?

- Able to start multiple containers (e.g. app, frontend, database) all with one command 
- Able to store settings all in a single YAML file
- Automatically creates a shared network between containers
- Able to easily define all environment variables in one YAML file
- Same config runs anywhere (local, CI/CD, cloud)
- Compose saves time, reduces complexity, and keeps configuration organized.

### How to use it

#### What do you need to install for it to work?

1. Prerequisites:
   - Docker Desktop (Windows / MacOS) (Compose is already included)

     - Check if installed (if get version number it's been installed)

        ```
        docker compose version
        ```

        - If not installed then install using:

          ```
          sudo apt install docker-compose-plugin
          ```

#### How to store your docker compose file?

2. Create a Compose File

   - Create a file named `docker-compose.yml` (it must be stored in your project folder, alongside your Dockerfiles).


#### Find out about these docker compose commands to:

##### Manage your application

- Manage / view application 
  - Shows all containers and their states for the current Compose project

  ```
  docker compose ps
  ```

###### start the application (without detached mode)

```
docker compose up
```

- Runs the services in the foreground, showing live logs in the terminal.

###### start the application (in detached mode)

```
docker compose up -d
```
- what is the difference between running your application with or without detached mode

  - Non Detached: Runs app in terminal and shows live logs 
  - Detached: Runs app in background

###### stop the application

- Stops and removes containers, networks, and temporary volumes created by Compose.

  ```
  docker compose down
  ```

- If you only want to stop but keep containers:

  ```
  docker compose stop
  ```

##### run your application in detached mode

```
docker compose up -d
```

##### check services running with docker compose

- Lists all running containers managed by Compose.

  ```
  docker compose ps
  ```
##### view logs in real-time

- Shows continuous logs for all containers in the Compose project.
  ```
  docker compose logs -f
  ```

- Viewing logs for single service

  ```
  docker compose logs -f web
  ```

##### view docker compose images

```
docker compose images
```

## Task: Use Docker Compose to run app and database containers

1. Create Folder Structure

```
mkdir sparta-compose
cd sparta-compose
```

2. Create a Docker Compose File

```
nano docker-compose.yml
```

```
version: "3.8"

services:
  mongo:
    image: mongo:7.0
    container_name: mongo
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    restart: always

  web:
    image: dennisab2/sparta-node-app:v1
    container_name: sparta-app
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=mongodb://mongo:27017/posts
    depends_on:
      - mongo
    restart: always

volumes:
  mongo-data:
```

3. Start Both Containers

- Run App + DB in non-detached using:
  ```
  docker compose up
  ```
  ![alt text](<images/Screenshot 2025-10-24 at 15.43.23.png>)


- Or run App + DB in detached (background) mode:

  ```
  docker compose up -d
  ```
  ![alt text](<images/Screenshot 2025-10-24 at 15.46.01.png>)

4. Verify its working

   ```
   docker compose ps
   ```
   ![alt text](<images/Screenshot 2025-10-24 at 15.46.27.png>)
   - Visit Site (frontpage):

     ```
     http://localhost:3000
     ```

     ![alt text](<images/Screenshot 2025-10-24 at 15.44.20.png>)

   - Visit (/posts) page (will be blank):

     ```
     http://localhost:3000
     ```

     ![alt text](<images/Screenshot 2025-10-24 at 15.44.03.png>)

5. Create Environment Variable Inside the App (Manual Method)



6. Seed the Database (Manually)

   - Once both containers are running and the DB connection works, seed your Mongo database manually.

   - This will populate the database so your `/posts` page shows sample data.

     ```
     docker exec -it sparta-app node seeds/seed.js
     ```
     ![alt text](<images/Screenshot 2025-10-24 at 15.50.19.png>)

   - Visit Site (Databse should now be seeded and populate with records): 

     ```
     http://localhost:3000/posts
     ```

     ![alt text](<images/Screenshot 2025-10-24 at 15.50.40.png>)

7. Automate the Seeding Process

   - Method 1: Add Command in Docker Compose

     - Add this under your web service in docker-compose.yml:

       ```
       command: bash -c "node seeds/seed.js && npm start"
       ```

   - Method 2: Add in the App’s Dockerfile (last line)

     - This ensures that whenever a container runs, it seeds automatically first.

       ```
       CMD ["bash", "-c", "node seeds/seed.js && npm start"]
       ```

   - Method 3: Use a Separate `Seeder` Service in Docker Compose

     ```
     seeder:
       image: dennisab2/sparta-node-app:v1
       depends_on:
         - mongo
       command: ["node", "seeds/seed.js"]
     ```

     - Can run manually using

       ```
       docker compose run seeder
       ```

8. Check Logs and Containers

   - View logs (live):
     ```
     docker compose logs -f
     ```
   - Stop services:
     ```
     docker compose down
     ```
     ![alt text](<images/Screenshot 2025-10-24 at 16.03.36.png>)

   - Verify images:
     ```
     docker compose images
     ```
     ![alt text](<images/Screenshot 2025-10-24 at 15.57.31.png>)


## Bonus Task: Run the containers on an EC2 instance





## Deliverables:

- A four-minute video which explains how you created a containerised 2-tier app deployment using Docker Compose and the benefits of doing it. The target audience is a non-technical stakeholder.



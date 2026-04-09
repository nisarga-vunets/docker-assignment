# Nisarga-Docker-Assignment-2

---

## Question 1

**Question:**  
What is the relation between an image and a container in docker?

**Answer:**  
In Docker, an image and a container are closely related:

- A **Docker Image** is a read-only template that contains the application, its dependencies, libraries, and configurations.
- A **Docker Container** is a running instance of a Docker image.

### Relationship:
- An image acts as a **blueprint** or **template**
- A container is the **execution** of that blueprint

### Example:
If `nginx` is an image, running it creates a container that serves web pages.

---

## Question 2

**Question:**  
List all the images and the containers in the system.

**Answer:**  
Docker provides commands to list both images and containers available in the system.

**Code:**
```bash
sudo docker images
sudo docker ps -a
```
## Question 3

**Question:**  
Pull the latest image of `nginx` and run it:

a. By naming the container `super-nginx`  
b. By exposing the port on 7001 on the host  
c. In the detached mode  
d. With the environment variable `NGINX_HOST` set to `vunet.local`

**Answer:**  
To run the latest `nginx` container with the given requirements, we use the docker run command with appropriate options.

**Code:**
```bash
docker run -d \
--name super-nginx \
-p 7001:80 \
-e NGINX_HOST=vunet.local \
nginx:latest
```

- **Pulls the Image**  
  `nginx:latest` → Downloads the latest nginx image if it is not already available locally  

- **Runs the Container**  
  `docker run` → Creates and starts a new container from the image  

- **Detached Mode**  
  `-d` → Runs the container in the background  

- **Container Naming**  
  `--name super-nginx` → Assigns a custom name to the container  

- **Port Mapping**  
  `-p 7001:80` → Maps port 7001 on the host to port 80 inside the container  

- **Environment Variable**  
  `-e NGINX_HOST=vunet.local` → Sets an environment variable inside the container  

---

## Question 4

**Question:**  
Get the list of all running containers and stop and remove the `nginx` container

**Answer:**  
To manage containers, Docker provides commands to list running containers and to stop and remove a specific container.

**Code:**
```bash
# List running containers
docker ps

# Stop the container
docker stop super-nginx

# Remove the container
docker rm super-nginx
```
---
## Question 5

**Question:**  
Create a docker volume named `vunet` and run `nginx` again, but this time, attach the volume created to the `/etc/` in the container

**Answer:**  
To persist data and share it between the host and container, Docker volumes are used. Here, we create a volume and attach it to the `/etc/` directory of the nginx container.

**Code:**
```bash
# Create a volume
docker volume create vunet

# Run nginx container with volume attached
docker run -d \
--name super-nginx \
-v vunet:/etc/ \
nginx
```
- **Create Volume**  
  `docker volume create vunet` → Creates a new Docker volume named `vunet`  

- **Run Container**  
  `docker run` → Creates and starts a container  

- **Detached Mode**  
  `-d` → Runs the container in the background  

- **Attach Volume**  
  `-v vunet:/etc/` → Mounts the volume `vunet` to the `/etc/` directory inside the container  

- **Image Used**  
  `nginx` → Runs the nginx container using the default latest image  
---
## Question 6

**Question:**  
Stop and remove the `nginx` container and remove the volume `vunet`

**Answer:**  
To clean up resources, we stop the running container, remove it, and then delete the associated volume.

**Code:**
```bash
# Stop the container
docker stop super-nginx

# Remove the container
docker rm super-nginx

# Remove the volume
docker volume rm vunet
```
---

## Question 7

**Question:**  
Create a `Dockerfile` that:

a. Uses the latest `ubuntu` image  
b. Install `python3.10`  
c. Copy the below python script into the image  
d. Run the python file as the entrypoint  

**Answer:**  

Follow the below steps to create a Docker container with a Python HTTP server:

---

### Step 1: Create Project Folder
```bash
mkdir my-python-server
cd my-python-server 

```
### Step 2: Create Python File
```bash
nano server.py
```
python
import http.server
import socketserver
from http import HTTPStatus

class Handler(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        self.send_response(HTTPStatus.OK)
        self.end_headers()
        self.wfile.write(b'Hello world')

httpd = socketserver.TCPServer(('', 8000), Handler)
print("Serving Http Requests on 8000...")
httpd.serve_forever()

### Step 4: Create Dockerfile
```bash
nano Dockerfile
```

```dockerfile
FROM ubuntu:latest

RUN apt-get update && apt-get install -y python3

COPY server.py /app/server.py

ENTRYPOINT ["python3", "/app/server.py"]
```

### Step 6: Verify Docker Image
```bash
sudo docker images
```

### Step 7: Create and Run Container
```bash
sudo docker run -d --name python-container -p 8000:8000 python-server
```
### Step 8: Verify Running Container
```bash
sudo docker ps
```
---
## Question 8

**Question:**  
Run a container using the image created

**Answer:**  
To run a container from the previously created Docker image, we use the `docker run` command with required options.

**Code:**
```bash
sudo docker run -d --name python-container -p 8000:8000 python-server
```
- **Run Container**  
  `docker run` → Creates and starts a new container  

- **Detached Mode**  
  `-d` → Runs the container in the background  

- **Container Name**  
  `--name python-container` → Assigns a name to the container  

- **Port Mapping**  
  `-p 8000:8000` → Maps port 8000 of host to port 8000 of container  

- **Image Used**  
  `python-server` → Uses the previously created Docker image  
---
## Question 9

**Question:**  
Check if the container is running and has the python process running.

**Answer:**  
To verify the container status and check if the Python process is running inside it, we use the following commands.

**Code:**
```bash
# Check running containers
sudo docker ps

# Check processes inside the container
sudo docker exec python-container ps aux
```
- **List Running Containers**  
  `docker ps` → Displays all currently running containers  

- **Execute Command Inside Container**  
  `docker exec python-container ps aux` → Runs the `ps aux` command inside the container  

- **Verify Python Process**  
  `ps aux` → Lists all running processes; you should see the Python server process running  

---
## Question 10

**Question:**  
**Why are Docker networks used? Create a Docker network named `vunet`.**

**Answer:**   
Docker networks are used to enable communication between containers, isolate container traffic, and manage how containers interact with each other and external systems.  

To create a Docker network named `vunet`:  
```bash
`docker network create vunet`

```
- **Purpose of Docker Networks**  
  Docker networks allow containers to communicate with each other securely and efficiently.  

- **Isolation**  
  They provide isolation between different container groups, improving security.  

- **Custom Network Creation**  
  `docker network create vunet` → Creates a new user-defined network named `vunet`  

- **Container Communication**  
  Containers connected to the same network can communicate using container names as hostnames  

---

## Question 11

**Question:**  
 Again create an `nginx` cluster by attaching the created network `vunet` to it.

**Answer:**    
To create an `nginx` container and attach it to the `vunet` network:  
`docker run -d --name nginx-container --network vunet -p 8080:80 nginx`


- **Run Container**  
  `docker run` → Creates and starts a new container  

- **Detached Mode**  
  `-d` → Runs the container in the background  

- **Container Name**  
  `--name nginx-container` → Assigns a name to the container  

- **Attach Network**  
  `--network vunet` → Connects the container to the `vunet` network  

- **Port Mapping**  
  `-p 8080:80` → Maps port 8080 of host to port 80 of container  

- **Image Used**  
  `nginx` → Uses the official Nginx image to create the container  





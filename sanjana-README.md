# DevOps Capstone Project

## Initial Project Setup

### Step 1: Create the Project Directory

**Purpose:** Creating sanjana-devops-capstone directory to store all files and screenshots.

**Commands:**

```
mkdir sanjana-devops-capstone
```

---

### Step 2: Navigate to the Project Directory

**Purpose:** To enter the newly created project directory.

**Commands:**

```
cd sanjana-devops-capstone
```

---

### Step 3: Create the Screenshots Directory

**Purpose:** Creating screenshots directory to store screenshots of commands, outputs, configuration files, and application execution.

**Command:**

```
mkdir screenshots
```

---

### Step 4: Create the app.py File

**Purpose:** To create the app.py file using the starter code provided.

**Commands:**

```
vim app.py
```

**Code:**
```
import os                # read environment variables and build file paths
from flask import Flask  # small web framework

# Create the web application
app = Flask(__name__)

# The visit count is saved in <DATA_DIR>/visits.txt (default /data).
# Mount a volume on this folder so the count survives a restart.
DATA_FILE = os.path.join(os.getenv("DATA_DIR", "/data"), "visits.txt")

# This function runs every time someone opens the home page "/"
@app.route("/")
def hello():
    # Create the data folder if it does not exist
    os.makedirs(os.path.dirname(DATA_FILE), exist_ok=True)

    # Read the old count; start at 0 on the first visit
    count = 0
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE) as f:
            count = int(f.read() or 0)

    # Add this visit and save the new count
    count += 1
    with open(DATA_FILE, "w") as f:
        f.write(str(count))

    # The greeting can be changed with the GREETING environment variable
    greeting = os.getenv("GREETING", "Hello from Python")

    # Send the text back to the browser or curl
    return f"{greeting}! Visits: {count}\n"

# Start the server when the file is run with: python app.py
# 0.0.0.0 accepts connections from outside the container
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**Screenshot:**

![app.py](screenshots/setup-app.png)

---

### Step 5: Create requirements.txt file

**Purpose:** Creating requirements.txt file containing the requirements of the flask app.

**Command:**

```
vim requirements.txt
```

**Code:**

```
flask
```

**Screenshot:**

![requirements.txt](screenshots/setup-requirements.png)

---

### Step 6: Create the .gitignore file

**Purpose:** Creating .gitignore file to prevent temporary files, virtual environments, and local configuration files from being tracked by Git.

**Command:**

```
vim .gitignore
```

**Code:**

```
.venv/
venv/
__pycache__/
*.pyc
.pytest_cache/
.env
*.log
*.pid
data/
visits.txt
```

**Screenshot:**

![.gitignore](screenshots/setup-gitignore.png)

---

### Step 7: Create the README.md file

**Purpose:** Creating sanjana-README.md file to document all the commands, screenshots, results and code.

**Command:**

```
touch sanjana-README.md
```

---

### Step 8: Open the directory in VS Code

**Purpose:** Opening the directory in VS code to add screenshots and edit sanjana-README.md

**Command:**

```
code .
```

---

### Step 9: View the project directory structure

**Purpose:** To view the files and folders inside the project directory

**Command:**

```
ls
```

---

### Step 10: Create empty Git Repository in Github

**Purpose:** Creating repository to store the project directory

**Screenshot:**

![empty_repo](screenshots/setup-github-repo.png)

---

### Step 11: Push initial Project Setup to Git repository

**Purpose:** Pushing the initial setup code and documentation into github

**Commands:**

```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Sanjanams0509/sanjana-devops-capstone.git
git push -u origin main
```

**Screenshot:**

![initial_setup](screenshots/setup-github.png)

---

### Screenshots of commands and outputs

![terminal_op](screenshots/setup-commands-1.png)

---

## Question 1: Jira Project Management

Step 1: Create a Scrum Project 

Step 2: Create an Epic

Step 3: Create Six Stories

Step 4: Create and Start Sprint

### Screenshots

**Jira Backlog**

![backlog](screenshots/q1-backlog.png)

**Board Initial**

![board_initial](screenshots/q1-board-initial.png)

**Board Final**

![board_final](screenshots/q1-board-final.png)

---

## Question 2: Docker Basics

### Step 1: Check Docker Version

**Purpose:** Checking docker version

**Commands:**

```
docker --version
docker info
```

---

### Step 2: Run Nginx Container

**Purpose:** Creating and running an Nginx container in the name of web-test.

**Command:**

```
docker run -d --name web-test -p 8081:80 nginx
```

---

### Step 3: List Running Containers

**Purpose:** To check whether the Nginx container is running.

**Command:**

```
docker ps
```

---

### Step 4: Access Nginx Webpage

**Purpose:** To verify that the Nginx web server is accessible.

**URL:**

http://localhost:8081

**Screenshot:**

![nginx_webpage](screenshots/q2-nginx-webpage.png)

---

### Step 5: View Container Logs

**Purpose:** To view the logs.

**Command:**

```
docker logs web-test
```

---

### Step 6: Access Container Shell

**Purpose:** To execute the container's shell.

**Commands:**

```
docker exec -it web-test /bin/sh
pwd
ls
exit
```

---

### Step 7: View Container IP Address

**Purpose:** To see the IP address assigned to the container.

**Command:**

```
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web-test
```

---

### Step 8: Stop Container

**Purpose:** To stop the Nginx container.

**Commands:**

```
docker stop web-test
docker ps -a
```

---

### Step 9: Restart Container

**Purpose:** To restart the stopped container.

**Commands:**

```
docker restart web-test
docker ps
```

---

### Step 10: Remove Container

**Purpose:** To remove the Nginx container.

**Commands:**

```bash
docker stop web-test
docker rm web-test
docker ps -a
```

---

### Screenshots

![terminal_op](screenshots/q2-commands-1.png)
![terminal_op](screenshots/q2-commands-2.png)
![terminal_op](screenshots/q2-commands-3.png)
![terminal_op](screenshots/q2-commands-4.png)
![terminal_op](screenshots/q2-commands-5.png)

---

### Difference Between Docker Image and Container

A Docker image is a template for creating a container while a Docker conatiner is an instance of the Docker image.

---

---

## Question 3: Docker Pull

### Step 1: Pull Python Slim Image

**Purpose:** To pull the lightweight Python 3.12 image.

**Command:**

```
docker pull python:3.12-slim
```

---

### Step 2: Pull Nginx Alpine Image

**Purpose:** To download the Nginx-Alpine image.

**Command:**

```
docker pull nginx:alpine
```

---

### Step 3: Pull Standard Python Image

**Purpose:** To download the standard Python image.

**Command:**

```
docker pull python:3.12
```

---

### Step 4: List Docker Images

**Purpose:** To display downloaded images and compare the sizes of the standard and slim Python images.

**Commands:**

```
docker images
docker image ls python
```

**Image Size Comparison**

python:3.12 = 1.6 GB
python:3.12-slim = 177 MB

---

### Step 5: Show Image Digest

**Purpose:** To view the digest of the Python slim image.

**Command:**

```
docker image inspect python:3.12-slim --format '{{json .RepoDigests}}'
```

---

### Step 6: Pull Image Using Digest

**Purpose:** To retrieve an image using its digest.

**Command:**

```
docker pull python@sha256:df5f432ededef71dda688441d1e57f631b2427541ac6cce5cf65da41745d3f76
```

---

### Screenshots

![terminal_op](screenshots/q3-commands-1.png)
![terminal_op](screenshots/q3-commands-2.png)

---

### Why is the latest tag risky in production?

the image concerned with latest tag may change as it does not gurantee a fixed image version thereby causing
compatibility issues and failures.

---

## Question 4: Docker Image

### Step 1: Create Dockerfile

**Purpose:** Creating Dockerfile to define instructions required to build the app.

**Command:**

```
vim Dockerfile
```

**Code:**

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

RUN groupadd --gid 10001 appgroup && \
    useradd --uid 10001 --gid appgroup --create-home appuser && \
    mkdir -p /data && \
    chown appuser:appgroup /data

COPY --chown=appuser:appgroup app.py .

USER appuser

EXPOSE 5000

CMD ["python", "app.py"]
```

**Screenshot:**

![Dockerfile](screenshots/q4-dockerfile.png)

---

### Step 2: Create .dockerignore

**Purpose:** Creating .dcokerignore file to exclude unnecessary files from the Docker build.

**Command:**

```
vim .dockerignore
```

**Code:**

```
.git
.gitignore
.venv/
venv/
__pycache__/
*.pyc
.pytest_cache/
.env
screenshots/
README.md
data/
*.log
*.pid
```

**Screenshot:**

![.dockerignore](screenshots/q4-dockerignore.png)

---

### Step 3: Build Image v1

**Purpose:** To build and verify the first version of the Flask application image.

**Command:**

```
docker build --progress=plain -t hello-app:v1 . 2>&1 | tee q4-build-v1.log
docker images hello-app
```

---

### Step 4: Run and Test Image v1

**Purpose:** To test whether the Flask application runs successfully inside a Docker container.

**Commands:**

```
docker run -d --name hello-v1 -p 5000:5000 hello-app:v1
docker ps
curl http://localhost:5000
```

---

### Step 5: Verify Non-Root User

**Purpose:** To confirm that the applivation can be accessed by non-root user.

**Commands:**

```
docker exec hello-v1 id
docker exec hello-v1 ls -ld /data
```

---

### Step 6: Stop and Remove v1 Container

**Purpose:** To stop the existing container and free port 5000.

**Commands:**

```
docker stop hello-v1
docker rm hello-v1
```

---

### Step 7: Modify Application Code

**Purpose:** Creatinh hello-app v2 and checking for caching

**Command:**

```
vim app.py
```

**Code:**

```
import os                # read environment variables and build file paths
from flask import Flask  # small web framework

# Create the web application
app = Flask(__name__)

# The visit count is saved in <DATA_DIR>/visits.txt (default /data).
# Mount a volume on this folder so the count survives a restart.
DATA_FILE = os.path.join(os.getenv("DATA_DIR", "/data"), "visits.txt")

# This function runs every time someone opens the home page "/"
@app.route("/")
def hello():
    # Create the data folder if it does not exist
    os.makedirs(os.path.dirname(DATA_FILE), exist_ok=True)

    # Read the old count; start at 0 on the first visit
    count = 0
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE) as f:
            count = int(f.read() or 0)

    # Add this visit and save the new count
    count += 1
    with open(DATA_FILE, "w") as f:
        f.write(str(count))

    # The greeting can be changed with the GREETING environment variable
    greeting = os.getenv("GREETING", "Hello from Python")

    # Send the text back to the browser or curl
    return f"{greeting}! Visits: {count}\n"

# Start the server when the file is run with: python app.py
# 0.0.0.0 accepts connections from outside the container
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**Screenshot:**

![app.py](screenshots/q4-modified-app.png)

---

### Step 8: Build Image v2

**Purpose:** Rebuilding the application.

**Command:**

```
docker build --progress=plain -t hello-app:v2 . 2>&1 | tee q4-build-v2.log
```

---

### Step 9: Run and Test Image v2

**Purpose:** To test the updated Flask application.

**Commands:**

```
docker run -d --name creenshot:**
```

---

### Step 10: View Docker Image History

**Purpose:** To examine the Docker image layers.

**Command:**

```
docker history hello-app:v2
```

---

### Step 11: Push Image to Docker Hub

**Purpose:** To publish the Docker image to a Dockerhub.

**Commands:**

```
docker login
docker tag hello-app:v2 YOUR_DOCKERHUB_USERNAME/sanjana-devops-capstone
docker push YOUR_DOCKERHUB_USERNAME/sanjana-devops-capstone
```

**Docker Hub Repository:**

https://hub.docker.com/r/sanjana0912/sanjana-devops-capstone

**Screenshots:**

![dockerhub](screenshots/q4-dockerhub.png)

---

### Screenshots

![terminal_op](screenshots/q4-commands-1.png)
![terminal_op](screenshots/q4-commands-2.png)
![terminal_op](screenshots/q4-commands-3.png)
![terminal_op](screenshots/q4-commands-4.png)
![terminal_op](screenshots/q4-commands-5.png)

---

## Question 5: Docker Volume

### Step 1: Create a Named Volume

**Purpose:** Creating volume the python application.

**Commands:**

```
docker volume create hello-data
docker volume ls
docker volume inspect hello-data
```

---

### Step 2: Configure Volume Permissions

**Purpose:** Allowing non-root user to write to the mounted volume.

**Command:**

```
docker run --rm \
  --user root \
  -v hello-data:/data \
  python:3.12-slim \
  chown 10001:10001 /data
```

---

### Step 3: Run Flask Application with Volume

**Purpose:** Mounting volume at /data and verifying it.

**Command:**

```
docker run -d \
  --name hello-volume-1 \
  -p 5000:5000 \
  -v hello-data:/data \
  hello-app:v2
docker ps
```

---

### Step 4: Call Application Five Times

**Purpose:** Calling the application 5 times and checking corresponding visit count.

**Command:**

```
for i in {1..5}; do curl http://localhost:5000; done
```

---

### Step 5: Remove the Container

**Purpose:** Removing the container.

**Commands:**

```
docker stop hello-volume-1
docker rm hello-volume-1
docker ps -a
docker volume ls
```

---

### Step 6: Create Another Container

**Purpose:** Creating new container and calling the application.

**Commands:**

```
docker run -d \
  --name hello-volume-2 \
  -p 5000:5000 \
  -v hello-data:/data \
  hello-app:v2
curl http://localhost:5000
```

---

### Step 7: Create a Bind Mount Test File

**Purpose:** Creating a bind mount file.

**Commands:**

```
echo "Original content" > bind-test.txt
cat bind-test.txt
```

---

### Step 8: Run Container with Bind Mount

**Purpose:** To mount the project directory inside a python container.

**Command:**

```
docker run -d \
  --name bind-test \
  --mount type=bind,source="$(pwd)",target=/app \
  python:3.12-slim \
  sleep infinity
```

---

### Step 9: Verify and Modify Bind-Mounted File

**Purpose:** Changing the bind mount file and testing it.

**Commands:**

```
docker exec bind-test cat /app/bind-test.txt
echo "Updated content from Ubuntu" > bind-test.txt
cat bind-test.txt
docker exec bind-test cat /app/bind-test.txt
```

---

### Step 10: Remove Bind Mount Container

**Purpose:** removing container.

**Commands:**

```bash
docker stop bind-test
docker rm bind-test
```

---

### Screenshots

![terminal_op](screenshots/q5-commands-1.png)
![terminal_op](screenshots/q5-commands-2.png)
![terminal_op](screenshots/q5-commands-3.png)

---

### Difference Between Named Volumes and Bind Mounts

Named volumes are managed by Docker and is used for persistent application data while Bind Mount is uses a host directory and is suitable for sharing files.

---

## Question 6: Docker Network

### Step 1: Create Custom Bridge Network

**Purpose:** Creating bridge network for inter communication.

**Commands:**

```
docker network create --driver bridge hello-net
docker network ls
```

---

### Step 2: Run First Container

**Purpose:** Starting the application on bridge network and verifying it.

**Command:**

```
docker run -d \
  --name web1 \
  --network hello-net \
  hello-app:v2
docker ps
```

---

### Step 3: Run Second Container

**Purpose:** Creating another container on the same bridge network and verifying it.

**Command:**

```
docker run -d \
  --name web2 \
  --network hello-net \
  hello-app:v2
docker ps
```

---

### Step 4: Test Container Communication

**Purpose:** testing communication between web1 and web2

**Command:**

```
docker exec web2 python -c "import urllib.request; print(urllib.request.urlopen('http://web1:5000').read().decode())"
```

---

### Step 5: Inspect Custom Network

**Purpose:** Checking the IP addresses of containers.

**Commands:**

```
docker network inspect hello-net
docker inspect -f '{{.NetworkSettings.Networks.hello-net.IPAddress}}' web1
docker inspect -f '{{.NetworkSettings.Networks.hello-net.IPAddress}}' web2
```

---

### Step 6: Remove Custom Network Containers

**Purpose:** Removing network containers.

**Commands:**

```
docker stop web1 web2
docker rm web1 web2
```

---

### Step 7: Run Containers on Default Bridge

**Purpose:** Running the containers in bridge network.

**Commands:**

```
docker run -d --name web1 --network bridge hello-app:v2
docker run -d --name web2 --network bridge hello-app:v2
```

---

### Step 8: Test Default Bridge Communication

**Purpose:** testing bridge network.

**Command:**

```
docker exec web2 python -c "import urllib.request; print(urllib.request.urlopen('http://web1:5000').read().decode())"
```

---

### Step 9: Remove Test Containers

**Purpose:** Deleting the containers.

**Commands:**

```
docker stop web1 web2
docker rm web1 web2
```

---

### Screenshots

![teminal_op](screenshots/q6-commands-1.png)
![teminal_op](screenshots/q6-commands-2.png)
![teminal_op](screenshots/q6-commands-3.png)
![teminal_op](screenshots/q6-commands-4.png)
![teminal_op](screenshots/q6-commands-5.png)

---

### Difference Between Custom and Default Bridge Networks

Custom bridge networks are created manually and supports communication using container names while dafult bridge networks are automatically created and supports communication using IP address.

---

## Question 7: Docker Compose

### Step 1: Create Docker Compose File

**Purpose:** Creating docker-compose.yaml file to manage the python app using YAML configuration file.

**Command:**

```
vim docker-compose.yml
```

**Code:**

```
services:

  web1:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    environment:
      GREETING: ${GREETING}
    volumes:
      - hello-shared-data:/data
    networks:
      - hello-compose-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://localhost:5000')"
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 10s

  web2:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "5003:5000"
    environment:
      GREETING: ${GREETING}
    volumes:
      - hello-shared-data:/data
    networks:
      - hello-compose-net
    depends_on:
      web1:
        condition: service_healthy

volumes:
  hello-shared-data:

networks:
  hello-compose-net:
    driver: bridge
```

**Screenshot:**

![docker-compose.yaml](screenshots/q7-docker-compose.png)

---

### Step 2: Create Environment File

**Purpose:** Providing greeting as environment variable.

**Command:**

```
vim .env
```

**Content:**

```
GREETING=Hello from Docker Compose
```

**Screenshot:**

![.env](screenshots/q7-env.png)

---

### Step 3: Check Compose Configuration

**Purpose:** To check the Compose YAML configuration.

**Command:**

```
docker compose config
```

---

### Step 4: Configure Shared Volume

**Purpose:** To create a volume and set permissions for the non-root user.

**Commands:**

```
docker volume create hello-shared-data
docker run --rm \
  --user root \
  -v hello-shared-data:/data \
  python:3.12-slim \
  chown 10001:10001 /data
```

---

### Step 5: Start Docker Compose Stack

**Purpose:** To build and start both Flask services.

**Command:**

```
docker compose up -d --build
```

---

### Step 6: Check Service Status

**Purpose:** To verify that both services are running.

**Command:**

```
docker compose ps
```

---

### Step 7: View Logs

**Purpose:** To see logs.

**Commands:**

```
docker compose logs --tail=20
```

---

### Step 8: Test Both Services

**Purpose:** Testing whether both the services are accessible on their assigned ports.

**Commands:**

```
curl http://localhost:5000
curl http://localhost:5003
```

---

### Step 9: checl Shared Volume

**Purpose:** To check the volume configuration.

**Commands:**

```
docker volume ls
docker volume inspect hello-shared-data
```

---

### Step 10: Stop Docker Compose Stack

**Purpose:** To stop and remove the containers without deleting data.

**Commands:**

```
docker compose down
docker compose ps
docker volume ls
```

---

### Screenshot:

![terminal_op](screenshots/q7-commands-1.png)
![terminal_op](screenshots/q7-commands-2.png)
![terminal_op](screenshots/q7-commands-3.png)
![terminal_op](screenshots/q7-commands-4.png)
![terminal_op](screenshots/q7-commands-5.png)

---

## Question 8: Kubernetes on Minikube

### Step 1: Verify Minikube and Kubernetes Tools

**Purpose:** To verify that Minikube, kubectl and Docker are available.

**Commands (Windows PowerShell):**

```
minikube version
kubectl version --client
docker version
```

---

### Step 2: Start Minikube

**Purpose:** To start a local Kubernetes cluster using the Docker driver.

**Commands:**

```
minikube start --driver=docker
minikube status
```

---

### Step 3: Display Cluster Information

**Purpose:** To verify the Kubernetes control plane and cluster connectivity.

**Command:**

```
kubectl cluster-info
```

---

### Step 4: Display Nodes

**Purpose:** To check Kubernetes nodes and their status.

**Commands:**

```
kubectl get nodes
kubectl get nodes -o wide
```

---

### Step 5: Display System Pods

**Purpose:** To view Kubernetes system components.

**Commands:**

```
kubectl get pods -n kube-system
kubectl get pods -n kube-system -o wide
```

---

### Step 6: Create Namespace

**Purpose:** To create a dedicated namespace for the capstone application.

**Commands:**

```
kubectl create namespace capstone
kubectl get namespaces
```

---

### Step 7: Load Docker Image into Minikube

**Purpose:** To make the python application Docker image available to the Kubernetes cluster.

**Commands:**

```
docker images hello-app
minikube image load hello-app:v2
```
---

### Screenshots

![terminal_op](screenshots/q8-commands-1.png)
![terminal_op](screenshots/q8-commands-2.png)
![terminal_op](screenshots/q8-commands-3.png)

## Kubernetes Component Roles

- API Server: Handles requests to the Kubernetes cluster.
- Scheduler: Assigns pods to suitable nodes. 
- etcd: Stores cluster configuration and state.
- Kubelet: Ensures assigned pods and containers run on nodes.

---

## Question 9: Kubernetes Containers

### Step 1: Verify Cluster, Namespace, and Image

**Purpose:** Confirm the `capstone-cluster` minikube profile, `capstone` namespace, and `hello-app:v2` image before applying manifests.

**Commands:**

```
minikube status -p capstone-cluster
kubectl config use-context capstone-cluster
kubectl get nodes
kubectl get namespace capstone
minikube -p capstone-cluster image ls | Select-String "hello-app"
```

---

### Step 2: Create and Apply Deployment Manifest

**Purpose:** Deploying two replicas of hello-app:v2

**Command:**

```
kubectl apply -f C:\minikube-transfer\deployment.yaml
kubectl get deployments -n capstone
kubectl get pods -n capstone
kubectl rollout status deployment/hello-deployment -n capstone
kubectl describe pods -n capstone
kubectl get events -n capstone --sort-by=.metadata.creationTimestamp
```

**Code:**

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-deployment
  namespace: capstone
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello-app
  template:
    metadata:
      labels:
        app: hello-app
    spec:
      containers:
        - name: hello-app
          image: hello-app:v2
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 5000
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "250m"
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 15
            periodSeconds: 20
```

**Screenshot:**

![deployment.yaml](screenshots/q9-deployment.png)

---

### Step 3: Create and Apply NodePort Service

**Purpose:** Exposing hello-deployment on port 30080 and open a tunnel URL via minikube on Windows.

**Commands:**

```
kubectl apply -f C:\minikube-transfer\service.yaml
kubectl get services -n capstone
minikube -p capstone-cluster service hello-service -n capstone --url
```

**Code:**

```
apiVersion: v1
kind: Service
metadata:
  name: hello-service
  namespace: capstone
spec:
  type: NodePort
  selector:
    app: hello-app
  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 30080
```

**Screenshot:**

![service.yaml](screenshots/q9-service.png)

---

### Step 4: Test App Response

**Purpose:** Verify the live HTTP response of the python app.

**Command:**

```
curl.exe -i [http://127.0.0.1:62620/](http://127.0.0.1:62620/)
```

---

### Step 5: Scale to 4 Replicas and Replace a Pod

**Purpose:** Scale hello-deployment to 4 replicas, delete one pod, and confirm Kubernetes recreates it.

**Commands:**

```
kubectl scale deployment/hello-deployment -n capstone --replicas=4
kubectl get pods -n capstone
$pod = (kubectl get pods -n capstone -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod $pod -n capstone
kubectl get pods -n capstone -w
```

---

### Step 6: Rolling Update and Rollback

**Purpose:** Tag hello-app:v2 as hello-app:v3 inside capstone-cluster 

**Commands:**

```
minikube -p capstone-cluster ssh -- "ctr -n k8s.io images tag docker.io/library/hello-app:v2 docker.io/library/hello-app:v3"
kubectl set image deployment/hello-deployment hello-app=hello-app:v3 -n capstone
kubectl rollout status deployment/hello-deployment -n capstone
kubectl rollout undo deployment/hello-deployment -n capstone
kubectl rollout status deployment/hello-deployment -n capstone
minikube -p capstone-cluster ssh -- "sudo ctr -n k8s.io images tag docker.io/library/hello-app:v2 docker.io/library/hello-app:v3"
kubectl set image deployment/hello-deployment hello-app=hello-app:v3 -n capstone
kubectl rollout status deployment/hello-deployment -n capstone
kubectl rollout history deployment/hello-deployment -n capstone
kubectl rollout undo deployment/hello-deployment -n capstone
kubectl rollout status deployment/hello-deployment -n capstone
kubectl rollout history deployment/hello-deployment -n capstone
```

---

### Screenshots:

![terminal_op](screenshots/q9-commands-1.png)
![terminal_op](screenshots/q9-commands-2.png)
![terminal_op](screenshots/q9-commands-3.png)

---

## Question 10: Kubernetes Volume

### Step 1: Create ConfigMap Manifest

**Purpose:** Creating a ConfigMap holding a text file to be mounted as a read-only volume at /config.

**Command**

```
vim configmap.yaml
```

**Code:**

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: hello-config
  namespace: capstone
data:
  app-note.txt: |
    Environment: capstone-minikube
    Mount: read-only at /config
    Managed by: Question 10
```

**Screenshot:**

![configmap.yaml](screenshots/q10-configmap.png)

---

### Step 2: Create PersistentVolumeClaim Manifest

**Purpose:** Creating a pvc.yaml file so the visit count in /data survives pod restarts and deletions.

**Code:**

```
vim pvc.yaml
```

**Code:**

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: hello-data-pvc
  namespace: capstone
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

**Screenshot:**

![pvc.yaml](screenshots/q10-pvc.png)

---

### Step 3: Update Deployment Manifest

**Purpose:** Scale hello-deployment to 1 replica, and mount pvc.yaml and configmap.yaml by creating deployment.yaml file.

**Command:**

```
vim deployment.yaml
```

**Code:**

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-deployment
  namespace: capstone
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-app
  template:
    metadata:
      labels:
        app: hello-app
    spec:
      securityContext:
        fsGroup: 10001
      containers:
        - name: hello-app
          image: hello-app:v2
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 5000
          env:
            - name: DATA_DIR
              value: /data
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "250m"
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: 5000
            initialDelaySeconds: 15
            periodSeconds: 20
          volumeMounts:
            - name: data-volume
              mountPath: /data
            - name: config-volume
              mountPath: /config
              readOnly: true
      volumes:
        - name: data-volume
          persistentVolumeClaim:
            claimName: hello-data-pvc
        - name: config-volume
          configMap:
            name: hello-config
```

**Screenshot:**

![deployment.yaml](screenshots/q10-modified-deployment.png)

---

### Step 4: Copy Manifests from WSL to Windows

**Purpose:** Transfer the YAML files from WSL to C:\minikube-transfer\ so PowerShell can apply them to the Windows minikube cluster.

**Commands:**

```
cp configmap.yaml pvc.yaml deployment.yaml /mnt/c/minikube-transfer/
ls -la /mnt/c/minikube-transfer/
```

---

### Step 5: Apply Manifests and Verify PV/PVC

**Purpose:** Apply the ConfigMap, PersistentVolumeClaim, and updated Deployment, then confirm the PVC is Bound and the single pod is running.

**Commands:**

```
Get-ChildItem C:\minikube-transfer\configmap.yaml, C:\minikube-transfer\pvc.yaml, C:\minikube-transfer\deployment.yaml

kubectl apply -f C:\minikube-transfer\configmap.yaml
kubectl apply -f C:\minikube-transfer\pvc.yaml
kubectl apply -f C:\minikube-transfer\deployment.yaml

kubectl get pv,pvc -n capstone
kubectl rollout status deployment/hello-deployment -n capstone
kubectl get pods -n capstone -o wide
```

---

### Step 6: Expose Service Tunnel

**Purpose:** Open a local tunnel URL for hello-service via minikube on Windows

**Command:**

```
minikube -p capstone-cluster service hello-service -n capstone --url
```

---

### Step 7: Test Persistence Across Pod Deletion and Verify `/config`

**Purpose:** Call the app, delete the pod, wait for Kubernetes to recreate it, call the app again to confirm the visit count persists, and inspect /config and /data inside the new pod.

**Commands:**

```
$url = "[http://127.0.0.1:64698](http://127.0.0.1:64698)"
curl.exe -i "$url/"
$pod = (kubectl get pods -n capstone -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod $pod -n capstone
kubectl wait --for=condition=Ready pod -l app=hello-app -n capstone --timeout=120s
curl.exe -i "$url/"
$pod = (kubectl get pods -n capstone -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n capstone $pod -- ls -la /config /data
kubectl exec -n capstone $pod -- cat /config/app-note.txt
kubectl exec -n capstone $pod -- cat /data/visits.txt
```

---


### Screenshots:

![terminal_op](screenshots/q10-commands-1.png)
![terminal_op](screenshots/q10-commands-2.png)
![terminal_op](screenshots/q10-commands-3.png)

---

### Difference between emptydir and persistent volume claim (PVC)

emptydir is deleted permanently when pod is removed or deleted while pvc has a lifecycle independent of the pod.

---

## Question 11: Ansible Playbook

### Step 1: Verify App Files and Ansible in WSL

**Purpose:** Confirm app.py, requirements.txt, and Dockerfile are present and Ansible is installed before creating the playbook.

**Commands:**

```
ls
ansible --version
```

---

### Step 2: Create Ansible Folder Structure and Stage App Files

**Purpose:** Organize the Ansible inventory, playbook, and staged application files inside ansible directory.

**Commands:**

```
mkdir ansible
cd ansible
mkdir files
cd ..
cp app.py requirements.txt Dockerfile ansible/files/
```

---

### Step 3: Create Local Inventory File

**Purpose:** Define localhost with a local connection so Ansible runs tasks directly in WSL.

**Command:**

```
vim ansible/inventory.ini
```

**Code:**

```
[local]
localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3
```

**Screenshot:**

![inventory.ini](screenshots/q11-inventory.png)

---

### Step 4: Create Ansible Playbook

**Purpose:** Create deploy.yml file which works as a playbook.

**Command (in WSL):**

```
vim ansible/deploy.yml
```

**Code:**

```
---
- name: Deploy Hello Python App with Docker
  hosts: local
  gather_facts: false
  vars:
    app_dir: /opt/hello-app
    image_name: hello-app
    image_tag: ansible
    app_port: 5002
    container_name: hello-app-ansible

  tasks:
    - name: Create application directory
      ansible.builtin.file:
        path: "{{ app_dir }}"
        state: directory
        mode: "0755"

    - name: Copy application files
      ansible.builtin.copy:
        src: "files/{{ item }}"
        dest: "{{ app_dir }}/{{ item }}"
        mode: "0644"
      loop:
        - app.py
        - requirements.txt
        - Dockerfile
      register: app_files_copy

    - name: Check if target Docker image already exists
      ansible.builtin.command:
        argv:
          - docker
          - image
          - inspect
          - "{{ image_name }}:{{ image_tag }}"
      register: image_inspect
      failed_when: false
      changed_when: false

    - name: Build Docker image when missing or app files changed
      ansible.builtin.command:
        argv:
          - docker
          - build
          - -t
          - "{{ image_name }}:{{ image_tag }}"
          - "{{ app_dir }}"
      when: image_inspect.rc != 0 or app_files_copy.changed
      register: image_build
      changed_when: image_build.rc == 0

    - name: Inspect running container
      ansible.builtin.command:
        argv:
          - docker
          - inspect
          - -f
          - "{{ '{{.State.Running}}' }}"
          - "{{ container_name }}"
      register: container_inspect
      failed_when: false
      changed_when: false

    - name: Run application container on target port
      ansible.builtin.command:
        argv:
          - docker
          - run
          - -d
          - --name
          - "{{ container_name }}"
          - -p
          - "{{ app_port }}:5000"
          - -e
          - "GREETING=Hello from Ansible"
          - "{{ image_name }}:{{ image_tag }}"
      when: container_inspect.rc != 0 or container_inspect.stdout | trim != 'true'
      register: container_run
      changed_when: container_run.rc == 0

    - name: Check that the app URL returns HTTP 200
      ansible.builtin.uri:
        url: "[http://127.0.0.1](http://127.0.0.1):{{ app_port }}/"
        method: GET
        status_code: 200
      register: app_check
      retries: 10
      delay: 2
      until: app_check.status == 200
```

**Screenshot:**

![deploy.yml](screenshots/q11-deploy-1.png)
![deploy.yml](screenshots/q11-deploy-2.png)

---

### Step 5: Prepare Target Directory Permissions

**Purpose:** Ensure /opt/hello-app exists and is writable by the WSL user.

**Commands:**

```
sudo mkdir -p /opt/hello-app
sudo chown "$USER:$USER" /opt/hello-app
ls -ld /opt/hello-app
```

---

### Step 6: Run Playbook Twice for Idempotency

**Purpose:** Deploy the application on the first run and verify the second run makes no unnecessary changes.

**Commands:**

```
ansible-playbook -i ansible/inventory.ini ansible/deploy.yml
ansible-playbook -i ansible/inventory.ini ansible/deploy.yml
```

---

### Step 7: Verify Container and Endpoint

**Purpose:** Confirm the hello-app-ansible container is running on port 5002 and returning HTTP 200.

**Commands:**

```
docker ps --filter "name=hello-app-ansible"
curl -i [http://127.0.0.1:5002/](http://127.0.0.1:5002/)
```

---

### Screenshots:

![terminal_op](screenshots/q11-commands-1.png)
![terminal_op](screenshots/q11-commands-2.png)
![terminal_op](screenshots/q11-commands-3.png)

---

## Question 12: Jenkins Simple Pipeline

### Step 1: Install python3-venv and Required Tools on the Jenkins Server

**Purpose:** Install python3, python3-venv, python3-pip, curl, and procps inside the jenkins Docker container so the pipeline can create a virtual environment, run pytest, manage background processes, and verify the endpoint.

**Commands:**

```
docker exec -u root -it jenkins bash -c '
  apt-get update &&
  apt-get install -y --no-install-recommends python3 python3-venv python3-pip curl procps
'
docker exec -u root jenkins python3 --version
```

---

### Step 2: Create test_app.py at the Repository Root

**Purpose:** Add a pytest unit test using a temporary DATA_DIR so tests remain isolated.

**Command:**

```
vim test_app.py
```

**Code:**

```
import importlib


def test_index_route_with_temp_data_dir(tmp_path, monkeypatch):
    monkeypatch.setenv("DATA_DIR", str(tmp_path))
    monkeypatch.setenv("GREETING", "Hello from pytest")

    import app as app_module
    importlib.reload(app_module)

    client = app_module.app.test_client()
    response = client.get("/")

    assert response.status_code == 200
    assert (tmp_path / "visits.txt").exists()
```

**Screenshot:**

![test_app.py](screenshots/q12-test-app.png)

---

### Step 3: Create the Declarative Jenkinsfile

**Purpose:** Define the 5-stage declarative pipeline running directly on the Jenkins server.

**Command:**

```
vim Jenkinsfile
```

**Code:**

```groovy
pipeline {
    agent any

    environment {
        APP_PORT = '5001'
        DATA_DIR = '/tmp/hello-app-data'
        VENV_DIR = "${WORKSPACE}/.venv"
        PID_FILE = '/tmp/hello-app-5001.pid'
        LOG_FILE = '/tmp/hello-app-5001.log'
        JENKINS_NODE_COOKIE = 'dontKillMe'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                sh '''
                    set -e
                    python3 -m venv "${VENV_DIR}"
                    "${VENV_DIR}/bin/pip" install --upgrade pip
                    "${VENV_DIR}/bin/pip" install -r requirements.txt pytest
                    mkdir -p "${DATA_DIR}"
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    set -e
                    "${VENV_DIR}/bin/pytest" -v
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set -e
                    if [ -f "${PID_FILE}" ]; then
                        OLD_PID=$(cat "${PID_FILE}")
                        if kill -0 "${OLD_PID}" 2>/dev/null; then
                            kill "${OLD_PID}" || true
                            sleep 1
                        fi
                        rm -f "${PID_FILE}"
                    fi
                    pkill -f "flask --app app run.*--port ${APP_PORT}" || true

                    export DATA_DIR="${DATA_DIR}"
                    export FLASK_APP=app
                    nohup "${VENV_DIR}/bin/flask" --app app run --host 0.0.0.0 --port "${APP_PORT}" > "${LOG_FILE}" 2>&1 < /dev/null &
                    echo $! > "${PID_FILE}"
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    set -e
                    for i in $(seq 1 15); do
                        if curl -fsS "[http://127.0.0.1](http://127.0.0.1):${APP_PORT}/" > /tmp/app_response.txt; then
                            break
                        fi
                        sleep 1
                    done
                    curl -i "[http://127.0.0.1](http://127.0.0.1):${APP_PORT}/"
                    echo "${BUILD_NUMBER}" > version.txt
                '''
                archiveArtifacts artifacts: 'app.py,requirements.txt,test_app.py,version.txt', fingerprint: true
            }
        }
    }
}
```

**Screenshot:**

![Jenkinsfile](screenshots/q12-jenkinsfile.png)

---

### Step 4: Configure and Run the Pipeline Job in Jenkins

**Purpose:** Connect Jenkins to the Git repository (https://github.com/Sanjanams0509/sanjana-devops-capstone.git) and run the pipeline job.

**Screenshot:**

![stage-view](screenshots/q12-initial-run-1.png)
![stage-view](screenshots/q12-initial-run-2.png)
![stage-view](screenshots/q12-initial-run-3.png)

---

### Step 5: Update the Greeting, Push, and Re-Run

**Purpose:** Confirm the pipeline picks up code changes from Git and rerun it

![stage-view](screenshots/q12-second-run-1.png)
![stage-view](screenshots/q12-second-run-2.png)
![stage-view](screenshots/q12-second-run-3.png)

---

### Screenshots:

![terminal_op](screenshots/q12-commands-1.png)
![terminal_op](screenshots/q12-commands-2.png)
![terminal_op](screenshots/q12-commands-3.png)

---

## Conclusion

Through this capstone project, I learned how to take a Python Flask app from initial planning in Jira to full 
containerization, orchestration, and automation using Docker, Compose, Kubernetes on minikube, Ansible, and Jenkins.
During the project, I faced issues with the Kubernetes setup on minikube and Python virtual environment (venv) 
errors in the Jenkins pipeline. I resolved these by properly configuring the Docker driver and loading local images 
into minikube, and by installing python3-venv on the Jenkins server so the pipeline could build the environment 
cleanly.

---
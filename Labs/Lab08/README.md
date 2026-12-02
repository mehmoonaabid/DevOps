
# Lab 8: Building, Networking, and Publishing Docker Applications

`Docker` `Ubuntu` `MongoDB` `Node.js` `Screenshots`

| | |
|---|---|
| **Student** | Mehmoona Abid (mehmoonaabid) |
| **Roll number** | 2023-BCS-097 |
| **Section** | A |
| **Environment** | Ubuntu server, Docker |
| **Course** | DevOps |
| **Repository** | https://github.com/mehmoonaabid/DevOps |
| **Submission** | `Labs/Lab08` in the DevOps repository |

## Overview

This lab builds Docker images from Ubuntu, compares CMD and ENTRYPOINT, connects containers over user-defined networks, runs MongoDB with mongo-express, and runs a Node.js app inside Docker.

## Contents

- [Folder structure](#folder-structure)
- [Summary of tasks](#summary-of-tasks)
- [Task 1: Image that prints a file](#task-1-image-that-prints-a-file)
- [Task 2: HTML page on port 3000](#task-2-html-page-on-port-3000)
- [Task 3: CMD vs ENTRYPOINT](#task-3-cmd-vs-entrypoint)
- [Task 4: Container networking](#task-4-container-networking)
- [Task 5: MongoDB and mongo-express](#task-5-mongodb-and-mongo-express)
- [Task 6: Node.js app with MongoDB](#task-6-nodejs-app-with-mongodb)
- [Bonus: AWS CLI](#bonus-aws-cli)
- [Troubleshooting notes](#troubleshooting-notes)
- [Cleanup](#cleanup)

## Folder structure

```
Lab08/
├── README.md
├── task1/
│   ├── Dockerfile
│   └── myfile
├── task2/
│   └── Dockerfile
├── task3/
│   ├── cmd/
│   │   └── Dockerfile
│   └── entrypoint/
│       └── Dockerfile
└── screenshots/          # task1_* to task6_* and bonus_aws_cli_version.png
```

## Summary of tasks

| Task | Goal | Key image / container | Port |
|---|---|---|---|
| 1 | Print a file from a container | `my-ubuntu:1.0`, `my-ubuntu-demo` | - |
| 2 | Serve an HTML page | `my-ubuntu:1.1`, `my-ubuntu-web` | 3000 (host 3002) |
| 3 | Compare CMD and ENTRYPOINT | `my-image:cmd`, `my-image:entrypoint` | - |
| 4 | Name-based networking on `app-net` | `nginx:alpine`, `alpine`, `ubuntu` | - |
| 5 | MongoDB with mongo-express | `mongodb`, `mongo-express` | 8081 |
| 6 | Node.js app in Docker | `my-app:1.0`, `my-app` | 3000 |

## Task 1: Image that prints a file

**Dockerfile** (`task1/Dockerfile`)

```dockerfile
FROM ubuntu
LABEL maintainer="you@gmail.com"
COPY myfile /app/
RUN echo "my text" >> /app/myfile
ADD https://www.python.org/static/community_logos/python-logo.png /app/
WORKDIR /app
CMD ["cat", "myfile"]
```

| Instruction | Purpose |
|---|---|
| `COPY` | Copies `myfile` into `/app/` |
| `RUN` | Appends a line while the image is built |
| `ADD` | Downloads the Python logo from a URL |
| `WORKDIR` | Sets `/app` as the working directory |
| `CMD` | Prints `myfile` when the container starts |

**Commands**

```bash
docker build -t my-ubuntu:1.0 .
docker images
docker run --name my-ubuntu-demo my-ubuntu:1.0
docker logs my-ubuntu-demo
```

**Result:** the container prints `Hello from myfile` and `my text`, then exits. The logs show the same two lines.

**Screenshots for Task 1**

![task1_dockerfile](screenshots/task1_dockerfile.png)
![task1_image_build](screenshots/task1_image_build.png)
![task1_image_run](screenshots/task1_image_run.png)
![task1_container_logs](screenshots/task1_container_logs.png)

## Task 2: HTML page on port 3000

**Dockerfile** (`task2/Dockerfile`)

```dockerfile
FROM ubuntu
LABEL maintainer="you@gmail.com"
RUN apt-get update && apt-get install -y python3
ENV PAGE_TITLE="DevOps"
WORKDIR /app
RUN echo "<title>$PAGE_TITLE</title><h1>I am a DevOps engineer</h1>" > index.html
EXPOSE 3000
CMD ["python3", "-m", "http.server", "3000", "--bind", "0.0.0.0"]
```

**Commands**

```bash
docker build -t my-ubuntu:1.1 .
docker run -d --name my-ubuntu-web -p 3002:3000 my-ubuntu:1.1
docker ps
```

**Result:** opening `http://<server-ip>:3002` shows the heading `I am a DevOps engineer`.

`EXPOSE` only documents the port. The `-p` option is what publishes it on the host. Port 3000 was already used by another container on my server, so I mapped host port 3002 to container port 3000.

**Screenshots for Task 2**

![task2_web_files](screenshots/task2_web_files.png)
![task2_image_build](screenshots/task2_image_build.png)
![task2_container_running](screenshots/task2_container_running.png)
![task2_webpage](screenshots/task2_webpage.png)

## Task 3: CMD vs ENTRYPOINT

**`task3/cmd/Dockerfile`**

```dockerfile
FROM ubuntu
CMD ["echo", "Hello from CMD"]
```

**`task3/entrypoint/Dockerfile`**

```dockerfile
FROM ubuntu
ENTRYPOINT ["echo", "Hello from ENTRYPOINT"]
```

**Commands**

```bash
docker build -t my-image:cmd .
docker run my-image:cmd
docker run my-image:cmd ls -l

docker build -t my-image:entrypoint .
docker run my-image:entrypoint
docker run my-image:entrypoint goodbye
```

| Command | Output | Why |
|---|---|---|
| `docker run my-image:cmd` | `Hello from CMD` | Default CMD runs |
| `docker run my-image:cmd ls -l` | Directory listing | Argument replaces CMD |
| `docker run my-image:entrypoint` | `Hello from ENTRYPOINT` | ENTRYPOINT runs |
| `docker run my-image:entrypoint goodbye` | `Hello from ENTRYPOINT goodbye` | Argument is appended |

**Screenshots for Task 3**

![task3_cmd_dockerfile](screenshots/task3_cmd_dockerfile.png)
![task3_cmd_build](screenshots/task3_cmd_build.png)
![task3_cmd_run](screenshots/task3_cmd_run.png)
![task3_entrypoint_dockerfile](screenshots/task3_entrypoint_dockerfile.png)
![task3_entrypoint_build](screenshots/task3_entrypoint_build.png)
![task3_entrypoint_run](screenshots/task3_entrypoint_run.png)

## Task 4: Container networking

Containers on a user-defined bridge network can find each other by name.

**Commands**

```bash
docker network ls
docker network create app-net
docker network ls
docker run -d --name nginx --network app-net nginx:alpine

docker run --rm --network app-net alpine ping -c 3 nginx
docker run --rm --network app-net alpine wget -qO- http://nginx

docker run -it --network app-net --name ubuntu-app-net ubuntu /bin/bash
# inside the container
apt update && apt install -y iputils-ping curl
curl http://nginx
ping nginx
# detach with Ctrl+P then Ctrl+Q

docker network inspect app-net
docker network disconnect app-net nginx
docker network connect app-net nginx
docker rm -f nginx
docker rm -f ubuntu-app-net
docker network rm app-net
```

**Result:** the name `nginx` resolves to the container's IP, so ping and HTTP requests work without any host port mapping.

**Screenshots for Task 4**

![task4_network_setup](screenshots/task4_network_setup.png)
![task4_alpine_ping](screenshots/task4_alpine_ping.png)
![task4_alpine_http](screenshots/task4_alpine_http.png)
![task4_ubuntu_packages](screenshots/task4_ubuntu_packages.png)
![task4_ubuntu_http](screenshots/task4_ubuntu_http.png)
![task4_ubuntu_ping](screenshots/task4_ubuntu_ping.png)
![task4_network_inspect](screenshots/task4_network_inspect.png)
![task4_network_cleanup](screenshots/task4_network_cleanup.png)

## Task 5: MongoDB and mongo-express

**Commands**

```bash
docker pull mongo
docker pull mongo-express
docker images
docker network create mongo-network
docker network ls

docker run -d \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongodb \
  --network mongo-network \
  mongo

docker run -d \
  -p 8081:8081 \
  -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \
  -e ME_CONFIG_MONGODB_SERVER=mongodb \
  --network mongo-network \
  --name mongo-express \
  mongo-express
```

These are demo credentials for this exercise only.

**Result:** `http://<server-ip>:8081` opens Mongo Express and lists the `admin`, `config` and `local` databases.

**Screenshots for Task 5**

![task5_mongo_pull](screenshots/task5_mongo_pull.png)
![task5_mongo_express_pull](screenshots/task5_mongo_express_pull.png)
![task5_images_network](screenshots/task5_images_network.png)
![task5_containers_run](screenshots/task5_containers_run.png)
![task5_mongo_express_webpage](screenshots/task5_mongo_express_webpage.png)

## Task 6: Node.js app with MongoDB

**1. Clone the app and install packages**

```bash
cd ~
git clone https://github.com/WaqasSaleem97/nodejs-app.git
cd nodejs-app/app
nano server.js
npm install
node server.js
```

`server.js` connects to MongoDB at `mongodb:27017`, which is the name of the MongoDB container. The app prints `app listening on port 3000!`.

**2. Build and run in Docker**

```bash
cd ~/nodejs-app
docker build -t my-app:1.0 .
docker run -d \
  -p 3000:3000 \
  --network mongo-network \
  --name my-app \
  my-app:1.0
```

| Where the app runs | Database host in the URL | Why |
|---|---|---|
| Docker container | `mongodb` | The container name resolves on `mongo-network` |

**Result:** `http://<server-ip>:3000` shows the User profile page.

**Screenshots for Task 6**

![task6_server_js](screenshots/task6_server_js.png)
![task6_container_server_js](screenshots/task6_container_server_js.png)
![task6_app_running](screenshots/task6_app_running.png)
![task6_webpage](screenshots/task6_webpage.png)
![task6_image_build](screenshots/task6_image_build.png)
![task6_container_webpage](screenshots/task6_container_webpage.png)

## Bonus: AWS CLI

AWS CLI v2 (version 2.42.5) was installed on the Ubuntu server and checked with `aws --version`. Publishing an image to AWS ECR was not completed.

![bonus_aws_cli_version](screenshots/bonus_aws_cli_version.png)

## Troubleshooting notes

| Problem | Cause | Fix |
|---|---|---|
| Port 3000 already in use | Another container was using it | Mapped host port 3002 (`-p 3002:3000`) in Task 2 |
| `npm install` shows warnings and vulnerabilities | Older app and lockfile | Expected, `npm audit fix` was not run |
| `sysctl ... Read-only file system` while installing packages in a container | Container kernel settings are read-only | Normal, safe to ignore |

## Cleanup

```bash
docker rm -f my-app mongo-express mongodb my-ubuntu-web my-ubuntu-demo
docker network rm mongo-network
```

## Screenshots checklist

All required screenshots are saved in `screenshots/`: Task 1 (4), Task 2 (4), Task 3 (6), Task 4 (8), Task 5 (5), Task 6 (6), plus `bonus_aws_cli_version.png`.

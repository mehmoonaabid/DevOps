# Lab 8: Docker Images, Container Networking and Amazon ECR

| | |
|---|---|
| **Name** | Mehmoona Abid |
| **Roll number** | 2023-BCS-097 |
| **Section** | A |
| **GitHub repository** | https://github.com/mehmoonaabid/DevOps |

All work was done on my Ubuntu server (`mehmoonaabid@ubuntu`) using Docker.

## Task 1: Ubuntu image that prints a file

Built `my-ubuntu:1.0` with `COPY`, `RUN`, `ADD`, `WORKDIR` and `CMD ["cat", "myfile"]`.

**Dockerfile**

![task1_dockerfile](screenshots/task1_dockerfile.png)

**Image build**

![task1_image_build](screenshots/task1_image_build.png)

**Image run** (`Hello from myfile` and `my text`)

![task1_image_run](screenshots/task1_image_run.png)

**Container logs**

![task1_container_logs](screenshots/task1_container_logs.png)

## Task 2: HTML page on port 3000

Built `my-ubuntu:1.1`. `ENV PAGE_TITLE` and `RUN echo` generate `index.html`, and Python's `http.server` serves it on port 3000.

**Dockerfile**

![task2_web_files](screenshots/task2_web_files.png)

**Image build**

![task2_image_build](screenshots/task2_image_build.png)

**Running container** (host port 3002 is mapped to container port 3000, because port 3000 was already in use on my server)

![task2_container_running](screenshots/task2_container_running.png)

**Webpage**

![task2_webpage](screenshots/task2_webpage.png)

## Task 3: CMD and ENTRYPOINT

`CMD` is replaced by arguments passed to `docker run`. `ENTRYPOINT` stays and the arguments are appended to it.

**CMD Dockerfile**

![task3_cmd_dockerfile](screenshots/task3_cmd_dockerfile.png)

**CMD build**

![task3_cmd_build](screenshots/task3_cmd_build.png)

**CMD runs** (default command, then `ls -l`)

![task3_cmd_run](screenshots/task3_cmd_run.png)

**ENTRYPOINT Dockerfile**

![task3_entrypoint_dockerfile](screenshots/task3_entrypoint_dockerfile.png)

**ENTRYPOINT build**

![task3_entrypoint_build](screenshots/task3_entrypoint_build.png)

**ENTRYPOINT runs** (default, then with `goodbye`)

![task3_entrypoint_run](screenshots/task3_entrypoint_run.png)

## Task 4: Docker network

Created `app-net` (bridge) and started NGINX on it. Alpine and Ubuntu containers reached NGINX by its container name.

**Network setup**

![task4_network_setup](screenshots/task4_network_setup.png)

**Alpine ping**

![task4_alpine_ping](screenshots/task4_alpine_ping.png)

**Alpine HTTP**

![task4_alpine_http](screenshots/task4_alpine_http.png)

**Ubuntu packages**

![task4_ubuntu_packages](screenshots/task4_ubuntu_packages.png)

**Ubuntu HTTP**

![task4_ubuntu_http](screenshots/task4_ubuntu_http.png)

**Ubuntu ping**

![task4_ubuntu_ping](screenshots/task4_ubuntu_ping.png)

**Network inspect**

![task4_network_inspect](screenshots/task4_network_inspect.png)

**Cleanup**

![task4_network_cleanup](screenshots/task4_network_cleanup.png)

## Task 5: MongoDB and Mongo Express

Pulled the `mongo` and `mongo-express` images, created `mongo-network`, and started both containers on it. Mongo Express is published on port 8081.

**Mongo image**

![task5_mongo_pull](screenshots/task5_mongo_pull.png)

**Mongo Express image**

![task5_mongo_express_pull](screenshots/task5_mongo_express_pull.png)

**Images and network**

![task5_images_network](screenshots/task5_images_network.png)

**Containers started**

![task5_containers_run](screenshots/task5_containers_run.png)

**Mongo Express webpage**

![task5_mongo_express_webpage](screenshots/task5_mongo_express_webpage.png)

## Task 6: Node.js app with MongoDB

Cloned the `nodejs-app` repository and set the database address in `server.js` to `mongodb:27017`, the MongoDB container name. The app ran on the host first, then in a container on `mongo-network`.

**Clone and install**

![task6_server_js](screenshots/task6_server_js.png)

**Database address in server.js**

![task6_container_server_js](screenshots/task6_container_server_js.png)

**App running on the host**

![task6_app_running](screenshots/task6_app_running.png)

**Webpage on the host**

![task6_webpage](screenshots/task6_webpage.png)

**Image build** (`my-app:1.0`)

![task6_image_build](screenshots/task6_image_build.png)

**Webpage from the container**

![task6_container_webpage](screenshots/task6_container_webpage.png)

## Bonus: AWS CLI

Installed AWS CLI v2 (version 2.42.5) on the Ubuntu server.

![bonus_aws_cli_version](screenshots/bonus_aws_cli_version.png)

# Lab 9: Docker Volumes and Data Persistence

**Execution environment:** Your assigned Ubuntu server  
**Submission repository:** `DevOps`  
**Submission directory:** `Labs/Lab09`  
**Screenshot directory:** `Labs/Lab09/screenshots`

Build an image that declares a Docker volume. Write a file to the volume in one container, then read the same file from a second container after the first one has stopped. Create another anonymous volume directly with `docker run`, then use a bind mount to share a host directory with a container. Use a named volume to keep a file available after its container is removed, then apply the same approach to MongoDB data. Inspect the stored files and practice removing unused volumes.

```text
DevOps/
└── Labs/
    └── Lab09/
        ├── README.md
        ├── Lab9_Solution.pdf
        ├── task1/
        │   └── Dockerfile
        └── screenshots/
            ├── task1_image_build.png
            ├── task1_container1_write.png
            ├── task1_volume_inspect.png
            ├── task1_container2_read.png
            ├── task2_anonymous_volume.png
            ├── task3_bind_mount.png
            ├── task4_named_volume.png
            ├── task5_mongodb_insert.png
            ├── task5_mongodb_persistence.png
            ├── task6_shared_data_inspect.png
            ├── task6_mongo_data_inspect.png
            ├── task6_volume_remove.png
            └── task6_volume_prune.png
```

The instructor supplies this README. Create the Dockerfile and solution PDF, and capture your own screenshots.

## Lab Objective

By the end of this lab, you will be able to:

- Declare a volume in a Dockerfile using `VOLUME`.
- Inspect a container's mounts with `docker inspect`.
- Reuse a volume from a stopped container and verify that its data is still available.
- Create an anonymous volume at runtime with `-v /data` and share it with another container.
- Use a bind mount to write a file from a container and read it on the Ubuntu host.
- Create a named volume and reuse its data after the first container is removed.
- Verify that a MongoDB document persists after replacing the database container.
- Locate volume data, identify dependent containers, and clean up unused volumes.

## Prerequisites

- Complete Lab 8 and use Docker on your assigned Ubuntu server.
- Use your registered GitHub username as your Ubuntu username and `ubuntu` as your hostname.
- Have access to your existing `DevOps` repository, a text editor, and the `ubuntu` and `mongo` Docker images or internet access to download them.

## Task List

- [Screenshot Rules](#screenshot-rules)
- [Required Screenshot Filenames](#required-screenshot-filenames)
- [Getting Started](#getting-started)
- [Task 1: Share a Docker Volume Between Containers](#task-1-share-a-docker-volume-between-containers)
- [Task 2: Create and Reuse an Anonymous Volume](#task-2-create-and-reuse-an-anonymous-volume)
- [Task 3: Share Host Files with a Bind Mount](#task-3-share-host-files-with-a-bind-mount)
- [Task 4: Share Data Using a Named Volume](#task-4-share-data-using-a-named-volume)
- [Task 5: Persist MongoDB Data Across Containers](#task-5-persist-mongodb-data-across-containers)
- [Task 6: Inspect and Clean Up Docker Volumes](#task-6-inspect-and-clean-up-docker-volumes)
- [Summary](#summary)
- [Final Submission Checklist](#final-submission-checklist)
- [Submission](#submission)
- [Official References](#official-references)

---

## Screenshot Rules

Read these rules before starting.

**Exam evaluation screenshots are not graded.** They are for practice only and do not count toward the lab marks.

1. Use an Ubuntu account whose terminal prompt shows your registered GitHub username before `@` and `ubuntu` as the hostname:

   ```text
   YourGitHubUsername@ubuntu:~$
   ```

   The comparison is case-insensitive, but the spelling must match the `user_name` registered in the Student Marks Portal.

2. For terminal evidence, show your `YourGitHubUsername@ubuntu` prompt, the required commands and their output. For browser evidence, show the page and its address bar with your Ubuntu terminal prompt visible beside it.
3. Follow the screenshot instruction directly below each step. When a step asks for multiple commands in one screenshot, keep those commands and their relevant outputs together.
4. Save your screenshots inside `Labs/Lab09/screenshots/`.
5. Use the exact filenames and capitalization given below.
6. Keep the terminal text clear and readable.
7. Keep your screenshots unedited, with the required commands and their relevant output visible.
8. Do not expose real passwords, access tokens, private keys or other secrets.
9. Capture your own work. Do not copy or reuse another student's screenshots.
10. Commit and push your complete `Labs/Lab09` directory to your `DevOps` repository before the deadline.

### Required Screenshot Filenames

Lab 9 requires these 13 guided-task screenshots. Save them inside `Labs/Lab09/screenshots/` using the exact filenames below:

```text
task1_image_build.png
task1_container1_write.png
task1_volume_inspect.png
task1_container2_read.png
task2_anonymous_volume.png
task3_bind_mount.png
task4_named_volume.png
task5_mongodb_insert.png
task5_mongodb_persistence.png
task6_shared_data_inspect.png
task6_mongo_data_inspect.png
task6_volume_remove.png
task6_volume_prune.png
```

---

## Getting Started

In your existing `DevOps` repository, create the task and screenshot directories:

```bash
cd ~/DevOps
```

```bash
mkdir -p Labs/Lab09/task1 Labs/Lab09/screenshots
```

---

## Task 1: Share a Docker Volume Between Containers

1. Open the task directory on your Ubuntu host:

   ```bash
   cd ~/DevOps/Labs/Lab09/task1
   ```

   Create a file named `Dockerfile` with this content:

   ```dockerfile
   FROM ubuntu
   VOLUME ["/myvolume1"]
   CMD ["/bin/bash"]
   ```

   `VOLUME` declares `/myvolume1` as the mount point. When you start the first container from this image, Docker creates and mounts an anonymous volume there.

2. From the directory containing the Dockerfile, build the image:

   ```bash
   docker build -t volume-demo .
   ```

   - Screenshot as `task1_image_build.png`, showing the build command and its successful result for `volume-demo`.

3. Start the first container and open a Bash shell inside it:

   ```bash
   docker run -it --name container1 volume-demo /bin/bash
   ```

   Inside `container1`, open the volume directory:

   ```bash
   cd /myvolume1
   ```

   ```bash
   ls
   ```

   The fresh volume is empty. Write `Data` to `myfile`, then display the file:

   ```bash
   echo "Data" > myfile
   ```

   ```bash
   cat myfile
   ```

   Expected output:

   ```text
   Data
   ```

   Exit the shell to stop `container1` and return to the Ubuntu host. Keep the stopped container so the next container can use its volume:

   ```bash
   exit
   ```

   - Screenshot as `task1_container1_write.png`. Show the container launch, the commands inside `/myvolume1`, the `Data` output, and your return to the Ubuntu host in **one screenshot**.

4. On the host, inspect the first container's mounts:

   ```bash
   docker inspect container1 \
     --format '{{json .Mounts}}'
   ```

   In the JSON output, find `Type` set to `volume`, the generated volume `Name`, and `Destination` set to `/myvolume1`.

   - Screenshot as `task1_volume_inspect.png`, showing the inspect command and those fields. Capture the JSON separately so the output is readable.

5. Start the second container from the `ubuntu` image and mount the existing volume from `container1`:

   ```bash
   docker run -it --name container2 \
     --volumes-from container1 ubuntu /bin/bash
   ```

   Inside `container2`, open the same directory and read the file:

   ```bash
   cd /myvolume1
   ```

   ```bash
   cat myfile
   ```

   The output is `Data`. The file is still available because `--volumes-from` mounts the same volume from `container1`.

   Return to the host:

   ```bash
   exit
   ```

   - Screenshot as `task1_container2_read.png`. Show the launch with `--volumes-from container1`, the commands inside `/myvolume1`, and `cat myfile` printing `Data` in **one screenshot**.

**Screenshot Required:**

- `task1_image_build.png`
- `task1_container1_write.png`
- `task1_volume_inspect.png`
- `task1_container2_read.png`

---

## Task 2: Create and Reuse an Anonymous Volume

1. On your Ubuntu host, start a container named `anonymous` with a volume mounted at `/data`:

   ```bash
   docker run -it --name anonymous \
     -v /data \
     --privileged \
     ubuntu /bin/bash
   ```

   With `-v /data`, Docker creates a volume and gives it a generated name. `anonymous` is the container name.

2. Inside the `anonymous` container, open `/data`:

   ```bash
   cd /data
   ```

   Write a line to `anonymous.txt`:

   ```bash
   echo "Anonymous" >> anonymous.txt
   ```

   Exit to return to the host. Keep the stopped container so `container3` can use its volume:

   ```bash
   exit
   ```

3. On the host, start `container3` with the volume from `anonymous`:

   ```bash
   docker run -it --name container3 \
     --volumes-from anonymous \
     ubuntu /bin/bash
   ```

   Inside `container3`, read the file from the shared volume:

   ```bash
   cat /data/anonymous.txt
   ```

   Expected output:

   ```text
   Anonymous
   ```

   Exit to return to the host:

   ```bash
   exit
   ```

   - Screenshot as `task2_anonymous_volume.png`. Show both `docker run` commands, the write to `anonymous.txt` in the first container, and `cat /data/anonymous.txt` printing `Anonymous` in the second container in **one screenshot**.

**Screenshot Required:**

- `task2_anonymous_volume.png`

---

## Task 3: Share Host Files with a Bind Mount

1. On your Ubuntu host, create the directory you will share:

   ```bash
   mkdir -p ~/host
   ```

   Start `hc` and bind mount `~/host` from the Ubuntu host to `/data` inside the container:

   ```bash
   docker run -it --name hc \
     -v ~/host:/data \
     --privileged \
     ubuntu /bin/bash
   ```

2. In the container terminal, open the mounted directory:

   ```bash
   cd /data
   ```

   Create `test.txt`:

   ```bash
   touch test.txt
   ```

   Append `Test Data` to the file:

   ```bash
   echo "Test Data" >> test.txt
   ```

   Press **Ctrl+P**, release the keys, then press **Ctrl+Q**. This detaches from `hc` and returns you to the Ubuntu host while the container keeps running.

3. Back on the host, list the shared directory:

   ```bash
   ls ~/host
   ```

   Confirm that `test.txt` appears, then read it from the host:

   ```bash
   cat ~/host/test.txt
   ```

   Look for `Test Data` in the output. The bind mount makes the same file available at `/data/test.txt` in the container and `~/host/test.txt` on the host.

   - Screenshot as `task3_bind_mount.png`. Show the `docker run` command with `-v ~/host:/data`, the commands that write the file inside `hc`, and `ls` and `cat` on the host showing `test.txt` and `Test Data` in **one screenshot**.

**Screenshot Required:**

- `task3_bind_mount.png`

---

## Task 4: Share Data Using a Named Volume

1. On your Ubuntu host, create a named volume called `shared-data`:

   ```bash
   docker volume create shared-data
   ```

2. Start a temporary Ubuntu container. Mount `shared-data` at `/data` and write `hello` to `message.txt`:

   ```bash
   docker run --rm -v shared-data:/data ubuntu \
     sh -c 'echo hello > /data/message.txt'
   ```

   The container exits after writing the file. `--rm` removes the container and leaves the named volume in place.

3. Start another container with the same named volume and read the file:

   ```bash
   docker run --rm -v shared-data:/data ubuntu \
     cat /data/message.txt
   ```

   Expected output:

   ```text
   hello
   ```

   - Screenshot as `task4_named_volume.png`. Show the volume creation, both `docker run` commands, and the `hello` output in **one screenshot**. Include your Ubuntu terminal prompt.

**Screenshot Required:**

- `task4_named_volume.png`

---

## Task 5: Persist MongoDB Data Across Containers

Use the named volume `mongo-data` to keep a MongoDB record after replacing its container.

Before starting, make sure the names `mongodb`, `mongodb-new`, and `mongo-data` are available for this exercise and port `27017` is free on the host. If Lab 8 is still using those resources, use a fresh lab environment or free them without removing any data you need. This demo uses MongoDB without authentication, so keep port `27017` closed to the internet.

1. On your Ubuntu host, start MongoDB with `mongo-data` mounted at `/data/db`, where MongoDB stores its database files:

   ```bash
   docker run -d --name mongodb \
     -v mongo-data:/data/db \
     -p 27017:27017 \
     mongo
   ```

   Docker creates the named volume `mongo-data` when it starts the container if the volume does not already exist.

2. Give MongoDB a few seconds to start. Run `mongosh` inside `mongodb` to insert a document into the `demo` collection:

   ```bash
   docker exec mongodb mongosh --quiet --eval \
     'db.demo.insertOne({course:"Docker"})'
   ```

   Check that the result contains `acknowledged: true`. If `mongosh` reports a connection error while MongoDB is starting, wait a few seconds and retry.

   - Screenshot as `task5_mongodb_insert.png`. Show the first `docker run` command with the `mongo-data` mount and the successful document insertion in **one screenshot**.

3. Remove the first container. The named volume stays available:

   ```bash
   docker rm -f mongodb
   ```

   Start a replacement container using the same volume:

   ```bash
   docker run -d --name mongodb-new \
     -v mongo-data:/data/db mongo
   ```

4. After the replacement starts, read the documents from the `demo` collection:

   ```bash
   docker exec mongodb-new mongosh --quiet --eval \
     'db.demo.find().toArray()'
   ```

   Check that the result includes the document with `course: 'Docker'`. The replacement does not need a published port because `docker exec` runs `mongosh` inside it.

   - Screenshot as `task5_mongodb_persistence.png`. Show the removal, the replacement container using `mongo-data`, and the query returning the saved document in **one screenshot**.

**Screenshot Required:**

- `task5_mongodb_insert.png`
- `task5_mongodb_persistence.png`

---

## Task 6: Inspect and Clean Up Docker Volumes

Inspect the two named volumes from Tasks 4 and 5 on your Ubuntu host. The paths below assume Docker's default data directory on Linux. If `docker volume inspect` shows a different `Mountpoint`, use the path it reports. Only list the files in this exercise.

1. List Docker's volume directory:

   ```bash
   sudo ls /var/lib/docker/volumes
   ```

2. Inspect `shared-data` and find its `Mountpoint`:

   ```bash
   docker volume inspect shared-data
   ```

   List the contents of the mount point:

   ```bash
   sudo ls /var/lib/docker/volumes/shared-data/_data
   ```

   Look for `message.txt` from Task 4.

   - Screenshot as `task6_shared_data_inspect.png`. Show the inspect command, the `Mountpoint`, and the file listing with `message.txt` in **one screenshot**.

3. Inspect `mongo-data` and find its `Mountpoint`:

   ```bash
   docker volume inspect mongo-data
   ```

   List the files MongoDB stored in the volume:

   ```bash
   sudo ls /var/lib/docker/volumes/mongo-data/_data
   ```

   The listing shows MongoDB's storage files. Use the query from Task 5 to read the saved document.

   - Screenshot as `task6_mongo_data_inspect.png`. Show the inspect command, the `Mountpoint`, and the MongoDB file listing in **one screenshot**.

4. Check which containers still reference `shared-data`:

   ```bash
   docker ps -a --filter volume=shared-data
   ```

   Task 4 used `--rm`, so you will normally see only the header. If a container from this lab is listed, replace `CONTAINER_NAME` below with its name. Stop it if it is running, then remove it. Skip these commands if no containers are listed.

   ```bash
   docker stop CONTAINER_NAME
   ```

   ```bash
   docker rm CONTAINER_NAME
   ```

   Once you've saved your Task 4 and `shared-data` inspection screenshots, remove `shared-data`. In the general form `docker volume rm my_volume`, `my_volume` stands for the name of the volume to remove:

   ```bash
   docker volume rm shared-data
   ```

   - Screenshot as `task6_volume_remove.png`. Show the container check and the removal result together. Include the stop and remove commands if you needed them.

5. List volumes that no container references:

   ```bash
   docker volume ls --filter dangling=true
   ```

   Then start the prune command:

   ```bash
   docker volume prune
   ```

   Read Docker's confirmation prompt. On current Docker versions, the default targets unused anonymous local volumes. Confirm with `y` only on your lab server if every volume the prompt covers can be deleted. If you need to keep any of them or aren't sure, enter `n`. Zero reclaimed space is a valid result when there are no eligible volumes.

   - Screenshot as `task6_volume_prune.png`. Show the prune command, its confirmation prompt, and the result or your choice to cancel.

**Screenshot Required:**

- `task6_shared_data_inspect.png`
- `task6_mongo_data_inspect.png`
- `task6_volume_remove.png`
- `task6_volume_prune.png`

---

## Summary

- You built an Ubuntu image with a volume at `/myvolume1` and wrote `myfile` from `container1`.
- You verified the volume mount and read `Data` from `container2` after `container1` stopped.
- You created an anonymous volume at `/data`, wrote `anonymous.txt`, and read it from `container3`.
- You wrote `Test Data` inside `hc` and read it on the Ubuntu host through the bind mount.
- You used `shared-data` to read `hello` from a second container after the first container was removed.
- You used `mongo-data` to preserve a MongoDB document across container replacement.
- You inspected the files in both named volumes, checked container dependencies, and practiced volume removal and pruning.

## Final Submission Checklist

- [ ] `Labs/Lab09/task1/Dockerfile` declares `VOLUME ["/myvolume1"]`.
- [ ] I built `volume-demo` and wrote `Data` to `myfile` in `container1`.
- [ ] My inspect output shows a volume mounted at `/myvolume1`.
- [ ] `container2` reads the same `myfile` using `--volumes-from container1`.
- [ ] Task 2 shows the write to `anonymous.txt` and `container3` reading `Anonymous` through the shared volume.
- [ ] Task 3 shows the bind mount and `Test Data` read from `~/host/test.txt` after detaching from `hc`.
- [ ] Task 4 shows `shared-data` being created and the second container reading `hello` from the volume.
- [ ] Task 5 shows the document insertion in `mongodb` and the same record returned by `mongodb-new` using `mongo-data`.
- [ ] Task 6 shows both volume mount points and file listings, the dependency check and volume removal, and the prune prompt and result.
- [ ] All 13 screenshots use the exact filenames in `Labs/Lab09/screenshots/`.
- [ ] `Lab9_Solution.pdf` contains my identity, captions, and the required evidence in task order.
- [ ] My complete `DevOps/Labs/Lab09` directory is visible on GitHub.

## Submission

Save the solution PDF as `Labs/Lab09/Lab9_Solution.pdf`. Include your full name, registration number, and GitHub username, then add the required screenshots in task order with a short caption for each. Keep the original screenshots in `Labs/Lab09/screenshots/`.

If your student repository ignores PDFs, stage the solution file with `git add -f Labs/Lab09/Lab9_Solution.pdf`.

Save your Task 1 Dockerfile and the screenshots for Tasks 1–6 in your `DevOps/Labs/Lab09` directory. Submit the URL of that directory when you finish the lab.

## Official References

- [Dockerfile reference: VOLUME](https://docs.docker.com/reference/dockerfile/#volume)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker volume create](https://docs.docker.com/reference/cli/docker/volume/create/)
- [Docker volume inspect](https://docs.docker.com/reference/cli/docker/volume/inspect/)
- [Docker container ls: Filter by volume](https://docs.docker.com/reference/cli/docker/container/ls/#volume)
- [Docker volume rm](https://docs.docker.com/reference/cli/docker/volume/rm/)
- [Docker volume prune](https://docs.docker.com/reference/cli/docker/volume/prune/)
- [Docker inspect](https://docs.docker.com/reference/cli/docker/inspect/)
- [Docker run: Mount volumes from another container](https://docs.docker.com/reference/cli/docker/container/run/#mount-volumes-from-container---volumes-from)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker attach: Detach from a running container](https://docs.docker.com/reference/cli/docker/container/attach/)
- [MongoDB Docker Official Image](https://hub.docker.com/_/mongo)
- [MongoDB Shell: Command-line options](https://www.mongodb.com/docs/mongodb-shell/reference/options/)

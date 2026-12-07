# Lab 10: Build and Manage Multi-Container Applications with Docker Compose

**Execution environment:** Your assigned Ubuntu server  
**Submission repository:** `DevOps`  
**Submission directory:** `Labs/Lab10`  
**Screenshot directory:** `Labs/Lab10/screenshots`

In Task 1, use Compose to start Ubuntu and NGINX. Reach NGINX by name from Ubuntu and from your browser on port `9000`. In Task 2, build and run a Flask image and view its page on port `8000`. In Task 3, use Compose Watch to update the Flask app as you edit it. In Task 4, use Redis to count visits to a Flask page. In Task 5, split the Flask and Redis configuration into two Compose files. In Task 6, install WordPress backed by MariaDB. In Task 7, clone and run the Node.js profile app with MongoDB and Mongo Express.

```text
DevOps/
└── Labs/
    └── Lab10/
        ├── README.md
        ├── Lab10_Solution.pdf
        ├── Task1/
        │   └── compose.yaml
        ├── Task2/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   └── compose.yaml
        ├── Task3/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   └── compose.yaml
        ├── Task4/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   └── compose.yaml
        ├── Task5/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   ├── infra.yaml
        │   └── compose.yaml
        ├── Task6/
        │   └── compose.yaml
        └── screenshots/
            ├── task1_compose_yaml.png
            ├── task1_compose_ps.png
            ├── task1_nginx_curl.png
            ├── task1_nginx_ping.png
            ├── task1_nginx_webpage.png
            ├── task2_compose_ps.png
            ├── task2_flask_webpage.png
            ├── task2_compose_down.png
            ├── task3_compose_watch.png
            ├── task3_flask_updated_page.png
            ├── task4_compose_ps.png
            ├── task4_counter_first_visit.png
            ├── task4_counter_after_refresh.png
            ├── task4_compose_down.png
            ├── task5_compose_files.png
            ├── task5_counter_page.png
            ├── task5_compose_down.png
            ├── task6_compose_ps.png
            ├── task6_wordpress_dashboard.png
            ├── task6_compose_down_volumes.png
            ├── task7_mongo_express_webpage.png
            ├── task7_profile_webpage.png
            ├── task7_compose_ps.png
            ├── task7_compose_logs.png
            └── task7_compose_down_volumes.png
```

The instructor supplies this README. Create the files for each task, capture your screenshots, and prepare your solution PDF.

## Lab Objective

- Start and inspect two services with Docker Compose.
- Keep an Ubuntu container running and open an interactive Bash shell in it.
- Reach NGINX on the Compose network and through a published host port.
- Use Compose to build, run, and stop a Flask app.
- Use Compose Watch to sync a code change into the running Flask container.
- Connect Flask to Redis and verify that the visit count increases when the page is refreshed.
- Use `include` to load Redis from a separate Compose file.
- Install WordPress with a MariaDB service and inspect the project's named volumes during cleanup.
- Build and run a project from a specific Git branch, then inspect its Compose services and logs.

## Prerequisites

- Docker and Docker Compose installed on your assigned Ubuntu server. If they are missing, follow [Lab 7, Task 1](../Lab07/README.md#task-1-install-docker-and-docker-compose).
- Ports `9000`, `8000`, `80`, `8080`, and `3000` available on the Ubuntu server and reachable from your browser for the tasks that use them.
- For Task 7, Git installed and host port `27017` available for MongoDB. The names `my-app`, `mongo`, and `mongo-express` must be available for this project.
- Use Docker Compose v2.22.0 or later for this lab. Task 3 uses Compose Watch and Task 5 uses `include`.

## Task List

- [Task 1: Start Ubuntu and NGINX with Compose](#task-1-start-ubuntu-and-nginx-with-compose)
- [Task 2: Build and Run Flask with Compose](#task-2-build-and-run-flask-with-compose)
- [Task 3: Update Flask Code with Compose Watch](#task-3-update-flask-code-with-compose-watch)
- [Task 4: Count Page Visits with Flask and Redis](#task-4-count-page-visits-with-flask-and-redis)
- [Task 5: Split Flask and Redis into Two Compose Files](#task-5-split-flask-and-redis-into-two-compose-files)
- [Task 6: Run WordPress and MariaDB with Compose](#task-6-run-wordpress-and-mariadb-with-compose)
- [Task 7: Run the Node.js App with MongoDB and Mongo Express](#task-7-run-the-nodejs-app-with-mongodb-and-mongo-express)
- [Final Submission Checklist](#final-submission-checklist)
- [Submission](#submission)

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
4. Save your screenshots inside `Labs/Lab10/screenshots/`.
5. Use the exact filenames and capitalization given below.
6. Keep the terminal text clear and readable.
7. Keep your screenshots unedited, with the required commands and their relevant output visible.
8. Do not expose real passwords, access tokens, private keys or other secrets.
9. Capture your own work. Do not copy or reuse another student's screenshots.
10. Commit and push your complete `Labs/Lab10` directory to your `DevOps` repository before the deadline.

### Required Screenshot Filenames

Lab 10 requires these 25 guided-task screenshots. Save them inside `Labs/Lab10/screenshots/` using the exact filenames below:

```text
task1_compose_yaml.png
task1_compose_ps.png
task1_nginx_curl.png
task1_nginx_ping.png
task1_nginx_webpage.png
task2_compose_ps.png
task2_flask_webpage.png
task2_compose_down.png
task3_compose_watch.png
task3_flask_updated_page.png
task4_compose_ps.png
task4_counter_first_visit.png
task4_counter_after_refresh.png
task4_compose_down.png
task5_compose_files.png
task5_counter_page.png
task5_compose_down.png
task6_compose_ps.png
task6_wordpress_dashboard.png
task6_compose_down_volumes.png
task7_mongo_express_webpage.png
task7_profile_webpage.png
task7_compose_ps.png
task7_compose_logs.png
task7_compose_down_volumes.png
```

---

## Getting Started

In your existing `DevOps` repository, create the `Task1` and screenshot directories, then enter `Task1/`:

```bash
cd ~/DevOps
```

```bash
mkdir -p Labs/Lab10/Task1 Labs/Lab10/screenshots
```

```bash
cd Labs/Lab10/Task1
```

---

## Task 1: Start Ubuntu and NGINX with Compose

1. Create `compose.yaml` in `Labs/Lab10/Task1/` with the following contents:

   ```yaml
   services:
     ubuntu:
       image: ubuntu:latest
       container_name: ubuntu_container
       tty: true
       command: ["sleep", "infinity"]

     nginx:
       image: nginx:latest
       container_name: nginx_container
       ports:
         - "9000:80"
   ```

   `sleep infinity` keeps the Ubuntu container running between shell sessions. `9000:80` maps port `9000` on the server to port `80` in NGINX.

   - Screenshot as `task1_compose_yaml.png`, showing the full `compose.yaml` file and your Ubuntu terminal prompt.

2. Start the services:

   ```bash
   docker compose up
   ```

   Leave this terminal open. Open a second terminal on the same Ubuntu server and go to `~/DevOps/Labs/Lab10/Task1` for the remaining commands.

3. Check that both containers are running:

   ```bash
   docker compose ps
   ```

   - Screenshot as `task1_compose_ps.png`, showing `ubuntu_container` and `nginx_container` running and the `9000` port mapping.

4. Open a Bash shell inside `ubuntu_container`:

   ```bash
   docker exec -it ubuntu_container /bin/bash
   ```

   Inside the container, install `ping` and `curl`:

   ```bash
   apt update && apt install -y iputils-ping curl
   ```

   For the next two screenshots, keep the host prompt from the `docker exec` command visible, or place an Ubuntu host terminal beside the container shell.

5. From inside Ubuntu, request the NGINX page by container name:

   ```bash
   curl http://nginx_container
   ```

   - Screenshot as `task1_nginx_curl.png`, showing the command and the HTML for the NGINX welcome page.

6. Still inside Ubuntu, ping the NGINX container:

   ```bash
   ping nginx_container
   ```

   After a few replies, press **Ctrl+C** to stop the ping.

   - Screenshot as `task1_nginx_ping.png`, showing the command and successful replies.

7. At the container shell prompt, press **Ctrl+P**, then **Ctrl+Q**, to detach. The Ubuntu container stays running. Keep the first terminal running `docker compose up`.

8. In your browser, open `http://<server-ip>:9000`. Replace `<server-ip>` with the IP address of your Ubuntu server. You should see the NGINX welcome page.

   - Screenshot as `task1_nginx_webpage.png`, showing the welcome page, the address bar with port `9000`, and your Ubuntu terminal prompt beside the browser.

**Screenshot Required:**

- `task1_compose_yaml.png`
- `task1_compose_ps.png`
- `task1_nginx_curl.png`
- `task1_nginx_ping.png`
- `task1_nginx_webpage.png`

---

## Task 2: Build and Run Flask with Compose

1. Create the `Task2` directory:

   ```bash
   mkdir -p ~/DevOps/Labs/Lab10/Task2
   ```

   Create the four files inside `Task2/`:

   **`app.py`**

   ```python
   from flask import Flask
   import os

   app = Flask(__name__)

   @app.route("/")
   def hello():
       return "Flask inside Docker!!"

   if __name__ == "__main__":
       port = int(os.environ.get("PORT", 5000))
       app.run(debug=False, host="0.0.0.0", port=port)
   ```

   **`requirements.txt`**

   ```text
   flask
   ```

   **`Dockerfile`**

   ```dockerfile
   FROM python:3.10-alpine
   WORKDIR /code
   ENV FLASK_APP=app.py
   ENV FLASK_RUN_HOST=0.0.0.0
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY . .
   EXPOSE 5000
   CMD ["flask", "run", "--debug"]
   ```

   **`compose.yaml`**

   ```yaml
   services:
     web:
       build: .
       ports:
         - "8000:5000"
   ```

   Compose builds the Flask image from the Dockerfile in this directory and publishes the app on port `8000`.

2. Move into `Task2/`:

   ```bash
   cd ~/DevOps/Labs/Lab10/Task2
   ```

   Build and start the Flask service in the background:

   ```bash
   docker compose up -d
   ```

   Check that the Flask service is running:

   ```bash
   docker compose ps
   ```

   - Screenshot as `task2_compose_ps.png`, showing the `web` service running and the `8000:5000` port mapping.

3. Open `http://<server-ip>:8000` in your browser. Replace `<server-ip>` with your assigned Ubuntu server's IP address. The page should display **Flask inside Docker!!**

   Keep access to port `8000` limited to your lab client while Flask debug mode is enabled.

   - Screenshot as `task2_flask_webpage.png`, showing the Flask message, the address bar with port `8000`, and your Ubuntu terminal prompt beside the browser.

4. After capturing the webpage, stop the Flask service. Run this command from `Task2/`:

   ```bash
   docker compose down
   ```

   - Screenshot as `task2_compose_down.png`, showing the command and the removal of the Flask container.

**Screenshot Required:**

- `task2_compose_ps.png`
- `task2_flask_webpage.png`
- `task2_compose_down.png`

---

## Task 3: Update Flask Code with Compose Watch

1. Finish the `docker compose down` step in `Task2/` to free port `8000`. Create `Task3/` and copy the four files from `Task2/` into it:

   ```bash
   mkdir -p ~/DevOps/Labs/Lab10/Task3
   ```

   ```bash
   cp ~/DevOps/Labs/Lab10/Task2/{app.py,requirements.txt,Dockerfile,compose.yaml} ~/DevOps/Labs/Lab10/Task3/
   ```

2. In `Task3/`, replace the contents of `compose.yaml` with:

   ```yaml
   services:
     web:
       build: .
       ports:
         - "8000:5000"
       develop:
         watch:
           - action: sync
             path: .
             target: /code
   ```

   Compose watches the files in `Task3/` and syncs changes to `/code` inside the container.

3. Move into `Task3/`:

   ```bash
   cd ~/DevOps/Labs/Lab10/Task3
   ```

   Start the service with Watch enabled:

   ```bash
   docker compose up --watch
   ```

   Leave this terminal open. Visit `http://<server-ip>:8000` in your browser and check that it displays **Flask inside Docker!!**

4. While Watch is running, open `Task3/app.py` in your editor. Change the text returned by `hello()` to **Flask updated with Compose Watch!**, then save the file. Watch syncs the edit, and Flask's debug reloader picks it up.

   - Screenshot as `task3_compose_watch.png`, showing the Watch output after saving `app.py` and your Ubuntu terminal identity.

5. Refresh `http://<server-ip>:8000`. The page should now display **Flask updated with Compose Watch!**

   - Screenshot as `task3_flask_updated_page.png`, showing the updated message, the address bar with port `8000`, and your Ubuntu terminal prompt beside the browser.

6. In the terminal running Watch, press **Ctrl+C** after capturing the screenshots. This stops the Task 3 container and frees port `8000` for Task 4.

**Screenshot Required:**

- `task3_compose_watch.png`
- `task3_flask_updated_page.png`

---

## Task 4: Count Page Visits with Flask and Redis

1. Stop Compose Watch in `Task3/` before starting this task. Both Flask projects use port `8000`. Create the `Task4` directory:

   ```bash
   mkdir -p ~/DevOps/Labs/Lab10/Task4
   ```

   Create these four files inside `Task4/`:

   **`app.py`**

   ```python
   from flask import Flask
   import redis

   app = Flask(__name__)
   cache = redis.Redis(host='redis', port=6379)

   @app.route('/')
   def hello():
       count = cache.incr('hits')
       return f'Hello! You have visited this page {count} times.\n'

   if __name__ == "__main__":
       app.run(host="0.0.0.0", port=5000)
   ```

   **`requirements.txt`**

   ```text
   flask
   redis
   ```

   **`Dockerfile`**

   ```dockerfile
   FROM python:3.10-alpine
   WORKDIR /code
   ENV FLASK_APP=app.py
   ENV FLASK_RUN_HOST=0.0.0.0
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY . .
   EXPOSE 5000
   CMD ["flask", "run", "--debug"]
   ```

   **`compose.yaml`**

   ```yaml
   services:
     web:
       build: .
       ports:
         - "8000:5000"
       depends_on:
         - redis

     redis:
       image: redis:alpine
   ```

   Flask connects to Redis at `redis:6379` on the Compose network. The hostname `redis` matches the service name in `compose.yaml`. Each request to `/` increments the `hits` key in Redis and returns the updated count.

2. Move into `Task4/`:

   ```bash
   cd ~/DevOps/Labs/Lab10/Task4
   ```

   Build and start the Flask and Redis services:

   ```bash
   docker compose up -d
   ```

   Check that both services are running:

   ```bash
   docker compose ps
   ```

   - Screenshot as `task4_compose_ps.png`, showing the `web` and `redis` services running and the `8000:5000` port mapping.

3. Open `http://<server-ip>:8000` in your browser. The page will display your visit count. On a fresh Redis instance, the first request to `/` returns `Hello! You have visited this page 1 times.`

   Keep access to port `8000` limited to your lab client while Flask debug mode is enabled.

   - Screenshot as `task4_counter_first_visit.png`, showing the first count, the address bar with port `8000`, and your Ubuntu terminal prompt beside the browser.

4. Refresh the page and check that the count increases. Refresh again to see it continue to rise.

   - Screenshot as `task4_counter_after_refresh.png`, showing the higher count, the address bar with port `8000`, and your Ubuntu terminal prompt beside the browser.

5. After capturing your screenshots, stop the services from `Task4/`:

   ```bash
   docker compose down
   ```

   - Screenshot as `task4_compose_down.png`, showing the command and the removal of the Flask and Redis containers.

**Screenshot Required:**

- `task4_compose_ps.png`
- `task4_counter_first_visit.png`
- `task4_counter_after_refresh.png`
- `task4_compose_down.png`

---

## Task 5: Split Flask and Redis into Two Compose Files

1. Finish the `docker compose down` step in `Task4/` to free port `8000`. Create `Task5/` and copy the Flask files from Task 4:

   ```bash
   mkdir -p ~/DevOps/Labs/Lab10/Task5
   ```

   ```bash
   cp ~/DevOps/Labs/Lab10/Task4/{app.py,requirements.txt,Dockerfile} ~/DevOps/Labs/Lab10/Task5/
   ```

2. Create these two YAML files next to each other in `Task5/`.

   **`infra.yaml`** defines Redis:

   ```yaml
   services:
     redis:
       image: redis:alpine
   ```

   **`compose.yaml`** includes `infra.yaml` and defines Flask:

   ```yaml
   include:
     - infra.yaml

   services:
     web:
       build: .
       ports:
         - "8000:5000"
       depends_on:
         - redis
   ```

   With `include`, Compose loads the Redis service into the same project. The `web` service can depend on `redis` even though Redis is defined in a different file.

   - Screenshot as `task5_compose_files.png`, showing both filenames and their contents in one image, with your Ubuntu terminal prompt visible.

3. Move into `Task5/`:

   ```bash
   cd ~/DevOps/Labs/Lab10/Task5
   ```

   Start Flask and Redis together:

   ```bash
   docker compose up -d
   ```

4. Open `http://<server-ip>:8000` in your browser. Refresh the page to verify that the visit count still increases. Keep access to port `8000` limited to your lab client while Flask debug mode is enabled.

   - Screenshot as `task5_counter_page.png`, showing the counter after refreshing, the address bar with port `8000`, and your Ubuntu terminal prompt beside the browser.

5. Stop both services from `Task5/`:

   ```bash
   docker compose down
   ```

   - Screenshot as `task5_compose_down.png`, showing the command and removal of both containers.

**Screenshot Required:**

- `task5_compose_files.png`
- `task5_counter_page.png`
- `task5_compose_down.png`

---

## Task 6: Run WordPress and MariaDB with Compose

1. Create the `Task6/` directory and move into it:

   ```bash
   mkdir -p ~/DevOps/Labs/Lab10/Task6
   ```

   ```bash
   cd ~/DevOps/Labs/Lab10/Task6
   ```

   Create `compose.yaml` with the following contents. The database passwords shown are examples for this lab:

   ```yaml
   services:
     db:
       image: mariadb:10.6.4-focal
       command: --default-authentication-plugin=mysql_native_password
       restart: always
       volumes:
         - db_data:/var/lib/mysql
       environment:
         MYSQL_ROOT_PASSWORD: somewordpress
         MYSQL_DATABASE: wordpress
         MYSQL_USER: wordpress
         MYSQL_PASSWORD: wordpress
       expose:
         - "3306"
         - "33060"

     wordpress:
       image: wordpress:latest
       restart: always
       ports:
         - "80:80"
       volumes:
         - wp_data:/var/www/html
       environment:
         WORDPRESS_DB_HOST: db
         WORDPRESS_DB_USER: wordpress
         WORDPRESS_DB_PASSWORD: wordpress
         WORDPRESS_DB_NAME: wordpress

   volumes:
     db_data:
     wp_data:
   ```

   WordPress connects to MariaDB by the service name `db`. The `db_data` volume holds the database, and `wp_data` holds the WordPress files.

2. Start both services:

   ```bash
   docker compose up -d
   ```

3. Check that both services are running:

   ```bash
   docker compose ps
   ```

   - Screenshot as `task6_compose_ps.png`, showing both `db` and `wordpress` running and the port `80` mapping.

4. Open `http://<server-ip>/` in your browser. If the database is still starting, wait briefly and refresh the page.

   Choose a language and complete the WordPress installer. Enter a site title, your own administrator username and password, and an email address. Select **Install WordPress**, then log in to the dashboard.

   - Screenshot as `task6_wordpress_dashboard.png`, showing the WordPress dashboard, the browser address bar, and your Ubuntu terminal prompt beside the browser. Keep the administrator password out of the screenshot.

5. After capturing the dashboard, stop the project and remove its volumes. Run the command from `Task6/`. The `-v` option deletes this lab's `db_data` and `wp_data` volumes, including the site and database you just set up.

   ```bash
   docker compose down -v
   ```

   - Screenshot as `task6_compose_down_volumes.png`, showing the removal of both containers and the two volumes.

**Screenshot Required:**

- `task6_compose_ps.png`
- `task6_wordpress_dashboard.png`
- `task6_compose_down_volumes.png`

---

## Task 7: Run the Node.js App with MongoDB and Mongo Express

1. On your assigned Ubuntu server, clone the [staging branch](https://github.com/WaqasSaleem97/nodejs-app/tree/staging) into `~/nodejs-app-staging` and open the cloned repository:

   ```bash
   git clone --branch staging --single-branch https://github.com/WaqasSaleem97/nodejs-app.git ~/nodejs-app-staging
   ```

   ```bash
   cd ~/nodejs-app-staging
   ```

2. Build the Node.js image and start the app, MongoDB, and Mongo Express together:

   ```bash
   docker compose up -d --build
   ```

3. Open `http://<server-ip>:8080` in your browser for Mongo Express. Sign in with username `admin` and password `pass`.

   - Screenshot as `task7_mongo_express_webpage.png`, showing the Mongo Express page after sign-in, the address bar with port `8080`, and your Ubuntu terminal prompt beside the browser.

4. Open `http://<server-ip>:3000` to view the Node.js profile page.

   - Screenshot as `task7_profile_webpage.png`, showing the profile page, the address bar with port `3000`, and your Ubuntu terminal prompt beside the browser.

5. In the cloned repository, list the running services:

   ```bash
   docker compose ps
   ```

   - Screenshot as `task7_compose_ps.png`, showing the `my-app`, `mongodb`, and `mongo-express` services running and the published ports.

6. View the service logs:

   ```bash
   docker compose logs
   ```

   - Screenshot as `task7_compose_logs.png`, showing the command and relevant startup lines. For long output, capture the lines that show the app or Mongo Express listening.

7. After capturing the evidence, stop the project from `~/nodejs-app-staging`. The `-v` option also deletes the project's `mongo-data` volume and the lab database data in it.

   ```bash
   docker compose down -v
   ```

   - Screenshot as `task7_compose_down_volumes.png`, showing the command and removal of the containers and volume.

**Screenshot Required:**

- `task7_mongo_express_webpage.png`
- `task7_profile_webpage.png`
- `task7_compose_ps.png`
- `task7_compose_logs.png`
- `task7_compose_down_volumes.png`

---

## Summary

Compose starts both services on a shared network. Ubuntu reaches NGINX by its container name on that network. The browser reaches the same page on the Ubuntu server's published port `9000`.

The second Compose project builds a Flask image and publishes it on port `8000`. The third uses Compose Watch to sync changes into the running container. The fourth connects Flask to Redis, which stores and increments the visit count. The fifth uses `include` to define Redis in `infra.yaml` and run both services as one project. The sixth runs WordPress and MariaDB with separate volumes for the site and database. The seventh builds the Node.js profile app from `staging` and runs it with MongoDB and Mongo Express.

---

## Final Submission Checklist

- [ ] `Task1/compose.yaml` keeps Ubuntu running and publishes NGINX on port `9000`.
- [ ] `docker compose ps` shows Ubuntu and NGINX running in Task 1.
- [ ] I captured successful `curl` and `ping` results and the browser welcome page.
- [ ] `Task2/` contains `app.py`, `requirements.txt`, `Dockerfile`, and `compose.yaml`.
- [ ] I showed Flask running, viewed **Flask inside Docker!!** on port `8000`, and ran `docker compose down` from `Task2/`.
- [ ] I ran `docker compose up --watch` in `Task3/` and captured the synced change and updated Flask page.
- [ ] `Task4/` contains `app.py`, `requirements.txt`, `Dockerfile`, and `compose.yaml`.
- [ ] I showed Flask and Redis running, captured the visit count before and after refreshing, and ran `docker compose down` from `Task4/`.
- [ ] `Task5/compose.yaml` includes `infra.yaml`, and `infra.yaml` defines Redis.
- [ ] I verified the counter on port `8000` and ran `docker compose down` from `Task5/`.
- [ ] `Task6/compose.yaml` runs WordPress and MariaDB on the same Compose network. I completed the browser installation and captured the dashboard before running `docker compose down -v`.
- [ ] I cloned `staging`, built the Node.js image, opened Mongo Express on port `8080` and the profile app on port `3000`, inspected the services and logs, and removed the Task 7 project with `docker compose down -v`.
- [ ] All 25 screenshots use the exact filenames in `Labs/Lab10/screenshots/`.
- [ ] `Lab10_Solution.pdf` contains my identity, captions, and the required evidence in task order.
- [ ] My `Labs/Lab10` directory is visible on GitHub.

## Submission

Save `Task1/compose.yaml`, the files in `Task2/` through `Task5/`, and `Task6/compose.yaml` under `Labs/Lab10/`. Keep the Task 7 clone in `~/nodejs-app-staging` and include its screenshots in your Lab 10 submission. Save the solution PDF as `Labs/Lab10/Lab10_Solution.pdf`. Include your full name, registration number, and GitHub username in the PDF, then add the required screenshots in task order with a short caption for each. Keep the original screenshots in `Labs/Lab10/screenshots/`.

If your student repository ignores PDFs, stage the solution file with `git add -f Labs/Lab10/Lab10_Solution.pdf`.

Submit the URL of your own `DevOps/Labs/Lab10` directory.

## Official References

- [Compose service definitions](https://docs.docker.com/reference/compose-file/services/)
- [Start services with Docker Compose](https://docs.docker.com/reference/cli/docker/compose/up/)
- [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Open a shell in a running container](https://docs.docker.com/reference/cli/docker/container/exec/)
- [Stop services with Docker Compose](https://docs.docker.com/reference/cli/docker/compose/down/)
- [Flask command line](https://flask.palletsprojects.com/en/stable/cli/)
- [Redis INCR command](https://redis.io/docs/latest/commands/incr/)
- [Use Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/)
- [Use include to modularize Compose files](https://docs.docker.com/reference/compose-file/include/)
- [WordPress Docker Official Image](https://hub.docker.com/_/wordpress)
- [Node.js demo application, staging branch](https://github.com/WaqasSaleem97/nodejs-app/tree/staging)
- [View Compose service logs](https://docs.docker.com/reference/cli/docker/compose/logs/)

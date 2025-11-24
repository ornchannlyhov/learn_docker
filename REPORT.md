# Lab 2: Docker - Submission Report

**Student Name:** Ornchann Lyhov  
**Group:** 02  
**Repository:** [https://github.com/ornchannlyhov/learn_docker](https://github.com/ornchannlyhov/learn_docker)

---

## Part 1: Containerize an application

**Notes:**
- Created a `Dockerfile` to define the image.
- Used `node:lts-alpine` as the base image for a smaller footprint.
- Exposed port 3000 for the application.
- Built the image using `docker build -t getting-started .`.

**Screenshot:**
> *[Place screenshot of 'docker build' success here]*

---

## Part 2: Update the application

**Notes:**
- Updated the source code.
- Rebuilt the image to reflect changes.
- Learned that containers are immutable; code changes require a rebuild.

**Screenshot:**
> *[Place screenshot of 'docker images' listing here]*

---

## Part 3: Share the application

**Notes:**
- Tagged the image for Docker Hub: `docker tag getting-started ornchannlyhov/getting-started`.
- Pushed the image: `docker push ornchannlyhov/getting-started`.
- Verified the image exists on Docker Hub.

**Screenshot:**
> *[Place screenshot of 'docker push' output and Docker Hub repo here]*

---

## Part 4: Persist the DB

**Notes:**
- By default, container data is lost when removed.
- Used a named volume to persist the SQLite database.
- Command: `docker run -dp 3000:3000 -v todo-db:/etc/todos getting-started`.

**Screenshot:**
> *[Place screenshot of 'docker volume ls' here]*

---

## Part 5: Use bind mounts

**Notes:**
- Used bind mounts for development to see code changes instantly without rebuilding.
- Mounted the `src` directory into the container.
- Command: `docker run -dp 3000:3000 -w /app -v "$(pwd):/app" node:18-alpine sh -c "yarn install && yarn run dev"`.

---

## Part 6: Multi-container apps

**Notes:**
- Added a MySQL database service.
- Created a dedicated network for the app and database to communicate.
- Started the MySQL container attached to the network.

---

## Part 7: Use Docker Compose

**Notes:**
- Created `docker-compose.yml` to define both `app` and `mysql` services.
- Defined environment variables for database connection.
- Used `docker-compose up -d` to start the entire stack with one command.

**Screenshot:**
> *[Place screenshot of 'docker ps' showing multiple containers here]*
> *[Place screenshot of browser view of the working app here]*

---

## Part 8: Image-building best practices

**Notes:**
- Optimized `Dockerfile` by copying `package.json` first.
- This leverages Docker's layer caching: dependencies are only re-installed if `package.json` changes.
- Used `.dockerignore` to exclude `node_modules`.

---

## Part 9: What next

**Notes:**
- Explored Kubernetes and Swarm for orchestration (future topics).
- Learned about Cloud Native Computing Foundation (CNCF) projects.

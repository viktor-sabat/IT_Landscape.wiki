# <img src="https://cdn.worldvectorlogo.com/logos/mongodb-icon-1.svg" alt="MongoDB" width="60"/> MongoDB Docker Compose Setup

![Docker Badge](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![Docker Compose Badge](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![MongoDB Badge](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white&style=for-the-badge)
![Git Badge](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white&style=for-the-badge)
![GitHub Badge](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white&style=for-the-badge)

---

## Introduction

This guide walks you through the steps to set up a MongoDB database using Docker Compose, and document the process in a GitHub Wiki. We’ll start from creating a directory for the project and proceed to running MongoDB in a Docker container.

## Prerequisites

Ensure you have the following installed on your machine:
- [Git Bash](https://git-scm.com/downloads) (for terminal commands)
- [Docker](https://www.docker.com/get-started) and Docker Compose
- [MongoDB Compass](https://www.mongodb.com/products/compass) (for GUI-based interaction with MongoDB)

## Steps

### 1. Open Git Bash

Open Git Bash on your computer to start working on the project.

### 2. Create a Project Directory

In Git Bash, create a new directory for your project and navigate into it:

```bash
mkdir mongodb-docker
cd mongodb-docker
```

### 3. Create a `docker-compose.yml` File
Using a text editor like `nano`, create a `docker-compose.yml` file inside the project directory:

```bash
nano docker-compose.yml
```

Paste the following content into the file:

```yaml
version: '3.8'  # Version of the Docker Compose file format

services:  # Define the services (containers) to be run
  mongodb:  # Name of the MongoDB service
    image: mongo:latest  # Use the latest MongoDB image from Docker Hub
    container_name: my_mongo  # Name of the container
    environment:  # Set environment variables for the MongoDB container
      - MONGO_INITDB_ROOT_USERNAME=admin  # MongoDB root username
      - MONGO_INITDB_ROOT_PASSWORD=admin123  # MongoDB root password
    ports:
      - "27017:27017"  # Map port 27017 of the container to port 27017 on the host
    volumes:
      - mongo_data:/data/db  # Persist MongoDB data by mapping to a named volume

volumes:  # Define volumes to persist data
  mongo_data:  # Named volume for MongoDB data storage
```

Save and exit the editor (press `Ctrl + X`, then `Y`, and hit `Enter`).

### 4. Run Docker Compose
To start the MongoDB container, run the following command in Git Bash:
```bash
docker-compose up -d
```

![image](https://github.com/user-attachments/assets/fe32860a-0d75-4b5c-af77-380800de3984)
This command will download the MongoDB image (if not already downloaded) and start a container in detached mode.

### 5. Verify the MongoDB Container is Running
Check if the MongoDB container is running with:
```bash
docker ps
```
You should see a container named `my_mongo` in the list.

### 6. Connect to MongoDB using MongoDB Compass

1. **Open MongoDB Compass**:
   - Launch the MongoDB Compass application on your computer.

![image](https://github.com/user-attachments/assets/0f3578ea-f4fa-4609-84b8-5f4ea522b47e)

2. **Create a New Connection**:
   - In the MongoDB Compass connection screen, enter the following connection string in the URI field:
     ```plaintext
     mongodb://admin:admin123@localhost:27017
     ```
   - Click on the **"Connect"** button.

3. **Explore the Database**:
   - Once connected, you can explore the databases, create collections, insert documents, and perform other operations using MongoDB Compass's graphical interface.

![image](https://github.com/user-attachments/assets/afa97294-1d6c-40cc-be6d-978b87f7f51d)
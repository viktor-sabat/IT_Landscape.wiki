# <img src="https://cdn-icons-png.flaticon.com/512/919/919853.png" alt="Drupal Icon" width="60" height="60" style="vertical-align: middle;"> **Collaboration Tools** 

[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/)
[![VSCode](https://img.shields.io/badge/VSCode-007ACC?logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)

This page covers various collaboration tools with a focus on Docker and related technologies.

---

## **Introduction to Docker**

Docker is an open-source platform designed to automate the deployment, scaling, and management of applications using containerization. Containers allow you to package an application with all its dependencies into a standardized unit for software development.

### **Key Concepts:**
- **Image:** A read-only template with instructions for creating a Docker container.
- **Container:** A runnable instance of an image. Containers are isolated from each other and the host system.
- **Docker Hub:** A registry where Docker images are stored and shared.

---

## **Installation Instructions**

To get started with Docker on Windows, follow these steps:

1. **Download Docker Desktop:**
   - Visit the [Docker Desktop](https://www.docker.com/products/docker-desktop) website and download the installer for Windows.

2. **Install Docker Desktop:**
   - Run the installer and follow the on-screen instructions to complete the installation.

3. **Verify Installation:**
   - Open Command Prompt or PowerShell and type:

     ```sh
     docker --version
     ```

4. **Start Docker Desktop:**
   - After installation, launch Docker Desktop. Docker should start automatically.

---

## **Basic Commands**

Here are some essential Docker commands to get you started:

- **Pull an Image:**
  - Downloads an image from Docker Hub.

    ```sh
    docker pull [image-name]
    ```

- **Run a Container:**
  - Starts a container from a specified image.

    ```sh
    docker run [image-name]
    ```

- **List Running Containers:**
  - Shows all currently running containers.

    ```sh
    docker ps
    ```

- **Stop a Running Container:**
  - Stops a container using its container ID.

    ```sh
    docker stop [container-id]
    ```

- **Remove a Container:**
  - Deletes a stopped container.

    ```sh
    docker rm [container-id]
    ```

---

## **Dockerfile**

A **Dockerfile** is a text document that contains all the commands a user could call on the command line to assemble an image. Using `docker build`, users can create an automated build that executes several command-line instructions in succession.

### **Basic Dockerfile Example:**

```Dockerfile
# Use an official Node.js runtime as a parent image
FROM node:14

# Set the working directory
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . .

# Install any needed packages
RUN npm install

# Make port 8080 available to the world outside this container
EXPOSE 8080

# Define the command to run the application
CMD ["npm", "start"]
```

## **Example: Dockerizing an Angular Project**

This section provides a step-by-step guide to Dockerizing your Angular project. Follow these instructions to create a Dockerfile, build a Docker image, and run your application inside a Docker container.

### **1. Add a Dockerfile to the Root of the Project**

![Animation](https://github.com/user-attachments/assets/f05f4f72-7dfd-4a65-bdfd-c90949b18c3a)

### **2. Build the Docker Image**

Navigate to your project directory using Git Bash and run the following command to build the Docker image.

![Animation](https://github.com/user-attachments/assets/ee7f4dd9-f040-40c6-9ede-7357636c5ab2)

This command will create a Docker image named my-angular-app based on the instructions in the Dockerfile.

### **3. Run the Docker Container**

Once the image is built, run the following command to start a Docker container from the image:

![Animation](https://github.com/user-attachments/assets/8b9796fd-c384-4323-9763-1dba23d693ff)

This command maps port `4200` of the container to port `4200` on your local machine, allowing you to access your Angular app in your browser.

### **4. Access the Application**

Open your web browser and navigate to `http://localhost:4200` to access your Angular application running inside the Docker container.

![Animation](https://github.com/user-attachments/assets/171abd76-c8a4-45da-9f83-58f4de21b9b6)



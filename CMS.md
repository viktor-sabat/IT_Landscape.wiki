# <img src="https://www.drupal.org/favicon.ico" alt="Drupal Icon" width="60" height="60" style="vertical-align: middle;"> Getting Started with Drupal on Docker

[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Drupal](https://img.shields.io/badge/Drupal-0678BE?logo=drupal&logoColor=white)](https://www.drupal.org/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/wodby/docker4drupal)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)

## Introduction to Your Chosen CMS:

### Brief Explanation:
Drupal is the chosen CMS for this project. It is an open-source content management framework used to build and manage websites and online applications. The choice of Drupal is based on its flexibility, powerful features, and extensive community support.

### Key Concepts of Drupal:
- **Editors:** Drupal provides an intuitive interface for users to create, edit, and publish content without any technical knowledge.
- **Underlying Programming Language:** Drupal is built on PHP, a popular server-side programming language, and utilizes a MySQL database to store data.
- **Popular Websites:** Some popular websites using Drupal include NASA, The Economist, and Harvard University.

## Startup Instructions:

### Step-by-Step Instructions for Starting Drupal via Docker:
1. Clone the docker4drupal repository from GitHub: `git clone https://github.com/wodby/docker4drupal.git`.
2. Navigate to the cloned repository: `cd docker4drupal`.
3. Start the containers by running the following command: `docker-compose up -d`.
4. Allow the containers 10-20 seconds to initialize after starting.
5. Drupal is now accessible at [http://drupal.docker.localhost:8000](http://drupal.docker.localhost:8000).

    ![Language Selection](https://github.com/user-attachments/assets/6c0eda35-49a7-4231-b787-9e42cb88f200)

6. Choose the preferred language:

    ![Installation](https://github.com/user-attachments/assets/86f76797-b88d-4146-accb-0416489d049e)

7. Wait until the installation is completed:

    ![Website Configuration](https://github.com/user-attachments/assets/f5cfb50b-e51b-4036-b391-4c73c351a145)

8. Configure the website:

    ![Welcome Page](https://github.com/user-attachments/assets/8ee6e373-71a4-4e07-87c4-55ca01c9ab23)

9. Access the Drupal welcome page:

    ![Add Content](https://github.com/user-attachments/assets/b085da65-f3cb-4e5b-962f-7104911588a7)

10. Click on the `Add Content` button to add a page:

    ![Choose Page Type](https://github.com/user-attachments/assets/11ca1d8a-66bb-4fb5-9adb-c37a5be4c447)

11. Choose the page type:

    ![Fill Page](https://github.com/user-attachments/assets/0ec354d6-bfa5-4a8b-ac2b-ad525e61879c)
    - Make sure to choose the "Full HTML" mode as a page type.
    - On the toolbar, activate the "Source" option.

12. Fill in the page details:

    ![Page Preview](https://github.com/user-attachments/assets/61294d95-303e-4fef-8c7d-e3b8bd02a7c8)

### Example of a CV Page:

![CV Page Example](https://github.com/user-attachments/assets/d63d3a64-6e4c-4c69-adcb-03d298a0a4cb)

### Reference for Help:

[![GitHub Repo](https://img.shields.io/badge/Repository-docker4drupal-181717?logo=github&logoColor=white)](https://github.com/wodby/docker4drupal)  
For assistance with the startup process, users can refer to the official documentation of docker4drupal on GitHub: [docker4drupal Documentation](https://github.com/wodby/docker4drupal).

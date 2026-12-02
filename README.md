
# Finance Tracker

A personal finance management web application built with
Spring Boot, Java 25, and MySQL.

## Features
- User registration and login
- Income and expense management
- Category management
- Financial dashboard
- Secure authentication with Spring Security

## Technologies
- Java 25
- Spring Boot 4.1.2
- Spring Data JPA
- Spring Security
- Thymeleaf & Bootstrap
- MySQL 8.4
- Maven
- Docker & Docker Compose

## Running with Docker

### Requirements
- Docker Desktop or Docker Engine
- Docker Compose

### Steps

1. Clone the repository:

   git clone https://github.com/hothayfa12/finance-tracker-springboot.git

2. Open the project directory:

   cd finance-tracker-springboot

3. Create the environment file:

   cp .env.example .env

4. Edit `.env` and set your database passwords.

5. Build and start the application:

   docker compose up -d --build

6. Open the application:

   http://localhost:8081

## Stop the Application

docker compose down

Database data is preserved using a Docker volume.

## Architecture

Browser → Spring Boot → Spring Data JPA → MySQL

Docker Compose runs the application and database as
separate containers on the same internal network.


## Production Deployment on AWS EC2

Finance Tracker is deployed on an AWS EC2 virtual private server (VPS) using Ubuntu, Docker, and Docker Compose.

### Live Application

**Production URL:** http://18.223.205.61:8081

> This is a demonstration deployment using HTTP. Use test credentials only. The public IP address may change if the EC2 instance is stopped and started.

### Server Configuration

| Component | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Service | Amazon EC2 |
| Region | US East (Ohio), us-east-2 |
| Instance Type | t3.small |
| Operating System | Ubuntu Server 24.04 LTS |
| Storage | 20 GiB gp3 |
| Container Platform | Docker and Docker Compose |
| Application | Java Spring Boot |
| Database | MySQL 8.4 |

### Deployment Steps

#### 1. Create and configure an EC2 instance

Launch an Ubuntu Server instance on AWS EC2.

Configure the Security Group to allow:
- SSH (TCP 22) from your trusted public IP address.
- Application traffic (TCP 8081) from the internet.

Do not expose the MySQL port (3306) publicly.

#### 2. Connect to the server

```bash
ssh -i ~/.ssh/finance-tracker-key.pem ubuntu@PUBLIC_IP
```

Replace `PUBLIC_IP` with the instance's public IPv4 address.

#### 3. Install Git and Docker

```bash
sudo apt update
sudo apt install -y git ca-certificates curl
```

Install Docker Engine and the Docker Compose plugin using the official Ubuntu installation instructions:

https://docs.docker.com/engine/install/ubuntu/

Verify the installations:

```bash
git --version
sudo docker --version
sudo docker compose version
sudo docker run --rm hello-world
```

#### 4. Clone the repository

```bash
git clone https://github.com/hothayfa12/finance-tracker-springboot.git
cd finance-tracker-springboot
```

#### 5. Configure environment variables

Create a local environment file:

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

Set strong, unique values for:

```dotenv
MYSQL_ROOT_PASSWORD=YOUR_STRONG_ROOT_PASSWORD
MYSQL_PASSWORD=YOUR_STRONG_APP_PASSWORD
```

Never commit the `.env` file or real passwords to GitHub.

#### 6. Build and start the containers

```bash
sudo docker compose config --quiet
sudo docker compose up -d --build
```

Docker Compose starts the MySQL database and the Spring Boot application.

The application uses port 9090 inside its container and is published through port 8081 on the EC2 instance.

#### 7. Verify deployment

```bash
sudo docker compose ps
sudo docker compose logs --tail=50 app
```

Open the application in a browser:

```text
http://PUBLIC_IP:8081
```

Verify that user registration, authentication, and financial transactions work correctly.

### Deployment Architecture

```text
Internet / Browser
        |
        | HTTP :8081
        v
AWS EC2 (Ubuntu Server)
        |
        v
Docker Compose
        |
        +-- Spring Boot App (Container Port 9090)
        |
        +-- MySQL 8.4 (Internal Port 3306)
                |
                v
        Persistent Docker Volume
```

### Security Notes

- SSH access is restricted to a trusted IP address.
- MySQL is not publicly exposed.
- Database passwords are stored in a server-local `.env` file.
- Docker uses a persistent volume for MySQL data.
- HTTPS should be configured before using this deployment with sensitive or real financial information.

### Deployment Evidence

Screenshots of the installation, repository cloning, image build, running containers, and deployed website are available in `docs/screenshots/`.

Deployment challenges and resolutions are documented in `docs/notes.md`.

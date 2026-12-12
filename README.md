# 🚀 Three-Tier Student Management Application | Docker & CI/CD

A containerized **Three-Tier Student Management Application** built using Python Flask, PostgreSQL, Nginx, Docker, and GitHub Actions.

This project demonstrates how to containerize a multi-tier application, automate Docker image builds, publish images to Docker Hub, and deploy the application on AWS EC2.

## 🏗️ Project Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Build Docker Images]
    D --> E[Push Images to Docker Hub]
    E --> F[AWS EC2 Instance]
    F --> G[Pull Docker Images]

    subgraph EC2["AWS EC2 - Docker Environment"]
        G --> H[Docker Network: mynetwork]
        H --> I[Frontend - Nginx]
        H --> J[Backend - Python Flask]
        H --> K[Database - PostgreSQL]
        K --> L[(Docker Volume: pgdata)]
        I <--> J
        J <--> K
    end

    U[Users / Browser] --> I
```

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Web Server | Nginx |
| Backend | Python Flask |
| Database | PostgreSQL |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Image Registry | Docker Hub |
| Cloud Platform | AWS EC2 |
| Container Networking | Docker Network |
| Persistent Storage | Docker Volume |

## ✨ Project Features

- Three-tier application architecture.
- Independent frontend, backend, and database containers.
- Docker image creation and management.
- Automated image build workflow using GitHub Actions.
- Docker Hub image publishing.
- Versioned Docker images using Git commit-based tags.
- AWS EC2 deployment.
- Custom Docker network for container communication.
- Persistent PostgreSQL storage using Docker volumes.
- Runtime configuration through environment variables.

## 🐳 Docker Hub Images

The project uses the following Docker Hub repositories:

| Service | Docker Hub Image |
|---|---|
| Frontend | `navaldhake/my-webapp-frontend` |
| Backend | `navaldhake/my-webapp-backend` |
| Database | `navaldhake/my-webapp-database` |

Images are tagged using the Git commit SHA to identify individual builds.

Example:

```text
dev-55b8ca3c3fc0ceece435f152ba98b2be53ba5046
```

Use the same image tag for all three services when deploying a matching build.

## 🔄 CI/CD Workflow

1. Developer pushes application changes to GitHub.
2. GitHub Actions starts the configured workflow.
3. Docker images are built for the application services.
4. Versioned images are published to Docker Hub.
5. AWS EC2 pulls the required images from Docker Hub.
6. Docker containers are started using a custom Docker network.
7. PostgreSQL stores application data in a persistent Docker volume.
8. Users access the frontend through their web browser.

## ☁️ AWS EC2 Deployment

### Prerequisites

- AWS EC2 Linux instance.
- Docker installed and running.
- Docker Hub image access.
- SSH access to the EC2 instance.
- EC2 Security Group configured.

### 1. Connect to EC2

From your local machine:

```bash
ssh -i your-key.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

### 2. Set the Docker Image Tag

On your EC2 instance:

```bash
export IMAGE_TAG=dev-YOUR_GIT_COMMIT_SHA
```

Replace `YOUR_GIT_COMMIT_SHA` with the actual image tag published by GitHub Actions.

### 3. Pull Docker Images

```bash
docker pull navaldhake/my-webapp-frontend:$IMAGE_TAG

docker pull navaldhake/my-webapp-backend:$IMAGE_TAG

docker pull navaldhake/my-webapp-database:$IMAGE_TAG
```

Verify downloaded images:

```bash
docker images
```

### 4. Create Docker Network

```bash
docker network create mynetwork
```

This network allows the application containers to communicate with one another.

### 5. Create Persistent Docker Volume

```bash
docker volume create pgdata
```

The volume stores PostgreSQL data independently of the database container.

### 6. Run PostgreSQL Database

```bash
docker run -d \
  --name my_postgres \
  --network mynetwork \
  --restart unless-stopped \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=YOUR_DB_PASSWORD \
  -e POSTGRES_DB=mydatabase \
  -v pgdata:/var/lib/postgresql/data \
  navaldhake/my-webapp-database:$IMAGE_TAG
```

Check database logs:

```bash
docker logs my_postgres
```

Wait until PostgreSQL is ready:

```bash
until docker exec my_postgres pg_isready -U admin -d mydatabase; do
  sleep 2
done
```

### 7. Run Python Flask Backend

```bash
docker run -d \
  --name my-python-container \
  --network mynetwork \
  --restart unless-stopped \
  -e DB_HOST=my_postgres \
  -e DB_PORT=5432 \
  -e DB_NAME=mydatabase \
  -e DB_USERNAME=admin \
  -e DB_PASSWORD=YOUR_DB_PASSWORD \
  -e DB_SSLMODE=disable \
  -e CORS_ORIGINS="*" \
  -p 5000:5000 \
  navaldhake/my-webapp-backend:$IMAGE_TAG
```

Check backend logs:

```bash
docker logs my-python-container
```

Test API endpoints from EC2:

```bash
curl http://localhost:5000/ready

curl http://localhost:5000/students

curl http://localhost:5000/items
```

### 8. Run Nginx Frontend

Replace `YOUR_EC2_PUBLIC_IP` with your actual EC2 public IP address.

```bash
docker run -d \
  --name my-frontend-container \
  --network mynetwork \
  --restart unless-stopped \
  -e API_URL="http://YOUR_EC2_PUBLIC_IP:5000" \
  -p 3000:80 \
  navaldhake/my-webapp-frontend:$IMAGE_TAG
```

Nginx serves the frontend, while JavaScript communicates with the Flask backend using the configured API URL.

### 9. Verify Running Containers

```bash
docker ps
```

Expected application containers:

| Container | Service | Port |
|---|---|---|
| `my-frontend-container` | Nginx | 3000 |
| `my-python-container` | Python Flask | 5000 |
| `my_postgres` | PostgreSQL | 5432 (internal) |

### 10. Access the Application

Open your browser:

```text
http://YOUR_EC2_PUBLIC_IP:3000
```

Your Student Management Application should now be accessible.

## 🔐 AWS Security Group Configuration

Configure the following inbound rules for your EC2 instance:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH access |
| 3000 | TCP | Frontend access |
| 5000 | TCP | Backend API access |

**Security recommendations:**

- Restrict SSH access to your own IP address.
- Restrict backend access to trusted sources.
- Do not expose PostgreSQL port 5432 publicly.
- Use strong database credentials.
- Use HTTPS and secure secrets management for production deployments.

## 💾 Docker Networking & Persistent Storage

### Docker Network

The custom Docker network allows containers to communicate using their container names.

```bash
docker network inspect mynetwork
```

### Docker Volume

PostgreSQL data is stored in the named Docker volume `pgdata`.

```bash
docker volume inspect pgdata
```

This helps preserve database records when containers are removed or recreated.

**Important:** Do not delete the `pgdata` volume unless you intentionally want to remove the stored database data.

## 📋 Useful Docker Commands

### View Containers

```bash
docker ps
docker ps -a
```

### View Images

```bash
docker images
```

### Check Container Logs

```bash
docker logs my_postgres
docker logs my-python-container
docker logs my-frontend-container
```

### Follow Backend Logs

```bash
docker logs -f my-python-container
```

### Access PostgreSQL

```bash
docker exec -it my_postgres psql -U admin -d mydatabase
```

### Stop Containers

```bash
docker stop my-frontend-container
docker stop my-python-container
docker stop my_postgres
```

### Remove Containers

```bash
docker rm -f my-frontend-container
docker rm -f my-python-container
docker rm -f my_postgres
```

### Inspect Docker Network

```bash
docker network inspect mynetwork
```

## 📚 Key Learnings

Through this project, I gained practical experience with:

- Docker image creation and container management.
- CI/CD automation using GitHub Actions.
- Docker Hub image publishing and pulling.
- AWS EC2 application deployment.
- Container-to-container communication.
- Docker volumes and persistent database storage.
- Backend REST API integration.
- Multi-tier application architecture.

## 🚀 Future Improvements

- Configure HTTPS using Nginx and SSL certificates.
- Implement automated deployment after successful image publishing.
- Add monitoring and centralized logging.
- Improve secrets management.
- Add health checks and deployment rollback.

## 👨‍💻 Author

**Naval Dhake**

MCA Student | Aspiring Cloud & DevOps Engineer

- GitHub: [@navald1234](https://github.com/navald1234)
- Project Repository: [3-tyre-ci](https://github.com/navald1234/3-tyre-ci)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!

**Build. Containerize. Automate. Deploy. Learn.** 🚀
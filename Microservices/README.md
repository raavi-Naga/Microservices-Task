# Node.js Microservices – Docker Containerization and Orchestration

## 1. Project Overview

This project demonstrates the containerization and orchestration of four Node.js microservices using Docker and Docker Compose.

The application consists of four services:

- **User Service** – Port 3000
- **Product Service** – Port 3001
- **Order Service** – Port 3002
- **Gateway Service** – Port 3003

Each microservice is containerized using an individual Dockerfile. Docker Compose is used to build, run, and manage all services through a shared Docker network.

---

## 2. Implementation Steps

### Step 1: Fork the Repository

1. Open the original repository:  
   https://github.com/mohanDevOps-arch/Microservices-Task
2. Click on **Fork**.
3. Click **Create fork**.
4. The repository will be copied to your personal GitHub account.

**Screenshot: Fork Repository**

![Fork Repository](screenshots/fork-repository.png)

### Step 2: Clone Project to Local Machine

1. Open your forked GitHub repository.
2. Copy the HTTPS repository URL.
3. Open PowerShell.
4. Navigate to your preferred project directory.
5. Execute the following command:

```powershell
git clone https://github.com/raavi-Naga/Microservices-Task
```

6. Navigate to the cloned project:

```powershell
cd Microservices-Task
```

7. Navigate to the Microservices folder:

```powershell
cd Microservices
```

**Screenshot: Project Cloning**

![Clone Project](screenshots/clone-project.png)

### Step 3: Project Structure

The project contains four Node.js microservices. Each service has its own application file, package configuration, and Dockerfile.

The final project structure is:

```text
Microservices-Task/
│
├── Microservices/
│   │
│   ├── user-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── product-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── order-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── gateway-service/
│   │   ├── app.js
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   ├── docker-compose.yml
│   ├── README.md
│   │
│   └── screenshots/
│
├── .gitignore
├── LICENSE
└── README.md
```

**Description of Important Files**

| File/Folder | Purpose |
|---|---|
| app.js | Contains the Node.js application code. |
| package.json | Contains application dependencies and configuration. |
| Dockerfile | Defines instructions to build each service image. |
| docker-compose.yml | Defines services, port mappings, and shared network. |
| README.md | Documents setup, execution, testing, and troubleshooting. |
| screenshots/ | Stores implementation and testing evidence. |

### Step 4: Open the Project in Visual Studio Code

1. Open Visual Studio Code.
2. Select **File → Open Folder**.
3. Navigate to the cloned project.
4. Select the Microservices folder.
5. Verify that all four service folders are available in the Explorer.

**Screenshot: Project in Visual Studio Code**

![Project Structure](screenshots/project-structure.png)

### Step 5: Create Dockerfiles

Create an individual Dockerfile inside each microservice folder.

#### 5.1 User Service Dockerfile

Create a file named `Dockerfile` inside `user-service`.

**Screenshot: User Service Dockerfile**

![User Dockerfile](screenshots/user-dockerfile.png)

#### 5.2 Product Service Dockerfile

Create a file named `Dockerfile` inside `product-service`.

**Screenshot: Product Service Dockerfile**

![Product Dockerfile](screenshots/product-dockerfile.png)

#### 5.3 Gateway Service Dockerfile

Create a file named `Dockerfile` inside `gateway-service`.

**Screenshot: Gateway Service Dockerfile**

![Gateway Dockerfile](screenshots/gateway-dockerfile.png)

#### 5.4 Order Service Dockerfile

Create a file named `Dockerfile` inside `order-service`.

**Screenshot: Order Service Dockerfile**

![Order Dockerfile](screenshots/order-dockerfile.png)

### Step 6: Create Docker Compose File

Create a file named `docker-compose.yml` inside the Microservices folder.

The Docker Compose configuration defines all four services, their build paths, port mappings, dependencies, and shared network.

The services communicate through a shared bridge network named `microservices-network`.

**Screenshot: Docker Compose Configuration**

![Docker Compose](screenshots/docker-compose.png)

---

## 3. Local Testing and Validation

### Step 1: Validate Docker Compose Configuration

Open the terminal inside the Microservices folder and execute:

```powershell
docker compose config
```

This command validates the Docker Compose configuration and displays the resolved service definitions.

**Screenshot: Compose Configuration Validation**

![Compose Validation](screenshots/compose-validation.png)

### Step 2: Build and Start All Services

Execute:

```powershell
docker compose up --build
```

This command builds the Docker images and starts all four microservices.

The following services started successfully:

- User Service – Port 3000
- Product Service – Port 3001
- Order Service – Port 3002
- Gateway Service – Port 3003

**Screenshot: Docker Compose Build and Startup**

![Docker Compose Startup](screenshots/docker-compose-up.png)

### Step 3: Test Individual Service Endpoints Using PowerShell

The following endpoints were tested using PowerShell.

**User Service**

```powershell
Invoke-RestMethod http://localhost:3000/users
```

**Product Service**

```powershell
Invoke-RestMethod http://localhost:3001/products
```

**Order Service**

```powershell
Invoke-RestMethod http://localhost:3002/orders
```

**Gateway Health Check**

```powershell
Invoke-RestMethod http://localhost:3003/health
```

All four services responded successfully through their respective localhost ports.

**Screenshot: Individual Service Testing**

![Service Testing](screenshots/gateway-communication.png)

### Step 4: Verify Gateway Communication

The Gateway Service was tested to verify communication with the other three microservices.

**Gateway → User Service**

```powershell
Invoke-RestMethod http://localhost:3003/api/users
```

**Gateway → Product Service**

```powershell
Invoke-RestMethod http://localhost:3003/api/products
```

**Gateway → Order Service**

```powershell
Invoke-RestMethod http://localhost:3003/api/orders
```

The Gateway successfully communicated with all three services through the shared Docker network.

The Order Service returned an empty collection because no order records were available. This is an expected response.

**Screenshot: Gateway Communication Testing**

![Gateway Communication](screenshots/service-testing.png)

### Step 5: Verify Running Containers

Execute:

```powershell
docker compose ps
```

This command displays the status and port mappings of all running containers.

The following containers were verified:

- user-service
- product-service
- order-service
- gateway-service

All four containers were running successfully.

**Screenshot: Running Docker Containers**

![Docker Container Status](screenshots/docker-compose-ps.png)

### Step 6: Verify Service Outputs in the Browser Using Localhost

After starting all Docker containers, the service endpoints were also verified directly in the web browser using their localhost URLs.

**6.1 User Service – Port 3000**

URL: http://localhost:3000/users

![User Service Browser Output](screenshots/user-service-output.png)

**6.2 Product Service – Port 3001**

URL: http://localhost:3001/products

![Product Service Browser Output](screenshots/product-service-output.png)

**6.3 Gateway Health Check – Port 3003**

URL: http://localhost:3003/health

The Gateway health endpoint confirmed that the Gateway Service was running successfully.

![Gateway Health Check](screenshots/gateway-health.png)

**6.4 Gateway – User Service Communication**

URL: http://localhost:3003/api/users

![Gateway User Output](screenshots/gateway-users-api.png)

**6.5 Gateway – Product Service Communication**

URL: http://localhost:3003/api/products

![Gateway Product Output](screenshots/gateway-products-api.png)

All the above endpoints were verified through the browser, and the Gateway successfully retrieved responses from the respective microservices.

---

## 4. Service Endpoints

| Service | Port | Endpoint |
|---|---:|---|
| User Service | 3000 | http://localhost:3000/users |
| Product Service | 3001 | http://localhost:3001/products |
| Order Service | 3002 | http://localhost:3002/orders |
| Gateway Service | 3003 | http://localhost:3003/health |

### Gateway API Endpoints

| Endpoint | Description |
|---|---|
| `/api/users` | Retrieves User Service data. |
| `/api/products` | Retrieves Product Service data. |
| `/api/orders` | Retrieves Order Service data. |

---

## 5. Docker Network Configuration

All four microservices are connected through a shared Docker bridge network named:

`microservices-network`

The Gateway communicates with other services using their Docker Compose service names:

- `user-service:3000`
- `product-service:3001`
- `order-service:3002`

This allows communication between containers without using localhost for inter-container requests.

---
### Step 6: Verify Docker Images and Containers

Docker Desktop was used to verify that all four microservice containers
were running and their corresponding Docker images were created.

**Docker Desktop – Containers**

![Docker Containers](screenshots/docker-desktop-containers.png)

**Docker Desktop – Images**

![Docker Images](screenshots/docker-desktop-images.png)
## 7. Troubleshooting

### Docker Desktop is not running

Start Docker Desktop and retry the Docker Compose command.

### Port already in use

Check whether another application is using the required port and stop the conflicting application if necessary.

### Container startup issues

Check the container logs:

```powershell
docker compose logs
```

Check an individual service:

```powershell
docker compose logs user-service
```

### Rebuild containers

```powershell
docker compose down
docker compose up --build
```

---

## 8. Stop the Application

To stop and remove the containers and network, execute:

```powershell
docker compose down
```

---

## 9. Conclusion

Successfully containerized four Node.js microservices using individual Dockerfiles and orchestrated them using Docker Compose.

All four services were built and started successfully. Their localhost endpoints were tested using PowerShell and a web browser. Communication between the Gateway and individual microservices was also verified through the shared Docker network.
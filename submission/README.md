\# Node.js Microservices with Docker Compose



\## 1. Objective



The objective of this project is to containerize four Node.js microservices using Docker and orchestrate them using Docker Compose.



\## 2. Services and Ports



| Service | Port | Health Endpoint |

|---|---:|---|

| User Service | 3000 | http://localhost:3000/health |

| Product Service | 3001 | http://localhost:3001/health |

| Order Service | 3002 | http://localhost:3002/health |

| Gateway Service | 3003 | http://localhost:3003/health |



\## 3. Prerequisites



\- Docker Desktop installed and running

\- Docker Compose

\- PowerShell or another terminal



\## 4. Project Structure



```text

submission/

├── user-service/

│   └── Dockerfile

├── product-service/

│   └── Dockerfile

├── order-service/

│   └── Dockerfile

├── gateway-service/

│   └── Dockerfile

├── docker-compose.yml

├── README.md

└── screenshots/

```



\## 5. Build and Run



Open PowerShell in the directory containing `docker-compose.yml`.



Build the images and start all services:



```powershell

docker compose up --build -d

```



Check the running containers:



```powershell

docker compose ps

```



\## 6. Test the Health Endpoints



Run these commands in PowerShell:



```powershell

Invoke-RestMethod http://localhost:3000/health

Invoke-RestMethod http://localhost:3001/health

Invoke-RestMethod http://localhost:3002/health

Invoke-RestMethod http://localhost:3003/health

```



Each service should return a healthy status message.



\## 7. Test the APIs



| Method | Endpoint | Description |

|---|---|---|

| GET | http://localhost:3000/users | Retrieve users |

| GET | http://localhost:3001/products | Retrieve products |

| GET | http://localhost:3002/orders | Retrieve orders |

| GET | http://localhost:3003/api/users | Retrieve users through the gateway |

| GET | http://localhost:3003/api/products | Retrieve products through the gateway |

| GET | http://localhost:3003/api/orders | Retrieve orders through the gateway |

| POST | http://localhost:3003/api/orders | Create an order through the gateway |



\### Example: Create an Order



```powershell

$body = @{

&#x20;   userId = 1

&#x20;   productId = 1

} | ConvertTo-Json



Invoke-RestMethod `

&#x20;   -Uri http://localhost:3003/api/orders `

&#x20;   -Method POST `

&#x20;   -ContentType "application/json" `

&#x20;   -Body $body

```



Run the GET orders endpoint again to verify the new order.



\## 8. Docker Network



All four services are connected to a shared Docker bridge network named `microservices-network`.



The gateway communicates with other services using their Docker Compose service names, for example:



\- `http://user-service:3000/users`

\- `http://product-service:3001/products`

\- `http://order-service:3002/orders`



\## 9. Troubleshooting



\*\*Containers are not running\*\*



```powershell

docker compose ps

docker compose logs

```



\*\*A port is already in use\*\*



Stop the application using that port or change the host-side port mapping in `docker-compose.yml`.



\*\*Gateway requests fail\*\*



Check that all four containers are running and inspect their logs.



\*\*Rebuild the application\*\*



```powershell

docker compose up --build -d

```



\*\*Stop and remove the containers\*\*



```powershell

docker compose down

```



\## 10. Screenshots



Add screenshots to the `screenshots/` directory showing:



1\. All four Docker containers running.

2\. Successful health checks.

3\. Successful gateway responses.

4\. Successful order creation.



\## 11. Validation



The four microservices were started using Docker Compose. Health endpoints, gateway API requests, and order creation were tested locally.



\## 12. Source Repository



Original repository: https://github.com/mohanDevOps-arch/Microservices-Task



Submission repository: Replace this line with your own GitHub fork URL.




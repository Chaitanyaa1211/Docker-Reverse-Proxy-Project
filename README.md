# Docker Reverse Proxy Project

This project demonstrates a simple **DevOps architecture** using Docker and Nginx reverse proxy.

## Architecture

User → Nginx Reverse Proxy → Backend Containers

```
localhost/app1 → App1 container
localhost/app2 → App2 container
```

## Technologies Used

- Docker
- Docker Compose
- Nginx

## Project Structure

```
docker-reverse-proxy
│
├── docker-compose.yml
├── nginx
│   └── default.conf
├── app1
│   └── index.html
└── app2
    └── index.html
```

## Setup

Clone repository

```
git clone <repo>
cd docker-reverse-proxy
```

Start containers

```
docker compose up -d
```

## Access Application

App1

```
http://localhost:8080/app1
```

App2

```
http://localhost:8080/app2
```

## DevOps Concepts

- Reverse Proxy
- Container Networking
- Docker Compose
- Volume Mounting
- Multi-Container Architecture

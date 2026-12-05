# Benjamín Hidalgo

**Software Engineering student at Duoc UC · IT Support · Santiago, Chile**

I'm a Software Engineering student focused on backend development and moving toward cloud and DevOps. What interests me most is infrastructure and automation: how systems are built, deployed and kept running.

Right now I work in IT Support at Duoc UC, covering 30+ classrooms and 300+ machines: disk imaging, domain joins, networking, automation scripts and deploying applications on campus servers. I'm also building a visitor-management app for the campus together with the IT team, with the work tracked in Linear.

## Tech

**Languages**\
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)

**Backend**\
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)

**Data and messaging**\
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_SQL-C74634?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=eclipsemosquitto&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**Infrastructure**\
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)

## Featured projects

### [Canopy](https://github.com/benjipro1/canopy)
Self-hosted logbook and monitoring platform for indoor growing. It records watering (EC, runoff, pH), notes with photos and plant stages. Sensor nodes publish temperature, humidity and light over MQTT, the backend computes VPD, and alerts go out through a Telegram bot.

- **Backend:** FastAPI, SQLAlchemy and Alembic on PostgreSQL with TimescaleDB, tested with pytest
- **Frontend:** React, Vite and TypeScript
- **Firmware:** PlatformIO for ESP32 and Arduino Uno R4 WiFi, plus a Python simulator to test without hardware
- **Deployment:** Docker Compose (database, Mosquitto broker, API and a Caddy-served web app), accessed through Tailscale

The app and alerts are complete. The physical sensor node is in progress.

### [InnovaTech Chile: DevOps on AWS](https://github.com/benjipro1/back-ventas)
Academic team project: moving a sales and shipping system (two Spring Boot APIs and a React dashboard) from EC2 instances to Amazon ECS Fargate. Repositories: [back-ventas](https://github.com/benjipro1/back-ventas) · [back-despachos](https://github.com/benjipro1/back-despachos) · [front-despachos](https://github.com/benjipro1/front-despachos)

- **CI/CD:** on every push to the deploy branch, GitHub Actions runs the backend unit tests, builds each image, pushes it to Amazon ECR and deploys a new task definition to ECS
- **Platform:** ECS Fargate behind an Application Load Balancer with path-based routing, CPU-based autoscaling (1 to 3 tasks) and Amazon RDS for MySQL
- **Security and operations:** ECR vulnerability scanning, database credentials in AWS Secrets Manager, a non-root frontend container, CloudWatch logs and Actuator health checks

### [tailscale-client](https://github.com/benjipro1/tailscale-client)
Fork of [uwu/tailscale-client](https://github.com/uwu/tailscale-client), a WinUI 3 Tailscale client for Windows. I added device search (by name, MagicDNS name, IP or OS) and a light, dark or system theme setting, made a few fixes, and adapted the GitHub Actions pipeline so the fork publishes its own releases with automatic updates.

### Homelab
An Ubuntu Server machine running Docker, UFW and a Tailscale network with tag-based ACLs: players can only reach the game server port, while admins also get SSH. It hosts a modded Minecraft server and is where I practice Linux administration, networking and troubleshooting.

## Learning and goals

- **Path:** backend → cloud and DevOps → DevSecOps
- **Now:** CI/CD, Linux server administration and new tools along the way
- **Certifications and courses:** Cisco Networking Academy, Introduction to Python · Anthropic Academy, Claude 101 and Claude Code 101 (more in progress)
- Open to internship opportunities

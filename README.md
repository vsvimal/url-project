# 🔗 URL Shortener — Full-Stack Link Management System

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=750&lines=Full+Stack+URL+Shortener;React+%7C+Spring+Boot+%7C+PostgreSQL;Redis+Caching+%7C+Base62+Encoding;Fast+URL+Redirection;Link+Shortening+%26+Analytics" alt="Typing SVG"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

<p align="center">
  <a href="https://url-project-mu.vercel.app/">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Visit_Website-success?style=for-the-badge"/>
  </a>
  <a href="https://github.com/vsvimal/url-project">
    <img src="https://img.shields.io/badge/Source_Code-GitHub-black?style=for-the-badge&logo=github"/>
  </a>
</p>

---

## 📌 Project Overview

**URL Shortener** is a full-stack web application developed
using React, Spring Boot, PostgreSQL, and Redis to convert
long URLs into compact, shareable short links.

The application uses Base62 encoding for short-code generation,
Redis caching for faster URL retrieval, and PostgreSQL for
persistent URL storage.

It demonstrates practical implementation of full-stack
development, database management, caching strategies,
REST API design, and backend performance optimization.

### 🌐 Live Application

🔗 https://url-project-mu.vercel.app/

---

## 🎯 Problem Statement

Long URLs are difficult to share, remember, and manage.
Traditional URL-shortening systems that query databases
for every redirect can also introduce unnecessary latency
and database load.

This project addresses these challenges through:

- Compact and unique short URLs.
- Automated URL redirection.
- Redis-based caching.
- Persistent URL mapping storage.
- Click tracking and link analytics.
- A user-friendly web interface.

---

## 📊 Project Highlights

![Encoding](https://img.shields.io/badge/Encoding-Base62-blue?style=flat-square)
![Cache](https://img.shields.io/badge/Cache-Redis-red?style=flat-square)
![Redirect](https://img.shields.io/badge/Redirect-HTTP_302-orange?style=flat-square)
![Deployment](https://img.shields.io/badge/Frontend-Vercel-black?style=flat-square)

| Feature | Implementation |
|---------|----------------|
| Short Code Generation | Base62 Encoding |
| URL Redirection | HTTP 302 |
| Caching Strategy | Cache-Aside Pattern |
| Persistent Storage | PostgreSQL |
| In-Memory Cache | Redis |
| Frontend | React + Vite |
| Backend | Spring Boot |
| Deployment | Vercel / Docker-based backend |

---

## ✨ Key Features

### 🔗 URL Shortening

- Converts long URLs into compact short links.
- Generates short codes using Base62 encoding.
- Stores URL mappings persistently in PostgreSQL.

### ⚡ High-Performance Redirection

- Retrieves frequently accessed URLs from Redis.
- Reduces unnecessary PostgreSQL queries.
- Redirects users to their original destination.
- Implements the Cache-Aside caching strategy.

### 📊 Click Tracking & Analytics

- Tracks visits to shortened URLs.
- Provides insights into URL usage.
- Uses Redis counters to support click tracking.

### 🗄️ Persistent Data Storage

- Stores URL mappings using PostgreSQL.
- Integrates database operations through Spring Data JPA.
- Maintains persistent URL records across application restarts.

### 🎨 User-Friendly Interface

- React-based frontend.
- Simple URL submission workflow.
- Display of generated short links.
- REST API integration with the backend.

### 🚀 Deployment Support

- Publicly hosted frontend using Vercel.
- Docker-based backend deployment configuration.
- Environment-based database and Redis configuration.
- Separate frontend and backend architecture.

---

## 💻 Tech Stack

### 👨‍💻 Programming Languages

![Languages](https://skillicons.dev/icons?i=java,js,html,css)

### 🎨 Frontend

![Frontend](https://skillicons.dev/icons?i=react,vite)

### ⚙️ Backend

![Backend](https://skillicons.dev/icons?i=spring,hibernate,maven)

### 🗄️ Database & Caching

![Database](https://skillicons.dev/icons?i=postgres,redis)

### 🚀 Deployment & Development Tools

![Tools](https://skillicons.dev/icons?i=docker,vercel,git,github,idea,vscode,postman)

| Technology | Purpose |
|------------|---------|
| Java | Backend application development |
| Spring Boot | REST API development |
| Spring Data JPA | Database persistence |
| React | Frontend user interface |
| Vite | Frontend development and build tool |
| PostgreSQL | Persistent URL storage |
| Redis | URL caching and counters |
| Base62 | Short-code generation |
| Maven | Backend dependency management |
| Docker | Backend containerization |
| Vercel | Frontend deployment |

---

## 🏗️ Conceptual System Architecture

<img width="2020" height="1290" alt="URL 1" src="https://github.com/user-attachments/assets/64296245-eec8-4a1b-886e-ced2ac96b56f" />


---

## 🔄 URL Shortening Workflow

<img width="2120" height="1206" alt="URL 2" src="https://github.com/user-attachments/assets/deb92fcb-bb44-43e9-81ce-e7b4d9d15e24" />


---

## 🧠 Base62 Encoding Algorithm

Base62 encoding uses 62 alphanumeric characters
to represent numeric identifiers compactly.


### How It Works

1. A unique numeric identifier is generated.
2. The identifier is converted into Base62.
3. The resulting string becomes the URL short code.
4. The short code is associated with the original URL.
5. The mapping is stored in PostgreSQL.

<img width="904" height="2016" alt="URL 3" src="https://github.com/user-attachments/assets/dbb9378b-a281-4e7f-843c-f18a11198e72" />


### Example

| Property | Illustrative Value |
|----------|--------------------|
| Original URL | https://example.com/products/category/item |
| Short Code | aB3xY9 |
| Short URL | https://your-domain.com/aB3xY9 |
| Encoding | Base62 |

### Theoretical Code Space

For a six-character Base62 code:

```text
62^6 = 56,800,235,584 possible combinations
```

This represents the theoretical code space when all
62 characters are permitted in every position.

Actual available codes depend on the implementation,
identifier range, and encoding rules.

---

## ⚡ Redis Cache-Aside Workflow

<img width="954" height="1160" alt="URL 4" src="https://github.com/user-attachments/assets/a9e71033-d9bd-42a7-b8a2-4a6a51d37f91" />


### Why Redis?

Redis stores frequently accessed URL mappings in memory,
reducing repeated database lookups.

| Without Redis | With Redis |
|---------------|------------|
| Repeated database lookups | Cached URL retrieval |
| Higher database workload | Reduced database queries |
| Disk-backed persistence queries | In-memory cache access |
| Greater dependency on database latency | Faster access on cache hits |

---


## 📡 API Functionalities

| Operation | Description |
|-----------|-------------|
| Shorten URL | Generate a short link for a long URL |
| Redirect URL | Resolve a short code and redirect the user |
| Link Analytics | Retrieve URL visit statistics |

### HTTP Response Handling

| HTTP Status | Purpose |
|-------------|---------|
| 200 / 201 | Successful URL creation or retrieval |
| 302 | Temporary URL redirection |
| 400 | Invalid request |
| 404 | Short URL not found |

Exact endpoint paths and response codes should follow
the controller implementation.

---

## 📂 Repository Structure

```text
url-project/
├── backend/
│   ├── src/
│   ├── .env.example
│   ├── pom.xml
│   └── mvnw
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── .gitignore
└── README.md
```

The application maintains separate frontend and backend
directories to support independent development and deployment.

---

## 🚀 Getting Started

### 📋 Prerequisites

- Java JDK compatible with the backend
- Node.js and npm
- PostgreSQL
- Redis
- Git
- Maven or Maven Wrapper

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/vsvimal/url-project.git
cd url-project
```

### 2️⃣ Configure Backend Environment

```bash
cd backend
cp .env.example .env
```

Update the environment variables using your
PostgreSQL and Redis connection details.

```env
DB_URL=jdbc:postgresql://localhost:5432/your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
REDIS_URL=redis://localhost:6379
```

Never commit actual credentials to version control.

### 3️⃣ Start PostgreSQL and Redis

Ensure PostgreSQL is running and the configured
database exists.

Start Redis:

```bash
redis-server
```

Verify Redis connectivity:

```bash
redis-cli ping
```

Expected response:

```text
PONG
```

### 4️⃣ Run Spring Boot Backend

From the backend directory:

```bash
./mvnw spring-boot:run
```

The local frontend proxy targets:

```text
http://localhost:8080
```

### 5️⃣ Run React Frontend

Open another terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open the URL displayed by Vite in the terminal.

The development server proxies API requests to
the Spring Boot backend.

---

## ☁️ Deployment

### Deployment Architecture

<img width="1088" height="1872" alt="URL 5" src="https://github.com/user-attachments/assets/a7d6ab63-da9f-4e32-96aa-0fbe8df6eaa4" />


### Backend Deployment — Render

The repository supports Docker-based backend
deployment on Render.

| Configuration | Value |
|---------------|-------|
| Root Directory | backend |
| Runtime | Docker |
| DB_URL | PostgreSQL JDBC URL |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |
| REDIS_URL | Redis connection URL |
| FRONTEND_URL | Deployed frontend origin |

### Frontend Deployment — Vercel

| Configuration | Value |
|---------------|-------|
| Root Directory | frontend |
| Framework | Vite |
| Build Command | npm run build |
| Output Directory | dist |
| VITE_BACKEND_URL | Hosted backend origin |

The frontend can also be deployed as a Render static site.

---

## 🧪 Application Testing

### Functional Testing

- [ ] Submit a valid long URL.
- [ ] Generate and display a short URL.
- [ ] Open the shortened URL.
- [ ] Verify redirection to the original website.
- [ ] Submit invalid URL input.
- [ ] Access a nonexistent short code.
- [ ] Verify persistent URL storage.

### Cache Testing

- [ ] Verify Redis connectivity.
- [ ] Request a URL that is not cached.
- [ ] Verify PostgreSQL lookup on cache miss.
- [ ] Verify Redis population.
- [ ] Request the same URL again.
- [ ] Verify Redis retrieval on cache hit.
- [ ] Compare cached and uncached redirect latency.

### Analytics Testing

- [ ] Access a shortened URL multiple times.
- [ ] Verify click-counter increments.
- [ ] Verify analytics retrieval.
- [ ] Verify scheduled counter synchronization.

---

## 📈 Performance Optimization

The application uses several backend optimization
techniques:

| Technique | Benefit |
|-----------|---------|
| Redis Caching | Reduces repeated database lookups |
| Base62 Encoding | Compact short-code generation |
| Cache-Aside Pattern | Efficient retrieval of frequently used URLs |
| Redis Counters | Efficient click-count updates |
| Scheduled Synchronization | Reduces synchronous database writes |
| Docker Deployment | Repeatable application environment |

Redirect performance can be evaluated by comparing
cache-hit latency against direct PostgreSQL lookup latency.

---

## 🧠 Engineering Concepts

This project demonstrates practical knowledge of:

- Full-Stack Application Development
- RESTful API Design
- Object-Oriented Programming
- Base62 Encoding
- Relational Database Management
- Redis Caching
- Cache-Aside Design Pattern
- HTTP Redirection
- Data Persistence
- Backend Performance Optimization
- System Design Fundamentals
- Containerized Deployment

---

## 🌍 Real-World Use Cases

URL shortening systems are commonly used in:

- 📱 Social media link sharing.
- 📢 Digital marketing campaigns.
- 📊 Link engagement analytics.
- 📧 Email and notification services.
- 🛒 E-commerce product sharing.
- 🔗 Branded link management.

---

## 🔮 Future Enhancements

- [ ] Custom URL aliases.
- [ ] URL expiration and automatic cleanup.
- [ ] QR code generation.
- [ ] User authentication and personalized dashboards.
- [ ] Advanced geographic and device analytics.
- [ ] API rate limiting.
- [ ] Malicious URL detection.
- [ ] Swagger / OpenAPI documentation.
- [ ] Automated unit and integration testing.
- [ ] Prometheus and Grafana monitoring.
- [ ] CI/CD using GitHub Actions.
- [ ] Distributed caching and horizontal scaling.

---

## 👨‍💻 Developer

### V S Vimal

**Java Backend Developer | Software Engineer**

Passionate about building scalable, secure, and
performance-oriented backend applications.

<p align="left">
  <a href="https://github.com/vsvimal">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/vsvimal/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://personal-portfolia.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
  </a>
  <a href="mailto:vsvimal999@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  ⭐ If you find this project useful, consider starring the repository!
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/vsvimal/url-project?style=social"/>
  <img src="https://img.shields.io/github/forks/vsvimal/url-project?style=social"/>
</p>

<h3 align="center">🔗 Shorten Links. Reduce Latency. Build Better. 🚀</h3>

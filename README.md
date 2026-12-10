<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0369a1,100:06b6d4&height=210&section=header&text=IoT%20Backend%20Service&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Spring%20Boot%20%26%20Java%20Connected%20Device%20Telemetry%20%26%20Control%20API&descAlignY=63&descSize=17" width="100%" />

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2500&pause=1000&color=06B6D4&center=true&vCenter=true&width=720&height=42&lines=Java+%2B+Spring+Boot+IoT+Core+%E2%80%A2+Device+Telemetry+Ingestion;Containerized+with+Docker+Compose+%E2%80%A2+GitHub+Actions+CI%2FCD" alt="Typing SVG" />
</a>

<br/><br/>

<p>
  <img src="https://img.shields.io/badge/LANGUAGE-JAVA_(TEMURIN)-ea580c?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/FRAMEWORK-SPRING_BOOT-10b981?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/BUILD-MAVEN_WRAPPER-0ea5e9?style=for-the-badge&labelColor=0d1117" />
  <img src="https://img.shields.io/badge/DEPLOY-DOCKER_%2B_CI%2FCD-06b6d4?style=for-the-badge&labelColor=0d1117" />
</p>

<br/>

<img src="https://skillicons.dev/icons?i=java,spring,maven,docker,githubactions,linux&theme=dark" />

</div>

<br/>

---

## 🧠 Overview

**IoT Backend Service** is a containerized **Java & Spring Boot** backend platform engineered to manage connected IoT devices, ingest sensor telemetry, and expose low-latency control APIs. Packaged with a multi-stage **Eclipse Temurin** `Dockerfile`, **Docker Compose** orchestration, and automated **GitHub Actions** CI/CD workflows, it delivers reliable, reproducible edge-to-cloud device communication.

---

## 🏗️ System Architecture & CI/CD Pipeline

```text
  ┌───────────────────────────┐
  │   Edge IoT Sensors/Nodes  │   [ Telemetry & Device State ]
  │   Hardware / Gateways     │   Sensor Readings & Heartbeats
  └─────────────┬─────────────┘
                │  REST / Device Telemetry Payloads
                ▼
  ┌───────────────────────────┐
  │    IoT Backend Service    │   [ Java • Spring Boot • Maven ]
  │   src/ • REST Controllers │   Validation, Persistence & Routing
  └─────────────┬─────────────┘
                │  Containerized Runtime & Automation
                ▼
  ┌───────────────────────────┐
  │   Docker & GitHub Actions │   [ Eclipse Temurin Image ]
  │   docker-compose.yml      │   Automated Build, Test & Deploy
  └───────────────────────────┘
```

---

## ✨ Key Capabilities

| Feature | Description |
| :--- | :--- |
| **📡 Device Telemetry & Control API** | Structured Spring Boot REST architecture (`src/`) built for high-frequency sensor data ingestion and command dispatch. |
| **🐳 Production Docker Runtime** | Multi-stage `Dockerfile` powered by **Eclipse Temurin** alongside `docker-compose.yml` for one-command stack startup. |
| **⚙️ Automated CI/CD Workflows** | Pre-configured `.github/workflows` pipelines validating builds and container images on every push. |
| **📦 Zero-Setup Maven Wrapper** | Includes `mvnw` and `mvnw.cmd` so builds run consistently across Linux, macOS, and Windows without global Maven installs. |

---

## 📁 Repository Structure

```text
iot-backend/
├── .github/workflows/    # GitHub Actions CI/CD automation pipelines
├── .mvn/wrapper/         # Embedded Maven wrapper binaries & properties
├── src/                  # Spring Boot application source code & tests
├── Dockerfile            # Eclipse Temurin container build definition
├── docker-compose.yml    # Multi-container orchestration config
├── pom.xml               # Maven dependencies & build lifecycle
├── mvnw / mvnw.cmd       # Cross-platform Maven wrapper scripts
└── .gitignore            # Target build & IDE exclusions
```

---

## 🚀 Quick Start

### Option 1: Docker Compose (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/shamodhas/iot-backend.git
cd iot-backend

# 2. Build and launch the containerized stack
docker compose up --build -d
```

### Option 2: Run with Maven Wrapper

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
.\mvnw.cmd spring-boot:run
```

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0369a1,100:06b6d4&height=90&section=footer" width="100%" />
  <sub>Architected &amp; built by <a href="https://shamodha.com"><b>Shamodha Sahan</b></a></sub>
</div>

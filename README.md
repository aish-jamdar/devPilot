# 🚀 DevPilot

### An AI-Powered Developer Assistant

DevPilot is a full-stack AI-powered developer assistant designed to provide an interactive and intelligent chat experience for developers. The application combines a modern frontend with a robust backend and AI capabilities to create a seamless developer-focused assistant.

The project integrates **Next.js**, **Spring Boot**, **Spring AI**, **OpenAI**, **PostgreSQL**, and **pgvector** to build a scalable application capable of handling AI-powered interactions.

> 🚧 **Project Status: In Progress**
>
> This project is actively being developed and improved.

---

## ✨ Features

* 🤖 AI-powered conversational assistant
* 💬 Interactive chat interface
* ⚡ Real-time response streaming
* 🔐 Authentication and security integration
* 🧠 AI integration using Spring AI and OpenAI
* 🗄️ PostgreSQL database integration
* 🔎 Vector storage using pgvector
* 🎨 Modern and responsive user interface
* 🐳 Docker-based database setup

---

## 🛠️ Tech Stack

### Frontend

* Next.js
* React
* TypeScript
* Tailwind CSS
* shadcn/ui
* React Query

### Backend

* Java 21
* Spring Boot
* Spring Security
* Spring Data JPA
* Spring AI
* OpenAI Integration

### Database & Infrastructure

* PostgreSQL
* pgvector
* Docker
* Docker Compose

---

## 📂 Project Structure

```text
devPilot/
│
├── client/                 # Next.js frontend
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   └── public/
│
├── backend/                # Spring Boot backend
│   ├── src/
│   └── pom.xml
│
├── docker/
│   └── postgres/           # PostgreSQL Docker configuration
│
└── docker-compose.yml
```

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

* Node.js
* Java 21
* Maven
* Docker and Docker Compose
* PostgreSQL

### 1. Clone the repository

```bash
git clone https://github.com/aish-jamdar/devPilot.git
cd devPilot
```

### 2. Start the database

```bash
docker compose up -d
```

### 3. Run the backend

Navigate to the backend directory:

```bash
cd backend
```

Run the Spring Boot application:

```bash
./mvnw spring-boot:run
```

For Windows:

```bash
mvnw.cmd spring-boot:run
```

### 4. Run the frontend

Open another terminal and navigate to the client directory:

```bash
cd client
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:3000
```

---

## 🔮 Future Improvements

* Conversation history and chat management
* Improved AI context handling
* Developer-specific tools and workflows
* Code analysis and assistance
* Enhanced authentication and user management
* Deployment and cloud hosting
* Improved UI/UX and responsiveness

---

## 👩‍💻 Author

**Aishwarya Jamdar**

* GitHub: https://github.com/aish-jamdar
* LinkedIn: [Aishwarya Jamdar](https://www.linkedin.com/in/aishwarya-jamdar/)

---

## ⭐ Show Your Support

If you find this project interesting, consider giving it a ⭐!

# 🌊 Dam Break Inundation Modelling

### A Web-Based Platform for Dam Break Flood Inundation Modelling

**Repository Name:** `damflood`

## 📌 Project Overview

Dam failure can result in sudden flooding in downstream areas, potentially affecting human settlements, infrastructure, agriculture, and the environment.

**Dam Break Inundation Modelling** is a web-based project focused on the concept of dam-break flood inundation modelling. It aims to provide a digital platform that can be extended to support flood scenario exploration, geographical visualization, and flood-impact assessment.

The application is built using a modern full-stack web architecture with React, TypeScript, Node.js, and Express.

## 🎯 Project Objectives

- Develop a web-based platform for dam-break inundation modelling.
- Establish a foundation for presenting flood-related information.
- Support future integration of simulation data and geographical visualization.
- Provide an extensible architecture for further development.
- Explore technology-driven approaches to flood-risk awareness and assessment.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend development |
| TypeScript | Type-safe development |
| Vite | Development and build tooling |
| Tailwind CSS | UI styling |
| Node.js | Runtime environment |
| Express.js | Backend server |
| tRPC | Type-safe API communication |
| Drizzle ORM | Database interaction |
| MySQL | Database support |
| Recharts | Data visualization components |
| AWS S3 SDK | Object storage integration |

## 🏗️ Application Architecture

```text
             User
              |
              v
       React Frontend
        (TypeScript)
              |
              v
         tRPC Client
              |
              v
       Express Backend
              |
              v
        tRPC Router
              |
       +------+------+
       |             |
       v             v
   Database       Storage
    MySQL          AWS S3
```

*The diagram represents the application technology architecture, not a completed flood-modelling pipeline.*

## 📂 Project Structure

```text
damflood/
│
├── client/
│   └── src/
│       ├── components/
│       ├── contexts/
│       ├── data/
│       ├── hooks/
│       ├── lib/
│       ├── pages/
│       ├── App.tsx
│       └── main.tsx
│
├── server/
│   ├── _core/
│   └── routers.ts
│
├── shared/
├── package.json
├── pnpm-lock.yaml
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- pnpm 10.18.0
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/nisha29-ai/damflood.git
```

### 2. Navigate to the Project Directory

```bash
cd damflood
```

### 3. Install Dependencies

```bash
pnpm install
```

### 4. Start the Development Server

```bash
pnpm dev
```

## 🚀 Build and Deployment

### Build the Application

```bash
pnpm build
```

### Run the Production Server

```bash
pnpm start
```

The application is deployed as a web service using Render.

## 🧪 Available Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start development server |
| `pnpm build` | Build frontend and backend |
| `pnpm start` | Start production server |
| `pnpm check` | Run TypeScript checks |
| `pnpm test` | Run tests |
| `pnpm db:migrate` | Run database migrations |
| `pnpm db:push` | Generate and apply database changes |

## 🔭 Future Scope

- Integration of dam-break simulation models.
- Geographic flood-inundation visualization.
- Integration of elevation and terrain datasets.
- Flood-depth estimation and affected-area analysis.
- Downstream flood-impact assessment.
- Interactive flood scenario exploration.

## 🌐 Live Demo

Explore the deployed application:

**Live Website:** https://damflood-ai-ai.onrender.com

## 💻 GitHub Repository

**Repository Name:** `damflood`

**Source Code:** https://github.com/nisha29-ai/damflood

## 📄 License

This project is licensed under the MIT License.

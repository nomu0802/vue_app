# Vue.js Docker Development Environment

A modern Vue.js development environment using Docker.

## Tech Stack

- **Vue 3** - Progressive JavaScript Framework
- **Vite** - Next Generation Frontend Tooling
- **Node.js 20** (Alpine) - JavaScript Runtime
- **Docker & Docker Compose** - Containerization

## Getting Started

### Prerequisites

- Docker
- Docker Compose

### Running the Application

1. **Start the Docker container**
```bash
docker-compose up -d
```

2. **Access the application**

Open your browser and navigate to [http://localhost:5173](http://localhost:5173)

3. **Stop the container**
```bash
docker-compose down
```

## Development

### Install dependencies
```bash
docker-compose exec vue-app npm install
```

### Build for production
```bash
docker-compose exec vue-app npm run build
```

### View container logs
```bash
docker-compose logs -f vue-app
```

## Features

- Hot Module Replacement (HMR)
- Volume mounting for live code updates
- Optimized Docker setup with multi-stage awareness
- Development-ready configuration

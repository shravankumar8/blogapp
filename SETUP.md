# Setup Guide

## Prerequisites
- Node.js (v14+)
- MongoDB
- Docker & Docker Compose (optional)

## Getting Started

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd blog-app
```

### 2. Environment Configuration

Copy the example environment file:
```bash
cp .env.example .env
```

Update the `.env` file with your configuration:
- `MONGODB_URI`: Your MongoDB connection string
- `AI_AGENT_URL`: Your AI agent endpoint (use ngrok for local development)
- `AI_AGENT_TOKEN`: Your Archestra API token

### 3. Backend Setup
```bash
cd backend
npm install
npm start
```

The backend will run on `http://localhost:3000`

### 4. Frontend Setup
```bash
cd frontend
npm install
npm start
```

The frontend will run on `http://localhost:3001`

## Docker Deployment

### Development
```bash
docker-compose up
```

### Production
```bash
# Build images
docker build -f backend/Dockerfile.prod -t blog-app-backend:prod ./backend
docker build -f frontend/Dockerfile.prod -t blog-app-frontend:prod ./frontend

# Run containers
docker-compose -f docker-compose.prod.yml up
```

## Kubernetes Deployment

Apply the Kubernetes manifests:
```bash
kubectl apply -f k8s/
```

## GitHub Actions - AI PR Review

### Setup
1. Go to repository Settings → Secrets and variables → Actions
2. Add these secrets:
   - `AI_AGENT_URL`: Your AI agent endpoint
   - `AI_AGENT_TOKEN`: Your Archestra token

### For Local Testing with ngrok
```bash
# Expose your local agent
ngrok http 9000

# Update the GitHub secret with the ngrok URL
# Example: https://abc123.ngrok.io/v1/a2a/7cecc802-82ee-4153-86fd-c31f4e81c182
```

### How It Works
When you create a PR, the GitHub Action will:
1. Collect PR details and code changes
2. Send them to your AI agent for review
3. Post a comment on the PR confirming review initiation
4. The AI agent analyzes and provides feedback

## Monitoring

The backend exposes Prometheus metrics at `/metrics` endpoint for monitoring.

## Testing

### Backend Tests
```bash
cd backend
npm test
```

### Frontend Tests
```bash
cd frontend
npm test
```

## Project Structure
```
blog-app/
├── backend/          # Express.js API
├── frontend/         # React application
├── k8s/             # Kubernetes manifests
├── .github/         # GitHub Actions workflows
└── docker-compose.yml
```

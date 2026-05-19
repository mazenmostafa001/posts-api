# Posts API

A scalable REST API built with Node.js, deployed on Kubernetes (K3s) on AWS EC2.

## Architecture
- **Backend:** Node.js + Express
- **Database:** MongoDB Replica Set (3 nodes) via StatefulSet
- **Orchestration:** Kubernetes (K3s)
- **Cloud:** AWS EC2 (t3.large)
- **Auto-scaling:** HPA (min 1, max 5 pods, 70% CPU threshold)

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /posts | Get all posts |
| POST | /posts | Create a post |
| PUT | /posts/:id | Update a post |
| DELETE | /posts/:id | Delete a post |
| GET | /health | Health check |

## Setup Steps
1. Launch EC2 instance (t3.large, Ubuntu 22.04)
2. Install K3s: `curl -sfL https://get.k3s.io | sh -`
3. Install Docker: `curl -fsSL https://get.docker.com | sh`
4. Apply Kubernetes manifests: `sudo kubectl apply -f k8s/`
5. Initialize MongoDB Replica Set:
\`\`\`
kubectl exec -it mongo-0 -- mongosh --eval "
rs.initiate({
  _id: 'rs0',
  members: [
    { _id: 0, host: 'mongo-0.mongo:27017' },
    { _id: 1, host: 'mongo-1.mongo:27017' },
    { _id: 2, host: 'mongo-2.mongo:27017' }
  ]
})"
\`\`\`

## Validation
- API accessible via Ingress on port 32205
- Auto-scaling triggered at 70% CPU
- Pod deletion: system recovers automatically
- MongoDB pod deletion: no data loss

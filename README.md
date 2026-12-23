# node-express-rest-starter

Clean Node.js + Express REST API boilerplate with JWT auth middleware, security headers, health checks, and structured error handling.

## Features
- **Security Headers:** Configured with `helmet` and `cors`, plus JSON body size limits (`1mb`).
- **JWT Auth Middleware:** `requireAuth` validates `Authorization: Bearer <token>` headers via `jsonwebtoken`.
- **Health Check:** `GET /api/health` reports service status, uptime, and ISO timestamp.
- **Protected Route:** `GET /api/profile` demonstrates authenticated user payload responses.
- **Error Handler:** Centralized Express error middleware returning structured JSON responses.

## Quick Setup
```bash
npm init -y
npm install express cors helmet jsonwebtoken
node src/server.js
```

## Environment Variables
| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `4000` | HTTP server port |
| `JWT_SECRET` | `replace-with-strong-secret` | Secret key used to verify JWT bearer tokens |

## Endpoints
- `GET /api/health` — Public health check endpoint
- `GET /api/profile` — Protected endpoint requiring `Authorization: Bearer <token>`

## Usage Example
```bash
curl http://localhost:4000/api/health
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" http://localhost:4000/api/profile
```

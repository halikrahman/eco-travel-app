# Eco-Travel — Safety & Air Quality Advisor

Lightweight web app that provides travel safety, air quality (AQI) and basic weather info per country. This repo contains a static frontend and an Express + MongoDB backend.

Project structure
- [frontend/index.html](frontend/index.html)
- [frontend/app.js](frontend/app.js)
- [frontend/style.css](frontend/style.css)
- [backend/server.js](backend/server.js)
- [backend/model.js](backend/model.js)
- [backend/.env](backend/.env)
- [backend/package.json](backend/package.json)
- [package.json](package.json)
- [.gitignore](.gitignore)

Requirements
- Node.js (16+ recommended)
- MongoDB connection string (set in [backend/.env](backend/.env))
- Optional: Live Server or static file server to serve `frontend/index.html` (CORS origins are configured for http://localhost:5500)


Quick start — backend
1. Open terminal and install deps:
   ```sh
   cd backend
   npm install

# QuickNotes - Deployment Guide

## 1. Deployment Overview

The planned deployment architecture is:

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas
- Source control: GitHub
- CI/CD: GitHub Actions

## 2. Environment Variables

The backend will use environment variables for configuration.

Planned variables:

- PORT
- MONGODB_URI
- JWT_SECRET
- NODE_ENV
- FRONTEND_URL

Actual values must be configured in the deployment platform.
Never commit passwords, tokens, database credentials or production secrets
to GitHub.

## 3. Frontend Deployment

The React frontend will be built using:

npm run build

The generated production files will be available in the frontend/dist folder.

Vercel will be configured to build and deploy the frontend from GitHub.

## 4. Backend Deployment

The backend will be deployed to Render.

The production start command will be configured after the Express server
is implemented.

## 5. Database Deployment

MongoDB Atlas will host the production database.

The backend will connect using the MONGODB_URI environment variable.

## 6. CI/CD

GitHub Actions will be configured to:

1. Install project dependencies.
2. Run frontend lint checks.
3. Build the frontend.
4. Run automated tests.
5. Validate backend code and tests.

## 7. Deployment Status

Deployment is planned for a later project phase.
No production environment has been configured yet.

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.



@'
# TaskFlow – Project & Task Management System

TaskFlow is a beginner-friendly full-stack web application for managing projects and tasks.

## Technology Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Vite

### Backend
- Node.js
- Express.js
- RESTful APIs

### Database
- MongoDB
- Mongoose

### Testing
- Jasmine
- Karma

### DevOps
- Git
- GitHub
- GitHub Actions
- CI/CD

## Project Features

- User registration and login
- Project management
- Task management
- Task status tracking
- Dashboard
- Search and filtering

## Project Structure

- frontend: React application
- backend: Node.js API
- docs: Project documentation

## Development

Frontend:

```bash
cd frontend
npm install
npm run dev



---

# 9. Create the GitHub repository

Now we will connect your local project to GitHub.

<AsyncImage query="GitHub create new repository page repository name visibility initialize README interface" aspectRatio="16:9" width="100%"/>

**Step 1:** Open <Link url="https://github.com/" title="GitHub"/> and sign in.

**Step 2:** Click the `+` icon and select **New repository**.

**Step 3:** Enter the following:

| Setting | Value |
|---|---|
| Repository name | `taskflow` |
| Description | Mini Project and Task Management System using React and Node.js |
| Visibility | Public (recommended for portfolio) |
| Add README | Leave unchecked |
| Add .gitignore | Leave unchecked |
| License | Optional |

We have already created README and `.gitignore` locally, so do not generate duplicate files.

**Step 4:** Click Create repository.

Keep the new repository page open.

## 10. Push your local project to GitHub

Return to PowerShell.

Confirm that you are in the project root:

```powershell
cd C:\Project\taskflow
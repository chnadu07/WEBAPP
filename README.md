# Team Task Manager Pro

Enterprise-grade Team Task Manager built with a modern web stack.

## Tech Stack
- **Frontend**: Next.js 15 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Zustand, NextAuth v5
- **Backend**: Node.js, Express, TypeScript, Socket.io
- **Database**: PostgreSQL, Prisma
- **Monorepo**: npm workspaces
- **Deployment**: Railway (Docker)

## Project Structure
```
teamtask-pro/
├── apps/
│   ├── frontend/   # Next.js 15 application
│   └── backend/    # Express + Socket.io API
├── packages/
│   ├── db/         # Prisma schema and generated client
│   └── ui/         # Shared UI components (shadcn)
├── docker-compose.yml # Local development
└── railway.json       # Railway deployment config
```

## Getting Started Locally

### Prerequisites
- Node.js (v18+)
- PostgreSQL (or use Docker)

### Installation
1. Clone the repository
2. Run `npm install` at the root to install all workspace dependencies.
3. Configure Environment Variables:
   - Create `.env` in `apps/backend/` and `apps/frontend/`.
   - Ensure `DATABASE_URL` is set in `packages/db/.env`.
4. Run Prisma Migrations:
   ```bash
   cd packages/db
   npx prisma db push
   npx prisma generate
   ```
5. Start development servers:
   ```bash
   npm run dev
   ```

## Deployment to Railway
1. Push this repository to GitHub.
2. In Railway, create a new project and select "Deploy from GitHub repo".
3. Add a PostgreSQL plugin to your Railway project.
4. Set the `DATABASE_URL` environment variable in Railway to point to the PostgreSQL database.
5. Railway will automatically detect the `railway.json` and build both the `frontend` and `backend` services using their respective `Dockerfiles`.

## RBAC Roles
- **ADMIN**: Create/delete projects, manage members, full CRUD.
- **MEMBER**: View assigned projects/tasks, update status, comment.
- **GUEST**: Read-only public projects.

## License
MIT

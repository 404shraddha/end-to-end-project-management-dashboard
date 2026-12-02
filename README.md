# Full-Stack Project Management App

A full-stack project management application for organising workspaces, managing projects, coordinating teams, and tracking task progress. The platform provides centralised project visibility through workspace-level management and project analytics.

## Overview

The application enables users to manage multiple workspaces, organise projects, assign tasks, collaborate with team members, and monitor project performance from a unified dashboard.

It focuses on structuring project workflows, improving team coordination, and providing visibility into project execution.

## Core Features

### Workspace Management
- Create and manage multiple workspaces.
- Organise projects, tasks, and members within individual workspaces.
- Maintain separate project environments for different teams or initiatives.

### Project Management
- Create and manage projects.
- Organise project members and responsibilities.
- Monitor project progress and completion.
- Access project-level information through dedicated views.

### Task Management
- Create and assign tasks to team members.
- Set task deadlines and track due dates.
- Monitor task status and completion.
- View tasks across projects.

### Team and User Management
- Invite members to workspaces.
- Manage user roles and permissions.
- View user activity.
- Coordinate team participation across projects.

### Project Analytics
- Track project progress and completion rates.
- Monitor team size and project activity.
- View consolidated project performance metrics.

## Technology Stack

| Technology | Usage |
|---|---|
| React.js | Frontend application |
| Tailwind CSS | Styling and responsive layouts |
| Redux Toolkit | Global state management |
| Lucide React | Icon library |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| Prisma | Database ORM |

## Project Structure

```text
project-management/
├── client/
│   ├── public/
│   └── src/
│       ├── app/
│       ├── assets/
│       ├── components/
│       ├── configs/
│       ├── features/
│       └── pages/
│
├── server/
│   ├── configs/
│   ├── controllers/
│   ├── middlewares/
│   ├── prisma/
│   ├── routes/
│   └── server.js
│
└── README.md
```

## Local Development

### Prerequisites

- Node.js
- npm
- Git
- A configured database supported by the Prisma schema

### 1. Clone the Repository

```bash
git clone https://github.com/404shraddha/end-to-end-project-management-dashboard.git

cd end-to-end-project-management-dashboard
```

### 2. Configure the Backend

```bash
cd server
npm install
```

Create a `.env` file in the `server` directory and configure the required environment variables, including the database connection string.

Generate the Prisma Client:

```bash
npx prisma generate
```

Run database migrations if required by the project configuration:

```bash
npx prisma migrate deploy
```

Start the backend using the development script defined in `server/package.json`.

### 3. Configure the Frontend

Open a separate terminal:

```bash
cd client
npm install
```

Create a `.env` file in the `client` directory and configure the required frontend environment variables, including the backend API URL.

Start the frontend development server:

```bash
npm run dev
```

## Environment Configuration

The application uses separate environment files for frontend and backend configuration.

- `client/.env`: Frontend configuration and API endpoint.
- `server/.env`: Backend configuration, database credentials, and service credentials.

Refer to the application's configuration files for the exact variable names and required values.

**Security:** Environment files containing credentials or secrets must not be committed to version control.

## Deployment

The frontend and backend can be deployed independently.

Deployment configuration depends on the hosting provider, database infrastructure, environment variables, and Prisma setup.

## Future Improvements

Potential areas for further development include:

- Advanced project reporting and analytics.
- Enhanced role-based access control.
- Project milestone and dependency tracking.
- Automated notifications and reminders.
- Extended activity logs and audit trails.

## License

This project is licensed under the MIT License.

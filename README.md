# Warehouse Wizard — Role-Based Warehouse Management System

A full-stack warehouse management application designed to organize inventory workflows with role-based access control, stock operations, vendor requests, and audit visibility.

## Highlights

- **Role-based access control** with Admin, Manager, Worker, Auditor, and Vendor roles.
- **Inventory operations** to create, view, update, delete, and adjust stock records according to permissions.
- **User administration** for managing accounts, roles, and account status.
- **Vendor requests** with request creation and approval workflows.
- **Stock logs** to support inventory activity tracking.
- **PostgreSQL-backed sessions** for application authentication.

## Technology Stack

- React 19, TypeScript, Vite
- Node.js and Express
- PostgreSQL
- Drizzle ORM
- Passport authentication and Express sessions
- Tailwind CSS and Radix UI

## Getting Started

### Prerequisites
- Node.js 18 or later
- PostgreSQL 14 or later
- npm

### 1. Clone and install
```bash
git clone https://github.com/Vaibhav-kr-singh/warehouse-wizard.git
cd warehouse-wizard
npm install
```

### 2. Configure environment

Create a `.env` file in the project root:

```env
DATABASE_URL=postgres://username:password@localhost:5432/warehouse_wizard
SESSION_SECRET=replace-with-a-long-random-secret
PORT=5000
NODE_ENV=development
```

Use your own database credentials and a strong, unique session secret. Never commit real secrets.

### 3. Create the database and apply schema
```bash
createdb warehouse_wizard
npm run db:push
```

### 4. Start the application
```bash
npm run dev
```

See [SETUP_GUIDE.md](SETUP_GUIDE.md) for the expanded setup notes, role matrix, API routes, and troubleshooting.

## Available Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the development application |
| `npm run dev:client` | Start the Vite client |
| `npm run build` | Build the application |
| `npm start` | Start the production build |
| `npm run check` | Run TypeScript checks |
| `npm run db:push` | Push the Drizzle schema to PostgreSQL |

## Roles

| Role | Intended access |
|---|---|
| Admin | Full application administration |
| Manager | Inventory operations and request approvals |
| Worker | Inventory viewing |
| Auditor | Inventory, logs, and reporting |
| Vendor | Inventory viewing and request submission |

Access is enforced by the application's role and permission rules; review the implementation before deploying in a production environment.

## Project Notes

This repository includes a separate [setup guide](SETUP_GUIDE.md) and [development task list](TODO.md). Check those files for additional implementation and validation details.

## Author

**Vaibhav Kumar Singh**  
[GitHub Profile](https://github.com/Vaibhav-kr-singh)

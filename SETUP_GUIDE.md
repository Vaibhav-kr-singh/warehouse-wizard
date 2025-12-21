# Warehouse Wizard Setup Guide

## Project Overview

Warehouse Wizard is a full-stack inventory management system with role-based access control, real-time data management, and comprehensive reporting.

## Prerequisites

- Node.js (v18+ recommended)
- PostgreSQL (v14+ recommended)
- npm or yarn

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-repo/warehouse-wizard.git
cd warehouse-wizard
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Database Configuration
DATABASE_URL=postgres://username:password@localhost:5432/warehouse_wizard

# Session Configuration
SESSION_SECRET=your-strong-secret-key-here

# Application Configuration
PORT=5000
NODE_ENV=development
```

### 4. Set Up Database

#### Create Database

```bash
createdb warehouse_wizard
```

#### Run Migrations

```bash
npm run db:push
```

#### Seed Initial Data (Optional)

```bash
npm run seed
```

### 5. Start the Development Server

```bash
npm run dev
```

This will start both the frontend (Vite) and backend (Express) servers.

## Running in Production

### Build the Application

```bash
npm run build
```

### Start the Production Server

```bash
npm start
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run check` - Run TypeScript type checking
- `npm run db:push` - Run database migrations

## User Roles and Permissions

The system supports the following roles:

| Role | Permissions |
|------|-------------|
| Admin | Full access to all features |
| Manager | Inventory management, stock updates, requests |
| Worker | View inventory only |
| Auditor | View inventory and logs, generate reports |
| Vendor | View inventory and create requests |

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `POST /api/auth/logout` - User logout

### Users (Admin Only)
- `GET /api/users` - Get all users
- `POST /api/users` - Create user
- `PATCH /api/users/:id/role` - Update user role
- `PATCH /api/users/:id/status` - Update user status

### Inventory
- `GET /api/items` - Get all items
- `POST /api/items` - Create item
- `PATCH /api/items/:id` - Update item
- `DELETE /api/items/:id` - Delete item
- `POST /api/items/:id/stock` - Update stock

### Stock Logs
- `GET /api/logs` - Get stock logs

### Vendor Requests
- `GET /api/requests` - Get all requests
- `POST /api/requests` - Create request
- `PATCH /api/requests/:id/status` - Update request status

## Testing User Actions

### Authentication Flow

1. **Login**: Use the login page with valid credentials
2. **Role-based Redirection**: Users are redirected based on their role
3. **Session Management**: Sessions are stored in PostgreSQL

### Inventory Management

1. **View Items**: All authenticated users can view inventory
2. **Add Items**: Users with `add_item` permission can add new items
3. **Update Items**: Users with `update_item` permission can edit items
4. **Delete Items**: Users with `delete_item` permission can delete items
5. **Stock Updates**: Users with `update_stock` permission can adjust stock levels

### User Management (Admin Only)

1. **View Users**: Admins can see all users
2. **Create Users**: Admins can create new users with different roles
3. **Update Roles**: Admins can change user roles
4. **Update Status**: Admins can activate/deactivate users

### Vendor Requests

1. **Create Requests**: Vendors can create stock requests
2. **View Requests**: All users can view requests
3. **Approve Requests**: Managers/Admins can approve requests

## Troubleshooting

### Database Connection Issues

- Ensure PostgreSQL is running
- Verify database credentials in `.env`
- Check network connectivity

### Authentication Problems

- Verify session secret is set
- Check database session table exists
- Ensure cookies are enabled in browser

### API Errors

- Check browser console for detailed error messages
- Verify user permissions
- Ensure CSRF protection is working

## Deployment

### Docker Deployment (Recommended)

```dockerfile
# Dockerfile
FROM node:18

WORKDIR /app
COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

EXPOSE 5000
CMD ["npm", "start"]
```

### Environment Variables in Production

Ensure all environment variables are set in your production environment:

- `DATABASE_URL` - Production database connection
- `SESSION_SECRET` - Strong secret for session encryption
- `PORT` - Production port (default: 5000)
- `NODE_ENV=production`

## Monitoring and Maintenance

- Monitor database performance
- Regularly update dependencies
- Backup database before major updates
- Monitor API response times and error rates

## Support

For issues or questions, please contact the development team or open an issue on GitHub.
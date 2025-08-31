# DigiPay Admin Portal

A comprehensive web-based administration portal for managing DigiPay clients, transactions, and users with role-based access control.

## Features

- **Dashboard**: Overview of system metrics, transaction volumes, and recent activity
- **Client Management**: Create, edit, delete, and manage client accounts
- **Transaction Processing**: Credit/Debit operations with SOAP integration
- **User Management**: Super admin can manage system users and permissions
- **Authentication**: Secure login with Supabase Auth and JWT tokens
- **Real-time Data**: React Query for efficient data fetching and caching

## Architecture

### Backend (Node.js + Express)
- **Database**: PostgreSQL hosted on Supabase
- **ORM**: Prisma for database operations
- **Authentication**: Hybrid Supabase Auth + custom JWT validation
- **SOAP Integration**: External web service for credit/debit operations
- **API**: RESTful endpoints with comprehensive error handling

### Frontend (React + TypeScript)
- **Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom design system
- **State Management**: TanStack Query (React Query) for server state
- **Routing**: React Router v6 with protected routes
- **Charts**: Recharts for dashboard analytics

## Quick Start

### Prerequisites
- Node.js 18+ and npm
- PostgreSQL database (configured via Supabase)
- SOAP web service access

### Installation

1. **Clone and setup**
   ```bash
   git clone <repository-url>
   cd digi-web-interface
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   
   # Setup environment
   cp .env.example .env
   # Edit .env with your database credentials
   
   # Generate Prisma client and migrate database
   npx prisma generate
   npx prisma migrate dev
   
   # Start backend server
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd ../frontend
   npm install
   
   # Setup environment
   cp .env.example .env
   # Edit .env with your Supabase credentials
   
   # Start frontend server
   npm run dev
   ```

### Environment Configuration

#### Backend (.env)
```env
# Database
DATABASE_URL="postgresql://user:password@host:5432/database"
DIRECT_URL="postgresql://user:password@host:5432/database"

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Security
JWT_SECRET=your_jwt_secret

# Server
PORT=3001
NODE_ENV=development

# SOAP Service
SOAP_ENDPOINT=https://vas.digipay.na/binvis159/accounts.asmx
```

#### Frontend (.env)
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key
VITE_API_URL=http://localhost:3001/api
VITE_ENVIRONMENT=development
```

## Usage

### Default Access
- **URL**: http://localhost:3000
- **Default Admin**: Configure through Supabase Auth
- **Default Role**: Super Admin (full access)

### User Roles
- **Super Admin**: Full system access, user management
- **Admin**: Client and transaction management
- **User**: Read-only access to dashboard and reports

### Main Features

#### Client Management
- Create new client accounts with company details
- Edit existing client information
- Lock/unlock client accounts
- Set credit limits and account parameters
- Quick transaction access from client list

#### Transaction Processing
- Credit client accounts with amount and reference
- Debit client accounts with validation
- Real-time balance updates
- Transaction history and audit trail
- Export transaction data to CSV

#### Dashboard Analytics
- Transaction volume charts (daily/monthly)
- Client statistics and metrics
- Locked account monitoring
- Recent activity feed

#### User Administration (Super Admin only)
- Create new system users
- Assign roles and permissions
- Reset user passwords
- Monitor user activity and login history

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/verify` - Verify JWT token

### Clients
- `GET /api/clients` - List all clients
- `POST /api/clients` - Create new client
- `PUT /api/clients/:id` - Update client
- `DELETE /api/clients/:id` - Delete client
- `PUT /api/clients/:id/lock` - Lock/unlock client

### Transactions
- `GET /api/transactions` - List transactions
- `POST /api/transactions/credit` - Credit client account
- `POST /api/transactions/debit` - Debit client account

### Users (Super Admin only)
- `GET /api/users` - List system users
- `POST /api/users` - Create new user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user
- `PUT /api/users/:id/password` - Reset password

### Dashboard
- `GET /api/dashboard/overview` - System metrics
- `GET /api/dashboard/transactions` - Transaction analytics

## Development

### Project Structure
```
digi-web-interface/
├── backend/
│   ├── src/
│   │   ├── routes/          # API route handlers
│   │   ├── middleware/      # Authentication, validation
│   │   ├── services/        # Business logic, SOAP integration
│   │   └── utils/          # Helper functions
│   ├── prisma/
│   │   └── schema.prisma   # Database schema
│   └── package.json
└── frontend/
    ├── src/
    │   ├── components/     # Reusable UI components
    │   ├── pages/         # Main application pages
    │   ├── contexts/      # React contexts (Auth)
    │   ├── types/         # TypeScript type definitions
    │   └── App.tsx        # Main application component
    └── package.json
```

### Key Technologies
- **Backend**: Node.js, Express.js, Prisma, Supabase
- **Frontend**: React, TypeScript, Tailwind CSS, React Query
- **Database**: PostgreSQL (Supabase-hosted)
- **Authentication**: Supabase Auth + JWT
- **External Integration**: SOAP web services

### Development Commands

#### Backend
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npx prisma studio    # Open database GUI
npx prisma migrate   # Run database migrations
```

#### Frontend
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run type-check   # TypeScript type checking
```

## Database Schema

The system migrates from MSSQL to PostgreSQL while preserving the original PPDAgents table structure:

### Core Tables
- **PPDAgents**: Client accounts and settings
- **PPDDebitTransactions**: Debit transaction records
- **PPDCreditHistory**: Credit transaction history
- **Users**: System user accounts
- **AuditLog**: System activity logging

### Key Relationships
- Clients have many transactions (credit/debit)
- Users can perform many audited actions
- Transactions link to specific client accounts

## Security

- **Authentication**: Supabase Auth with JWT token validation
- **Authorization**: Role-based access control (RBAC)
- **Data Protection**: SQL injection prevention via Prisma
- **Audit Trail**: Comprehensive logging of all operations
- **Input Validation**: Server-side validation for all endpoints

## Deployment

### Production Build
```bash
# Backend
cd backend
npm run build
npm start

# Frontend
cd frontend
npm run build
# Serve dist/ folder with web server
```

### Environment Variables
Ensure all production environment variables are properly configured before deployment.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For technical support or questions about the DigiPay Admin Portal, please contact the development team.

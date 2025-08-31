# API Integration Documentation for DigiPay Web Interface

## API Response Formats

### Dashboard API (`/api/dashboard`)

```json
{
  "summary": {
    "totalClients": 19,
    "totalUsers": 2,
    "totalTransactions": 60,
    "totalBalance": 507501.84
  },
  "recentActivity": {
    "transactions": [
      {
        "id": 10,
        "amount": 1634.57,
        "date": "2025-08-29T10:32:52.526Z",
        "clientName": "Unknown",
        "userDetails": "Unknown"
      }
    ]
  }
}
```

### Transactions API (`/api/transactions?type=debit|credit`)

```json
{
  "transactions": [
    {
      "id": 10,
      "type": "debit",
      "msisdn": "sedrick",
      "amount": 1634.57,
      "balance": -672.07,
      "reference": "D-TX63571757633",
      "network": "DIGIPAY",
      "remoteIP": "192.168.205.128",
      "timestamp": "2025-08-29T10:32:52.526Z",
      "companyName": null,
      "userDetails": null
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 60,
    "pages": 3
  }
}
```

### Clients API (`/api/clients`)

```json
{
  "clients": [
    {
      "msisdn": "256709876543",
      "companyName": "Johnson Ltd",
      "userDetails": "Bob Johnson",
      "balance": 2500000,
      "serviceName": "digipay",
      "dt": "2025-08-29T00:28:49.596Z",
      "lockAcc": 1,
      "lockMsg": "Account suspended for verification",
      "nEmail": null,
      "settings": "local",
      "balanceFormatted": "25000.00"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 19,
    "pages": 2
  }
}
```

### Users API (`/api/users`)

```json
{
  "users": [
    {
      "id": "e7792e2d-3ea8-4d24-8a52-ca01378ab80e",
      "email": "admin@digipay.com",
      "fullName": "Super Administrator",
      "role": "super_admin",
      "mfaEnabled": false,
      "createdAt": "2025-08-29T09:42:31.506Z",
      "updatedAt": "2025-08-29T10:32:34.839Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 2,
    "pages": 1
  }
}
```

## Frontend Integration Status

1. **DashboardPage.tsx**: ✅ Updated to use real API data.
2. **TransactionsPage.tsx**: ✅ Fixed to include type parameter in API requests.
3. **ClientsPage.tsx**: ✅ Updated to handle API response format and map to frontend model.
4. **UsersPage.tsx**: ✅ Updated to handle API response format.

## Data Type Mapping

### Client Data Mapping

Backend API returns client data in this format:

```typescript
{
  msisdn: string;
  companyName: string | null;
  userDetails: string | null;
  balance: number; // in cents
  serviceName: string | null;
  dt: string; // datetime string
  lockAcc: number; // 0 or 1
  lockMsg: string | null;
  nEmail: string | null;
  settings: string;
}
```

Frontend expects client data in PPDAgent format:

```typescript
{
  agent_id: string; // mapped from msisdn
  agent_fname: string; // extracted from userDetails
  agent_lname: string; // extracted from userDetails
  agent_email: string; // mapped from nEmail
  agent_phone: string; // mapped from msisdn
  agent_company: string; // mapped from companyName
  balance: number; // converted from cents to currency units
  locked: boolean; // mapped from lockAcc
  serviceName?: string;
  userDetails?: string;
  lockMsg?: string;
  settings?: string;
  dt?: string;
}
```

### Transaction Data Mapping

Backend API returns transaction data with specific fields based on type (credit/debit).
Frontend has a unified Transaction model that handles both types.

## Next Steps

1. Test the full application flow with real API data
2. Add error handling for API response errors
3. Implement pagination controls for all paginated endpoints
4. Create unit tests for data transformation functions
5. Add loading and error states for all API calls

## Authentication

The application uses Supabase for authentication with custom token management.
Test credentials:

- Email: admin@digipay.com
- Password: Password123!

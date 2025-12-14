# Test Credentials

This file contains test user credentials for development and testing purposes.

> **WARNING**: These credentials are for development/testing only. Never use these in production.

## Production Superadmin Accounts (CMS Login)

These accounts are seeded via `--seed-production` flag and have full system access.

| Email | First Name | Last Name | Role | Password |
|-------|------------|-----------|------|----------|
| luke@scoopiland.com.au | Luke | Admin | Super Admin | Scoopi@welcome2529 |
| edwald@scoopiland.com.au | Edwald | Admin | Super Admin | Scoopi@welcome2529 |
| jeromy@scoopiland.com.au | Jeromy | Admin | Super Admin | Scoopi@welcome2529 |

## Login URLs

- **CMS Admin**: http://localhost:4200/login
- **API Base URL**: http://localhost:5132
- **Customer Website**: http://localhost:3000

## Quick Test Logins

### Super Admin (Full Access)
```
Email: luke@scoopiland.com.au
Password: Scoopi@welcome2529
```

### Alternative Super Admin
```
Email: edwald@scoopiland.com.au
Password: Scoopi@welcome2529
```

## Database Information

- **Database**: PostgreSQL (Docker container: `scoopi-postgres`)
- **Database Name**: `scoopi`
- **Connection**: `Host=localhost;Port=5432;Database=scoopi;Username=postgres;Password=postgres_dev_password`

## Seeding Production Data

To seed the production data (location, session types, party packages, add-ons, vouchers, and superadmin accounts):

```bash
cd cms-backend
dotnet run --project Scoopi.API -- --seed-production
```

## Resetting Passwords

If a password needs to be reset, you can update it directly in the database:

```bash
# Generate a new BCrypt hash using .NET:
# BCrypt.Net.BCrypt.HashPassword("NewPassword123!")

# Or via docker psql:
docker exec scoopi-postgres psql -U postgres -d scoopi -c "UPDATE staff SET password_hash = '\$2a\$11\$<new_hash>' WHERE email = 'user@email.com';"
```

## Notes

- The `staff` table is used for CMS authentication
- Passwords are hashed using BCrypt with work factor 11
- Both `$2a$` and `$2b$` BCrypt prefixes are supported
- All superadmin accounts have access to all menu items and full system permissions
- Bookings are created through the "Create New Order" flow in the CMS

# Scoopi CMS Database Backups

This directory contains PostgreSQL database backups for Scoopi CMS.

## Backup File Format

Backup files are named: `scoopi-staging-YYYYMMDD-HHMMSS.dump`

These are PostgreSQL custom format dumps (`-F c`) which support:
- Compression
- Selective restore (specific tables/schemas)
- Parallel restore

## Prerequisites

- PostgreSQL 15 client tools installed
- For macOS with Homebrew: `/opt/homebrew/opt/postgresql@15/bin/pg_restore`
- Network access to the target database

## Database Connection Details

### Local Database
```
Host: localhost
Port: 5432
Database: scoopi
Username: postgres
Password: postgres_dev_password
```

### AWS Staging Database
```
Host: scoopi-staging-db.clicgsie6ccz.ap-southeast-2.rds.amazonaws.com
Port: 5432
Database: scoopi
Username: postgres
Password: 6CsCo86v9HvzUb6bZEG4JgJT
```

## Restore Commands

### Restore to Local Database

```bash
# Full restore (drops and recreates all objects)
PGPASSWORD=postgres_dev_password /opt/homebrew/opt/postgresql@15/bin/pg_restore \
  -h localhost \
  -U postgres \
  -d scoopi \
  -c \
  /Users/edwaldhe/Documents/project/scoopi-cms/backups/scoopi-staging-YYYYMMDD-HHMMSS.dump

# Data only restore (keeps existing schema)
PGPASSWORD=postgres_dev_password /opt/homebrew/opt/postgresql@15/bin/pg_restore \
  -h localhost \
  -U postgres \
  -d scoopi \
  --data-only \
  /Users/edwaldhe/Documents/project/scoopi-cms/backups/scoopi-staging-YYYYMMDD-HHMMSS.dump
```

### Restore to AWS Staging Database

```bash
# Full restore (drops and recreates all objects)
PGPASSWORD=6CsCo86v9HvzUb6bZEG4JgJT /opt/homebrew/opt/postgresql@15/bin/pg_restore \
  -h scoopi-staging-db.clicgsie6ccz.ap-southeast-2.rds.amazonaws.com \
  -U postgres \
  -d scoopi \
  -c \
  /Users/edwaldhe/Documents/project/scoopi-cms/backups/scoopi-staging-YYYYMMDD-HHMMSS.dump

# Data only restore (keeps existing schema)
PGPASSWORD=6CsCo86v9HvzUb6bZEG4JgJT /opt/homebrew/opt/postgresql@15/bin/pg_restore \
  -h scoopi-staging-db.clicgsie6ccz.ap-southeast-2.rds.amazonaws.com \
  -U postgres \
  -d scoopi \
  --data-only \
  /Users/edwaldhe/Documents/project/scoopi-cms/backups/scoopi-staging-YYYYMMDD-HHMMSS.dump
```

## Common Options

| Option | Description |
|--------|-------------|
| `-c` or `--clean` | Drop existing objects before restore |
| `--data-only` | Restore only data, not schema |
| `--schema-only` | Restore only schema, not data |
| `-t TABLE` | Restore specific table only |
| `-j N` | Use N parallel jobs for faster restore |
| `-v` | Verbose mode |

## Creating a New Backup

```bash
# Backup AWS staging database
PGPASSWORD=6CsCo86v9HvzUb6bZEG4JgJT /opt/homebrew/opt/postgresql@15/bin/pg_dump \
  -h scoopi-staging-db.clicgsie6ccz.ap-southeast-2.rds.amazonaws.com \
  -U postgres \
  -d scoopi \
  -F c \
  -f /Users/edwaldhe/Documents/project/scoopi-cms/backups/scoopi-staging-$(date +%Y%m%d-%H%M%S).dump

# Backup local database
PGPASSWORD=postgres_dev_password /opt/homebrew/opt/postgresql@15/bin/pg_dump \
  -h localhost \
  -U postgres \
  -d scoopi \
  -F c \
  -f /Users/edwaldhe/Documents/project/scoopi-cms/backups/scoopi-local-$(date +%Y%m%d-%H%M%S).dump
```

## Viewing Backup Contents

```bash
# List contents of a backup file
/opt/homebrew/opt/postgresql@15/bin/pg_restore -l backup-file.dump

# List tables only
/opt/homebrew/opt/postgresql@15/bin/pg_restore -l backup-file.dump | grep "TABLE DATA"
```

## Troubleshooting

### "pg_restore: error: connection to server failed"
- Check network connectivity to the database host
- Verify the password is correct
- For AWS, ensure your IP is allowed in the security group

### "pg_restore: error: role does not exist"
- Use `-O` or `--no-owner` to skip ownership restoration
- Example: `pg_restore -O -c -d scoopi backup.dump`

### "pg_restore: error: schema already exists"
- Use `-c` or `--clean` to drop objects before restore
- Or manually drop and recreate the database first

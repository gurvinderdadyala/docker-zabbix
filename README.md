# Docker Zabbix Setup

This workspace contains a minimal Docker Compose setup for Zabbix with persistent storage.

## Services

- `mysql-server`: MySQL 8.0 database for Zabbix
- `zabbix-server`: Zabbix server using MySQL
- `zabbix-web`: Zabbix web frontend with Nginx and PHP

## Files

- `docker-compose.yml`: Docker Compose definition
- `.env`: environment variables for database credentials and timezone

## Persistent storage

Docker volumes are used to preserve data across container restarts:

- `mysql_data` for MySQL data
- `zabbix_server_data` for Zabbix server data

## Start

From `e:\VSCodeData\docker-zabbix`:

```powershell
docker compose up -d
```

## Stop

```powershell
docker compose down
```

## Access

- Zabbix web UI: `http://localhost:8080`
- Zabbix server port: `10051`

## Default Zabbix web login

- Username: `Admin`
- Password: `zabbix`

## Customize

Edit `.env` to change credentials or timezone before starting the stack.

## Notes

- The first startup may take a few minutes while images download and services initialize.
- Keep the `.env` file private if you use real credentials.

# Specs

## Initial Setup

### Requirements

1. Parent docker socket `/var/run/docker.sock` only for admin panel and not for other services.
1. Ports 80 and 443 for self, and for nginx later.
1. Mount volumes or directory for data.
1. Access to https://IP:8443 only for admin panel with self-signed certificate.
1. Access to https://sub.domain for all other services.
1. Access to http://sub.domain for all other services with warning about insecure connection.

### Setup

1. Take port `8080` and `8443`.
1. Serve self on port `8080` and `8443`.
1. Create self-signed certificate for https://IP:8443.
1. Before first account created suggest to create a super admin account.
1. Discover self container and save it in the database.
1. Open port `8443` for `0.0.0.0`, and `8080` for `127.0.0.1`.
1. Create new container for reverse proxy.
1. Forward reverse proxy to self container 443 to 8080 port.
1. Setup domain name.
1. Forward subdomain `admin` to self container.

## Authentication

1. Keep accounts in a database.
1. Use JWT in cookie for authentication with `HttpOnly`, `Secure`, and `SameSite=Strict`.
1. Use Bcrypt for password hashing.
1. Use a secret key for JWT.
1. Use JWT expiration time.

## Reverse Proxy

1. Use nginx as a reverse proxy.
1. Use ports 80 and 443 for nginx.
1. Admin panel controls nginx configuration, validates and reloads it.
1. Forward requests to different services based on sub-domain.
1. Use nginx for SSL termination.
1. Create configuration backup before reload.
1. Configuration is generated from admin panel parameters and injected into nginx container directly.
1. Alert if nginx is down after 3 retries.
1. Restore configuration from backup if nginx is down.

## Sub-domains

1. Use sub-domains for different services.
1. Forward sub-domains to different services with nginx.

## SSL

1. Use acme-client build-in into admin panel for SSL certificates.
1. Admin panel controls SSL certificates and renewals.
1. Create certificates for each single sub-domain.
1. Renew certificates before expiration automatically by admin panel by build-in timer.
1. Alert if certificate is not renewed and will expire soon and make retries every 1 hour until it's renewed.
1. We can't use wildcard certificates.
1. We can't use cron or systemd timers.
1. Inject challenge into nginx container directly.
1. Save certificates in the database.
1. Inject certificates into nginx container directly.

## Extra ports

1. Use port forwarding for raw TCP/UDP in services.
1. Admin panel controls port forwarding.
1. Forward ports using docker network directly with 0.0.0.0:port to container:port.

## Admin Panel

### Manage containers

1. Create with image and tag. If tag is not specified, use `latest`. Container is created in paused state.
1. Change name. Name is unique.
1. Set ports, available from localhost.
1. Set sub-domain (one or more) from available domains.
1. Forward sub-domain to specified port in the container.
1. Set raw TCP/UDP port forwarding.
1. Optionally set SSL, and http to https redirect.
1. Set environment variables.
1. Optionally set volumes.
1. Optionally set restart policy. Default is `always`.
1. Start/stop/restart container.
1. Delete container.
1. View logs.
1. View stats.
1. Alert if container is down or unhealthy.

### Manage domains

1. Add new domain.
1. Remove domain. If domain is used by sub-domain, alert about it, but allow to remove with confirmation.
1. View all domains.
1. Check if domain is configured correctly.

### Logs

1. On MVP only logs from containers via docker api.
1. Later forward logs to specific service for logs, like ELK, Loki, etc.

### Stats

1. On MVP don't show stats.
1. Later forward stats to specific service for stats or save stats in database.

### UI

1. Server Side Rendering: [templ](https://github.com/a-h/templ).
1. Frontend: HTMX, Alpine.js, and Bootstrap.

## Alerts

1. On MVP use telegram bot for alerts.
1. Later forward alerts to specific service for alerts, like email, discord, etc.

## Export/Import/Migration

### MVP

1. MVP doesn't have export.

### Later

1. Export all data to JSON.
1. Import all data from JSON.
1. Export all data to archive with YAML (docker-compose) and mounted directories to be able to start services locally.

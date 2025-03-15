# Specs

## Initial Setup

### Requirements

1. Parent docker socket `/var/run/docker.sock` only for admin panel and not for other services
2. Ports 80 and 443 for self, and for nginx later
3. Access to https://IP only for admin panel with self-signed certificate if no domain name setup
4. Access to https://sub.domain for all other services
5. Access to http://sub.domain for all other services with warning about insecure connection

### Setup

1. Take port 80 and 443
2. Serve self on port 80 and 443
3. Create self-signed certificate for https://IP
4. Before first account created suggest to create a super admin account
5. Setup domain name
6. Create new container for reverse proxy
7. Forward subdomain `admin` to self

## Authentication

1. Keep accounts in a database
2. Use JWT in cookie for authentication with `HttpOnly`, `Secure`, and `SameSite=Strict`
3. Use Bcrypt for password hashing
4. Use a secret key for JWT
5. Use JWT expiration time

## Reverse Proxy

1. Use nginx as a reverse proxy
2. Admin panel controls nginx configuration, validates and reloads it
3. Forward requests to different services based on sub-domain
4. Use nginx for SSL termination
5. Configuration is generated from admin panel parameters
6. Alert if nginx is down after 3 retries
7. Restore access to https://IP if nginx is down or misconfigured and make retries every 1 minute until it's up

## Sub-domains

1. Use sub-domains for different services
2. Forward sub-domains to different services with nginx

## SSL

1. Use acme-client build-in into admin panel for SSL certificates
2. Admin panel controls SSL certificates and renewals
3. Create certificates for each single sub-domain
4. Renew certificates before expiration automatically by admin panel by build-in timer
5. Alert if certificate is not renewed and will expire soon and make retries every 1 hour until it's renewed
6. We can't use wildcard certificates
7. We can't use cron or systemd timers

## Extra ports

1. Use port forwarding for raw TCP/UDP in services

## Admin Panel

### Manage containers

1. Change name
2. Set sub-domain (one or more) from available domains
3. Forward sub-domain to specified port
4. Set raw TCP/UDP port forwarding
5. Optionally set SSL
6. Set environment variables
7. Set volumes
8. Set restart policy
9. Start/stop/restart container
10. Delete container
11. View logs
12. View stats
13. Alert if container is down or unhealthy

### Manage domains

1. Add new domain
2. Remove domain
3. View all domains
4. Check if domain is configured correctly

### Logs

1. On MVP only logs from containers via docker api
2. Later forward logs to specific service for logs, like ELK, Loki, etc.

### Stats

1. On MVP don't show stats
2. Later forward stats to specific service for stats or save stats in database

### UI

1. Server Side Rendering: [templ](https://github.com/a-h/templ)
2. Frontend: HTMX, Alpine.js, and Bootstrap

## Alerts

1. On MVP use telegram bot for alerts
2. Later forward alerts to specific service for alerts, like email, discord, etc.

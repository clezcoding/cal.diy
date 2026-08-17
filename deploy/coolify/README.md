# Coolify deployment with API v2

This deployment keeps PostgreSQL, Redis, the web app, and API v2 private. A small internal Caddy gateway is the only service that receives a Coolify domain. It sends `/api/v2` requests to the API and all other requests to the web app.

## Requirements

- A Coolify server with enough resources to build `apps/api/v2/Dockerfile`. The build uses an 8 GB Node.js heap, so 12 GB RAM and 20 GB of free disk space are recommended.
- A domain or subdomain whose DNS record points to the Coolify server.
- The GitHub repository connected to Coolify as a Git-based Docker Compose resource.

## Create the resource

1. Create a new Docker Compose resource from this GitHub repository.
2. Select `docker-compose.coolify.yml` as the Compose file.
3. Set the required environment variables:

   ```dotenv
   CAL_URL=https://cal.example.com
   CAL_HOST=cal.example.com
   ```

   Do not add a trailing slash to `CAL_URL`. Coolify generates all `SERVICE_*` passwords and encryption keys referenced by the Compose file.

4. Assign `https://cal.example.com:80` to the `gateway` service. Do not assign domains to `database`, `redis`, `calcom`, or `calcom-api`.
5. Deploy the resource. The first start runs database migrations before API v2 starts.

## Verify the deployment

- Gateway: `https://cal.example.com/healthz` returns `OK`.
- API v2: `https://cal.example.com/api/v2/health` returns `OK`.
- Web app: `https://cal.example.com` opens the setup wizard.

The API service accepts both `/api/v2` and its internal `/v2` prefix. The gateway deliberately preserves `/api/v2`; the API rewrite middleware converts it internally.

## Optional settings

Configure SMTP in Coolify before relying on booking notifications:

```dotenv
EMAIL_FROM=notifications@example.com
EMAIL_FROM_NAME=Cal.diy
EMAIL_SERVER_HOST=smtp.example.com
EMAIL_SERVER_PORT=587
EMAIL_SERVER_USER=notifications@example.com
EMAIL_SERVER_PASSWORD=replace-with-a-secret
```

Web Push requires a matching VAPID key pair:

```dotenv
NEXT_PUBLIC_VAPID_PUBLIC_KEY=replace-with-the-public-key
VAPID_PRIVATE_KEY=replace-with-the-private-key
```

The default Stripe values are non-functional placeholders that allow API v2 to start while billing is disabled. Replace `STRIPE_API_KEY` and `STRIPE_WEBHOOK_SECRET` only when configuring Stripe intentionally.

For ARM hosts, set `CALCOM_IMAGE` to an ARM-compatible Cal.diy image tag. For stable production-like deployments, pin `CALCOM_IMAGE` instead of relying on the registry's default tag.

## Security and backups

- No database, Redis, web, or API ports are published on the host.
- Prisma Studio is intentionally excluded.
- Do not change generated encryption keys after the first deployment. Existing encrypted credentials may become unreadable.
- Back up the `database-data` volume before updating Cal.diy.
- Review upstream environment-variable changes before each upgrade.

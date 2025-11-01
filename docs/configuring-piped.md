# Configuring Piped (optional)

**[Piped](https://github.com/TeamPiped/Piped)** is a privacy-friendly alternative YouTube frontend which is efficient by design.

## Adjusting the playbook configuration

To enable this service, add the following configuration to your `vars.yml` file and re-run the [installation](../installing.md) process:

```yaml
########################################################################
#                                                                      #
# piped                                                                #
#                                                                      #
########################################################################

piped_enabled: true

piped_frontend_hostname: piped.example.com
piped_backend_hostname: pipedapi.example.com
piped_proxy_hostname: pipedproxy.example.com

piped_uid: "{{ omit_if_blank(piped_uid) }}"
piped_gid: "{{ omit_if_blank(piped_gid) }}"

# Postgres password
piped_database_password: "your-strong-password-here"

########################################################################
#                                                                      #
# /piped                                                               #
#                                                                      #
########################################################################
```

In the example configuration above, we configure the service to be hosted at the hostnames shown above.

> **Important**: Piped requires **three separate hostnames** for optimal security and functionality:
> - `piped_frontend_hostname` - The main frontend interface where users access Piped
> - `piped_backend_hostname` - The API backend (must be a different domain/subdomain)
> - `piped_proxy_hostname` - The proxy for video streaming (must be a different domain/subdomain)

### DNS Configuration

You will need to create DNS records for all three hostnames pointing to your server:

```
piped.example.com        A/AAAA -> YOUR_SERVER_IP
pipedapi.example.com     A/AAAA -> YOUR_SERVER_IP
pipedproxy.example.com   A/AAAA -> YOUR_SERVER_IP
```

## Components

Piped consists of several components, all of which are enabled by default:

- **Frontend** (`piped_frontend_enabled`) - The web interface
- **Backend** (`piped_backend_enabled`) - The API server
- **Proxy** (`piped_proxy_enabled`) - Video streaming proxy
- **Postgres** (`piped_postgres_enabled`) - Database (managed by this role)
- **BG Helper** (`piped_bg_helper_enabled`) - Background helper for PoTokens

You can disable any component by setting its corresponding variable to `false`.

## Using an external Postgres database

By default, this role installs a Postgres database server for Piped's use.

If you'd like to use an external Postgres database server, you can configure the role like this:

```yaml
piped_postgres_enabled: false

piped_database_hostname: your-postgres-server.example.com
piped_database_port: 5432
piped_database_name: piped
piped_database_username: piped
piped_database_password: your-password
```

## Backend Configuration

The backend component has many configuration options that can be customized:

### Basic Settings

```yaml
# Number of HTTP workers
piped_backend_config_http_workers: 2

# Disable new user registration
piped_backend_config_disable_registration: false

# Feed retention in days
piped_backend_config_feed_retention: 30
```

### CAPTCHA Configuration

For CAPTCHA support (required for some features):

```yaml
piped_backend_config_captcha_base_url: "https://api.capmonster.cloud/"
piped_backend_config_captcha_api_key: "your-capmonster-api-key"
```

### External Services

```yaml
# Return YouTube Dislike proxy
piped_backend_config_ryd_proxy_url: "https://ryd-proxy.kavin.rocks"

# SponsorBlock servers (comma-separated)
piped_backend_config_sponsorblock_servers: "https://sponsor.ajay.app,https://sponsorblock.kavin.rocks"

# Disable Return YouTube Dislike integration
piped_backend_config_disable_ryd: false

# Disable LBRY streams
piped_backend_config_disable_lbry: false
```

### Matrix Integration (Optional)

Piped can integrate with Matrix for notifications:

```yaml
piped_backend_config_matrix_server: "https://matrix-client.matrix.org"
piped_backend_config_matrix_token: "your-matrix-access-token"
```

### S3 Storage (Optional)

For storing data in S3-compatible storage:

```yaml
piped_backend_config_s3_endpoint: "https://s3.amazonaws.com"
piped_backend_config_s3_access_key: "your-access-key"
piped_backend_config_s3_secret_key: "your-secret-key"
piped_backend_config_s3_bucket: "your-bucket-name"
```

### Frontend Customization

```yaml
# Custom status page URL
piped_backend_config_frontend_status_page_url: "https://status.example.com"

# Custom donation page URL
piped_backend_config_frontend_donation_url: "https://donate.example.com"
```

## Advanced Configuration

### Container Image Customization

You can use different container images or tags:

```yaml
piped_backend_container_image_tag: "latest"
piped_frontend_container_image_tag: "latest"
piped_proxy_container_image_tag: "latest"
piped_postgres_container_image_tag: "16-alpine"
```

### Network Configuration

By default, all Piped components share the same Docker network. You can connect them to additional networks:

```yaml
piped_backend_container_additional_networks_custom:
  - other-network

piped_frontend_container_additional_networks_custom:
  - other-network
```

### Resource Limits

To control container resources, use Docker's extra arguments:

```yaml
piped_backend_container_extra_arguments:
  - --memory=2g
  - --cpus=2

piped_postgres_container_extra_arguments:
  - --memory=1g
  - --cpus=1
```

### Exposing Ports

By default, Piped components are only accessible via Traefik. If you need direct access:

```yaml
# Expose backend on host port 8080
piped_backend_container_http_host_bind_port: "127.0.0.1:8080"

# Expose frontend on host port 8081
piped_frontend_container_http_host_bind_port: "127.0.0.1:8081"
```

### Custom Labels

Add custom Traefik or Docker labels:

```yaml
piped_backend_container_labels_additional_labels: |
  my.custom.label=value
  another.label=value2
```

## Security Considerations

1. **Use strong passwords**: Set a strong `piped_database_password`
2. **Separate hostnames**: Use different domains/subdomains for frontend, backend, and proxy
3. **HTTPS only**: Ensure Traefik is configured for HTTPS (set `piped_scheme: https`)
4. **Registration**: Consider disabling public registration (`piped_backend_config_disable_registration: true`)

## Troubleshooting

### Checking service status

```bash
systemctl status piped-postgres
systemctl status piped-backend
systemctl status piped-frontend
systemctl status piped-proxy
systemctl status piped-bg-helper
```

### Viewing logs

```bash
journalctl -fu piped-backend
journalctl -fu piped-frontend
journalctl -fu piped-postgres
```

### Database connection issues

Ensure the backend can connect to Postgres:

```bash
# Check if Postgres is running
systemctl status piped-postgres

# Test database connectivity from backend container
docker exec -it piped-backend ping piped-postgres
```

### Frontend can't connect to backend

Ensure the `BACKEND_HOSTNAME` environment variable is set correctly and that DNS resolves properly.

## Migration from Docker Compose

If you're migrating from the official Piped Docker Compose setup:

1. **Backup your database**:
   ```bash
   docker exec piped-postgres pg_dump -U piped piped > piped_backup.sql
   ```

2. **Stop the old installation**:
   ```bash
   docker-compose down
   ```

3. **Configure this role** with your settings (especially `piped_database_password`)

4. **Install with the playbook**

5. **Restore your database** (if needed):
   ```bash
   cat piped_backup.sql | docker exec -i piped-postgres psql -U piped piped
   ```

## Getting Started

After installation:

1. Visit your frontend URL (e.g., `https://piped.example.com`)
2. Create an account (if registration is enabled)
3. Start using Piped!

## Additional Resources

- [Official Piped Documentation](https://piped-docs.kavin.rocks/)
- [Piped GitHub Repository](https://github.com/TeamPiped/Piped)
- [Piped Backend GitHub Repository](https://github.com/TeamPiped/Piped-Backend)

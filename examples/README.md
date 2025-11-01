# Piped Deployment Examples

This directory contains example configurations for deploying Piped using this Ansible role.

## Files

- `playbook.yml` - Complete example playbook with all configuration options

## Quick Start

### Prerequisites

1. A server with:
   - Docker installed
   - Traefik reverse proxy configured and running
   - SSH access configured

2. DNS records for three hostnames pointing to your server:
   ```
   piped.example.com      -> YOUR_SERVER_IP
   pipedapi.example.com   -> YOUR_SERVER_IP
   pipedproxy.example.com -> YOUR_SERVER_IP
   ```

3. Ansible installed on your control machine:
   ```bash
   pip install ansible
   ```

### Installation Steps

1. **Create an inventory file** (`hosts.ini`):
   ```ini
   [piped_servers]
   your-server.example.com ansible_user=root
   ```

2. **Customize the playbook**:
   - Copy `playbook.yml` to your project
   - Edit the variables section:
     - Change `piped_frontend_hostname`, `piped_backend_hostname`, `piped_proxy_hostname`
     - Set `piped_uid` and `piped_gid` to match your server's user
     - **IMPORTANT**: Change `piped_database_password` to a strong password

3. **Install required roles**:
   
   Create a `requirements.yml` file:
   ```yaml
   ---
   roles:
     - src: https://github.com/your-org/ansible-role-piped
       name: ansible-role-piped
     
     - src: https://github.com/devture/com.devture.ansible.role.systemd_docker_base
       name: com.devture.ansible.role.systemd_docker_base
     
     - src: https://github.com/devture/com.devture.ansible.role.playbook_help
       name: com.devture.ansible.role.playbook_help
   ```
   
   Then install:
   ```bash
   ansible-galaxy install -r requirements.yml
   ```

4. **Run the playbook**:
   ```bash
   ansible-playbook -i hosts.ini playbook.yml
   ```

5. **Access Piped**:
   - Visit `https://piped.example.com` (your frontend hostname)
   - Create an account and start using Piped!

## Configuration Options

### Basic Configuration

The minimum required variables:

```yaml
piped_enabled: true
piped_frontend_hostname: piped.example.com
piped_backend_hostname: pipedapi.example.com
piped_proxy_hostname: pipedproxy.example.com
piped_uid: "1000"
piped_gid: "1000"
piped_database_password: "strong-password-here"
```

### Disable Public Registration

To prevent new users from registering:

```yaml
piped_backend_config_disable_registration: true
```

### CAPTCHA Support

To enable CAPTCHA (recommended for public instances):

```yaml
piped_backend_config_captcha_api_key: "your-capmonster-api-key"
```

Get an API key from [CapMonster Cloud](https://capmonster.cloud/).

### External PostgreSQL

To use an external PostgreSQL database:

```yaml
piped_postgres_enabled: false
piped_database_hostname: postgres.example.com
piped_database_port: 5432
piped_database_name: piped
piped_database_username: piped
piped_database_password: "your-database-password"
```

### Matrix Integration

For Matrix notifications:

```yaml
piped_backend_config_matrix_server: "https://matrix-client.matrix.org"
piped_backend_config_matrix_token: "your-matrix-access-token"
```

### S3 Storage

To use S3-compatible storage:

```yaml
piped_backend_config_s3_endpoint: "https://s3.amazonaws.com"
piped_backend_config_s3_access_key: "your-access-key"
piped_backend_config_s3_secret_key: "your-secret-key"
piped_backend_config_s3_bucket: "your-bucket-name"
```

## Troubleshooting

### Check Service Status

```bash
# SSH into your server
ssh your-server.example.com

# Check all Piped services
systemctl status piped-postgres
systemctl status piped-backend
systemctl status piped-frontend
systemctl status piped-proxy
systemctl status piped-bg-helper
```

### View Logs

```bash
# Backend logs
journalctl -fu piped-backend

# Frontend logs
journalctl -fu piped-frontend

# Database logs
journalctl -fu piped-postgres
```

### Common Issues

#### Frontend can't connect to backend

- Ensure DNS is properly configured for all three hostnames
- Check that Traefik is routing traffic correctly
- Verify `BACKEND_HOSTNAME` environment variable in frontend container

#### Database connection errors

- Check if PostgreSQL is running: `systemctl status piped-postgres`
- Verify database password in configuration
- Ensure backend container can reach postgres container

#### Permission errors

- Check that `piped_uid` and `piped_gid` are correct
- Verify file permissions in `/piped` directory

## Updating Piped

To update Piped to the latest version:

```bash
# Re-run the playbook
ansible-playbook -i hosts.ini playbook.yml
```

The role will automatically pull the latest container images and restart services.

## Backup

To backup your Piped instance:

```bash
# Backup the database
docker exec piped-postgres pg_dump -U piped piped > piped_backup_$(date +%Y%m%d).sql

# Backup configuration files
tar -czf piped_config_backup_$(date +%Y%m%d).tar.gz /piped
```

## Additional Resources

- [Full Configuration Documentation](../docs/configuring-piped.md)
- [Official Piped Documentation](https://piped-docs.kavin.rocks/)
- [Piped GitHub Repository](https://github.com/TeamPiped/Piped)
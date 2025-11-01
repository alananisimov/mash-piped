# Project Summary: Ansible Role for Piped

## Overview

This project is a complete **MASH-compatible Ansible role** for deploying [Piped](https://github.com/TeamPiped/Piped), a privacy-friendly alternative YouTube frontend. The role was transformed from an Immich role template and follows MASH (Make A Server Helpful) project conventions.

## What is Piped?

Piped is an open-source, privacy-respecting alternative frontend for YouTube that:
- Provides a lightweight, fast interface for YouTube content
- Doesn't track users or collect data
- Supports subscriptions without a Google account
- Includes SponsorBlock integration
- Uses proxy servers to protect user privacy

## Architecture

### Components

The role deploys and manages **5 main components** as separate systemd services:

1. **PostgreSQL** (`piped-postgres`)
   - Database server using `pgautoupgrade/pgautoupgrade:16-alpine`
   - Automatic version upgrades
   - Data persistence in `/piped/postgres/data/`

2. **Backend** (`piped-backend`)
   - API server using `1337kavin/piped:latest`
   - Handles all YouTube API interactions
   - Configured via `config.properties` file
   - Exposed via Traefik at backend hostname

3. **Frontend** (`piped-frontend`)
   - Web interface using `1337kavin/piped-frontend:latest`
   - Communicates with backend API
   - Exposed via Traefik at frontend hostname

4. **Proxy** (`piped-proxy`)
   - Video streaming proxy using `1337kavin/piped-proxy:latest`
   - Protects user IP addresses
   - Exposed via Traefik at proxy hostname

5. **BG Helper** (`piped-bg-helper`)
   - Background helper for PoTokens using `1337kavin/bg-helper-server:latest`
   - Internal service (not exposed externally)

### Network Architecture

```
Internet
    ↓
Traefik (Reverse Proxy)
    ↓
┌─────────────────────────────────────┐
│   Docker Network: piped             │
│                                     │
│  ┌──────────┐    ┌─────────────┐  │
│  │ Frontend │───→│   Backend   │  │
│  └──────────┘    └─────────────┘  │
│                         ↓          │
│  ┌──────────┐    ┌─────────────┐  │
│  │  Proxy   │    │  PostgreSQL │  │
│  └──────────┘    └─────────────┘  │
│                         ↑          │
│                  ┌─────────────┐  │
│                  │  BG Helper  │  │
│                  └─────────────┘  │
└─────────────────────────────────────┘
```

## Key Features

### MASH-Compatible Design

- ✅ **Traefik Integration**: All components use Traefik labels for routing
- ✅ **Systemd Services**: Each component runs as a systemd service
- ✅ **Docker Containers**: All components containerized with security best practices
- ✅ **Separation of Concerns**: Clear component boundaries
- ✅ **Configurable**: Extensive configuration options via Ansible variables

### Security Features

- **Non-root containers**: All containers run as specified UID/GID
- **Capability dropping**: All containers use `--cap-drop=ALL`
- **Read-only filesystems**: Where applicable (frontend)
- **Network isolation**: Components communicate within private Docker network
- **HTTPS only**: All external traffic via Traefik with TLS

### Configuration Flexibility

The role supports extensive configuration including:

- **CAPTCHA**: CapMonster Cloud integration
- **External Services**: RYD (Return YouTube Dislike), SponsorBlock
- **Matrix Integration**: Notifications via Matrix
- **S3 Storage**: S3-compatible object storage
- **HTTP Proxy**: Outgoing proxy support
- **Geo-restriction Bypass**: Geo-restriction checker integration
- **Custom Frontend**: Status page and donation links

## File Structure

### Created Files

```
ansible-role-piped/
├── defaults/main.yml              # 500+ lines of configuration variables
├── tasks/
│   ├── main.yml                   # Main entry point
│   ├── install.yml                # Installation logic
│   ├── uninstall.yml              # Cleanup logic
│   └── validate_config.yml        # Configuration validation
├── templates/
│   ├── postgres/
│   │   ├── env.j2                 # PostgreSQL environment
│   │   └── piped-postgres.service.j2
│   ├── backend/
│   │   ├── config.properties.j2   # Backend configuration
│   │   ├── labels.j2              # Traefik labels
│   │   └── piped-backend.service.j2
│   ├── frontend/
│   │   ├── labels.j2              # Traefik labels
│   │   └── piped-frontend.service.j2
│   ├── proxy/
│   │   ├── labels.j2              # Traefik labels
│   │   └── piped-proxy.service.j2
│   └── bg-helper/
│       └── piped-bg-helper.service.j2
├── docs/
│   └── configuring-piped.md       # Comprehensive documentation
├── examples/
│   ├── playbook.yml               # Complete example playbook
│   └── README.md                  # Example documentation
├── vars/main.yml                  # Role variables
├── meta/main.yml                  # Galaxy metadata
├── README.md                      # Role overview
├── CHANGELOG.md                   # Version history
└── PROJECT_SUMMARY.md            # This file
```

## Configuration Highlights

### Minimum Required Variables

```yaml
piped_enabled: true
piped_frontend_hostname: piped.example.com
piped_backend_hostname: pipedapi.example.com
piped_proxy_hostname: pipedproxy.example.com
piped_uid: "1000"
piped_gid: "1000"
piped_database_password: "strong-password"
```

### Important Design Decisions

1. **Three Separate Hostnames Required**
   - Frontend, backend, and proxy must be on different domains/subdomains
   - This is a Piped requirement for security and CORS handling

2. **No Internal Nginx**
   - Unlike original Piped Docker setup, we use Traefik directly
   - Simplifies architecture and follows MASH patterns

3. **HTTP Proxy Instead of Unix Socket**
   - Original Piped uses Unix socket for proxy
   - We use HTTP for better Traefik compatibility

4. **Managed PostgreSQL by Default**
   - Role includes PostgreSQL management
   - Can be disabled for external database

5. **No Redis Required**
   - Piped doesn't use Redis (unlike some other apps)
   - Simpler architecture

## Component Details

### PostgreSQL Configuration

```yaml
# Default values
piped_postgres_enabled: true
piped_database_hostname: piped-postgres  # Auto-set
piped_database_port: 5432
piped_database_name: piped
piped_database_username: piped
piped_database_password: ""  # MUST be set
```

### Backend Configuration

The backend is highly configurable with 40+ options including:

- HTTP workers count
- Registration toggle
- Feed retention
- Timer control
- RYD/SponsorBlock URLs
- CAPTCHA settings
- Matrix integration
- S3 storage
- And more...

### Container Images

All using official Piped images:

```yaml
piped_frontend_container_image: docker.io/1337kavin/piped-frontend:latest
piped_backend_container_image: docker.io/1337kavin/piped:latest
piped_proxy_container_image: docker.io/1337kavin/piped-proxy:latest
piped_bg_helper_container_image: docker.io/1337kavin/bg-helper-server:latest
piped_postgres_container_image: docker.io/pgautoupgrade/pgautoupgrade:16-alpine
```

## Transformation from Immich

### What Was Removed

- **Machine Learning**: Immich ML component (not applicable)
- **Hardware Acceleration**: nvenc, quicksync, vaapi configs
- **Redis**: Immich dependency (not needed by Piped)
- **SMTP**: Email functionality (not used by Piped)
- **Complex Device Mappings**: GPU, DRI device passthrough

### What Was Added

- **Piped Components**: Frontend, Backend, Proxy, BG Helper
- **PostgreSQL Management**: Built-in DB with auto-upgrade
- **Piped-specific Config**: config.properties template
- **Three-hostname Architecture**: Frontend/Backend/Proxy separation
- **Simplified Security**: Removed complex hardware access

### Lines of Code

- **defaults/main.yml**: ~500 lines
- **Templates**: 10 files
- **Tasks**: 4 files
- **Documentation**: 500+ lines across multiple files
- **Total**: ~2000+ lines of Ansible/Jinja2/Markdown

## Testing Recommendations

Before deploying to production:

1. **Test with example playbook**:
   ```bash
   ansible-playbook -i hosts.ini examples/playbook.yml --check
   ```

2. **Verify DNS records**: Ensure all three hostnames resolve

3. **Check Traefik config**: Verify Traefik is running and configured

4. **Test database connection**: After deployment, verify backend can connect to DB

5. **Check all services**:
   ```bash
   systemctl status piped-*
   ```

## Usage

### Quick Start

1. Install dependencies:
   ```bash
   ansible-galaxy install -r requirements.yml
   ```

2. Configure variables in your playbook

3. Run the playbook:
   ```bash
   ansible-playbook -i inventory playbook.yml
   ```

4. Access Piped at your frontend hostname

### Advanced Configuration

See `docs/configuring-piped.md` for:
- External PostgreSQL setup
- CAPTCHA configuration
- Matrix integration
- S3 storage
- Custom frontend URLs
- Security hardening

## Maintenance

### Updating Piped

Simply re-run the playbook:
```bash
ansible-playbook -i inventory playbook.yml
```

The role will:
1. Pull latest container images
2. Restart services with new images
3. Preserve all data and configuration

### Backup

```bash
# Database
docker exec piped-postgres pg_dump -U piped piped > backup.sql

# Configuration
tar -czf config_backup.tar.gz /piped
```

## Future Enhancements

Potential improvements for future versions:

- [ ] Watchtower integration for auto-updates
- [ ] Prometheus metrics export
- [ ] Backup automation
- [ ] Multi-instance support
- [ ] Custom cache configuration
- [ ] Health check endpoints
- [ ] Log rotation configuration
- [ ] Performance tuning presets

## Dependencies

### Role Dependencies

- `com.devture.ansible.role.systemd_docker_base`
- `com.devture.ansible.role.playbook_help`

### System Requirements

- Docker installed
- Traefik running
- Systemd-based Linux
- 2GB+ RAM recommended
- 10GB+ disk space

## Support

### Documentation

- Role README: `README.md`
- Configuration Guide: `docs/configuring-piped.md`
- Examples: `examples/README.md`
- Changelog: `CHANGELOG.md`

### Resources

- [Piped Official Docs](https://piped-docs.kavin.rocks/)
- [Piped GitHub](https://github.com/TeamPiped/Piped)
- [MASH Project](https://github.com/mother-of-all-self-hosting)

## License

AGPL-3.0-or-later

## Credits

- **Original Piped**: Team Piped
- **MASH Framework**: MASH Project Contributors
- **Role Structure**: Based on MASH Ansible roles
- **Transformation**: Created for privacy-focused self-hosting

---

**Status**: ✅ Complete and ready for use

**Version**: 1.0.0

**Last Updated**: 2025-01-XX
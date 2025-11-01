# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2025-01-XX

### Removed

- **Unused nginx-proxy templates** - Removed obsolete nginx-proxy template files that were not being used since the role was designed to work directly with Traefik

## [1.0.0] - 2025-01-XX

### Added

- Initial release of Piped Ansible role (transformed from Immich role)
- **PostgreSQL component** (`piped_postgres`) - Managed PostgreSQL 16 database with auto-upgrade support
- **Backend component** (`piped_backend`) - Piped API server with full configuration support
- **Frontend component** (`piped_frontend`) - Piped web interface
- **Proxy component** (`piped_proxy`) - Video streaming proxy
- **BG Helper component** (`piped_bg_helper`) - Background helper for PoTokens
- Full Traefik integration with labels for all components
- Comprehensive configuration options for:
  - CAPTCHA support (CapMonster Cloud)
  - External services (RYD, SponsorBlock)
  - Matrix integration
  - S3-compatible storage
  - HTTP proxy support
  - Geo-restriction checker
  - Frontend customization (status page, donation links)
- Systemd service files for all components
- Support for external PostgreSQL databases
- Docker container networking with automatic network creation
- Complete documentation in `docs/configuring-piped.md`
- Example playbook in `examples/playbook.yml`
- Comprehensive example documentation in `examples/README.md`

### Changed

- **Complete architecture redesign** from Immich to Piped:
  - Removed: `immich_server`, `immich_machine_learning` components
  - Added: `piped_frontend`, `piped_backend`, `piped_proxy`, `piped_bg_helper`, `piped_postgres` components
- **Database configuration**:
  - Simplified to standard PostgreSQL (no special extensions required)
  - Using `pgautoupgrade/pgautoupgrade:16-alpine` for automatic upgrades
  - Removed Redis dependency (not needed by Piped)
- **Network architecture**:
  - All components share a single Docker network by default
  - Each component accessible via Traefik with separate hostnames
  - Removed internal nginx (Traefik handles all routing)
- **Configuration approach**:
  - Backend uses `config.properties` file (Java properties format)
  - Frontend configured via environment variables
  - Removed complex hardware acceleration configurations
- **Security model**:
  - Three separate hostnames required (frontend, backend, proxy)
  - All containers run as non-root user
  - Containers use `--cap-drop=ALL` for minimal privileges
  - Read-only filesystems where applicable

### Removed

- **Immich-specific components**:
  - Machine learning component (not applicable to Piped)
  - Hardware acceleration support (nvenc, quicksync, vaapi, etc.)
  - Complex GPU passthrough configurations
- **Redis integration** (Piped doesn't use Redis)
- **Internal nginx reverse proxy** (replaced with direct Traefik integration)
- **SMTP configuration** (Piped doesn't send emails)
- **Immich-specific HTTP headers and security policies**
- **Complex hardware device mappings** (`/dev/dri`, `/dev/mali0`, etc.)

### Technical Details

#### Container Images

- Frontend: `docker.io/1337kavin/piped-frontend:latest`
- Backend: `docker.io/1337kavin/piped:latest`
- Proxy: `docker.io/1337kavin/piped-proxy:latest`
- BG Helper: `docker.io/1337kavin/bg-helper-server:latest`
- PostgreSQL: `docker.io/pgautoupgrade/pgautoupgrade:16-alpine`

#### Required Variables

Minimum required configuration:
```yaml
piped_enabled: true
piped_frontend_hostname: piped.example.com
piped_backend_hostname: pipedapi.example.com
piped_proxy_hostname: pipedproxy.example.com
piped_uid: "1000"
piped_gid: "1000"
piped_database_password: "strong-password"
```

#### Component Ports

- Frontend: 80 (internal)
- Backend: 8080 (internal)
- Proxy: 8080 (internal)
- PostgreSQL: 5432 (internal)
- BG Helper: 3000 (internal)

All external access is through Traefik reverse proxy.

#### File Structure

```
/piped/
├── postgres/
│   ├── data/          # PostgreSQL data directory
│   └── env            # PostgreSQL environment variables
├── backend/
│   ├── config/
│   │   └── config.properties  # Backend configuration
│   └── labels         # Traefik labels
├── frontend/
│   └── labels         # Traefik labels
├── proxy/
│   └── labels         # Traefik labels
└── bg-helper/         # BG Helper directory
```

### Migration from Docker Compose

For users migrating from the official Piped Docker Compose setup:

1. Backup your PostgreSQL database
2. Stop the old containers
3. Configure this role with your settings
4. Run the Ansible playbook
5. Restore your database if needed

See `docs/configuring-piped.md` for detailed migration instructions.

### Dependencies

This role depends on:
- `com.devture.ansible.role.systemd_docker_base`
- `com.devture.ansible.role.playbook_help`

### Breaking Changes from Immich Role

This is a **complete rewrite** for a different application (Piped vs Immich). There is no migration path from the Immich role - this is a new role for a different purpose.

### Credits

- Based on the MASH project's Ansible role structure
- Inspired by the official Piped Docker Compose setup
- Built for the Piped project by Team Piped

[1.0.0]: https://github.com/your-org/ansible-role-piped/releases/tag/v1.0.0
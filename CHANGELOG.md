# Changelog

All notable changes to this role will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-01-15

### Added
- Initial release based on Jeff Geerling's ansible-role-docker
- Docker CE/EE installation from official repository
- Docker Compose plugin and standalone installation
- Custom AppArmor profile (docker-custom)
- Auditd rules for Docker monitoring
- Kernel hardening via sysctl parameters
- User namespace remapping support
- Secure daemon defaults (icc disabled, no-new-privileges)
- docker-secure-run helper script for hardened containers
- Prometheus metrics endpoint
- BuildKit with garbage collection
- Installation validation tests
- Complete role documentation (README.md)
- Ansible Galaxy metadata (meta/main.yml)

### Security
- AppArmor confinement with capability restrictions
- Kernel pointer and dmesg restrictions
- IP spoofing protection (rp_filter)
- Source routing disabled
- Audit logging for Docker operations
- Read-only container helper script

---

## Change Types

- `Added` for new features
- `Changed` for changes in existing functionality
- `Deprecated` for soon-to-be removed features
- `Removed` for now removed features
- `Fixed` for any bug fixes
- `Security` for vulnerability fixes

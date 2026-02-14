# Ansible Role: Docker

Install and configure Docker on Debian-based systems with comprehensive security hardening.

## Description

This role provides a production-ready Docker installation with:

- **Docker CE/EE installation** from official Docker repository
- **Security hardening** via AppArmor, auditd, and kernel parameters
- **User namespace remapping** for container isolation
- **Secure defaults** with inter-container communication disabled
- **Docker Compose** plugin and standalone installation
- **Prometheus metrics** endpoint for monitoring

Based on [Jeff Geerling's ansible-role-docker](https://github.com/geerlingguy/ansible-role-docker) with added security features.

## Requirements

### Supported Operating Systems

- Debian 11 (Bullseye), 12 (Bookworm), 13 (Trixie)
- Ubuntu 22.04 (Jammy), 24.04 (Noble)

### Prerequisites

- Root or sudo access
- Internet access for package downloads

## Role Variables

### Docker Edition & Packages

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_edition` | `ce` | Docker edition (`ce` or `ee`) |
| `docker_packages_state` | `present` | Package state |

### Service Management

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_service_manage` | `true` | Manage Docker service |
| `docker_service_state` | `started` | Service state |
| `docker_service_enabled` | `true` | Enable at boot |

### Docker Compose

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_install_compose_plugin` | `true` | Install docker-compose-plugin |
| `docker_install_compose` | `false` | Install standalone docker-compose |
| `docker_compose_version` | `v2.32.1` | Standalone version |
| `docker_compose_path` | `/usr/local/bin/docker-compose` | Install path |

### User Management

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_users` | `["{{ ansible_user }}"]` | Users to add to docker group |

### Docker Daemon Options

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_daemon_options.log-driver` | `json-file` | Logging driver |
| `docker_daemon_options.storage-driver` | `overlay2` | Storage driver |
| `docker_daemon_options.data-root` | `/var/lib/docker` | Data directory |
| `docker_daemon_options.live-restore` | `true` | Keep containers on daemon restart |
| `docker_daemon_options.userland-proxy` | `false` | Disable for performance |
| `docker_daemon_options.icc` | `false` | Disable inter-container communication |
| `docker_daemon_options.no-new-privileges` | `true` | Security hardening |
| `docker_daemon_options.userns-remap` | `default` | User namespace remapping |
| `docker_daemon_options.metrics-addr` | `0.0.0.0:9323` | Prometheus metrics |

### Logging Options

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_daemon_options.log-opts.max-size` | `10m` | Max log file size |
| `docker_daemon_options.log-opts.max-file` | `3` | Max log files |

### Resource Limits

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_daemon_options.default-ulimits.nofile` | `65536` | File descriptor limit |
| `docker_daemon_options.default-ulimits.nproc` | `4096` | Process limit |

### Network Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_daemon_options.default-address-pools[0].base` | `172.20.0.0/16` | Default network pool |
| `docker_daemon_options.default-address-pools[0].size` | `24` | Network size |

### BuildKit

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_daemon_options.features.buildkit` | `true` | Enable BuildKit |
| `docker_daemon_options.builder.gc.enabled` | `true` | Enable build cache GC |
| `docker_daemon_options.builder.gc.defaultKeepStorage` | `10GB` | Build cache size |

### Kernel Parameters (sysctl)

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_sysctl_config.net.ipv4.ip_forward` | `1` | IP forwarding |
| `docker_sysctl_config.net.bridge.bridge-nf-call-iptables` | `1` | Bridge iptables |
| `docker_sysctl_config.net.ipv4.conf.all.rp_filter` | `1` | Anti-IP spoofing |
| `docker_sysctl_config.kernel.dmesg_restrict` | `1` | Restrict dmesg |
| `docker_sysctl_config.kernel.kptr_restrict` | `2` | Restrict kernel pointers |

### Reboot Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `docker_allow_reboot` | `false` | Allow reboot for GRUB updates |

## Dependencies

No role dependencies.

## Example Playbook

### Basic Installation

```yaml
---
- name: Install Docker
  hosts: docker_hosts
  become: true
  roles:
    - role: ax-bzh.docker
```

### With Custom Configuration

```yaml
---
- name: Install Docker with custom settings
  hosts: docker_hosts
  become: true
  vars:
    docker_users:
      - deploy
      - admin

    docker_daemon_options:
      log-driver: json-file
      log-opts:
        max-size: "50m"
        max-file: "5"
      storage-driver: overlay2
      icc: false
      no-new-privileges: true
      userns-remap: default
      metrics-addr: "0.0.0.0:9323"
      insecure-registries:
        - "registry.local:5000"

  roles:
    - role: ax-bzh.docker
```

### With Docker Compose Standalone

```yaml
---
- name: Install Docker with standalone Compose
  hosts: docker_hosts
  become: true
  vars:
    docker_install_compose: true
    docker_compose_version: "v2.32.1"
  roles:
    - role: ax-bzh.docker
```

## Role Structure

```
docker/
├── defaults/
│   └── main.yml              # Default variables
├── files/
│   ├── docker-secure-run     # Secure container helper script
│   ├── docker.rules          # Auditd rules
│   └── docker-apparmor       # AppArmor profile
├── handlers/
│   └── main.yml              # Handlers
├── meta/
│   └── main.yml              # Galaxy metadata
├── tasks/
│   ├── main.yml              # Entry point
│   ├── setup-debian.yml      # Debian repository setup
│   ├── setup-kernel.yml      # Kernel configuration
│   ├── docker-install.yml    # Docker installation
│   ├── setup-docker.yml      # Daemon configuration
│   ├── docker-apparmor.yml   # AppArmor setup
│   ├── docker-auditd.yml     # Auditd setup
│   ├── docker-users.yml      # User management
│   ├── docker-compose.yml    # Compose installation
│   └── validate.yml          # Installation validation
├── CHANGELOG.md              # Changelog
├── LICENSE                   # MIT License
└── README.md                 # Documentation
```

## Handlers

| Handler | Description |
|---------|-------------|
| `Restart docker` | Restarts Docker service |
| `Update apt cache` | Updates APT package cache |
| `Reload systemd services` | Reloads systemd daemon |
| `Update GRUB` | Updates GRUB configuration |
| `Reboot` | Reboots the system (if allowed) |

## Security Features

### Kernel Hardening
- IP spoofing protection (`rp_filter`)
- Source routing disabled
- dmesg and kernel pointer restriction

### AppArmor Confinement
- Custom `docker-custom` profile
- Capability restrictions (no `sys_admin`, `sys_module`, etc.)
- Filesystem access control
- Mount operation prevention

### Docker Daemon Security
- User namespace remapping (`userns-remap: default`)
- Inter-container communication disabled (`icc: false`)
- No new privileges flag
- Resource limits (file descriptors, processes)

### Audit Logging
- Comprehensive auditd rules
- Monitors Docker binaries, configs, and sockets
- Tagged for easy log filtering

### Secure Container Script
The `docker-secure-run` helper script provides:
- Drop all capabilities (`--cap-drop=ALL`)
- Read-only root filesystem
- Restricted `/tmp` mount
- Process limits
- AppArmor profile enforcement

## Validation

The role validates the installation by:
1. Checking Docker version
2. Verifying service status
3. Testing socket permissions
4. Running `hello-world` container
5. Verifying AppArmor profile is loaded

## License

MIT

## Credits

Based on [Jeff Geerling's ansible-role-docker](https://github.com/geerlingguy/ansible-role-docker).

## Author

- **ax-bzh** - *Maintainer*

## Links

- [Docker Documentation](https://docs.docker.com/)
- [Docker Security Best Practices](https://docs.docker.com/engine/security/)
- [AppArmor Documentation](https://wiki.ubuntu.com/AppArmor)

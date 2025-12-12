# Caldera Installation Scripts

Automated deployment scripts for MITRE Caldera C2 Framework with Nginx reverse proxy integration.

## Version 1.4.0

### Features

- **One-command deployment** on fresh Ubuntu servers (22.04/24.04)
- **HTTPS endpoint** with self-signed SSL certificates (10-year validity)
- **CORS-enabled Nginx reverse proxy** for cross-origin requests
- **Systemd auto-start** configuration for both Nginx and Caldera
- **Smart detection** - works on both fresh installs and existing installations
- **Node.js + Vue.js** - Automatically builds Magma frontend
- **Multiple agent communication ports** - 80, 443, 8888

## Quick Start

### Fresh Installation

```bash
wget -qO- https://raw.githubusercontent.com/x3m-ai/caldera-installation/main/start-caldera.sh | sudo bash
```

Or download and run locally:

```bash
wget https://raw.githubusercontent.com/x3m-ai/caldera-installation/main/start-caldera.sh
sudo bash start-caldera.sh
```

## What Gets Installed

1. **Caldera C2 Framework** at `/opt/caldera`
2. **Nginx HTTPS proxy** on ports 443 and 80
3. **SSL certificate** at `/etc/nginx/ssl/caldera.crt` (10 years validity)
4. **Systemd services** for auto-start on boot
5. **Firewall rules** (UFW) for ports 80, 443, 8888, SSH
6. **Node.js + npm** for frontend build
7. **Magma frontend** built and ready

## Agent Communication

Agents can connect using:
- `http://SERVER_IP:8888` - Direct HTTP to Caldera
- `https://SERVER_IP:443` - HTTPS via Nginx proxy (with SSL)
- `http://SERVER_IP:80` - HTTP via Nginx proxy

## Testing

Test the installation:

```bash
# Health check
curl -k https://SERVER_IP/nginx-health

# API test (with default key)
curl -k https://SERVER_IP/api/v2/agents -H 'KEY: ADMIN123'

# Check services
systemctl status caldera nginx
```

## Documentation

- [instructions-todo.md](instructions-todo.md) - Complete testing guide
- [start-caldera.sh](start-caldera.sh) - Main deployment script

## Changelog

### v1.4.0 (2025-12-12)
- ✅ Fixed bug in `check_existing_installation` (return code)
- ✅ Added Node.js installation and Magma frontend build
- ✅ Nginx proxy on port 80 and 443 (full proxy, not just /api/)
- ✅ Opened port 8888 in firewall for direct agent communication
- ✅ Agents can now use ports 80, 443, 8888

### v1.3.0
- Clean verbose output with colors
- Step separators for each deployment phase
- Structured logging

## License

MIT

## Author

x3m-ai / Merlino Team

<!-- markdownlint-disable MD041 -->
This guide covers basic configuration and setup after installing immich using the Debian packages.

## Initial Setup

After installation, you need to configure the services before immich can run properly.

### 1. Database Setup

Create a PostgreSQL user and database for immich:

```bash
 # Generate a secure password
 password=$(openssl rand -base64 32)
 echo "Generated password is: ${password}"
 
 # Create the database user and database
 echo "create role immich with login superuser password '$password';" | sudo -u postgres psql
 echo "create database immich;" | sudo -u postgres psql
 echo "grant all privileges on database immich to immich;" | sudo -u postgres psql
```

⚠️ **Warning**: This creates a superuser to allow immich to initialize the detected vectoring extension and manage backups. For enhanced security, you may want to reduce privileges but you need to manage backups and [managing the extensions](https://docs.immich.app/administration/postgres-standalone/#without-superuser-permission) yourself.

### 2. Configure Database Credentials

Edit the immich server configuration file:

```bash
sudo nano /etc/immich/server.env
```

Update the database settings with your credentials:

```env
# Database connection
DB_USERNAME=immich
DB_PASSWORD=your-generated-password-here
DB_DATABASE_NAME=immich
```

### 3. Start the Services

Restart the immich-server service to apply the configuration:

```bash
sudo systemctl restart immich-server.service
```

Check the status of all immich services:

```bash
systemctl status immich-server.service
systemctl status immich-machine-learning.service
```

If there are issues, check the logs:

```bash
journalctl -u immich-server.service
journalctl -u immich-machine-learning.service
```

## Basic Configuration

### Configuration Files

All configuration files are located in `/etc/immich/`:

- `/etc/immich/server.env` - Main server configuration (including credentials to postgresql and redis)
- `/etc/immich/machine-learning.env` - Machine learning service settings

Each file contains detailed comments and links to help you understand the available options.

By default, immich stores your media files in: `/var/lib/immich/data`. This is where your photos, videos, and other uploaded content will be stored.

By default, the web interface is accessible at: `http://localhost:2283`

### Network Configuration

#### Using a Reverse Proxy

For production use it's strongly recommended to use a reverse proxy with TLS/HTTPS. For detailed reverse proxy configuration examples see the [Official Immich Reverse Proxy Documentation](https://docs.immich.app/administration/reverse-proxy).

#### Allow Access from Local Network

To access immich from other devices on your network, update the host setting in `/etc/immich/server.env`:

```env
IMMICH_HOST=0.0.0.0
```

⚠️ **Warning**: This allows immich to be accessed from your entire network.

Restart the service after making changes:

```bash
sudo systemctl restart immich-server.service
```

You can now access immich at `http://<your-server-ip>:2283` from any device on your network.

### Service Management

#### Start/Stop/Restart Services

```bash
# Start services
sudo systemctl start immich-server.service
sudo systemctl start immich-machine-learning.service

# Stop services
sudo systemctl stop immich-server.service
sudo systemctl stop immich-machine-learning.service

# Restart services
sudo systemctl restart immich-server.service
sudo systemctl restart immich-machine-learning.service
```

#### View Service Status and Logs

```bash
# Check service status
systemctl status immich-server.service

# View recent logs
journalctl -u immich-server.service -n 50

# Follow logs in real-time
journalctl -u immich-server.service -f
```

## Advanced Configuration

### Modifying Systemd Units

Any changes to systemd units should be made with `systemctl edit`:

```bash
sudo systemctl edit immich-server.service
```

This creates an override file in `/etc/systemd/system/immich-server.service.d/override.conf` that won't be overwritten during package updates.

After making changes, reload systemd and restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart immich-server.service
```

## Next Steps

- See [External Libraries](External-Libraries) for configuring access to media stored outside the default data directory
- See [Hardware Acceleration](Hardware-Acceleration) for GPU acceleration setup
- Visit the [Official Immich Documentation](https://docs.immich.app/) for user guides and features
- Join the community on [GitHub Discussions](https://github.com/dionysius/immich-deb/discussions) for help and tips

## Troubleshooting

### immich services fail to start in unprivileged Incus/LXC containers on Ubuntu 24.04 (noble)

Only on Ubuntu 24.04 (noble) running inside an unprivileged Incus/LXC system container, `immich-server.service` and `immich-machine-learning.service` fail to start. Systemd reports a namespace setup failure (`status=226/NAMESPACE`), so the application never runs.

The hardened systemd units set `PrivateIPC=true`, which makes systemd put the service in its own IPC namespace. Under an unprivileged noble container, that namespace can't be created, so unit startup fails. This is an environment limitation, not a packaging bug.

The solution is either to upgrade to a newer LTS or use `systemctl edit <name>.service` to make an override:
```
[Service]
PrivateIPC=false
```

Followed by a `systemctl daemon-reload`.
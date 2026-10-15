<!-- markdownlint-disable MD041 -->
This guide covers the initial configuration after installing the immich Debian packages.

## Initial Setup

Before immich can run, configure the `immich-server` service — at minimum its PostgreSQL credentials. The machine-learning service works out of the box. It helps to know where configuration lives first.

### Configuration Files

Configuration is split into two layers. Both are managed with `ucf`, so your edits survive package upgrades through a three-way merge.

**Immich application settings** live in `/etc/immich/`:

- `/etc/immich/server.env` - Main server configuration, including PostgreSQL and Redis credentials
- `/etc/immich/machine-learning.env` - Machine learning service settings

**Runtime environment** lives in `/etc/default/` and is read by the systemd units for process-level settings — not immich variables:

- `/etc/default/immich-server` - Timezone (`TZ`), Node.js options, optional `mimalloc` preload
- `/etc/default/immich-machine-learning` - Hardware acceleration `DEVICE`, `uv`/Python settings (see [Hardware Acceleration](Hardware-Acceleration))

Each file contains detailed comments and links to help you understand the available options. Set immich's own variables only in the `/etc/immich/*.env` files.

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

> [!WARNING]
> This creates a superuser so immich can initialize the vector extension and manage backups. For tighter security you can reduce its privileges, but then you must manage backups and [the extensions](https://docs.immich.app/administration/postgres-standalone/#without-superuser-permission) yourself.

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
sudo journalctl -u immich-server.service
sudo journalctl -u immich-machine-learning.service
```

Once running, immich serves its web interface at `http://localhost:2283` and stores uploaded media in `/var/lib/immich/data`.

## Basic Configuration

### Network Access

For production use, put immich behind a reverse proxy with TLS/HTTPS — see the [Official Immich Reverse Proxy Documentation](https://docs.immich.app/administration/reverse-proxy) for examples.

By default immich listens on localhost only. To reach it from other devices on your network, set the host in `/etc/immich/server.env`:

```env
IMMICH_HOST=0.0.0.0
```

> [!WARNING]
> This exposes immich to your entire network.

Restart the service to apply, after which it is reachable at `http://<your-server-ip>:2283`:

```bash
sudo systemctl restart immich-server.service
```

### Service Management

Start, stop, or restart the services:

```bash
sudo systemctl start immich-server.service immich-machine-learning.service
sudo systemctl stop immich-server.service immich-machine-learning.service
sudo systemctl restart immich-server.service immich-machine-learning.service
```

Check status and view logs:

```bash
systemctl status immich-server.service

sudo journalctl -u immich-server.service -n 50   # recent logs
sudo journalctl -u immich-server.service -f      # follow live
```

## Advanced Configuration

### Administrative Commands

The `immich-admin` command runs immich's server-side admin tasks — such as resetting the admin password:

```bash
# List available admin commands
sudo immich-admin --help
```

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

### Debugging systemd sandbox restrictions

The immich services run under extensive systemd hardening (`ProtectSystem`, `DeviceAllow`, `RestrictFileSystems`, `PrivateTmp`, syscall filtering, ...). This can block access to hardware devices ([Hardware Acceleration](Hardware-Acceleration)), mounted paths, or network filesystems ([External Libraries](External-Libraries)) even when ownership and permissions look correct — so a check that passes from a normal shell can still fail inside the service.

Pin down which directive is responsible by loosening restrictions one at a time in a drop-in and watching the journal (use `immich-server` or `immich-machine-learning` as appropriate):

```bash
sudo systemctl edit immich-server.service
```

```ini
[Service]
# Clear a list directive, or turn a toggle off — one at a time.
RestrictFileSystems=
#DeviceAllow=
#PrivateDevices=no
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart immich-server.service
sudo journalctl -u immich-server.service -f
```

If the service works with a directive loosened, that one was the cause. Restore the unit when done:

```bash
sudo systemctl revert immich-server.service
sudo systemctl daemon-reload
```

> [!NOTE]
> Assigning an empty value resets a list directive (`ReadWritePaths=`, `DeviceAllow=`, `RestrictFileSystems=`, `SystemCallFilter=`, ...), clearing what the unit set. Boolean toggles (`ProtectSystem=`, `PrivateDevices=`, `ProtectHome=`) instead need their off value, e.g. `PrivateDevices=no`.

For an interactive shell with those exact restrictions, point `ExecStart` at a listener on a local port and connect to it — the services share the host network, so a `127.0.0.1` port is reachable. This needs `socat` (`sudo apt install socat`):

```bash
sudo systemctl edit immich-server.service
```

```ini
[Service]
Type=exec
ExecStart=
ExecStart=/usr/bin/socat TCP-LISTEN:5555,bind=127.0.0.1,reuseaddr EXEC:/bin/bash,pty,stderr
```

```bash
sudo systemctl daemon-reload
sudo systemctl start immich-server.service
socat -,raw,echo=0 TCP:127.0.0.1:5555
```

The shell runs as `immich` under the full sandbox, so every check behaves as it would for the service. Restore the unit with `sudo systemctl revert immich-server.service` (then `daemon-reload`) when done.

> [!WARNING]
> This opens an unauthenticated `immich` shell on `127.0.0.1:5555` that any local user can reach. Keep it bound to localhost and tear it down as soon as you're finished.

### immich services fail to start in unprivileged Incus/LXC containers on Ubuntu 24.04 (noble)

Only on Ubuntu 24.04 (noble) running inside an unprivileged Incus/LXC system container, `immich-server.service` and `immich-machine-learning.service` fail to start. Systemd reports a namespace setup failure (`status=226/NAMESPACE`), so the application never runs.

The hardened systemd units set `PrivateIPC=true`, which makes systemd put the service in its own IPC namespace. Under an unprivileged noble container, that namespace can't be created, so unit startup fails. This is an environment limitation, not a packaging bug.

The solution is either to upgrade to a newer LTS or use `systemctl edit <name>.service` to make an override:

```ini
[Service]
PrivateIPC=false
```

Followed by a `systemctl daemon-reload`.

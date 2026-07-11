<!-- markdownlint-disable MD041 -->
This guide covers how to configure immich to access media files stored outside the default data directory.

## Overview

In general, external media can be added in any way you prefer. The key requirements are:

1. The folders must be accessible by the immich user
2. The `immich-server` service needs `ReadWritePaths=` entries for those locations in its systemd configuration if they are outside of `/var/lib/immich`

> [!TIP]
> Keep the structure in `/var/lib/immich/data` as-is — `immich` owns this folder and its structure; only remap it (e.g. for backup purposes). Placing external media alongside it (e.g. `/var/lib/immich/external`) should be fine.

Once the directories are accessible to the service, you can add them as external libraries in the Immich web interface. For detailed information on using external libraries, refer to the [Official Immich Documentation](https://docs.immich.app/features/libraries).

## Common Scenarios

You may want to store your media on external storage for various reasons:

- Using a separate drive with more storage capacity
- Keeping existing photo libraries in their current locations
- Using network-attached storage (NAS)
- Mounted from containerization or virtualization systems

## Granting Access to External Directories

The `immich-server` service runs with `ProtectSystem=strict`, which makes the whole filesystem read-only except for a few explicitly allowed paths.

When Immich tries to access directories outside `/var/lib/immich`, it will fail with an error like:

```text
EROFS: read-only file system, open '/mnt/data/library/.immich'
```

This happens because systemd's sandboxing blocks write access to external directories, even if they're accessible via symlinks from within the allowed locations.

### Option 1: Using ReadWritePaths

You need to explicitly grant write access to external directories using the `ReadWritePaths=` directive.

1. Use `systemctl edit` to create an override configuration:

   ```bash
   sudo systemctl edit immich-server.service
   ```

2. Add the following configuration, replacing the paths with your actual directories:

   ```ini
   [Service]
   # Allow write access to external directories
   ReadWritePaths=/mnt/data
   ReadWritePaths=/mnt/photos
   ```

3. After saving the override file, reload systemd and restart the service:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart immich-server.service
   ```

### Option 2: Using Bind Mounts

Instead of granting access to external paths, you can use systemd bind mounts to make external directories appear inside your data directory. Because systemd mounts them before applying `ProtectSystem=strict`, no `ReadWritePaths=` entries are needed.

1. Use `systemctl edit` to create an override configuration:

   ```bash
   sudo systemctl edit immich-server.service
   ```

2. Add bind mount directives:

   ```ini
   [Service]
   # Bind mount external directories
   BindPaths=/mnt/data/library:/var/lib/immich/data/library
   BindPaths=/mnt/photos/vacation:/var/lib/immich/external/vacation
   ```

3. Reload systemd and restart the service:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart immich-server.service
   ```

## Using Symlinks

If you prefer to use symlinks to point to external storage:

1. Create the symlinks:

   ```bash
   sudo -u immich -- ln -s /mnt/data/library /var/lib/immich/data/library
   sudo -u immich -- ln -s /mnt/photos/vacation /var/lib/immich/external/vacation
   ```

2. Follow **Option 1** above to grant the service access to the symlink targets (`/mnt/data/library`, `/mnt/photos/vacation`)

## Network Shares (NFS / CIFS / SMB)

Beyond path permissions, the service also restricts which filesystem types it may touch via `RestrictFileSystems=@basic-api @common-block`. Those sets only cover local block-device and API filesystems, not network mounts, so scanning a network share fails with `EPERM: operation not permitted, scandir` even when `ReadWritePaths`/`BindPaths` and Unix permissions are correct.

1. Use `systemctl edit` to create an override configuration:

   ```bash
   sudo systemctl edit immich-server.service
   ```

2. Add file systems to the directive to additionally allow:

   ```ini
   [Service]
   # Allow access to mounted network shares
   RestrictFileSystems=@network
   # or explicit
   #RestrictFileSystems=nfs cifs ...
   ```

   `RestrictFileSystems=` is additive, so the line above extends the existing allow-list. You can list the filesystems known to your system with `systemd-analyze filesystems`.

3. Reload systemd and restart the service:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart immich-server.service
   ```

> [!NOTE]
> This still has to be combined with a `ReadWritePaths=` or `BindPaths=` entry for the mount (see above).

## Troubleshooting

### Permission Denied Errors

If you see permission errors, ensure:

1. The immich user has read/write permissions on the external directories:

   ```bash
   sudo chown -R immich:immich /mnt/data/photos
   ```

2. The systemd override is correctly configured with `ReadWritePaths=` or `BindPaths=`

If access still fails with correct permissions and overrides in place, the systemd sandbox itself may be blocking it — see [Debugging systemd sandbox restrictions](Configuration#debugging-systemd-sandbox-restrictions) to find the responsible directive.

### Verifying Configuration

After configuring external access, verify the service starts correctly:

```bash
# Check service status
systemctl status immich-server.service

# Check for errors in logs
sudo journalctl -u immich-server.service -n 50
```

### Testing Access

You can test if the external directory is accessible by the service:

1. Try to create a test file in the external directory as the immich user:

   ```bash
   sudo -u immich -- touch /mnt/data/photos/test.txt
   ```

2. If this fails, check directory permissions and ownership

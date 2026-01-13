general configuration options

## Advanced Configuration

### Additional media files outside `/var/lib/immich`

You may encounter issues if your media storage uses symlinks to directories outside the main data directory. This is due the default systemd service has some basic security harding enabled.

#### The problem

The `immich-service` systemd service has `ProtectSystem=strict` by default enabled, the service will only have write access to explicitly allowed paths. This security feature makes the entire filesystem read-only by default, except for specific directories.

When Immich tries to access symlinked directories during startup (e.g., `/var/lib/immich/data/library -> /mnt/data/library`), it will fail with an error like:

```
EROFS: read-only file system, open '/var/lib/immich/data/library/.immich'
```

This happens because systemd's sandboxing blocks write access to the symlink target (`/mnt/data/library`) even though the symlink itself is in an allowed location.

#### The solution

You need to explicitly grant write access to the symlink target directories using the `ReadWritePaths=` directive.

Use `systemctl edit` to create an override configuration:

```bash
sudo systemctl edit immich-server.service
```

This will open an editor. Add the following configuration, replacing the paths with your actual symlink targets:

```ini
[Service]
# Allow write access to symlinked directories
ReadWritePaths=/mnt/data
```

After saving the override file, reload systemd and restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart immich-server.service
```

#### Alternative: Bind Mounts

Instead of symlinks, you can use systemd bind mounts to make external directories appear inside your data directory:

```ini
[Service]
# Bind mount external directory into data folder
BindPaths=/mnt/data/library:/var/lib/immich/data/library
BindPaths=/mnt/data/profile:/var/lib/immich/data/profile
```

This approach works seamlessly with `ProtectSystem=strict` without requiring `ReadWritePaths=` directives, as systemd handles the mounting before applying the protection.

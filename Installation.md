<!-- markdownlint-disable MD041 -->
This guide covers the installation of immich using the Debian packages from [apt.crunchy.run](https://apt.crunchy.run/immich/). Please read the important warnings posted there.

## Prerequisites

Before installing immich, ensure you have:

- A Debian-based system (Debian stable or Ubuntu LTS)
- Root or sudo access
- NodeJS from [nodesource](https://downloads.nodesource.com/#debian) (required for immich-server and immich-cli)
- Optionally the [Postgresql Apt repository](#postgresql-apt-repository) (sometimes required depending on your distro)

## Quick Installation (All-in-One)

The all-in-one package pulls in every component and dependency in one step:

```bash
# Install curl if not already available
sudo apt install curl

# Install NodeJS from nodesource
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo bash -

# Install the APT repository and immich
curl -fsSL https://apt.crunchy.run/immich/install.sh | sudo bash -
sudo apt install immich
```

This will install:

- `immich-server` - The main immich server
- `immich-machine-learning` - Machine learning service for facial recognition and smart search
- `immich-db-reqs` - PostgreSQL with the VectorChord extension
- `redis-server` - Redis for caching

> [!NOTE]
> To set up the APT repository by hand instead of running `install.sh`, follow the instructions on the [APT repository page](https://apt.crunchy.run/immich/).

## Advanced Installation Options

For a fine-grained setup, install only the components you need:

```bash
# Core server components
sudo apt install immich-server redis-server

# Database requirements (PostgreSQL with the VectorChord extension)
sudo apt install immich-db-reqs

# Machine learning service
sudo apt install immich-machine-learning

# Command-line interface
sudo apt install immich-cli
```

> [!IMPORTANT]
> The `immich-db-reqs` package automatically enables vectorchord for postgresql. Don't use if you want to manually manage postgresql or its extensions.

### All-in-One without Database Auto-Configuration

To manage PostgreSQL yourself while still using the all-in-one `immich` package, install it without its recommended packages:

```bash
sudo apt install --no-install-recommends immich
```

This skips Redis and the automatic PostgreSQL setup that `immich-db-reqs` would otherwise pull in.

### PostgreSQL Apt repository

The [PostgreSQL Apt repository](https://wiki.postgresql.org/wiki/Apt) is usually optional. It's useful if you want a newer PostgreSQL version than your system provides, and becomes necessary if your system doesn't meet the minimum version requirements for extensions (apt will complain about unmet dependencies in this case).

The VectorChord postgresql extension is already provided by this project's apt repository.

immich requires [specific version ranges](https://docs.immich.app/administration/postgres-standalone/#prerequisites) for PostgreSQL and its extensions.

## Post-Installation

After installation:

- Configuration files are located in `/etc/immich/`
- The data folder is at `/var/lib/immich/data`

**Next step:** See the [Configuration](Configuration) page for initial setup and customization.

## Alternative Installation Methods

### Download Pre-built Packages

You can download pre-built packages from the [releases section](https://github.com/dionysius/immich-deb/releases) and install manually:

```bash
sudo dpkg -i immich_*.deb
sudo apt install -f  # Install any missing dependencies
```

## Troubleshooting

### VectorChord cannot be automatically configured

> immich-db-reqs: cannot automatically enable vchord for postgresql-$pgver: shared_preload_libraries is already configured elsewhere. Manual intervention required to add 'vchord' to shared_preload_libraries.

`immich-db-reqs` found an existing `shared_preload_libraries` setting in your PostgreSQL configuration and left it untouched to avoid breaking your setup. Add `vchord` to that setting yourself, and remove it again when uninstalling.

### Unmet dependencies on installation

If you encounter an error like the following, it means your system doesn't provide recent enough versions of the required PostgreSQL extensions. Follow [PostgreSQL Apt repository](#postgresql-apt-repository) to resolve this.

```bash
The following packages have unmet dependencies:
 immich-db-reqs : Depends: postgresql-pgvector (>= 0.7) but it is not installable or
                           postgresql-XX-pgvector (>= 0.7) but it is not installable or
                           ...
E: Unable to correct problems, you have held broken packages.
```

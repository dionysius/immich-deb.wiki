<!-- markdownlint-disable MD041 -->
This guide covers the installation of immich using the Debian packages from [apt.crunchy.run](https://apt.crunchy.run/immich/). Please read the important warnings posted there.

## Prerequisites

Before installing immich, ensure you have:

- A Debian-based system (Debian stable or Ubuntu LTS)
- Root or sudo access
- NodeJS from [nodesource](https://downloads.nodesource.com/#debian) (required for immich-server and immich-cli)
- Optionally the [Postgresql Apt repository](#postgresql-apt-repository) (sometimes required depending on your distro)

## Quick Installation (All-in-One)

The easiest way to install immich is using the all-in-one package which installs all components and dependencies:

```bash
# Install curl if not already available
sudo apt-get install curl

# Install NodeJS from nodesource
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo bash -

# Install the APT repository and immich
curl -fsSL https://apt.crunchy.run/immich/install.sh | sudo bash -
sudo apt-get install immich
```

This will install:

- `immich-server` - The main immich server
- `immich-machine-learning` - Machine learning service for facial recognition and smart search
- `immich-db-reqs` - PostgreSQL with vectorchord extension
- `redis-server` - Redis for caching

## Manual Repository Setup

If you prefer to manually set up the repository please follow the instructions on the APT repository.

## Advanced Installation Options

For a more fine-grained installation, you can install components separately.

Install only what you need:

```bash
# Core server components
sudo apt install immich-server redis-server

# Database requirements (PostgreSQL with vectorchord)
sudo apt install immich-db-reqs

# Machine learning service
sudo apt install immich-machine-learning

# Command-line interface
sudo apt install immich-cli
```

### All-in-One without Database Auto-Configuration

If you want to manually manage PostgreSQL but still use the all-in-one immich package, install the all-in-one package without recommended packages:

```bash
sudo apt install --no-install-recommends immich
```

This skips the installation of Redis as well as the automatic PostgreSQL dependencies and configuration that `immich-db-reqs` provides.

### PostgreSQL Apt repository

The [PostgreSQL Apt repository](https://wiki.postgresql.org/wiki/Apt) is usually optional. It's useful if you want a newer PostgreSQL version than your system provides, and becomes necessary if your system doesn't meet the minimum version requirements for extensions (apt will complain about unmet dependencies in this case).

The **VectorChord** postgresql extension is already provided by this project's apt repository.

immich requires [specific version ranges](https://docs.immich.app/administration/postgres-standalone/#prerequisites) for PostgreSQL and its extensions.

## Post-Installation

After installation:

1. Configuration files are located in `/etc/immich/`
2. The data folder is at `/var/lib/immich/data`

**Next step:** See the [Configuration](Configuration) page for initial setup and customization.

## Alternative Installation Methods

### Download Pre-built Packages

You can download pre-built packages from the [releases section](https://github.com/dionysius/immich-deb/releases) and install manually:

```bash
sudo dpkg -i immich_*.deb
sudo apt-get install -f  # Install any missing dependencies
```

## Troubleshooting

### VectorChord cannot be automatically configured

> immich-db-reqs: cannot automatically enable vchord for postgresql-$pgver: shared_preload_libraries is already configured elsewhere. Manual intervention required to add 'vchord' to shared_preload_libraries.

This message means `immich-db-reqs` found an existing `shared_preload_libraries` setting in your PostgreSQL configuration and skipped modifying it to avoid breaking your setup. You need to manually add `vchord` to `shared_preload_libraries` in your PostgreSQL configuration, and remove it again when uninstalling.

### Unmet dependencies on installation

If you encounter the following error, it means your system doesn't provide recent enough versions of the required PostgreSQL extensions. Follow [PostgreSQL Apt repository](#postgresql-apt-repository) to resolve this.

```bash
The following packages have unmet dependencies:
 immich-db-reqs : Depends: postgresql-pgvector (>= 0.7) but it is not installable or
                           postgresql-18-pgvector (>= 0.7) but it is not installable or
                           postgresql-17-pgvector (>= 0.7) but it is not installable or
                           postgresql-16-pgvector (>= 0.7) but it is not going to be installed
E: Unable to correct problems, you have held broken packages.
```

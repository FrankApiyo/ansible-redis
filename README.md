# Redis

This role builds Redis from source, installs it and sets up backups. It supports Ubuntu 22.04, 24.04 and 26.04.

## Depends on

Install these roles before you use this role. `meta/main.yml` does not list them.

- [DavidWittman.redis](https://github.com/DavidWittman/ansible-redis) 1.2.12. This role calls its task files directly.
- [onaio.gpg-import](https://github.com/onaio/ansible-gpg-import)
- [onaio.backup](https://github.com/onaio/ansible-backup)

`molecule/default/requirements.yml` has the versions that CI tests.

## Build

The role installs `g++`, because Redis 8 needs a C++ compiler. It builds only the Redis server, not the bundled modules.

To install from a local tarball, copy the tarball to the host and set `redis_download_url` to its `file://` URL. With ansible-core 2.19 and later, `redis_tarball` does not work, because DavidWittman.redis 1.2.12 uses it as a condition.

## Upgrades

When `redis_version` is not the installed version, the role builds the new version, stages it and then moves the binaries into place. If the build or the install fails, the old version stays installed and running.

The role restarts Redis when the binary of the running server was replaced. This includes a re-run after a run that stopped before the restart.

The role does not install a version older than the installed one, because Redis cannot read data that a newer version wrote. To install it anyway, set `redis_allow_downgrade: true`.

## Backup

The default configuration is to enable Redis backup. To disable it, set `redis_backup_enabled: false`.

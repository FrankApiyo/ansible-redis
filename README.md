# Redis

By default, this role builds Redis from source, installs it and sets up backups. Set `redis_version` to the release to install. It supports Ubuntu 22.04, 24.04 and 26.04.

## Depends on

Install these roles before you use this role. `meta/main.yml` does not list them.

- [DavidWittman.redis](https://github.com/DavidWittman/ansible-redis) 1.2.12. This role calls its task files directly.
- [onaio.gpg-import](https://github.com/onaio/ansible-gpg-import)
- [onaio.backup](https://github.com/onaio/ansible-backup). CI uses revision `ea30b618c6a411db2f08b2430c91334070c1adf8`.

`molecule/default/requirements.yml` has the versions that CI tests.

## Build

The role installs `g++`, because Redis 8.0 to 8.6 build a C++ library. It builds and installs Redis from `src`, without the bundled modules. From Redis 8.10, a plain `make` builds the modules, and from Redis 8.12 the top-level `make install` does too. CI tests an upgrade from Redis 8.2.1 to 8.10.2.

With ansible-core 2.19 and later, `redis_tarball` does not work. DavidWittman.redis 1.2.12 uses its path as a `when` condition, and ansible-core 2.19 and later stop when a condition is not a boolean. To install from a local tarball, copy it to the host and set `redis_download_url` to its `file://` URL. The tarball must unpack to `redis-<redis_version>/`. `redis_checksum` still applies.

## Upgrades

When `redis_version` is not the installed version, the role builds the new version, stages it and then moves the binaries into place. If the build or the install fails, the old version stays installed and running.

When `redis_as_service` is true and systemd runs Redis, the role restarts Redis if the binary of the running server was replaced. This includes a re-run after a run that stopped before the restart. When `redis_sentinel` is true, the role restarts `sentinel_<redis_sentinel_port>` instead. When `redis_as_service` is false, restart Redis yourself after an upgrade. Without systemd, the role restarts Redis only in the run that installs the new version.

In check mode, the role does not extract the Redis source. When the source of `redis_version` is not on the host, the role ignores the errors of the tasks in DavidWittman.redis `tasks/install.yml`. The compile and install tasks in that file fail, because their working directory does not exist. Ansible cannot ignore errors for only some of the tasks in an imported file.

The role does not install a version older than the installed one, because an older Redis cannot always read data that a newer Redis wrote. To install it anyway, set `redis_allow_downgrade: true`. The role does not do this check when `redis_version` is not a numeric version.

## Tags

- `redis` runs all tasks except the backup tasks.
- `install` downloads, builds and installs Redis. When `redis_install_from_source` is false, it installs the Redis package. On a host that has no Redis service yet, also run `config`, because the restart after the install needs the service.
- `download` downloads and extracts the Redis source.
- `config` configures and starts Redis or Sentinel.
- `backup` runs the backup tasks. `gpg-import` runs only the import of the backup GPG keys.

## Backup

The default configuration is to enable Redis backup. To disable it, set `redis_backup_enabled: false`.

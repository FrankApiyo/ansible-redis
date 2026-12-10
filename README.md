# Redis

By default, this role builds Redis from source, installs it and sets up backups. Set `redis_version` to the release to install. It supports Ubuntu 22.04, 24.04 and 26.04.

## Depends on

Install these roles before you use this role. `meta/main.yml` does not list them.

- [DavidWittman.redis](https://github.com/DavidWittman/ansible-redis) 1.2.12. This role calls its task files directly.
- [onaio.gpg-import](https://github.com/onaio/ansible-gpg-import)
- [onaio.backup](https://github.com/onaio/ansible-backup)

`molecule/default/requirements.yml` has the versions that CI tests.

## Build

The role installs `g++`, because Redis 8.0 to 8.6 build a C++ library. It builds Redis without the bundled modules.

With ansible-core 2.19 and later, `redis_tarball` does not work. DavidWittman.redis 1.2.12 uses its path as a `when` condition, and ansible-core 2.19 and later stop when a condition is not a boolean. To install from a local tarball, copy it to the host and set `redis_download_url` to its `file://` URL. The tarball must unpack to `redis-<redis_version>/`. `redis_checksum` still applies.

## Upgrades

When `redis_version` is not the installed version, the role builds the new version, stages it and then moves the binaries into place. If the build or the install fails, the old version stays installed and running.

When systemd runs Redis, the role restarts Redis if the binary of the running server was replaced. This includes a re-run after a run that stopped before the restart. When `redis_sentinel` is true, the role restarts `sentinel_<redis_sentinel_port>` instead.

In check mode, the role does not extract the source of a new `redis_version`. It then ignores the errors of the DavidWittman.redis install tasks only, because their working directory does not exist.

The role does not install a version older than the installed one, because an older Redis might not read data that a newer Redis wrote. To install it anyway, set `redis_allow_downgrade: true`. The role does not do this check when `redis_version` is not a numeric version.

## Backup

The default configuration is to enable Redis backup. To disable it, set `redis_backup_enabled: false`.

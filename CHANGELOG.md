# Changelog

All notable changes to this role are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.0] - 2027-01-02

### Added

- `folianto_native_package_checksum`: checksum of a downloaded package. Without it, downloads
  from a GitHub release after 0.13.0 are compared with the `SHA256SUMS` of the release.
- `folianto_setup_code`: the code that the setup page of newer Folianto versions asks for.
- `folianto_ldap_sync_max_disabled_percent`: when the re-check of LDAP users stops instead of
  disabling many of them at once (Folianto 0.14.0).
- `folianto_trusted_proxies`: the reverse proxies whose forwarding headers Folianto believes. The
  role sets it by itself for the bundled Caddy and for the nginx or Apache site it writes.

### Changed

- **Breaking:** `folianto_version` defaults to 0.14.0. Read its
  [release notes](https://github.com/tak289/folianto/releases/tag/v0.14.0) before you update: it
  needs an audience for OAuth, believes only known reverse proxies and asks for a code at the
  first setup.
- **Breaking:** the bundled Caddy listens on 127.0.0.1 only while the site address is plain HTTP
  (the default `:80`), because passwords would cross the network in clear text. Use a DNS name as
  `folianto_webserver_site_address` for HTTPS, or set `folianto_webserver_bind_address: 0.0.0.0`
  to keep plain HTTP on the network.
- `folianto_cookie_secure` is empty by default: `true` when `folianto_public_url` starts with
  `https://`, otherwise left to Folianto.
- The nginx and Apache sites replace `X-Forwarded-For` instead of adding to what the client sent.
- `folianto_webserver_bind_address` also applies to Caddy on the host network.

### Security

- The LDAP bind password is marked as secret, so Ansible no longer shows it in verbose output.

## [0.2.0] - 2026-12-21

### Added

- Ubuntu 26.04 (resolute) in the Galaxy metadata.
- LDAP login: `folianto_ldap_*` variables for every `FOLIANTO_LDAP_*` setting of Folianto
  0.11.0 (server, TLS and private CA, service account, user and group search, required and
  administrator group, group synchronisation). The CA certificates are written to
  `ldap-ca.pem` next to `folianto.env`, and the role checks the LDAP variables before it runs.

### Changed

- `folianto_version` defaults to 0.11.1.
- `folianto_podman_compose_provider` defaults to empty: `podman-compose`, or `docker-compose`
  on openSUSE Leap 16, which has no podman-compose package.
- If Folianto fails to start, the role shows the units' journal (and the container states).

### Fixed

- Check mode of the native install: python3-debian for the apt source, and no package install
  from an OBS repository that is not added yet.
- Apache proxy modules on openSUSE, which has no `apachectl` for `apache2_module`: enabled
  with SUSE's `a2enmod`.
- Rootless Podman: the Compose unit sets `XDG_RUNTIME_DIR` and `XDG_CONFIG_HOME` itself, as
  the user manager may carry another user's values from `/etc/environment`.

## [0.1.2] - 2026-12-21

### Added

- `folianto_extra_hosts`: extra `/etc/hosts` entries for the Folianto containers, for example
  to reach a service on the host under its own name with rootless Podman and pasta.

## [0.1.1] - 2026-12-21

### Fixed

- Check mode (`--check`) on a fresh host: a service user, package file, systemd unit or
  Compose that the run would create no longer stops the dry run.
- Rootless Podman with podman-compose 1.1 or newer: containers no longer share a pod, which
  ruled out the user namespace mapping, so only PostgreSQL started.
- The systemd unit fails when containers could not start, even if Compose exits with 0.
- `--diff` no longer shows the database password from folianto.env and postgres.env.

### Changed

- Molecule runs every scenario in check mode before converging.

## [0.1.0] - 2026-12-21

### Added

- Container installation with Podman (rootful or rootless under a service user) or Docker,
  managed by a systemd unit running Compose.
- Bundled PostgreSQL with pgvector and configurable settings, or an external database.
- Bundled Caddy as web server, or a site configuration for an existing nginx or Apache.
- Registry login for images that are not public.
- Read-only library mounts with optional SELinux relabelling.
- Native installation from the openSUSE Build Service, a GitHub release, a URL or a local
  package file, with custom data and backup folders.
- Configuration, data and backup folders following /etc/folianto, /var/lib/folianto and
  /var/backups/folianto.
- Argument validation, Molecule scenarios and CI.

[Unreleased]: https://github.com/tak289/ansible-role-folianto/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/tak289/ansible-role-folianto/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/tak289/ansible-role-folianto/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/tak289/ansible-role-folianto/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/tak289/ansible-role-folianto/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/tak289/ansible-role-folianto/releases/tag/v0.1.0

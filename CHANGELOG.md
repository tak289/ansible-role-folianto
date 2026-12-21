# Changelog

All notable changes to this role are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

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

[Unreleased]: https://github.com/tak289/ansible-role-folianto/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/tak289/ansible-role-folianto/releases/tag/v0.1.0

# Ansible Role: Folianto

[![CI](https://github.com/tak289/ansible-role-folianto/actions/workflows/ci.yml/badge.svg)](https://github.com/tak289/ansible-role-folianto/actions/workflows/ci.yml)

Installs [Folianto](https://github.com/tak289/folianto), a self-hosted library server for PDF
documents, on Linux. Two installation methods:

- **Container**: Folianto, its worker, PostgreSQL (with pgvector) and Caddy run with Docker or
  Podman Compose under a systemd unit. Podman can run rootful or rootless under a dedicated
  service user. The database and the web server can each be replaced by ones already installed
  on the host.
- **Native**: installs the `folianto` package with the system's package manager (apt, dnf,
  zypper or pacman) and enables its systemd units. Nothing else is installed: no database and
  no web server.

## Requirements

- A systemd-based distribution: Debian 12/13, Ubuntu 22.04/24.04/26.04, Rocky Linux or
  AlmaLinux 9/10, Fedora, openSUSE Leap 16 or Tumbleweed, Arch Linux.
- Ansible 2.17 or newer and the collections in [requirements.yml](requirements.yml):

  ```sh
  ansible-galaxy collection install -r requirements.yml
  ```

- Root privileges on the target (`become: true`).
- Container mode with Docker (or Podman with `folianto_podman_compose_provider:
  docker-compose`): Compose v2. An installed Docker and Compose plugin, for example docker-ce
  from docker.com, are used as they are; otherwise the role installs the distribution's
  packages, which provide Compose v2 on Debian 13, Ubuntu and Fedora. Elsewhere (for example
  Debian 12, Rocky Linux) install Docker from docker.com first, for example with
  [geerlingguy.docker](https://github.com/geerlingguy/ansible-role-docker).
- Native mode: an existing PostgreSQL server (Folianto needs the extension `vector` for semantic
  search) and x86_64.

## Role Variables

All variables, with their defaults, are in [defaults/main.yml](defaults/main.yml) and are
validated against [meta/argument_specs.yml](meta/argument_specs.yml) before the role runs. The
most important ones:

### Installation

| Variable | Default | Description |
|---|---|---|
| `folianto_install_method` | `container` | `container` or `native` |
| `folianto_version` | `0.14.0` | Image tag (container) or release (native packages from GitHub) |
| `folianto_state` | `present` | `absent` stops and removes Folianto; configuration, data and backups stay |

### Folders

| Variable | Default | Contents |
|---|---|---|
| `folianto_config_dir` | `/etc/folianto` | Configuration |
| `folianto_data_dir` | `/var/lib/folianto` | Database files and Folianto's own state |
| `folianto_backup_dir` | `/var/backups/folianto` | Backups that Folianto makes (pg_dump files) |

Back up these three folders and you have everything; the container images can be pulled again.
In container mode each service gets its own subfolder, mounted into its container:

```text
/etc/folianto/                    folianto_config_dir
├── compose.yaml                  Compose project, run by folianto-compose.service
├── postgres.env                  PostgreSQL credentials (0600)
├── folianto/folianto.env         → /etc/folianto (read-only) in the Folianto containers
├── postgres/postgresql.conf      → /etc/postgresql (read-only) in the PostgreSQL container
├── postgres/conf.d/*.conf          your own PostgreSQL settings; 50-ansible.conf is written
│                                   from folianto_postgres_settings
└── caddy/Caddyfile               → /etc/caddy in the Caddy container
/var/lib/folianto/                folianto_data_dir
├── folianto/                     → /var/lib/folianto
├── postgres/                     → /var/lib/postgresql   (folianto_postgres_data_dir)
└── caddy/                        → /data (certificates)
/var/backups/folianto/            folianto_backup_dir → /var/backups/folianto
```

To tune PostgreSQL, set `folianto_postgres_settings` (for example `shared_buffers: 512MB`) or
drop a file such as `90-local.conf` into `postgres/conf.d/`; later files win.

In native mode the package fixes the configuration file to `/etc/folianto/folianto.env`. Other
data or backup folders are passed to Folianto, and a systemd drop-in lets the sandboxed
services write to them.

### Folianto settings

| Variable | Default | Description |
|---|---|---|
| `folianto_public_url` | `""` | Public base URL, e.g. `https://folianto.example.org` |
| `folianto_cookie_secure` | `""` | Session cookie over HTTPS only; empty: `true` if the public URL starts with `https://`, otherwise decided at each login |
| `folianto_setup_code` | `""` | Code for the setup page (at least 8 characters, in Vault); empty: see below |
| `folianto_log_level`, `folianto_log_format` | `INFO`, `text` | Logging |
| `folianto_settings` | `{}` | Any other `FOLIANTO_*` setting, without prefix, e.g. `{ocr_languages: deu+eng}` |

Before it creates the first administrator, the setup page asks for a code (Folianto after
0.13.0). Set it with `folianto_setup_code`, or read the one that Folianto made up:
`folianto setup-code` in native mode, and the log of the `app` container in container mode.

Backups are made by Folianto itself. Whether and when they run is set on its administration
page; the role only provides the backup folder.

### LDAP login

Users log in to Folianto with their LDAP account, and Folianto groups named like their LDAP groups
follow the directory (library access is given to Folianto groups). Local accounts, such as the
first administrator, keep working. Needs Folianto 0.11.0 or later; the
[Folianto documentation](https://tak289.github.io/folianto/ldap/) explains logins and groups.

| Variable | Default | Description |
|---|---|---|
| `folianto_ldap_enabled` | `false` | Turn LDAP login on |
| `folianto_ldap_url` | `""` | `ldaps://host` or `ldap://host` |
| `folianto_ldap_start_tls` | `false` | StartTLS on an `ldap://` URL |
| `folianto_ldap_tls_verify` | `true` | Check the server certificate |
| `folianto_ldap_ca_cert` | `""` | PEM of a private CA; written to `ldap-ca.pem` in the configuration folder |
| `folianto_ldap_bind_dn`, `folianto_ldap_bind_password` | `""` | Service account (password in Vault); empty: anonymous search |
| `folianto_ldap_user_base` | `""` | Where users are searched (required) |
| `folianto_ldap_user_filter` | `(objectClass=inetOrgPerson)` | Which entries are users |
| `folianto_ldap_username_attribute`, `folianto_ldap_display_name_attribute` | `uid`, `cn` | Login name and display name |
| `folianto_ldap_group_base` | `""` | Where groups are searched; empty: no groups |
| `folianto_ldap_group_filter` | groupOfNames, groupOfUniqueNames or posixGroup | Which entries are groups |
| `folianto_ldap_group_name_attribute` | `cn` | Group name |
| `folianto_ldap_group_member_attribute` | `""` | `member`, `uniqueMember` or `memberUid`; empty: all three |
| `folianto_ldap_required_group` | `""` | Only its members may log in |
| `folianto_ldap_admin_group` | `""` | Its members are administrators |
| `folianto_ldap_auto_provision` | `true` | Create users on their first login |
| `folianto_ldap_sync_groups` | `true` | Groups named like LDAP groups follow the directory |
| `folianto_ldap_create_groups` | `false` | Create missing Folianto groups |
| `folianto_ldap_sync_interval_minutes` | `15` | Background re-check of LDAP users; `0`: off |
| `folianto_ldap_sync_max_disabled_percent` | `50` | The re-check disables nobody if more LDAP users than this seem to have lost access |
| `folianto_ldap_timeout_seconds` | `10` | Connect and search timeout |

```yaml
folianto_ldap_enabled: true
folianto_ldap_url: ldaps://ldap.example.org
folianto_ldap_bind_dn: cn=folianto,ou=services,dc=example,dc=org
folianto_ldap_bind_password: "{{ vault_folianto_ldap_password }}"
folianto_ldap_user_base: ou=people,dc=example,dc=org
folianto_ldap_group_base: ou=groups,dc=example,dc=org
folianto_ldap_required_group: folianto
```

In container mode Folianto must reach the LDAP server from inside its container: use a name or
address that resolves there, not `localhost`.

### Database

| Variable | Default | Description |
|---|---|---|
| `folianto_database_mode` | `container` | `container` (bundled PostgreSQL) or `external`; native mode needs `external` |
| `folianto_database_host`, `_port`, `_name`, `_user` | `localhost`, `5432`, `folianto`, `folianto` | External server |
| `folianto_database_password` | `""` | **Required.** Keep it in Ansible Vault |
| `folianto_database_url` | `""` | Full SQLAlchemy URL instead of the settings above |
| `folianto_postgres_image` | `docker.io/pgvector/pgvector:pg18-trixie` | Bundled server |
| `folianto_postgres_settings` | `{}` | PostgreSQL settings for the bundled server |

An external database on the host's loopback address (`localhost`) makes the containers use the
host network, so they reach it without opening PostgreSQL to the container network.

### Containers

| Variable | Default | Description |
|---|---|---|
| `folianto_container_engine` | `podman` | `podman` or `docker` |
| `folianto_container_engine_install` | `true` | Install the engine and Compose from the distribution |
| `folianto_container_rootless` | `false` | Rootless Podman under `folianto_user` |
| `folianto_podman_compose_provider` | `""` | `podman-compose`, or `docker-compose` talking to the Podman socket; empty: `podman-compose`, on openSUSE Leap 16 (no podman-compose package) `docker-compose` |
| `folianto_image` | `ghcr.io/tak289/folianto` | Image, tag from `folianto_image_tag` (default `folianto_version`) |
| `folianto_registry_username`, `folianto_registry_password` | `""` | Log in to `folianto_registry` (derived from the image) before pulling, e.g. a token with `read:packages` for a non-public GitHub package |
| `folianto_publish_address`, `folianto_publish_port` | `127.0.0.1`, `8000` | Where Folianto itself listens on the host |
| `folianto_libraries` | `[]` | Document folders, mounted read-only at `/libraries/NAME` |

```yaml
folianto_libraries:
  - name: manuals
    path: /srv/documents/manuals
  - name: invoices
    path: /srv/documents/invoices
    selinux_relabel: true   # adds ":z"; never on network shares or system folders
```

`folianto_extra_hosts` adds `/etc/hosts` entries to the Folianto containers. Rootless Podman
with pasta networking (the default since Podman 5) gives containers the host's own address, so
the host's name resolves to the container itself and services on the host, such as an LDAP
server, are unreachable under that name. Map the name to the host instead; TLS certificates
for that name stay valid:

```yaml
folianto_extra_hosts:
  - "ldap.example.org:host-gateway"
```

In Folianto, create a library for each mount with the path `/libraries/NAME`. Folianto only
reads these folders.

**Rootless Podman** creates the service user `folianto_user` (home `folianto_user_home`, which
holds its images and the systemd user unit), adds subordinate UID/GID ranges, enables
lingering and runs the Compose project as a systemd user service. The image's user (UID 990) is
mapped to the service user (`userns_mode: keep-id:uid=990,gid=990`, see
`folianto_container_userns`), so data and backups belong to the service user on the host, and
library folders only need to be readable by it, for example through an ACL:

```sh
setfacl -R -m u:folianto:rX /srv/documents && setfacl -R -d -m u:folianto:rX /srv/documents
```

With the bundled Caddy on ports below 1024, the role lowers
`net.ipv4.ip_unprivileged_port_start` accordingly.

In rootful mode the containers start as root, and Folianto drops to UID 990; the role creates
its data and backup folders for UID 990.

### Web server

| Variable | Default | Description |
|---|---|---|
| `folianto_webserver_mode` | `container` | `container` (Caddy), `external` or `none`; native: `external` or `none` |
| `folianto_webserver_site_address` | `:80` | Caddy site; a DNS name gets automatic HTTPS |
| `folianto_webserver_bind_address` | `""` | Host address of Caddy; empty: `0.0.0.0` with HTTPS, `127.0.0.1` with plain HTTP |
| `folianto_webserver_http_port`, `_https_port` | `80`, `443` | Host ports of Caddy |
| `folianto_webserver_vhost` | `none` | With `external`: write a site for `nginx` or `apache` |
| `folianto_webserver_server_name` | host FQDN | `server_name` / `ServerName` of that site |
| `folianto_trusted_proxies` | `[]` | Proxies whose forwarding headers Folianto believes; empty: see below |

With the default site address `:80`, Caddy serves plain HTTP and is only reachable from the host
itself. Use a DNS name to get HTTPS and serve other machines. To serve plain HTTP on the network
anyway, for example behind another proxy that handles TLS, set
`folianto_webserver_bind_address: 0.0.0.0`.

The role writes the nginx or Apache site but does not install the web server or manage
certificates; add TLS in your web server configuration and set `folianto_public_url` to the
`https://` address.

Folianto counts failed logins per client address, which it learns from the proxy's
`X-Forwarded-For` header. The role makes Folianto believe the bundled Caddy and the site it
writes. In front of containers, a web server that you configure yourself needs
`folianto_trusted_proxies`, usually with the container network, for example `["172.18.0.0/16"]`.
Use `["*"]` only when nothing else reaches Folianto and the proxy replaces the header instead of
adding to it.

### Native packages

| Variable | Default | Description |
|---|---|---|
| `folianto_native_package_source` | `obs` | `obs`, `release`, `url`, `file` or `repository` |
| `folianto_obs_repository_url` | `https://download.opensuse.org/repositories/home:/Takker:/folianto` | OBS project |
| `folianto_obs_distribution` | from facts | e.g. `Debian_13`, `xUbuntu_24.04`, `Fedora_44`, `openSUSE_Leap_16.0` |
| `folianto_native_package_checksum` | `""` | Checksum of the download for `release` and `url`, e.g. `sha256:0123...`; empty: see below |
| `folianto_native_package_state` | `present` | `latest` upgrades on every run |
| `folianto_native_services_enabled` | `true` | Enable and start `folianto.service` and `folianto-worker.service` |

`obs` adds the signed repository of the openSUSE Build Service, so updates come with the
system's updates. `release` downloads the package of `folianto_version` from the GitHub
release (also the way to go on Arch Linux, besides the AUR package `folianto-bin`).

The packages of a release are not signed. For releases after 0.13.0 the role compares the
download with the `SHA256SUMS` of the release. That finds damaged downloads, but not a release
that someone replaced as a whole; to rule that out, check the package once as described in
[Folianto's documentation](https://tak289.github.io/folianto/security/#checking-downloads) and
pin its checksum with `folianto_native_package_checksum`. `url` downloads are checked only with
that variable.

## Dependencies

None. The collections `ansible.posix` and `community.general` are required (see Requirements).

## Example Playbooks

Containers with Podman, bundled PostgreSQL and Caddy with automatic HTTPS:

```yaml
- hosts: library
  become: true
  vars:
    folianto_database_password: "{{ vault_folianto_database_password }}"
    folianto_webserver_site_address: folianto.example.org
    folianto_public_url: https://folianto.example.org
    folianto_libraries:
      - name: books
        path: /srv/books
  roles:
    - tak289.folianto
```

Rootless Podman with Compose under its own user, everything below one folder, behind an
existing reverse proxy:

```yaml
- hosts: library
  become: true
  vars:
    folianto_container_rootless: true
    folianto_user: folianto
    folianto_user_home: /srv/folianto
    folianto_config_dir: /srv/folianto/config
    folianto_data_dir: /srv/folianto/data
    folianto_backup_dir: /srv/folianto/backup
    folianto_webserver_mode: none
    folianto_database_password: "{{ vault_folianto_database_password }}"
  roles:
    - tak289.folianto
```

Docker with the PostgreSQL server and nginx already installed on the host:

```yaml
- hosts: library
  become: true
  vars:
    folianto_container_engine: docker
    folianto_database_mode: external
    folianto_database_host: localhost
    folianto_database_password: "{{ vault_folianto_database_password }}"
    folianto_webserver_mode: external
    folianto_webserver_vhost: nginx
    folianto_webserver_server_name: folianto.example.org
  roles:
    - tak289.folianto
```

Native package from the openSUSE Build Service:

```yaml
- hosts: library
  become: true
  vars:
    folianto_install_method: native
    folianto_database_mode: external
    folianto_database_host: db.example.org
    folianto_database_password: "{{ vault_folianto_database_password }}"
    folianto_webserver_mode: none
  roles:
    - tak289.folianto
```

## Testing

The role is tested with [Molecule](https://ansible.readthedocs.io/projects/molecule/):

| Scenario | What it covers |
|---|---|
| `default` | rootful Podman, bundled PostgreSQL with `conf.d` settings, Caddy, a read-only library |
| `docker` | Docker, PostgreSQL and nginx on the host, host networking |
| `native` | native package, PostgreSQL and Apache on the host, custom data and backup folders |
| `rootless` | rootless Podman under a service user; runs on the machine Molecule runs on (CI runner) |

```sh
pip install ansible-core molecule 'molecule-plugins[docker]' docker
ansible-galaxy collection install community.docker
MOLECULE_DISTRO=debian13 molecule test -s default
```

`MOLECULE_FOLIANTO_IMAGE`/`MOLECULE_FOLIANTO_TAG` test a locally built image,
`MOLECULE_IMAGES_ARCHIVE` loads images from a `docker save` archive (for runs without registry
access), and `MOLECULE_FOLIANTO_PACKAGE_FILE` installs a package file in the `native` scenario.

## License

MIT

## Author Information

Created in 2026 by [tak289](https://github.com/tak289) for the Folianto project.

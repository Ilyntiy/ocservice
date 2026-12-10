<p align="center">
  <img src="docs/ocservice-banner.svg" width="100%">
</p>

# ocservice

A set of bash scripts for managing [ocserv](https://ocserv.openconnect-vpn.net/) — the OpenConnect VPN server — with [easy-rsa](https://github.com/OpenVPN/easy-rsa) certificate management. Works with ocserv built from source or installed from a distribution package.

## Features

- Create certificate users (easy-rsa + .p12 export) and login/password users
- **Certificate renewal** — new key and certificate under the same name; an interrupted renewal continues where it stopped
- User Management Center — all users, certificate expiry, ban points, online sessions; sort by expiry, filter certificates expiring within 30 days
- Kick with session invalidation (ocserv 1.4.2+), reset ban points, delete with immediate revocation
- Status block — ocserv, easy-rsa and ocservice versions, uptime, sessions, RX/TX, load, memory, server certificate, CA and CRL expiry, certificates expiring within 30 days
- **Renew CRL** from the menu
- `config-per-user` editing with a check that follows ocserv's own parser: errors that would block the user's login cannot be saved
- `cert`, `plain` and `both` authentication modes, auto-detected from `ocserv.conf`
- Gateway URL with camouflage secret and non-standard port detected from `ocserv.conf` during install
- Username pool, per-user `config-per-user` template, certificate date cache
- Least-privilege sudo; client private keys are not kept on the server; the CA passphrase is asked once per operation and never stored

---

## Requirements

- Linux with systemd and GNU coreutils (Debian, Ubuntu, RHEL/Alma/Rocky, Fedora, Arch, openSUSE)
- ocserv in a **root-owned** prefix — built from source (e.g. `/opt/ocserv`) or a distribution package (`/usr`) — with `use-occtl = true`
- `sudo` or `sudo-rs`
- [easy-rsa](https://github.com/OpenVPN/easy-rsa) 3.x (for certificate users, setup: [docs/certificates.md](docs/certificates.md)); 3.1+ with OpenSSL 3. From 3.2.2 ocservice revokes with `revoke-issued`; from 3.0.7 the CA passphrase is asked once per operation
- OpenSSL 1.1 or 3.x

Tested on Ubuntu 26.04 LTS (sudo-rs), ocserv 1.6.1, easy-rsa 3.2.7.

## Recommended layout

| What | Where | Owner |
|---|---|---|
| ocserv binaries | `/opt/ocserv` (source build) or `/usr` (package) | root |
| `ocserv.conf`, `ca.crt` | `/etc/ocserv/` | root |
| CRL | `crl = /home/<admin>/easy-rsa/pki/crl.pem` | admin |
| Per-user configs | `config-per-user = /etc/ocserv/config-per-user` | admin |
| Password file (`plain` / `both`) | `/etc/ocserv/ocpasswd.d/ocpasswd` — alone in its directory | admin |
| easy-rsa | `~/easy-rsa` | admin |

*admin* is the regular user who runs ocservice. ocserv runs as root, so nothing it executes or reads as configuration may be writable by that user — the installer checks this.

---

## Quick start

```bash
git clone https://github.com/Ilyntiy/ocservice.git
cd ocservice
sudo ./install.sh
```

Run it with `sudo` from your admin account, not as root. The installer:
- detects `ocserv.conf`, the ocserv prefix and the auth mode from the systemd unit and `ocserv.conf`
- verifies that every binary granted via sudo is root-owned along its whole path, and refuses to install otherwise
- writes `ocservice.conf`, installs the scripts to `~/bin/ocservice/` and links `/usr/local/bin/ocservice`
- generates and validates `/etc/sudoers.d/ocservice`
- adds the admin to `systemd-journal` for log access (log out and back in once)

Then run:

```bash
ocservice
```

---

## Security model

ocservice runs as the admin user. Root is used only through these sudo rules:

| Rule | Used for |
|---|---|
| `occtl -n show status`, `show users`, `show user *`, `show ip ban points` | status, connections, user details |
| `occtl -n disconnect user *`, `terminate user *`, `unban ip *`, `reload` | kick, unban, reload |
| `systemctl restart ocserv` | restart |
| `openssl x509 -enddate …` / `openssl crl -nextupdate …` for the exact server certificate and CRL paths | expiry dates — added only if the file is not readable by the admin |
| `sudoedit <ocserv.conf>` | editing the config — **asks for your password** |

- `occtl` is always called with `-n` (no pager): a pager started as root can spawn a root shell.
- Editing `ocserv.conf` is equivalent to root access (`connect-script`), so it is never passwordless.
- Logs are read through `systemd-journal` group membership, not sudo.
- The client private key is deleted with `shred` right after the `.p12` export — the certificate alone is enough for revocation. On SSDs and copy-on-write file systems (btrfs, ZFS) `shred` cannot guarantee that the old blocks are gone; use full-disk encryption if that matters. If the key cannot be deleted, ocservice shows its path. `.p12` files are written through a temporary file with mode 600 in a 700 directory.
- `.p12` passwords and the CA passphrase are passed to OpenSSL and easy-rsa through the environment, not the command line.

---

## Updating

```bash
git pull
sudo ./install.sh
```

An existing installation is detected via `/usr/local/bin/ocservice`. The installer shows the installed and the new version, re-runs all checks, overwrites the scripts, regenerates `ocservice.conf` keeping your values (the previous file is saved as `ocservice.conf.bak`) and rewrites the sudoers file. Name pool, issued names, certificate cache and user history are kept.

### From 1.3.x

No changes to your layout or configuration are needed. The main menu keeps items 1–8; **9** is now **Renew CRL**, and the name pool moved to **n**.

### From 1.2.x

1.3.0 is a security release and enforces a safe layout. The installer stops with instructions if:
- ocserv is installed under a user-writable prefix such as `~/ocserv` — move it to a root-owned prefix first;
- the password file shares its directory with other files (e.g. `ocserv.conf`) — move it to a directory of its own;
- `crl` in `ocserv.conf` does not point to easy-rsa's `pki/crl.pem`.

It also:
- moves `user-history.log` from the ocserv prefix to the install directory;
- offers to return the `ocserv.conf` directory to root if an earlier version changed its owner;
- offers to delete (`shred`) leftover client private keys — client certificates only, the CA key and the server key are never touched.

---

## Scripts

### `ocservice`
Main menu. The header shows the ocservice, ocserv and easy-rsa versions; a version that cannot be detected is shown as `version unknown`. The status block shows ocserv uptime, sessions, RX/TX, system load, memory, the server certificate, CA and CRL expiry (green / yellow at 30 days / red at 10 days) and the number of client certificates expiring within 30 days.

| Key | Action |
|---|---|
| 1 / 2 | Create certificate user / login user |
| 3 | User Management Center |
| 4 | View ocserv log |
| 5 | Edit `ocserv.conf` (sudo password required) |
| 6 / 7 | Restart ocserv / reload configuration |
| 8 | Active connections |
| 9 | Renew CRL (`cert` / `both`) |
| n | Edit name pool |

![Main menu](docs/screenshots/ocservice-menu.png)

### `gen-client`
Creates a certificate user: checks the CA key (and asks for its passphrase if it has one), issues an easy-rsa client certificate, exports it as a password-protected `.p12`, deletes the private key and writes the result to the user history log.

Prompts:
- Username (pick from pool or enter manually)
- Certificate validity in days (default: 365)
- Max simultaneous connections (0 = unlimited)

A `config-per-user` file is created for each new user with a commented template of per-user settings (static IP, bandwidth limits, timeouts, etc.). If the `.p12` export fails, the user is still created and the export can be retried from User Management Center.

### `gen-login`
Creates a login/password user via `ocpasswd`. Available when `AUTH_MODE=plain` or `AUTH_MODE=both`.

Prompts:
- Username (pick from pool or enter manually)
- Max simultaneous connections (0 = unlimited)

### `ocnames`
Shared helpers sourced by the other scripts: version detection, easy-rsa calls, `.p12` export, the `config-per-user` template and its check, username selection and duplicate detection.

### `user-center`
Lists users with online status, ban points, certificate dates and connection limit. Only client certificates are listed — a server certificate issued by the same easy-rsa is never shown or revoked.

| Mark | Meaning |
|---|---|
| 🟢 / 🟢2 | online — the number is the count of sessions when there are several |
| ⚪ | offline |
| ❗ | needs attention: no valid certificate (an interrupted renewal, or revoked outside ocservice) or a `.p12` that was not exported |
| 🚫 | 80 or more ban points |

Keys: **s** — sort by name or by expiry, **e** — all users or only certificates expiring within 30 days (expired included), **r** — rebuild the certificate cache, **0** — user history.

Selecting a user shows their sessions (ID, IP, VPN IP, time) and actions:

| Key | Action |
|---|---|
| 1 | Edit `config-per-user` — checked before saving, see below |
| 2 | Delete — revokes the certificate, regenerates the CRL, reloads ocserv, kicks the user if online |
| 3 | Kick all sessions (with session invalidation on ocserv 1.4.2+) |
| 4 | Reset ban points of all the user's IPs |
| 5 | Renew certificate / issue certificate for a user without one |
| 6 | Export `.p12` when the key was left on the server |
| i | Full connection info (`occtl show user`) |

Use `r — Rebuild certificate cache` after the first install with existing users, or after creating or revoking certificates outside ocservice.

![User Management Center](docs/screenshots/user-center.png)

---

## Configuration

All settings live in `ocservice.conf` in the install directory. It is generated by `install.sh`; re-running the installer keeps your values. Values parsed from `ocserv.conf` are re-read on every run — change them in `ocserv.conf`.

| Variable | Description |
|---|---|
| `OCSERV_CONF` | Path to `ocserv.conf` |
| `OCSERV_PREFIX` | ocserv installation prefix (`--prefix` at build time, `/usr` for packages) |
| `OCCTL`, `OCPASSWD` | ocserv tools, derived from the prefix |
| `AUTH_MODE` | `cert`, `plain` or `both` — must match `ocserv.conf` |
| `CONFIG_PER_USER` | Per-user config directory (parsed from `ocserv.conf`) |
| `SERVER_CERT` | Server TLS certificate (parsed from `ocserv.conf`) |
| `CRL_FILE` | Certificate revocation list (parsed from `ocserv.conf`) |
| `USER_FILE` | Password file, `plain` / `both` only (parsed from `ocserv.conf`) |
| `EASYRSA_DIR` | easy-rsa directory |
| `VPN_CLIENTS_DIR` | Where generated `.p12` files are stored |
| `SYSTEMCTL`, `OPENSSL` | Tool paths resolved by the installer; also used in the sudoers file |
| `PASSWORD_LENGTH` | Length of generated passwords (default: 20, min 8) |
| `SERVER_NAME` | Display name, also the CA name in `.p12` files |
| `SERVER_URL` | Gateway URL shown to new users (includes the camouflage secret if enabled) |
| `DOCS_URL` | Optional link to docs or a Telegram channel |
| `NAMES_ENABLED` | `yes` to offer names from the pool, `no` to always ask |
| `NAMES_FILE`, `NAMES_USED_FILE` | Name pool and issued names log |
| `CERT_CACHE_FILE` | Certificate date cache (managed automatically) |
| `USER_HISTORY` | User action log in the install directory (managed automatically) |

See `ocservice.conf.example` for a fully commented file.

---

## Notes

### ocserv.conf

ocservice never modifies `ocserv.conf`. It only reads paths from it and opens it via `sudoedit` from the menu.

### restart vs reload

Some `ocserv.conf` directives only take effect after a full restart: `auth`, `enable-auth`, `ca-cert`, TCP/UDP ports and the `server-cert` / `server-key` paths. Use **Reload configuration** for runtime changes (routes, DNS, timeouts, ban settings) and **Restart ocserv** after changing authentication, ports or certificate paths. A restart disconnects every client.

Replacing the server certificate file at the same path — for example a certbot renewal — needs no restart: ocserv rereads certificate files when they change, and a reload applies them immediately.

### CRL

`crl` in `ocserv.conf` must point to easy-rsa's `pki/crl.pem` — that is the file ocservice regenerates when a certificate is revoked:

```
crl = /home/<admin>/easy-rsa/pki/crl.pem
```

When the CRL expires, ocserv rejects **all** certificate users. easy-rsa issues CRLs for 180 days by default (`EASYRSA_CRL_DAYS` in `pki/vars`). The status block shows the expiry; use **9 — Renew CRL** to regenerate it and reload ocserv.

### CA passphrase

If your easy-rsa CA has a passphrase, ocservice asks for it once per operation (create, renew, delete, Renew CRL) and checks it against the CA key before changing anything; three attempts are allowed. It is passed to easy-rsa through the environment and never stored. With easy-rsa older than 3.0.7, easy-rsa asks for it itself at each step. Pros and cons of a passphrase: [docs/certificates.md](docs/certificates.md#ca-passphrase-yes-or-no).

### Certificate renewal

**5 — Renew certificate** issues a new key and certificate under the same name, so `config-per-user`, the connection limit and the history stay with the user. The steps: revoke the current certificate (reason `superseded`), issue a new one, export a new `.p12`, regenerate the CRL, reload ocserv. The user must install the new `.p12`; the current session is not kicked.

If a step fails, ocservice reports what was done. Until the CRL is regenerated the user keeps working with the old certificate. Select the user again — they are marked ❗ — and the renewal continues from the failed step.

### config-per-user check

**1 — Edit config** opens a copy of the file. Before saving, ocservice checks it the way ocserv 1.6 reads it:
- **errors** — ocserv rejects the user's login: a line that is not `option = value`, an unterminated `[section`, a line over 2046 characters, a `route` / `no-route` / `iroute` that is neither `default` nor `address/prefix`. Such a file cannot be saved — edit it again or discard the changes;
- **warnings** — ocserv silently reads something else: an unknown option, a non-numeric number (read as 0), a boolean other than true/yes/false/no, options under a `[section]`, an indented line (it continues the previous option), an invalid `explicit-ipv4` / `explicit-ipv6`. You can save anyway.

`restrict-user-to-ports` is not checked — ocservice says so when the option is present.

### AUTH_MODE

Detected from `ocserv.conf` during installation:

| `AUTH_MODE` | `ocserv.conf` |
|---|---|
| `cert` | `auth = "certificate"` |
| `plain` | `auth = "plain[passwd=...]"` |
| `both` | `auth = "plain[passwd=...]"` + `enable-auth = "certificate"` |

### Certificate cache

User Management Center reads certificate dates from `cert_cache` instead of calling OpenSSL for every user. The cache is updated when users are created, renewed or deleted through ocservice; run `r — Rebuild certificate cache` after any change made outside it.

### What to back up

| What | Why |
|---|---|
| `EASYRSA_DIR/pki/` — including `private/ca.key` | Losing it means a new CA and a new certificate for every user. Whoever has `ca.key` (and its passphrase) can issue certificates ocserv accepts — keep the backup encrypted |
| The CA passphrase, separately from the backup | A backup of an encrypted `ca.key` is useless without it |
| `CONFIG_PER_USER` | Per-user settings: limits, static IPs, routes |
| `USER_FILE` (`plain` / `both`) | Password hashes of login users |
| `ocservice.conf`, `names`, `names_used`, `user-history.log` in the install directory | ocservice settings and history; `cert_cache` can be rebuilt |
| `ocserv.conf`, server certificate and key | ocserv itself |

`.p12` files do not need a backup: their passwords are not stored, so a lost `.p12` is replaced by renewing the certificate.

---

## Uninstall

Back up `cert_cache`, `names_used` and `user-history.log` from the install directory if you need them, then:

```bash
rm -rf ~/bin/ocservice
sudo rm /usr/local/bin/ocservice /etc/sudoers.d/ocservice
```

Users, certificates, `.p12` files and ocserv configuration are not touched.

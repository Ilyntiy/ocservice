# Client certificates with easy-rsa

This guide sets up certificate authentication for ocserv so that ocservice can issue, renew and revoke client certificates. It takes about ten minutes on a server where ocserv already works with passwords.

## 1. Install easy-rsa

Work as your admin user, not as root. Download the latest `EasyRSA-<version>.tgz` and its signature `EasyRSA-<version>.tgz.sig` from <https://github.com/OpenVPN/easy-rsa/releases>, then verify the signature. The release key is listed in the easy-rsa repository (`release-keys/README.md`); its fingerprint is `6F40 5682 1152 F03B 6B24 F2FC F848 9F83 9D73 67F3`.

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-keys 6F4056821152F03B6B24F2FCF8489F839D7367F3
gpg --verify EasyRSA-<version>.tgz.sig EasyRSA-<version>.tgz
```

Continue only on `Good signature`. Extract the archive and rename the extracted directory to `~/easy-rsa`.

Notes:
- With OpenSSL 3 use easy-rsa 3.1 or later: 3.0.6 and older do not support OpenSSL 3 (easy-rsa README), and 3.0.7 failed to build a CA with OpenSSL 3.0.13 in our tests.
- Prefer a release archive to a git clone: a clone reports no version number, and ocservice then falls back to the commands that work on every version.
- With easy-rsa 3.0.7 or later ocservice asks for the CA passphrase once per operation; with older versions easy-rsa asks itself at every step.

## 2. Create the PKI

```bash
cd ~/easy-rsa
./easyrsa init-pki
```

Create `pki/vars` with:

```
set_var EASYRSA_ALGO        rsa
set_var EASYRSA_KEY_SIZE    3072
set_var EASYRSA_DIGEST      "sha256"
set_var EASYRSA_CA_EXPIRE   3650
set_var EASYRSA_CRL_DAYS    3650
set_var EASYRSA_DN          "cn_only"
```

- **RSA** keys are the tested choice with Cisco Secure Client and OpenConnect.
- **`EASYRSA_CRL_DAYS 3650`** — when the CRL expires, ocserv rejects every certificate user. ocservice regenerates the CRL on each revocation, so a long validity removes the risk of a forgotten expiry. With the easy-rsa default of 180 days, use **9 — Renew CRL** in the main menu before it runs out; the status block shows the date.
- **`EASYRSA_CA_EXPIRE 3650`** — the CA certificate lives ten years. See [Changing the CA](#changing-the-ca).
- The validity of each client certificate is asked when you create or renew it in ocservice.

### CA passphrase: yes or no

| | With a passphrase | Without |
|---|---|---|
| A copy of `pki/private/ca.key` (stolen file, leaked backup) | useless without the passphrase | lets anyone issue certificates that ocserv accepts |
| Daily work | ocservice asks for it once per create, renew, delete and Renew CRL, and checks it before changing anything | no prompts |
| Losing the passphrase | the CA is lost — every user needs a new certificate from a new CA | — |
| Automation | not possible without storing the passphrase somewhere | possible |

```bash
./easyrsa build-ca          # with a passphrase
./easyrsa build-ca nopass   # without
./easyrsa gen-crl
```

`build-ca` asks for a Common Name — the server name is a good choice.

## 3. Point ocserv at the CA

Copy the CA certificate to a root-owned location — ocserv runs as root and must not read its trust anchor from a file the admin can change:

```bash
sudo install -o root -g root -m 644 ~/easy-rsa/pki/ca.crt /etc/ocserv/ca.crt
```

Edit `ocserv.conf` (menu **5**, or `sudoedit`):

**Certificates only** (`AUTH_MODE=cert`):

```
auth = "certificate"
ca-cert = /etc/ocserv/ca.crt
crl = /home/<admin>/easy-rsa/pki/crl.pem
cert-user-oid = 2.5.4.3
```

**Passwords and certificates** (`AUTH_MODE=both`) — keep your `auth` line and add:

```
enable-auth = "certificate"
ca-cert = /etc/ocserv/ca.crt
crl = /home/<admin>/easy-rsa/pki/crl.pem
cert-user-oid = 2.5.4.3
```

- `cert-user-oid = 2.5.4.3` takes the username from the certificate's CN — ocservice names users by CN.
- `crl` must point to easy-rsa's `pki/crl.pem`: that is the file ocservice regenerates. The installer stops if `crl` points to another file and warns if it is missing.
- `auth`, `enable-auth` and `ca-cert` are not reloadable — restart ocserv (menu **6**). The restart disconnects everyone.

## 4. Install or update ocservice

**New installation** — run `sudo ./install.sh`, choose `cert` or `both`, and give `~/easy-rsa` as the easy-rsa directory.

**Existing `plain` installation** — in `ocservice.conf` in the install directory set:

```
AUTH_MODE='both'
EASYRSA_DIR='/home/<admin>/easy-rsa'
VPN_CLIENTS_DIR='/home/<admin>/vpn-clients'
```

then run `sudo ./install.sh` again. It re-reads `ocserv.conf`, checks the CRL path and creates the `.p12` directory.

Create the first certificate user with **1 — Create certificate user**.

## 5. Hand out the certificate

ocservice prints the `.p12` password once and does not store it. Send the `.p12` file and its password through different channels. The user imports the `.p12` into the client and selects the certificate in the connection profile.

## Changing the CA

ocservice does not offer easy-rsa's `renew-ca`. It keeps the CA key and name but issues a CA certificate with a new serial number, while easy-rsa writes the CA serial into every client certificate (`authorityKeyIdentifier = keyid,issuer:always`). After `renew-ca`, OpenSSL rejects all previously issued client certificates.

Changing the CA therefore means a new CA and a new certificate for every user. Plan it well before the CA expires — the status block shows its expiry. A step-by-step transition procedure is not documented yet.

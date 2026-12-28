# encrypt

Post-quantum file encryption workflow using [age](https://age-encryption.org), YubiKeys, and optionally macOS Touch ID.

```
keys/                          plaintext: certs, .p8/.p12, credentials (gitignored)
documents/                     plaintext: large files (gitignored)
vault/keys.tar.gz.age          keys/ as one archive (gitignored)
vault/documents/<path>.age     one file per document (gitignored)
recipients.txt                 public keys that can decrypt (committed in your private repo)
```

`keys/`, `documents/`, and `vault/` stay local; `task backup` mirrors the repo and `vault/` to an external backup drive (excluding plaintext and local identities).

## Setup

Create a private repo from this template, tracking this repo as a read-only `upstream`:

```sh
git clone git@github.com:brettinternet/encrypt.git encrypted && cd encrypted
git remote rename origin upstream
git remote set-url --push upstream DISABLED
git remote add origin <your-private-repo-url>
```

Install tools and initialize working directories:

```sh
brew install mise go-task
task init                     # brew bundle, mise install, lefthook, mkdir -p keys documents vault
```

Override `BACKUP_DIR` in your private repo by adding a `Taskfile.yaml` (leaves `Taskfile.dist.yaml` untouched for clean upstream merges):

```yaml
version: "3"

env:
  BACKUP_DIR: '{{.BACKUP_DIR | default "/Volumes/YOUR_DRIVE/encrypted"}}'

includes:
  base:
    taskfile: ./Taskfile.dist.yaml
    flatten: true
    dir: .
```

Per YubiKey (repeat for the backup key; requires `age >= 1.4.0` and `age-plugin-yubikey >= 0.6.0` for post-quantum `age1tagpq1...` recipients):

```sh
ykman piv info                # check whether PIN/PUK are still the defaults
task yubikey:keygen           # prompts to change default PIN 123456 / PUK 12345678
task yubikey:recipient        # appends age1tagpq1... to recipients.txt
git add recipients.txt && git commit -m "Add recipient"
```

Optional Touch ID key on this Mac (dies with the Mac, so never the only key; requires `age-plugin-se >= 0.3.0`):

```sh
task touchid:keygen           # writes se-identity.txt (gitignored) + appends age1tagpq1...
```

Do not mix classical (`age1yubikey1...`, `age1se1...`) and post-quantum (`age1tagpq1...`) recipients in `recipients.txt` (`age` rejects mixed encryptions).

A new recipient only applies to future encryptions: update `recipients.txt` and run `ALL=1 task vault:reencrypt` (with an existing identity still present).

## Use

```sh
task keys:open                # YubiKey PIN + touch, or Touch ID → keys/
task documents:list
task documents:open -- tax/2026/return.pdf   # → documents/tax/2026/return.pdf
task lock                     # encrypt + delete whatever is open
task backup
```

| Task              | Does                                                                |
| ----------------- | ------------------------------------------------------------------- |
| `keys:open`       | `vault/keys.tar.gz.age` → `keys/`                                   |
| `keys:lock`       | encrypt `keys/`, verify archive (touch), empty `keys/`              |
| `documents:open`  | `vault/documents/<path>.age` → `documents/<path>`                   |
| `documents:lock`  | encrypt new/edited files in `documents/`, empty `documents/`        |
| `lock`            | `keys:lock` and/or `documents:lock`                                 |
| `backup`          | mirror repo + `vault/` to `BACKUP_DIR` (`/Volumes/BACKUP/encrypted`)|
| `vault:check`     | verify every `.age` file in `vault/` uses post-quantum              |
| `vault:reencrypt` | re-encrypt non-PQ files in `vault/` (`ALL=1` for all files)         |
| `check`           | gitleaks scan of full history                                       |

Locks refuse to delete plaintext that isn't encrypted yet. Remove a document with `trash vault/documents/<path>.age`.

`keys/` is one archive, so add files only after `keys:open` (otherwise `keys:lock` refuses rather than replace the archive):

```sh
task keys:open && cp ~/Downloads/AuthKey_ABC.p8 keys/ && task keys:lock
```

Without `task`:

```sh
age -d -i <(age-plugin-yubikey --identity) vault/keys.tar.gz.age | tar -xzf - -C keys
age -d -i <(age-plugin-yubikey --identity) -o out.pdf vault/documents/<path>.age
```

## Updating from upstream

```sh
git fetch upstream && git merge upstream/main
```

## Guardrails

- `AGE_PQC_REQUIRED=YES` is set in `Taskfile.dist.yaml`, so `age` refuses to encrypt or decrypt non-post-quantum files (`vault:reencrypt` allows decrypting legacy files during migration).
- A gitleaks pre-commit hook blocks anything in `keys/`, `documents/` or `vault/`, plus key files (`.p8`, `.p12`, `.pem`, `.key`, `.env`, `id_*`, …), `.age` files and archives anywhere in the repo.

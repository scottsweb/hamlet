# Vaultwarden

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) is an unofficial Bitwarden compatible server written in Rust. Compatible with official Bitwarden clients and perfect for self-hosted deployment where running the official resource-heavy service might not be ideal.

## .env

A [full list of options can be found in this GitHub template](https://github.com/dani-garcia/vaultwarden/blob/main/.env.template). Set a secure `[ADMIN_TOKEN](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-admin-page#secure-the-admin_token)` for access to the administration panel at `/admin`.

```
TZ=Europe/London
DOMAIN=https://vault.beep.pub
SIGNUPS_ALLOWED=false
INVITATIONS_ALLOWED=false
TRASH_AUTO_DELETE_DAYS=60
ADMIN_TOKEN=$argon2id$...
```
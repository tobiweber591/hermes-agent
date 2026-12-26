# Raspberry Pi 4 deployment notes

This directory documents the Hermes Agent installation on a Raspberry Pi 4 running Debian 13 (Trixie), ARM64. Keep machine-specific values and credentials out of Git.

## Rebuild the installation

1. Install Debian 13 ARM64 on the Pi and enable SSH. Use a regular Linux account with sudo access.
2. Install Hermes using its official installer:

   ```sh
   curl -fsSL https://hermesagent.com/install.sh | bash -s -- --non-interactive
   ```

3. Start a new shell or add Hermes to PATH as instructed by the installer, then verify with `hermes --version`.
4. Configure the model/provider interactively. For OpenAI account sign-in, run `hermes auth add openai-codex --type oauth` and complete the browser/device flow shown by Hermes. Select the desired model with `hermes model`. Never copy OAuth tokens into this repository.
5. Set up the Webapp password interactively with `hermes webapp password --username <linux-user>`. Keep the generated password private.
6. Configure the Webapp to listen on the LAN interface and port 9120. Start it with `hermes webapp --host 0.0.0.0 --port 9120 --no-open`; verify from another LAN device using `http://<pi-lan-address>:9120`.
7. Install and start the Gateway user service with `hermes gateway install --start-on-login --start-now`. Enable user lingering if the service must run without an interactive login: `sudo loginctl enable-linger <linux-user>`.
8. Check the service with `systemctl --user status hermes-gateway` and inspect logs with `journalctl --user -u hermes-gateway`.

## Safe Git handling

Hermes runtime state belongs under the user's home directory (normally `~/.hermes`), not in this source checkout. Do not commit the live `config.yaml`, authentication files, OAuth data, Webapp password/hash, database files, session logs, or SSH keys. Use the adjacent `.gitignore` for local snapshots and exports. Keep this guide generic: use placeholders for hostnames, LAN addresses, and usernames.

## Upgrades and recovery

Record the installed Hermes version before changing it. Back up `~/.hermes` privately before upgrades, excluding credentials from any Git backup. Use the official Hermes upgrade/update command supported by the installed version, then check `hermes --version`, gateway status, Webapp access, and a test conversation. If an upgrade fails, restore the private state backup and reinstall the previous known-good Hermes release using its official instructions. Do not switch a running Pi to the fork's moving `main` branch without deliberately reviewing the version change.

# MailRetain Offline Releases

Official **Ed25519-signed offline release bundles** for air-gapped and isolated [MailRetain](https://mailretain.com) deployments.

## Downloads

Download the latest signed bundles from **[Releases](https://github.com/MailRetain/offline/releases/latest)**:

- `mailretain-<version>-offline.tar.gz` — `linux/amd64` (`x86_64`) offline container image + signed `release.json` + `inventory.json`
- `mailretain-<version>-offline-arm64.tar.gz` — `linux/arm64` offline container image + signed `release.json` + `inventory.json`
- `mailretain-deploy.tar.gz` — Customer deployment scripts (`compose.yaml`, `upgrade.sh`, `release-public.pem`, etc.)

## Offline Signed Upgrade (Air-Gapped)

1. Transfer the matching archive for your server architecture to your isolated MailRetain host.
2. Extract it into an empty directory:
   ```bash
   mkdir -p /tmp/mailretain-upgrade
   tar -xzf mailretain-<version>-offline.tar.gz -C /tmp/mailretain-upgrade
   ```
3. Run `upgrade.sh` with the trusted Ed25519 public key (`release-public.pem`):
   ```bash
   cd /opt/mailretain
   ./upgrade.sh /tmp/mailretain-upgrade "$PWD/release-public.pem"
   ```

`upgrade.sh` verifies the Ed25519 signature of `release.json`, the SHA-256 digests of `image.tar` and `inventory.json`, and database schema compatibility before creating a pre-upgrade backup and loading the image locally.

## Links

- Website: https://mailretain.com
- Documentation: https://docs.mailretain.com/administration/upgrades-and-rollback/

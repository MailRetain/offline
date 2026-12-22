# MailRetain Offline Releases

Official **Ed25519-signed offline release bundles** for air-gapped and isolated [MailRetain](https://mailretain.com) deployments.

**Current Release:** `v1.1.3` · [Release Policy & Support](https://docs.mailretain.com/administration/release-policy/) · [Upgrades & Rollback](https://docs.mailretain.com/administration/upgrades-and-rollback/) · [Known Issues](https://docs.mailretain.com/troubleshooting/known-issues/)

## Downloads

Download the latest signed bundles from **[Releases](https://github.com/MailRetain/offline/releases/latest)**:

- `mailretain-<version>-offline.tar.gz` — `linux/amd64` (`x86_64`) signed MailRetain `archive` image + `release.json` + `inventory.json` (~10 MB)
- `mailretain-<version>-offline-arm64.tar.gz` — `linux/arm64` signed MailRetain `archive` image + `release.json` + `inventory.json` (~9.5 MB)
- `mailretain-deploy.tar.gz` — Customer deployment scripts (`compose.yaml`, `upgrade.sh`, overlays, and `release-public.pem`)

> **Earlier builds:** Pre-consolidation rollout builds (`v1.0.1`–`v1.1.2`, published 17–22 December 2026) are superseded by `v1.1.3` and are no longer offered for download. Historical SHA-256 checksums are available on request via `info@mailretain.com`.

## Verify Checksums Before Transfer

Before moving files to an air-gapped network, verify the SHA-256 checksums published on the release page:

```bash
# Save the checksum block from the release page to SHA256SUMS, then verify:
sha256sum -c --ignore-missing SHA256SUMS
```

## Offline Signed Upgrade (Existing Installation)

1. Transfer the matching archive for your server architecture to your isolated MailRetain host.
2. Extract it into an empty directory:
   ```bash
   mkdir -p /tmp/mailretain-upgrade
   tar -xzf mailretain-<version>-offline.tar.gz -C /tmp/mailretain-upgrade
   ```
3. Run `upgrade.sh` with the trusted Ed25519 public key (`release-public.pem`):
   ```bash
   cd /opt/mailretain
   # If you use Compose overlays (e.g. journal.yaml, tls.yaml, tika.yaml, imaps.yaml),
   # set COMPOSE_FILE in .env or export it before running upgrade.sh:
   # export COMPOSE_FILE=compose.yaml:tls.yaml:journal.yaml
   ./upgrade.sh /tmp/mailretain-upgrade "$PWD/release-public.pem"
   ```

`upgrade.sh` verifies the Ed25519 signature of `release.json`, the SHA-256 digests of `image.tar` and `inventory.json`, and database schema compatibility before creating a pre-upgrade backup and loading the image locally.

## Fresh Installation on an Air-Gapped Server

To keep offline bundles small (~10 MB), `mailretain-<version>-offline.tar.gz` contains only the signed MailRetain `archive` image. For a **brand-new** installation without internet access, export the digest-pinned infrastructure images (`postgres` and `opensearch`, plus optional `tika`) once from an internet-connected staging machine:

1. **On a staging machine with internet access:**
   ```bash
   # Use linux/arm64 instead of linux/amd64 on ARM servers
   docker pull --platform linux/amd64 \
     postgres:16-alpine@sha256:a0aa83bb6b608d6d3471e79745b6be0fd25f09d1ae6a2ad87bb4b0074816ffbf \
     opensearchproject/opensearch:2.19.3@sha256:e96cc6ae1500a073d973c0906f30f7cf4d9c461f32f855f9242a2da933660cdd

   docker save \
     postgres:16-alpine@sha256:a0aa83bb6b608d6d3471e79745b6be0fd25f09d1ae6a2ad87bb4b0074816ffbf \
     opensearchproject/opensearch:2.19.3@sha256:e96cc6ae1500a073d973c0906f30f7cf4d9c461f32f855f9242a2da933660cdd \
     -o mailretain-deps.tar
   ```
   *(Optional — for PDF/DOCX attachment indexing via `tika.yaml`, also pull and save `apache/tika:3.2.3.0@sha256:c0154cb95587cde64be74f35ada1a2bd7892219f3f0ac3c9dc6cab34046b3573`.)*

2. **On the air-gapped server** (after transferring `mailretain-deploy.tar.gz`, `mailretain-<version>-offline.tar.gz`, and `mailretain-deps.tar`):
   ```bash
   sudo mkdir -p /opt/mailretain
   sudo tar -xzf mailretain-deploy.tar.gz --strip-components=1 -C /opt/mailretain
   mkdir -p /tmp/mailretain-offline
   tar -xzf mailretain-v1.1.3-offline.tar.gz -C /tmp/mailretain-offline

   docker load -i mailretain-deps.tar
   docker load -i /tmp/mailretain-offline/image.tar
   sudo sysctl -w vm.max_map_count=262144

   cd /opt/mailretain
   cat > .env <<EOF
   POSTGRES_PASSWORD=$(openssl rand -hex 32)
   ARCHIVE_KEK=$(openssl rand -hex 32)
   INSTALLATION_SEED=$(openssl rand -hex 32)
   EVIDENCE_SEED=$(openssl rand -hex 32)
   ARCHIVE_VERSION=v1.1.3
   ARCHIVE_PORT=8080
   ARCHIVE_TLS_PORT=8443
   ARCHIVE_BIND=0.0.0.0
   EOF
   chmod 600 .env

   docker compose up -d --no-build --pull never
   docker compose exec -T archive /archive bootstrap-code
   ```

Back up `ARCHIVE_KEK` from `.env` outside the server. All future upgrades only need the small `mailretain-<version>-offline.tar.gz` bundle with `./upgrade.sh`.

## Links

- Website: https://mailretain.com
- Documentation: https://docs.mailretain.com/administration/upgrades-and-rollback/
- Release Policy & Support: https://docs.mailretain.com/administration/release-policy/
- Known Issues: https://docs.mailretain.com/troubleshooting/known-issues/

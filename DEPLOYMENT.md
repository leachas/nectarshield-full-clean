# Deploying NectarShield to an OVH VPS

This deploys the full stack behind **Caddy**, which automatically provisions
Let's Encrypt TLS certificates for:

- `api.nectarshield.buzz` → the C# WebAPI
- `admin.nectarshield.buzz` → the Quasar backoffice (static SPA)

The mobile app and ESP32 devices talk to `https://api.nectarshield.buzz`.

---

## 1. DNS (do this first)

In the OVH DNS zone for `nectarshield.buzz`, create just **two A records**
pointing to your VPS public IP:

| Type | Name | Target     | Covers                                            |
|------|------|------------|---------------------------------------------------|
| A    | `@`  | `<VPS_IP>` | apex `nectarshield.buzz` (website + member app)   |
| A    | `*`  | `<VPS_IP>` | every subdomain — `api.`, `admin.`, `www.`, etc.  |

The wildcard `*` record means you don't need a separate record per subdomain.
Caddy still obtains a normal per-hostname Let's Encrypt certificate for each
(`api.`, `admin.`, apex) via the HTTP-01 challenge — that only needs the name to
resolve, which the wildcard provides. (No wildcard *certificate* / DNS-01 is
required.)

Wait for propagation (`nslookup api.nectarshield.buzz` should return your VPS IP)
before starting Caddy, otherwise certificate issuance fails.

## 2. VPS prerequisites

```bash
# Install Docker + Compose plugin (Debian/Ubuntu)
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER   # re-login after this

# Open the firewall for HTTP/HTTPS
sudo ufw allow 80
sudo ufw allow 443
```

## 3. Get the code and configure secrets

```bash
git clone <your-repo> nectarshield && cd nectarshield/Backend
cp .env.example .env
nano .env
```

Set **strong** values:

- `JWT_SECRET` — long random string (`openssl rand -hex 48`)
- `DB_PWD` — strong database password
- `AUTH_INTERNAL_SECRET` — long random string shared between the API and auth service
  (devices use a per-hive IngestKey shown in the backoffice, not a global key)
- `ACME_EMAIL` — your email (Let's Encrypt notices)
- `API_DOMAIN=api.nectarshield.buzz`
- `ADMIN_DOMAIN=admin.nectarshield.buzz`

## 4. Launch

You have two options:

### Option A — build on the VPS (simplest, needs ~2 GB+ RAM)

```bash
docker compose -f docker-compose.prod.yaml up -d --build
```

### Option B — pull prebuilt images from GHCR (best for small VPSes)

CI (`.github/workflows/images.yml`) builds the `api`, `auth`, and `backoffice`
images and pushes them to `ghcr.io`. The VPS then only pulls — no local
compilation, so RAM is a non-issue.

1. Set `IMAGE_PREFIX` in `.env` to your registry namespace, e.g.
   `IMAGE_PREFIX=ghcr.io/your-user/your-repo`.
2. If the packages are private, authenticate Docker on the VPS with a GitHub
   Personal Access Token that has `read:packages`:
   ```bash
   echo <PAT> | docker login ghcr.io -u <github-user> --password-stdin
   ```
3. Pull and start:
   ```bash
   docker compose -f docker-compose.registry.yaml pull
   docker compose -f docker-compose.registry.yaml up -d
   ```

To redeploy after CI publishes new images: `pull` again, then `up -d`.

> If you'd rather build on a 1 GB VPS, add swap instead:
> `sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`

On first boot the API runs EF Core migrations automatically, creating the schema
and seeding the catalog + the initial admin account.

- Public site + member app: `https://nectarshield.buzz`
- Backoffice: `https://admin.nectarshield.buzz`
- API (no Swagger in production): `https://api.nectarshield.buzz`

**Log in and immediately change the seeded admin password**
(`admin@nectarshield.example` / `ChangeMe!Admin2026`).

## 5. Point the clients at production

**Mobile app** — build with the production API URL:

```bash
cd Frontend/Mobile_App
flutter build apk --release --dart-define=API_BASE_URL=https://api.nectarshield.buzz
```

**ESP32 firmware** — in `Firmware/config.h` set:

```c
#define API_BASE_URL "https://api.nectarshield.buzz"
#define TLS_INSECURE false   // verify the server certificate (recommended)
```

The firmware connects over HTTPS using `WiFiClientSecure`. With `TLS_INSECURE
false` it verifies the server against the Let's Encrypt root CA bundled in
`Firmware/certificates.h` and syncs the clock over NTP (required for
certificate-date validation). Set `TLS_INSECURE true` only for quick testing.

## Operations

```bash
docker compose -f docker-compose.prod.yaml logs -f          # tail logs
docker compose -f docker-compose.prod.yaml ps               # status
docker compose -f docker-compose.prod.yaml up -d --build    # redeploy after a pull
docker compose -f docker-compose.prod.yaml down             # stop (data persists)
```

Persistent data lives in Docker volumes: `db_data` (database),
`snapshots` (camera images), `caddy_data` (TLS certs). They survive
`down`/`up`; only `down -v` deletes them.

## Local development is unchanged

`docker-compose.yaml` (without `-f`) still runs the dev stack with hot-reload
and Swagger on `localhost:5000` / `localhost:9000`.

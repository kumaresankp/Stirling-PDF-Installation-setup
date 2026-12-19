# Self-Host Stirling PDF on a VPS

Deploy your own PDF toolbox using Docker Compose, Nginx and a free Let's Encrypt TLS certificate.

## 1. Requirements

- Ubuntu 22.04 or 24.04 LTS VPS with root or sudo access.
- Recommended: 2–4 vCPUs, 4 GB application memory (6–8 GB total VPS RAM for headroom), and at least 20 GB free disk space.
- A domain or subdomain pointing to your VPS for HTTPS.
- Inbound TCP ports 80 and 443, plus your SSH port, allowed in your provider's firewall.

Throughout this guide, replace `YOUR_VPS_IP` with your server's public IP and `pdf.example.com` with your real subdomain. Commands on the VPS assume a root shell. If you are using a normal sudo-enabled account, run `sudo -i` after connecting. Use your own SSH username if it is not root.

Architecture:

```text
Browser --> HTTPS :443 --> Nginx --> 127.0.0.1:8080 --> Stirling PDF (Docker)
```

## 2. Connect to the VPS

From your local terminal:

```bash
ssh root@YOUR_VPS_IP
```

On the VPS:

```bash
apt update
apt install -y curl ca-certificates openssl
```

## 3. Install Docker and Docker Compose

Skip the installation if `docker compose version` already works.

For a fresh Ubuntu VPS, Docker's convenience installer is a quick option:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
systemctl enable --now docker
```

Verify:

```bash
docker --version
docker compose version
```

For a long-lived production server, prefer Docker's official apt repository installation instructions (linked below).

## 4. Create the Stirling PDF project

```bash
mkdir -p /opt/stirling-pdf
cd /opt/stirling-pdf
```

Generate a strong initial administrator password and save it in a root-only `.env` file. Do this only on a fresh installation; save the password securely in a password manager and do not show it in a video.

```bash
umask 077
printf 'STIRLING_ADMIN_PASSWORD=%s\n' "$(openssl rand -hex 24)" > .env
chmod 600 .env
```

To view it privately when you need to log in, run `cat .env`. Environment variables are also visible to users who have Docker administrator access.

Create the Compose file:

```bash
nano docker-compose.yml
```

Paste:

```yaml
services:
  stirling-pdf:
    image: docker.stirlingpdf.com/stirlingtools/stirling-pdf:latest
    container_name: stirling-pdf
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ./stirling-data/configs:/configs
      - ./stirling-data/logs:/logs
      - ./stirling-data/customFiles:/customFiles
      - ./stirling-data/pipeline:/pipeline
      - ./stirling-data/storage:/storage
      - ./stirling-data/tessdata:/usr/share/tessdata
    environment:
      SECURITY_ENABLELOGIN: "true"
      SECURITY_INITIALLOGIN_USERNAME: admin
      SECURITY_INITIALLOGIN_PASSWORD: "${STIRLING_ADMIN_PASSWORD:?Set STIRLING_ADMIN_PASSWORD in .env}"
      SYSTEM_BACKENDURL: https://pdf.example.com
      SYSTEM_FRONTENDURL: https://pdf.example.com
    mem_limit: 4g
    restart: unless-stopped
```

Replace both occurrences of `pdf.example.com` with your actual subdomain. Save with `Ctrl+X`, then `Y`, then `Enter`.

The standard login-enabled image includes OCR and Office conversion support. Binding port 8080 to `127.0.0.1` keeps the application off the public internet directly; Nginx will be its public entry point. The mounted directories retain configuration and saved data across container replacements.

For predictable production upgrades, replace `latest` with a specific supported release tag after testing it. The floating tag is used here for a simple tutorial installation.

## 5. Start Stirling PDF

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

Check startup logs (press `Ctrl+C` to exit log viewing; the container keeps running):

```bash
docker compose logs -f --tail=100
```

Once the application is ready, check its health from the VPS:

```bash
curl -fsS http://127.0.0.1:8080/api/v1/info/status
```

If startup is still in progress, retry after checking the logs. Do not open port 8080 in the firewall.

## 6. Point your domain to the VPS

In your DNS provider's dashboard, add:

| Type | Name | Value |
| --- | --- | --- |
| A | pdf | YOUR_VPS_IP |

For this example, the full hostname is `pdf.example.com`.

If using Cloudflare, set the record to **DNS only** (gray cloud) for initial setup. This also avoids Cloudflare proxy upload limits and timeouts for large PDF operations. Remove any stale AAAA record for this hostname if the VPS does not serve the corresponding IPv6 address.

Check DNS:

```bash
getent ahostsv4 pdf.example.com
```

It should return your public VPS IP. DNS updates may need time to propagate.

## 7. Install and configure Nginx

```bash
apt install -y nginx
systemctl enable --now nginx
```

If another web server already uses port 80 or 443, resolve that conflict before continuing. Do not stop an existing production website without checking its purpose.

Create a dedicated site configuration:

```bash
nano /etc/nginx/sites-available/stirling-pdf
```

Paste this HTTP configuration (Certbot will add HTTPS in the next step):

```nginx
server {
    listen 80;
    server_name pdf.example.com;

    client_max_body_size 2000M;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_buffering off;
        proxy_read_timeout 1800s;
        proxy_send_timeout 1800s;
    }
}
```

Replace `pdf.example.com` with your hostname. The larger body-size limit accommodates PDF uploads; the long proxy timeouts help with expensive conversions and OCR. Lower these limits if your server has limited resources. The application also has its own upload and processing limits.

Enable the site and validate Nginx before reloading:

```bash
ln -s /etc/nginx/sites-available/stirling-pdf /etc/nginx/sites-enabled/stirling-pdf
nginx -t
systemctl reload nginx
```

If UFW is enabled, allow web traffic:

```bash
ufw status
ufw allow 'Nginx Full'
```

If enabling UFW for the first time, explicitly allow your actual SSH port before running `ufw enable` to avoid locking yourself out. Also allow ports 80 and 443 in your VPS provider's firewall.

Test from your own computer (do not submit login credentials or documents over HTTP):

```bash
curl -I http://pdf.example.com
```

## 8. Enable HTTPS with Let's Encrypt

This guide uses Ubuntu's packaged Certbot and Nginx plugin. If Certbot is already installed through snap or another method, use that installation instead of mixing packages.

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d pdf.example.com --redirect
```

Enter your email and agree to the terms when prompted. Certbot obtains a certificate, configures Nginx for HTTPS and redirects HTTP traffic to HTTPS. The domain must resolve to the VPS and port 80 must be reachable for this validation method.

Validate and test automatic renewal:

```bash
nginx -t
certbot certificates
certbot renew --dry-run
systemctl list-timers --all | grep certbot
```

## 9. Complete the first login

Open your real HTTPS URL in the browser:

```text
https://pdf.example.com
```

- Username: `admin`
- Password: the generated `STIRLING_ADMIN_PASSWORD` in your private `.env` file.

Follow the setup wizard and restart if prompted:

```bash
cd /opt/stirling-pdf
docker compose restart
```

On a fresh installation without the initial-login overrides, the documented defaults are `admin` / `stirling`. Do not expose a default-password installation publicly. If reusing an existing user database, the initial-login variables do not reset an existing account.

After setup, you may remove the two `SECURITY_INITIALLOGIN_*` entries from Compose, recreate the container, and remove the bootstrap password from `.env` if it is no longer needed. Keep `SECURITY_ENABLELOGIN` enabled. Do not delete the persisted `configs` folder.

For a privacy-focused demo, review telemetry, file retention and sharing settings. Avoid optional cloud/AI integrations if your documents must stay on your server. Self-hosting alone does not guarantee zero retention or zero external requests.

## 10. Test the PDF tools

Use non-sensitive sample files for the recording:

- Merge two PDFs and download the combined file.
- Split or extract selected pages.
- Compress a large PDF and compare its before/after size.
- Convert a Word document to PDF or a PDF to images.
- OCR a scanned document.
- Edit, rotate, reorder or watermark pages.
- Protect a PDF using a password.

The free self-hosted edition supports core PDF operations; some features and user counts are plan-dependent.

## 11. Manage the installation

Run these from `/opt/stirling-pdf`:

```bash
# Check status
docker compose ps

# View recent logs
docker compose logs --tail=100

# Restart
docker compose restart

# Stop without deleting data
docker compose stop

# Start again
docker compose up -d

# Live resource usage
docker stats stirling-pdf
```

### Backup before updating

Stop the app briefly for a consistent local database backup. The archive contains sensitive files, including configuration and keys; keep it private and copy it to protected off-server storage.

```bash
cd /opt/stirling-pdf
mkdir -p /root/stirling-backups
chmod 700 /root/stirling-backups
umask 077
docker compose stop
tar -czf "/root/stirling-backups/stirling-$(date +%F-%H%M%S).tar.gz" docker-compose.yml .env stirling-data
docker compose up -d
```

If you removed `.env` earlier, omit it from the archive command. Check that the archive was successfully created before proceeding.

### Update

Review the release notes and backup your data first. With the floating `latest` tag:

```bash
cd /opt/stirling-pdf
docker compose pull
docker compose up -d
docker compose logs --tail=100
```

If you pinned a version, edit the image tag in Compose first. Re-check health and PDF operations after updating.

## 12. Troubleshooting

| Issue | What to check |
| --- | --- |
| Nginx 502 Bad Gateway | Check `docker compose ps`, the app logs and the local health URL. |
| 413 Request Entity Too Large | Check Nginx `client_max_body_size` and the application's upload limit. Reload Nginx after edits. |
| 504 Gateway Timeout | Check CPU/RAM usage, application logs and proxy timeouts. |
| Certificate issuance fails | Verify DNS, inbound port 80, and `nginx -t`. |
| Login fails | Check the initial password and whether the persisted user database already contains an admin. |
| Container exits or restarts | Check available RAM/disk, logs and OOM status. |
| Port 8080 is already in use | Choose a different host port in Compose (e.g. `127.0.0.1:8081:8080`) and update `proxy_pass` and local health checks accordingly. |

Diagnostic commands:

```bash
cd /opt/stirling-pdf
docker compose ps
docker compose logs --tail=100
docker inspect -f '{{.State.OOMKilled}}' stirling-pdf
curl -fsS http://127.0.0.1:8080/api/v1/info/status
nginx -t
journalctl -u nginx -n 50 --no-pager
tail -n 50 /var/log/nginx/error.log
ss -ltnp
free -h
df -h
```

## Official references

- [Stirling PDF Docker installation](https://docs.stirlingpdf.com/Server/Install/Docker/)
- [Stirling PDF production guide and Nginx configuration](https://docs.stirlingpdf.com/Server/Production/)
- [Sign-in and security](https://docs.stirlingpdf.com/Server/Security/Sign-in-and-Security/)
- [Docker installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Certbot instructions](https://certbot.eff.org/instructions?ws=nginx&os=snap) (official snap alternative)
- [Stirling PDF GitHub](https://github.com/Stirling-Tools/Stirling-PDF)

Guide based on the official documentation checked on December 19, 2026. Configuration has not been deployed or tested against your VPS; adjust the domain, resources and existing firewall/web-server setup as necessary.

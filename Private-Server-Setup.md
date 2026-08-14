# Private Server Setup

Self-hosted SMS Gateway with **no domain and no public SSL certificate**. Runs on your own machine and connects your Android phone as an SMS gateway for ERPNext/Frappe.

> This setup is for **private/internal use only**. The phone ↔ server and Frappe → server legs use plain HTTP; only run it on a trusted local network or VPN — never expose port 3000 to the public internet without HTTPS.
>
> **Note:** *delivery* of webhooks to Frappe (incoming SMS, delivery receipts) still requires an `https://` webhook URL — the gateway server hard-rejects `http://` webhook URLs. See [Webhook Delivery](Webhook-Delivery) for the complete offline TLS recipe.

## Architecture

```
┌──────────────┐     HTTP (no HTTPS)     ┌──────────────────┐
│  ERPNext /   │ ──────────────────────> │  SMS Gateway     │
│  Frappe      │   POST /api/3rdparty    │  Private Server  │
│  Webhook     │   /v1/message           │  (Docker/Port    │
└──────────────┘                         │   3000)          │
                                         └────────┬─────────┘
                                                  │
                                         SSE / Poll│
                                                  │
                                         ┌────────▼─────────┐
                                         │  Android Phone   │
                                         │  (SMS Gateway    │
                                         │   App)           │
                                         └──────────────────┘
```

1. Your private server runs on your own machine (no cloud needed).
2. The Android app (insecure build) connects to your private server via HTTP.
3. ERPNext sends messages to your private server (3rd-party API) — also HTTP.
4. The server queues messages and the phone picks them up and sends SMS.
5. Webhook delivery (receipts / inbound SMS) goes **server → Frappe** over an
   `https://` URL — see [Webhook Delivery](Webhook-Delivery).

## Prerequisites

- **Linux server** (Ubuntu 20.04+ / Debian 11+) with Docker installed — or any machine that can run Docker
- **Android phone** with Android 5.0+ and an active SIM card
- **MySQL/MariaDB** database (can run in Docker too)
- **Same local network** (or VPN) between the ERPNext server, the SMS Gateway server, and the phone

## Option A: Docker Setup (Recommended)

### 1. Get the setup files

```bash
git clone https://github.com/Manaa-Soft/sms-gateway-setup.git
cd sms-gateway-setup
```

### 2. Edit the configuration

```bash
cp .env.example .env
cp config.yml.example config.yml   # if not already present
nano config.yml
```

**Minimum change needed** — set a strong private token:

```yaml
gateway:
  private_token: CHANGE_THIS_TO_A_STRONG_SECRET    # e.g. openssl rand -base64 32
```

### 3. Start everything with Docker Compose

```bash
# Start MySQL and SMS Gateway server
docker compose up -d

# Check status
docker compose ps

# View logs
docker compose logs -f sms-gateway
```

This starts:

- **MySQL** on port `3306`
- **SMS Gateway Server** on port `3000`
- **sms-gateway-worker** — background cleanup tasks

### 4. Verify the server is running

```bash
curl http://localhost:3000/health
```

Expected output:

```json
{"status":"pass","version":"1.45.2",...}
```

### docker-compose.yml reference

```yaml
services:
  mysql:
    image: mariadb:10.11
    container_name: sms-gateway-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-rootpassword123}
      MYSQL_DATABASE: sms_gateway_db
      MYSQL_USER: sms_user
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:-changeme123}
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "127.0.0.1:3306:3306"

  sms-gateway:
    image: ghcr.io/android-sms-gateway/server:latest
    container_name: sms-gateway
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - SSL_CERT_FILE=/app/sms-ca.crt          # only if webhooks use a private CA (see Webhook Delivery)
    volumes:
      - ./config.yml:/app/config.yml:ro
      - /etc/nginx/ssl/sms-ca.crt:/app/sms-ca.crt:ro   # only if webhooks use a private CA
    depends_on:
      mysql:
        condition: service_healthy

  sms-gateway-worker:
    image: ghcr.io/android-sms-gateway/server:latest
    container_name: sms-gateway-worker
    restart: unless-stopped
    environment:
      - SSL_CERT_FILE=/app/sms-ca.crt          # only if webhooks use a private CA (see Webhook Delivery)
    volumes:
      - ./config.yml:/app/config.yml:ro
      - /etc/nginx/ssl/sms-ca.crt:/app/sms-ca.crt:ro   # only if webhooks use a private CA
    depends_on:
      mysql:
        condition: service_healthy
    command: ["/app/app", "worker"]

volumes:
  mysql_data:
    driver: local
```

### .env.example reference

```bash
# MySQL root password
MYSQL_ROOT_PASSWORD=rootpassword123

# MySQL user password (must match config.yml database.password)
MYSQL_PASSWORD=changeme123
```

### config.yml key sections

```yaml
database:
  host: mysql            # "mysql" in Docker, "localhost" for bare metal
  port: 3306
  user: sms_user
  password: changeme123  # CHANGE THIS!
  database: sms_gateway_db

gateway:
  mode: private          # "private" = requires token for device registration
  private_token: CHANGE_ME   # CHANGE THIS! Generate: openssl rand -base64 32
  upstream_url: https://api.sms-gate.app/upstream/v1   # FCM push wake-ups

http:
  listen: 0.0.0.0:3000
  proxies:
    - "127.0.0.1"
  api:
    path: /api
```

## Option B: Bare Metal Setup

### 1. Install dependencies

```bash
sudo apt update
sudo apt install -y golang-go git mariadb-server mariadb-client
sudo systemctl enable mariadb
sudo systemctl start mariadb
sudo mysql_secure_installation
```

### 2. Create the database

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE sms_gateway_db;
CREATE USER 'sms_user'@'localhost' IDENTIFIED BY 'CHANGE_THIS_PASSWORD';
GRANT ALL PRIVILEGES ON sms_gateway_db.* TO 'sms_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 3. Build the server from source

```bash
git clone https://github.com/android-sms-gateway/server.git
cd server
go build -o sms-gateway ./cmd/sms-gateway
chmod +x sms-gateway
```

### 4. Run database migrations

```bash
./sms-gateway db:migrate up
```

### 5. Copy and edit configuration

```bash
cp ../sms-gateway-setup/config.yml ./config.yml
nano config.yml   # set database.host = localhost, gateway.private_token
```

### 6. Start the server

```bash
./sms-gateway
```

**Optional: systemd service**

```bash
sudo tee /etc/systemd/system/sms-gateway.service << 'EOF'
[Unit]
Description=SMS Gateway Server
After=network.target mariadb.service

[Service]
Type=simple
User=root
WorkingDirectory=/path/to/server
ExecStart=/path/to/server/sms-gateway
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable sms-gateway
sudo systemctl start sms-gateway
```

### 7. Start the background worker

```bash
./sms-gateway worker
```

## Reverse proxy with nginx (optional)

To expose the gateway on a different port, or add SSL later:

```nginx
# Copy to /etc/nginx/conf.d/sms-gateway.conf, edit server_name
server {
    listen 8085;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # SSE support (phone push notifications)
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
    }
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
```

For public HTTPS access, add certbot: `sudo certbot --nginx -d your-domain.com`.

> **Webhook delivery still needs HTTPS even on a private LAN.** The gateway
> server rejects any webhook URL that does not start with `https://` (there is
> no `allow_http` option). To receive delivery receipts and inbound SMS on a
> private network, terminate TLS on nginx (`listen 443` → `proxy_pass
> http://127.0.0.1:80` for Frappe) with a self-signed CA and point
> `SSL_CERT_FILE` in the gateway container at it. Full recipe:
> [Webhook Delivery](Webhook-Delivery).

## Security notes

1. **Change the private token** — `openssl rand -base64 32`
2. **Change the MySQL password** — and keep `.env` matching `config.yml`
3. **Firewall** — only allow port 3000 from your network:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 3000
```

4. **For production with public access** — put nginx with SSL in front (see above).

## Next steps

1. [Configure the Android App](Android-App-Setup)
2. [Test the gateway](Test-and-Troubleshoot)
3. [Webhook Delivery (HTTPS) setup](Webhook-Delivery)
4. [Integrate with ERPNext](ERPNext-Webhook-Setup)

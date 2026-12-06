# Reverse Proxy Setup

DOCSight listens on port **8765** by default. A reverse proxy adds TLS encryption and lets you access DOCSight via a proper domain name.

> **Note:** DOCSight already sets security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy). Your proxy does **not** need to duplicate these — doing so can cause conflicts.

DOCSight does not use WebSockets, so no special upgrade configuration is needed.

Pass the original `Host` header to DOCSight, as the examples below do. When a browser sends no `Sec-Fetch-Site` header, as over plain HTTP, DOCSight accepts a change only if its `Origin` matches DOCSight's own scheme and host; a proxy that rewrites `Host` (nginx does without `proxy_set_header Host $host`) makes such changes fail with 403.

DOCSight compresses its pages, scripts and API responses with gzip when the browser asks for it. Proxy compression is optional; a proxy that compresses on its own leaves already-encoded responses as they are.

---

## Cloudflare Tunnel (Recommended)

Cloudflare Tunnel exposes DOCSight to the internet without opening any ports on your firewall. The `cloudflared` daemon creates an outbound-only connection to Cloudflare's edge network, which handles TLS and DDoS protection.

### Prerequisites

1. A domain managed by Cloudflare (free plan works)
2. A [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) created via the Zero Trust dashboard or CLI

### Create a Tunnel

```bash
# Install cloudflared
# See https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/

# Authenticate with your Cloudflare account
cloudflared tunnel login

# Create a tunnel
cloudflared tunnel create docsight

# Route your domain to the tunnel
cloudflared tunnel route dns docsight docsight.example.com
```

This generates a credentials file at `~/.cloudflared/<TUNNEL_ID>.json`.

### Configuration File

Create `~/.cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL_ID>
credentials-file: /home/user/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: docsight.example.com
    service: http://localhost:8765
  - service: http_status:404
```

Start the tunnel:

```bash
cloudflared tunnel run docsight
```

### Docker Compose

```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel run
    environment:
      - TUNNEL_TOKEN=<your-tunnel-token>

  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    restart: unless-stopped
    expose:
      - "8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - REVERSE_PROXY=1

volumes:
  docsight_data:
```

Get `<your-tunnel-token>` from the [Zero Trust dashboard](https://one.dash.cloudflare.com/) under **Networks → Tunnels → Configure**. When using a token, the tunnel configuration (including ingress rules) is managed in the dashboard — no local config file needed.

> **Tip:** Since Cloudflare Tunnel handles TLS termination, DOCSight receives plain HTTP traffic. The `X-Forwarded-Proto` header is set to `https` by Cloudflare automatically.

---

## Caddy

Caddy handles TLS certificates automatically via Let's Encrypt — no extra setup required.

### Caddyfile

```caddyfile
docsight.example.com {
    reverse_proxy localhost:8765 {
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
}
```

That's it. Caddy obtains and renews certificates automatically.

### Docker Compose

```yaml
services:
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data

  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    restart: unless-stopped
    expose:
      - "8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - REVERSE_PROXY=1

volumes:
  caddy_data:
  docsight_data:
```

---

## Nginx

### Site Configuration

```nginx
server {
    listen 80;
    server_name docsight.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name docsight.example.com;

    ssl_certificate     /etc/letsencrypt/live/docsight.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/docsight.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8765;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Obtain certificates with [certbot](https://certbot.eff.org/):

```bash
sudo certbot --nginx -d docsight.example.com
```

### Docker Compose

```yaml
services:
  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/docsight.conf
      - /etc/letsencrypt:/etc/letsencrypt:ro

  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    restart: unless-stopped
    expose:
      - "8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - REVERSE_PROXY=1

volumes:
  docsight_data:
```

---

## Traefik

Traefik uses Docker labels for configuration and handles Let's Encrypt automatically.

### Docker Compose

```yaml
services:
  traefik:
    image: traefik:v3
    restart: unless-stopped
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
      - "--certificatesresolvers.le.acme.tlschallenge=true"
      - "--certificatesresolvers.le.acme.email=you@example.com"
      - "--certificatesresolvers.le.acme.storage=/letsencrypt/acme.json"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik_certs:/letsencrypt

  docsight:
    image: ghcr.io/itsdnns/docsight:stable
    restart: unless-stopped
    expose:
      - "8765"
    volumes:
      - docsight_data:/data
    cap_add:
      - NET_RAW
    environment:
      - REVERSE_PROXY=1
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.docsight.rule=Host(`docsight.example.com`)"
      - "traefik.http.routers.docsight.entrypoints=websecure"
      - "traefik.http.routers.docsight.tls.certresolver=le"
      - "traefik.http.services.docsight.loadbalancer.server.port=8765"

volumes:
  traefik_certs:
  docsight_data:
```

Replace `you@example.com` with your email and `docsight.example.com` with your domain.

---

## Path Prefixes

DOCSight can also run below a path on an existing site, such as `https://example.com/docsight/`. The proxy accepts only that path, removes the prefix, and forwards the rest to DOCSight at `/`. DOCSight then generates every link, asset, cookie, manifest, and service-worker URL under the prefix.

Two settings exist for two different jobs:

- `REVERSE_PROXY=N` trusts exactly `N` proxy hops for the forwarded client address and protocol, and enables secure session cookies. `true`, `yes` and `on` mean one hop; `false`, `no`, `off` and `0` turn it off, and other values are ignored.
- `BASE_PATH` or `REVERSE_PROXY_PREFIX=N` tells DOCSight its external path prefix.

Neither setting turns on the other. Behind a TLS proxy you usually want `REVERSE_PROXY=1` in addition to one of the prefix settings.

### Explicit mode (recommended)

Use this when you know the prefix before starting the container:

```yaml
    environment:
      - BASE_PATH=/docsight
```

The proxy strips `/docsight` and clears any `X-Forwarded-Prefix` header sent by the client. DOCSight still receives `/health`, `/api/config`, and every other path at the root of its local listener; it uses `BASE_PATH` only when generating external URLs and the cookie scope:

```nginx
location = /docsight {
    return 308 /docsight/;
}

location /docsight/ {
    proxy_set_header X-Forwarded-Prefix "";
    proxy_set_header Host $host;
    proxy_pass http://127.0.0.1:8765/;
}
```

The trailing slash on `proxy_pass` is what makes Nginx strip the matched `/docsight/` prefix. In a Docker Compose stack, use the service name instead, for example `proxy_pass http://docsight:8765/;`.

### Trusted-prefix mode

Use this only when the prefix must come from the proxy configuration:

```yaml
    environment:
      - REVERSE_PROXY_PREFIX=1
```

The number is the exact count of trusted proxies that set `X-Forwarded-Prefix`, read from right to left. The edge proxy must **replace** the header instead of appending to it:

```nginx
location = /docsight {
    return 308 /docsight/;
}

location /docsight/ {
    proxy_set_header X-Forwarded-Prefix /docsight;
    proxy_set_header Host $host;
    proxy_pass http://127.0.0.1:8765/;
}
```

In this mode every request must carry a valid prefix from the trusted proxies. A request with a missing, short, malformed, or ambiguous `X-Forwarded-Prefix` gets a plain `400 Bad Request`. This includes requests sent to the container directly, bypassing the proxy.

For several prefix-setting proxies in a row, set `REVERSE_PROXY_PREFIX` to their exact count and make sure the complete chain of `X-Forwarded-Prefix` values arrives. Values are selected from right to left, and a chain that is shorter than the configured count fails closed.

### Both settings together

You may set `BASE_PATH` and `REVERSE_PROXY_PREFIX` at the same time as a deployment check. DOCSight then requires the selected trusted header, the explicit `BASE_PATH`, and any `SCRIPT_NAME` already set by the WSGI server to agree after normalization, and rejects requests where they differ. `BASE_PATH=/` is an explicit root value and must agree with a selected `/` header entry.

### Rules for the proxy

- Forward only the prefix. `/health`, `/api`, `/static`, `/sw.js`, and every other DOCSight path must not be reachable outside it on the public site.
- Keep DOCSight on one origin: the UI, API, manifest, service worker, exports, and login all stay under the same prefix.
- A container has one prefix. With `BASE_PATH` set, opening the container port directly, without the prefix, loads a page whose links and assets point under the prefix and fail. Use the proxied address.

Caddy and Traefik work the same way: strip the prefix before forwarding, and either clear `X-Forwarded-Prefix` (explicit mode) or replace it with the prefix (trusted-prefix mode).

### Container healthcheck

The image healthcheck always requests the local upstream URL `http://localhost:${WEB_PORT:-8765}/health` inside the container. It never adds the external prefix, because the production proxy strips the prefix before forwarding.

- Root mode and explicit `BASE_PATH` mode need no prefix header.
- Trusted-prefix mode sends a fixed, valid synthetic prefix chain sized for the configured `REVERSE_PROXY_PREFIX` hop count.
- When both settings are combined, the healthcheck sends the explicit prefix for every chain entry, including `/` for an explicit root, so the agreement check is exercised as well.

Invalid configuration, network failures, non-2xx responses, malformed JSON, or a response whose `status` is not `ok` mark the container unhealthy. Healthcheck failures print only a short generic message; request headers, response bodies, prefixes, and ingress-like values are not printed.

### Platform wrappers and authentication

DOCSight does not query a platform supervisor or consume platform identity headers. A wrapper, such as a [Home Assistant](Home-Assistant) add-on, may obtain its platform-assigned path and set an explicit `BASE_PATH` before DOCSight starts. The wrapper must still enforce prefix stripping and the same-origin rules above.

Home Assistant can authenticate access to its Ingress gateway, but DOCSight does not inherit Home Assistant identity or session state. DOCSight's own admin-password protection stays active; apply the same network-access controls you would use for any other DOCSight deployment. The implementation is described in [Architecture](Architecture#reverse-proxy-mount-contract).

---

## Verifying Your Setup

After starting your proxy, verify the connection:

```bash
curl -I https://docsight.example.com
```

You should see headers like `Strict-Transport-Security` and `X-Frame-Options` in the response — these come from DOCSight itself.

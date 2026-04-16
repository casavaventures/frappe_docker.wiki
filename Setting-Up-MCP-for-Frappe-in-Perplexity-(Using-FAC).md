# Frappe MCP + Perplexity Integration Guide

> Production-grade guide for connecting Frappe/ERPNext to Perplexity AI using
> [FAC (Frappe Assistant Core)](https://github.com/buildswithpaul/Frappe_Assistant_Core).

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step 1: Install FAC](#step-1-install-fac)
4. [Step 2: Configure HTTPS for Your Deployment](#step-2-configure-https-for-your-deployment)
   - [Scenario A: Cloudflare Tunnel](#scenario-a-cloudflare-tunnel)
   - [Scenario B: AWS + Nginx](#scenario-b-aws--nginx)
   - [Scenario C: AWS + Caddy](#scenario-c-aws--caddy)
5. [Step 3: Create OAuth Client](#step-3-create-oauth-client)
6. [Step 4: Add Connector in Perplexity](#step-4-add-connector-in-perplexity)
7. [Step 5: Using It](#step-5-using-it)
8. [Security Hardening](#security-hardening)
9. [Monitoring & Audit](#monitoring--audit)
10. [Troubleshooting](#troubleshooting)
11. [Reference](#reference)

---

## Overview

```mermaid
graph LR
    A["Perplexity AI"] -->|"OAuth 2.0 + MCP<br/>Streamable HTTP"| B["Your Frappe Site<br/>/api/method/frappe_assistant_core<br/>.api.fac_endpoint.handle_mcp"]
    B --> C["ERPNext Database"]

    style A fill:#1a1a2e,stroke:#00d4ff,color:#fff
    style B fill:#0f3460,stroke:#e94560,color:#fff
    style C fill:#16213e,stroke:#00d4ff,color:#fff
```

FAC installs as a native Frappe app — **no separate MCP server, no extra process, no extra port.** Your Frappe site becomes the MCP server.

| Feature | Details |
|---------|---------|
| **MCP Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.0 / OIDC (Authorization Code + PKCE) |
| **Built-in Tools** | 21 tools (CRUD, search, reports, analytics) |
| **Audit Logging** | Full trail of all LLM interactions |
| **Plugin System** | Extensible with custom tools |

---

## Prerequisites

- Frappe/ERPNext v14+ with a running site
- Domain with valid SSL certificate (HTTPS required by Perplexity)
- Perplexity Pro or Enterprise account (custom connectors require paid plan)
- One of: Cloudflare Tunnel, Nginx + Let's Encrypt, or Caddy

---

## Step 1: Install FAC

```bash
cd /path/to/frappe-bench

# Get the app
bench get-app https://github.com/buildswithpaul/Frappe_Assistant_Core

# Install on your site
bench --site your-site.com install-app frappe_assistant_core

# Run migrations
bench --site your-site.com migrate

# Restart (dev mode)
bench restart

# Or restart (production)
sudo supervisorctl restart all
```

### Verify Installation

Navigate to `https://your-site.com/app/fac-admin` — you should see the **Assistant Core Settings** page.

---

## Step 2: Configure HTTPS for Your Deployment

> [!CAUTION]
> **This is the most critical step.** Frappe's `get_server_url()` builds OAuth
> URLs from the incoming request. If your reverse proxy / tunnel forwards
> requests as HTTP internally, all OAuth URLs will use `http://` instead of
> `https://`, breaking the entire OAuth flow.

### Scenario A: Cloudflare Tunnel

Cloudflare terminates SSL and forwards `http://` to your Frappe on port 8000.

**Problem:** OAuth discovery returns `http://` URLs.

**Fix:** Create a Social Login Key so Frappe uses the correct base URL:

```bash
cd /path/to/frappe-bench/sites
../env/bin/python -c "
import frappe
frappe.init(site='your-site.com')
frappe.connect()

doc = frappe.new_doc('Social Login Key')
doc.name = 'frappe'
doc.provider_name = 'Frappe'
doc.base_url = 'https://your-site.com'
doc.authorize_url = '/api/method/frappe.integrations.oauth2.authorize'
doc.access_token_url = '/api/method/frappe.integrations.oauth2.get_token'
doc.enable_social_login = 0
doc.flags.ignore_validate = True
doc.flags.ignore_mandatory = True
doc.insert(ignore_permissions=True)
frappe.db.commit()
print('Done!')
frappe.destroy()
"
```

**No Nginx/Caddy config needed** — Cloudflare handles SSL and proxying.

---

### Scenario B: AWS + Nginx

Typical production Frappe setup on AWS EC2 / ECS with Nginx as reverse proxy and Let's Encrypt SSL.

#### 1. Nginx Configuration

Create or update `/etc/nginx/conf.d/your-site.com.conf`:

```nginx
upstream frappe-bench {
    server 127.0.0.1:8000 fail_timeout=0;
}

upstream socketio-server {
    server 127.0.0.1:9000 fail_timeout=0;
}

server {
    listen 80;
    server_name your-site.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-site.com;

    # SSL (Let's Encrypt)
    ssl_certificate     /etc/letsencrypt/live/your-site.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-site.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    # Max upload size (for Frappe file uploads)
    client_max_body_size 50m;

    # ──────────────────────────────────────────────
    # CRITICAL: Pass correct headers for OAuth/MCP
    # ──────────────────────────────────────────────
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;   # ← THIS IS KEY
    proxy_set_header X-Forwarded-Host  $host;
    proxy_set_header X-Forwarded-Port  $server_port;

    # ──────────────────────────────────────────────
    # MCP Endpoint — allow streaming responses
    # ──────────────────────────────────────────────
    location /api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp {
        proxy_pass http://frappe-bench;
        proxy_http_version 1.1;
        proxy_buffering off;              # Required for SSE/streaming
        proxy_cache off;
        proxy_read_timeout 300s;          # MCP requests can be long
        proxy_connect_timeout 300s;

        # CORS for Perplexity
        add_header Access-Control-Allow-Origin "https://www.perplexity.ai" always;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Authorization, Content-Type, Mcp-Session-Id" always;

        if ($request_method = OPTIONS) {
            return 204;
        }
    }

    # ──────────────────────────────────────────────
    # OAuth & Well-Known endpoints
    # ──────────────────────────────────────────────
    location /.well-known/ {
        proxy_pass http://frappe-bench;

        # CORS for OAuth discovery
        add_header Access-Control-Allow-Origin "*" always;
        add_header Access-Control-Allow-Methods "GET, OPTIONS" always;
    }

    location /api/method/frappe.integrations.oauth2. {
        proxy_pass http://frappe-bench;
    }

    location /api/method/frappe_assistant_core.api.oauth {
        proxy_pass http://frappe-bench;
    }

    # ──────────────────────────────────────────────
    # Standard Frappe locations
    # ──────────────────────────────────────────────
    location /assets {
        alias /path/to/frappe-bench/sites/assets;
        add_header Cache-Control "max-age=31536000";
    }

    location /files {
        alias /path/to/frappe-bench/sites/your-site.com/public/files;
    }

    location /socket.io {
        proxy_pass http://socketio-server;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    location / {
        proxy_pass http://frappe-bench;
    }
}
```

> [!IMPORTANT]
> The `X-Forwarded-Proto` header is critical. Without it, Frappe doesn't know
> the original request was HTTPS and generates `http://` OAuth URLs.

#### 2. Make Frappe Trust the Proxy Headers

Add to `site_config.json`:

```json
{
  "host_name": "https://your-site.com",
  "domains": ["your-site.com"]
}
```

#### 3. Set Social Login Key

Even with `X-Forwarded-Proto`, Frappe's `get_server_url()` may not respect it.
Set the Social Login Key as the definitive fix:

```bash
cd /path/to/frappe-bench/sites
../env/bin/python -c "
import frappe
frappe.init(site='your-site.com')
frappe.connect()
doc = frappe.new_doc('Social Login Key')
doc.name = 'frappe'
doc.provider_name = 'Frappe'
doc.base_url = 'https://your-site.com'
doc.authorize_url = '/api/method/frappe.integrations.oauth2.authorize'
doc.access_token_url = '/api/method/frappe.integrations.oauth2.get_token'
doc.enable_social_login = 0
doc.flags.ignore_validate = True
doc.flags.ignore_mandatory = True
doc.insert(ignore_permissions=True)
frappe.db.commit()
frappe.destroy()
"
```

#### 4. SSL with Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d your-site.com
sudo systemctl reload nginx
```

#### 5. Test and Reload

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo supervisorctl restart all
```

---

### Scenario C: AWS + Caddy

Caddy auto-provisions SSL certificates and handles HTTPS transparently.

#### 1. Install Caddy

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

#### 2. Caddyfile Configuration

Create `/etc/caddy/Caddyfile`:

```caddyfile
your-site.com {
    # Caddy auto-provisions SSL via Let's Encrypt — no manual setup needed

    # ──────────────────────────────────────────────
    # MCP Endpoint — disable buffering for streaming
    # ──────────────────────────────────────────────
    @mcp path /api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp
    handle @mcp {
        reverse_proxy localhost:8000 {
            flush_interval -1
            transport http {
                read_timeout 300s
            }
        }
        header {
            Access-Control-Allow-Origin "https://www.perplexity.ai"
            Access-Control-Allow-Methods "GET, POST, OPTIONS"
            Access-Control-Allow-Headers "Authorization, Content-Type, Mcp-Session-Id"
        }
    }

    # ──────────────────────────────────────────────
    # Well-Known & OAuth endpoints
    # ──────────────────────────────────────────────
    @wellknown path /.well-known/*
    handle @wellknown {
        reverse_proxy localhost:8000
        header Access-Control-Allow-Origin "*"
    }

    # ──────────────────────────────────────────────
    # Socket.IO
    # ──────────────────────────────────────────────
    @socketio path /socket.io/*
    handle @socketio {
        reverse_proxy localhost:9000
    }

    # ──────────────────────────────────────────────
    # Static assets
    # ──────────────────────────────────────────────
    handle /assets/* {
        root * /path/to/frappe-bench/sites
        file_server
    }

    # ──────────────────────────────────────────────
    # Default — proxy to Frappe
    # ──────────────────────────────────────────────
    handle {
        reverse_proxy localhost:8000 {
            header_up X-Forwarded-Proto {scheme}
            header_up X-Real-IP {remote_host}
        }
    }
}
```

> [!TIP]
> Caddy automatically handles HTTPS certificates via Let's Encrypt — no
> `certbot` or manual SSL setup needed. Just point your DNS A record to
> the server IP and Caddy does the rest.

#### 3. Set Social Login Key

Same as other scenarios:

```bash
cd /path/to/frappe-bench/sites
../env/bin/python -c "
import frappe
frappe.init(site='your-site.com')
frappe.connect()
doc = frappe.new_doc('Social Login Key')
doc.name = 'frappe'
doc.provider_name = 'Frappe'
doc.base_url = 'https://your-site.com'
doc.authorize_url = '/api/method/frappe.integrations.oauth2.authorize'
doc.access_token_url = '/api/method/frappe.integrations.oauth2.get_token'
doc.enable_social_login = 0
doc.flags.ignore_validate = True
doc.flags.ignore_mandatory = True
doc.insert(ignore_permissions=True)
frappe.db.commit()
frappe.destroy()
"
```

#### 4. Start Caddy

```bash
sudo systemctl enable caddy
sudo systemctl start caddy
sudo supervisorctl restart all
```

---

### Verify HTTPS (All Scenarios)

After configuring your deployment, verify the discovery endpoint:

```bash
curl -s https://your-site.com/.well-known/openid-configuration | python3 -m json.tool
```

**Expected:** All URLs start with `https://your-site.com/...`

**If you see `http://`:** The Social Login Key is not set correctly. Re-run Step 2.

---

## Step 3: Create OAuth Client

Go to `https://your-site.com/app/oauth-client/new`

| Field | Value |
|-------|-------|
| **App Name** | `Perplexity` |
| **Skip Authorization** | ☐ Unchecked |
| **Allowed Roles** | `Desk User` |
| **Scopes** | `all openid` |
| **Grant Type** | `Authorization Code` |
| **Response Type** | `Code` |
| **Redirect URIs** | `https://www.perplexity.ai/rest/connections/oauth_callback` |
| **Default Redirect URI** | `https://www.perplexity.ai/rest/connections/oauth_callback` |

> [!IMPORTANT]
> The redirect URI **must be exactly**:
> ```
> https://www.perplexity.ai/rest/connections/oauth_callback
> ```
> Any other URI will cause `"Mismatching redirect URI"` error.

After saving, copy the **Client ID** and **Client Secret**.

---

## Step 4: Add Connector in Perplexity

Go to **Settings → Connectors → + Custom Connector**

| Field | Value |
|-------|-------|
| **Name** | `Frappe ERP` |
| **Description** | `ERPNext at your-site.com` |
| **MCP Server URL** | `https://your-site.com/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp` |

**Advanced → Authentication → OAuth:**

| Field | Value |
|-------|-------|
| **Client ID** | *(from Step 3)* |
| **Client Secret** | *(from Step 3)* |

Click **Add** → log in on your Frappe site → approve access. Connector shows ✅.

---

## Step 5: Using It

> [!WARNING]
> Perplexity may not automatically invoke your connector. Explicitly
> reference it in your prompt to ensure it's used.

### How to trigger the connector

```
✅ "Using my Frappe ERP connector, list all customers"
✅ "Use the Frappe connector to show me Sales Invoices from April"
✅ "Connect to my ERP and search for Item 'Widget'"
✅ "@Frappe list all open Purchase Orders"

❌ "List all customers"  ← Perplexity may give a generic answer
```

### Example prompts

| Prompt | MCP Tool Used |
|--------|---------------|
| *"Using Frappe connector, list all customers"* | `list_documents` |
| *"Search for Item 'Widget' in my ERP"* | `search_documents` |
| *"Show me all unpaid Sales Invoices"* | `list_documents` (with filters) |
| *"Create a new customer Test Corp"* | `create_document` |
| *"What DocTypes are available?"* | `search_doctype` |
| *"Show me this month's sales report"* | `generate_report` |
| *"Get details of SO-00042"* | `get_document` |

### Tips

- Look for a **🔧 tools icon** or **connector toggle** near the input box
- Check the **"Sources"** section in the response to confirm it used your connector
- If it doesn't work, try: *"Run the list_documents tool from my Frappe connector"*

---

## Security Hardening

### 1. Restrict OAuth Scopes

Instead of `all openid`, limit access:

```
openid
```

Then create specific FAC permissions in **Assistant Core Settings → Security** tab.

### 2. Restrict Allowed Roles

In the OAuth Client, set **Allowed Roles** to a specific role (not `System Manager`):

```
Desk User
```

### 3. CORS Restrictions

In `site_config.json`, restrict CORS to Perplexity only:

```json
{
  "oauth_cors_allowed_origins": "https://www.perplexity.ai"
}
```

In FAC Admin → **OAuth** tab → **Allowed Public Client Origins**:
```
https://www.perplexity.ai
```

### 4. Rate Limiting (Nginx)

Add to your Nginx config:

```nginx
# At the top of the http block
limit_req_zone $binary_remote_addr zone=mcp:10m rate=30r/m;

# Inside the MCP location block
location /api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp {
    limit_req zone=mcp burst=10 nodelay;
    # ... rest of config
}
```

### 5. Rate Limiting (Caddy)

```caddyfile
# Install rate limit plugin or use Caddy's built-in limits
@mcp path /api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp
handle @mcp {
    rate_limit {remote.ip} 30r/m
    reverse_proxy localhost:8000
}
```

### 6. Firewall (AWS Security Group)

Ensure only ports 80 and 443 are open. Frappe's port 8000 should **never** be exposed directly:

```
Inbound Rules:
- Port 80  (HTTP)   → 0.0.0.0/0    (redirect to HTTPS)
- Port 443 (HTTPS)  → 0.0.0.0/0    (Nginx/Caddy)
- Port 22  (SSH)    → Your IP only
- Port 8000         → NOT exposed   (internal only)
```

---

## Monitoring & Audit

### FAC Audit Trail

FAC logs all LLM interactions. View at:
```
https://your-site.com/app/fac-admin
```

Check the **Security** tab for audit logs of tool calls, user actions, and token usage.

### Log Files

```bash
# FAC-specific logs
tail -f logs/frappe_assistant_core.*.log

# OAuth errors
grep -i "oauth\|redirect\|mismatch" logs/frappe.log

# General Frappe errors
tail -f logs/frappe.log
```

### Health Check Endpoint

Test MCP endpoint health:

```bash
curl -s -o /dev/null -w "%{http_code}" \
  https://your-site.com/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp

# Should return 200 or 405 (method not allowed for GET — that's OK)
```

Test OAuth discovery:

```bash
curl -s https://your-site.com/.well-known/openid-configuration | python3 -m json.tool
```

---

## Troubleshooting

### OAuth Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Mismatching redirect URI` | Redirect URI doesn't match | Set to exactly `https://www.perplexity.ai/rest/connections/oauth_callback` in OAuth Client |
| `http://` in discovery URLs | SSL termination at proxy | Set `Social Login Key` → `frappe` → `base_url` to `https://your-site.com` |
| `:8000` in URLs | Dev mode port leaking | Same fix as above — Social Login Key overrides request URL |
| `Access Denied` on authorize | User role mismatch | User must have the role listed in OAuth Client's "Allowed Roles" |

### Nginx / Proxy Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `502 Bad Gateway` | Frappe not running | Check: `sudo supervisorctl status` or `bench start` |
| `504 Gateway Timeout` | MCP request too slow | Increase `proxy_read_timeout` to `300s` |
| CORS error in browser | Missing CORS headers | Add `Access-Control-Allow-Origin` header in Nginx/Caddy |
| `Connection refused` | Port 8000 not listening | Verify Gunicorn is running: `ss -tlnp \| grep 8000` |

### Perplexity / MCP Errors

| Error | Cause | Fix |
|-------|-------|-----|
| Perplexity gives generic answer | Connector not invoked | Say *"Using my Frappe connector, ..."* explicitly |
| Tools not loading | MCP endpoint issue | Test: `curl -X POST https://your-site.com/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'` |
| `FAC Admin page not found` | Migration not run | Run: `bench --site your-site.com migrate` |
| Token expired | OAuth token TTL | Re-authorize in Perplexity connectors settings |

---

## Reference

### URLs

| What | URL |
|------|-----|
| **MCP Endpoint** | `https://your-site.com/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp` |
| **OAuth Discovery** | `https://your-site.com/.well-known/openid-configuration` |
| **Authorization** | `https://your-site.com/api/method/frappe.integrations.oauth2.authorize` |
| **Token** | `https://your-site.com/api/method/frappe.integrations.oauth2.get_token` |
| **User Info** | `https://your-site.com/api/method/frappe.integrations.oauth2.openid_profile` |
| **FAC Admin** | `https://your-site.com/app/fac-admin` |
| **Perplexity Redirect URI** | `https://www.perplexity.ai/rest/connections/oauth_callback` |

### FAC Built-in Tools (21)

| Category | Tools |
|----------|-------|
| **Document CRUD** | `create_document`, `get_document`, `update_document`, `delete_document`, `submit_document` |
| **Search** | `search_documents`, `search_doctype`, `search_link`, `list_documents` |
| **Schema** | `get_doctype_info` |
| **Reporting** | `generate_report`, `report_list`, `report_requirements` |
| **Workflow** | `run_workflow` |
| **Web** | `chatgpt_fetch`, `chatgpt_search` |

### Deployment Comparison

| | Cloudflare Tunnel | AWS + Nginx | AWS + Caddy |
|---|---|---|---|
| **SSL** | Cloudflare manages | Let's Encrypt + certbot | Auto (built-in) |
| **Setup complexity** | Lowest | High | Medium |
| **Production ready** | Dev/staging | ✅ Yes | ✅ Yes |
| **Streaming support** | ✅ Auto | Needs `proxy_buffering off` | Needs `flush_interval -1` |
| **Rate limiting** | Cloudflare WAF | `limit_req` module | Plugin or middleware |
| **Cost** | Free (for tunnels) | EC2 + domain | EC2 + domain |
| **Key config** | Social Login Key | Social Login Key + `X-Forwarded-Proto` | Social Login Key + `header_up` |

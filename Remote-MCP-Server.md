# Remote MCP Server

**Deploy CBrowser as a remote MCP server for claude.ai custom connectors.**

This guide shows how to set up CBrowser on your own server so your entire team can use it through claude.ai without local installation.

> **Version:** 10.0.0 | **Auth:** OAuth 2.1 + API Keys | **Tools:** 43

---

## Why Remote MCP?

| Local MCP (Claude Desktop) | Remote MCP (claude.ai) |
|---------------------------|------------------------|
| Requires local installation | Zero installation for users |
| One user per machine | Entire team shares one server |
| Works offline | Requires internet |
| Browser runs locally | Browser runs on server |

---

## Quick Start

### Option 1: Public Demo Server (Rate Limited)

Try CBrowser without any setup:

| | |
|---|---|
| **URL** | `https://cbrowser-mcp-demo.wyldfyre.ai/mcp` |
| **Auth** | None required |
| **Rate Limit** | 5 requests/minute, burst of 10 |
| **Purpose** | Evaluation only |

1. Go to [claude.ai](https://claude.ai)
2. Open **Settings → Integrations → Custom MCP Servers**
3. Add: `https://cbrowser-mcp-demo.wyldfyre.ai/mcp`
4. Click **Connect**

### Option 2: Authenticated Server (Full Access)

For production use with Auth0 OAuth:

| | |
|---|---|
| **URL** | `https://cbrowser-mcp.wyldfyre.ai/mcp` |
| **Auth** | Auth0 OAuth 2.1 |
| **Rate Limit** | None |
| **Purpose** | Production use |

1. Go to [claude.ai](https://claude.ai)
2. Open **Settings → Integrations → Custom MCP Servers**
3. Add: `https://cbrowser-mcp.wyldfyre.ai/mcp`
4. Complete the Auth0 login flow when prompted
5. You now have 43 browser automation tools available!

---

## Architecture

```
┌─────────────────┐     HTTPS      ┌─────────────────┐     HTTP      ┌─────────────────┐
│   claude.ai     │ ──────────────>│  Nginx/Caddy    │ ────────────> │ CBrowser MCP    │
│  (Custom MCP)   │   :443         │  Reverse Proxy  │  :3100        │    Server       │
└─────────────────┘                └─────────────────┘               └─────────────────┘
                                          │
                                   ┌──────┴──────┐
                                   │ Cloudflare  │ (optional)
                                   │   or SSL    │
                                   └─────────────┘
```

---

## Prerequisites

| Requirement | Minimum |
|-------------|---------|
| **OS** | Ubuntu 20.04+ |
| **RAM** | 2 GB |
| **CPU** | 2 cores |
| **Storage** | 10 GB |
| **Node.js** | 18+ |
| **Domain** | Required |
| **SSL** | Required |

---

## Deployment Steps

### Step 1: Install CBrowser

```bash
# Create directory
sudo mkdir -p /opt/cbrowser
cd /opt/cbrowser

# Install
npm init -y
npm install cbrowser

# Install browsers
npx playwright install chromium firefox webkit
npx playwright install-deps
```

### Step 2: Create Systemd Service

```bash
sudo nano /etc/systemd/system/cbrowser-mcp.service
```

```ini
[Unit]
Description=CBrowser Remote MCP Server
After=network.target

[Service]
Type=simple
User=YOUR_USER
Group=YOUR_GROUP
WorkingDirectory=/opt/cbrowser

ExecStartPre=/bin/bash -c 'mkdir -p /home/YOUR_USER/.cbrowser/{sessions,screenshots,videos,har,personas,scenarios,helpers,audit,baselines,browser-state,cache,journeys,performance,visual,tests,repairs,config,visual-baselines,cross-browser,responsive,ab-comparison}'
ExecStart=/usr/bin/node node_modules/cbrowser/dist/mcp-server-remote.js

Restart=on-failure
RestartSec=5

Environment=NODE_ENV=production
Environment=PORT=3100
Environment=HOST=127.0.0.1
Environment=MCP_SESSION_MODE=stateless

# Authentication (choose one or both)
# API Key authentication
Environment=MCP_API_KEY=your-secure-api-key

# Auth0 OAuth (for claude.ai)
Environment=AUTH0_DOMAIN=your-tenant.auth0.com
Environment=AUTH0_AUDIENCE=https://your-domain.com/

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable cbrowser-mcp
sudo systemctl start cbrowser-mcp
```

### Step 3: Configure Nginx

```bash
sudo nano /etc/nginx/sites-available/cbrowser-mcp.conf
```

```nginx
server {
    listen 443 ssl http2;
    server_name cbrowser-mcp.yourdomain.com;

    ssl_certificate /etc/ssl/certs/your-cert.pem;
    ssl_certificate_key /etc/ssl/private/your-key.key;

    location / {
        proxy_pass http://127.0.0.1:3100;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_connect_timeout 300s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
        proxy_buffering off;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/cbrowser-mcp.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

### Step 4: Connect to Claude.ai

**With Auth0 OAuth (recommended):**

1. Go to **claude.ai → Settings → Integrations → Custom MCP Servers**
2. Add URL: `https://cbrowser-mcp.yourdomain.com/mcp`
3. Claude.ai will automatically discover OAuth via `/.well-known/oauth-protected-resource`
4. Complete the Auth0 login flow when prompted
5. The connector will be enabled after successful authentication

**With API Key:**

1. Go to **claude.ai → Settings → Integrations → Custom MCP Servers**
2. Add URL: `https://cbrowser-mcp.yourdomain.com/mcp`
3. Add header: `Authorization: Bearer your-api-key`
4. Click **Connect**

---

## Available Tools

The remote MCP server provides 43 tools:

### Core Tools

| Tool | Description |
|------|-------------|
| `navigate` | Navigate to URL and capture screenshot |
| `screenshot` | Take screenshot of current page |
| `click` / `smart_click` | Click elements with AI retry |
| `fill` | Fill form fields |
| `scroll` | Scroll page |
| `press_key` | Press keyboard keys |

### Analysis Tools

| Tool | Description |
|------|-------------|
| `assert` | Natural language assertions |
| `analyze_page` | Analyze page structure |
| `extract` | Extract data from page |
| `hunt_bugs` | Autonomous bug discovery |
| `chaos_test` | Chaos engineering tests |

### Testing Tools

| Tool | Description |
|------|-------------|
| `generate_tests` | Generate test scenarios |
| `test_suite` | Run natural language tests |
| `repair_tests` | Auto-repair broken tests |
| `flaky_check` | Detect flaky tests |

### Visual Regression

| Tool | Description |
|------|-------------|
| `visual_baseline` | Capture visual baseline |
| `visual_compare` | Compare against baseline |
| `responsive_test` | Test across viewports |
| `cross_browser_test` | Test across browsers |
| `ab_compare` | Compare two URLs |

### Persona Testing

| Tool | Description |
|------|-------------|
| `journey` | Run autonomous journey |
| `compare_personas` | Compare user types |
| `create_persona` | Create custom persona |
| `list_personas` | List available personas |

### Session Bridge (API-Free Cognitive Features)

These tools enable Claude to orchestrate cognitive user simulation without requiring an API key on the server:

| Tool | Description |
|------|-------------|
| `compare_personas_init` | Initialize comparison session with persona profiles |
| `compare_personas_record_result` | Record journey outcome for a persona |
| `compare_personas_summarize` | Generate comparison report from recorded results |

### Session Management

| Tool | Description |
|------|-------------|
| `save_session` | Save browser state |
| `load_session` | Restore browser state |
| `list_sessions` | List saved sessions |

---

## Security Considerations

### Authentication (v7.4.6+)

CBrowser supports **dual authentication** - both can be enabled simultaneously:

#### Auth0 OAuth (for claude.ai)

OAuth 2.1 with PKCE for secure claude.ai integration:

```bash
# Add to systemd service
Environment=AUTH0_DOMAIN=your-tenant.auth0.com
Environment=AUTH0_AUDIENCE=https://your-server.com/
```

Features:
- **OAuth 2.1 with PKCE** - Secure authorization flow
- **JWT & Opaque Token Support** - Validates both via JWKS and userinfo
- **30-Minute Token Caching** - Avoids Auth0 rate limits
- **Protected Resource Metadata** - `/.well-known/oauth-protected-resource`

See [Auth0 Setup Guide](https://github.com/alexandriashai/cbrowser/blob/main/docs/AUTH0-SETUP.md) for full configuration.

#### API Keys (for Claude Code CLI)

Simple API key authentication for programmatic access:

```bash
# Single key
Environment=MCP_API_KEY=your-secret-key

# Multiple keys
Environment=MCP_API_KEYS=key1,key2,key3
```

Usage:
```bash
# Bearer token (recommended)
curl -H "Authorization: Bearer your-api-key" https://your-server/mcp

# X-API-Key header
curl -H "X-API-Key: your-api-key" https://your-server/mcp
```

#### Public Endpoints (No Auth)

These endpoints are always accessible:
- `/health` - Health check
- `/info` - Server info
- `/.well-known/oauth-protected-resource` - OAuth metadata

### Rate Limiting

Add to nginx:

```nginx
limit_req_zone $binary_remote_addr zone=mcp:10m rate=10r/s;

location / {
    limit_req zone=mcp burst=20 nodelay;
    # ... rest of config
}
```

---

## Monitoring

### Health Check

```bash
curl https://your-domain.com/health
# {"status":"ok","version":"7.4.6","auth":true,"auth_methods":{"api_key":true,"oauth":true}}
```

### OAuth Metadata

```bash
curl https://your-domain.com/.well-known/oauth-protected-resource
# {
#   "resource": "https://your-domain.com",
#   "authorization_servers": ["https://your-tenant.auth0.com"],
#   "bearer_methods_supported": ["header"],
#   "scopes_supported": ["openid", "profile", "cbrowser:read", "cbrowser:write"]
# }
```

### View Logs

```bash
sudo journalctl -u cbrowser-mcp -f
```

---

## Troubleshooting

### Service Won't Start

```bash
# Check logs
sudo journalctl -u cbrowser-mcp -n 50

# Common fixes
sudo chown -R $USER:$USER /home/$USER/.cbrowser
npx playwright install
```

### Connection Fails in Claude

1. Verify URL ends with `/mcp`
2. Check SSL certificate: `curl -v https://your-domain/health`
3. Ensure Accept header support

### Browser Timeout

```bash
# Install dependencies
npx playwright install-deps
```

---

## Full Documentation

For complete deployment guide with Cloudflare configuration, Docker setup, and more:

**[Remote MCP Server Guide](https://github.com/alexandriashai/cbrowser/blob/main/docs/REMOTE-MCP-SERVER.md)**

---

## Related

- [[MCP Server]] - Local MCP for Claude Desktop
- [[Getting Started]] - Basic CBrowser setup
- [[Constitutional Safety]] - Safety in automation
- [Auth0 Setup Guide](https://github.com/alexandriashai/cbrowser/blob/main/docs/AUTH0-SETUP.md) - Full OAuth configuration
- [Remote MCP Deployment Guide](https://github.com/alexandriashai/cbrowser/blob/main/docs/REMOTE-MCP-SERVER.md) - Complete deployment docs

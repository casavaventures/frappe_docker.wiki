> [!TIP]
> **FAC (Frappe Assistant Core)** is the best MCP server for Frappe/ERPNext.
> It installs as a native Frappe app — no separate server, no extra tunnel needed.
> 203⭐ on GitHub, 21 built-in tools, full OAuth 2.0, audit logging.

## Architecture

```mermaid
graph LR
    A["Perplexity AI"] -->|"OAuth 2.0 + MCP<br/>Streamable HTTP"| B["erp.buyhomemade.online<br/>/api/method/frappe_assistant_core<br/>.api.fac_endpoint.handle_mcp"]
    B --> C["ERPNext Database<br/>Documents, Reports, etc."]

    style A fill:#1a1a2e,stroke:#00d4ff,color:#fff
    style B fill:#0f3460,stroke:#e94560,color:#fff
    style C fill:#16213e,stroke:#00d4ff,color:#fff
```

**No separate MCP server needed.** FAC turns your Frappe site itself into the MCP server.

---

## Step 1: Install FAC on Your Bench

```bash
cd /workspace/development/frappe-bench

# Get the app
bench get-app https://github.com/buildswithpaul/Frappe_Assistant_Core

# Install on your site
bench --site localhost install-app frappe_assistant_core

# Restart to load the app
bench restart
```

After installation, verify by navigating to:
```
https://erp.buyhomemade.online/app/fac-admin
```

You should see the **FAC Admin** page with your MCP Endpoint URL.

---

## Step 2: Get Your MCP Endpoint URL

1. Go to: `https://erp.buyhomemade.online/app/fac-admin`
2. Copy the **MCP Endpoint URL** shown on the page. It will be:

```
https://erp.buyhomemade.online/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp
```

> [!NOTE]
> This is your **MCP Server URL** — the only URL you need for Perplexity.
> No separate server, no `mcp.buyhomemade.online` subdomain needed.

---

## Step 3: Configure OAuth & Add Perplexity Connector

FAC has **built-in OAuth 2.0 / OIDC** with Dynamic Client Registration. Here's how to connect it to Perplexity:

### Option A: If FAC Auto-Creates the OAuth Client (Recommended)

FAC v2.2.0+ supports automatic OAuth setup. When Perplexity connects:

1. Open **Perplexity → Settings → Connectors → + Custom Connector**
2. Fill in:

| Field | Value |
|-------|-------|
| **Name** | `Frappe ERP` |
| **Description** | `ERPNext at erp.buyhomemade.online` |
| **MCP Server URL** | `https://erp.buyhomemade.online/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp` |

3. Under **Advanced → Authentication → OAuth**:

| Field | Value |
|-------|-------|
| **Client ID** | *(from Step 3B below)* |
| **Client Secret** | *(from Step 3B below)* |

4. Click **Add**

### Option B: Create the OAuth Client Manually in Frappe

If Perplexity requires Client ID & Secret upfront (as shown in your screenshot):

1. Go to `https://erp.buyhomemade.online/app/oauth-client/new`
2. Fill in:

| Field | Value |
|-------|-------|
| **App Name** | `Perplexity - asmitanandsingh@gmail.com` |
| **Skip Authorization** | ☐ Unchecked |
| **Allowed Roles** | `Desk User` |
| **Scopes** | `all openid` |
| **Grant Type** | `Authorization Code` |
| **Response Type** | `Code` |

3. **Redirect URIs** — add these (one per line):

```
https://www.perplexity.ai/api/auth/callback
https://www.perplexity.ai/oauth/callback
https://api.perplexity.ai/oauth/callback
https://auth.perplexity.ai/callback
```

4. **Default Redirect URI**:

```
https://www.perplexity.ai/api/auth/callback
```

> [!WARNING]
> The redirect URI must **exactly match** what Perplexity sends during OAuth.
> If you see a redirect mismatch error, check Frappe error logs to see the
> exact URI Perplexity used, and add it to the list.

5. Click **Save**
6. Copy the **Client ID** and **Client Secret** from the saved form

### Option C: Configure via FAC Admin (if available)

FAC may also let you configure OAuth from the Admin page:

1. Go to `https://erp.buyhomemade.online/app/fac-admin`
2. Check the **OAuth** tab or **Assistant Core Settings**
3. If it shows CORS settings, add: `https://www.perplexity.ai`

---

## Step 4: Complete the Perplexity Connector

Go back to **Perplexity → Settings → Connectors → + Custom Connector** and fill in:

| Field | Value |
|-------|-------|
| **Name** | `Frappe ERP` |
| **Description** | `ERPNext at erp.buyhomemade.online` |
| **MCP Server URL** | `https://erp.buyhomemade.online/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp` |

**Advanced → Authentication → OAuth:**

| Field | Value |
|-------|-------|
| **Client ID** | *(from Frappe OAuth Client)* |
| **Client Secret** | *(from Frappe OAuth Client)* |

> [!TIP]
> If Perplexity shows additional fields like **Authorization URL** or **Token URL**, enter:
>
> | Field | Value |
> |-------|-------|
> | **Authorization URL** | `https://erp.buyhomemade.online/api/method/frappe.integrations.oauth2.authorize` |
> | **Token URL** | `https://erp.buyhomemade.online/api/method/frappe.integrations.oauth2.get_token` |

Click **Add**.

---

## Step 5: Test the Connection

1. Open a **new chat** in Perplexity
2. Look for the **Frappe ERP** connector in the tools panel
3. On first use, you'll be redirected to `erp.buyhomemade.online` to **log in and authorize**
4. After authorizing, try asking:

| Prompt | What It Does |
|--------|-------------|
| *"List all customers in the system"* | Uses `list_documents` tool |
| *"Create a new customer called Test Corp"* | Uses `create_document` tool |
| *"Show me this month's sales report"* | Uses reporting tools |
| *"What DocTypes are available?"* | Uses `get_doctype_list` tool |
| *"What are the top 5 selling items?"* | Uses analytics tools |

---

## FAC Built-in Tools (21 tools)

FAC comes with these tools out of the box — no coding needed:

| Category | Tools |
|----------|-------|
| **Document CRUD** | `create_document`, `read_document`, `update_document`, `delete_document` |
| **Search** | `search_documents`, `get_doctype_list`, `get_doctype_fields` |
| **Reporting** | Report generation, analytics queries |
| **Data Science** | Python script execution (sandboxed) |
| **Visualization** | Charts and dashboard generation |

---

## OAuth Endpoints Reference

| Endpoint | URL |
|----------|-----|
| **MCP Server** | `https://erp.buyhomemade.online/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp` |
| **Authorization** | `https://erp.buyhomemade.online/api/method/frappe.integrations.oauth2.authorize` |
| **Token** | `https://erp.buyhomemade.online/api/method/frappe.integrations.oauth2.get_token` |
| **User Info** | `https://erp.buyhomemade.online/api/method/frappe.integrations.oauth2.openid_profile` |
| **FAC Admin** | `https://erp.buyhomemade.online/app/fac-admin` |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| **FAC Admin page not found** | Run `bench --site localhost migrate` after installing the app |
| **OAuth redirect mismatch** | Check Frappe logs: `bench --site localhost show-logs`. Add the exact URI Perplexity uses |
| **"Access Denied" on authorize** | Ensure user has `Desk User` role. Check FAC security settings |
| **Tools not showing in Perplexity** | Verify MCP URL responds: `curl https://erp.buyhomemade.online/api/method/frappe_assistant_core.api.fac_endpoint.handle_mcp` |
| **CORS errors** | In FAC Admin → OAuth tab, add `https://www.perplexity.ai` to allowed origins. Or: `bench --site localhost set-config allow_cors "https://www.perplexity.ai"` |
| **502/503 from tunnel** | Ensure `bench start` is running and site is accessible |

### Enable CORS (if needed)

Add to your `site_config.json`:
```json
{
  "oauth_cors_allowed_origins": "*"
}
```

Or via bench:
```bash
bench --site localhost set-config oauth_cors_allowed_origins "*"
bench restart
```

---

## Checklist

- [ ] FAC installed: `bench get-app` + `bench install-app frappe_assistant_core`
- [ ] FAC Admin accessible at `https://erp.buyhomemade.online/app/fac-admin`
- [ ] MCP Endpoint URL copied from FAC Admin
- [ ] OAuth Client created in Frappe with correct redirect URIs
- [ ] Client ID & Client Secret copied
- [ ] Custom Connector added in Perplexity with MCP URL + OAuth credentials
- [ ] First authorization completed (logged in + approved)
- [ ] Test query successful in Perplexity

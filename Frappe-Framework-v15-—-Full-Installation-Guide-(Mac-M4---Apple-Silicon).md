<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Frappe Framework v15 — Full Installation Guide (Mac M4 / Apple Silicon)</h1>
<p>A step-by-step guide to setting up a complete Frappe v15 development environment using Docker and VSCode Dev Containers on Apple Silicon (M1/M2/M3/M4) Macs.</p>
<hr>
<h2>Prerequisites</h2>
<p>Before you begin, make sure the following are installed on your Mac:</p>

Tool | Purpose | Install
-- | -- | --
Docker Desktop | Container runtime | Download — use the Apple Silicon build
VSCode | Code editor | Download
Git | Version control | Pre-installed on macOS or via xcode-select --install


<hr>
<h2>Troubleshooting</h2>
<h3>Container fails to build on Apple Silicon</h3>
<p>Make sure you're using the <strong>Apple Silicon (ARM64)</strong> version of Docker Desktop. Check under <strong>Docker Desktop → About</strong>.</p>
<h3><code>bench init</code> hangs or fails</h3>
<ul>
<li>Verify you have enough Docker resources allocated (4 GB+ RAM).</li>
<li>Run <code>docker system prune</code> to free up disk space.</li>
<li>Ensure you're using the correct Python and Node versions for v15.</li>
</ul>
<h3>Site not accessible at <code>development.localhost:8000</code></h3>
<p>Add the following to your Mac's <code>/etc/hosts</code> file:</p>
<pre><code class="language-bash">sudo sh -c 'echo "127.0.0.1 development.localhost" &gt;&gt; /etc/hosts'
</code></pre>
<h3>MariaDB connection refused</h3>
<p>Ensure the MariaDB container is running:</p>
<pre><code class="language-bash">docker ps | grep mariadb
</code></pre>
<p>Verify <code>common_site_config.json</code> has <code>"db_host": "mariadb"</code>.</p>
<h3>Permission errors inside the container</h3>
<p>Make sure you're running commands as the <code>frappe</code> user:</p>
<pre><code class="language-bash">whoami  # Should output: frappe
</code></pre>
<hr>
<blockquote>
<p><strong>Last updated:</strong> February 2026 | Frappe v15 | Docker on Apple Silicon (M1–M4)</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Frappe Framework v15 — Full Installation Guide (Mac M4 / Apple Silicon)

A step-by-step guide to setting up a complete Frappe v15 development environment using Docker and VSCode Dev Containers on Apple Silicon (M1/M2/M3/M4) Macs.

---

## Prerequisites

Before you begin, make sure the following are installed on your Mac:

| Tool | Purpose | Install |
|------|---------|---------|
| **Docker Desktop** | Container runtime | [[Download](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/) — use the **Apple Silicon** build |
| **VSCode** | Code editor | [[Download](https://code.visualstudio.com/)](https://code.visualstudio.com/) |
| **Git** | Version control | Pre-installed on macOS or via `xcode-select --install` |

### Docker Desktop Configuration

Open Docker Desktop and navigate to **Settings → Resources**. Allocate the following minimum resources:

- **RAM**: 4 GB (recommended: 6–8 GB)
- **CPUs**: 4 cores
- **Disk**: 30 GB+

Click **Apply & Restart**.

### Install VSCode CLI (Optional)

To open VSCode from the terminal, launch VSCode, open the Command Palette (`Cmd+Shift+P`), and run:

```
Shell Command: Install 'code' command in PATH
```

---

## Step 1 — Clone the Frappe Docker Repository

```bash
git clone https://github.com/frappe/frappe_docker.git
cd frappe_docker
```

---

## Step 2 — Setup Devcontainer Configuration

Copy the example devcontainer and VSCode debug configs:

```bash
cp -R devcontainer-example .devcontainer
cp -R development/vscode-example development/.vscode
```

### Choose Your Database (Optional)

The default database is **MariaDB**. If you prefer **PostgreSQL**, edit `.devcontainer/docker-compose.yml`:

- Uncomment the `postgresql` service section
- Comment out the `mariadb` service section

> For this guide, we'll proceed with MariaDB.

---

## Step 3 — Install the Dev Containers Extension

Install the VSCode Dev Containers extension using one of these methods:

**Option A — Terminal:**

```bash
code --install-extension ms-vscode-remote.remote-containers
```

**Option B — VSCode UI:**

1. Open VSCode
2. Press `Cmd+Shift+X` to open Extensions
3. Search for `Dev Containers`
4. Click **Install**

---

## Step 4 — Open Project in Dev Container

1. Open the `frappe_docker` folder in VSCode:

   ```bash
   code .
   ```

2. Open the Command Palette (`Cmd+Shift+P`) and run:

   ```
   Dev Containers: Reopen in Container
   ```

   Alternatively, click the green **><** icon in the bottom-left corner of VSCode and select **Reopen in Container**.

3. Wait for the container to build and start. This may take **5–10 minutes** on the first run as it downloads and builds all required images.

> Once the container is ready, a new terminal will open inside the container. All following commands should be run **inside this container terminal**.

---

## Step 5 — Verify the Container Environment

Confirm you are logged in as the `frappe` user and the tools are available:

```bash
whoami
# Expected: frappe

node --version
# Expected: v18.x.x

python --version
# Expected: Python 3.11.x

bench --version
# Expected: 5.x.x
```

If the correct Node version isn't active:

```bash
nvm ls          # List installed versions
nvm use v18     # Switch to Node 18
```

If the correct Python version isn't active:

```bash
pyenv versions              # List installed versions
export PYENV_VERSION=3.11.6 # Set Python 3.11
python --version            # Verify
```

---

## Step 6 — Initialize the Bench

Create a new bench with Frappe v15:

```bash
nvm use v18
PYENV_VERSION=3.11.6 bench init \
  --skip-redis-config-generation \
  --frappe-branch version-15 \
  frappe-bench
```

Switch into the bench directory:

```bash
cd frappe-bench
```

---

## Step 7 — Configure Service Hosts

Tell Bench to use the Docker containers for database and Redis instead of localhost:

```bash
bench set-config -g db_host mariadb
bench set-config -g redis_cache redis://redis-cache:6379
bench set-config -g redis_queue redis://redis-queue:6379
bench set-config -g redis_socketio redis://redis-queue:6379
```

### Verify Configuration

```bash
cat sites/common_site_config.json
```

Expected output:

```json
{
  "db_host": "mariadb",
  "redis_cache": "redis://redis-cache:6379",
  "redis_queue": "redis://redis-queue:6379",
  "redis_socketio": "redis://redis-queue:6379"
}
```

---

## Step 8 — Create a New Site

Create your first development site:

```bash
bench new-site \
  --db-root-password 123 \
  --admin-password admin \
  --mariadb-user-host-login-scope=% \
  development.localhost
```

> The site name **must** end with `.localhost` for local development.

### Set as Default Site

```bash
bench use development.localhost
```

---

## Step 9 — Enable Developer Mode

```bash
bench --site development.localhost set-config developer_mode 1
bench --site development.localhost clear-cache
```

---

## Step 10 — Install ERPNext (Optional)

If you want ERPNext along with Frappe:

```bash
bench get-app --branch version-15 --resolve-deps erpnext
bench --site development.localhost install-app erpnext
```

> The `--resolve-deps` flag automatically fetches the **Payments** app, which was separated from ERPNext starting v14.

### Install Other Custom Apps

```bash
bench get-app --branch version-15 https://github.com/username/custom-app
bench --site development.localhost install-app custom-app
```

---

## Step 11 — Start the Development Server

```bash
bench start
```

Your site is now available at: **[http://development.localhost:8000/](http://development.localhost:8000)**

Login credentials:

| Field | Value |
|-------|-------|
| Username | `Administrator` |
| Password | `admin` |

Press `Ctrl+C` to stop the server.

---

## Alternative: Automated Setup with Script

For a faster one-command setup, use the built-in installer script from the `development` directory:

```bash
python installer.py
```

This creates a bench with ERPNext v15 using all defaults. Customize with flags:

```bash
python installer.py \
  --bench-name frappe-bench \
  --site-name development.localhost \
  --frappe-branch version-15 \
  --admin-password admin \
  --verbose
```

### Full Script Options

| Flag | Description | Default |
|------|-------------|---------|
| `-j`, `--apps-json` | Path to apps.json | `apps-example.json` |
| `-b`, `--bench-name` | Bench directory name | `frappe-bench` |
| `-s`, `--site-name` | Site name (must end with `.localhost`) | `development.localhost` |
| `-r`, `--frappe-repo` | Frappe repository URL | `https://github.com/frappe/frappe` |
| `-t`, `--frappe-branch` | Frappe branch | `version-15` |
| `-p`, `--py-version` | Python version | Auto-detected |
| `-n`, `--node-version` | Node version | Auto-detected |
| `-a`, `--admin-password` | Admin password | `admin` |
| `-d`, `--db-type` | Database type | `mariadb` |
| `-v`, `--verbose` | Verbose output | Off |

---

## Debugging with VSCode

### Python Debugging

1. Ensure the `ms-python.python` extension is installed inside the container.

2. Instead of `bench start`, start supporting services manually:

   ```bash
   honcho start \
       socketio \
       watch \
       schedule \
       worker_short \
       worker_long
   ```

3. Go to the **Run and Debug** tab in VSCode (`Cmd+Shift+D`).

4. Select the **Frappe Web** launch configuration and click the **Play** button.

5. Set breakpoints in your Python code — the debugger will pause execution at those points.

> You can also use the built-in VSCode launch configuration **"Honcho SocketIO Watch Schedule Worker"** which runs the honcho command above.

### Interactive Console

Launch the Frappe interactive console:

```bash
bench --site development.localhost console
```

### Jupyter Integration

1. Install Jupyter inside the bench environment:

   ```bash
   /workspace/development/frappe-bench/env/bin/python -m pip install --upgrade jupyter ipykernel ipython
   ```

2. In VSCode, open Command Palette (`Cmd+Shift+P`) and run:

   ```
   Python: Select Interpreter to Start Jupyter Server
   ```

3. Select: `/workspace/development/frappe-bench/env/bin/python`

4. Run `Python: Show Python Interactive Window`

5. Initialize Frappe in a Jupyter cell:

   ```python
   import frappe

   frappe.init(site='development.localhost', sites_path='/workspace/development/frappe-bench/sites')
   frappe.connect()
   frappe.local.lang = frappe.db.get_default('lang')
   frappe.db.connect()
   ```

---

## Using Mailpit for Email Testing

Uncomment the Mailpit service in `.devcontainer/docker-compose.yml`, then rebuild the container.

| Service | URL |
|---------|-----|
| Mailpit Web UI | [http://localhost:8025/](http://localhost:8025) |
| SMTP Server | `mailpit:1025` |

---

## Running Without VSCode

If you prefer not to use VSCode, start the containers manually:

```bash
docker-compose -f .devcontainer/docker-compose.yml up -d
```

Enter the development container:

```bash
docker exec -e "TERM=xterm-256color" -w /workspace/development -it devcontainer-frappe-1 bash
```

Then follow Steps 5–11 above inside the container shell.

---

## Quick Reference

### Default Credentials

| Service | Username | Password |
|---------|----------|----------|
| Frappe/ERPNext | `Administrator` | `admin` |
| MariaDB (root) | `root` | `123` |
| PostgreSQL | `postgres` | `123` |

### Common Bench Commands

```bash
bench start                                          # Start development server
bench --site development.localhost console            # Open interactive console
bench --site development.localhost migrate            # Run database migrations
bench --site development.localhost clear-cache        # Clear all caches
bench get-app <repo-url>                              # Fetch an app
bench --site development.localhost install-app <app>  # Install an app on site
bench --site development.localhost list-apps          # List installed apps
bench update                                          # Update all apps and migrate
bench switch-to-branch version-15                     # Switch all apps to a branch
bench build                                           # Rebuild frontend assets
bench restart                                         # Restart all bench processes
```

### Version Compatibility Matrix

| Frappe Version | Python | Node.js | ERPNext Branch |
|----------------|--------|---------|----------------|
| version-15 | 3.11.x | v18 | version-15 |
| version-14 | 3.10.x | v16 | version-14 |
| version-13 | 3.9.x | v14 | version-13 |

---

## Troubleshooting

### Container fails to build on Apple Silicon

Make sure you're using the **Apple Silicon (ARM64)** version of Docker Desktop. Check under **Docker Desktop → About**.

### `bench init` hangs or fails

- Verify you have enough Docker resources allocated (4 GB+ RAM).
- Run `docker system prune` to free up disk space.
- Ensure you're using the correct Python and Node versions for v15.

### Site not accessible at `development.localhost:8000`

Add the following to your Mac's `/etc/hosts` file:

```bash
sudo sh -c 'echo "127.0.0.1 development.localhost" >> /etc/hosts'
```

### MariaDB connection refused

Ensure the MariaDB container is running:

```bash
docker ps | grep mariadb
```

Verify `common_site_config.json` has `"db_host": "mariadb"`.

### Permission errors inside the container

Make sure you're running commands as the `frappe` user:

```bash
whoami  # Should output: frappe
```

---

> **Last updated:** February 2026 | Frappe v15 | Docker on Apple Silicon (M1–M4)
```bash
sudo apt-get update && sudo apt-get install -y apache2
sudo systemctl enable --now apache2
systemctl status apache2 --no-pager

```

## Primary Apache2 Directories (Debian/Ubuntu)

```text
/etc/apache2/
├── apache2.conf            # Main global config
├── ports.conf              # Listening ports
├── envvars                 # Runtime environment variables
├── sites-available/        # Virtual host definitions (all)
├── sites-enabled/          # Active site symlinks (enabled)
├── mods-available/         # Module configs (all)
├── mods-enabled/           # Active module symlinks (enabled)
├── conf-available/         # Extra config snippets (all)
└── conf-enabled/           # Active snippet symlinks (enabled)

/var/www/
└── html/                   # Default web document root

/var/log/apache2/
├── access.log              # HTTP request log
├── error.log               # Server/runtime error log
└── other_vhost_access.log  # Vhost access log (default split)

/usr/lib/apache2/modules/   # Loadable Apache module binaries (.so)
/run/apache2/               # Runtime files (PID, lock/socket state)
```

## Enable/Disable Helpers

- `a2ensite <site>.conf` / `a2dissite <site>.conf`
- `a2enmod <module>` / `a2dismod <module>`
- `a2enconf <name>` / `a2disconf <name>`
- `sudo systemctl reload apache2`

## Apache2 systemd Service File

On Debian/Ubuntu, Apache2 is managed by the unit file:

- `/lib/systemd/system/apache2.service`

Current unit layout:

```ini
[Unit]
Description=The Apache HTTP Server
After=network.target remote-fs.target nss-lookup.target
Documentation=https://httpd.apache.org/docs/2.4/

[Service]
Type=forking
Environment=APACHE_STARTED_BY_SYSTEMD=true
ExecStart=/usr/sbin/apachectl start
ExecStop=/usr/sbin/apachectl graceful-stop
ExecReload=/usr/sbin/apachectl graceful
KillMode=mixed
PrivateTmp=true
Restart=on-abort

[Install]
WantedBy=multi-user.target
```

What each part does:

- `[Unit]`: Startup ordering and metadata.
- `After=...`: Apache starts after network/filesystem/name-service targets are ready.
- `[Service]`: Process management behavior.
- `Type=forking`: `apachectl` launches a parent process that forks into background.
- `Environment=APACHE_STARTED_BY_SYSTEMD=true`: Marks service startup context for scripts.
- `ExecStart`: Command used to start Apache.
- `ExecStop`: Graceful stop (lets active requests finish where possible).
- `ExecReload`: Graceful config reload without full stop/start.
- `KillMode=mixed`: systemd signals main process and control group in mixed mode.
- `PrivateTmp=true`: Apache gets an isolated `/tmp` namespace.
- `Restart=on-abort`: Restart only on abnormal abort conditions.
- `[Install] WantedBy=multi-user.target`: Service is pulled in during normal multi-user boot.

## Learning Changes (Safe Examples)

Do not edit `/lib/systemd/system/apache2.service` directly. Use overrides:

```bash
sudo systemctl edit apache2
```

This creates:

- `/etc/systemd/system/apache2.service.d/override.conf`

### Example 1: Auto-restart on failure

```ini
[Service]
Restart=on-failure
RestartSec=2s
```

Why: easier recovery while testing unstable configs/modules.

### Example 2: Raise file descriptor limit

```ini
[Service]
LimitNOFILE=65535
```

Why: useful for higher concurrency experiments.

### Example 3: Add an environment variable

```ini
[Service]
Environment=APACHE_LOG_DIR=/var/log/apache2
```

Why: demonstrates how service-level env values are injected.

Apply and inspect:

```bash
sudo systemctl daemon-reload
sudo systemctl restart apache2
systemctl status apache2 --no-pager
systemctl cat apache2
```

Revert lab changes:

```bash
sudo systemctl revert apache2
sudo systemctl daemon-reload
sudo systemctl restart apache2
```

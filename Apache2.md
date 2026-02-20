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

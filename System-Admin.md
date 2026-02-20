# Standard Commands

```bash
# To list all the files in a directory
ls

# To print the current working directory
pwd
```

# Customize Terminal Prompt

Put the `PS1` environment variable in the `~/.bashrc` file.
```bash
PS1 = "WSL-$: "

# Apply changes to current terminal session
source ~/.bashrc
```

# Tutorial: Create a systemd Service File

Use this workflow to create and run your own Linux background service with `systemd`.

## 1) Build a simple app/script to run

Example script:

```bash
sudo mkdir -p /opt/demo-service
cat << 'EOF' | sudo tee /opt/demo-service/hello-service.sh >/dev/null
#!/usr/bin/env bash
while true; do
  echo "$(date) hello from demo-service"
  sleep 5
done
EOF
sudo chmod +x /opt/demo-service/hello-service.sh
```

## 2) Create the service unit file

Create `/etc/systemd/system/demo-service.service`:

```ini
[Unit]
Description=Demo Hello Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/demo-service
ExecStart=/opt/demo-service/hello-service.sh
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
```

Notes:
- `Type=simple`: process started by `ExecStart` is the main service process.
- `Restart=on-failure`: auto-restart only when the service exits with failure.
- `WantedBy=multi-user.target`: starts during normal boot once enabled.

## 3) Reload systemd and start service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now demo-service
sudo systemctl status demo-service --no-pager
```

## 4) Check service logs

```bash
journalctl -u demo-service -f
```

Use `Ctrl+C` to stop following logs.

## 5) Common management commands

```bash
sudo systemctl start demo-service
sudo systemctl stop demo-service
sudo systemctl restart demo-service
sudo systemctl reload demo-service   # only if reload is defined
sudo systemctl disable demo-service
```

## 6) Edit safely with overrides

Do not modify vendor-provided files in `/lib/systemd/system` directly.
For local changes, use:

```bash
sudo systemctl edit demo-service
```

This writes an override at:
- `/etc/systemd/system/demo-service.service.d/override.conf`

Example override:

```ini
[Service]
Environment=APP_MODE=dev
```

Then apply:

```bash
sudo systemctl daemon-reload
sudo systemctl restart demo-service
```

## 7) Troubleshooting checklist

- Validate unit syntax:
```bash
sudo systemd-analyze verify /etc/systemd/system/demo-service.service
```
- Check full merged unit:
```bash
systemctl cat demo-service
```
- Check recent logs:
```bash
journalctl -u demo-service --since "10 minutes ago"
```
- Confirm executable path and permissions for `ExecStart`.

## 8) Remove the demo service

```bash
sudo systemctl disable --now demo-service
sudo rm -f /etc/systemd/system/demo-service.service
sudo rm -rf /opt/demo-service
sudo systemctl daemon-reload
sudo systemctl reset-failed
```

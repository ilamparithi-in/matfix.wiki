# Running the Daemon

```sh
matfix --config /etc/matfix/matfix.yaml
```

## Flags

| Flag | Default | Description |
|---|---|---|
| `--config` | `matfix.yaml` | Path to the YAML configuration file |
| `--log-level` | _(from config)_ | Override `logging.level` at launch |

## Startup order

1. Load and validate configuration (fatal if invalid).
2. Set up structured logging.
3. Open the SQLite database and run forward-only migrations.
4. Recover in-flight queue jobs (resets any message or webhook job stuck in `sending`).
5. Start the event bus.
6. Authenticate each configured account; start its sync loop and crypto subsystem.
   - If **all** accounts fail, the daemon exits with a non-zero code.
   - If **at least one** account is available, the daemon continues.
7. Start the outbound worker pool.
8. Start the correlation manager (subscribes to the event bus).
9. Start the webhook manager (watcher and retry worker).
10. Bind the admin UNIX socket or Windows named pipe.
11. Bind the HTTP API server.
12. Block on `SIGINT` / `SIGTERM` (or Windows Service `Stop` / `Shutdown`).

## Graceful shutdown

On receiving a termination signal (or Windows Service stop/shutdown control), matfix stops accepting new API requests, drains in-flight send workers and webhook dispatches, stops sync loops, then closes the database.

## systemd unit example

```ini
[Unit]
Description=matfix Matrix relay daemon
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/matfix --config /etc/matfix/matfix.yaml
User=matfix
RuntimeDirectory=matfix
StateDirectory=matfix
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

The `RuntimeDirectory=matfix` directive creates `/run/matfix/` automatically, which is the default parent directory for the admin socket.

## Windows Service

`matfix.exe` natively supports the Windows Service Control Manager (SCM). Store configuration, database, and logs under `C:\ProgramData\matfix\` and set `logging.file` because services have no attached console:

```yaml
database:
  path: C:\ProgramData\matfix\matfix.db
admin:
  socket_path: \\.\pipe\matfix-admin
logging:
  file: C:\ProgramData\matfix\matfix.log
```

Register and start the service from an elevated PowerShell prompt:

```powershell
New-Service -Name "matfix" `
  -BinaryPathName '"C:\Program Files\matfix\matfix.exe" --config "C:\ProgramData\matfix\config.yaml"' `
  -DisplayName "matfix Matrix Relay" `
  -StartupType Automatic
Start-Service -Name "matfix"
```

Or using `sc.exe`:

```cmd
sc.exe create matfix binPath= "\"C:\Program Files\matfix\matfix.exe\" --config \"C:\ProgramData\matfix\config.yaml\"" start= auto
sc.exe start matfix
```

---

**Previous:** [[Configuration]] | **Next:** [[Authentication and Authorization]]

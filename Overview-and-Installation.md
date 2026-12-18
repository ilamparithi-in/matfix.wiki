# Overview and Installation

## Overview

matfix runs as a long-lived daemon. On startup it:

- Reads the YAML configuration file.
- Opens the SQLite database and runs any pending migrations.
- Authenticates each configured Matrix account against its homeserver.
- Starts one sync loop per account to receive inbound events.
- Starts the outbound worker pool.
- Starts the outbound webhook dispatcher and rule watcher.
- Listens on two sockets:
  - **HTTP API** (default `:8080`) - message send, receive, and ask endpoints for application clients.
  - **Admin IPC endpoint** (default `/run/matfix/admin.sock` on Linux, `/tmp/matfix/admin.sock` on macOS, `\\.\pipe\matfix-admin` on Windows) - key management and runtime inspection, accessible only to OS-privileged callers.

TLS termination is **not** handled by matfix. Place a reverse proxy (nginx, Caddy, etc.) in front of the HTTP API socket.

## Installation

### Prerequisites

| Requirement | Minimum version |
|---|---|
| Go | 1.21 |
| Git | any |

matfix uses `modernc.org/sqlite` (pure-Go SQLite) so **no CGO or system libraries** are needed. The Olm encryption library is provided by the `goolm` build tag (also pure Go).

### Build from source

```sh
git clone https://github.com/ilamparithi-in/matfix.git
cd matfix
make build
```

Two binaries are placed in `bin/`:

| Binary | Purpose |
|---|---|
| `bin/matfix` | The relay daemon |
| `bin/matfixctl` | Admin CLI that speaks to the daemon's UNIX socket or Windows named pipe |

On Windows (without `make`), build natively with:

```powershell
go build -tags goolm -o bin\matfix.exe .\cmd\matfix
go build -tags goolm -o bin\matfixctl.exe .\cmd\matfixctl
```

### Makefile targets

| Target | Action |
|---|---|
| `make build` | Build both `matfix` and `matfixctl` |
| `make test` | Run all unit tests |
| `make lint` | Run `go vet` |
| `make run` | Build and run the daemon with default flags |
| `make clean` | Remove the `bin/` directory |

---

**Next:** [[Configuration]] | [[Running the Daemon]]

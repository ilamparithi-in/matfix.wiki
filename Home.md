# matfix User Guide

matfix is a persistent relay daemon that exposes a simple HTTP REST API over the Matrix messaging protocol. It behaves like an MTA for Matrix: clients submit messages through the API, and matfix handles delivery, retries, encryption, and inbound correlation on their behalf.

## Quick Navigation

### Getting Started
- [[Overview and Installation]] - What is matfix and how to build it
- [[Configuration]] - Complete configuration reference
- [[Running the Daemon]] - Startup, flags, systemd, and Windows Service setup

### API Reference
- [[Authentication and Authorization]] - API key management and permissions
- [[API Routes]] - HTTP endpoints (send, receive, ask, admin)
- [[Admin Socket Routes]] - Local IPC endpoints (UNIX socket / Windows named pipe) for key and queue management
- [[matfixctl CLI]] - Command-line admin tool

### Advanced Topics
- [[Message Types]] - Supported message formats (text, HTML, reply, reaction, file, etc.)
- [[Inbound Event Filters]] - Query language for filtering received events
- [[Webhooks]] - Outbound event forwarding and retry queue
- [[File Attachments]] - Sending and receiving files with size limits
- [[End-to-End Encryption]] - E2EE support (Olm + Megolm)
- [[Outbound Delivery Lifecycle]] - Message state transitions and retry policy

### Operations & Debugging
- [[Troubleshooting]] - Common issues and solutions

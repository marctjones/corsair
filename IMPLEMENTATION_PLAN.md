# Corsair Implementation Plan

## Overview

Corsair is the current Tor daemon. It runs Arti in a separate process and speaks a length-prefixed bincode protocol over a Unix socket.

Corsair is a separate process only until Arti can be embedded safely in Rigging. If that embed works, Rigging hosts Arti in-process and this daemon is no longer needed. The connect-and-relay daemon, CLI, and socket path below are the interim contract.

Last code commit is the initial daemon (`69f2d9c`, 2025-11-28). Later commits are docs and issue templates only. There are **no unit tests**.

## Current status

**v0.1.0 core path works in outline:** parse a connect request, open a Tor stream, relay bytes.

Still missing for a daemon Compass can launch and supervise: clap/`--socket`, graceful shutdown, PID file, status/bootstrap IPC, new identity, and matching the socket path Compass expects.

Default socket in code: `/tmp/servo-sockets/corsair.sock`.  
Compass `TorConfig` default: `/tmp/corsair.sock`.  
Compass launch: `corsair --socket <path>`.  
Rigging `TorConnector` default: `/tmp/servo-sockets/corsair.sock` (matches Corsair).  
Rigging `ComposedConfig` Tor default: `/tmp/servo-sockets/tor.sock`.  
Actual CLI: first positional argument, or the default path. There is no `--socket` flag and no `clap` dependency.

## Phase 1: Core Daemon [CURRENT]

### 1.1 Basic Structure

- [x] Daemon entry point
- [x] Socket path from argv or default
- [x] Socket directory creation, bind, listen
- [x] Socket mode `0600`
- [ ] CLI Compass can launch (`--socket`); the crate still has no clap dependency
- [ ] Graceful shutdown handling (process loops on `accept` until killed; socket file is not removed on exit)
- [ ] PID file management

### 1.2 IPC Protocol

- [x] Message format definition (4-byte big-endian length + bincode)
- [x] `ConnectRequest` / `ConnectResponse`
- [x] Bincode serialization
- [x] Request size cap (1 MiB)
- [ ] Protocol version negotiation
- [ ] Stronger message validation (host/port checks)
- [ ] Additional request types (`NewIdentity`, `Status`, bootstrap progress). The handler only understands connect.

### 1.3 Connection Handling

- [x] Accept incoming connections
- [x] Parse requests
- [x] Send responses
- [x] Spawn a task per connection
- [ ] Connection timeout handling
- [ ] Maximum connection limit

## Phase 2: Tor Integration

### 2.1 Arti Client Setup

- [x] Basic Arti initialization (`TorClientConfig::default`, `create_bootstrapped`)
- [ ] Custom configuration loading
- [ ] Data directory management
- [ ] Bootstrap progress reporting (logs “bootstrapping”, no percent to the client)

### 2.2 Connection Management

- [x] Basic TCP connection through Tor (`tor_client.connect((host, port))`)
- [x] `.onion` possible via Arti `onion-service-client` feature
- [ ] Connection timeout configuration
- [ ] Retry logic
- [ ] Circuit isolation options

### 2.3 Bidirectional Relay

- [x] Basic data relay (`tokio::io::copy` both directions, `select!` on first finish)
- [ ] Buffer management
- [ ] Backpressure handling
- [ ] Connection cleanup after relay (relay ends when either copy finishes; the other side is not explicitly shut down beyond drop)

## Phase 3: Advanced Features

### 3.1 New Identity

- [ ] Implement new identity request
- [ ] Circuit cleanup
- [ ] Connection migration

Compass already has a stub `TransportManager::new_identity` waiting on this IPC.

### 3.2 Status Reporting

- [ ] Bootstrap percentage
- [ ] Circuit count
- [ ] Bandwidth stats
- [ ] Version information

### 3.3 Error Handling

- [x] Failed Tor connects return `ConnectResponse { success: false, error }`
- [ ] Detailed error codes
- [ ] Error recovery strategies
- [ ] Client notification beyond the connect response string

## Phase 4: Production Ready

### 4.1 Robustness

- [ ] Watchdog timer
- [ ] Auto-restart on failure
- [ ] Memory leak detection
- [ ] Resource limits

### 4.2 Logging

- [x] `env_logger` with `RUST_LOG` (README)
- [ ] Structured logging (`tracing` is listed in the old dependency table; the crate uses `log` + `env_logger`)
- [ ] Log levels as a CLI flag
- [ ] Log rotation
- [ ] Privacy-safe logging. `ipc.rs` currently logs `Connect request: {host}:{port}`

### 4.3 Configuration

- [ ] Config file support
- [ ] Environment variables
- [ ] Runtime reconfiguration

## Phase 5: Platform Support

Unix only today (`UnixListener`).

### 5.1 Windows

- [ ] Named pipe support
- [ ] Service integration
- [ ] Platform-specific paths

### 5.2 macOS

- [ ] Launchd integration
- [ ] Keychain for credentials
- [ ] Sandbox profile

### 5.3 Linux

- [ ] Systemd unit file
- [ ] AppArmor/SELinux profiles
- [x] Socket filesystem permissions (`0600`)

## Phase 6: Security Hardening

### 6.1 Process Security

- [ ] Drop privileges after bind
- [ ] Seccomp filtering
- [ ] Namespace isolation

### 6.2 Socket Security

- [x] User-only socket mode
- [ ] Peer credential checking
- [ ] Connection rate limiting
- [ ] Authentication (optional)

### 6.3 Audit

- [ ] Security review
- [ ] Penetration testing
- [ ] Code audit

## Milestones

### v0.1.0 - Basic Daemon [MOSTLY DONE]

- [x] Accept connections
- [x] Forward through Tor
- [x] Binary IPC protocol
- [ ] CLI that Compass can launch (`--socket` as Compass currently spawns)
- [ ] Unit tests for IPC framing

### v0.2.0 - Robust Operation [NEXT]

- [ ] Proper error handling
- [ ] Graceful shutdown
- [ ] Status reporting
- [ ] Align default socket path with Compass

### v0.3.0 - Feature Complete

- [ ] New identity support
- [ ] Full configuration
- [ ] Production logging without destination hosts

### v0.4.0 - Cross-Platform

- [ ] Windows support
- [ ] Platform packaging
- [ ] Service integration

### v1.0.0 - Stable Release

- [ ] Security hardening
- [ ] Full documentation
- [ ] Performance optimization

## Technical Debt

1. **CLI:** Corsair takes a positional path; Compass spawns `corsair --socket <path>`
2. **Default socket path** differs from Compass (`/tmp/servo-sockets/corsair.sock` vs `/tmp/corsair.sock`). Rigging `ComposedConfig` defaults Tor to `/tmp/servo-sockets/tor.sock`.
3. **No tests**
4. **No mock Tor client**
5. **IPC is connect-only**, while later Compass/Tor features need new identity and status
6. **Dependency table** listed `clap` and `tracing`; neither is in `Cargo.toml`

## Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| arti-client | 0.36.x | Tor client |
| tor-rtcompat | 0.36.x | Runtime compatibility |
| tokio | 1.x | Async runtime |
| tokio-util | 0.7 | Codec/io helpers |
| bincode | 1.3 | Serialization |
| serde | 1.x | IPC types |
| log / env_logger | 0.4 / 0.11 | Logging |
| anyhow / thiserror | 1.x | Errors |

## Open Questions

1. Should we support multiple simultaneous Tor clients?
2. How to handle bridge configuration securely?
3. Should status/new-identity use the same connect socket or a control socket?
4. Which default socket path should Compass, Rigging’s `TorConnector`, Rigging’s `ComposedConfig`, and Corsair share?
5. What condition makes it safe to embed Arti in Rigging, and what happens to this Unix-socket protocol if Arti moves in-process?

Rigging’s `TorConnector` default is already `/tmp/servo-sockets/corsair.sock`, matching Corsair, not Compass.

## Testing Strategy

### Unit Tests

None in the repo. Still needed:

- IPC message parsing
- Length prefix / oversized request
- Error response shape

### Integration Tests

- Full connection flow (requires network)
- Bootstrap process
- New identity (after Phase 3)

### Manual Tests

- Browser integration (blocked on Compass binary and matching CLI/socket)
- Long-running stability
- Resource usage

## Contributing

See AGENTS.md for AI assistant guidelines and coding standards.

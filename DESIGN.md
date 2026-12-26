# Corsair Design Document

## Overview

Corsair is the current Tor daemon for Servo-based browsers. It runs Arti in its own process and provides Tor connectivity through a binary IPC protocol over a Unix domain socket.

Corsair is a separate process only until Arti can be embedded safely in Rigging. When that embed is possible, Rigging hosts Arti in-process and this daemon is no longer needed. The Unix-socket protocol documented here is the interim client contract for Compass and Rigging until that decision is made.

## Why a separate process exists today

Corsair was split out because compiling Arti with Servo's Stylo in one workspace was reported to overflow the Rust compiler's trait recursion limit:

```
error[E0275]: overflow evaluating the requirement
  `<... as std::iter::Iterator>::Item == ...`
```

That compile claim is the original reason for process isolation. It has not been re-checked on the current Servo 0.9.0 tree. Even if the failure is still real, the product rule makes the separate process temporary.

Until a safe embed in Rigging is shown, Corsair keeps Arti in its own process and workspace:

```
┌─────────────────┐     IPC      ┌─────────────────┐
│ Compass/Rigging │◄────────────►│     Corsair     │
│                 │  Unix Socket │   (with Arti)   │
└─────────────────┘              └─────────────────┘
```

If Arti can be embedded directly in Rigging, Corsair is not needed as its own process. The design then has to say what happens to this Unix-socket protocol.

## Goals

1. **Interim process isolation**: Keep Arti out of Rigging until a safe embed is shown
2. **Working connect path**: Accept a host and port, open a Tor stream, relay bytes
3. **Simple integration**: Give Compass and Rigging a local Unix-socket client
4. **Later Tor controls**: New identity, status, and shutdown, once the connect path is the shared contract

## Non-Goals

1. The lasting Tor architecture is an in-process embed in Rigging, once that embed is safe
2. Corsair is a client-only Tor hop; onion service hosting stays out of scope
3. Corsair serves the local browser stack; a system-wide Tor daemon stays out of scope

## Architecture

The current daemon bootstraps Arti first, then listens. Each accepted Unix connection is handled on its own task.

```
┌─────────────────────────────────────────────────────────────┐
│                      Corsair Daemon                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────┐         ┌──────────────────────────┐  │
│  │   IPC Handler    │         │     Tor Manager          │  │
│  │                  │         │                          │  │
│  │  - Accept conn   │         │  - Arti client           │  │
│  │  - Parse request │────────►│  - connect(host, port)   │  │
│  │  - Send response │         │  - Bootstrap at start    │  │
│  │  - Relay data    │◄────────│                          │  │
│  └──────────────────┘         └──────────────────────────┘  │
│           ▲                                                  │
│           │                                                  │
│  ┌────────┴─────────┐                                       │
│  │  Unix Socket     │                                       │
│  │  Listener        │                                       │
│  └──────────────────┘                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Interim IPC Protocol

The live daemon implements connect and relay only. The handler deserializes `ConnectRequest`, calls Arti, writes `ConnectResponse`, and on success copies bytes in both directions.

Rigging's `TorConnector` speaks this same connect protocol: big-endian length prefix, bincode `ConnectRequest` / `ConnectResponse`.

### Why this protocol exists

The interim client contract is a length-prefixed bincode message on a Unix socket. One request names the destination. After success, the same socket is a byte stream. New identity, status, and shutdown can be added later if Corsair is still a process when those features are needed.

### Message Format

```
┌──────────────────┬─────────────────────────────────┐
│ Length (4 bytes) │ Bincode-encoded payload         │
│ u32 big-endian   │                                 │
└──────────────────┴─────────────────────────────────┘
```

A request larger than 1 MiB is rejected.

### Live request and response

```rust
#[derive(Serialize, Deserialize)]
pub struct ConnectRequest {
    pub host: String,
    pub port: u16,
}

#[derive(Serialize, Deserialize)]
pub struct ConnectResponse {
    pub success: bool,
    pub error: Option<String>,
}
```

### Messages the handler does not implement

Earlier design drafts specified `NewIdentity`, `Status`, and `Shutdown`, plus structured error codes. Those types are not in `ipc.rs`. Compass `TransportManager::new_identity` still logs and returns success without speaking Corsair IPC.

### Connection Flow

```
Client                           Corsair
   │                                │
   │──── ConnectRequest {host,port}►│
   │                                │ (establish Tor connection)
   │◄────── ConnectResponse ────────│
   │                                │
   │◄═══════ Data relay ═══════════►│
   │                                │
   │ (connection closed)            │
```

On a failed Tor connect, Corsair returns `success: false` and an error string, then closes the IPC connection.

## CLI and socket path

The daemon takes the socket path as the first positional argument:

```bash
corsair [/path/to/socket]
```

Default path in `src/main.rs`: `/tmp/servo-sockets/corsair.sock`.

These mismatches are still true:

| Side | CLI or lookup | Default path |
|------|---------------|--------------|
| Corsair | Positional path | `/tmp/servo-sockets/corsair.sock` |
| Compass `TorConfig` / launch | `corsair --socket <path>` | `/tmp/corsair.sock` |
| Rigging `TorConnector` | Connects to the socket | `/tmp/servo-sockets/corsair.sock` |
| Rigging `ComposedConfig` | Default `tor_socket` | `/tmp/servo-sockets/tor.sock` |

Compass and Corsair disagree on both the launch flag and the default path. Rigging's `TorConnector` default matches Corsair. `ComposedConfig` still names `/tmp/servo-sockets/tor.sock` and comments that path as a SOCKS socket.

There is no config file. `CorsairConfig` in older drafts is unimplemented. Bootstrap uses `TorClientConfig::default()`.

## Tor Integration

### Bootstrap Process

1. Daemon starts
2. Initialize Arti with default config
3. Bootstrap Tor and wait until the client is ready
4. Bind the Unix socket and set mode `0600`
5. Accept IPC connections

The process loops on `accept` until it is killed. The socket file is removed at the next start if it already exists. It is left in place on exit.

### Circuit Management

- Circuits are managed by Arti
- Multiple connections may share circuits
- New identity is unimplemented

### Onion names

The crate enables Arti's `onion-service-client` feature, so a `ConnectRequest` host may be a `.onion` name. Hosting onion services is out of scope.

## Error Handling

Failed Tor connects return `ConnectResponse { success: false, error: Some(...) }`. Bootstrap failure exits the process. There are no typed error codes on the wire.

Oversized requests, truncated frames, and bincode failures end that IPC connection.

## Security Considerations

### Socket Security

- Socket created with mode 0600 (user only)
- Default directory `/tmp/servo-sockets`, or a user-specified path
- Peer credential checks are not implemented

### Data Handling

- `ipc.rs` currently logs `Connect request: {host}:{port}` and the successful destination
- Traffic bytes are not written to disk
- Destination logging should stay off a privacy-facing build

### Process Isolation

While Corsair remains a process:

- It runs with the launching user's privileges
- The local hop is a Unix socket
- Sandboxing is planned, not present

That isolation is the interim arrangement. It ends when Arti can be embedded safely in Rigging.

## Performance

These figures are design estimates from the original daemon notes:

- IPC overhead is small next to Tor circuit build time
- Tor connection: 500ms-3s when a circuit must be built
- Idle memory: about 50-100MB with the Tor client
- Concurrent connections use one Tokio task each

There is no connection pool beyond Arti's own circuit reuse. Relay uses `tokio::io::copy` in both directions and stops when either copy finishes.

## Platform Support

| Platform | Status |
|----------|--------|
| Linux | Current `UnixListener` daemon |
| macOS | Same Unix-socket daemon; untested in this tree |
| Windows | Planned (named pipes) |

## Future Extensions

While Corsair is still a process:

1. Align CLI and default socket path with Compass
2. New identity, status, and graceful shutdown if the daemon is still the Tor hop
3. Bridge and pluggable-transport configuration
4. Privacy-safe logging

When Arti can be embedded safely in Rigging:

1. Move the Tor client into Rigging
2. Retire this daemon
3. Decide whether the Unix-socket protocol remains as a compatibility hop or goes away with the process

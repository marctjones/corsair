# Corsair 🏴‍☠️

Interim Tor daemon for Servo-based browsers. Corsair runs Arti in its own process and accepts connect requests over a Unix domain socket.

## Lifetime

Corsair is a separate process only until Arti can be embedded safely in Rigging. If that embed works, Rigging hosts Arti in-process and this daemon is no longer needed.

Until then, Corsair is the current Tor process for Compass and Rigging. It keeps Arti out of the browser workspace while that embed is still unproven.

## Current process layout

```
┌──────────────┐                      ┌─────────────┐
│ Compass /    │  Unix Domain Socket  │   Corsair   │
│ Rigging      │◄────────────────────►│  Tor Daemon │
│              │   Binary Protocol    │   (Arti)    │
└──────────────┘                      └──────┬──────┘
                                            │
                                            ▼
                                       Tor Network
```

Clients such as Rigging's `TorConnector` speak Corsair's length-prefixed bincode protocol. After a successful connect, the same socket carries the HTTP bytes.

## IPC Protocol

The live daemon implements connect and relay only:

1. **Client sends** `ConnectRequest` (host, port)
2. **Server responds** `ConnectResponse` (success/error)
3. **If successful**, bidirectional data relay begins

`NewIdentity`, `Status`, and `Shutdown` are not in the handler.

### Message Format

```
[4 bytes: length (big-endian)][bincode-serialized data]
```

Requests larger than 1 MiB are rejected.

### ConnectRequest
```rust
struct ConnectRequest {
    host: String,  // Target hostname (can be .onion)
    port: u16,     // Target port
}
```

### ConnectResponse
```rust
struct ConnectResponse {
    success: bool,
    error: Option<String>,
}
```

## Building

```bash
cd corsair
cargo build --release
```

Binary output: `target/release/corsair`

## Running

### Standalone
```bash
corsair [/path/to/socket]
```

The first positional argument is the socket path. There is no `--socket` flag.

Default socket: `/tmp/servo-sockets/corsair.sock`

### CLI and socket mismatches

These disagreements are still true:

| Caller | How it starts or finds Corsair | Default path |
|--------|--------------------------------|--------------|
| Corsair daemon | Positional path, or the default | `/tmp/servo-sockets/corsair.sock` |
| Compass `TorConfig` / `TransportManager` | Spawns `corsair --socket <path>` | `/tmp/corsair.sock` |
| Rigging `TorConnector` | Connects to the Corsair socket | `/tmp/servo-sockets/corsair.sock` |
| Rigging `ComposedConfig` | Default Tor socket path | `/tmp/servo-sockets/tor.sock` |

Compass's `--socket` launch and `/tmp/corsair.sock` default do not match Corsair's CLI or default path. Rigging's `TorConnector` default matches Corsair. `ComposedConfig` still defaults Tor to `/tmp/servo-sockets/tor.sock`.

Compass currently reports privacy defaults from its CLI. The transport manager in `src/transport.rs` is written to auto-start Corsair with the `--socket` form above.

## Features

- **Pure Rust**: Uses Arti, the official Rust Tor implementation
- **Unix-socket IPC**: Length-prefixed bincode connect request, then byte relay
- **Secure socket mode**: Socket created with user-only permissions (0600)
- **Interim process**: Separate from the browser until Arti can be embedded safely in Rigging

## Client Usage (from Rigging library)

```rust
use tokio::net::UnixStream;

// Connect to Corsair
let mut stream = UnixStream::connect("/tmp/servo-sockets/corsair.sock").await?;

// Send connect request
let request = ConnectRequest {
    host: "example.onion".to_string(),
    port: 80,
};
send_request(&mut stream, &request).await?;

// Read response
let response = read_response(&mut stream).await?;
if response.success {
    // Now relay HTTP data through the stream
    // ...
}
```

## Logging

```bash
# Info level (default)
corsair

# Debug level
RUST_LOG=debug corsair

# Trace level (very verbose)
RUST_LOG=trace corsair
```

## Security

- **UDS Permissions**: Socket created with 0600 (user-only)
- **No Network Exposure**: Socket only accessible locally
- **Interim isolation**: Runs as a separate process until Arti can be embedded safely in Rigging
- **Arti Security**: Inherits Arti's Tor protocol security

## Performance

- **Low Latency**: Unix sockets avoid a TCP loopback hop for the local IPC
- **Direct binary protocol**: One length-prefixed connect request, then byte relay
- **Async**: Tokio for concurrent connections
- **Memory**: About 50MB resident when idle, as a design estimate

## Troubleshooting

### Socket already in use
```bash
rm /tmp/servo-sockets/corsair.sock
```

### Permission denied
```bash
ls -l /tmp/servo-sockets/corsair.sock
# Should be: srw------- (600)
```

### Tor not bootstrapping
```bash
RUST_LOG=debug corsair 2>&1 | tee corsair.log
```

### Compass cannot start Corsair
Compass currently launches `corsair --socket /tmp/corsair.sock`. Start Corsair with the matching positional path until those two sides agree:

```bash
corsair /tmp/corsair.sock
```

## License

Mozilla Public License 2.0 (MPL-2.0)

## Related Projects

- [Compass](https://github.com/marctjones/compass) - Privacy-focused browser
- [Harbor](https://github.com/marctjones/harbor) - Local app framework
- [Rigging](https://github.com/marctjones/rigging) - Transport library

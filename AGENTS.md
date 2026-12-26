# AI Agent Development Guide for Corsair

This document provides instructions for AI coding assistants (Claude Code, Gemini, Cursor, etc.) working on the Corsair Tor daemon.

## Before Starting Any Work

**ALWAYS read `IMPLEMENTATION_PLAN.md` first** to understand:
- Current project status (what's complete, what's in progress)
- What phases are blocked and why
- The specific next tasks to work on
- Detailed step-by-step implementation plans

The implementation plan has checkboxes showing exactly where we left off.

## Project Overview

**Corsair** is the current Tor daemon for Servo-based browsers. It provides:
- Tor connectivity via Arti (Rust Tor implementation)
- Binary IPC protocol over Unix Domain Sockets
- An interim separate process until Arti can be embedded safely in Rigging
- Lightweight daemon design

## Why Corsair Exists

Corsair is a separate process only until Arti can be embedded safely in Rigging. If that embed works, Rigging hosts Arti in-process and this daemon is no longer needed.

Today Corsair:
1. Runs Arti in its own process
2. Communicates via binary IPC over Unix sockets
3. Provides a connect-and-relay protocol

The original split cited an Arti/Stylo trait-recursion overflow when both were compiled in one workspace. That compile claim is the historical reason for isolation. Embedding Arti remains the intended end state once Rigging can host it safely. Keep the daemon and its workspace until that embed is shown. Process isolation is the interim arrangement.

## Repository Structure

```
corsair/
├── Cargo.toml           # Package manifest (separate workspace for the interim daemon)
├── src/
│   ├── main.rs          # Daemon entry point
│   ├── ipc.rs           # IPC protocol handling
│   └── tor.rs           # Arti/Tor integration
├── README.md
├── DESIGN.md
└── IMPLEMENTATION_PLAN.md
```

## Coding Standards

### Rust Guidelines
- **Edition**: Rust 2021
- **Async Runtime**: Tokio (required by Arti)
- **Error Handling**: `anyhow` for application errors
- **Serialization**: `bincode` for IPC messages
- **Logging**: `log` and `env_logger` (current crate). Older notes named `tracing`.

### Code Style
```rust
// Good: Clear error context
async fn connect_tor(host: &str, port: u16) -> anyhow::Result<TorStream> {
    let client = TOR_CLIENT.get()
        .ok_or_else(|| anyhow!("Tor client not initialized"))?;

    client.connect((host, port))
        .await
        .context("Failed to establish Tor connection")
}

// Good: Proper IPC message handling
async fn handle_message(request: ConnectRequest) -> ConnectResponse {
    match connect_tor(&request.host, request.port).await {
        Ok(_stream) => ConnectResponse { success: true, error: None },
        Err(e) => ConnectResponse { success: false, error: Some(e.to_string()) },
    }
}
```

### Binary IPC Protocol

The live handler implements connect and relay only.

**Message Format:**
```
┌──────────────────┬─────────────────────────────┐
│ Length (4 bytes) │ Bincode-encoded payload     │
│ (u32 big-endian) │                             │
└──────────────────┴─────────────────────────────┘
```

**Live types:**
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

`NewIdentity`, `Status`, and `Shutdown` are unimplemented. After a successful `ConnectResponse`, the same socket relays raw bytes.

## Key Concepts

### Interim protocol
The current client contract is length-prefixed bincode on a Unix socket. Rigging's `TorConnector` already speaks `ConnectRequest` / `ConnectResponse` with a big-endian length prefix.

### Process Lifecycle
While Corsair remains a process:
1. Compass or another client starts Corsair
2. Corsair bootstraps Tor, then binds the socket
3. The client connects to the Corsair socket
4. The client sends a `ConnectRequest`
5. Corsair establishes a Tor connection
6. Data is relayed bidirectionally
7. The client kills the process on exit; graceful `Shutdown` IPC is unimplemented

### Socket Path and CLI
Default: `/tmp/servo-sockets/corsair.sock`

Actual CLI: first positional argument, or the default path.

```bash
corsair [/path/to/socket]
```

There is no `--socket` flag and no `clap` dependency.

Mismatches that are still true:
- Compass `TorConfig` defaults to `/tmp/corsair.sock` and launches `corsair --socket <path>`
- Rigging `TorConnector` defaults to `/tmp/servo-sockets/corsair.sock`, matching Corsair
- Rigging `ComposedConfig` defaults Tor to `/tmp/servo-sockets/tor.sock`

## Development Tasks

### Adding a New IPC Command

1. Extend the live request/response types in `ipc.rs` (today: `ConnectRequest` / `ConnectResponse`)
2. Implement the handler path
3. Update Rigging's `TorConnector` to use it
4. Write tests
5. Update documentation

Do this only while Corsair is still the Tor process.

### Modifying Tor Behavior

1. Check Arti documentation: https://docs.rs/arti-client
2. Modify `tor.rs` initialization
3. Test with actual Tor network
4. Consider bootstrap time impact

## Common Commands

```bash
# Build
cargo build --release

# Run daemon
./target/release/corsair /tmp/servo-sockets/corsair.sock

# Run with verbose logging
RUST_LOG=debug ./target/release/corsair

# Test IPC (manual)
# Use a test client that speaks the binary protocol

# Check Arti version
cargo tree | grep arti
```

## Arti Integration

### Client Initialization
```rust
use arti_client::{TorClient, TorClientConfig};
use tor_rtcompat::tokio::TokioRuntimeHandle;

async fn init_tor() -> anyhow::Result<TorClient<TokioRuntimeHandle>> {
    let config = TorClientConfig::default();
    let runtime = TokioRuntimeHandle::current();

    TorClient::with_runtime(runtime)
        .config(config)
        .create_bootstrapped()
        .await
}
```

### Connection Handling
```rust
async fn connect(client: &TorClient<impl Runtime>, host: &str, port: u16)
    -> anyhow::Result<DataStream>
{
    let stream = client.connect((host, port)).await?;
    Ok(stream)
}
```

## Important Notes

1. **Separate workspace**: Corsair stays in its own workspace until Arti can be embedded safely in Rigging
2. **Bootstrap Time**: Tor bootstrap takes 10-60 seconds on first run
3. **Circuit Reuse**: Multiple connections may share circuits for performance
4. **Memory Usage**: Arti uses about 50-100MB RAM
5. **Client-only onion use**: `.onion` connects may work via Arti's client feature; hosting onion services is out of scope
6. **Temporary process**: When a safe Rigging embed exists, retire this daemon

## Error Scenarios

| Error | Cause | Solution |
|-------|-------|----------|
| Bootstrap timeout | Network issues | Check connectivity, increase timeout |
| Socket permission denied | Wrong permissions | Check socket file permissions |
| Address already in use | Daemon already running | Kill existing process |
| Compass cannot launch Corsair | Compass passes `--socket` and `/tmp/corsair.sock` | Use Corsair's positional path, or align the two CLIs |
| Recursion limit | Arti compiled with Servo/Stylo | Keep Corsair isolated until a safe Rigging embed is shown |

## Testing

```bash
# Unit tests
cargo test

# Integration test (requires network)
cargo test --features integration

# Manual testing
# 1. Start daemon
./target/release/corsair &

# 2. Use test client or Rigging's TorConnector
```

## Security Considerations

1. Socket has user-only permissions (0600)
2. Daemon runs with the launching user's privileges
3. `ipc.rs` currently logs destination host and port
4. Tor data uses Arti's default directory

## Knowledge Management Strategy

This project uses a **four-tier content organization system** (same as llmfp, klareco, pdfe, harbor, rigging, compass):

| Content Type | Where It Goes | Why |
|--------------|---------------|-----|
| **Concepts, algorithms, theory** | [Wiki](https://github.com/marctjones/corsair/wiki) | Educational, timeless reference |
| **Research, ideas, lab notes** | [Discussions](https://github.com/marctjones/corsair/discussions) | Unstructured exploration, feedback |
| **Bugs, features, tasks** | [Issues](https://github.com/marctjones/corsair/issues) | Actionable items with completion criteria |
| **Code documentation, setup** | Markdown files | Version-controlled, code-specific |

### Key Rules

1. **DO NOT create markdown files for educational content** - Use the Wiki
2. **DO NOT add TODO comments in code** - Create GitHub issues instead
3. **DO reference issue numbers** in commits: `Fixes #17` or `See issue #25`
4. **DO create issues proactively** when discovering bugs or enhancements

### GitHub CLI Commands

```bash
# Issues
gh issue list                              # List open issues
gh issue create --title "X" --label "bug"  # Create issue
gh issue close 123 --comment "Fixed"       # Close with comment

# Wiki (separate git repo)
git clone https://github.com/marctjones/corsair.wiki.git
# Edit .md files, then: git add . && git commit -m "msg" && git push
```

## Related Projects

- [Arti](https://gitlab.torproject.org/tpo/core/arti) - Rust Tor implementation
- [Rigging](https://github.com/marctjones/rigging) - Transport library that speaks Corsair today and is the intended host if Arti can be embedded safely
- [Compass](https://github.com/marctjones/compass) - Browser that starts Corsair

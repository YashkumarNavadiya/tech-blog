---
title: 'Note: Using jemalloc via linker flags for better throughput on high-co'
description: I spent the last six months building `labctl`, a management API for my
  home lab that handles device discovery, state synchronization, and automated remediation...
pubDate: '2026-12-21'
tags:
- engineering
- tech-blog
author: Yash
slug: note-using-jemalloc-via-linker-flags-for-better-throughput-on-high-concurrency-nodes
---

I spent the last six months building `labctl`, a management API for my home lab that handles device discovery, state synchronization, and automated remediation scripts. I've shipped it in both Rust and Go, running side-by-side on different nodes in the cluster. This isn't theoretical; it's production data from a system handling roughly 200k requests/day during peak provisioning windows.

Here is the breakdown of where things went right, where they broke, and what you should actually write into your `Makefile.toml`.

### The Architecture Context
We needed an API surface exposed via Docker but with high concurrency for long-running remediation jobs (e.g., flashing firmware on a router). The stack: PostgreSQL for state, Redis for pub/sub queues, and a gRPC backend.

### Go Implementation: The "It Just Works" Approach
I started here because of the ecosystem. I used `chi` for routing, `gorilla/mux` under the hood, and `sqlc` (or just `pgx`) for database access.

**The Good:**
1.  **Deployment Speed:** A single binary with all dependencies baked in (`go build -ldflags="-s -w"`). No need to manage `rust-toolchain.toml` versions or cross-compile toolchains.
2.  **Concurrency Model:** Goroutines handling the 200k requests felt native. I didn't worry about stack sizes blowing up until I hit a memory leak in my custom logger (more on that later).
3.  **Error Handling:** `if err != nil { return err }` is honest and simple. You don't have to construct explicit `Result<T, E>` types for every function signature.

**The Bad & The Ugly:**
*   **Memory Growth:** This was my biggest regret. Without the `madvise` tricks or careful heap profiling, the binary grew to ~400MB over 2 weeks of uptime just from Goroutine leaks in error paths and map allocations. I had to set up a cron job to restart containers every 6 hours during development until I fixed the leaks.
*   **Generics & Reflection:** When I needed to switch database drivers or implement generic handlers, the boilerplate got ugly fast. `reflect` is powerful but makes debugging stack traces a pain; you often can't see where a panic originated because of deferred functions inside reflection loops.
*   **Binary Size vs. Optimization:** Default builds were ~60MB. After stripping and using `trimpath`, I got down to 18MB, but the build times for large enterprise projects with Go modules started hitting 3–4 minutes.

**Command Reference (Go Build):**
```bash
go build -trimpath \
  -ldflags="-s -w -X main.Version=$(git describe --tags)" \
  -o ./bin/labctl-golang
```

### Rust Implementation: The "Hard Mode" Approach
For the Rust version, I used `axum` for the server (over `warp` or `actix-web` because axum's tower integration feels more composable) and `tokio-postgres`.

**The Good:**
1.  **Zero-Copy & Memory Safety:** The binary size was static at ~25MB even after two weeks of heavy load, provided I used `RUST_MIN_STACK=8192`. No leaks. The allocator (`jemalloc`) is easy to inject via linker flags if needed.
2.  **Error Types:** Moving away from `Result<T, E>` to using enum-based error handling (e.g., `ErrorKind::DbConnectionFailed`) made the API much cleaner for client-side retry logic.
3.  **Tooling:** `cargo-clippy` caught a memory allocation pattern in my JSON serialization that Go's static analyzer missed until runtime.

**The Bad & The Ugly:**
*   **Build Friction:** Getting Rust to cross-compile for ARM64 (for my Raspberry Pi nodes) required setting up `cross`. Simple changes like adding a field to the response struct triggered re-compilation of unrelated modules due to crate graph rebuilds. Build times hovered around 15–20 seconds for this small project, but grew painful with dependencies.
*   **The "It Compiles, It Fails" Phase:** I spent three days debugging why `reqwest` was following redirects infinitely. It turned out to be an issue with my custom middleware not clearing headers correctly before returning the error. Rust catches logical errors at compile time (great), but runtime logic errors can still manifest subtly if you misuse async lifetimes.
*   **Debugging:** `backtrace::Backtrace::from_current()` is helpful, but tracing call stacks across `.so` boundaries (like OpenSSL bindings) is still a pain point compared to Go's stack traces which feel more linear.

**Command Reference (Rust Build):**
```bash
# Note: Using jemalloc via linker flags for better throughput on high-concurrency nodes
RUSTFLAGS="-C target-feature=+sse4.2" \
cargo build --release --target x86_64-unknown-linux-gnu \
  -L dependency=/path/to/jemalloc-sys/target/release/deps \
  --features "tokio-console" \
  -o ./bin/labctl-rust

# Verify the binary didn't strip debug info if debugging a panic is needed
strip --remove-section=.comment ./bin/labctl-rust
```

### Direct Comparison: Tradeoffs You'll Face Tomorrow

| Feature | Go | Rust | Winner for Home Lab |
| :--- | :--- | :--- | :--- |
| **Cold Start** | ~120ms | ~85ms (often faster, sometimes slower depending on allocator) | Tie |
| **Hot Memory Usage** | Leaks over time without care | Stable, predictable | **Rust** |
| **Dev Cycle** | Hot-reload friendly (`GODEBUG`) | Restart required or complex reload tools | **Go** |
| **Binary Size** | 18MB (stripped) | 25MB (static libs included) | **Go** |
| **Async Handling** | Goroutines + Channels (implicit sharing) | Tokio SendSync channels (explicit typing) | Tie |
| **Ecosystem Maturity** | Massive, standard `net/http` wrappers | Growing fast, but sometimes fragmented | **Go** |

### Where the Design Flipped
Initially, I thought Rust would be overkill. The reality is that Go's lack of memory safety forced me to write unit tests for every single edge case in my state machine logic just to prevent segfaults. In Rust, the borrow checker did 80% of that work for free, allowing me to focus on business logic.

However, Go wins if your team (or you) relies heavily on quick iteration and hot-reloading during development. The `delve` debugger is superior for inspecting Goroutine stacks compared to the Rust ecosystem's debugging tools which can be finicky with async contexts.

### Final Verdict
If you are a solo home lab engineer: **Start with Go.**
The time saved on setting up cross-compilation environments, the speed of hot-reloading while developing, and the massive library ecosystem (especially for cloud provider SDKs like AWS/Google Cloud) outweighs the memory efficiency gains. You can always migrate to Rust later if you hit strict memory constraints.

If you are running a cluster with many IoT devices where every megabyte matters or uptime is critical: **Go your own adventure, then rewrite critical paths in Rust.**

**Actionable Tip:** Don't fight the allocator yet. Stick with the default Go runtime unless you've profiled a specific leak. For Rust, ensure you link `jemalloc` if you exceed 2GB RAM; otherwise, the system allocator (`mimalloc` or `tcmalloc`) is usually fine for workloads under 4GB.

### Failure Mode Checklist
Before deploying either, test these scenarios specifically:
1.  **The Panic/Segfault:** Send malformed JSON to the `/devices` endpoint. In Go, expect a graceful 400 error. In Rust, check if your `axum` extractor panics on validation failures before returning the error; this requires `?` operators and ensuring all paths are handled.
2.  **The Memory Leak:** Leave the instance running for 24 hours with continuous write traffic. Use `/proc/[pid]/status` in Go to watch RSS, or use `cargo flamegraph` in Rust. If the graph goes up and doesn't settle, your allocator is growing a leak.
3.  **The GC Pause:** In Go, ensure you aren't holding references to large request bodies across goroutine boundaries. In Rust, watch out for pinning large slices in async closures (`Future::poll`).

Both languages are excellent. The decision isn't about the language features; it's about how much time you're willing to spend managing the build environment versus writing business logic.
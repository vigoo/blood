# WebAssembly, WASI, and the Component Model

Blood compiles directly to WebAssembly with **zero `wasi-libc` or C sysroot dependency**. The compiler ships a self-contained 32-bit linear-memory allocator (`memory.size` / `memory.grow`), a pure-Blood WIT 0.2/0.3 parser, resolver, synthesizer, world merger, `.wasm` component binary WIT extractor, and binding generator, a typed WebAssembly Component Model & Component Model Async binary encoder, colourless LLVM coroutine lowering (`compiler/bir/coro/`), and native WASI Preview 1 (`wasi_snapshot_preview1`), WASI Preview 2 (`0.2.6`), and WASI Preview 3 (`0.3.0`) backends in `std` and `pkg/http`.

Whether you are compiling a portable CLI program, building a zero-`.wit` **Code-First** WebAssembly component, implementing an external **WIT-First** world, or combining both in a **Hybrid** package, Blood maps Component Model boundaries directly onto its `service`, `layer`, `fails`, and `linear struct` systems with zero `std.Unsafe`.

---

## Prerequisites

You need a `clang` built with the `wasm32` backend and `wasm-ld` (`lld`). No WASI C sysroot is required.

- **Linux:** `sudo apt install clang lld` (Debian/Ubuntu) or `sudo dnf install clang lld` (Fedora)
- **macOS:** `brew install llvm lld` (set `BLOOD_CC` / `BLOOD_WASM_LD` if not on `PATH`)
- **Windows:** `winget install LLVM.LLVM` or `scoop install llvm`

Override tool paths with `BLOOD_CC` and `BLOOD_WASM_LD` when needed.

---

## Targets & Mental Model

Choose the target matching the WebAssembly environment your host runtime expects:

| Target alias | Canonical triple | Output (`--emit exe`) | Output (`--emit component`) | When to choose |
| --- | --- | --- | --- | --- |
| `wasm32-wasip3`, `wasip3` | `wasm32-wasip3` | WASI 0.3.0 Async CLI Component (`wasi:cli/command@0.3.0`) | Component Model Async binary (custom world or `wasi:http/service@0.3.0`) | Native Component Model Async (`async func`, `future<T>`, `stream<T>`, `error-context`) |
| `wasm32-wasip2`, `wasip2` | `wasm32-wasip2` | WASI 0.2.6 CLI Component (`wasi:cli/command@0.2.6`) | Component Model binary (custom Code-First / WIT-First / Hybrid world or `wasi:http/proxy@0.2.6`) | Production Component Model worlds, composable components, sockets, and HTTP |
| `wasm32-wasip1`, `wasm32-wasi`, `wasi`, `wasip1` | `wasm32-wasip1` | Core WebAssembly module (`wasi_snapshot_preview1`) | N/A (use `--emit cdylib` for core libraries) | Legacy WASI Preview 1 hosts and core-module tooling |
| `wasm32-unknown`, `wasm32` | `wasm32-unknown-unknown` | Freestanding core WebAssembly module | N/A (use `--emit cdylib` for core libraries) | Browser / embedded hosts with custom JS or host imports |

### Common Build Commands

```sh
# 1. WASI CLI Command Components / Modules
blood build app.main --target wasm32-wasip3 -o app-p3.wasm
blood build app.main --target wasm32-wasip2 -o app-p2.wasm
blood build app.main --target wasm32-wasip1 -o app-p1.wasm

# 2. Native WebAssembly Components (Code-First, WIT-First, Hybrid, or HTTP proxy/service)
blood build my_pkg --target wasm32-wasip2 --emit component -o my_pkg.wasm

# 3. Emit the final synthesized / merged .wit alongside the component binary
blood build my_pkg --target wasm32-wasip2 --emit component --emit-wit my_pkg.wit -o my_pkg.wasm

# 4. Override packaging with an explicit external WIT file or directory
blood build my_pkg --target wasm32-wasip2 --emit component --wit wit/ --world greeter -o greeter.wasm

# 5. Build a WASI Preview 3 Async Component
blood build async_pkg --target wasm32-wasip3 --emit component --emit-wit async_pkg.wit -o async_pkg.wasm

# 6. Core library module (.wasm) exporting @export functions and linear memory
blood build app.compute --target wasm32-wasip1 --emit cdylib -o lib.wasm

# 7. Inspect LLVM IR without needing wasm-ld
blood build app.main --target wasm32-wasip2 --emit ir -o ir-out/
```

Run the resulting `.wasm` component or module with any compatible WebAssembly / WASI runtime, configuring preopened directories, environment variables, network/HTTP capabilities, and guest arguments using your runtime's flags.

### Target & Environment Detection

`std.os.target()` returns a 4-way OS enum (`Linux`, `MacOs`, `Windows`, `Wasm`), while `std.os.wasm_env()` distinguishes WebAssembly environments:

```blood
match std.os.wasm_env() {
    .WasiP3 => { /* wasm32-wasip3 (Component Model Async) */ }
    .WasiP2 => { /* wasm32-wasip2 (Component Model) */ }
    .WasiP1 => { /* wasm32-wasip1 (core module) */ }
    .Freestanding => { /* wasm32-unknown-unknown */ }
    .None => { /* native OS */ }
}
```

Both `std.os.target()` and `std.os.wasm_env()` fold at compile time before LLVM emission, pruning unreachable branches and any foreign imports inside them.

Scope platform-specific foreign declarations with `@target(...)`:

| Attribute | Matches |
| --- | --- |
| `@target(os: "wasip3")` | `wasm32-wasip3` only |
| `@target(os: "wasip2")` | `wasm32-wasip2` only |
| `@target(os: "wasip1")` | `wasm32-wasip1` only |
| `@target(os: "wasm-freestanding")` | `wasm32-unknown-unknown` only |
| `@target(os: "wasm")` | All `wasm32` targets |

---

## Standard Library (`std.sys`) & `pkg/http` Capability Matrix

All portable `std.sys.*` services preserve Blood's capability model (`needs { std.sys.Fs, ... }` and `std.sys.Host`) — application code stays target-independent.

| Capability / Package | `wasm32-wasip1` | `wasm32-wasip2` (`0.2.6`) | `wasm32-wasip3` (`0.3.0`) |
| --- | --- | --- | --- |
| `std.sys.Stdio` | `fd_read`, `fd_write`, `fd_fdstat_get` (`is_tty`) | `wasi:cli/{stdin,stdout,stderr}`, `wasi:io/streams`, `wasi:cli/terminal-*` | `wasi:cli/{stdin,stdout,stderr}` (stream-based), `wasi:cli/terminal-*` |
| `std.sys.Env` / `std.os.args` | `args_*`, `environ_*` (`hostname` -> `ENOSYS`) | `wasi:cli/environment@0.2.6` | `wasi:cli/environment@0.3.0` |
| `std.sys.Clock` | `CLOCKID_MONOTONIC`, `CLOCKID_REALTIME`, `poll_oneoff` sleep | `wasi:clocks/{monotonic-clock,wall-clock}`, `wasi:io/poll` | `wasi:clocks/{monotonic-clock,system-clock}` (`wait-for`) |
| `std.sys.Random` | `random_get` | `wasi:random/random@0.2.6` | `wasi:random/random@0.3.0` |
| `std.sys.Fs` | Preopened dirs (`path_open`, `fd_readdir`, symlinks, times; `lock`/`mmap` -> `ENOSYS`) | Preopened dirs via `wasi:filesystem/{preopens,types}@0.2.6` | Preopened dirs via `wasi:filesystem/{preopens,types}@0.3.0` (streaming `read-via-stream` / `write-via-stream` / `read-directory`) |
| `std.sys.Poll` | `poll_oneoff` (descriptors & monotonic timeouts) | `wasi:clocks/monotonic-clock` + `wasi:io/poll` | `wasi:clocks/monotonic-clock#wait-for` + `std.wasm.p3.WaitableSet` |
| `std.sys.Net` (TCP/UDP) | `ENOSYS` | `wasi:sockets/{instance-network,network,tcp*,udp*}@0.2.6` | `wasi:sockets/types@0.3.0` (TCP streaming `send`/`receive`/`listen`, async `connect`, UDP) |
| `std.sys.Dns` | `ENOSYS` | `wasi:sockets/ip-name-lookup@0.2.6` | `wasi:sockets/ip-name-lookup@0.3.0` (`async func resolve-addresses`) |
| `http.Client` (`pkg/http`) | — | `http.Client.WasiP2`: `wasi:http/{types,outgoing-handler}@0.2.6` (host TLS, no `.Ffi`) | `http.Client.WasiP3`: streaming `wasi:http/{types,client}@0.3.0` (host TLS, no `.Ffi`) |
| Incoming HTTP (`--emit component`) | — | Auto-packaged `wasi:http/proxy@0.2.6` via `http.wasi_p2_serve_incoming` | Auto-packaged `wasi:http/service@0.3.0` via `http.wasi_p3_serve_incoming` |
| `std.sys.Process` / `Signals` | `exit` -> `proc_exit`; spawn/kill -> `ENOSYS` | `exit` -> `wasi:cli/exit@0.2.6`; spawn/kill -> `ENOSYS` | `exit` -> `wasi:cli/exit@0.3.0`; spawn/kill -> `ENOSYS` |
| Async handles & coroutines | — | — | Colourless multi-yield LLVM coroutines (`compiler/bir/coro/`) + `std.wasm.p3` (`ByteStreamReader`/`Writer`, `StreamReader`/`Writer<T>`, `FutureReader`/`Writer<T>`, `WaitableSet`, `Subtask`, `ErrorContext`, `TaskGroup`, `wait_all_waitables`) |

### Preopened Directories & Path Resolution

WASI grants filesystem access exclusively through **preopened directories** supplied by the host runtime (`wasi:filesystem/preopens@0.3.0` on Preview 3; `wasi:filesystem/preopens@0.2.6` on Preview 2; `fd_prestat_get` on Preview 1):

- `std.sys.Fs` selects the **longest matching mount prefix** for each path (normalizing leading `./` and trailing `/`).
- Relative paths match a `.` preopen (or matching relative mount); absolute paths match `/` or an explicit absolute mount such as `/work`.
- Path traversal above a preopen root (such as `/work/../secret`) is rejected with `IoKind.Denied` (`EACCES`).

---

## Native WebAssembly Component Model

Blood natively supports the WebAssembly Component Model through **three workflows that share one unified programming model**:

1. **Code-First (zero `.wit` files):** Annotate Blood `service`s, `layer`s, and `struct`s directly with `@component_import`, `@component_export`, `@component_resource`, and `@wit(...)`. The compiler validates WIT compatibility at `blood check` time, synthesizes the canonical WIT world internally, generates all Canonical ABI bridges in memory, and packages the `.wasm` component automatically.
2. **WIT-First (zero generated files on disk — from `.wit` OR `.wasm` component binaries):** Declare external `.wit` files, WIT package directories, or compiled `.wasm` component binaries directly in `package.blood` via `wit: [Wit { path: "...", world: "...", ns: "...", target: "...", invert: false }]`. When `path` ends in `.wasm`, Blood's pure-Blood Component Model binary decoder extracts its WIT world directly with no external tools — set `invert: true` to import the other component's exports so you can call and compose with it directly. Blood expands bindings in memory during workspace discovery (full K2 incremental hashing on every `.wit` / `.wasm` file, visible to `check`, `test`, `build`, `map`, `show`, and LSP; skipped by `lint` and `lint --fix`).
3. **Hybrid (WIT-First + Code-First + `std.sys` in one package):** Declare external WIT worlds in `package.blood`, add extra `@component_import` / `@component_export` services in Blood code, and call standard `std.sys.*` services (`needs { std.sys.Clock }`, etc.). The compiler merges all worlds, detects any conflicting interface signatures at compile time, automatically includes reached WASI stdlib imports, and optionally writes the unified `.wit` via `--emit-wit PATH`.

Across **all three workflows**:
- **Imported interfaces** are Blood `service`s with a default `<Service>.Live` layer (swappable in tests via `provide { MyFake }`).
- **Exported interfaces** are implemented via `@component_export pub layer MyImpl: TargetService { ... }`.
- **Host capabilities** (`needs { std.sys.Clock }`, `needs { std.sys.Stdio }`, etc.) declared on an exported `layer` are automatically wired by the generated `@wasm_export` component entry bridge (respecting your package's `caps` policy, never granting `std.Unsafe`) and automatically added to the component's WASI imports.

---

## Complete Blood ↔ WIT Type Mapping Reference

Every type crossing a `@component_import` or `@component_export` boundary is validated at compile time (`blood check`). Generic structs/enums (other than `Vec<T>`, `Option<T>`, `Result<T, E>`, `FutureReader<T>`, `StreamReader<T>`), closures, raw pointers, private record fields, and cyclic value types are rejected with clear diagnostics.

### Primitives

| Blood Type | WIT Type | Notes |
| --- | --- | --- |
| `bool` | `bool` | Canonical 1-byte boolean |
| `u8`, `u16`, `u32`, `u64` | `u8`, `u16`, `u32`, `u64` | Unsigned integers |
| `i8`, `i16`, `i32`, `i64` | `s8`, `s16`, `s32`, `s64` | Signed integers |
| `f32`, `f64` | `f32`, `f64` | IEEE 754 floats |
| `str` | `string` | UTF-8 string (Canonical ABI `(ptr, len)` + `cabi_post_*`) |
| `u32` (from WIT `char`) | `char` | Unicode scalar value |

### Compound Types & Error Handling

| Blood Type | WIT Type | Rules & Notes |
| --- | --- | --- |
| `pub struct S { pub a: T, ... }` | `record s { a: t, ... }` | All fields must be `pub`; must have at least 1 field; must be acyclic |
| `pub enum E { A, B }` (all unit) | `enum e { a, b }` | Unit-only enum; discriminant sized to 1/2/4 bytes |
| `pub enum V { A, B(T), C { x: U } }` | `variant v { a, b(t), c(u) }` | At most one payload field per variant case (use a tuple or record struct for multiple values) |
| `@wit(flags) pub struct F { pub bits: u32 }` | `flags f { ... }` | Single `pub` unsigned integer field (`u8` ≤ 8, `u16` ≤ 16, `u32` ≤ 32, `u64` ≤ 64 flags) |
| `(T1, T2, ...)` | `tuple<t1, t2, ...>` | Non-empty tuple |
| `Vec<T>` | `list<t>` | Contiguous Canonical ABI `(ptr, len)` |
| `Option<T>` | `option<t>` | Discriminant `0` = `None`, `1` = `Some(v)` |
| `Result<T, E>` | `result<t, e>` | Either side may be `()` (`result<_, e>`, `result<t>`, or bare `result`) |
| `fn op(...) -> T fails { E }` | `op: func(...) -> result<t, e>` | Idiomatic Blood error effect; single nominal error type `E` (`struct` or `enum`); `()` return maps to `result<_, e>` |

### Resources (Imported & Guest-Exported)

| Blood Construct | WIT Construct | Rules & Notes |
| --- | --- | --- |
| `@component_resource("ns:pkg/iface@ver") pub linear struct R { priv handle: u32 }` | Imported `resource r` | Linear ownership prevents handle leaks; `.close(move r)` is generated automatically (calls `[resource-drop]`). Use `R` for `borrow<r>` params, `move R` for `own<r>` params, and `R` return for `own<r>` |
| `@component_resource("ns:pkg/iface@ver") pub struct R { ... }` | Exported stateful `resource r` | Regular stateful Blood `struct` (no `Clone` required!). Backed automatically by zero-`Unsafe` `std.wasm.ResourceTable<R>` + `[resource-new]`, `[resource-rep]`, `[resource-drop]`, and host-triggered `[dtor]` |
| `@wit(constructor) fn new(...) -> R` | `constructor(...)` | Inside a resource-scoped `service`; must return `R` (not fallible) |
| `fn f(r: R, ...)` or `fn f(mut r: R, ...)` | `[method]r.f` | First parameter borrows `R` (`mut r` mutates guest state in place with zero copies) |
| `fn f(move r: R, ...)` | `[static]r.f` taking `own<r>` | Consumes ownership (`[resource-rep]` + table removal + `[resource-drop]`) |
| `fn f(...)` (first param not `R`) | `[static]r.f` | Static resource function (may use `fails { E }` to return `result<own<r>, e>`) |

Multiple `@component_resource` types and freestanding services targeting the same `"ns:pkg/iface@ver"` are automatically merged into **one** WIT `interface`.

### WASI Preview 3 Async (`wasm32-wasip3`)

| Blood Construct | WIT Construct | Notes |
| --- | --- | --- |
| `@wit(async) fn op(...) -> T` | `op: async func(...) -> t` | Emits `[async-lift]` + `[callback][async-lift]` + `[task-return]` on exports and automatic `[async-lower]` + non-blocking `start_<fn>` / `await_result()` on imports |
| `std.wasm.p3.FutureReader<T>` / `FutureWriter<T>` | `future<t>` | Linear Component Model future handles with per-type canonical builtins (`future.new`/`read`/`write`/`drop-*`) |
| `std.wasm.p3.ByteStreamReader` / `ByteStreamWriter` | `stream<u8>` | Linear byte-stream handles (`byte_stream_new`, `read_chunk`, `read_all`, `write_chunk`, `write_all`, `close`, plus zero-copy `into_raw_handle`) |
| `std.wasm.p3.StreamReader<T>` / `StreamWriter<T>` | `stream<t>` | Generic typed linear stream handles (`<T>` supports linear resources such as `TcpSocket`) |
| `std.wasm.p3.ErrorContext` | `error-context` | Linear Component Model async error context (`ErrorContext.new`, `.debug_message()`, `.close()`) |

---

## Complete Attribute, Manifest, and CLI Reference

### Component & WIT Attributes

| Attribute | Valid Targets | Purpose |
| --- | --- | --- |
| `@component_import("ns:pkg/iface@ver")` | `pub service` | Declares a Code-First imported component interface; compiler generates `<Service>.Live` |
| `@component_import("ns:pkg/iface@ver", resource: R)` | `pub service` | Declares constructor/method/static ops for imported `@component_resource` `R` |
| `@component_export("ns:pkg/iface@ver")` | `pub service` | Declares an exported component interface contract |
| `@component_export("ns:pkg/iface@ver", resource: R)` | `pub service` | Declares constructor/method/static ops for guest-exported stateful `@component_resource` `R` |
| `@component_export` | `pub layer L: S` | Binds layer `L` to export service `S` (inherits interface & resource metadata from `S`; works identically for Code-First and WIT-First!) |
| `@component_resource("ns:pkg/iface@ver")` | `pub linear struct` (import) or `pub struct` (export) | Associates a Blood struct with a WIT `resource` in the named interface (optional `, name: "kebab-name"`) |
| `@wit(name: "kebab-name")` | `struct`, `enum`, field, variant, `service` op | Overrides default `snake_case` / `UpperCamel` -> `kebab-case` WIT naming (useful for keyword collisions in Blood or WIT) |
| `@wit(constructor)` | `service` op | Marks a resource-scoped op as a WIT `constructor(...)` |
| `@wit(async)` | `service` op | Marks a `service` op as a WASI Preview 3 `async func` |
| `@wit(flags)` | `pub struct` | Maps a single-unsigned-integer struct to WIT `flags` |

### `package.blood` Declarative WIT Manifest (`wit: [...]`)

```blood
Package {
    name: "my_component",
    version: "0.1.0",
    wit: [
        Wit {
            path: "wit",              // relative .wit file, WIT package dir (with optional deps/), or .wasm component binary
            world: "greeter",         // optional world name (required if the WIT package defines >1 world)
            ns: "my_component.wit",   // optional Blood namespace (defaults to "<pkg>.wit")
            target: "wasip2",         // optional: "" (default), "wasip2", or "wasip3"
            invert: false,            // optional: true to flip exports <-> imports (call another .wasm component directly!)
        },
    ],
}
```

Validation rules:
- `path` must be a non-empty relative path inside the package directory (no leading `/`, no `\` separators, and no `..` path segments).
- `ns`, if provided, must be a valid dotted Blood namespace identifier (`a.b.c`).
- `target`, if provided, must be `"wasip2"`, `"wasip3"`, `"wasm32-wasip2"`, or `"wasm32-wasip3"`.
- Every `.wit` file under `path` (including `deps/`) or binary `.wasm` file is hashed by K2: editing any `.wit` or dependency `.wasm` invalidates downstream checks and builds automatically.

### CLI Flags & Subcommands

| Command / Flag | Description |
| --- | --- |
| `blood build ENTRY --target wasm32-wasip2 --emit component -o OUT.wasm` | Package Code-First, WIT-First, Hybrid, or `wasi:http/proxy@0.2.6` component |
| `blood build ENTRY --target wasm32-wasip3 --emit component -o OUT.wasm` | Package WASI Preview 3 Async component (custom world or `wasi:http/service@0.3.0`) |
| `--emit-wit PATH` | Write the final synthesized / merged `.wit` document alongside the `.wasm` component (requires `--emit component`) |
| `--wit PATH [--world NAME]` | Explicitly package using an external `.wit` file, directory, or `.wasm` component binary (overrides `package.blood` `wit:`; requires `--emit component`) |
| `blood wit bindgen <PATH> [--world NAME] [--namespace NS] [--target wasip2\|wasip3] [--invert] [-o OUT]` | Standalone binding generator accepting `.wit` files, directories, or `.wasm` component binaries |

---

## Working Code Examples

### 1. WASI CLI, Networking, and Outgoing HTTP

Standard Blood programs using `std.sys.*` and `pkg/http` compile directly to WASI CLI executables (`--target wasm32-wasip1`, `wasm32-wasip2`, or `wasm32-wasip3`):

```blood
namespace net_fetch;

pub fn main() -> u8 needs { std.sys.Stdio, std.sys.Dns, std.sys.Net } {
    try {
        let addrs = std.sys.Dns.resolve("localhost")?
        std.sys.Stdio.println("resolved ${addrs.len()} address(es)")

        let listener = std.sys.Net.listen(std.sys.SocketAddr.localhost(0u16), std.sys.ListenOptions {})?
        defer std.sys.Net.close_quiet(move listener)
        let port = std.sys.Net.local_port(listener)?

        let client = std.sys.Net.connect(std.sys.SocketAddr.localhost(port), Option.None)?
        defer std.sys.Net.close_quiet(move client)
        let server = std.sys.Net.accept(listener)?
        defer std.sys.Net.close_quiet(move server)

        std.sys.Net.send(client, [72u8, 105u8])?
        let buf = std.bytes.Bytes.new()
        let n = std.sys.Net.recv_upto(server, mut buf, 64u64)?
        std.sys.Stdio.println("received ${n} bytes: ${std.text.from_utf8_lossy(buf.view_of())}")
        0u8
    } catch {
        e => {
            std.sys.Stdio.eprintln("network error: $e")
            1u8
        }
    }
}
```

Outgoing HTTP/HTTPS uses `http.Client.WasiP2` on `wasm32-wasip2` or streaming `http.Client.WasiP3` on `wasm32-wasip3` (`pkg/http`), delegating HTTP and TLS to the host runtime without requiring `.Ffi`:

```blood
namespace fetch_demo;

pub fn main() -> u8 needs { std.sys.Stdio } {
    provide { http.Client = http.Client.WasiP3 } { // or http.Client.WasiP2 on wasm32-wasip2
        try {
            let req = http.ClientRequest.get("https://example.com/")
            let resp = http.Client.execute(req)?
            let _ = try std.sys.Stdio.write_out("status=${resp.status} bytes=${resp.body.len()}\n")
            0u8
        } catch {
            _ => {
                std.sys.Stdio.eprintln("http error")
                1u8
            }
        }
    }
}
```

---

### 2. Pure Code-First Component (Zero `.wit` Files + Stateful Exported Resource)

This package exports a stateful `Counter` resource (no `@derive(Clone)` required!), a co-located `CounterSnapshot` record, a fallible static factory using `fails { CounterError }`, a mutating method (`mut c`), an owned-handle-consuming method (`move other`), a `@wit(name: ...)` rename override, and an automatic host-triggered `[dtor]` — with **zero `.wit` files**:

```blood
// app/package.blood
Package {
    name: "counter_provider",
    version: "0.1.0",
}
```

```blood
// app/main.blood
namespace counter_provider;

@component_resource("demo:res/counters@0.1.0")
pub struct Counter {
    pub value: u32
    pub label: str
}

pub struct CounterSnapshot {
    pub label: str
    pub value: u32
}

pub struct CounterError {
    pub message: str
}

@component_export("demo:res/counters@0.1.0", resource: Counter)
pub service CounterApi {
    @wit(constructor)
    fn new(init: u32, label: str) -> Counter
    fn try_new(init: u32, label: str) -> Counter fails { CounterError }
    fn inc(mut c: Counter, by: u32) -> u32
    fn absorb(mut c: Counter, move other: Counter) -> u32
    fn get(c: Counter) -> u32
    fn snapshot(c: Counter) -> CounterSnapshot
    @wit(name: "format-counter")
    fn describe(c: Counter) -> str
    fn default_start() -> u32
}

@component_export
pub layer MyCounter: CounterApi {
    fn new(init: u32, label: str) -> Counter {
        Counter { value: init, label: label.clone() }
    }
    fn try_new(init: u32, label: str) -> Counter fails { CounterError } {
        if label == "" { fail CounterError { message: "empty label" } }
        Counter { value: init, label: label.clone() }
    }
    fn inc(mut c: Counter, by: u32) -> u32 {
        c.value = c.value + by
        c.value
    }
    fn absorb(mut c: Counter, move other: Counter) -> u32 {
        c.value = c.value + other.value
        c.value
    }
    fn get(c: Counter) -> u32 {
        c.value
    }
    fn snapshot(c: Counter) -> CounterSnapshot {
        CounterSnapshot { label: c.label.clone(), value: c.value }
    }
    fn describe(c: Counter) -> str {
        "${c.label}=${c.value}"
    }
    fn default_start() -> u32 {
        100u32
    }
}
```

A second Code-First component can import `Counter` as a `linear struct` (compiler-enforced `.close()` cleanup) and compose directly with `counter-provider.wasm`:

```blood
namespace counter_driver;

@component_resource("demo:res/counters@0.1.0")
pub linear struct Counter {
    priv handle: u32
}

pub struct CounterSnapshot {
    pub label: str
    pub value: u32
}

pub struct CounterError {
    pub message: str
}

@component_import("demo:res/counters@0.1.0", resource: Counter)
pub service CounterApi default CounterApi.Live {
    @wit(constructor)
    fn new(init: u32, label: str) -> Counter
    fn try_new(init: u32, label: str) -> Counter fails { CounterError }
    fn inc(c: Counter, by: u32) -> u32
    fn absorb(c: Counter, move other: Counter) -> u32
    fn get(c: Counter) -> u32
    fn snapshot(c: Counter) -> CounterSnapshot
    @wit(name: "format-counter")
    fn describe(c: Counter) -> str
    fn default_start() -> u32
}

@component_export("wasi:cli/run@0.2.6")
pub service Run {
    fn run() -> Result<(), ()>
}

@component_export
pub layer MyRun: Run needs { CounterApi } {
    fn run() -> Result<(), ()> {
        let c1 = CounterApi.new(10u32, "hits")
        let c2 = CounterApi.new(50u32, "misses")
        let _ = CounterApi.inc(c1, 12u32)
        // `move c2` transfers ownership (`own<counter>`) into `c1` — `c2` is consumed cleanly!
        let total = CounterApi.absorb(c1, move c2)
        let ok = total == 72u32 && CounterApi.describe(c1) == "hits=72"
        Counter.close(move c1)
        if ok { Result.Ok(()) } else { Result.Err(()) }
    }
}
```

Build both components and optionally emit the synthesized WIT contract:

```sh
blood build counter_provider --target wasm32-wasip2 --emit component --emit-wit counters.wit -o counter-provider.wasm
blood build counter_driver   --target wasm32-wasip2 --emit component -o counter-driver.wasm
```

---

### 3. Pure WIT-First Component (Zero Generated Files on Disk)

Place your external `.wit` files (and any `deps/` sub-packages) under `wit/` and declare them in `package.blood`:

```wit
// app/wit/world.wit
package demo:greeter@0.1.0;

interface types {
    record user { id: u64, name: string }
    enum role { guest, admin }
}

interface api {
    use types.{user, role};
    greet: func(u: user, r: role) -> result<string, string>;
}

world greeter {
    export api;
}
```

```blood
// app/package.blood
Package {
    name: "wit_greeter",
    version: "0.1.0",
    wit: [Wit { path: "wit", world: "greeter", ns: "greeter.wit" }],
}
```

```blood
// app/main.blood
namespace wit_greeter;

@component_export
pub layer MyApi: greeter.wit.Api {
    fn greet(u: greeter.wit.User, r: greeter.wit.Role) -> Result<str, str> {
        if u.name == "" { return Result.Err("empty name") }
        let tag = match r {
            greeter.wit.Role.Guest => "guest"
            greeter.wit.Role.Admin => "admin"
        }
        Result.Ok("Hello ${u.name}#${u.id} [${tag}]")
    }
}
```

Build with zero `--wit` flags — Blood reads `package.blood` automatically:

```sh
blood build wit_greeter --target wasm32-wasip2 --emit component -o greeter.wasm
```

---

### 4. Hybrid Component (WIT-First + Code-First + `std.sys.Clock` + `--emit-wit`)

Combine an external WIT world (`wit/world.wit`), an additional Code-First exported interface (`demo:admin/health@0.1.0`), and Blood's standard `std.sys.Clock` service in one package:

```blood
// app/package.blood
Package {
    name: "hybrid_svc",
    version: "0.1.0",
    wit: [Wit { path: "wit", world: "svc", ns: "svc.wit" }],
}
```

```blood
// app/main.blood
namespace hybrid_svc;

// Implements the external WIT-First interface `demo:app/api@0.1.0`.
@component_export
pub layer MyApi: svc.wit.Api {
    fn echo(msg: str) -> str { "echo:${msg}" }
}

// Adds a Code-First interface not present in `wit/world.wit`.
@component_export("demo:admin/health@0.1.0")
pub service Health {
    @wit(name: "check-now")
    fn check_status() -> i64
}

// Declaring `needs { std.sys.Clock }` automatically wires `std.sys.Clock.Live`
// in the component entry bridge AND merges `wasi:clocks/wall-clock@0.2.6` into the world!
@component_export
pub layer MyHealth: Health needs { std.sys.Clock } {
    fn check_status() -> i64 {
        std.sys.Clock.wall().ns
    }
}
```

```sh
blood build hybrid_svc --target wasm32-wasip2 --emit component --emit-wit hybrid-svc.wit -o hybrid-svc.wasm
```

The emitted `hybrid-svc.wit` and the packaged `hybrid-svc.wasm` both contain `export demo:app/api@0.1.0`, `export demo:admin/health@0.1.0`, and `import wasi:clocks/wall-clock@0.2.6`.

---

### 5. WASI HTTP Proxy (`0.2.6`) & WASI Preview 3 Async Component (`0.3.0`)

#### WASI 0.2.6 Incoming HTTP Proxy

```blood
namespace api;

fn route(method: http.Method, path: str, headers: http.ClientHeaders, body: Vec<u8>) -> (u16, http.ClientHeaders, Vec<u8>) {
    let resp_headers = http.ClientHeaders.new()
    let _ = (try resp_headers.append("content-type", "text/plain")).ok()

    if method is http.Method.Get && path == "/health" {
        (200u16, resp_headers, [111u8, 107u8]) // "ok"
    } else if method is http.Method.Post && path == "/echo" {
        (201u16, resp_headers, body)
    } else {
        (404u16, resp_headers, [110u8, 111u8, 116u8, 32u8, 102u8, 111u8, 117u8, 110u8, 100u8])
    }
}

@wasm_export("wasi:http/incoming-handler@0.2.6#handle")
pub fn handle_http(req_h: u32, response_out_h: u32) {
    http.wasi_p2_serve_incoming(req_h, response_out_h, route)
}
```

```sh
blood build api.handle_http --target wasm32-wasip2 --emit component -o api.wasm
```

Blood detects the `wasi:http/incoming-handler@0.2.6#handle` export and automatically packages a `wasi:http/proxy@0.2.6` component (and similarly auto-packages `wasi:http/service@0.3.0` on `wasm32-wasip3`).

#### WASI 0.3.0 Streaming HTTP Service (`wasi:http/service@0.3.0`)

```blood
namespace api_p3;

priv fn route(method: http.Method, path: str, headers: http.ClientHeaders, body: Vec<u8>) -> (u16, http.ClientHeaders, Vec<u8>) {
    let rh = http.ClientHeaders.new()
    let _ = (try rh.append("content-type", "text/plain")).ok()
    if method is http.Method.Post && path == "/echo" {
        (200u16, rh, body)
    } else {
        (200u16, rh, [111u8, 107u8]) // "ok"
    }
}

priv fn handle_body(req_h: i32) {
    http.wasi_p3_serve_incoming(req_h.to_u32(), route)
}

@wasm_export("[async-lift]wasi:http/handler@0.3.0#handle")
pub fn handle(req_h: i32) -> i32 {
    std.wasm.p3.task_group_enter()
    handle_body(req_h)
    std.wasm.p3.task_group_exit_or_wait()
}

@wasm_export("[callback][async-lift]wasi:http/handler@0.3.0#handle")
pub fn handle_cb(ev: i32, waitable: i32, payload: i32) -> i32 {
    std.wasm.p3.task_group_on_callback(ev.to_u32(), waitable.to_u32(), payload.to_u32())
}
```

```sh
blood build api_p3.handle --target wasm32-wasip3 --emit component -o api-p3.wasm
```

#### WASI Preview 3 Streaming, Futures & Concurrent Tasks (`.wasm` Binary Import)

Point `package.blood` directly at a compiled `.wasm` component binary with `invert: true` to import its exported async interfaces with zero `.wit` files:

```blood
// driver/package.blood
Package {
    name: "stream_driver",
    version: "0.1.0",
    wit: [Wit { path: "deps/worker.wasm", ns: "worker.wit", target: "wasip3", invert: true }],
}
```

```blood
// worker/main.blood — colourless async consumer reading stream<u8> and future<str>
namespace worker;

@component_export("demo:pipe/worker@0.1.0")
pub service Worker {
    @wit(async)
    fn consume(move data: std.wasm.p3.ByteStreamReader, move note: std.wasm.p3.FutureReader<str>) -> str
}

@component_export
pub layer LiveWorker: Worker {
    fn consume(move data: std.wasm.p3.ByteStreamReader, move note: std.wasm.p3.FutureReader<str>) -> str {
        let body = (try std.text.from_utf8_slice(data.read_all()[..])).ok() ?? ""
        let tag = std.wasm.p3.string_future_read(move note) ?? "missing"
        "${tag}:${body}"
    }
}
```

```blood
// driver/main.blood — non-blocking [async-lower] start_consume + streaming writes + future resolution
namespace stream_driver;

@component_export("wasi:cli/run@0.3.0")
pub service Run {
    @wit(async)
    fn run() -> Result<(), ()>
}

@component_export
pub layer MyRun: Run {
    fn run() -> Result<(), ()> {
        let (sw, sr) = std.wasm.p3.byte_stream_new()
        let (fw, fr) = std.wasm.p3.string_future_new()
        let task = worker.wit.Worker.start_consume(move sr, move fr)
        let _ = sw.write_all([104u8, 105u8]) // "hi"
        sw.close()
        let _ = std.wasm.p3.string_future_write(move fw, "ok")
        if task.await_result() == "ok:hi" { Result.Ok(()) } else { Result.Err(()) }
    }
}
```

Blood's colourless LLVM coroutine pass (`compiler/bir/coro/`) automatically transforms every function that transitively suspends (such as `read_all`, `write_all`, `string_future_read`, `monotonic_clock_wait_for`, `wait_all_waitables`, `std.sys.Fs`, `std.sys.Net`, and `http.Client.WasiP3`) into stackless continuations driven by the Component Model Async callback loop — no `async`/`await` keywords in Blood code.

---

### 6. Native Host Unit-Testing of Components (Zero Wasm Runtime Required)

Because component imports are ordinary Blood `service`s with `.Live` layers and component exports are ordinary `layer`s, you can unit-test your entire component natively with `blood test` by swapping `.Live` and `std.sys.*` layers via `provide`:

```blood
namespace hybrid_svc;

priv layer FixedClock: std.sys.Clock {
    fn now() -> u64 { 1_000u64 }
    fn wall() -> std.time.Timestamp { std.time.Timestamp { ns: 1_700_000_000_000_000_000i64 } }
    fn zone_offset(_: std.time.Timestamp) -> i64 fails { std.sys.IoError } { 0i64 }
    fn sleep(_: std.time.Duration) {}
}

test "hybrid component logic runs natively with fake Clock" {
    provide { MyApi, MyHealth, std.sys.Clock = FixedClock } {
        assert svc.wit.Api.echo("hi") == "echo:hi"
        assert Health.check_status() == 1_700_000_000_000_000_000i64
    }
}
```

Run natively in milliseconds:

```sh
blood test app/
```

---

## Low-Level Escape Hatches & Internal Modules

Normal component authors should use `@component_import`, `@component_export`, `@component_resource`, `@wit(...)`, and `package.blood` `wit: [...]`. For custom host ABIs, freestanding `wasm32-unknown-unknown` modules, or compiler work, the lower-level building blocks are also available:

- **`@wasm_import("module", "name")`**: binds an `extern service` op to a core WebAssembly import `(module, name)`.
- **`@wasm_export("name")`**: exports a top-level function under the exact WebAssembly export name (including Canonical ABI names such as `wasi:http/incoming-handler@0.2.6#handle` or `[async-lift]...`).
- **`std.wasm.cabi`**: zero-`std.Unsafe` Canonical ABI `Block` / `Slice` linear-memory helpers (`lower_str`, `lift_str`, `lower_bytes`, `lift_bytes`, `cabi_realloc`, `free_raw32`).
- **`std.wasm.ResourceTable<T>`**: zero-`std.Unsafe` 1-based `u32` guest resource slab (`insert`, `take_slot`, `restore_slot`, `take_remove`, `get_opt`, `get_cloned`, `set`, `with_mut`, `remove`).
- **`std.wasm.p3`**: WASI Preview 3 Component Model Async primitives (`WaitableSet`, `Subtask`, `ErrorContext`, `FutureReader`/`Writer`, `ByteStreamReader`/`Writer`, `TaskGroup`).

> [!NOTE]
> **Compiler Bootstrap Note:** `std/sys/pal/wasi/p2/wit_p2.blood` and `std/sys/pal/wasi/p3/p3_wit.blood` remain checked in as pre-generated Blood sources so the `std` package continues to compile cleanly when bootstrapping from an older host seed binary that precedes declarative `package.blood` `wit: [...]`. Once the host seed compiler is updated, `std` can switch directly to declarative `wit: [...]` with zero API changes.

---

## Current Limitations

- **Single-threaded execution:** `std.sys.Thread` / `std.tasks` spawn fails cleanly with `ENOSYS` on `wasm32-*` targets (use `std.wasm.p3.TaskGroup` for cooperative concurrency on `wasm32-wasip3`).
- **Build knobs:** `--lto` and `--pgo` are refused on `wasm32-*` targets; `--dev` and `--release` (with `--opt 0|1|2|3|s|z`) are supported.
- **No dynamic `dlopen` / hot-reload:** use `--emit exe`, `--emit component`, or `--emit cdylib` (`--emit dylib` and `--emit staticlib` are native-only).

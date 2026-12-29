# WebAssembly & WASI (`wasm32-wasip1`, `wasm32-wasip2`, `wasm32-wasip3`)

Blood compiles directly to WebAssembly with **zero `wasi-libc` or C sysroot dependency**. The compiler ships a self-contained 32-bit linear-memory allocator over `memory.size`/`memory.grow`, a pure-Blood WIT 0.2/0.3 parser/resolver/binding generator, a typed WebAssembly Component Model & Component Model Async binary encoder, colourless BIR stackless continuation lowering (`compiler/bir/coro/`), and native WASI Preview 1 (`wasi_snapshot_preview1`), WASI Preview 2 (`0.2.6`), and WASI Preview 3 (`0.3.0`) backends in `std`.

## Prerequisites

You need a `clang` built with the `wasm32` backend and `wasm-ld` (`lld`). No WASI C sysroot is required.

- **Linux:** `sudo apt install clang lld` (Debian/Ubuntu) or `sudo dnf install clang lld` (Fedora)
- **macOS:** `brew install llvm lld` (then set `BLOOD_CC` / `BLOOD_WASM_LD` if not on `PATH`)
- **Windows:** `winget install LLVM.LLVM` or `scoop install llvm`

Override tool paths with `BLOOD_CC` and `BLOOD_WASM_LD` when needed.

## Building & Running

| Target alias | Canonical triple | Output format |
| --- | --- | --- |
| `wasm32-wasip3`, `wasip3` | `wasm32-wasip3` | WebAssembly Component Model Async binary (`wasi:cli/command@0.3.0`) |
| `wasm32-wasip2`, `wasip2` | `wasm32-wasip2` | WebAssembly Component Model binary (`\0asm\x0d\x00\x01\x00`) |
| `wasm32-wasip1`, `wasm32-wasi`, `wasi`, `wasip1` | `wasm32-wasip1` | Core WebAssembly module (`wasi_snapshot_preview1`) |
| `wasm32-unknown`, `wasm32` | `wasm32-unknown-unknown` | Freestanding core WebAssembly module |

```sh
# Build a WASI Preview 3 Async CLI Command Component (wasi:cli/command@0.3.0)
blood build app.main --target wasm32-wasip3 -o app-p3.wasm

# Build a WASI Preview 2 CLI Command Component (wasi:cli/command@0.2.6)
blood build app.main --target wasm32-wasip2 -o app.wasm

# Build a WASI Preview 2 Component (--emit component):
# - automatically packaged as wasi:http/proxy@0.2.6 if it exports wasi:http/incoming-handler@0.2.6#handle
# - otherwise emits a core module exporting memory, cabi_realloc, and @wasm_export symbols
blood build proxy.handle_http --target wasm32-wasip2 --emit component -o proxy.wasm

# Build a WASI Preview 1 core module (.wasm)
blood build app.main --target wasm32-wasip1 -o app-p1.wasm

# Build a core library module (.wasm) exporting @export functions and linear memory
blood build app.compute --target wasm32-wasip1 --emit cdylib -o lib.wasm

# Inspect LLVM IR without needing wasm-ld
blood build app.main --target wasm32-wasip2 --emit ir -o ir-out/
```

Run the resulting `.wasm` component or module with any compatible WebAssembly / WASI runtime, passing preopened directories, environment variables, network/HTTP capabilities, and guest arguments using your runtime's flags.

For convenience, `blood run --target wasm32-wasip1` and `blood run --target wasm32-wasip2` also build and execute a workspace entry or standalone `.blood` script directly if a compatible runner is installed (override the path with `BLOOD_WASMTIME`):

```sh
blood run --target wasm32-wasip2 script.blood -- arg1 "arg 2"
```

## Target & Environment Detection

Blood keeps `std.os.target()` as a 4-way OS enum (`Linux`, `MacOs`, `Windows`, `Wasm`) and exposes the WebAssembly runtime environment separately via `std.os.wasm_env()`:

```blood
match std.os.wasm_env() {
    .WasiP3 => { /* wasm32-wasip3 (Component Model Async) */ }
    .WasiP2 => { /* wasm32-wasip2 (Component Model) */ }
    .WasiP1 => { /* wasm32-wasip1 (core module) */ }
    .Freestanding => { /* wasm32-unknown-unknown */ }
    .None => { /* native OS */ }
}
```

Both `std.os.target()` and `std.os.wasm_env()` fold at compile time before LLVM emission, so unreachable branches — and any foreign imports inside them — are pruned cleanly.

Use `@target(...)` to scope platform-specific foreign declarations:

| Attribute | Matches |
| --- | --- |
| `@target(os = "wasip3")` | `wasm32-wasip3` only |
| `@target(os = "wasip2")` | `wasm32-wasip2` only |
| `@target(os = "wasip1")` | `wasm32-wasip1` only |
| `@target(os = "wasm-freestanding")` | `wasm32-unknown-unknown` only |
| `@target(os = "wasm")` | All `wasm32` targets |

## Standard Library (`std.sys`) & `pkg/http` Support

All portable `std.sys.*` services keep Blood's standard capability model (`needs { std.sys.Fs, ... }`) and `std.sys.Host` bundle — your application code does not need WASI-specific imports.

### WASI Preview 3 (`wasm32-wasip3`, WASI 0.3.0 & Component Model Async)

On `wasm32-wasip3`, Blood targets the Component Model Async callback ABI (`[async-lift]`, `[callback][async-lift]`, `[task-return]`, `[task-cancel]`, `[async-lower]`) with colourless BIR suspend analysis (`compiler/bir/suspends.blood`) and stackless continuation lowering (`compiler/bir/coro/`) — zero `async`/`await` syntax, zero Asyncify, and zero shadow stacks:

| Module / Service | Backing |
| --- | --- |
| `std.wasm.p3` intrinsics | `$root` (`waitable-set`, `subtask`, `context`, `backpressure`, `error-context`) and `[export]$root` (`task-cancel`) |
| `std.wasm.p3` handles & executor | Linear `WaitableSet`, `Subtask`, `ErrorContext`, `ByteStreamReader`/`Writer`, `FutureReader<T>`/`FutureWriter<T>`, and cooperative `TaskGroup` executor |
| `std.sys.Env` / `std.os.args` | `wasi:cli/environment@0.3.0` |
| `std.sys.Stdio.is_tty` | `wasi:cli/terminal-{stdin,stdout,stderr}@0.3.0` |
| `std.sys.Clock` & `std.sys.Poll` | `wasi:clocks/monotonic-clock@0.3.0` (`now`, `wait-for`) and `wasi:clocks/system-clock@0.3.0` (`now`) |
| `std.sys.Random` | `wasi:random/random@0.3.0` (`get-random-bytes`, `get-random-u64`) |
| CLI entry (`--emit exe`) | Automatically packaged as `wasi:cli/command@0.3.0` (`wasi:cli/run@0.3.0#run`) |

### WASI Preview 2 (`wasm32-wasip2`, WASI 0.2.6)

| Service / Package | Status | WASI 0.2.6 Interface Backing |
| --- | --- | --- |
| `std.sys.Stdio` | Supported | `wasi:cli/{stdin,stdout,stderr}@0.2.6`, `wasi:io/streams@0.2.6` (4096 B chunked `blocking-write-and-flush`), `wasi:cli/terminal-{stdin,stdout,stderr}@0.2.6` for `is_tty` |
| `std.sys.Env` / `std.os.args` | Supported | `wasi:cli/environment@0.2.6` (`get-arguments`, `get-environment`) |
| `std.sys.Fs` | Supported (preopened dirs) | `wasi:filesystem/{preopens,types}@0.2.6` |
| `std.sys.Clock` | Supported | `wasi:clocks/{monotonic-clock,wall-clock}@0.2.6`, `wasi:io/poll@0.2.6` |
| `std.sys.Random` | Supported | `wasi:random/random@0.2.6` |
| `std.sys.Poll` | Supported (timeouts) | `wasi:clocks/monotonic-clock@0.2.6` + `wasi:io/poll@0.2.6` |
| `std.sys.Net` | Supported (TCP & UDP) | `wasi:sockets/{instance-network,network,tcp-create-socket,tcp,udp-create-socket,udp}@0.2.6` |
| `std.sys.Dns` | Supported | `wasi:sockets/ip-name-lookup@0.2.6` |
| `http.Client.WasiP2` (`pkg/http`) | Supported (HTTP & HTTPS) | `wasi:http/{types,outgoing-handler}@0.2.6` (uses host runtime's HTTP/TLS stack) |
| `http.wasi_p2_serve_incoming` (`pkg/http`) | Supported (`wasi:http/proxy@0.2.6`) | `wasi:http/{types,incoming-handler}@0.2.6` |
| `std.sys.Process`, `Signals`, `Unix` | Unsupported (`ENOSYS`) | `exit(code)` calls `wasi:cli/exit@0.2.6#exit`; process spawning fails `ENOSYS` |

### WASI Preview 1 (`wasm32-wasip1`)

| Service | Status | WASI Preview 1 Backing & Notes |
| --- | --- | --- |
| `std.sys.Stdio` | Supported | `fd_read` (fd 0), `fd_write` (fd 1/2) with short-write loops, `fd_fdstat_get` for `is_tty` |
| `std.sys.Env` / `std.os.args` | Supported | `args_sizes_get`/`args_get`, `environ_sizes_get`/`environ_get`. `std.os.args()[0]` is the first user argument; `std.os.argv0_bytes()` returns `argv[0]`. `hostname()` fails `ENOSYS`. |
| `std.sys.Fs` | Supported (preopened dirs) | `path_open`, `fd_read`/`fd_write`/`fd_pread`/`fd_pwrite`, `fd_seek`, `fd_sync`/`fd_datasync`, `fd_filestat_set_size`, `path_filestat_get`/`fd_filestat_get`, `fd_readdir`, `path_create_directory`, `path_unlink_file`, `path_remove_directory`, `path_rename`, `path_symlink`, `path_readlink`, `path_link`, `path_filestat_set_times`/`fd_filestat_set_times`. `lock`, `exchange`, and `mmap_*` fail `ENOSYS`. |
| `std.sys.Clock` | Supported | `now()` (`CLOCKID_MONOTONIC`), `wall()` (`CLOCKID_REALTIME`), `sleep()` (`poll_oneoff` monotonic clock subscription). `zone_offset()` fails `ENOSYS`. |
| `std.sys.Random` | Supported | `random_get` |
| `std.sys.Poll` | Supported | `poll_oneoff` for descriptor read/write readiness and monotonic timeouts |
| `std.sys.Process` | Unsupported (`ENOSYS`) | `run_status`, `self_path`, and `kill` fail `ENOSYS`; `exit(code)` calls `proc_exit` |
| `std.sys.Signals`, `Tty`, `Net`, `Unix`, `Dns` | Unsupported (`ENOSYS`) | Return `IoError` (`ENOSYS`) cleanly without link errors or traps |

### Preopened Directories & Path Resolution

WASI grants filesystem access exclusively through **preopened directories** supplied by the host runtime (`wasi:filesystem/preopens@0.2.6` on Preview 2; `fd_prestat_get` on Preview 1).

- `std.sys.Fs` selects the **longest matching mount prefix** for each path (normalizing leading `./` and trailing `/`).
- Relative paths match a `.` preopen (or matching relative mount); absolute paths match `/` or an explicit absolute mount such as `/work`.
- Path traversal above a preopen root (such as `/work/../secret`) is rejected with `IoKind.Denied` (`EACCES`).

### Networking (`std.sys.Net` & `std.sys.Dns`) on WASI Preview 2

TCP, UDP, and DNS work through the standard `std.sys.Net` and `std.sys.Dns` services with no WASI-specific code. Remember to enable network and IP name-lookup capabilities in your WASI runtime when running the component:

```blood
namespace net_demo;

pub fn main() -> u8 needs { std.sys.Stdio, std.sys.Net, std.sys.Dns } {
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

### Outgoing HTTP/HTTPS Client on WASI Preview 2

On `wasm32-wasip2`, `pkg/http` provides `http.Client.WasiP2`, a pure-Blood `http.Client` layer backed by `wasi:http/outgoing-handler@0.2.6`. Both `http://` and `https://` work using the host runtime's HTTP and TLS stack — your package does not need `.Ffi` capability:

```blood
namespace fetch_demo;

pub fn main() -> u8 needs { std.sys.Stdio } {
    provide { http.Client = http.Client.WasiP2 } {
        try {
            let req = http.ClientRequest.get("https://example.com/")
            let resp = http.Client.send(req)?
            std.sys.Stdio.println("status=${resp.status} bytes=${resp.body.len()}")
            0u8
        } catch {
            e => {
                std.sys.Stdio.eprintln("http error: $e")
                1u8
            }
        }
    }
}
```

Enable outbound HTTP in your WASI runtime when running the resulting component.

### Incoming HTTP Proxy Server (`wasi:http/proxy@0.2.6`)

To build a serverless / proxy HTTP handler targeting `wasi:http/proxy@0.2.6`, export `wasi:http/incoming-handler@0.2.6#handle` with `@wasm_export` and delegate to `http.wasi_p2_serve_incoming`:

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

Compile with `--emit component`:

```sh
blood build api.handle_http --target wasm32-wasip2 --emit component -o api.wasm
```

When Blood detects a `wasi:http/incoming-handler@0.2.6#handle` export during `--emit component` linking on `wasm32-wasip2`, it automatically wraps the linked core module into a valid `wasi:http/proxy@0.2.6` Component Model binary ready to serve with any `wasi:http/proxy`-compatible HTTP runtime.

---

## Working with WIT & the Component Model

Blood's compiler includes a full WIT 0.2 frontend (`blood.wit`), binding generator (`blood.wit.generate_interface_bindings`, `blood.wit.generate_world_bindings`), and Component Model encoder (`blood.wasm.encode_component`), paired with safe Canonical ABI primitives in `std.wasm.cabi`.

### Supported WIT Features

`blood.wit` supports the full WIT 0.2 grammar and resolution semantics:

- **Packages & multi-file layouts:** `package ns:name@semver;`, multi-file package directories, and nested `deps/` sub-packages (resolved recursively via `resolve_wit_dir`).
- **Interfaces & worlds:** multiple worlds per package, world-level and interface-level `import` and `export` items, inline anonymous interfaces, and `include <world> with { a as b, ... }` (including resource method renaming).
- **Cross-interface references:** `use pkg:iface.{a, b as c};`, top-level `use`, and chained `use` across interfaces and packages.
- **Types:** all primitives (`bool`, `u8`..`u64`, `s8`..`s64`, `f32`, `f64`, `char`, `string`), `record`, `variant`, `enum`, `flags`, `tuple`, `option`, `result`, `list<T>`, fixed-size `list<T, N>`, `own<R>`, `borrow<R>`, and `%escaped` identifiers.
- **Resources:** constructors (including fallible constructors), instance methods, and static methods.

### How WIT Maps to Blood

Blood maps Component Model concepts directly onto its type, effect, and linear ownership systems with zero `std.Unsafe`:

| WIT construct | Blood mapping | Notes |
| --- | --- | --- |
| `record` | `pub struct` | Kebab-case field names become `snake_case` |
| `variant` | `pub enum` | Payload cases become struct-like or tuple variants |
| `enum` | `@derive(std.Eq, Copy) pub enum` | Unit variants in PascalCase |
| `flags` | `@derive(std.Eq, Copy) pub struct` | Bitmask constants (`SCREAMING_SNAKE_CASE`) & bitwise helpers |
| `resource` | `pub linear struct` | Owned handle; `.close(move self)` calls `[resource-drop]` so handles can never leak |
| `option<T>` | `Option<T>` | Standard Blood `Option` |
| `result<T, E>` | `Result<T, E>` (or `fails { E }`) | Idiomatic error propagation |
| `list<T>` / `string` | `Vec<T>` / `[T]` / `str` | UTF-8 validated on lift via `std.wasm.cabi` |
| Imported `interface` | Per-interface `extern service` + idiomatic `service` & `Live` layer | 1:1 per WIT interface; testable with mock layers in `provide` |
| Exported `func` | `@wasm_export("pkg:iface@ver#func")` | Validated UTF-8 Component Model export name |

### Writing WIT Imports (Two-Layer Architecture)

Every WIT interface imported by a Blood component follows a clean two-layer pattern (the same pattern used inside `std/sys/pal/wasi/p2/` and generated by `blood.wit.generate_interface_bindings`):

1. **Raw per-interface `extern service`** annotated with `@target(os = "wasip2")` and `@wasm_import("<interface>", "<func>")`.
2. **`linear struct` resource wrappers** (for any WIT `resource`) plus an idiomatic Blood `service` / `Live` layer so callers use `needs { MyService }` and can swap in fake layers in tests.

Suppose you have a WIT interface with a resource:

```wit
package demo:kv@0.1.0;

interface store {
    resource bucket {
        open: static func(name: string) -> result<bucket, string>;
        get: func(key: string) -> option<list<u8>>;
    }
}

world app {
    import store;
}
```

Its Blood import bindings wrap the raw handle in a `linear struct` so Blood's linear type checker statically guarantees `[resource-drop]bucket` runs on every control-flow path:

```blood
namespace demo.kv;

@target(os = "wasip2")
priv shareable extern service RawStore {
    @wasm_import("demo:kv/store@0.1.0", "[static]bucket.open")
    fn bucket_open(name_ptr: u32, name_len: u32, retptr: u32);
    @wasm_import("demo:kv/store@0.1.0", "[method]bucket.get")
    fn bucket_get(handle: u32, key_ptr: u32, key_len: u32, retptr: u32);
    @wasm_import("demo:kv/store@0.1.0", "[resource-drop]bucket")
    fn drop_bucket(handle: u32);
}

/// Owned handle to a `demo:kv/store@0.1.0` `bucket` resource.
/// Must be consumed with `.close()` (typically via `defer bucket.close()`).
pub linear struct Bucket {
    priv handle: u32,
}

pub fn Bucket.close(move b: Bucket) {
    let Bucket { handle } = move b
    if std.os.wasm_env() is .WasiP2 {
        provide { RawStore } { RawStore.drop_bucket(handle) }
    }
}

pub fn Bucket.open(name: str) -> Result<Bucket, str> {
    let nblk = std.wasm.cabi.lower_str(name)
    defer nblk.free()
    let ret = std.wasm.cabi.Block.alloc_zeroed(12u64, 4u64)
    defer ret.free()
    provide { RawStore } {
        RawStore.bucket_open(nblk.ptr32(), name.len().to_u32(), ret.ptr32())
    }
    let disc = (try ret.slice().read_u8(0u64)).ok() ?? 1u8
    if disc == 0u8 {
        let h = (try ret.slice().read_u32_le(4u64)).ok() ?? 0u32
        Result.Ok(Bucket { handle: h })
    } else {
        let ep = (try ret.slice().read_u32_le(4u64)).ok() ?? 0u32
        let el = (try ret.slice().read_u32_le(8u64)).ok() ?? 0u32
        let msg = (try std.wasm.cabi.lift_str(ep, el)).ok() ?? "open failed"
        std.wasm.cabi.free_raw32(ep, el)
        Result.Err(msg)
    }
}

pub fn Bucket.get(b: Bucket, key: str) -> Option<Vec<u8>> {
    let kblk = std.wasm.cabi.lower_str(key)
    defer kblk.free()
    let ret = std.wasm.cabi.Block.alloc_zeroed(12u64, 4u64)
    defer ret.free()
    provide { RawStore } {
        RawStore.bucket_get(b.handle, kblk.ptr32(), key.len().to_u32(), ret.ptr32())
    }
    let has = (try ret.slice().read_u8(0u64)).ok() ?? 0u8
    if has == 0u8 { return Option.None }
    let ptr = (try ret.slice().read_u32_le(4u64)).ok() ?? 0u32
    let len = (try ret.slice().read_u32_le(8u64)).ok() ?? 0u32
    let bytes = std.wasm.cabi.lift_bytes(ptr, len)
    std.wasm.cabi.free_raw32(ptr, len)
    Option.Some(bytes)
}
```

### Writing WIT Exports (`@wasm_export`)

To export WIT interface functions or world-level functions, annotate Blood functions with `@wasm_export("<exact-wit-export-name>")`. Unlike `@export("c_name")`, `@wasm_export` accepts any valid Component Model UTF-8 name (including `:`, `/`, `@`, `#`, `[`, `]`, and `cabi_post_*` post-return cleanup hooks) and is automatically scoped to WebAssembly targets (`@target(os = "wasm")`).

#### Scalar export example

Given this WIT world:

```wit
package demo:calc@0.1.0;

interface ops {
    add: func(a: s32, b: s32) -> s32;
}

world calculator {
    export ops;
}
```

Implement the export in Blood:

```blood
namespace calc;

@wasm_export("demo:calc/ops@0.1.0#add")
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

Build the core module with `--emit component`:

```sh
blood build calc.add --target wasm32-wasip2 --emit component -o calc_core.wasm
```

The emitted `calc_core.wasm` exports linear `memory`, `cabi_realloc`, and `"demo:calc/ops@0.1.0#add"`.

#### String / compound export example (with `cabi_post_*`)

When an exported function returns a `string`, `list<T>`, or compound value larger than a single scalar, the Canonical ABI returns a pointer (`u32`) to a linear-memory return area and calls `cabi_post_<export-name>(retptr)` once the host has copied the result:

```blood
namespace greeter;

@wasm_export("demo:greet/api@0.1.0#hello")
pub fn hello(name_ptr: u32, name_len: u32) -> u32 {
    let name = (try std.wasm.cabi.lift_str(name_ptr, name_len)).ok() ?? ""
    std.wasm.cabi.free_raw32(name_ptr, name_len)
    let msg = "Hello, ${name}!"
    let sblk = std.wasm.cabi.lower_str(msg)
    let (sptr, _) = sblk.into_raw32()
    let ret = std.wasm.cabi.Block.alloc_zeroed(8u64, 4u64)
    let _ = (try ret.slice().write_u32_le(0u64, sptr)).ok()
    let _ = (try ret.slice().write_u32_le(4u64, msg.len().to_u32())).ok()
    let (rptr, _) = ret.into_raw32()
    rptr
}

@wasm_export("cabi_post_demo:greet/api@0.1.0#hello")
pub fn post_hello(retptr: u32) {
    let sl = std.wasm.cabi.Slice.from_raw32(retptr, 8u32)
    let sptr = (try sl.read_u32_le(0u64)).ok() ?? 0u32
    let slen = (try sl.read_u32_le(4u64)).ok() ?? 0u32
    std.wasm.cabi.free_raw32(sptr, slen)
    std.wasm.cabi.free_raw32(retptr, 8u32)
}
```

### Packaging a Custom WIT World into a Component Binary

For `wasi:cli/command@0.2.6` (`--emit exe`) and `wasi:http/proxy@0.2.6` (`--emit component` with `wasi:http/incoming-handler@0.2.6#handle`), `blood build` automatically encodes the final Component Model binary for you.

For any custom WIT world (such as `demo:calc/calculator` or a multi-file world directory with `deps/`), wrap the `--emit component` core module using `blood.wit` and `blood.wasm`:

```blood
let wit_res = blood.wit.resolve_wit_dir("wit")?
let Option.Some(world_id) = wit_res.find_world("demo:calc/calculator@0.1.0") else {
    fail MyErr {}
}
let core_bytes = std.sys.Fs.read("calc_core.wasm")?
let component_bytes = blood.wasm.encode_component(core_bytes.view_of(), wit_res, world_id)?
std.sys.Fs.write("calc.wasm", component_bytes)?
```

You can also generate Blood source bindings directly from any resolved WIT world or interface:

```blood
let bindings_src = blood.wit.generate_world_bindings(wit_res, world_id, "my_app.wit_gen")
```

### Safe Canonical ABI Primitives (`std.wasm.cabi`)

`std.wasm.cabi` provides bounds-checked, zero-`std.Unsafe` helpers for lifting and lowering Canonical ABI v2 values:

- `std.wasm.cabi.Block` — `linear struct` owning a linear-memory allocation (`alloc_zeroed(size, align)`, `ptr32()`, `slice()`, `free(move self)`, `into_raw32(move self)`).
- `std.wasm.cabi.Slice` — bounds-checked view over linear memory (`read_u8`, `read_u16_le`, `read_u32_le`, `read_u64_le`, `write_u8`, `write_u16_le`, `write_u32_le`, `write_u64_le`, `from_raw32`).
- `std.wasm.cabi.lower_str(s)` / `lift_str(ptr, len)` — UTF-8 lowering and validated lifting.
- `std.wasm.cabi.lower_bytes(bs)` / `lift_bytes(ptr, len)` — byte-list lowering and lifting.
- `std.wasm.cabi.validate_char(cp)` — Unicode scalar value validation.
- `std.wasm.cabi.free_raw32(ptr, len)` — frees host-allocated return buffers after lifting.

Because `std` owns `std.wasm.cabi`, user packages and libraries can host WIT bindings without enabling `.Ffi` or `std.Unsafe`.

---

## Runtime Behavior

- **Zero Preview 1 adapter on `wasm32-wasip2`:** `wasm32-wasip2` links a pure core module with zero `wasi_snapshot_preview1` imports, exports `memory` and a native `cabi_realloc` backed by Blood's 32-bit allocator, and emits a standalone Component Model binary (`\0asm\x0d\x00\x01\x00`).
- **Minimal imports:** `wasm-ld --gc-sections` strips unused WASI imports automatically. Only the interfaces your program actually reaches are imported by the emitted component or module.
- **Exit codes:** On `wasm32-wasip2`, `wasi:cli/run@0.2.6#run` invokes `main()` and returns `Ok(())` for `0u8` or `Err(())` for non-zero; explicit `std.sys.Process.exit(code)` calls `wasi:cli/exit@0.2.6#exit`. On `wasm32-wasip1`, returning `0u8` returns cleanly from `_start` and non-zero calls `wasi_snapshot_preview1::proc_exit(code)`.
- **Trap diagnostics:** Runtime traps (`assert`, bounds checks, integer overflow, etc.) write `blood trap: <kind> in <fn>` directly to stderr and terminate cleanly, even if the program never imports `std.sys.Stdio`.
- **Single-threaded execution:** `wasm32-wasip1` and `wasm32-wasip2` run on one thread (`Tasks.width() == 1`; `PoolTasks` runs inline).
- **SIMD128:** Enabled by default (`std.simd.*` compiles to WebAssembly SIMD128 instructions). Pass `BLOOD_CPU=-mno-simd128` to disable it.

---

## Custom Host Imports (`@wasm_import`) and Core Exports (`@export`)

To import custom host functions from any WebAssembly module or WIT interface name, annotate `extern service` operations with `@wasm_import("module", "name")`:

```blood
namespace my_plugin;

@target(os = "wasip1")
priv shareable extern service HostMath {
    @wasm_import("host", "add")
    fn add(a: i32, b: i32) -> i32;
}

@export("compute")
pub fn compute(x: i32) -> i32 {
    if std.os.wasm_env() is .WasiP1 {
        provide { HostMath } { HostMath.add(x, 10i32) }
    } else {
        x + 10i32
    }
}
```

Declare both the `"module#name"` import and exported symbol names in `package.blood` (and pass `--allow-undefined` when building a `cdylib` whose host imports are satisfied at instantiation time):

```blood
Package {
    name: "my_plugin",
    version: "0.1.0",
    ffi: .Some { value: Ffi {
        symbols: ["host#add", "compute"],
        common: Link { ld_flags: ["--allow-undefined"] },
    } },
}
```

### `@wasm_import` Rules & ABI

- Both module and import names must be non-empty strings with no ASCII control characters.
- `@wasm_import` cannot be combined with `= "c_sym"`, `@indirect`, `@objc*`, `@c_symbol`, varargs (`...`), `fails { std.os.Errno }`, or callback parameters.
- Slices (`[T]` / `mut [T]`) cross the ABI as `(ptr: i32, len: i32)`. Prefix with `@ptr` to pass a single `ptr: i32`.
- Scalar `mut` parameters pass a non-null `ptr: i32` out-parameter without `std.Unsafe`.
- Two different modules importing the same function name never collide in LLVM IR or `wasm-ld`.
- `@export("name")` emits `"wasm-export-name"="name"` and pins the symbol with `@llvm.used`. Building with `--emit cdylib` also exports linear memory (`--export-memory`) and makes `blood_alloc`/`blood_free`/`__blood_last_trap_ptr` available to the host.

See also: [`targets.md`](targets.md) and [`guide/ffi.md`](guide/ffi.md).

# WebAssembly & WASI Preview 1 (`wasm32-wasip1`)

Blood compiles directly to WebAssembly with **zero `wasi-libc` or C sysroot dependency**. The compiler ships a self-contained 32-bit linear-memory allocator over `memory.size`/`memory.grow`, and `std` implements WASI Preview 1 (`wasi_snapshot_preview1`) directly in Blood.

## Prerequisites

You need a `clang` built with the `wasm32` backend and `wasm-ld` (`lld`). No WASI C sysroot is required.

- **Linux:** `sudo apt install clang lld` (Debian/Ubuntu) or `sudo dnf install clang lld` (Fedora)
- **macOS:** `brew install llvm lld` (then set `BLOOD_CC` / `BLOOD_WASM_LD` if not on `PATH`)
- **Windows:** `winget install LLVM.LLVM` or `scoop install llvm`

Override tool paths with `BLOOD_CC` and `BLOOD_WASM_LD` when needed.

## Building & Running

Target aliases `wasm32-wasip1`, `wasm32-wasi`, `wasi`, and `wasip1` all select WASI Preview 1:

```sh
# Build a WASI Preview 1 executable (.wasm)
blood build app.main --target wasm32-wasip1 -o app.wasm

# Build a library module (.wasm) exporting @export functions and linear memory
blood build app.compute --target wasm32-wasip1 --emit cdylib -o lib.wasm

# Inspect LLVM IR without needing wasm-ld
blood build app.main --target wasm32-wasip1 --emit ir -o ir-out/
```

Run the resulting `.wasm` module with any WASI Preview 1 runtime (passing preopened directories, environment variables, and guest arguments using your runtime's flags).

For convenience, `blood run --target wasm32-wasip1` also builds and executes a workspace entry or standalone `.blood` script directly if a compatible runner is installed (override the path with `BLOOD_WASMTIME`):

```sh
blood run --target wasm32-wasip1 script.blood -- arg1 "arg 2"
```

## Target & Environment Detection

Blood keeps `std.os.target()` as a 4-way OS enum (`Linux`, `MacOs`, `Windows`, `Wasm`) and exposes the WebAssembly runtime environment separately via `std.os.wasm_env()`:

```blood
match std.os.wasm_env() {
    .WasiP1 => { /* wasm32-wasip1 */ }
    .Freestanding => { /* wasm32-unknown-unknown */ }
    .None => { /* native OS */ }
}
```

Both `std.os.target()` and `std.os.wasm_env()` are folded at compile time before LLVM emission, so unreachable branches — and any foreign imports inside them — are pruned cleanly.

Use `@target(...)` to scope platform-specific foreign declarations:

| Attribute | Matches |
| --- | --- |
| `@target(os = "wasip1")` | `wasm32-wasip1` only |
| `@target(os = "wasm-freestanding")` | `wasm32-unknown-unknown` only |
| `@target(os = "wasm")` | All `wasm32` targets |

## Standard Library (`std.sys`) Support

All portable `std.sys.*` services keep Blood's standard capability model (`needs { std.sys.Fs, ... }`) and `std.sys.Host` bundle — your application code does not need WASI-specific imports.

| Service | Status on `wasm32-wasip1` | WASI Preview 1 Backing & Notes |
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

WASI Preview 1 grants filesystem access exclusively through **preopened directories** supplied by the host runtime (`fd = 3, 4, ...`).

- `std.sys.Fs` probes preopened directories via `fd_prestat_get` / `fd_prestat_dir_name` and selects the **longest matching mount prefix** for each path (normalizing leading `./` and trailing `/`).
- Relative paths match a `.` preopen (or matching relative mount); absolute paths match `/` or an explicit absolute mount such as `/sandbox`.
- Path traversal above a preopen root (such as `/sandbox/../secret`) is rejected with `IoKind.Denied` (`EACCES`).
- `path_open` intersects requested rights with the preopen's `rights_inheriting` from `fd_fdstat_get`, so read-only opens succeed inside read-only preopened directories.

## Runtime Behavior

- **Minimal imports:** `wasm-ld --gc-sections` strips unused WASI imports automatically. A minimal `pub fn main() -> u8 { 0u8 }` imports only `wasi_snapshot_preview1::proc_exit`.
- **Exit codes:** `_start` invokes `main()`. Returning `0u8` returns cleanly from `_start`; any non-zero exit code calls `wasi_snapshot_preview1::proc_exit(code)`.
- **Trap diagnostics:** Runtime traps (`assert`, bounds checks, integer overflow, etc.) write `blood trap: <kind> in <fn>` directly to stderr (fd 2) via `wasi_snapshot_preview1::fd_write` and exit with status `101`, even if the program never uses `std.sys.Stdio`.
- **Single-threaded execution:** `wasm32-wasip1` runs on one thread (`Tasks.width() == 1`; `PoolTasks` runs inline).
- **SIMD128:** Enabled by default (`std.simd.*` compiles to WebAssembly SIMD128 instructions). Pass `BLOOD_CPU=-mno-simd128` to disable it.

## Custom Host Imports (`@wasm_import`) and Exports (`@export`)

To import custom host functions from any WebAssembly module name (in addition to `wasi_snapshot_preview1`), annotate `extern service` operations with `@wasm_import("module", "name")`:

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

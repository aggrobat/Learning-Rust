# Rust + Vim Setup Summary

## Installed (autonomous)

- **Rust 1.95.0 toolchain** (rustc, cargo, rustfmt, clippy) via rustup → `~/.cargo/`
- **rust-analyzer 1.95.0** (LSP server)
- **cargo-watch 8.5.3** (auto-rebuild on save)
- **Vim plugins** in `~/.vim/pack/rust/start/`:
  - `yegappan/lsp` — Vim9-native LSP client
  - `rust-lang/rust.vim` — official filetype/syntax/format integration
- **LSP config + Rust keybindings** appended to `~/.vimrc`
- **Hello-world crate** at `~/Repos/Learning-Rust/hello/` — compiles and runs

## One thing left — needs sudo

```sh
sudo apt install pkg-config
```

Only required when you start using crates that link against system C libraries
(e.g. `openssl`, `sqlite`). Safe to defer until a `cargo build` first complains.

## New Vim keys (in `.rs` files)

| Key         | Action            |
|-------------|-------------------|
| `gd`        | Goto definition   |
| `gD`        | Goto declaration  |
| `gr`        | Show references   |
| `K`         | Hover docs        |
| `,rn`       | Rename symbol     |
| `,ca`       | Code actions      |
| `[d` / `]d` | Prev / next diagnostic |
| `:RustFmt`  | Format (also auto on save) |

## To try it now

1. Open a new terminal (so `~/.cargo/env` is sourced) — or run `. ~/.cargo/env`
   in the current one.
2. `cd ~/Repos/Learning-Rust/hello && vim src/main.rs`
3. Wait ~1 s for rust-analyzer to start, then try `K` on `println!` and start
   typing to see completions.

## Handy workflow tip

In a second terminal:

```sh
cargo watch -x check -x test
```

Gives instant feedback on every save.

## Recommended first reading

**The Rust Book** — <https://doc.rust-lang.org/book/>
(also available offline via `rustup doc --book`).

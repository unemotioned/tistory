# Cargo

How to use cargo with rust project.

## Table of contents

- [Install toolchain](#install-toolchain)
- [Create project](#create-project)
- [Run](#run)
- [Build](#build)
- [Install binary](#install-binary)
- [Uninstall](#uninstall)
- [Clean build artifacts](#clean-build-artifacts)
- [Check compilation](#check-compilation)
- [Test](#test)
- [Format](#format)
- [Dependencies](#dependencies)
  - [Add dependency](#add-dependency)
  - [Remove dependency](#remove-dependency)
  - [Outdated dependency](#outdated-dependency)
  - [Update dependency](#update-dependency)
- [Update toolchain](#update-toolchain)

---

## Install toolchain

Download from [rust-lang.org/install-rust](https://rust-lang.org/tools/install/)
if using Windows.

Check installation:

```sh
rustc --version
cargo --version
```

---

## Create project

```sh
cargo new <project-name>

# inside an existing directory
cargo init
```

---

## Run

Compile and run.

```sh
cargo run
```

---

## Build

```sh
cargo build

# run the executable (.exe on Windows)
./target/debug/<project-name>

# more optimized
cargo build --release

./target/release/<project-name>
```

Checkout
[GitHub – unemotioned/guessing-game.rs](https://github.com/unemotioned/guessing-game.rs#guessing-game)
for `Compile vs Build`.

---

## Install binary

Inside `Cargo.toml`:

```toml
[[bin]]
name = "foo"
path = "src/main.rs"
```

After building it.

```sh
# add binary to `~/.cargo/bin`
cargo install --path .
```

Now you can run the project with `foo` command from terminal. If `~/.cargo/bin`
path is added to environment variable.

---

## Uninstall

Remove binary from `~/.cargo/bin`:

```sh
cargo uninstall foo
```

> [!NOTE]
> Does not remove binary installed with `cargo install --path .`

---

## Clean build artifacts

Remove `target` directory and build artifacts.

```sh
cargo clean
```

---

## Check compilation

Check the project compiles without error, faster than `cargo build`.

```sh
cargo check
```

---

## Test

Run all tests.

```sh
cargo test
```

---

## Format

Format using `rustfmt`.

```sh
cargo fmt

# check without editing file
cargo fmt --check
```

---

## Dependencies

### Add dependency

```sh
cargo add <dependency-name>
```

### Remove dependency

```sh
cargo remove <dependency-name>
```

### Outdated dependency

```sh
# install the tool
cargo install cargo-outdated

# use cargo-outdated
cargo outdated
```

### Update dependency

```sh
# update outdated dependencies
cargo update

# specific dependency
cargo update -p <dependency-name>
```

---

## Update toolchain

Cargo/Rust toolchain itself.

```sh
rustup update
```

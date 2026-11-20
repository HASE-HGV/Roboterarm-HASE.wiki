# Getting started

## Prerequisites

- Rust stable and Cargo ([rustup.rs](https://rustup.rs/))
- Git

## Build and test without robot hardware

From the repository root:

```sh
cd rustctl
cargo build --locked
cargo test --locked
```

The default build is intended for development without GPIO hardware. CI also compiles the hardware feature, but does not control connected motors.

## Raspberry Pi

Only build and run on a Pi after verifying the wiring and power supply:

```sh
cd rustctl
cargo build --release --features hardware
sudo ./target/release/rustctl --shell
```

Read [Hardware & safety](Hardware-and-Safety-English) first. Keep the arm's movement area clear and ensure you can cut motor power before testing.

See the [README installation guide](https://github.com/HASE-HGV/Roboterarm-HASE#7-installation--usage) for more detail. Use the sidebar to switch to [German](Getting-Started).
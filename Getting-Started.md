# Getting started

## Voraussetzungen

- Rust stable mit Cargo (siehe [rustup.rs](https://rustup.rs/))
- Git zum Klonen des Repositorys

## Bauen und testen (ohne Roboterhardware)

Im Repository-Verzeichnis:

```sh
cd rustctl
cargo build --locked
cargo test --locked
```

Der normale Build ist für Entwicklung und Tests ohne GPIO-Hardware gedacht. Die CI führt zusätzlich einen Build mit dem hardware-Feature aus, schaltet aber keine angeschlossenen Motoren.

## Raspberry Pi

Nur auf dem Raspberry Pi mit geprüfter Verdrahtung und geeigneter Stromversorgung bauen:

```sh
cd rustctl
cargo build --release --features hardware
sudo ./target/release/rustctl --shell
```

Vor dem Start zuerst [Hardware & Sicherheit](Hardware-and-Safety) lesen. Nie einen neuen Befehl mit Arm oder Motoren testen, solange Bewegungsbereich und Not-Aus nicht sicher kontrolliert sind.

## Weiterführend

- [README: Installation & Usage](https://github.com/HASE-HGV/Roboterarm-HASE#7-installation--usage)
- [Software & API](Software-and-API)
- [Home](Home)
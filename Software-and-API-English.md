# Software & API

## Components

- rustctl is the main Rust program for the CLI/shell, motion planning, and optional HTTP mode.
- Inverse kinematics converts Cartesian targets into joint angles; motion control converts angles into motor steps.
- The default build supports development without GPIO. The hardware feature enables the Raspberry Pi GPIO path.
- Site mode serves the web interface.

See the README for [software architecture](https://github.com/HASE-HGV/Roboterarm-HASE#4-software-architecture), [inverse kinematics](https://github.com/HASE-HGV/Roboterarm-HASE#5-inverse-kinematics), and the detailed [API guide](https://github.com/HASE-HGV/Roboterarm-HASE#74-api-implementation-guide).

## HTTP endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | /status | Read capabilities and status |
| POST | /args | Cartesian target via inverse kinematics |
| POST | /raw | Supply joint angles directly |
| POST | /api | Select an operation with the command field |
| POST | /quit | Stop the HTTP server |

The server is not an authentication boundary. Keep it on a trusted, isolated network and never expose it directly to the Internet. Callers of /raw must apply their own appropriate movement checks.

## Tests and automation

GitHub Actions builds and tests rustctl, compiles the hardware feature, and runs CodeQL analysis. A passing CI run does not prove physical GPIO or motor operation.

Switch language using the sidebar: [Deutsch](Software-and-API).
# Roboterarm HASE Wiki

Welcome to the companion wiki for the [Roboterarm-HASE repository](https://github.com/HASE-HGV/Roboterarm-HASE). The [README](https://github.com/HASE-HGV/Roboterarm-HASE/blob/main/README.md) remains the detailed technical reference; this wiki provides focused guides.

## Quick links

- [Getting started](Getting-Started-English) — build and test locally
- [Hardware & safety](Hardware-and-Safety-English) — GPIO build and practical limits
- [Software & API](Software-and-API-English) — architecture and HTTP endpoints
- [GitHub Actions](https://github.com/HASE-HGV/Roboterarm-HASE/actions) — CI and security runs
- [Project board](https://github.com/orgs/HASE-HGV/projects/3/views/2) — planning and task status

The arm has three active axes. rustctl can be built and tested on a development computer without GPIO; Raspberry Pi GPIO support is enabled explicitly with the hardware feature.

Use the sidebar's **DE / EN** links to switch languages. The README is the versioned source of truth; the wiki provides concise how-tos. CI compilation does not constitute a physical robot test.
# Inception

Dockerized multi-service infrastructure lab

**Author:** Achaq Mohammed Amine ([@ACH4Q](https://github.com/ACH4Q))  
**Context:** 1337 / ALX / personal lab work

## Overview

1337/42 system administration project: build a small production-like stack with **custom Docker images**, a hardened **Nginx** reverse proxy (TLS 1.2/1.3), and isolated services (MariaDB, WordPress, Redis, vsftpd, and more depending on the subject).

## Highlights

- Multi-container Compose environment with clear service boundaries
- Custom Alpine/Debian images instead of opaque prebuilt stacks
- Nginx as the single TLS edge / reverse proxy
- Makefile-driven build & lifecycle

## Repository layout

- `Makefile`
- `README.md`
- `srcs`

## Build / run

`make` (see `Makefile` / subject PDF for targets)

## Notes

- Prefer the subject PDF or local `Makefile` when instructions differ by folder.
- Early commits may be student-era — this README is the current entry point.

## License

Educational / portfolio use unless a `LICENSE` file is present.

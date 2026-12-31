# NOTICE

`netflow_ipfix` (`Blood-Libs/netflow-ipfix`) is an independent, clean-room pure Blood
implementation of binary parsers, stateful template caches, zero-allocation iterators,
and encoders for Cisco NetFlow v5, NetFlow v7, NetFlow v9 (RFC 3954), and IPFIX (RFC 7011).

## Upstream Reference Studied

- **Project:** `netflow_parser` (`mikemiles-dev/netflow_parser`)
- **Repository:** <https://github.com/mikemiles-dev/netflow_parser>
- **Clone HEAD SHA studied:** `b1a5584c1f85143dfd98633ad1a4a12111432b9d` (2026-12-17)
- **Published crates.io release tag studied:** `v1.0.6` (`798b3d8b5acafc9257a2ec983824627c81e13f62`, 2026-07-23)
- **Original Author / Copyright:** Copyright (c) 2017-2026 Michael Mileusnich
- **Original License:** Dual-licensed under `MIT OR Apache-2.0`

## Protocol Specifications

- Cisco NetFlow Version 5 & Version 7 Export Datagram Format
- **RFC 3954** — *Cisco Systems NetFlow Services Export Version 9* (B. Claise, October 2004)
- **RFC 7011** — *Specification of the IP Flow Information Export (IPFIX) Protocol for the Exchange of Flow Information* (B. Claise, B. Trammell, P. Aitken, September 2013)
- IANA IPFIX Information Elements Registry

This repository contains no code copied verbatim from `mikemiles-dev/netflow_parser`; all Blood
source files are original implementations written to conform with the wire specifications and
are licensed under the MIT License (see `LICENSE`).

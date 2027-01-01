# netflow_ipfix

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/netflow-ipfix/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/netflow-ipfix/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/netflow-ipfix@v0.1.0 --name netflow_ipfix`
> **Docs & Benchmarks:** [blood-libs.github.io/netflow-ipfix/](https://blood-libs.github.io/netflow-ipfix/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.084 ms | 0.402 ms | **Blood 4.77× faster** |
| WASM32 `Oz` gz | 13.1 KiB | 55.0 KiB | -76% |
| Native ELF / RSS | 189.7 KiB / 1900 KiB | 464.9 KiB / 2276 KiB | -59% ELF |
| LLVM Tests | 31/31 passed (1.22s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) binary parser, stateful template cache, zero-allocation streaming iterator, and encoder for **Cisco NetFlow v5**, **NetFlow v7**, **NetFlow v9 (RFC 3954)**, and **IPFIX (RFC 7011)**.

- **Pure & sandboxed:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only).
- **Portable:** compiles cleanly across native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation hot paths:** `V5FlowIter`, `V7FlowIter`, `V9FlowSetIter`, `IpfixSetIter`, and `FieldValueView` are `@derive(Copy)` over `[u8]` with `@budget(max_heap_allocs: 0)` proven in tests.
- **Anti-DoS by default:** `V9TemplateCache` (keyed by `(source_id, template_id)`) and `IpfixTemplateCache` (keyed by `(observation_domain_id, template_id)`) use HashDoS-resistant `std.SecureMap` with O(1) bounded eviction, 1-slot hot lookup caching, and configurable `ParserLimits`.

## Installation

Add `netflow_ipfix` to your `package.blood` dependencies:

```blood
Package {
    name: "my_collector"
    src: "."
    deps: [
        Dep {
            name: "netflow_ipfix"
            git: "https://github.com/Blood-Libs/netflow-ipfix"
            tag: "v0.1.0"
            caps: []
        }
    ]
}
```

## Quick Start

### Unified stateful parsing (v5 / v7 / v9 / IPFIX)

```blood
namespace example

pub fn inspect_stream(packets: [Vec<u8>]) -> u64 fails { netflow_ipfix.NetflowError } {
    let parser: netflow_ipfix.NetflowParser = netflow_ipfix.NetflowParser.new()
    let total_flows: u64 = 0u64
    let i: u64 = 0u64
    while i < packets.len() {
        match parser.parse_bytes(packets[i].view_of())? {
            .V5(pkt) => total_flows += pkt.flows.len(),
            .V7(pkt) => total_flows += pkt.flows.len(),
            .V9(pkt) => {
                let s: u64 = 0u64
                while s < pkt.flowsets.len() {
                    if pkt.flowsets[s] is .Data { records, .. } {
                        total_flows += records.len()
                    }
                    s += 1u64
                }
            },
            .Ipfix(pkt) => {
                let s: u64 = 0u64
                while s < pkt.sets.len() {
                    if pkt.sets[s] is .Data { records, .. } {
                        total_flows += records.len()
                    }
                    s += 1u64
                }
            },
        }
        i += 1u64
    }
    total_flows
}
```

### Zero-allocation NetFlow v5 / v7 iteration

```blood
namespace example

pub fn sum_v5_octets(packet: [u8]) -> u64 fails { netflow_ipfix.NetflowError } {
    let it: netflow_ipfix.V5FlowIter = netflow_ipfix.V5FlowIter.new(packet)?
    let octets: u64 = 0u64
    while true {
        let .Some(flow) = it.next() else { break }
        octets += flow.d_octets.to_u64()
    }
    octets
}
```

## Protocol & Feature Coverage

| Feature | Status | Notes |
|---|---|---|
| NetFlow v5 (24B header + 48B flows) | Full | `V5FlowIter` (`@budget(max_heap_allocs: 0)`), `parse_v5`, `encode_v5`, sampling mode/rate helpers |
| NetFlow v7 (24B header + 52B flows) | Full | `V7FlowIter` (`@budget(max_heap_allocs: 0)`), `parse_v7`, `encode_v7` (`flags_1`, `flags_2`, `router_sc`) |
| NetFlow v9 (RFC 3954) | Full | Template (`id=0`), Options Template (`id=1`), Data / Options Data (`id>=256`), 32-bit padding alignment, `NoTemplate`, `Reserved` |
| `V9TemplateCache` | Full | Keyed by `(source_id, template_id)`, `std.SecureMap`, O(1) bounded anti-DoS eviction, 1-slot hot cache, disjoint Data/Options slots |
| IPFIX (RFC 7011) | Full | 16B header, Template Set (`id=2`), Options Template Set (`id=3`), Data / Options Data (`id>=256`), padding alignment |
| IPFIX Enterprise IEs (`0x8000`) | Full | 32-bit Private Enterprise Number decode & round-trip encode |
| IPFIX Variable-Length IEs (`0xFFFF`) | Full | RFC 7011 Section 7 1-byte (`<255`) and 3-byte (`0xFF` + `u16_be`) length prefixes, decode & round-trip encode |
| IPFIX Template Withdrawal (RFC 7011 §8.1) | Full | Single template withdrawal and domain-scoped all-template withdrawal (`id=2`/`3`, `field_count=0`) |
| Typed Information Elements & `FieldValue` | Full | 85+ IANA/Cisco IEs + `Enterprise` + `Unknown`; `U8`/`U16`/`U32`/`U64`/`Ipv4`/`Ipv6`/`Mac`/`Bytes` + zero-copy `FieldValueView` |
| Unified `NetflowParser` | Full | Auto-detects v5/v7/v9/IPFIX (`parse_bytes`, `parse_all`), stateful caches, streaming ingest helpers |
| Encoders (v5, v7, v9, IPFIX) | Full | Lossless round-trip wire encoding with optional 32-bit padding |

## Known Limitations

- Template TTL expiration (wall-clock based) and out-of-order pending-flow buffering are intentionally omitted from the pure `caps: []` core to preserve deterministic freestanding `wasm32-unknown-unknown` execution; callers may manage expiration or call `clear_caches()` explicitly.
- Vendor-specific Enterprise IE payload schemas default to `.Bytes(raw)`; callers inspect `enterprise_number` and `field_id` to apply vendor-specific decoding.
- IPFIX structured data types (RFC 6313 `basicList` / `subTemplateList` / `subTemplateMultiList`) are exposed as raw `.Bytes`.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `netflow_parser` 1.0.6 using identical fixtures, identical FNV-1a 64-bit output checksums (`10211950754393877786`), ABBA interleaving, and `5×` liveness gates. Full harness and all 140 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 138-netflow-ipfix Benchmark Workload (NetFlow v5, NetFlow v9 & IPFIX Stateful Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.084 ms/call | 0.402 ms/call | **Blood 4.77× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 2276 KiB | -17% |
| **Native ELF binary** (stripped release) | 189.7 KiB | 464.9 KiB | -59% |
| **Release build time** (cold) | 1.9s | 12.9s | 6.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.090 ms/call | 0.542 ms/call | **Blood 6.01× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 50.6 KiB / **17.8 KiB** | 194.0 KiB / 63.8 KiB | -72% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 28.3 KiB / **13.1 KiB** | 141.3 KiB / 55.0 KiB | -76% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (1.22s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.77× faster natively** (`0.084 ms` vs `0.402 ms`) and **Blood is 6.01× faster in WASM32** (-76% `Oz` gz), with `0 unsafe`, `caps: []`, -59% native ELF, and -17% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream references (`mikemiles-dev/netflow_parser`, RFC 3954, RFC 7011).

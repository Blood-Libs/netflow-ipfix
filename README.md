# netflow_ipfix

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

## Credits & License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream references (`mikemiles-dev/netflow_parser`, RFC 3954, RFC 7011).

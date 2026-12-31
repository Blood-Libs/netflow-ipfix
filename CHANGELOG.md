# Changelog

All notable changes to `netflow_ipfix` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **NetFlow v5 (`v5.blood`):** 24-byte header parser, 48-byte fixed flow record decoder, zero-allocation `@derive(Copy)` `V5FlowIter` (`@budget(max_heap_allocs: 0)` proven), sampling mode/rate helpers, and `encode_v5` / `encode_v5_into`.
- **NetFlow v7 (`v7.blood`):** 24-byte header parser, 52-byte fixed flow record decoder (`flags_1`, `flags_2`, `router_sc`), zero-allocation `V7FlowIter`, and `encode_v7` / `encode_v7_into`.
- **NetFlow v9 (`v9.blood`, RFC 3954):** 20-byte header parser, Template FlowSet (`id=0`), Options Template FlowSet (`id=1`) with RFC 3954 scope types, Data & Options Data FlowSet decoding with 32-bit padding alignment, `V9TemplateCache` keyed by `(source_id, template_id)` using `std.SecureMap` with O(1) bounded anti-DoS eviction and 1-slot hot lookup cache, zero-copy `V9FlowSetIter`, and `encode_v9`.
- **IPFIX (`ipfix.blood`, RFC 7011):** 16-byte header parser, Template Set (`id=2`), Options Template Set (`id=3`), Data & Options Data Sets, Enterprise Information Elements (`0x8000` + 32-bit PEN), Variable-Length Information Elements (`0xFFFF` with 1-byte `<255` and 3-byte `0xFF + u16_be` prefixes), Template Withdrawal (RFC 7011 §8.1), `IpfixTemplateCache` keyed by `(observation_domain_id, template_id)`, zero-copy `IpfixSetIter`, and `encode_ipfix`.
- **Typed Information Elements (`fields.blood`):** 85+ standard IANA/Cisco IEs + `Enterprise` + `Unknown`, `FieldDataType`, owned `FieldValue` (`U8`, `U16`, `U32`, `U64`, `Ipv4`, `Ipv6`, `Mac`, `Bytes`), and zero-copy `FieldValueView`.
- **Unified `NetflowParser` (`parser.blood`):** Auto-detecting v5/v7/v9/IPFIX stateful parser (`parse_bytes`, `parse_all`), unified `encode_packet`, and zero-copy template ingestion helpers.
- **Test suite:** 31 tests (including `std.Tape` property round-trips, zero-trap fuzzing, and `@budget(max_heap_allocs: 0)` verification across v5, v7, v9, and IPFIX).

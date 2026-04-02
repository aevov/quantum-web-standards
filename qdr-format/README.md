# QDR Format Specification

**Quantum Domain Record — Structured data format for QNS domain records.**

## Version

**Current:** 1.0 Stable

## Overview

QDR defines the canonical format for storing domain information in QNS. Features include:

- JSON and binary wire formats
- ACL 3.0 cryptographic signatures
- Multi-CIP load balancing
- Entanglement-based failover
- Extensible record types

## Quick Example

```json
{
  "qdn": "myapp.q",
  "version": 1,
  "records": {
    "root": "QmXxxx...",
    "api": "QmYyyy..."
  },
  "owner": "04a1b2c3...",
  "signature": "MEUCIQDx...",
  "created_at": 1737072000,
  "updated_at": 1737072000,
  "ttl": 300
}
```

## Specification

See [SPECIFICATION.md](SPECIFICATION.md) for the complete format definition.

## License

CC BY 4.0 — See [../LICENSE](../LICENSE)

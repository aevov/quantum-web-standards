# QNS Protocol Specification

**Quantum Name Service — Resolution protocol for `.q` domains.**

## Version

**Current:** 1.0 Stable

## Overview

QNS resolves `.q` domains to Content-Identified Pointers (CIPs) through a globally distributed network of 200+ POPs.

## Features

- ⚡ Instant propagation (seconds, not hours)
- 🔒 Quantum-secure (ACL 3.0)
- 🌐 Censorship-resistant (200+ orbitals)
- 💰 Developer-friendly pricing

## Quick Start

```bash
# Resolve domain
curl https://qns.cr8os.cloud/v1/resolve/myapp.q

# Register domain
curl -X POST https://qns.cr8os.cloud/v1/register \
  -d '{"domain": "myapp.q"}'
```

## Specification

See [SPECIFICATION.md](SPECIFICATION.md) for the complete protocol definition.

## Related Specs

- [QDR Format](../qdr-format/) — Record data format
- [QDP Framework](../qdp-framework/) — Overall architecture

## License

CC BY 4.0 — See [../LICENSE](../LICENSE)

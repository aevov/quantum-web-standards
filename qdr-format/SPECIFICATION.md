# QDR: Quantum Domain Record Format Specification

## A Structured Data Format for Quantum Name Service Records

---

**Version:** 1.0  
**Authors:** Cr8OS Cloud Research  
**Date:** January 2026  
**Status:** Public Draft  

---

## Abstract

This document specifies the Quantum Domain Record (QDR) format—the canonical data structure for storing and transmitting domain information within the QNS (Quantum Name Service) protocol. QDR provides a standardized, extensible schema for mapping Quantum Domain Names (QDNs) to Content-Identified Pointers (CIPs) with cryptographic verification and advanced features including entanglement-based failover.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Format Specification](#2-format-specification)
3. [Record Types](#3-record-types)
4. [Cryptographic Signing](#4-cryptographic-signing)
5. [Entanglement & Failover](#5-entanglement--failover)
6. [Wire Format](#6-wire-format)
7. [Validation Rules](#7-validation-rules)
8. [Examples](#8-examples)
9. [Security Considerations](#9-security-considerations)
10. [IANA Considerations](#10-iana-considerations)

---

## 1. Introduction

### 1.1 Purpose

Traditional DNS uses Resource Records (RRs) defined in RFC 1035. While functional, these records were designed for IP-based addressing and lack native support for:

- Content-addressed resources (hashes)
- Cryptographic ownership verification
- Multi-target failover
- Post-quantum security

QDR addresses these limitations with a modern, JSON-based format designed for the Quantum Web.

### 1.2 Design Goals

1. **Simplicity**: Human-readable JSON format
2. **Extensibility**: New record types without protocol changes
3. **Security**: Built-in cryptographic signatures
4. **Efficiency**: Compact binary wire format for transmission
5. **Compatibility**: Backward-compatible with legacy DNS concepts

### 1.3 Terminology

| Term | Definition |
|------|------------|
| **QDN** | Quantum Domain Name (e.g., `myapp.q`) |
| **CIP** | Content-Identified Pointer (hash-based address) |
| **QDR** | Quantum Domain Record (this format) |
| **Orbital** | QNS resolver node |

---

## 2. Format Specification

### 2.1 Canonical JSON Schema

```json
{
  "$schema": "https://qns.cr8os.cloud/schema/qdr-v1.json",
  "qdn": "string",
  "version": "integer",
  "records": {
    "root": "string (CIP)",
    "[subdomain]": "string (CIP) | CIP[]"
  },
  "owner": "string (public key, hex-encoded)",
  "signature": "string (ACL3 signature, base64)",
  "created_at": "integer (Unix timestamp)",
  "updated_at": "integer (Unix timestamp)",
  "ttl": "integer (seconds, default 300)",
  "quantum": {
    "entangled": "string[] (QDN list)",
    "fallback": "string (legacy:domain.com format)"
  }
}
```

### 2.2 Field Definitions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `qdn` | string | ✅ | The Quantum Domain Name |
| `version` | integer | ✅ | QDR format version (currently 1) |
| `records` | object | ✅ | Key-value mapping of record types to CIPs |
| `owner` | string | ✅ | Public key of domain owner (hex) |
| `signature` | string | ✅ | ACL 3.0 signature over record |
| `created_at` | integer | ✅ | Unix timestamp of creation |
| `updated_at` | integer | ✅ | Unix timestamp of last update |
| `ttl` | integer | ❌ | Time-to-live in seconds (default: 300) |
| `quantum` | object | ❌ | Quantum-specific features |

### 2.3 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1 | 2026-01 | Initial specification |

---

## 3. Record Types

### 3.1 Standard Records

| Key | Value Type | Description |
|-----|------------|-------------|
| `root` | CIP | Default resolution target |
| `api` | CIP | API endpoint subdomain |
| `cdn` | CIP or CIP[] | CDN with optional load balancing |
| `www` | CIP | Web subdomain |
| `mail` | CIP | Mail server endpoint |

### 3.2 Special Records

| Key | Value Type | Description |
|-----|------------|-------------|
| `txt` | string | Text record (verification, SPF) |
| `redirect` | URL | HTTP redirect target |
| `cname` | QDN | Alias to another QDN |

### 3.3 Custom Subdomains

Any key not in the reserved list is treated as a subdomain:

```json
{
  "records": {
    "root": "QmRoot...",
    "api": "QmApi...",
    "staging": "QmStaging...",
    "v2": "QmV2...",
    "beta.api": "QmBetaApi..."
  }
}
```

Resolution: `staging.myapp.q` → looks up `staging` key in `myapp.q` QDR

### 3.4 Multi-CIP Records (Load Balancing)

When a record value is an array, clients SHOULD implement round-robin or random selection:

```json
{
  "records": {
    "cdn": [
      "QmCdn1...",
      "QmCdn2...",
      "QmCdn3..."
    ]
  }
}
```

---

## 4. Cryptographic Signing

### 4.1 Signature Coverage

The `signature` field covers the following fields in canonical order:

1. `qdn`
2. `version`
3. `records` (keys sorted alphabetically)
4. `owner`
5. `created_at`
6. `updated_at`
7. `ttl`

### 4.2 Signing Algorithm

```python
def sign_qdr(qdr: dict, private_key: bytes) -> str:
    # 1. Create canonical payload
    payload = {
        "qdn": qdr["qdn"],
        "version": qdr["version"],
        "records": sort_keys(qdr["records"]),
        "owner": qdr["owner"],
        "created_at": qdr["created_at"],
        "updated_at": qdr["updated_at"],
        "ttl": qdr.get("ttl", 300)
    }
    
    # 2. Serialize to canonical JSON (no whitespace)
    canonical = json.dumps(payload, separators=(',', ':'), sort_keys=True)
    
    # 3. Hash the payload
    digest = sha256(canonical.encode('utf-8'))
    
    # 4. Sign with ACL 3.0
    signature = acl3_sign(digest, private_key)
    
    # 5. Return base64-encoded signature
    return base64_encode(signature)
```

### 4.3 Verification Algorithm

```python
def verify_qdr(qdr: dict) -> bool:
    # 1. Extract signature
    signature = base64_decode(qdr["signature"])
    
    # 2. Reconstruct canonical payload (excluding signature)
    payload = {
        "qdn": qdr["qdn"],
        "version": qdr["version"],
        "records": sort_keys(qdr["records"]),
        "owner": qdr["owner"],
        "created_at": qdr["created_at"],
        "updated_at": qdr["updated_at"],
        "ttl": qdr.get("ttl", 300)
    }
    
    # 3. Serialize and hash
    canonical = json.dumps(payload, separators=(',', ':'), sort_keys=True)
    digest = sha256(canonical.encode('utf-8'))
    
    # 4. Extract public key
    public_key = hex_decode(qdr["owner"])
    
    # 5. Verify with ACL 3.0
    return acl3_verify(digest, signature, public_key)
```

---

## 5. Entanglement & Failover

### 5.1 Entanglement Concept

Quantum entanglement in QDR provides automatic failover. If a domain's primary CIP is unreachable, resolvers can transparently resolve an "entangled" backup domain.

### 5.2 Configuration

```json
{
  "qdn": "primary.q",
  "quantum": {
    "entangled": ["backup.q", "fallback.q"]
  }
}
```

### 5.3 Bidirectional Authorization

For security, entanglement MUST be bidirectional. Both domains must list each other:

```json
// primary.q
{"quantum": {"entangled": ["backup.q"]}}

// backup.q  
{"quantum": {"entangled": ["primary.q"]}}
```

If only one side declares entanglement, resolvers MUST NOT follow the entanglement link.

### 5.4 Legacy Fallback

For transition from traditional DNS:

```json
{
  "quantum": {
    "fallback": "legacy:myapp.com"
  }
}
```

Resolvers MAY use traditional DNS to resolve `myapp.com` if QNS resolution fails.

---

## 6. Wire Format

### 6.1 Binary Encoding

For efficient transmission, QDR supports binary encoding:

```
Offset  Size    Field
------  ----    -----
0       4       Magic (0x51445201 = "QDR\x01")
4       1       Version (1)
5       1       Flags
6       2       Domain length (N)
8       N       Domain (UTF-8, no null terminator)
8+N     32      Owner public key (raw bytes)
40+N    64      Signature (raw bytes)
104+N   8       Created timestamp (big-endian)
112+N   8       Updated timestamp (big-endian)
120+N   4       TTL (big-endian)
124+N   2       Record count
126+N   ...     Records (TLV format)
```

### 6.2 Record TLV Format

Each record in binary format:

```
Offset  Size    Field
------  ----    -----
0       1       Key length (K)
1       K       Key (UTF-8)
1+K     1       Value type (0=CIP, 1=string, 2=array)
2+K     2       Value length (V)
4+K     V       Value data
```

### 6.3 Flags Byte

```
Bit 0: Has quantum entanglement
Bit 1: Has legacy fallback
Bit 2: Has multi-CIP records
Bit 3-7: Reserved
```

---

## 7. Validation Rules

### 7.1 Required Validations

Resolvers MUST reject QDRs that:

1. Have invalid signature
2. Have `updated_at` in the future (> 5 minutes clock skew)
3. Have malformed CIP hashes
4. Have invalid owner public key format
5. Have `ttl` < 60 or > 86400 (1 day max)

### 7.2 Recommended Validations

Resolvers SHOULD warn on:

1. `ttl` < 300 (aggressive caching)
2. Entanglement without bidirectional confirmation
3. Very old records (`updated_at` > 30 days ago)

### 7.3 CIP Validation

Valid CIP formats:

```
QmXxxx...           (IPFS CIDv0, 46 chars)
bafybeib...         (IPFS CIDv1, variable)
sha256:abc123...    (Raw SHA-256, 64 hex chars)
```

---

## 8. Examples

### 8.1 Minimal QDR

```json
{
  "qdn": "example.q",
  "version": 1,
  "records": {
    "root": "QmYwAPJzv5CZsnA1F4c2D8mKPLMHg4YXPNo1KQvWwN8j7S"
  },
  "owner": "04a1b2c3d4e5f6...",
  "signature": "MEUCIQDx...",
  "created_at": 1737072000,
  "updated_at": 1737072000,
  "ttl": 300
}
```

### 8.2 Full-Featured QDR

```json
{
  "qdn": "myapp.q",
  "version": 1,
  "records": {
    "root": "QmRoot123...",
    "api": "QmApi456...",
    "cdn": ["QmCdn1...", "QmCdn2...", "QmCdn3..."],
    "staging": "QmStaging...",
    "txt": "v=qns1 verify=abc123"
  },
  "owner": "04a1b2c3d4e5f6789...",
  "signature": "MEUCIQDxyz...",
  "created_at": 1737072000,
  "updated_at": 1737158400,
  "ttl": 600,
  "quantum": {
    "entangled": ["myapp-backup.q"],
    "fallback": "legacy:myapp.com"
  }
}
```

---

## 9. Security Considerations

### 9.1 Signature Verification

Clients MUST verify signatures before trusting QDR content. Unsigned or invalid-signature QDRs MUST be rejected.

### 9.2 Replay Protection

The `updated_at` timestamp prevents replay of old records. Clients SHOULD cache the latest `updated_at` seen and reject older records.

### 9.3 Key Rotation

Domain owners can rotate keys by:
1. Creating new key pair
2. Signing transfer request with old key
3. Publishing new QDR signed with new key

### 9.4 Quantum Security

ACL 3.0 signatures are designed to be resistant to quantum computing attacks, providing long-term security for QDR integrity.

---

## 10. IANA Considerations

### 10.1 Media Type

This document requests registration of:

- Type: `application/qdr+json`
- Subtype: QDR JSON format
- Encoding: UTF-8

### 10.2 File Extension

- Extension: `.qdr`
- Content: QDR JSON or binary format

---

## Appendix A: JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://qns.cr8os.cloud/schema/qdr-v1.json",
  "type": "object",
  "required": ["qdn", "version", "records", "owner", "signature", "created_at", "updated_at"],
  "properties": {
    "qdn": {
      "type": "string",
      "pattern": "^[a-z0-9][a-z0-9-]*[a-z0-9]?\\.q$"
    },
    "version": {
      "type": "integer",
      "minimum": 1
    },
    "records": {
      "type": "object",
      "additionalProperties": {
        "oneOf": [
          {"type": "string"},
          {"type": "array", "items": {"type": "string"}}
        ]
      }
    },
    "owner": {
      "type": "string",
      "pattern": "^[0-9a-fA-F]+$"
    },
    "signature": {
      "type": "string"
    },
    "created_at": {
      "type": "integer"
    },
    "updated_at": {
      "type": "integer"
    },
    "ttl": {
      "type": "integer",
      "minimum": 60,
      "maximum": 86400,
      "default": 300
    },
    "quantum": {
      "type": "object",
      "properties": {
        "entangled": {
          "type": "array",
          "items": {"type": "string"}
        },
        "fallback": {
          "type": "string"
        }
      }
    }
  }
}
```

---

## References

1. "QNS: Quantum Name Service Protocol Specification." Cr8OS Cloud, 2026.

2. Mockapetris, P. "Domain Names - Implementation and Specification." RFC 1035, November 1987.

3. "JSON Schema: A Media Type for Describing JSON Documents." IETF, 2019.

4. "ACL 3.0: Quantum-Resistant Cryptographic Layer Specification." Cr8OS Security, 2025.

---

*© 2026 Cr8OS Cloud. Released under CC BY 4.0.*

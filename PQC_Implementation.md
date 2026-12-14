# Post-Quantum Cryptography Implementation Tools

Once organizations **discover and inventory** their cryptographic assets using CADI tools, they need tools to **act**—to encrypt, sign, and transition to post-quantum cryptographic standards.

This section aggregates **publicly available** tools that help organizations **implement PQC encryption, digital signatures, key management, and migration strategies**.

## Index of PQC Implementation Tools

| Tool Name   | Vendor   | License   | PQC Encryption | PQC Digital Signatures | ML-KEM | ML-DSA | FN-DSA | SLH-DSA | Key Management | API Support | Comments |
|------------|---------|-----------|---------------|----------------------|-------|-----------|--------|---------|---------------|------------|----------|
| [AnkaSecure](https://ankatech.co) | ANKA Tech | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | |
| [ExeQuantum](https://www.exequantum.com) | ExeQuantum | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | ISO compliant and peer-reviewed |
| [QNSI](https://qnsi.heossi.com) | HEOSSI (Pte.) Ltd. | Commercial | Yes | Yes | Yes | Yes |  | Yes | Yes | Yes | Hosted PQC key management (KMS), secrets vault and encrypted storage, with a free tier. NIST ACVP vector results published at [qnsi.heossi.com/verify/conformance](https://qnsi.heossi.com/verify/conformance). Apache-2.0 SDKs on npm, PyPI, crates.io and Maven Central. |
| [openssh](https://github.com/open-quantum-safe/openssh) | Open Quantum Safe | Open Source | Yes | Yes | Yes | Yes | Falcon | SPHINCS+ | Yes | Yes | |
| [crystals-kyber-js](https://github.com/dajiaji/crystals-kyber-js) | | Open Source | Yes | No | Yes | No | No | No | No | No | Javascript |
| [QPKI](https://qpki.io) |  | Free | Yes | Yes | Yes | Yes | No | Yes | Yes | CLI | Pure Go X.509 PKI: CA, certs, CRL, OCSP, TSA, CMS. PQ & Hybrid certs (Catalyst, Composite). Includes QLab: 11 hands-on PQC labs. |

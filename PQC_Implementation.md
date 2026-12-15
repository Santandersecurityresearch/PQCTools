# Post-Quantum Cryptography Implementation Tools

Once organizations **discover and inventory** their cryptographic assets using CADI tools, they need tools to **act**—to encrypt, sign, and transition to post-quantum cryptographic standards.

This section aggregates **publicly available** tools that help organizations **implement PQC encryption, digital signatures, key management, and migration strategies**.

## Index of PQC Implementation Tools

| Tool Name   | Vendor   | License   | PQC Encryption | PQC Digital Signatures | ML-KEM | ML-DSA | FN-DSA | SLH-DSA | Key Management | API Support | Comments |
|------------|---------|-----------|---------------|----------------------|-------|-----------|--------|---------|---------------|------------|----------|
| [AnkaSecure](https://ankatech.co) | ANKA Tech | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | |
| [ExeQuantum](https://www.exequantum.com) | ExeQuantum | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | ISO compliant and peer-reviewed |
| [openssh](https://github.com/open-quantum-safe/openssh) | Open Quantum Safe | Open Source | Yes | Yes | Yes | Yes | Falcon | SPHINCS+ | Yes | Yes | |
| [LAAVAT](https://www.laavat.io/post-quantum) | LAAVAT | Commercial | No | Yes | No | Yes | No | No | Yes | Yes | Code signing and PKI service for embedded devices, with keys in an HSM. ML-DSA-44/65/87 signing keys and CA hierarchies, ML-DSA SRKs for NXP i.MX 95 secure boot (AHAB), CMS signatures for SWUpdate, RAUC and Linux kernel modules, raw signatures for wolfBoot images. Approval workflows and audit trail. REST API and CLI. [Documentation](https://docs.laavat.io/post-quantum/) |
| [crystals-kyber-js](https://github.com/dajiaji/crystals-kyber-js) | | Open Source | Yes | No | Yes | No | No | No | No | No | Javascript |
| [QPKI](https://qpki.io) |  | Free | Yes | Yes | Yes | Yes | No | Yes | Yes | CLI | Pure Go X.509 PKI: CA, certs, CRL, OCSP, TSA, CMS. PQ & Hybrid certs (Catalyst, Composite). Includes QLab: 11 hands-on PQC labs. |

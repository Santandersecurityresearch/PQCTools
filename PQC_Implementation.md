# Post-Quantum Cryptography Implementation Tools

Once organizations **discover and inventory** their cryptographic assets using CADI tools, they need tools to **act**—to encrypt, sign, and transition to post-quantum cryptographic standards.

This section aggregates **publicly available** tools that help organizations **implement PQC encryption, digital signatures, key management, and migration strategies**.

## Index of PQC Implementation Tools

| Tool Name   | Vendor   | License   | PQC Encryption | PQC Digital Signatures | ML-KEM | ML-DSA | FN-DSA | SLH-DSA | Key Management | API Support | Comments |
|------------|---------|-----------|---------------|----------------------|-------|-----------|--------|---------|---------------|------------|----------|
| [AnkaSecure](https://ankatech.co) | ANKA Tech | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | |
| [DigiCert ONE](https://digicert.com) | DigiCert | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | |
| [TrustCore SDK](https://github.com/digicert/trustcore) | DigiCert | Open Source and Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | |
| [ExeQuantum](https://www.exequantum.com) | ExeQuantum | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | ISO compliant and peer-reviewed |
| [Identity Lifecycle Management (ILM)](https://github.com/OmniTrustILM/ilm) | OmniTrust | Open Source | Yes | Yes | Yes | Yes | Yes (Falcon) | Yes | Yes | Yes | Connector-based automation for certificates, cryptographic keys and digital signatures via REST APIs. PQC encryption depends on the connected cryptography provider. Supports [X.509 alternative signature extensions](https://docs.otilm.com/docs/certificate-key/concept-design/core-components/certificate#hybrid-certificate) and [RFC 3161 timestamping](https://docs.otilm.com/docs/signing/timestamping/configuration#tsa-key) with PQC signing keys. [Supported PQC algorithms](https://github.com/OmniTrustILM/core#support-for-pqc-algorithms) |
| [OmniTrust PKI (OTPKI)](https://docs.otpki.com/docs/intro/) | OmniTrust | Apache-2.0 (vendor-stated) |  | Yes | Yes | Yes |  | Yes | Yes | Yes | Private CA, certificate enrollment and validation with REST/gRPC APIs and software or PKCS#11 HSM key storage. Deployment requires [registry access](https://docs.otpki.com/docs/getting-started/) by request. [PQC algorithms and license](https://github.com/otpki) |
| [openssh](https://github.com/open-quantum-safe/openssh) | Open Quantum Safe | Open Source | Yes | Yes | Yes | Yes | Falcon | SPHINCS+ | Yes | Yes | |
| [LAAVAT](https://www.laavat.io/post-quantum) | LAAVAT | Commercial | No | Yes | No | Yes | No | No | Yes | Yes | Code signing and PKI service for embedded devices, with keys in an HSM. ML-DSA-44/65/87 signing keys and CA hierarchies, ML-DSA SRKs for NXP i.MX 95 secure boot (AHAB), CMS signatures for SWUpdate, RAUC and Linux kernel modules, raw signatures for wolfBoot images. Approval workflows and audit trail. REST API and CLI. [Documentation](https://docs.laavat.io/post-quantum/) |
| [crystals-kyber-js](https://github.com/dajiaji/crystals-kyber-js) | | Open Source | Yes | No | Yes | No | No | No | No | No | Javascript |
| [kyberlib](https://github.com/sebastienrousseau/kyberlib) | | Open Source | Yes | No | Yes | No | No | No | No | Rust API | Pure Rust FIPS 203 ML-KEM-512/768/1024, no unsafe code. 180/180 NIST ACVP vectors in CI. std, no_std and WebAssembly. Not yet audited. |
| [QPKI](https://qpki.io) |  | Free | Yes | Yes | Yes | Yes | No | Yes | Yes | CLI | Pure Go X.509 PKI: CA, certs, CRL, OCSP, TSA, CMS. PQ & Hybrid certs (Catalyst, Composite). Includes QLab: 11 hands-on PQC labs. |
| [QuProtect R3](https://www.qusecure.com/quprotect/) | QuSecure | Commercial | Yes | Yes | Yes | Yes | | No | Yes | Yes | Agile Encryptor puts TLS 1.3 with hybrid post-quantum key exchange (X25519MLKEM768) in front of each application, with no code changes. Supports pure ML-KEM-1024 and ML-DSA certificates, for a CNSA 2.0 configuration (ML-KEM-1024, ML-DSA-87, AES-256-GCM). Cryptographic module is in CMVP evaluation, not yet validated. Source: [QuSecure FAQ](https://www.qusecure.com/frequently-asked-questions-faqs/#nist-algorithms-supported) |
| [EJBCA](https://www.keyfactor.com/products/ejbca-enterprise/) | Keyfactor | Commercial/Open Source | No | Yes | Yes | Yes | No | Yes | No | REST, ACME, CMP, EST, SCEP, OCSP | Open Source edition and free PQC tutorials and PQCLab. Enterprise edition Common Criteria certified. On-premise container and appliance, Cloud and SaaS. |
| [qSentry / TSF](https://www.quintessencelabs.com/products) | QuintessenceLabs | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | full range of quantum-safe solutions as part of the Trusted Security Foundation |

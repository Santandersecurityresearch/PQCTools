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
| [crystals-kyber-js](https://github.com/dajiaji/crystals-kyber-js) | | Open Source | Yes | No | Yes | No | No | No | No | No | Javascript |
| [QPKI](https://qpki.io) |  | Free | Yes | Yes | Yes | Yes | No | Yes | Yes | CLI | Pure Go X.509 PKI: CA, certs, CRL, OCSP, TSA, CMS. PQ & Hybrid certs (Catalyst, Composite). Includes QLab: 11 hands-on PQC labs. |
| [EJBCA](https://www.keyfactor.com/products/ejbca-enterprise/) | Keyfactor | Commercial/Open Source | No | Yes | Yes | Yes | No | Yes | No | REST, ACME, CMP, EST, SCEP, OCSP | Open Source edition and free PQC tutorials and PQCLab. Enterprise edition Common Criteria certified. On-premise container and appliance, Cloud and SaaS. |
| [qSentry / TSF](https://www.quintessencelabs.com/products) | QuintessenceLabs | Commercial | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | full range of quantum-safe solutions as part of the Trusted Security Foundation |

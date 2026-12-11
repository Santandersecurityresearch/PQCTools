# Crypto Asset Discovery Tools (CADI) Index

A crucial first step in transitioning to quantum-safe cryptography is understanding your cryptographic landscape. This requires discovering and inventorying the cryptographic assets within your IT environment.

Various Crypto Asset Discovery (CADI) tools are emerging from different vendors, each with unique approaches and varying levels of maturity. Keeping track of this evolving market can be challenging.

The **CADI Index** aggregates publicly available information about these tools to support cybersecurity professionals in their research and decision-making. All data included here comes from public sources, such as [NIST SP 1800-38B](https://www.nccoe.nist.gov/sites/default/files/2023-12/pqc-migration-nist-sp-1800-38b-preliminary-draft.pdf) and official vendor websites.

## Index Structure

- Tools are listed alphabetically by *vendor name*.
- *Yes/No* fields indicate whether a tool is confirmed to support a specific functionality.
- A blank field means the functionality is either unknown or unconfirmed.

| Tool name | Vendor | License | Network traffic | Code / Development pipelines | Filesystem | Runtime and applications | Requires agents | Leverages external tools | Others | Comments |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ---------- | --------------- | ---------------------------- | ---------- | ------------------------ | --------------- | ------------------------ | ---------------------- | -------- |
| [Cryptomon](https://github.com/Santandersecurityresearch/CryptoMon) | Banco Santander | Opensource | Yes | No | No | No | No |  |  |  |
| [CryptoBOM-Forge](https://github.com/Santandersecurityresearch/cryptobom-forge) | Banco Santander | Opensource | No | Yes | No | No | No | CodeQL |  |  |
| [Transparency Platform](https://www.binarly.io/blog/binarly-transparency-platform-v2-7-propels-enterprises-toward-post-quantum-readiness) | Binarly | Commercial | No | Yes | Yes | Yes | No | No | Firmware, Docker |  |
| [Mercury](https://github.com/cisco/mercury) | Cisco | Commercial | Yes | No | No |  |  |  | No |  |
| [PostQ](https://www.cyberseq.io/) | CyberSeQ | Commercial | Yes | Yes | Yes | Yes | No | Yes | Integrated with CBOM, QBOM, QRNG, and PQC readiness assessment | Automates discovery, CBOM/QBOM generation, AI-enabled refactoring, PQC PenTesting, network cryptography monitoring (TLS/SSH/PCAP), and QRNG-based entropy services. |
| [Pcert](https://datawh.info/en/pcert/) | Datawarehouse | Commercial | Yes | Yes | Yes |  |  |  | HSMs, TPM, Truststores |  |
| [qrp-mcp](https://github.com/StanimirTenev/qrp-mcp) | Elkan Electronic | Opensource | No | Yes | Yes | No | No | No | CI pipelines, IaC (Terraform, Kubernetes), certificates and key files, CycloneDX 1.6 CBOM, MCP server for AI agents | Offline, read-only scanner (Apache-2.0, PyPI). Each finding with file and line; the scan lists every file it did not read, with the reason, and the CBOM carries the coverage. |
| [Eon Insights](https://eoncore.io/) | EonCore | Commercial | Yes | Yes | No | No | No | No | TLS, QUIC, SSH, IPsec, OpenVPN, Certificates, JA3/JA4/HASSH, SCA, CBOM | Real-time cryptographic traffic analytics with CycloneDX 1.6 CBOM generation, quantum-vulnerable key exchange detection (RSA/ECDHE/DHE), and PQC algorithm detection (ML-KEM, ML-DSA, SLH-DSA). Adds software composition analysis via GitHub/GitLab OAuth and compliance dashboards (PCI-DSS, NIST SP 800-52, GDPR, HIPAA, NIS2, DORA). Passive and agentless; self-hosted on a ClickHouse analytics backend. |
| [Key Insight](https://www.fortanix.com/platform/key-insight) | Fortanix | Commercial |  |  |  |  |  |  |  |  |
| [CodeQL](https://codeql.github.com/) | Github | Commercial | No | Yes | No | No |  |  |  |  |
| [Jade](https://www.fahrenheitresearch.si/jade) | Hyperlative |  | Yes | Yes |  |  |  |  | In testing; early access by request | Grades and findings support planning and require review by qualified security professionals. |
| [CBOMkit](https://github.com/IBM/cbomkit) | IBM | Opensource | No | Yes | No | No | No | No |  | Toolset for dealing with Cryptography Bill of Materials (CBOM) |
| [Sonar Cryptography Plugin](https://github.com/IBM/sonar-cryptography) | IBM | Opensource | No | Yes | No | No | No | No |  | SonarQube Plugin that detects cryptographic assets in source code and generates CBOM |
| [Quantum Safe Explorer](https://www.ibm.com/docs/en/quantum-safe/quantum-safe-explorer/2.x.x_beta) | IBM | Commercial | No | Yes | No | Yes | No | Yes |  |  |
| [Guardium Quantum Safe](https://www.ibm.com/products/guardium-quantum-safe) | IBM | Commercial |  |  |  |  |  | Yes |  |  |
| [Crypto Analytics Tool (CAT)](https://community.ibm.com/community/user/security/blogs/phillip-allison1/2024/09/02/building-an-ibmz-crypto-inventory-starting-with-ib) | IBM | Commercial |  |  |  |  |  |  | For Z mainframes |  |
| [AgileSec Analytics](https://www.infosecglobal.com/products/agilesec-analytics) | Infosec Global | Commercial | Yes |  | Yes |  |  |  |  |  |
| [Advance](https://www.isara.com/products/isara-advance-cryptographic-inventory-and-risk-assessment-tool.html) | ISARA | Commercial |  |  |  |  |  |  |  |  |
| [Command](https://www.keyfactor.com/products/command/) | Keyfactor | Commercial |  |  |  |  |  |  | Certificates |  |
| [opencbom](https://opencbom.com) | opencbom | Opensource | No | Yes | Yes | No | No | Yes | OSS Dependencies, CBOM (CycloneDX 1.6), public API | Public registry of CycloneDX CBOMs for about 3,100 popular npm, PyPI, Maven, Go, crates.io and NuGet packages, made by scanning each package's published source (source archive and SHA-256 recorded). Looks up a project's dependencies from lock files or an SBOM via CLI (`npx opencbom`), GitHub Action, Docker image or a free API, and shows which libraries already support ML-KEM/ML-DSA. Data CC BY 4.0, code Apache-2.0. Source: [github.com/opencbom/opencbom](https://github.com/opencbom/opencbom) |
| [CBOMkit-action](https://github.com/PQCA/cbomkit-action) | PQCA (Linux Foundation) | Opensource | No | Yes | No | No | No | No |  | GitHub Action to generate Cryptography Bill of Materials (CBOM) |
| [NGFW](https://docs.paloaltonetworks.com/network-security/decryption/administration/post-quantum-cryptography-decryption/detection-control-post-quantum-cryptography) | Palo Alto | Commercial | Yes | No | No | No | No |  |  |  |
| [QVision](https://www.pqstation.com/#qvision) | PQStation | Commercial | Yes | No | Yes | Yes | No | Yes |  | Complete Cryptographic Visibility Across Your Infrastructure |
| [QryptoScan](https://qryptocyber.com/qryptoscan/) | QryptoCyber | Commercial |  |  |  |  |  |  |  |  |
| [QryptoDiscover](https://qryptocyber.com/qryptodiscover/) | QryptoCyber | Commercial |  |  |  |  |  |  |  |  |
| [QryptoAssets](https://qryptocyber.com/qryptoassets-asset-encryption-scanning-cryptographic-inventory/) | QryptoCyber | Commercial |  |  |  |  |  |  |  |  |
| [QryptoDB](https://qryptocyber.com/qryptodb-database-encryption-scanning-cryptographic-inventory/) | QryptoCyber | Commercial |  |  |  |  |  |  |  |  |
| [QryptoCode](https://qryptocyber.com/qryptocode/encryption-scanning-cryptographic-inventory/) | QryptoCyber | Commercial |  | Yes |  |  |  |  |  |  |
| [pqc-monitor](https://github.com/jfsp/pqc-monitor) | PQC-monitor | Opensource | Yes | No | No | No | No | Yes | CBOM (CycloneDX 1.6) | Network scanner for Internet domains that identifies cryptographic algorithms in use, with a 0–100 readiness score, with a built-in scheduler to observe trends and monitor adoption, providing suggestions for prioritisation and conformance with NIST/BSI/CCN-CERT, exports to CycloneDX CBOM [https://github.com/jfsp/pqc-monitor](https://github.com/jfsp/pqc-monitor) |
| [pqc-tools](https://quantakrypto.com/tools) | quantakrypto | Opensource | Yes | Yes | Yes | No | No | No | CBOM (CycloneDX 1.6), SARIF; MCP server + CI Action; FIPS 203/204/205 conformance battery | Static scanner for quantum-vulnerable asymmetric crypto (RSA/ECDH/ECDSA/DH/DSA) across 10 languages plus IaC/CI/config/PEM/keystores, with a 0–100 readiness score, harvest-now-decrypt-later prioritisation, a CycloneDX CBOM, and NIST ML-KEM/ML-DSA/SLH-DSA (+hybrid) remediation guidance. Includes `qprobe` for active TLS/SSH endpoint probing and `sieve`, a FIPS 203/204/205 conformance battery. Apache-2.0, zero runtime dependencies. Source: [github.com/quantakrypto/pqc-tools](https://github.com/quantakrypto/pqc-tools) |
| [CDT](https://quantumgate.ae/) | QuantumGate | Commercial |  |  |  |  |  |  |  |  |
| [CipherInsights](https://quantumxc.com/cipherinsights/) | QuantumXchange | Commercial | Yes | No | No |  |  |  |  |  |
| [QubitOwl](https://www.qubitowl.com/) | QubitOwl | Commercial | Yes | No | Yes | No | Yes | No | Certificates, SSH keys, TLS handshakes | Automatically discover and maintain an up-to-date inventory of all cryptographic assets, with detailed insights into asset status and health to enable effective risk assessment and remediation prioritization. |
| [QuProtect](https://www.qusecure.com/quprotect/cryptographic-discovery-and-inventory/) | QuSecure | Commercial |  |  |  |  |  |  |  |  |
| S-CAPE | Samsung SDS | Commercial |  | Yes |  |  |  |  |  |  |
| [SECUI BLUEMAX NGF VE](https://www.secui.com/en/cloud/bluemaxngfve) | Samsung SDS | Commercial | Yes | No | No | No | No |  |  |  |
| [AqtiveGuard](https://www.sandboxaq.com/solutions/aqtive-guard) | SandboxAQ | Commercial | Yes | Yes | Yes | Yes | No | Yes |  |  |
| [SCANOSS Crypto Insights Framework](https://scanoss.com) | SCANOSS | Opensource | No | Yes | Yes | No | No | Yes | OSS Dependencies |  |
| [SSHerlock](https://info.ssh.com/ssherlock-ssh-key-discovery-and-post-quantum-resilience-assessment) | SSH.com | Opensource |  |  |  |  |  |  | SSH keys |  |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Aldgate-Cipher/.github/main/assets/aldgate-cipher-banner-dark.svg">
  <img alt="Aldgate Cipher" src="https://raw.githubusercontent.com/Aldgate-Cipher/.github/main/assets/aldgate-cipher-banner-light.svg" width="420" height="64">
</picture>

Principal-led post-quantum cryptography (PQC) discovery, deterministic CycloneDX 1.6 CBOM generation and backend crypto-agility engineering for regulated UK and EU software teams.

We inventory the cryptography a codebase and its infrastructure actually use, record it as a schema-validated Cryptography Bill of Materials in which every asset traces to a file and line, and turn that inventory into a migration plan against the UK NCSC 2028 discovery milestone and the NIST transition timeline (IR 8547). Discovery is rule-based and repeatable: the same commit produces the same CBOM.

| | |
|---|---|
| **Reference audit** | [bank-of-anthos-cbom](https://github.com/Aldgate-Cipher/bank-of-anthos-cbom): a CycloneDX 1.6 CBOM, secret values masked, of Google Cloud's open-source `bank-of-anthos`, with its Blast-Radius Report and Remediation Strategy (110 production findings, 21 cryptographic assets, 0 schema errors) |
| **Reference analyses** | [Apache Fineract](https://aldgatecipher.co.uk/notes/apache-fineract-pqc-audit/) (Java core banking) and [Medplum](https://aldgatecipher.co.uk/notes/medplum-pqc-audit/) (TypeScript healthcare): the same pipeline at a pinned commit, each with both reports |
| **Web** | [aldgatecipher.co.uk](https://aldgatecipher.co.uk) · [Sample Audit](https://aldgatecipher.co.uk/sample-audit/) · [Notes](https://aldgatecipher.co.uk/notes/) · [Advisory Partners](https://aldgatecipher.co.uk/partners/) |
| **Contact** | [hello@aldgatecipher.co.uk](mailto:hello@aldgatecipher.co.uk) |

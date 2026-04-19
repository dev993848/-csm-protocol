# CSMP — Containerized Semantic Messaging Protocol

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Spec Version](https://img.shields.io/badge/Spec-1.0--draft-orange.svg)](docs/spec/csmp-v1.0-draft.md)
[![Discussions](https://img.shields.io/badge/Discussions-GitHub-brightgreen.svg)](https://github.com/csmp/csmp/discussions)
[![Matrix](https://img.shields.io/badge/Matrix-%23csmp%3Amatrix.org-lightgrey.svg)](https://matrix.to/#/#csmp:matrix.org)

**CSMP** is an open protocol for sovereign, censorship-resistant communication.

Instead of relying on central servers, CSMP uses **containers** — self-contained,
cryptographically signed units of data that move independently across a network
of parking nodes and depots. Users own their identity, messages are end-to-end
encrypted by default, and publications are verifiably authentic.

---

## 🌟 Key Features

- **Self-Sovereign Identity:** You own your DID, not a platform.
- **Container Architecture:** Data moves, not accounts.
- **Built-in Authenticity:** Every article and file is cryptographically signed.
- **Censorship Resistance:** Switch providers without losing contacts or history.
- **Dual Privacy Modes:** Ephemeral messages + permanent publications in one protocol.

---

## 📖 Documentation

| Document | Description |
|:---|:---|
| [Specification v1.0-draft](docs/spec/csmp-v1.0-draft.md) | Complete protocol specification |
| [Architecture Overview](https://csmp.org/docs/architecture) | High-level design (website) |
| [RFC Process](docs/rfcs/README.md) | How to propose protocol changes |
| [Implementations](implementations/README.md) | Libraries and tools |

---

## 🚀 Quick Start

### Read the Spec
```bash
git clone https://github.com/csm-protocol/csmp.git
cd csmp
open docs/spec/csmp-v1.0-draft.md
```

### Join the Discussion
GitHub Discussions

### Try a Reference Implementation
```bash
# Coming soon
cargo install csmp-node
csmp-node --help
```

### Contributing
We welcome contributions! Please read:
CONTRIBUTING.md — Development process
CODE_OF_CONDUCT.md — Community standards
SECURITY.md — Vulnerability reporting

### Good First Issues
Improve documentation examples
Create Mermaid diagrams for spec
Translate spec to other languages

### License
CSMP Specification is licensed under the MIT License. See LICENSE.
Implementations may use different licenses.

### Acknowledgments
CSMP builds upon decades of open protocol research:
Signal Protocol — Double Ratchet algorithm
Matrix — Federation model
W3C DID — Decentralized identifiers
libp2p — Peer-to-peer networking
Solid Project — Personal data pods concept

⭐ Star History
https://api.star-history.com/svg?repos=csmp/csmp&type=Date
# Changelog

All notable changes to the CSMP specification will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial RFC process documentation
- Governance model

### Changed
- Nothing yet

### Deprecated
- Nothing yet

### Removed
- Nothing yet

### Fixed
- Nothing yet

### Security
- Nothing yet

## [1.0.0-draft] — 2026-04-19

### Added
- Initial public draft of CSMP specification
- Container type definitions: MessageCapsule, ArticleCapsule, MediaBlock, UserPod, DIDDocument
- Cryptographic primitives: XChaCha20-Poly1305, Ed25519, SHA-256
- DHT-based routing (Kademlia variant)
- Double Ratchet for E2EE messaging
- Binary TLV container format
- DID-based identity system

### Security
- Perfect Forward Secrecy for messages
- End-to-end encryption by default
- Signature verification for all containers

---

## Versioning Legend

| Change Type | Description |
|:---|:---|
| **Added** | New features |
| **Changed** | Changes in existing functionality |
| **Deprecated** | Soon-to-be removed features |
| **Removed** | Now removed features |
| **Fixed** | Bug fixes |
| **Security** | Vulnerability fixes |
# CSMP Implementations

This directory tracks known implementations of the CSMP protocol.

## Official & Reference

| Name | Language | Status | Repository |
|:---|:---|:---|:---|
| `csmp-rs` | Rust | Planning | — |

## Community Implementations

| Name | Language | Status | Repository | Maintainer |
|:---|:---|:---|:---|:---|
| — | — | — | — | — |

## Compliance Testing

The CSMP project provides a [compliance test suite](https://github.com/csmp/compliance) to verify implementations.

## Adding Your Implementation

1. Ensure your implementation is open source
2. It should pass the compliance test suite
3. Open a PR adding it to this file

## Implementation Guidelines

- Follow the specification precisely
- Use the recommended cryptographic libraries:
  - **Rust:** `x25519-dalek`, `ed25519-dalek`, `chacha20poly1305`
  - **Go:** `golang.org/x/crypto`
  - **Python:** `cryptography`, `PyNaCl`
  - **JavaScript:** `libsodium.js`
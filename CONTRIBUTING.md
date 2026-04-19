# Contributing to CSMP

Thank you for your interest in contributing to the Containerized Semantic Messaging Protocol!

CSMP is an open protocol designed to enable sovereign, censorship-resistant communication. We welcome contributions from everyone, regardless of experience level.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Ways to Contribute](#ways-to-contribute)
3. [Development Process](#development-process)
4. [RFC Process](#rfc-process)
5. [Style Guides](#style-guides)
6. [Community](#community)

---

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [conduct@csmp.org](mailto:conduct@csmp.org).

---

## Ways to Contribute

### 🐛 Report Bugs
Found a security vulnerability? **DO NOT open a public issue.** See [SECURITY.md](SECURITY.md) for responsible disclosure.

For non-security bugs:
1. Search [existing issues](https://github.com/csmp/csmp/issues) to avoid duplicates.
2. Use the **Bug Report** template.
3. Include clear steps to reproduce and expected vs actual behavior.

### 💡 Propose Features
Use the **Feature Request** template. Explain:
- What problem does this solve?
- Is it backward compatible?
- Does it require changes to the core protocol or can it be an extension?

### 📝 Improve Documentation
Typos, unclear sections, missing examples — all are valid contributions. Submit a PR with `docs:` prefix.

### 🔧 Implement a Reference Library
We maintain a list of [implementations](implementations/README.md). If you're building a CSMP library in any language, let us know!

### 🗳 Participate in RFC Discussions
Protocol changes follow the RFC process. Join discussions on open RFCs in the [discussions](https://github.com/csmp/csmp/discussions/categories/rfcs) tab.

---

## Development Process

### Branching Strategy
- `main` — Stable specification, tagged with version releases.
- `draft/*` — Work-in-progress RFCs and major changes.
- `gh-pages` — Rendered documentation website.

### Commit Conventions
We follow [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Meaning |
|:---|:---|
| `spec:` | Changes to protocol specification |
| `docs:` | Documentation only |
| `rfc:` | New RFC or RFC update |
| `tooling:` | CI/CD, scripts, repository maintenance |
| `examples:` | Example code and diagrams |

**Example:** `spec: add TLV encoding for container headers`

### Pull Request Checklist
- [ ] PR title follows conventional commit format.
- [ ] Changes are documented in `CHANGELOG.md` (if applicable).
- [ ] For spec changes: RFC has been approved or is part of this PR.
- [ ] All CI checks pass.

---

## RFC Process

Significant protocol changes require an RFC (Request for Comments).

### When is an RFC Required?
- Adding new container types.
- Changing cryptographic algorithms.
- Modifying the DHT structure.
- Breaking backward compatibility.

### When is an RFC NOT Required?
- Clarifying ambiguous text.
- Fixing typos.
- Adding non-normative examples.
- Implementation-specific details.

### RFC Lifecycle
[Idea] -> [Draft RFC] -> [Discussion Period (min 14 days)] -> [Consensus?]
|
+-------------------------------------------------------+
|
v
[Accepted] -> [Merge to main] -> [Version Tag]
[Rejected] -> [Close with explanation]
[Deferred] -> [Label for future consideration]


### Submitting an RFC
1. Copy `docs/rfcs/0000-template.md` to `docs/rfcs/XXXX-title.md` (use next available number).
2. Fill in all sections.
3. Open a PR with `rfc:` prefix.
4. Announce in Discussions for community feedback.

---

## Style Guides

### Specification Language
- Use **RFC 2119** keywords: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY.
- Be precise. Avoid ambiguous terms like "fast" or "secure".
- Define all acronyms on first use.

### Diagram Format
Use **Mermaid.js** for diagrams in markdown:

```markdown
​```mermaid
sequenceDiagram
    Alice->>Bob: MessageCapsule
    Bob-->>Alice: Ack
​```

Binary Format Notation
Use the following notation for byte layouts:
+----------------+----------------+
| Field (size)   | Field (size)   |
+----------------+----------------+

### Community

### Recognition
All contributors are listed in CONTRIBUTORS.md. We follow the All Contributors specification.
Thank you for helping build a more sovereign internet!

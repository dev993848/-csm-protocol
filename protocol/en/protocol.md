# CSMP (Containerized Semantic Messaging Protocol)

## Version 1.0 — Draft Specification

---

## Table of Contents

1. Introduction and Terminology
2. Data Model and Container Types
3. Identity and Keys
4. Cryptographic Primitives
5. Container Format (Binary Structure)
6. Routing Layer (DHT and Discovery)
7. Node Interaction Protocol
8. Container Lifecycle
9. Security Model
10. Extensions and Future Versions

---

## 1. Introduction and Terminology

### 1.1. Protocol Purpose

CSMP (Containerized Semantic Messaging Protocol) is an open application-layer protocol for decentralized exchange of messages, publications, and media content. The protocol is designed to operate in networks with unstable topology, potential blocking of individual nodes, and absence of centralized trust.

### 1.2. Key Terminology

| Term | Definition |
|:---|:---|
| **Container** | An atomic unit of data consisting of a header, metadata, and payload, signed by the sender. |
| **Node** | Any network participant capable of storing, transmitting, or routing containers. |
| **Parking Node** | A node providing storage services for User Pods and inbound Message Capsule queues. |
| **Depot Node** | A node specializing in long-term storage of Article Capsules and Media Blocks. |
| **DID (Decentralized Identifier)** | A unique user identifier derived from their public key. |
| **DHT (Distributed Hash Table)** | A distributed hash table for node and content discovery. |
| **Seal** | A cryptographic signature binding the container's content to the author's identifier. |
| **TTL (Time To Live)** | The lifespan of a container in the network before automatic deletion. |

### 1.3. Design Principles

1. **Self-Sovereignty.** Users own their identifiers and keys, rather than receiving them from a provider.
2. **Content Addressing.** Content is addressed by cryptographic hash, not by location (URL).
3. **End-to-End Encryption by Default.** All container contents, except public metadata, are encrypted.
4. **Optional Verifiability.** Authors may choose between anonymity, pseudonymity, and full identity verification.
5. **Network Agnostic.** The protocol operates over TCP, UDP, WebSocket, WebRTC, and other transport protocols.

---

## 2. Data Model and Container Types

### 2.1. Type Hierarchy

```
Container (abstract)
├── PrivateContainer (abstract, E2EE)
│   ├── MessageCapsule
│   └── UserPod
├── PublicContainer (abstract, open signature)
│   ├── ArticleCapsule
│   ├── MediaBlock
│   └── CredentialPod
└── SystemContainer (abstract, utility)
    ├── DIDDocument
    ├── RevocationCertificate
    └── NodeAnnouncement
```

### 2.2. Type Specifications

#### 2.2.1. MessageCapsule (Type 0x01)

Purpose: Private and group messages with limited lifespan.

| Field | Size | Description |
|:---|:---|:---|
| `version` | 1 byte | Format version (0x01) |
| `flags` | 1 byte | Flags: E2EE(0), BurnAfterRead(1), GroupMessage(2) |
| `ttl` | 4 bytes | Time to live in seconds (max 30 days) |
| `recipient_did` | 32 bytes | Recipient's DID (or GroupID for groups) |
| `sender_did_hash` | 32 bytes | Sender's DID hash (visible only to recipient) |
| `created_at` | 8 bytes | UNIX creation timestamp |
| `message_id` | 16 bytes | Message UUID v4 |
| `cipher_suite` | 1 byte | Encryption algorithm identifier |
| `encrypted_payload` | variable | Encrypted text + attachments (MediaBlock hashes) |
| `signature` | 64 bytes | Ed25519 signature over all fields above |

**Characteristics:**
- After TTL expiration, the container MUST be deleted from the Parking Node.
- If the `BurnAfterRead` flag is set, the container is deleted immediately after the first download by the recipient.

#### 2.2.2. ArticleCapsule (Type 0x10)

Purpose: Publications, news, articles with verifiable authorship.

| Field | Size | Description |
|:---|:---|:---|
| `version` | 1 byte | Format version (0x01) |
| `flags` | 2 bytes | Flags: Public(0), Paywalled(1), Versioned(2), Retracted(3) |
| `article_id` | 32 bytes | Unique article ID (hash of first version) |
| `author_did` | 32 bytes | Public DID of the author |
| `author_signature` | 64 bytes | Author's signature over `payload_hash` |
| `created_at` | 8 bytes | UNIX creation timestamp |
| `license` | 1 byte | License code (CC0, CC-BY, Copyright, etc.) |
| `language` | 2 bytes | ISO 639-1 language code |
| `title` | variable (max 256 bytes) | Title (plaintext) |
| `tags` | variable | Tag list (JSON array) |
| `prev_version_id` | 32 bytes (opt.) | Reference to previous version |
| `references` | variable | List of cited article hashes |
| `payload_hash` | 32 bytes | SHA-256 of content |
| `encrypted_payload` | variable | Content (if Paywalled) or plaintext |
| `attachments` | variable | List of MediaBlock hashes |

**Characteristics:**
- `article_id` is computed as `SHA-256(author_did + created_at + payload_hash)`.
- When updating an article, a NEW container is created with its `prev_version_id` field pointing to the old `article_id`.

#### 2.2.3. MediaBlock (Type 0x11)

Purpose: Images, video, documents, audio.

| Field | Size | Description |
|:---|:---|:---|
| `version` | 1 byte | Format version |
| `media_type` | 1 byte | Type: Image(0), Video(1), Audio(2), Document(3) |
| `mime_type` | variable | MIME type (e.g., "image/jpeg") |
| `content_hash` | 32 bytes | SHA-256 of content |
| `size` | 8 bytes | Size in bytes |
| `encryption_key_id` | 32 bytes (opt.) | Key ID for decryption (if encrypted) |
| `chunks` | variable | List of chunk hashes (for large files) |
| `data` | variable | Binary data (or chunk references) |

**Characteristics:**
- Large files (> 4 MB) MUST be split into 1 MB chunks.
- MediaBlock is addressed by `content_hash`.
- The same MediaBlock may be used in multiple ArticleCapsules (deduplication).

#### 2.2.4. UserPod (Type 0x20)

Purpose: Personal storage for user profile, keys, and contacts.

| Field | Size | Description |
|:---|:---|:---|
| `version` | 1 byte | Format version |
| `owner_did` | 32 bytes | Owner's DID |
| `created_at` | 8 bytes | UNIX creation timestamp |
| `updated_at` | 8 bytes | UNIX last update timestamp |
| `display_name` | variable | Display name (encrypted) |
| `avatar_hash` | 32 bytes (opt.) | MediaBlock hash of avatar |
| `contacts` | variable | Encrypted contact list (DID + nickname) |
| `groups` | variable | Encrypted group list |
| `preferences` | variable | User settings (JSON, encrypted) |
| `public_key` | 32 bytes | Curve25519 public key |
| `signing_key` | 32 bytes | Ed25519 public key for signatures |
| `signature` | 64 bytes | Owner's signature over all fields |

**Characteristics:**
- UserPod is stored on a Parking Node and synchronized across the owner's devices.
- When changing Parking Nodes, the owner transfers the UserPod and updates the DHT record.

#### 2.2.5. DIDDocument (Type 0x30)

Purpose: Public document describing a user's identifier and interaction methods.

| Field | Size | Description |
|:---|:---|:---|
| `version` | 1 byte | Format version |
| `did` | 32 bytes | The identifier itself |
| `controller` | 32 bytes | Controller's DID (usually equal to `did`) |
| `created` | 8 bytes | UNIX creation timestamp |
| `updated` | 8 bytes | UNIX update timestamp |
| `public_keys` | variable | Array of public keys (type, value, purpose) |
| `services` | variable | Array of services (type, endpoint) |
| `proof` | 64 bytes | Controller's signature |

**Example Services structure:**
```json
[
  {
    "type": "ParkingNode",
    "endpoint": "https://parking.example.com/v1/inbox/{did}",
    "priority": 1
  },
  {
    "type": "DepotNode",
    "endpoint": "https://depot.example.org/v1/store",
    "priority": 2
  }
]
```

---

## 3. Identity and Keys

### 3.1. DID Format

A DID in CSMP has the following format:

```
did:csmp:<network-id>:<public-key-hash>
```

Where:
- `network-id` — Network identifier (e.g., `mainnet`, `testnet`, or genesis block hash for isolated networks).
- `public-key-hash` — SHA-256 of the Ed25519 public key, encoded in Base58.

**Example:** `did:csmp:mainnet:7MxfG...9QwX`

### 3.2. Key Generation

A user generates TWO key pairs upon account creation:

1. **Encryption Key Pair (Curve25519):**
   - Used for E2EE content encryption.
   - Private key NEVER leaves the device.

2. **Signing Key Pair (Ed25519):**
   - Used for container signatures.
   - Private key NEVER leaves the device.

### 3.3. Key Rotation

Upon compromise or scheduled key change:

1. User generates new keys.
2. Creates a new DIDDocument with the new keys and a reference to the old DID.
3. Publishes a `KeyRotationCertificate` (Type 0x31), signed with the OLD key.
4. The network accepts the new key if the certificate is valid.

### 3.4. Key Revocation

Upon device theft:

1. User creates a `RevocationCertificate` (Type 0x32) from a backup device.
2. The certificate is published to the DHT and all known Parking Nodes.
3. Nodes MUST reject containers signed with the revoked key if their timestamp is after the revocation time.

---

## 4. Cryptographic Primitives

### 4.1. Hashing

| Algorithm | Purpose |
|:---|:---|
| **SHA-256** | Content hashing, container identifiers |
| **BLAKE3** | Optional for high-performance systems |

### 4.2. Encryption

| Algorithm | Purpose |
|:---|:---|
| **XChaCha20-Poly1305** | Symmetric payload encryption |
| **X25519** | Key exchange for E2EE |

### 4.3. Signatures

| Algorithm | Purpose |
|:---|:---|
| **Ed25519** | Container and DIDDocument signatures |

### 4.4. Double Ratchet Protocol (for MessageCapsule)

An adapted Signal Double Ratchet protocol is used for private and group chats:

1. **Initial Key Exchange:** X3DH (Extended Triple Diffie-Hellman).
2. **Message Keys:** Each message is encrypted with a unique symmetric key.
3. **Perfect Forward Secrecy:** Compromise of long-term keys does not reveal past messages.

---

## 5. Container Format (Binary Structure)

### 5.1. General Structure

All containers use a unified binary format with TLV (Type-Length-Value) encoding for extensibility.

```
+----------------+----------------+----------------+----------------+
| Magic (4 bytes)| Version (1 byte)| Type (1 byte)  | Flags (2 bytes)|
+----------------+----------------+----------------+----------------+
| Container ID (32 bytes)                                       |
+----------------------------------------------------------------+
| Timestamp (8 bytes)                                            |
+----------------------------------------------------------------+
| TTL (4 bytes)  | Reserved (4 bytes)                            |
+----------------+------------------------------------------------+
| Header Length  | Header (TLV-encoded)                          |
+----------------+------------------------------------------------+
| Payload Length | Payload (variable)                            |
+----------------+------------------------------------------------+
| Signature (64 bytes)                                           |
+----------------------------------------------------------------+
```

**Magic Number:** `0x43 0x53 0x4D 0x50` ("CSMP" in ASCII)

### 5.2. Header TLV Encoding

Each header field is encoded as:

```
+--------+--------+----------------+
| Type   | Length | Value          |
| (2 bytes)| (2 bytes)| (Length bytes)|
+--------+--------+----------------+
```

**Reserved Field Types:**

| Type ID | Name | Description |
|:---|:---|:---|
| 0x0001 | `sender_did` | Sender's DID |
| 0x0002 | `recipient_did` | Recipient's DID |
| 0x0003 | `content_hash` | SHA-256 of content |
| 0x0004 | `content_type` | MIME type |
| 0x0005 | `created_at` | Timestamp |
| 0x0006 | `expires_at` | Expiration time |
| 0x0007 | `references` | List of hashes |
| 0x0008 | `title` | Title |
| 0x0009 | `tags` | Tags (JSON) |
| 0x000A | `prev_version` | Previous version hash |

---

## 6. Routing Layer (DHT and Discovery)

### 6.1. Kademlia-based DHT

CSMP uses a modified Kademlia protocol with a 256-bit address space.

**Key:** SHA-256 of the identifier (user DID or content hash).
**Value:** List of endpoints where the data can be found.

### 6.2. DHT Record Types

| Record Type | Key | Value | TTL |
|:---|:---|:---|:---|
| `USER_LOCATION` | SHA-256(DID) | DIDDocument | 24 hours |
| `CONTENT_LOCATION` | content_hash | List of Depot URLs | 7 days |
| `NODE_ANNOUNCE` | SHA-256(NodeID) | NodeInfo (IP, port, roles) | 1 hour |
| `REVOCATION` | SHA-256(key_id) | RevocationCertificate | 30 days |

### 6.3. Content Lookup Procedure

```
1. Client computes the content_hash of the desired file.
2. Performs Kademlia FIND_VALUE(content_hash).
3. If record found — receives list of Depot URLs.
4. Attempts download from the first available Depot.
5. If all Depots unavailable — performs FIND_NODE to locate peers with the file cached.
6. Downloads directly from peer (P2P).
```

### 6.4. DID Update on Parking Change

```
1. User moves UserPod to a new Parking Node.
2. Creates a new DIDDocument with updated services field.
3. Publishes USER_LOCATION record with new DIDDocument to DHT.
4. Old record automatically expires after 24 hours (or is explicitly removed).
```

---

## 7. Node Interaction Protocol

### 7.1. Parking Node API

Parking Nodes provide an HTTP/2 REST API (or gRPC) for the following operations:

| Method | Path | Description |
|:---|:---|:---|
| `POST` | `/v1/pods/{did}` | Upload UserPod |
| `GET` | `/v1/pods/{did}` | Retrieve UserPod |
| `POST` | `/v1/inbox/{did}` | Deliver MessageCapsule to inbox |
| `GET` | `/v1/inbox/{did}` | List pending MessageCapsules |
| `DELETE` | `/v1/inbox/{did}/{msg_id}` | Delete MessageCapsule after reading |

**Authentication:**
- Write requests (`POST`, `DELETE`) MUST be signed with the DID owner's private key.
- The signature is passed in the `X-CSMP-Signature` header.

### 7.2. Depot Node API

| Method | Path | Description |
|:---|:---|:---|
| `POST` | `/v1/store` | Store container (Article or Media) |
| `GET` | `/v1/store/{hash}` | Retrieve container by hash |
| `HEAD` | `/v1/store/{hash}` | Check container existence |
| `DELETE` | `/v1/store/{hash}` | Delete container (requires owner signature) |

### 7.3. P2P Transport (WebRTC / libp2p)

The libp2p stack is used for direct client-to-client transfer:

- **Transport:** TCP, WebSocket, WebRTC.
- **NAT Traversal:** STUN, TURN (optional, via Relay Node).
- **Protocol ID:** `/csmp/1.0.0`

**P2P Connection Establishment Procedure:**
1. Initiator sends a signaling message via the recipient's Parking Node.
2. Recipient responds with acceptance.
3. WebRTC Data Channel is established.
4. Data is transferred directly, bypassing Parking and Depot Nodes.

---

## 8. Container Lifecycle

### 8.1. MessageCapsule

```
[Creation] -> [Signing] -> [Encryption] -> [Send to recipient's Parking]
                                                    |
                                                    v
[Deletion from network] <- [TTL expired] <- [Recipient download]
```

### 8.2. ArticleCapsule

```
[Creation] -> [Signing] -> [Publication to Depot] -> [DHT Registration]
                                                          |
                                                          v
[Update] -> [New container with prev_version] <- [Peer archiving]
```

### 8.3. UserPod

```
[Creation at registration] -> [Device sync] -> [Backup]
                                                  |
                                                  v
[DHT DIDDocument update] <- [Parking change] <- [Restore]
```

---

## 9. Security Model

### 9.1. Trusted Components

| Component | Trust Level | Note |
|:---|:---|:---|
| Client Device | **Absolute** | Stores private keys |
| Parking Node | **Low** | Sees only encrypted data and routing metadata |
| Depot Node | **Low** | Stores public containers, cannot forge signatures |
| DHT Network | **Zero** | Any node may return false data (protection via signatures) |

### 9.2. Attack Vectors and Defenses

| Attack | Defense |
|:---|:---|
| In-transit content tampering | Ed25519 signature verification on client |
| Metadata analysis by Parking Node | `sender_did` encryption in MessageCapsule |
| DHT poisoning (false records) | All records signed; client verifies signature |
| DHT Sybil attack | Rate limiting per IP / PoS for validators |
| Denial of Service (DDoS) | Node-level rate limiting, Proof-of-Work for bulk requests |

### 9.3. Content Moderation

CSMP **does not provide** centralized moderation. Instead:

1. **Web of Trust:** Users subscribe to filters from trusted moderators.
2. **Defederation:** Parking Nodes may sever connections with other Parking Nodes that distribute spam.
3. **Retraction:** Authors may publish a retraction, which clients MUST display when opening the original article.

---

## 10. Extensions and Future Versions

### 10.1. Reserved Container Types (for future use)

| Type ID | Purpose |
|:---|:---|
| 0x40-0x4F | Financial transactions (payments, subscriptions) |
| 0x50-0x5F | Smart contracts and DAO voting |
| 0x60-0x6F | IoT telemetry |
| 0x70-0x7F | Video calls (signaling) |

### 10.2. Optional Modules

| Module | Description |
|:---|:---|
| **TSA (Timestamp Authority)** | Decentralized accurate time service for legally significant documents |
| **Payment Channels** | Micropayments for access to Paywalled containers |
| **Federation Bridge** | Gateways for compatibility with Matrix, ActivityPub, Email |

### 10.3. Protocol Versioning

- Major versions (1.x, 2.x): Incompatible format changes.
- Minor versions (1.1, 1.2): Backward-compatible extensions.
- The version number is transmitted in the `version` field of each container.

---

## Appendix A. Example DIDDocument (JSON Representation)

```json
{
  "@context": "https://csmp.org/did/v1",
  "id": "did:csmp:mainnet:7MxfGp8...9QwX",
  "controller": "did:csmp:mainnet:7MxfGp8...9QwX",
  "created": "2024-01-15T10:30:00Z",
  "updated": "2024-01-15T10:30:00Z",
  "verificationMethod": [
    {
      "id": "#signing-key",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:csmp:mainnet:7MxfGp8...9QwX",
      "publicKeyMultibase": "z6MkhaXgBZDvotDkL..."
    },
    {
      "id": "#encryption-key",
      "type": "X25519KeyAgreementKey2020",
      "controller": "did:csmp:mainnet:7MxfGp8...9QwX",
      "publicKeyMultibase": "z6LSbXfBZDvotDkL..."
    }
  ],
  "service": [
    {
      "id": "#parking",
      "type": "ParkingNode",
      "serviceEndpoint": "https://parking.example.com/v1/inbox/did:csmp:mainnet:7MxfGp8...9QwX"
    },
    {
      "id": "#depot",
      "type": "DepotNode",
      "serviceEndpoint": "https://depot.example.org/v1/store"
    }
  ],
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2024-01-15T10:30:00Z",
    "verificationMethod": "#signing-key",
    "proofValue": "z5LgmF...8QxY"
  }
}
```

---

## Appendix B. Recommended Constants

| Parameter | Value | Rationale |
|:---|:---|:---|
| `DEFAULT_TTL_MESSAGE` | 7 days | Sufficient for offline recipient delivery |
| `MAX_MESSAGE_SIZE` | 1 MB | Limit for MessageCapsule |
| `MAX_MEDIA_SIZE` | 4 GB | Via chunking |
| `CHUNK_SIZE` | 1 MB | Optimal for P2P transfer |
| `DHT_REFRESH_INTERVAL` | 1 hour | Record refresh frequency |
| `DHT_REPLICATION_FACTOR` | 20 | Number of nodes storing a record copy |
| `PARKING_RETENTION_DAYS` | 30 | Maximum storage time for unread messages |

---

## Document Status

**Version:** 1.0-draft
**Date:** 2026-04-19
**Authors:** CSMP Community
**License:** Creative Commons Attribution-ShareAlike 4.0 International

This specification is a draft and is open for comments and suggestions. Protocol implementations SHOULD follow Postel's Law: "Be conservative in what you send, be liberal in what you accept" to ensure maximum compatibility.
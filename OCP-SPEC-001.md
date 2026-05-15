# OpenCall Protocol (OCP) Specification
## Version 1.0 — Draft RFC

```
Document:    OCP-SPEC-001
Version:     1.0.0
Status:      Draft
Created:     2026
License:     CC0 1.0 Universal (Public Domain)
Repository:  github.com/opencall/ocp-spec
```

---

## Abstract

The OpenCall Protocol (OCP) is an open, decentralized, end-to-end encrypted 
communication protocol for voice calls, video calls, and messaging between 
any two devices on earth. It requires no central authority, no carrier 
agreement, no phone number, and no ongoing cost to operate. It reaches 
legacy phone numbers through a volunteer bridge network. It is designed to 
replace the SS7-based global telephone network with a protocol that is 
mathematically secure, economically free, and politically uncensorable.

---

## Table of Contents

1. Introduction and Goals
2. Terminology
3. Architecture Overview
4. Identity Layer
5. Discovery Layer (DHT)
6. Transport Layer
7. Security Layer
8. Message Format
9. Message Types
10. Call Flow
11. Bridge Protocol
12. Node Types and Responsibilities
13. Error Handling
14. Implementation Requirements
15. Security Considerations
16. Implementation Plan
17. Reference Implementation Guide
18. Appendix A — Complete Message Schema
19. Appendix B — Cryptographic Primitives
20. Appendix C — Test Vectors

---

## 1. Introduction and Goals

### 1.1 The Problem

The global telephone network was designed in 1975. It charges per minute
for international calls despite the fact that the underlying infrastructure
— fiber optic cables and radio towers — is already paid for. The charges
exist purely because of commercial agreements between carriers, not because
of any technical necessity.

Existing alternatives (WhatsApp, Signal, Telegram) solve the cost problem
but introduce new dependencies:

- They require central servers controlled by companies
- They cannot reach phones that have not installed their app
- They are subject to government orders and company policy changes
- They require phone numbers tied to carrier SIM cards

### 1.2 Goals

OCP is designed with the following properties in order of priority:

```
1. DECENTRALIZED
   No central server. No company controls routing.
   The network survives the destruction of any node.

2. UNIVERSALLY REACHABLE  
   Can reach any phone on earth — not just OCP users.
   Bridge protocol connects to legacy GSM network.

3. CRYPTOGRAPHICALLY SECURE
   End-to-end encrypted. Forward secrecy. 
   No metadata leakage. Cannot be wiretapped.

4. FREE FOREVER
   Zero cost to use. Zero cost to run a node.
   Economically indestructible.

5. SELF SOVEREIGN IDENTITY
   Your identity is your cryptographic key.
   No company assigns or controls your identity.

6. OPEN
   Anyone implements it. No permission needed.
   No patents. No licensing fees. Public domain spec.

7. SIMPLE
   Any competent developer implements a client
   in under one week from this specification alone.
```

### 1.3 Non-Goals

OCP does not aim to:
- Replace all features of existing messaging apps immediately
- Provide guaranteed delivery with millisecond latency
- Support high-bandwidth video streaming (initial version)
- Provide anonymous calling (pseudonymous, not anonymous)

---

## 2. Terminology

```
TERM              DEFINITION
────────────────────────────────────────────────────────────────
OCP               OpenCall Protocol — this specification

Node              Any device running OCP software

Client            A node used by an end user to make/receive calls

Relay Node        A node that forwards encrypted messages for others

Bridge Node       A node with GSM capability that calls real phones

Storage Node      A node that stores encrypted messages for offline users

Bootstrap Node    A well-known node that helps new nodes join the DHT

DHT               Distributed Hash Table — decentralized database
                  storing the mapping of OCP addresses to IP addresses

OCP Address       A cryptographic identifier: ocp:<hex-encoded-hash>

Key Pair          A public/private key pair used for identity and encryption

Public Key        The shareable part of a key pair — your identity

Private Key       The secret part — never shared — proves your identity

Fingerprint       SHA-256 hash of the public key — used as OCP address

E2EE              End-to-end encryption — only sender and recipient
                  can read the content

Forward Secrecy   Property where compromise of long-term keys does
                  not compromise past session keys

SDP               Session Description Protocol — describes audio/video
                  parameters for WebRTC connections

ICE               Interactive Connectivity Establishment — process
                  for finding the best network path between two peers

STUN              Session Traversal Utilities for NAT — helps devices
                  discover their public IP address

TURN              Traversal Using Relays around NAT — fallback relay
                  for audio when direct connection fails

ENUM              E.164 Number URI Mapping — DNS-based lookup of
                  phone numbers to internet addresses

Bridge            The mechanism for connecting OCP calls to real
                  phone numbers via volunteer GSM devices

callId            A unique identifier for a specific call instance

sessionKey        A temporary symmetric key for one call session
```

---

## 3. Architecture Overview

### 3.1 Layer Model

```
┌────────────────────────────────────────────────────┐
│                 APPLICATION LAYER                   │
│         Voice calls, video, messaging               │
├────────────────────────────────────────────────────┤
│                  MESSAGE LAYER                      │
│     JSON messages, types, routing, addressing       │
├────────────────────────────────────────────────────┤
│                  SECURITY LAYER                     │
│    X25519 key exchange, ChaCha20-Poly1305, DTLS    │
├────────────────────────────────────────────────────┤
│                 DISCOVERY LAYER                     │
│           Kademlia DHT, ENUM, bridge registry       │
├────────────────────────────────────────────────────┤
│                 TRANSPORT LAYER                     │
│          WebSocket, WebRTC, UDP, TCP, QUIC          │
├────────────────────────────────────────────────────┤
│                  NETWORK LAYER                      │
│                    IP (v4 and v6)                   │
└────────────────────────────────────────────────────┘
```

### 3.2 Network Topology

```
                    OCP GLOBAL NETWORK

    Bootstrap Nodes (well-known entry points)
         │              │              │
         ▼              ▼              ▼
    ┌─────────┐    ┌─────────┐    ┌─────────┐
    │   DHT   │◄──►│   DHT   │◄──►│   DHT   │
    │  Node   │    │  Node   │    │  Node   │
    └────┬────┘    └────┬────┘    └────┬────┘
         │              │              │
    ┌────┘         ┌────┘         ┌────┘
    ▼              ▼              ▼
 Relay          Storage        Bridge
 Nodes          Nodes          Nodes
    │                             │
    └──────────┬──────────────────┘
               │
    ┌──────────┴──────────┐
    ▼                     ▼
 Client A             Client B
 (caller)             (callee)
    │                     │
    └─────── P2P ──────────┘
        (direct audio
         after signaling)
```

### 3.3 Call Routing Priority

```
Priority 1: Direct P2P (both on OCP, same network)
Priority 2: P2P via STUN (NAT traversal)
Priority 3: P2P via TURN relay node (firewall bypass)
Priority 4: Bridge to GSM (destination has no OCP)
Priority 5: Store and forward (destination offline)
Priority 6: ENUM SIP (number registered in ENUM)
Priority 7: Notify and invite (send SMS invitation)
```

---

## 4. Identity Layer

### 4.1 Key Generation

Every OCP node generates an identity key pair on first run.

```
Algorithm:    Ed25519 (signing)
              X25519 (key exchange, derived from Ed25519)
Key size:     256 bits
Generation:   Cryptographically secure random number generator
Storage:      Encrypted with user passphrase using Argon2id
```

**Key generation process:**

```
1. Generate 32 random bytes using OS CSPRNG
   (crypto.getRandomValues in browser,
    /dev/urandom on Linux,
    CryptGenRandom on Windows)

2. Use these bytes as Ed25519 private key seed

3. Derive Ed25519 public key from private key seed

4. Derive X25519 key pair from Ed25519 key pair
   (for Diffie-Hellman key exchange during calls)

5. Compute fingerprint:
   fingerprint = SHA-256(public_key_bytes)
   
6. Compute OCP address:
   ocp_address = "ocp:" + hex_encode(fingerprint)
```

**Example OCP address:**
```
ocp:8f3a2b9c7d1e4f6a5b2c9d8e7f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9
```

### 4.2 Key Storage

```
Private key storage format (JSON):

{
  "version": 1,
  "created": 1716789012,
  "ed25519_private": "<base64-encoded-32-bytes>",
  "ed25519_public":  "<base64-encoded-32-bytes>",
  "x25519_private":  "<base64-encoded-32-bytes>",
  "x25519_public":   "<base64-encoded-32-bytes>",
  "fingerprint":     "<hex-encoded-32-bytes>",
  "ocp_address":     "ocp:<hex-encoded-32-bytes>",
  "encrypted_with":  "argon2id",
  "salt":            "<base64-encoded-16-bytes>",
  "nonce":           "<base64-encoded-12-bytes>"
}
```

Private key bytes are encrypted with ChaCha20-Poly1305 using a key 
derived from the user's passphrase via Argon2id before storage.

### 4.3 Identity Verification

When receiving any message, the recipient MUST:

```
1. Extract sender's OCP address from message header
2. Extract sender's public key from message (first contact)
   OR retrieve cached public key (subsequent contact)
3. Verify: SHA-256(public_key) == fingerprint_from_address
4. Verify Ed25519 signature on message using public key
5. If any verification fails: REJECT message silently
   (do not send error — prevents oracle attacks)
```

### 4.4 Phone Number Binding (Optional)

A user MAY associate their phone number with their OCP address.
This is optional and does not affect core identity.

```
Phone number binding message:
{
  "type": "identity.phone_bind",
  "ocp_address": "ocp:8f3a...",
  "phone_number": "+918002057200",
  "phone_proof": "<SMS verification token>",
  "signature": "<Ed25519 signature of above fields>"
}
```

This binding is stored in the DHT and allows others to find your
OCP address by dialing your phone number.

### 4.5 Human-Readable Names

Users MAY register a human-readable name on any OCP name server:

```
Format: username@nameserver.domain
Example: rahul@opencall.net
         alice@company.com
         bob@self-hosted.home
```

Name resolution:
```
1. Split on @ character
2. Query nameserver domain's DNS for OCP TXT record:
   _ocp.opencall.net TXT "ocp:8f3a2b9c..."
3. Resolve the OCP address normally via DHT
```

Anyone can run a name server. No central registry.

---

## 5. Discovery Layer (DHT)

### 5.1 DHT Design

OCP uses a Kademlia-based DHT for decentralized address resolution.

```
Key space:    160-bit (SHA-1 of content for DHT routing,
              SHA-256 for security-sensitive operations)
              
Distance:     XOR metric (standard Kademlia)

k-bucket:     k=20 nodes per bucket (standard)

Alpha:        α=3 parallel lookups (standard)

Replication:  Store on k=20 closest nodes

Refresh:      Every 1 hour for buckets not recently used

Expiry:       Records expire after 24 hours without refresh
              (online nodes refresh their own records)
```

### 5.2 DHT Record Types

```
TYPE 1 — ADDRESS RECORD
Key:   SHA-256(ocp_address)
Value: {
  "ocp_address": "ocp:8f3a...",
  "public_key": "<base64>",
  "endpoints": [
    {"ip": "203.0.113.42", "port": 5000, "proto": "ws"},
    {"ip": "2001:db8::1",  "port": 5000, "proto": "ws"}
  ],
  "timestamp": 1716789012,
  "ttl": 86400,
  "signature": "<Ed25519 signature of above>"
}

TYPE 2 — PHONE BINDING RECORD  
Key:   SHA-256("+14165550100")
Value: {
  "phone": "+14165550100",
  "ocp_address": "ocp:8f3a...",
  "timestamp": 1716789012,
  "signature": "<Ed25519 signature>"
}

TYPE 3 — BRIDGE REGISTRY RECORD
Key:   SHA-256("bridge:" + country_code)
Value: {
  "bridges": [
    {
      "ocp_address": "ocp:2a4b...",
      "country": "CA",
      "area_codes": ["+1416", "+1647", "+1905"],
      "capacity": 10,
      "latency_ms": 45,
      "timestamp": 1716789012
    }
  ]
}

TYPE 4 — ROUTING CACHE RECORD
Key:   SHA-256("route:" + phone_number)
Value: {
  "phone": "+14165550100",
  "best_bridge": "ocp:2a4b...",
  "success_rate": 0.98,
  "avg_latency_ms": 120,
  "last_success": 1716789012
}
```

### 5.3 DHT Operations

```
STORE(key, value):
  1. Find k closest nodes to key
  2. Send STORE message to each
  3. Each node stores if within their key space

FIND(key):
  1. Start with α closest known nodes
  2. Send FIND_NODE message in parallel
  3. Iteratively get closer nodes
  4. Return value when found
  5. Timeout after 5 seconds — return NOT_FOUND

REFRESH():
  1. Every 1 hour, re-announce own records
  2. Query random keys in each k-bucket
  3. Remove unresponsive nodes from routing table
```

### 5.4 Bootstrap Process

New nodes join the network by contacting bootstrap nodes:

```
HARDCODED BOOTSTRAP NODES (initial list):
- bootstrap1.opencall.net:5000
- bootstrap2.opencall.net:5000
- bootstrap3.opencall.net:5000

(These are run by the community — 
 anyone can add their own to their client config)

JOIN PROCESS:
1. Connect to any bootstrap node
2. Send FIND_NODE for own OCP address
3. Bootstrap node returns k closest nodes it knows
4. Connect to those nodes
5. Repeat until routing table is full
6. Announce own address record to DHT
7. Node is now part of the network
```

### 5.5 ENUM Integration

Before querying the bridge registry, OCP checks ENUM:

```
ENUM QUERY PROCESS:
1. Take phone number: +14165550100
2. Reverse the digits: 0.0.1.0.5.5.5.6.1.4.1
3. Append: .e164.arpa
4. Full domain: 0.0.1.0.5.5.5.6.1.4.1.e164.arpa
5. DNS NAPTR query
6. If record exists: use returned SIP address
7. Direct SIP call — no bridge needed

NAPTR record example:
0.0.1.0.5.5.5.6.1.4.1.e164.arpa. NAPTR 
  10 10 "u" "E2U+sip" "!^.*$!sip:+14165550100@rogers.ca!" .
```

---

## 6. Transport Layer

### 6.1 Primary Transport — WebSocket

```
Default port:   5000
Protocol:       WSS (WebSocket Secure — TLS 1.3 required)
Path:           /ocp/v1
Subprotocol:    ocp-1.0

Connection:
  Client connects to: wss://node-address:5000/ocp/v1
  Server responds with: 101 Switching Protocols
  
Keepalive:
  Ping every 30 seconds
  Close connection if no pong within 10 seconds
  Reconnect with exponential backoff:
    1s, 2s, 4s, 8s, 16s, 32s, 60s (max)
```

### 6.2 Secondary Transport — QUIC

```
For mobile networks where WebSocket has high overhead:

Default port:   5001
Protocol:       QUIC (RFC 9000)
Benefits:       0-RTT connection, better mobile performance
                No head-of-line blocking
                Built-in TLS 1.3

Clients SHOULD implement QUIC for mobile optimization.
Clients MUST implement WebSocket as fallback.
```

### 6.3 Audio Transport — WebRTC

```
For actual voice/video media:

Standard:       WebRTC (W3C/IETF)
Encryption:     DTLS 1.3 (mandatory — cannot be disabled)
Audio codec:    Opus (mandatory)
                Bitrate: 6-510 kbps (adaptive)
                Default: 32 kbps for voice calls
Video codec:    VP8 or VP9 (optional, v2 feature)
ICE:            Full ICE with STUN and TURN fallback
STUN servers:   stun:stun.l.google.com:19302 (free)
                stun:stun1.l.google.com:19302 (free)
TURN:           Volunteer OCP relay nodes
```

### 6.4 NAT Traversal

```
ATTEMPT ORDER:
1. Direct UDP hole punching (ICE)
2. STUN-assisted connection
3. TURN relay through nearest OCP relay node
4. TCP fallback through relay node

Relay nodes serve as TURN servers.
Any OCP relay node MUST implement TURN.
Relay nodes cannot decrypt audio (DTLS encrypted).
```

---

## 7. Security Layer

### 7.1 Cryptographic Primitives

```
PURPOSE                  ALGORITHM            STANDARD
─────────────────────────────────────────────────────────
Identity signing         Ed25519              RFC 8032
Key exchange             X25519               RFC 7748
Message encryption       ChaCha20-Poly1305    RFC 8439
Session key derivation   HKDF-SHA-256         RFC 5869
Password hashing         Argon2id             RFC 9106
Key fingerprinting       SHA-256              FIPS 180-4
Random generation        OS CSPRNG            Platform
TLS for transport        TLS 1.3              RFC 8446
DTLS for media           DTLS 1.3             RFC 9147
```

### 7.2 Message Encryption

Every OCP message is encrypted as follows:

```
SENDER SIDE:
1. Generate ephemeral X25519 key pair for this message
   ephemeral_private, ephemeral_public = X25519.generate()

2. Perform Diffie-Hellman with recipient's public key:
   shared_secret = X25519(ephemeral_private, recipient_x25519_public)

3. Derive message key using HKDF:
   message_key = HKDF(
     salt = "OCP-MSG-v1",
     ikm  = shared_secret,
     info = sender_ocp_address + recipient_ocp_address,
     len  = 32
   )

4. Encrypt message body:
   nonce      = random 12 bytes
   ciphertext = ChaCha20-Poly1305.encrypt(
     key       = message_key,
     nonce     = nonce,
     plaintext = JSON.stringify(message_body),
     aad       = message_header_bytes
   )

5. Sign the entire encrypted message:
   signature = Ed25519.sign(
     private_key = sender_ed25519_private,
     message     = ephemeral_public + nonce + ciphertext
   )

RECIPIENT SIDE:
1. Verify signature with sender's public key
2. Perform DH: shared_secret = X25519(own_private, ephemeral_public)
3. Derive message_key using same HKDF parameters
4. Decrypt and verify AEAD tag
5. Parse JSON message body
```

### 7.3 Forward Secrecy — Double Ratchet

For ongoing conversations OCP implements the Double Ratchet Algorithm
(same as Signal Protocol):

```
SESSION ESTABLISHMENT:
1. Alice sends initial message with:
   - Her identity public key (IK_A)
   - Her ephemeral public key (EK_A)
   
2. Bob computes master secret from four DH operations:
   DH1 = X25519(IK_B_private, EK_A)
   DH2 = X25519(EK_B_private, IK_A)  
   DH3 = X25519(EK_B_private, EK_A)
   master_secret = HKDF(DH1 || DH2 || DH3)

3. Both derive identical message keys from master_secret

4. Each message ratchets the key forward:
   new_chain_key = HMAC-SHA-256(chain_key, 0x01)
   new_msg_key   = HMAC-SHA-256(chain_key, 0x02)
   
RESULT:
  Each message encrypted with unique key
  Compromise of any key does not expose past messages
  Compromise of identity key does not expose any messages
```

### 7.4 Call Session Security

```
CALL SETUP ENCRYPTION:
  SDP offer/answer encrypted as regular OCP messages
  (using message encryption above)

MEDIA ENCRYPTION:
  WebRTC DTLS-SRTP (mandatory)
  Keys negotiated in encrypted SDP
  Media encrypted peer-to-peer
  No relay node can decrypt media

CALL AUTHENTICATION:
  Before accepting audio, verify:
  1. callId was received in authenticated call.invite
  2. callId in DTLS fingerprint matches expected
  3. Reject if mismatch (prevents man-in-middle)
```

### 7.5 Metadata Protection

```
WHAT IS HIDDEN:
  Message content (encrypted)
  Sender real identity (pseudonymous OCP address)
  Recipient real identity (pseudonymous OCP address)
  Timing correlation (messages sent through multiple hops)

WHAT IS VISIBLE TO RELAY NODES:
  Encrypted blob (unreadable)
  Routing hint (OCP address hash — not real identity)
  Message size (padded to fixed sizes to prevent analysis)
  
MESSAGE PADDING:
  All messages padded to nearest power of 2 bytes:
  < 256 bytes    → pad to 256
  256-512 bytes  → pad to 512
  512-1024 bytes → pad to 1024
  > 1024 bytes   → pad to nearest 1024 multiple
```

---

## 8. Message Format

### 8.1 Message Envelope

Every OCP message has this structure:

```json
{
  "ocp":       "1.0",
  "id":        "<uuid-v4>",
  "timestamp": 1716789012,
  "to":        "ocp:8f3a2b9c7d1e4f6a...",
  "from":      "ocp:2a4b6c8d1e3f5a7b...",
  "type":      "<message-type>",
  "ephemeral": "<base64-encoded-x25519-public-key>",
  "nonce":     "<base64-encoded-12-bytes>",
  "body":      "<base64-encoded-encrypted-body>",
  "signature": "<base64-encoded-ed25519-signature>",
  "padding":   "<base64-encoded-random-padding>"
}
```

### 8.2 Field Definitions

```
FIELD       TYPE    REQUIRED  DESCRIPTION
──────────────────────────────────────────────────────────────
ocp         string  YES       Protocol version "1.0"
id          string  YES       UUID v4, unique per message
timestamp   number  YES       Unix timestamp seconds UTC
to          string  YES       Recipient OCP address
from        string  YES       Sender OCP address  
type        string  YES       Message type (see section 9)
ephemeral   string  YES       Base64 X25519 ephemeral public key
nonce       string  YES       Base64 12-byte ChaCha20 nonce
body        string  YES       Base64 encrypted JSON body
signature   string  YES       Base64 Ed25519 signature
padding     string  YES       Base64 random bytes for size padding
```

### 8.3 Message ID

```
Format: UUID v4
Example: "550e8400-e29b-41d4-a716-446655440000"
Purpose: Deduplication (relay nodes track seen IDs)
TTL:     Nodes remember message IDs for 1 hour
         Duplicates silently dropped
```

### 8.4 Timestamp Validation

```
Recipients MUST reject messages where:
  abs(message.timestamp - current_time) > 300 seconds

This prevents replay attacks.
5 minute window allows for clock skew.
```

---

## 9. Message Types

### 9.1 Call Messages

#### call.invite
Initiates a call.

```json
{
  "callId":    "call_1716789012_a3f2b1",
  "sdp":       "<WebRTC SDP offer string>",
  "video":     false,
  "caller": {
    "name":        "Rahul Kumar",
    "ocp_address": "ocp:2a4b6c...",
    "public_key":  "<base64>"
  }
}
```

#### call.ring
Confirms the call is ringing at destination.

```json
{
  "callId": "call_1716789012_a3f2b1",
  "status": "ringing"
}
```

#### call.answer
Accepts the call.

```json
{
  "callId": "call_1716789012_a3f2b1",
  "sdp":    "<WebRTC SDP answer string>"
}
```

#### call.reject
Declines the call.

```json
{
  "callId": "call_1716789012_a3f2b1",
  "reason": "declined"
}
```

Valid reasons: `declined`, `busy`, `unavailable`

#### call.end
Terminates an active call.

```json
{
  "callId":   "call_1716789012_a3f2b1",
  "duration": 312
}
```

#### call.ice
Exchanges ICE candidates for WebRTC.

```json
{
  "callId":    "call_1716789012_a3f2b1",
  "candidate": {
    "sdpMid":        "audio",
    "sdpMLineIndex": 0,
    "candidate":     "candidate:1 1 UDP 2130706431 192.168.1.1 5000 typ host"
  }
}
```

#### call.hold
Puts call on hold.

```json
{
  "callId": "call_1716789012_a3f2b1",
  "held":   true
}
```

### 9.2 Message Types (Text)

#### message.send
Sends a text message.

```json
{
  "messageId": "msg_1716789012_b4c3d2",
  "text":      "Hello from OCP",
  "thread":    null,
  "expires":   null
}
```

#### message.deliver
Confirms delivery.

```json
{
  "messageId": "msg_1716789012_b4c3d2",
  "status":    "delivered",
  "timestamp": 1716789015
}
```

#### message.read
Confirms read.

```json
{
  "messageId": "msg_1716789012_b4c3d2",
  "timestamp": 1716789020
}
```

### 9.3 Presence Messages

#### presence.update
Announces availability.

```json
{
  "status":    "online",
  "last_seen": 1716789012,
  "device":    "mobile"
}
```

Valid statuses: `online`, `away`, `busy`, `offline`

### 9.4 Identity Messages

#### identity.announce
Announces public key to the network.

```json
{
  "ocp_address": "ocp:8f3a...",
  "public_key":  "<base64-ed25519-public-key>",
  "x25519_key":  "<base64-x25519-public-key>",
  "endpoints": [
    {"ip": "203.0.113.42", "port": 5000, "proto": "wss"}
  ],
  "timestamp": 1716789012
}
```

#### identity.phone_bind
Binds phone number to OCP address.

```json
{
  "ocp_address":  "ocp:8f3a...",
  "phone_number": "+918002057200",
  "proof_token":  "<SMS verification token>",
  "timestamp":    1716789012
}
```

### 9.5 Bridge Messages

#### bridge.request
Requests a bridge node to dial a phone number.

```json
{
  "callId":      "call_1716789012_a3f2b1",
  "dial_number": "+14165550100",
  "caller_ocp":  "ocp:2a4b6c...",
  "sdp_offer":   "<WebRTC SDP offer>"
}
```

#### bridge.accepted
Bridge confirms it will dial.

```json
{
  "callId":    "call_1716789012_a3f2b1",
  "bridge_id": "ocp:bridge123...",
  "status":    "dialing"
}
```

#### bridge.connected
Bridge confirms GSM call connected.

```json
{
  "callId":     "call_1716789012_a3f2b1",
  "sdp_answer": "<WebRTC SDP answer>",
  "status":     "connected"
}
```

#### bridge.failed
Bridge could not connect.

```json
{
  "callId": "call_1716789012_a3f2b1",
  "reason": "no_answer",
  "status": "failed"
}
```

Valid reasons: `no_answer`, `busy`, `invalid_number`,
`permission_denied`, `network_error`

### 9.6 Node Messages

#### node.ping
Keepalive ping.

```json
{
  "timestamp": 1716789012
}
```

#### node.pong
Ping response.

```json
{
  "timestamp":      1716789012,
  "echo_timestamp": 1716789011
}
```

#### node.announce
Node announces itself to network.

```json
{
  "ocp_address": "ocp:node123...",
  "node_type":   ["relay", "storage"],
  "capacity":    100,
  "version":     "1.0.0",
  "uptime":      86400,
  "endpoints": [
    {"ip": "203.0.113.42", "port": 5000, "proto": "wss"}
  ]
}
```

---

## 10. Call Flow

### 10.1 OCP-to-OCP Direct Call

```
ALICE (ocp:aa...)              SERVER/DHT             BOB (ocp:bb...)
     │                              │                       │
     │──── DHT lookup(ocp:bb) ─────►│                       │
     │◄─── Bob's IP: 1.2.3.4 ──────│                       │
     │                              │                       │
     │──── call.invite ─────────────────────────────────────►│
     │     {callId, sdp_offer}      │                       │
     │                              │                   [phone rings]
     │◄─── call.ring ───────────────────────────────────────│
     │     {callId, "ringing"}      │                       │
     │                              │                   [Bob answers]
     │◄─── call.answer ─────────────────────────────────────│
     │     {callId, sdp_answer}     │                       │
     │                              │                       │
     │──── call.ice ────────────────────────────────────────►│
     │◄─── call.ice ────────────────────────────────────────│
     │                              │                       │
     │◄════════════ WebRTC P2P Audio (DTLS-SRTP) ══════════►│
     │                              │                       │
     │──── call.end ────────────────────────────────────────►│
     │     {callId, duration}       │                       │
```

### 10.2 OCP-to-Phone Bridge Call

```
ALICE (ocp:aa...)        SIGNAL SERVER        BRIDGE (ocp:br...)   PHONE (+1416...)
     │                        │                     │                    │
     │── DHT lookup(+1416) ──►│                     │                    │
     │◄─ bridge: ocp:br... ───│                     │                    │
     │                        │                     │                    │
     │── bridge.request ───────────────────────────►│                    │
     │   {callId, +14165550100, sdp_offer}          │                    │
     │                        │                     │── GSM CALL ────────►│
     │◄─ bridge.accepted ──────────────────────────│                    │
     │                        │                     │               [phone rings]
     │                        │                     │◄─ answered ─────────│
     │◄─ bridge.connected ─────────────────────────│                    │
     │   {callId, sdp_answer} │                     │                    │
     │                        │                     │                    │
     │◄═══════ WebRTC ════════════════════════════►│                    │
     │         P2P audio      │              [audio bridged to GSM call] │
     │         (encrypted)    │                     │                    │
     │                        │                     │◄═══ GSM voice ════►│
     │                        │                     │                    │
     │── call.end ─────────────────────────────────►│                    │
     │                        │                     │── GSM hangup ──────►│
```

### 10.3 Offline Message Storage

```
ALICE                    STORAGE NODE              BOB (offline)
  │                           │                        │
  │── message.send ──────────►│                        │
  │   {encrypted for Bob}     │                        │
  │                           │── stores encrypted ─────│
  │◄─ message.deliver ────────│   message              │
  │   {status: "stored"}      │                        │
  │                           │                    [Bob comes online]
  │                           │◄─ DHT announce ─────────│
  │                           │   Bob's new IP          │
  │                           │── delivers stored ──────►│
  │                           │   messages              │
  │                           │                    [Bob decrypts]
  │◄─────────────────────── message.read ───────────────│
```

---

## 11. Bridge Protocol

### 11.1 Bridge Node Requirements

A bridge node MUST:
- Be an Android device, iOS device, or computer with GSM modem
- Have an active SIM with calling capability
- Run OCP bridge software continuously
- Have reliable internet connection
- Register in DHT bridge registry with area codes it can serve
- Report capacity (max simultaneous calls)

### 11.2 Bridge Registration

Bridge nodes register themselves every hour:

```json
DHT key: SHA-256("bridge:CA")
DHT value: {
  "bridges": [
    {
      "ocp_address": "ocp:bridge123...",
      "country":     "CA",
      "area_codes":  ["+1416", "+1647", "+1905", "+1289"],
      "capacity":    5,
      "active_calls": 1,
      "success_rate": 0.97,
      "avg_setup_ms": 3200,
      "timestamp":   1716789012,
      "signature":   "<Ed25519 signature>"
    }
  ]
}
```

### 11.3 Bridge Selection Algorithm

When selecting a bridge for a call to +14165550100:

```
1. Extract country and area code: CA, +1416

2. Query DHT for "bridge:CA"

3. Filter bridges by area code match:
   bridges_exact = [b for b in bridges if "+1416" in b.area_codes]

4. If none: filter by country only:
   bridges_country = [b for b in bridges if b.country == "CA"]

5. If none: filter by continent:
   bridges_continent = [b for b in bridges if b.continent == "NA"]

6. If none: use any available bridge

7. Score remaining bridges:
   score = (success_rate * 0.5) + 
           (1/avg_setup_ms * 0.3) + 
           ((capacity - active_calls) / capacity * 0.2)

8. Select highest scoring bridge

9. If bridge fails: mark as failed, try next highest score
```

### 11.4 Bridge Audio Bridging

The bridge creates two audio paths:

```
OCP CALLER ◄════ WebRTC (DTLS-SRTP) ════► BRIDGE DEVICE
                                                │
                                           GSM CALL
                                                │
                                          REAL PHONE

Bridge audio processing:
1. Capture WebRTC audio from OCP caller (decoded Opus)
2. Play through device speaker or inject into GSM call audio
3. Capture GSM call audio from microphone
4. Encode as Opus
5. Send to OCP caller via WebRTC

Audio routing on Android:
  AudioManager.MODE_IN_CALL
  Microphone captures GSM call audio
  Speaker injects OCP caller audio
  (or use TelecomManager for cleaner bridging)
```

---

## 12. Node Types and Responsibilities

### 12.1 Client Node

Minimum implementation. End user device.

```
MUST implement:
  ✓ Key generation and storage
  ✓ DHT queries (not necessarily hosting)
  ✓ Sending/receiving all call message types
  ✓ WebRTC audio
  ✓ ChaCha20-Poly1305 message encryption
  ✓ Ed25519 signing and verification
  ✓ Double Ratchet session management

SHOULD implement:
  ✓ STUN/TURN for NAT traversal
  ✓ Store and forward for offline messages
  ✓ ENUM lookup before bridge request

MAY implement:
  ○ DHT hosting (helps the network)
  ○ Relay functionality
  ○ Bridge functionality (if has GSM)
```

### 12.2 Relay Node

Forwards messages and serves as TURN server.

```
MUST implement:
  ✓ All client node requirements
  ✓ DHT hosting (store and answer queries)
  ✓ Message forwarding (with deduplication)
  ✓ TURN server functionality for WebRTC
  ✓ node.announce every 10 minutes
  ✓ Message ID deduplication (1 hour window)
  ✓ Rate limiting (prevent abuse)

Resource requirements:
  Minimum: 1 CPU core, 512MB RAM, 10GB disk
  Recommended: 2 CPU cores, 1GB RAM, 50GB disk
  Bandwidth: minimum 10 Mbps symmetric
```

### 12.3 Storage Node

Stores encrypted messages for offline users.

```
MUST implement:
  ✓ All relay node requirements
  ✓ Encrypted message storage
  ✓ Message expiry (default 7 days)
  ✓ Delivery on recipient reconnect
  ✓ Storage quota enforcement

Storage format:
  Key:   SHA-256(recipient_ocp_address + message_id)
  Value: encrypted message envelope (binary)
  TTL:   604800 seconds (7 days)
```

### 12.4 Bridge Node

Connects OCP to real phone numbers.

```
MUST implement:
  ✓ All client node requirements
  ✓ Bridge registry in DHT
  ✓ bridge.request handling
  ✓ GSM call initiation
  ✓ Audio bridging (WebRTC ↔ GSM)
  ✓ Capacity reporting
  ✓ Failure reporting

MUST NOT:
  ✗ Initiate calls without explicit bridge.request
  ✗ Store any information about calls made
  ✗ Record audio
  ✗ Accept bridge.request for numbers outside declared area codes
```

### 12.5 Bootstrap Node

Entry point for new nodes joining the network.

```
MUST implement:
  ✓ All relay node requirements
  ✓ High availability (target 99.9% uptime)
  ✓ Geographic distribution
  ✓ DDoS mitigation
  ✓ Rate limiting new node joins

Bootstrap nodes are run by the OCP community.
Anyone can run one and submit their address
to be included in client default lists via
GitHub pull request to ocp-spec repository.
```

---

## 13. Error Handling

### 13.1 Error Message Format

```json
{
  "type":    "error",
  "code":    "ERR_004",
  "message": "Call ID not found",
  "callId":  "call_1716789012_a3f2b1"
}
```

### 13.2 Error Codes

```
CODE     MEANING                         ACTION
────────────────────────────────────────────────────────────
ERR_001  Invalid message format          Drop message silently
ERR_002  Signature verification failed   Drop message silently
ERR_003  Message too old (replay)        Drop message silently
ERR_004  Call ID not found               Send error to caller
ERR_005  Already in call (busy)          Send call.reject busy
ERR_006  Microphone unavailable          Send call.reject unavailable
ERR_007  No bridge available             Notify caller
ERR_008  Bridge GSM call failed          Send bridge.failed
ERR_009  DHT lookup timeout              Retry 3x then fail
ERR_010  Decryption failed               Drop message silently
ERR_011  Rate limit exceeded             Close connection
ERR_012  Protocol version mismatch       Send version error
ERR_013  Storage quota exceeded          Refuse storage
ERR_014  Invalid OCP address format      Drop message silently
ERR_015  Recipient not found in DHT      Notify caller
```

### 13.3 Retry Policy

```
OPERATION           RETRIES   BACKOFF       TIMEOUT
─────────────────────────────────────────────────────────
DHT lookup          3         1s, 2s, 4s    10s total
Direct connection   2         2s, 4s        8s total
Bridge request      3         5s, 10s, 20s  45s total
Message delivery    5         1s,2s,4s,8s   30s total
Bootstrap connect   ∞         1s→60s(max)   Never give up
```

---

## 14. Implementation Requirements

### 14.1 Mandatory Features (MUST)

All OCP implementations MUST:

```
1. Generate Ed25519 + X25519 key pairs on first run
2. Implement ChaCha20-Poly1305 message encryption
3. Implement Ed25519 signing and verification
4. Implement Double Ratchet for session key management
5. Implement Kademlia DHT queries
6. Connect to at least 3 bootstrap nodes
7. Announce own address to DHT on startup
8. Implement all call.* message types
9. Implement WebRTC with DTLS-SRTP
10. Pad all messages to power-of-2 sizes
11. Reject messages older than 300 seconds
12. Deduplicate messages by ID (1 hour window)
13. Implement STUN for NAT traversal
14. Implement TLS 1.3 for all connections
15. Never store unencrypted private keys
```

### 14.2 Recommended Features (SHOULD)

```
1. Implement QUIC transport for mobile efficiency
2. Implement ENUM lookup before bridge requests
3. Implement offline message delivery
4. Implement TURN relay for NAT traversal
5. Cache DHT routing table across restarts
6. Implement bridge selection algorithm
7. Implement route caching
8. Contribute relay capacity to network
```

### 14.3 Optional Features (MAY)

```
1. Human-readable name server
2. Contact list management
3. Group calls (defined in OCP v1.1)
4. File transfer (defined in OCP v1.2)
5. Video calls (defined in OCP v1.1)
6. Message reactions
7. Disappearing messages
```

### 14.4 Version Negotiation

```
OCP version field in every message: "ocp": "1.0"

If receiving a message with unknown version:
  - Parse fields known from own version
  - Ignore unknown fields
  - Respond with own version

Version format: MAJOR.MINOR
  MAJOR: breaking changes
  MINOR: backward-compatible additions
```

---

## 15. Security Considerations

### 15.1 Threat Model

```
THREATS OCP IS DESIGNED TO RESIST:

1. PASSIVE SURVEILLANCE
   Threat: Government or ISP recording all traffic
   Defense: All messages encrypted with ChaCha20-Poly1305
            Audio encrypted with DTLS-SRTP
            Relay nodes cannot read content
   
2. ACTIVE INTERCEPTION (man in the middle)
   Threat: Attacker intercepts and modifies messages
   Defense: Ed25519 signatures on every message
            DTLS fingerprint verification in SDP
            Any modification detected and rejected
   
3. REPLAY ATTACKS
   Threat: Attacker replays old messages
   Defense: Timestamp validation (5 minute window)
            Message ID deduplication
            Double Ratchet (replayed messages use stale keys)
   
4. IDENTITY SPOOFING
   Threat: Attacker claims to be someone else
   Defense: OCP address = SHA-256(public_key)
            Cannot claim address without private key
            All messages signed with Ed25519
   
5. NETWORK TAKEDOWN
   Threat: Government shuts down OCP nodes
   Defense: Fully decentralized — no central node
            Traffic reroutes around failed nodes
            New bootstrap nodes added via GitHub PR
   
6. SYBIL ATTACK
   Threat: Attacker runs many nodes to control DHT
   Defense: Proof-of-work for node registration (light)
            Reputation system based on uptime
            Multiple parallel DHT lookups
   
7. DENIAL OF SERVICE
   Threat: Flood node with messages
   Defense: Rate limiting per IP
            Message size limits (max 64KB)
            Connection limits per IP
   
8. BRIDGE ABUSE
   Threat: Use bridge nodes to make anonymous calls
   Defense: Bridge nodes declare their own policies
            Bridge can require reputation score
            Bridge records callId for abuse reporting
            (not personal data — just callId hash)
```

### 15.2 Known Limitations

```
1. TIMING ANALYSIS
   Even with padding, sophisticated traffic analysis
   may correlate call timing across nodes.
   Mitigation: Future version adds random delays.

2. BRIDGE NODE TRUST
   Bridge node knows the destination phone number
   and can hear the call audio.
   Mitigation: User selects trusted bridge nodes.
               Future: multiple bridge hops.

3. BOOTSTRAP NODE TRUST  
   Compromised bootstrap node could route new nodes
   to attacker-controlled DHT nodes.
   Mitigation: Multiple bootstrap nodes hardcoded.
               Any single bootstrap compromise insufficient.

4. PHONE NUMBER BINDING
   Binding phone number to OCP address links
   cryptographic identity to carrier identity.
   Mitigation: Binding is entirely optional.
               Users may use OCP without phone number.
```

### 15.3 Security Audit Requirements

Before production deployment, implementations MUST:
```
1. Pass standard test vectors (Appendix C)
2. Have cryptographic code reviewed by qualified cryptographer
3. Implement all MUST security requirements
4. Pass fuzzing tests on message parser
5. Implement memory-safe message handling
```

---

## 16. Implementation Plan

### 16.1 Phase 1 — Foundation (Months 1-2)

**Goal:** Working OCP client that can call other OCP clients.

```
WEEK 1-2: Core cryptography
  ✓ Ed25519 key generation and storage
  ✓ X25519 key exchange
  ✓ ChaCha20-Poly1305 encryption/decryption
  ✓ HKDF key derivation
  ✓ SHA-256 fingerprinting
  ✓ Test against standard test vectors
  
  Libraries to use:
    JavaScript: libsodium-wrappers (audited, trusted)
    Go:         golang.org/x/crypto (standard library)
    Python:     PyNaCl (libsodium bindings)
    Rust:       dalek-cryptography (fastest)

WEEK 3-4: Identity layer
  ✓ Key pair generation on first run
  ✓ Encrypted key storage (Argon2id + ChaCha20)
  ✓ OCP address computation
  ✓ Key import/export
  ✓ Key backup (QR code of encrypted key)

WEEK 5-6: Message layer
  ✓ Message envelope creation
  ✓ Message signing
  ✓ Message encryption
  ✓ Message parsing and verification
  ✓ Message deduplication
  ✓ Timestamp validation

WEEK 7-8: Simple calling (no DHT yet)
  ✓ WebRTC integration
  ✓ STUN/TURN setup
  ✓ SDP offer/answer exchange (via signal server)
  ✓ Audio flowing
  ✓ call.* message handling
  
  At this point: works like current OpenCall
  but with proper OCP encryption
```

**Milestone:** Two OCP clients can call each other using a
temporary central signal server (not yet decentralized).

---

### 16.2 Phase 2 — Decentralization (Months 3-4)

**Goal:** Remove central server dependency.

```
WEEK 9-10: DHT implementation
  ✓ Kademlia DHT core (distance, routing table, k-buckets)
  ✓ FIND_NODE operation
  ✓ STORE operation
  ✓ Bootstrap node connection
  ✓ Own address announcement
  
  Reference: use existing Kademlia library as starting point
    JavaScript: kad (npm)
    Go:         go-libp2p-kad-dht
    Python:     kademlia (pip)

WEEK 11-12: DHT address resolution
  ✓ Look up OCP address → IP endpoint
  ✓ Store own address in DHT
  ✓ Refresh DHT records every hour
  ✓ Handle NOT_FOUND with fallbacks
  ✓ Route caching

WEEK 13-14: Deploy bootstrap nodes
  ✓ Set up 3 bootstrap nodes in different regions:
    - bootstrap1: India (cheapest: Oracle free tier)
    - bootstrap2: USA (Oracle free tier)
    - bootstrap3: Europe (Oracle free tier)
  ✓ Configure DNS: bootstrap1.opencall.net
  ✓ Test DHT formation across nodes
  ✓ Remove central signal server dependency

WEEK 15-16: Phone number binding
  ✓ SMS OTP verification
  ✓ Bind phone number to OCP address in DHT
  ✓ Look up phone number → OCP address
  ✓ ENUM lookup integration
```

**Milestone:** Two clients anywhere in the world find each other
and call with no central server involved.

---

### 16.3 Phase 3 — Bridge Network (Months 5-6)

**Goal:** Call any real phone number, not just OCP users.

```
WEEK 17-18: Bridge node protocol
  ✓ bridge.* message types
  ✓ Bridge registration in DHT
  ✓ Bridge selection algorithm
  ✓ Android bridge app (update existing OpenCall relay)
  ✓ Audio bridging WebRTC ↔ GSM

WEEK 19-20: Bridge reliability
  ✓ Bridge failure detection
  ✓ Automatic bridge failover
  ✓ Bridge reputation scoring
  ✓ Capacity management
  ✓ Rate limiting per caller

WEEK 21-22: ENUM integration
  ✓ e164.arpa DNS queries
  ✓ Direct SIP when ENUM record found
  ✓ SIP/WebRTC gateway
  ✓ Fallback chain: ENUM → bridge → invite SMS

WEEK 23-24: Bridge network growth
  ✓ Public bridge registration website
  ✓ Bridge node installer package
  ✓ Bridge node monitoring dashboard
  ✓ Automated testing of bridge health
```

**Milestone:** Caller in India can call a phone number in Canada
with no relay volunteer required if ENUM record exists,
or via bridge volunteer if available.

---

### 16.4 Phase 4 — Reliability and Scale (Months 7-9)

**Goal:** Production-quality network.

```
OFFLINE MESSAGES:
  ✓ Storage node protocol
  ✓ Encrypted message storage
  ✓ Delivery on reconnect
  ✓ 7-day storage TTL
  ✓ Storage quota enforcement

MOBILE OPTIMIZATION:
  ✓ QUIC transport implementation
  ✓ Push notifications via APNs/FCM (for wake-up only)
  ✓ Battery optimization (minimize wake locks)
  ✓ Adaptive audio bitrate

SECURITY HARDENING:
  ✓ External cryptography audit
  ✓ Fuzzing of message parser
  ✓ Penetration testing of DHT
  ✓ DDoS mitigation

MONITORING:
  ✓ Network health dashboard
  ✓ Node count tracking
  ✓ Call success rate metrics
  ✓ Latency percentile tracking
```

---

### 16.5 Phase 5 — Ecosystem (Months 10-12)

**Goal:** Open ecosystem, multiple implementations.

```
SPECIFICATION:
  ✓ Submit Internet Draft to IETF
  ✓ Community feedback period
  ✓ Revision based on feedback
  ✓ Reference test suite published

MULTIPLE IMPLEMENTATIONS:
  ✓ JavaScript reference implementation (browser)
  ✓ Go implementation (server/node)
  ✓ Android implementation (mobile)
  ✓ iOS implementation (mobile)
  ✓ Python implementation (testing)

DEVELOPER TOOLS:
  ✓ OCP SDK for each language
  ✓ Local development node
  ✓ Test network (separate from production)
  ✓ Debugging tools
  ✓ Protocol conformance test suite

DOCUMENTATION:
  ✓ Getting started guide
  ✓ API reference
  ✓ Node operator guide
  ✓ Security guide
  ✓ Contributing guide
```

---

### 16.6 Technology Stack — Reference Implementation

```
COMPONENT              TECHNOLOGY              REASON
─────────────────────────────────────────────────────────────────
Browser client         JavaScript + WebRTC     Runs everywhere
Mobile client          Kotlin (Android)        Native performance
Server/node            Go                      Fast, concurrent
Cryptography           libsodium               Audited, trusted
DHT                    Custom Kademlia         Control and simplicity
Transport              WebSocket + QUIC        Universal + efficient
Audio codec            Opus                    Best voice quality
Database               SQLite (local only)     Simple, embedded
Configuration          JSON                    Human readable
Logging                Structured JSON         Machine parseable
Testing                Jest (JS) / Go test     Standard tools
CI/CD                  GitHub Actions          Free, open
Hosting                Oracle Cloud free tier  Zero cost
DNS                    Cloudflare free tier    Zero cost
```

---

### 16.7 File Structure — Reference Implementation

```
ocp/
├── spec/
│   ├── OCP-SPEC-001.md          ← this document
│   ├── test-vectors.json        ← cryptographic test vectors
│   └── schemas/
│       ├── message.json         ← JSON schema for messages
│       └── dht-record.json      ← JSON schema for DHT records
│
├── ocp-node/                    ← Go server/relay/bootstrap
│   ├── cmd/
│   │   └── ocpd/
│   │       └── main.go          ← entry point
│   ├── internal/
│   │   ├── crypto/              ← cryptographic operations
│   │   ├── dht/                 ← Kademlia DHT
│   │   ├── transport/           ← WebSocket/QUIC
│   │   ├── bridge/              ← bridge protocol
│   │   └── storage/             ← offline message storage
│   └── go.mod
│
├── ocp-browser/                 ← JavaScript browser client
│   ├── src/
│   │   ├── crypto.js            ← libsodium wrapper
│   │   ├── identity.js          ← key management
│   │   ├── dht.js               ← DHT queries
│   │   ├── messages.js          ← message types
│   │   ├── calls.js             ← WebRTC call handling
│   │   └── ui/                  ← user interface
│   └── package.json
│
├── ocp-android/                 ← Android Kotlin client
│   └── app/src/main/
│       └── java/net/opencall/ocp/
│           ├── crypto/
│           ├── dht/
│           ├── calls/
│           └── bridge/
│
└── ocp-testnet/                 ← local development network
    ├── docker-compose.yml       ← 3 bootstrap + 2 relay nodes
    └── README.md
```

---

### 16.8 Getting To First Call — Quickstart

For a developer who wants to run OCP locally right now:

```bash
# Clone reference implementation
git clone https://github.com/opencall/ocp-node
cd ocp-node

# Start local test network (3 bootstrap nodes)
docker-compose up -d

# Generate identity
./ocpd identity generate
# Output: Your OCP address: ocp:8f3a2b9c...

# Start your node
./ocpd start --bootstrap localhost:5001

# In another terminal — generate second identity
./ocpd identity generate --keyfile alice.key
# Output: Alice OCP address: ocp:2a4b6c...

# Start Alice's node
./ocpd start --bootstrap localhost:5001 --keyfile alice.key --port 5002

# Make a call from node 1 to Alice
./ocpd call ocp:2a4b6c...

# Alice's terminal shows incoming call
# Type 'answer' to accept
```

---

## 17. Reference Implementation Guide

### 17.1 Implementing The Cryptography Layer

```javascript
// JavaScript reference using libsodium-wrappers

import sodium from 'libsodium-wrappers';

async function generateIdentity() {
  await sodium.ready;
  
  // Generate Ed25519 key pair
  const signingKeys = sodium.crypto_sign_keypair();
  
  // Convert Ed25519 to X25519 for key exchange
  const exchangePrivate = sodium.crypto_sign_ed25519_sk_to_curve25519(
    signingKeys.privateKey
  );
  const exchangePublic = sodium.crypto_sign_ed25519_pk_to_curve25519(
    signingKeys.publicKey
  );
  
  // Compute fingerprint
  const fingerprint = sodium.crypto_hash(signingKeys.publicKey)
    .slice(0, 32); // SHA-256 first 32 bytes
  
  // Compute OCP address
  const ocpAddress = 'ocp:' + 
    Buffer.from(fingerprint).toString('hex');
  
  return {
    ed25519_private: signingKeys.privateKey,
    ed25519_public:  signingKeys.publicKey,
    x25519_private:  exchangePrivate,
    x25519_public:   exchangePublic,
    fingerprint:     fingerprint,
    ocp_address:     ocpAddress
  };
}

async function encryptMessage(senderIdentity, recipientPublicKey, body) {
  await sodium.ready;
  
  // Generate ephemeral key pair
  const ephemeral = sodium.crypto_box_keypair();
  
  // Diffie-Hellman key exchange
  const sharedSecret = sodium.crypto_scalarmult(
    ephemeral.privateKey,
    recipientPublicKey  // recipient's X25519 public key
  );
  
  // Derive message key
  const messageKey = sodium.crypto_kdf_derive_from_key(
    32, 1, 'OCP-MSG-v1', sharedSecret
  );
  
  // Encrypt
  const nonce = sodium.randombytes_buf(12);
  const plaintext = new TextEncoder().encode(JSON.stringify(body));
  const ciphertext = sodium.crypto_aead_chacha20poly1305_ietf_encrypt(
    plaintext, null, null, nonce, messageKey
  );
  
  // Sign
  const toSign = new Uint8Array([
    ...ephemeral.publicKey,
    ...nonce,
    ...ciphertext
  ]);
  const signature = sodium.crypto_sign_detached(
    toSign, senderIdentity.ed25519_private
  );
  
  return {
    ephemeral:  Buffer.from(ephemeral.publicKey).toString('base64'),
    nonce:      Buffer.from(nonce).toString('base64'),
    body:       Buffer.from(ciphertext).toString('base64'),
    signature:  Buffer.from(signature).toString('base64')
  };
}
```

### 17.2 Implementing The DHT

```javascript
// Simplified Kademlia DHT implementation

const K = 20;      // k-bucket size
const ALPHA = 3;   // parallel lookups
const ID_BITS = 160; // key space size

class KademliaNode {
  constructor(nodeId) {
    this.nodeId = nodeId;  // 20-byte node ID
    this.buckets = Array(ID_BITS).fill(null).map(() => []);
    this.storage = new Map();
  }
  
  // XOR distance between two node IDs
  distance(a, b) {
    return Buffer.from(a).map((byte, i) => byte ^ b[i]);
  }
  
  // Find k closest nodes to a target
  findClosest(target, k = K) {
    const allNodes = this.buckets.flat();
    return allNodes
      .sort((a, b) => {
        const da = this.distance(a.id, target);
        const db = this.distance(b.id, target);
        return da < db ? -1 : 1;
      })
      .slice(0, k);
  }
  
  // Store a value in DHT
  async store(key, value) {
    const closest = await this.iterativeFindNode(key);
    await Promise.all(
      closest.map(node => node.rpc_store(key, value))
    );
  }
  
  // Find a value in DHT
  async findValue(key) {
    const closest = this.findClosest(key, ALPHA);
    
    for (const node of closest) {
      const result = await node.rpc_find_value(key);
      if (result.value) return result.value;
    }
    
    return null; // not found
  }
  
  // Iterative node lookup
  async iterativeFindNode(target) {
    let closest = this.findClosest(target, ALPHA);
    let visited = new Set();
    
    while (true) {
      const unvisited = closest.filter(n => !visited.has(n.id));
      if (unvisited.length === 0) break;
      
      const results = await Promise.all(
        unvisited.slice(0, ALPHA).map(node => {
          visited.add(node.id);
          return node.rpc_find_node(target);
        })
      );
      
      const newNodes = results.flat()
        .filter(n => !visited.has(n.id));
      
      closest = [...closest, ...newNodes]
        .sort((a, b) => {
          const da = this.distance(a.id, target);
          const db = this.distance(b.id, target);
          return da < db ? -1 : 1;
        })
        .slice(0, K);
    }
    
    return closest;
  }
}
```

### 17.3 Implementing The Call Flow

```javascript
// OCP Call Manager

class OCPCallManager {
  constructor(identity, dht, webrtc) {
    this.identity = identity;
    this.dht = dht;
    this.webrtc = webrtc;
    this.activeCalls = new Map();
  }
  
  async makeCall(destination) {
    // Step 1: Resolve destination
    let endpoint = null;
    
    if (destination.startsWith('ocp:')) {
      // OCP address - look up in DHT
      endpoint = await this.dht.findValue(
        sha256(destination)
      );
    } else if (destination.startsWith('+')) {
      // Phone number - check phone binding in DHT
      const binding = await this.dht.findValue(
        sha256(destination)
      );
      
      if (binding) {
        // Has OCP address - use it
        endpoint = await this.dht.findValue(
          sha256(binding.ocp_address)
        );
      } else {
        // No OCP - need bridge
        return await this.makeBridgeCall(destination);
      }
    }
    
    if (!endpoint) {
      throw new Error('Destination not found');
    }
    
    // Step 2: Create WebRTC offer
    const pc = new RTCPeerConnection(RTC_CONFIG);
    const offer = await pc.createOffer();
    await pc.setLocalDescription(offer);
    
    // Step 3: Generate call ID
    const callId = `call_${Date.now()}_${randomHex(6)}`;
    
    // Step 4: Send call.invite
    const message = {
      callId: callId,
      sdp: offer.sdp,
      video: false,
      caller: {
        name: this.identity.displayName,
        ocp_address: this.identity.ocp_address,
        public_key: base64(this.identity.ed25519_public)
      }
    };
    
    await this.sendMessage(
      endpoint.ocp_address,
      'call.invite',
      message
    );
    
    // Step 5: Wait for answer
    this.activeCalls.set(callId, {
      pc, endpoint, status: 'ringing'
    });
    
    return callId;
  }
  
  async handleIncoming(message) {
    const { callId, sdp, caller } = message.body;
    
    // Notify user
    this.emit('incoming_call', {
      callId,
      from: caller.ocp_address,
      fromName: caller.name
    });
    
    // Store pending call
    this.activeCalls.set(callId, {
      sdp_offer: sdp,
      caller: caller,
      status: 'incoming'
    });
  }
  
  async answerCall(callId) {
    const call = this.activeCalls.get(callId);
    if (!call) throw new Error('Call not found');
    
    // Create WebRTC answer
    const pc = new RTCPeerConnection(RTC_CONFIG);
    await pc.setRemoteDescription({
      type: 'offer', sdp: call.sdp_offer
    });
    const answer = await pc.createAnswer();
    await pc.setLocalDescription(answer);
    
    // Send answer
    await this.sendMessage(
      call.caller.ocp_address,
      'call.answer',
      { callId, sdp: answer.sdp }
    );
    
    call.pc = pc;
    call.status = 'connected';
  }
  
  async makeBridgeCall(phoneNumber) {
    // Find appropriate bridge
    const countryCode = phoneNumber.slice(0, 3);
    const bridges = await this.dht.findValue(
      sha256(`bridge:${countryCode}`)
    );
    
    if (!bridges || bridges.length === 0) {
      // No bridge - send invite SMS
      this.emit('no_bridge', { phoneNumber });
      return null;
    }
    
    // Select best bridge
    const bridge = this.selectBridge(bridges, phoneNumber);
    
    // Create WebRTC offer
    const pc = new RTCPeerConnection(RTC_CONFIG);
    const offer = await pc.createOffer();
    await pc.setLocalDescription(offer);
    
    const callId = `call_${Date.now()}_${randomHex(6)}`;
    
    // Send bridge request
    await this.sendMessage(
      bridge.ocp_address,
      'bridge.request',
      {
        callId,
        dial_number: phoneNumber,
        caller_ocp: this.identity.ocp_address,
        sdp_offer: offer.sdp
      }
    );
    
    this.activeCalls.set(callId, { pc, status: 'bridging' });
    return callId;
  }
  
  selectBridge(bridges, phoneNumber) {
    const areaCode = phoneNumber.slice(0, 5);
    
    return bridges
      .filter(b => b.active_calls < b.capacity)
      .sort((a, b) => {
        const scoreA = (a.success_rate * 0.5) +
          (1/a.avg_setup_ms * 0.3) +
          ((a.capacity - a.active_calls) / a.capacity * 0.2);
        const scoreB = (b.success_rate * 0.5) +
          (1/b.avg_setup_ms * 0.3) +
          ((b.capacity - b.active_calls) / b.capacity * 0.2);
        return scoreB - scoreA;
      })[0];
  }
}
```

---

## 18. Appendix A — Complete Message Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "title": "OCP Message Envelope",
  "type": "object",
  "required": ["ocp","id","timestamp","to","from",
               "type","ephemeral","nonce","body",
               "signature","padding"],
  "properties": {
    "ocp":       {"type": "string", "enum": ["1.0"]},
    "id":        {"type": "string", "pattern": "^[0-9a-f-]{36}$"},
    "timestamp": {"type": "integer", "minimum": 0},
    "to":        {"type": "string", "pattern": "^ocp:[0-9a-f]{64}$"},
    "from":      {"type": "string", "pattern": "^ocp:[0-9a-f]{64}$"},
    "type":      {"type": "string", "enum": [
                   "call.invite", "call.ring", "call.answer",
                   "call.reject", "call.end", "call.ice", "call.hold",
                   "message.send", "message.deliver", "message.read",
                   "presence.update", "identity.announce",
                   "identity.phone_bind", "bridge.request",
                   "bridge.accepted", "bridge.connected", "bridge.failed",
                   "node.ping", "node.pong", "node.announce", "error"
                 ]},
    "ephemeral": {"type": "string"},
    "nonce":     {"type": "string"},
    "body":      {"type": "string"},
    "signature": {"type": "string"},
    "padding":   {"type": "string"}
  }
}
```

---

## 19. Appendix B — Cryptographic Primitives

### B.1 Required Libraries

```
JavaScript: libsodium-wrappers 0.7.11+
            npm install libsodium-wrappers

Go:         golang.org/x/crypto (standard)
            golang.org/x/crypto/chacha20poly1305
            golang.org/x/crypto/ed25519
            filippo.io/edwards25519

Python:     PyNaCl 1.5.0+
            pip install pynacl

Rust:       ed25519-dalek 2.0+
            x25519-dalek 2.0+
            chacha20poly1305 0.10+
```

### B.2 Parameter Summary

```
Ed25519:
  Private key: 64 bytes (seed 32 bytes + public 32 bytes)
  Public key:  32 bytes
  Signature:   64 bytes
  
X25519:
  Private key: 32 bytes
  Public key:  32 bytes
  Shared secret: 32 bytes
  
ChaCha20-Poly1305:
  Key:  32 bytes
  Nonce: 12 bytes (IETF variant)
  Tag:  16 bytes (appended to ciphertext)
  
HKDF-SHA-256:
  Salt:   variable
  IKM:    32 bytes (from DH)
  Info:   variable
  Output: 32 bytes
  
Argon2id (key storage):
  Memory:      64 MB
  Iterations:  3
  Parallelism: 4
  Salt:        16 bytes (random)
  Output:      32 bytes
  
SHA-256:
  Output: 32 bytes
  Used for: fingerprints, DHT keys
```

---

## 20. Appendix C — Test Vectors

```
TEST VECTOR 1: Key Generation

Input seed (32 bytes hex):
9d61b19deffd5a60ba844af492ec2cc44449578fda7471fc537 
97e97d9d35d3

Expected Ed25519 public key (32 bytes hex):
d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af0
21a68f707511

Expected OCP address:
ocp:559aead08264d5795d3909718cdd05abd49572e84fe55590eef3
1d9e6b3f93e

TEST VECTOR 2: Message Encryption

Sender private key (hex): [32 bytes]
ab1234...

Recipient public key (hex): [32 bytes]  
cd5678...

Plaintext: {"type":"call.invite","callId":"test"}

Expected: [deterministic given fixed ephemeral key]
Ephemeral public: [32 bytes]
Nonce: [12 bytes]
Ciphertext: [variable]
Tag: [16 bytes]
Signature: [64 bytes]

TEST VECTOR 3: DHT Key Computation

OCP address: ocp:8f3a2b9c7d1e4f6a...

DHT key = SHA-256("ocp:8f3a2b9c7d1e4f6a...")
        = [32 bytes hex]
```

---

## License

This specification is released under CC0 1.0 Universal (Public Domain).
No rights reserved. Anyone may implement, modify, or build upon this
specification without permission, attribution, or royalty.

---

## Contributing

Submit improvements via GitHub pull request to:
github.com/opencall/ocp-spec

All contributions released under CC0.

---

## Authors

OpenCall Community
First published 2026

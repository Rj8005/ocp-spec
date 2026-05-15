# Changelog

All notable changes to the OpenCall Protocol specification will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Planned
- DHT-based decentralised routing
- ChaCha20-Poly1305 message encryption
- Ed25519 identity and signing
- Double Ratchet forward secrecy
- TURN server in relay nodes
- Offline message storage

---

## [1.0.0] - 2026-05-15

### Added
- Core call flow: register, call, ring, answer, reject, hangup
- WebRTC audio signaling via SDP offer/answer
- ICE candidate exchange for NAT traversal
- Bridge protocol for reaching real GSM phone numbers
- Android relay app for GSM bridge
- Health and numbers HTTP endpoints
- Relay node registration and routing
- 14 message types covering complete call lifecycle
- Error code reference
- Reference implementation in Node.js
- PWA client with full calling UI

---

[Unreleased]: https://github.com/Rj8005/opencall-server/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Rj8005/opencall-server/releases/tag/v1.0.0

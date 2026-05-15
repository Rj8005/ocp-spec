![License: CC0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg) ![Status: Draft v1.0](https://img.shields.io/badge/Status-Draft_v1.0-yellow) ![Protocol: OCP](https://img.shields.io/badge/Protocol-OCP-blue)

# OpenCall Protocol (OCP)

> The open protocol for free global phone calls.
> No carrier. No central server. No cost.

---

## What is OCP?

International voice calls cost money because of commercial agreements between carriers — not because of any technical limitation. Terminating a call to a phone number requires access to the PSTN, and that access is gated behind billing arrangements, SIP trunks, and telco infrastructure that exists to extract rent, not to provide value.

OCP replaces that stack. A caller's browser connects to an OCP signaling server over WebSocket, negotiates a session with the callee, and streams audio directly peer-to-peer via WebRTC. To reach a real phone number — a mobile or landline — the call is handed off to a volunteer bridge node that holds a SIM or VoIP line. No Twilio. No SIP trunk. No carrier agreement required by the caller.

Unlike WhatsApp or Signal, OCP is a **protocol**, not a product. There is no OCP app you must install, no OCP account you must create, and no OCP company that can shut it down. Any developer can read the spec, build a compatible client or server, and interoperate with the rest of the network.

---

## How It Works

**Browser-to-browser call (WebRTC direct)**

```
Caller browser ──WebSocket──► OCP Server ──WebSocket──► Callee browser
                                                               │
                         WebRTC audio (direct P2P) ◄──────────┘
```

**Call to a real phone number (bridge path)**

```
Caller browser ──WebSocket──► OCP Server ──WebSocket──► Bridge node
                                                               │
                                                         SIM / VoIP
                                                               │
                                                        Real phone ☎
```

The OCP server is used only for signaling (session setup). It carries no audio. Once a WebRTC connection is established, the server is out of the media path entirely.

---

## Quick Start

```bash
# 1. Clone the reference implementation
git clone https://github.com/Rj8005/opencall-server
cd opencall-server

# 2. Install dependencies and start the server
npm install && node server/server.js

# 3. Open the PWA in two browser tabs and make a call
open pwa/index.html
```

---

## Live Demo

**[https://opencall-server.vercel.app](https://opencall-server.vercel.app)**

---

## Message Types

| Type | Direction | Description |
|---|---|---|
| `register` | Client → Server | Register a user ID on the signaling server |
| `call-invite` | Client → Server | Initiate a call to a target user or phone number |
| `call-ringing` | Server → Client | Notify caller that the callee is being alerted |
| `call-answer` | Client → Server | Accept an incoming call invitation |
| `call-reject` | Client → Server | Decline an incoming call invitation |
| `call-cancel` | Client → Server | Cancel an outbound call before answer |
| `call-end` | Client → Server | Terminate an active call |
| `call-ended` | Server → Client | Notify both parties that the call has terminated |
| `ice-candidate` | Client ↔ Server | Relay a WebRTC ICE candidate to the remote peer |
| `sdp-offer` | Client → Server | Relay a WebRTC SDP offer to the remote peer |
| `sdp-answer` | Client → Server | Relay a WebRTC SDP answer to the remote peer |
| `bridge-request` | Server → Bridge | Instruct a bridge node to dial a real phone number |
| `bridge-status` | Bridge → Server | Report dial status from the bridge node |
| `error` | Server → Client | Signal a protocol or application-level error |

---

## Why OCP Is Different

| | Decentralised | Reaches real phones | Free | Open protocol |
|---|:---:|:---:|:---:|:---:|
| WhatsApp | No | No | No | No |
| Signal | No | No | No | No |
| Rebtel | No | Yes | No | No |
| Jami | Yes | No | Yes | No |
| **OCP** | **Yes** | **Yes** | **Yes** | **Yes** |

---

## Implement OCP

Anyone can build an OCP-compatible client, server, or bridge node. The full protocol specification is in [OCP-SPEC-001.md](OCP-SPEC-001.md), covering message schemas, connection lifecycle, bridge protocol, error codes, and conformance requirements.

A conformance test suite is coming soon to let implementations verify compatibility.

---

## Status

| Component | Status |
|---|---|
| Version | v1.0.0 Draft |
| Core call flow | Stable |
| Bridge protocol | Beta |
| DHT routing | In development |
| Encryption | In development |

---

## License

[CC0 1.0 Universal](LICENSE) — Public Domain.

No permission needed to implement, use, fork, or build products on this protocol.

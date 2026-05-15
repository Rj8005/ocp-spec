# Contributing to OpenCall Protocol

OpenCall Protocol is public domain software released under CC0 1.0 Universal. Everything in this repository — including any contribution you make — is immediately dedicated to the public domain. There is no CLA to sign, no copyright assignment, and no legal paperwork. If you contribute, you're giving it away freely, just as we have.

---

## How to Contribute

1. **Open an issue first** for any significant change. Describe what you want to change and why. This avoids wasted effort if a proposal isn't a good fit.
2. **Fork the repository** and make your changes on a feature branch.
3. **Make your changes** — most spec contributions will touch `OCP-SPEC-001.md`.
4. **Submit a pull request** with a clear description of what changed and the reasoning behind it. Link to the issue if one exists.

---

## What We Accept

- **Clarifications** to existing message definitions — fixing ambiguous wording, improving precision, correcting examples
- **New message types** — must include rationale, a security analysis, and complete JSON examples (see spec style guide below)
- **Security improvements** — must be accompanied by supporting cryptographic analysis or references to established prior work
- **New language implementations** — link them from the README; they do not need to live in this repository
- **Bug fixes** in the reference implementation
- **Translations** of the spec to other languages — kept in a `translations/` directory

---

## What We Do Not Accept

- Breaking changes to existing message types without a corresponding version bump
- Proprietary extensions that require closed or vendor-controlled infrastructure
- Anything that introduces a mandatory central authority
- Changes that make the protocol more complex without a clear, demonstrable benefit

---

## Spec Style Guide

- **Plain English.** Avoid jargon. If a term of art is necessary, define it on first use.
- **Every message type** must document:
  - Purpose — what problem it solves
  - All fields — name, type, required/optional, valid values
  - A complete JSON example
  - Error conditions — what can go wrong and how it is signalled
- **Security implications** are required for any new message type. Even if the answer is "none identified", say so explicitly.
- **Code examples** should be in JavaScript or Go.

---

## Running the Reference Implementation Locally

```bash
cd opencall-server/server
npm install
node server.js
```

The server listens on `ws://localhost:3000` by default. Open `pwa/index.html` in two browser tabs to test a call end-to-end.

---

## Questions

Open a GitHub issue. We aim to respond within 48 hours.

---
description: "Core repository invariants, naming taxonomy, build/test commands, and security boundaries for Helms-AI/ferro-net"
mode: always
priority: 10
---

# Repo Scope: `Helms-AI/ferro-net`

- **Owns:** Pure-Ferro networking domain packages under `pkg/` starting with `net.p2p` (`@ferro/net-p2p@1`) — clean-room ICE, STUN/TURN, DTLS, SCTP, relay, and signaling transport mirroring `Helms-AI/blood-p2p` (`anomalyco/blood-p2p`).
- **Pure-Ferro `pkg/` & 0 `.blood` files:** Keep every file inside `pkg/` strictly `.ferro` (zero `.blood`, `.md`, `.json`, `.py`, `.sh`, `.js`, `.ts`). Place docs at root/`docs/`.
- **Blood parity & taxonomy:** Match Blood's `Workspace { members: ["pkg/**"] }` and `Package { name, src, version, caps, deps }` manifests; use `namespace net.p2p;` and zero-vtable typed traits/enums.
- **Security & memory invariants:** Treat all peer network input as untrusted; enforce audited crypto/TLS boundaries (never ship unaudited pre-alpha crypto as production-safe), bounded buffers/timeouts, and explicit `.Clock`, `.Net`, `.Random` capabilities.
- **Stop boundary:** Modify only `Helms-AI/ferro-net` — never edit `ferro`, `blood`, or `blood-p2p`.
- **Verification commands:** `node .rules/sync.mjs --check`, `ferro check --json .`, and `ferro test .`.

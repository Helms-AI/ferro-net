# Helms-AI / ferro-net

Ferro `net` domain package monorepo: clean-room pure-Ferro P2P transport (ICE, STUN/TURN, DTLS, SCTP data channels, relay, and signaling) maintaining parity with `Helms-AI/blood-p2p` (`anomalyco/blood-p2p`).

## Packages

| Sub-package | Namespace | Contract ID | Role |
| :--- | :--- | :--- | :--- |
| `pkg/p2p/` | `net.p2p` | `@ferro/net-p2p@1` | Peer-to-peer transport core |

## GitFlow

- `main` — production releases (`vX.Y.Z`)
- `develop` — active integration branch (tracks upstream parity waves against `anomalyco/blood-p2p` `dev`)

## Verification

```sh
node .rules/sync.mjs --check
ferro check --json .
ferro test .
```

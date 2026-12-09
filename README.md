# Pocket SAGE Gateway Deployment

S2-HI-05, Test and Document a Sage Gateway Deployment, 300 XP, Season 2. A SAGE gateway deployed on Pocket Beta TestNet, tested with real relays, with a setup guide a new operator can follow end to end.

Preapproval was granted by Jerry in the ambassador Discord channel on Dec 9, 2026 ([message link](https://discord.com/channels/553741558869131266/1471227849552957494/1580129530851360809)). Beta TestNet approved, mock-only not accepted.

## Inside

- [guide.md](guide.md), the full setup guide.
- [sage-beta-config.yaml](sage-beta-config.yaml), the deployed config, sanitized. The signing key comes from the environment, never from a file.
- [gateway_stake_config.yaml](gateway_stake_config.yaml) and [app_stake_config.yaml](app_stake_config.yaml), the stake configs.
- [proof.md](proof.md), the on-chain state, the relay evidence, and the metrics.

## What was proven

The gateway served real relays on Beta TestNet. 7 successful relays in the main run, plus 2 more in the final run, with the metrics to show it. The WebSocket relay is proven too, on a second machine with direct internet: a block relay and an accepted subscription over WebSocket, with the metrics to show it. The full evidence is in proof.md.

All numbers are a Dec 9, 2026 snapshot. No secrets in this repo. Keys stay out of every file.

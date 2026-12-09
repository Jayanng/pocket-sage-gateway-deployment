# S2-HI-05 proof, SAGE gateway on Beta TestNet

Preapproval: granted by Jerry in the ambassador Discord channel, Dec 9, 2026 ([message link](https://discord.com/channels/553741558869131266/1471227849552957494/1580129530851360809)). Beta TestNet approved. Mock-only not accepted. The guide must include setup steps, a sanitized configuration, and evidence of successful real relays.

## What ran

SAGE v0.1.0 on Beta TestNet (chain ID pocket-lego-testnet), port 3069 on localhost only, serving pnf-anvil. Gateway and forwarder ran on a Linux VM.

## On-chain state, verified live Dec 9, 2026

- Gateway pokt180kpcun4d4qudv6udynvfr5zk5znl9hvg0uhm8, staked 5,000 test POKT. Stake txhash 4BCB1810C8420CF44A845EE38586AD322E0D260AE555F4BA85E41FB380F123E7.
- Application pokt15aeacw23jthkmg42d0w5sxersaf99zppnl74ej, staked for pnf-anvil and delegated to the gateway. Stake txhash 0B69528EF6FFEF014ED6589F12F4129EB1F5758CDDF9940C7847BD0CBBB9AF52. Delegation txhash D514DB7E149CCAAFC4033576D2EA037104638714947F3D773DE5D903D0D14AFE.
- Both accounts funded 100,000 test POKT each from the free Beta faucet. Gateway claim txhash 1E6E10D61B79B88A509F6E66760B29BD75C291E41791EA01465B412D4C700F78. App claim txhash E1FF0DAA5296DD65696A456C878912D6EEA35D989E301A1A1E4CF835E6AA0D29.
- The app was restaked for the pnf-pocket-beta cross-check, txhash 8E6A36B958D69D87E451F6439F3F5A3A7DE8042208C8E38E4F14D24FC42039D6, then restaked back to pnf-anvil at 1,100 test POKT, txhash DF63245C2DA6E60BC90F8234E82AC1FEB4FD051464F51F370F905B0159BA1F09. A restake must be higher than the current stake, and it takes effect at the next session only.
- Live application stake at verification: 1,099,998,978 upokt. That is 1,022 upokt below the 1,100,000,000 restake, from relay burns and transaction fees. Applications burn POKT per relay they consume.

## Real relay evidence

- 7 successful relays to rm.beta.infra.pocket.network in the main run, plus 2 more in the final run. Metrics: sage_circuit_breaker_outcome_total success 7, sage_heuristic_verdicts_total success 7, sage_client_requests_total origin chain 7, sage_cache_misses_total 7, so nothing was served from cache.
- eth_getBlockByNumber for block 0 returned the full Anvil genesis block, hash 0x2c308b9ff3334fa68ab543e4fd4dfd173d1594e960be9b690e06723bf7af44f8, identical on repeat calls.
- Independent cross-check: a relayed Pocket block 1 hash through pnf-pocket-beta exactly equals the direct public Beta RPC hash 43D60C4DC5BFEC0084F4044C506AFCD840E113851C77AE0514606231CFE3F074.
- The guide is honest about what does not prove a relay: eth_chainId and net_version are answered from SAGE height tracking, so the proof rests on the methods that must reach a supplier and on the metrics above.

## WebSocket test, Dec 9, 2026

- The gateway accepts a client WebSocket connection on localhost:3069 and starts a bridge to the supplier (`ws open: starting bridge` in the log).
- The bridge dial fails on this VM: `dial "wss://rm.beta.infra.pocket.network": tls: first record does not look like a TLS handshake`. SAGE's WebSocket dialer does not use the egress proxy, so the dial hits the proxy's plain HTTP reply. Same class of issue as the RPC forwarder in the guide.
- The supplier endpoint is live. Dialed through the proxy, it answers HTTP 400 `{"error":"missing service ID"}` without a service ID, and opens the WebSocket when `Target-Service-Id: pnf-anvil` is sent. A raw client cannot complete a relay because the RelayMiner needs a signed Pocket session, which the gateway provides.
- A full WebSocket relay through SAGE is not proven from this machine. On a normal machine with direct internet, the dial reaches the same live endpoint, so a WebSocket relay should succeed there. The JSON-RPC relay proof above is unaffected.

## Why pnf-anvil, not eth

Eth has zero suppliers on Beta TestNet, verified live. pnf-anvil has 41 suppliers. The guide stakes the application for pnf-anvil and says so plainly.

## Files

- guide.md: the full setup guide, sanitized, no private key anywhere.
- sage-beta-config.yaml: the deployed config, key from the environment only.
- gateway_stake_config.yaml and app_stake_config.yaml: the stake configs from the guide.
- The gateway and forwarder run on the build VM only. Restart commands are in guide section 11.

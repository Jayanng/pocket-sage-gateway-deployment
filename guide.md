# Run a SAGE Gateway on Pocket Beta TestNet

A tested setup guide for deploying the SAGE gateway (Supplier-Aware Gateway
Engine, the successor to PATH) on Pocket Network Beta TestNet and serving
real relays. Everything below was run end to end on Dec 9, 2026, on Ubuntu
24.04, and every number in it was verified live on the day.

Quest: S2-HI-05, Test and Document a Sage Gateway Deployment, 300 XP,
Season 2. Preapproval was granted by Jerry in the ambassador Discord
channel on Dec 9, 2026, with three conditions: Beta TestNet is fine, it
must not be just a mock test, and the guide must include the setup steps,
a sanitized configuration, and evidence of successful real relays. This
guide meets all three.

Scope: Beta TestNet only (chain ID `pocket-lego-testnet`). No mainnet, no
real money. All POKT here is worthless test POKT from the free faucet.
Port 3069 stays on localhost. Never expose it to the internet without an
authenticating, rate-limiting proxy in front of it, because SAGE
authenticates no clients and every relay is paid for by your staked
application.

## What you need

- A Linux machine (x86_64), `curl`, `jq`, `git`.
- `pocketd` v0.1.37 and `sagegw` v0.1.0 (install below).
- About 6,000 test POKT from the faucet: 5,000 to stake the gateway,
  1,000 to stake the application. Fees are 1 upokt per transaction.

## 1. Install pocketd

`pocketd` is the Pocket Network CLI. Download the release binary:

```bash
curl -LO "https://github.com/pokt-network/poktroll/releases/latest/download/pocket_$(uname | tr '[:upper:]' '[:lower:]')_$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/').tar.gz"
tar -zxf pocket_linux_amd64.tar.gz
sudo install -m 755 pocketd /usr/local/bin/pocketd
pocketd version
```

Verified Dec 9, 2026: the latest release is v0.1.37, and `pocketd version`
prints `0.1.37`. The full install reference is
https://docs.pocket.network/pocketd/

Confirm it talks to Beta TestNet (the gRPC query path):

```bash
pocketd query consensus params --network=beta
pocketd query block --type=height 1 --network=beta
```

The block query uses the CometBFT RPC endpoint. If it fails on your
machine with `malformed HTTP status code`, see Troubleshooting 1.

## 2. Create keys and fund them

Create one key for the gateway and one for the application. Write the
mnemonics down when they are shown. They are never shown again.

```bash
pocketd keys add my-gateway --keyring-backend test
pocketd keys add my-app --keyring-backend test
```

This guide uses the `test` keyring backend because it is the simplest for
a testnet walkthrough. It stores keys unencrypted on disk. For anything
real, use `os` or `file` instead.

Fund both addresses from the Beta faucet at
https://faucet.beta.pocket.network. Pick POKT, paste the address, and
claim. Each request sends 100,000 test POKT, and each address can claim
twice per 24 hours. The same claim works from the command line:

```bash
curl -s 'https://faucet.beta.pocket.network/send/beta-pokt/<your-address>'
```

A successful claim returns `{"result":{"code":0,...,"txhash":"..."}}`.
Check the balance (1 POKT = 1,000,000 upokt):

```bash
pocketd query bank balances <your-address> --network=beta
```

Worked example, Dec 9, 2026: the gateway address
`pokt180kpcun4d4qudv6udynvfr5zk5znl9hvg0uhm8` and the application address
`pokt15aeacw23jthkmg42d0w5sxersaf99zppnl74ej` each received 100,000 test
POKT in one claim each. Gateway claim txhash
`1E6E10D61B79B88A509F6E66760B29BD75C291E41791EA01465B412D4C700F78`,
app claim txhash
`E1FF0DAA5296DD65696A456C878912D6EEA35D989E301A1A1E4CF835E6AA0D29`.

## 3. Check the live minimum stakes

Do not guess these. Query them on Beta before staking:

```bash
pocketd query gateway params --network=beta
pocketd query application params --network=beta
```

Verified Dec 9, 2026: gateway `min_stake` is 5,000,000,000 upokt
(5,000 POKT) and application `min_stake` is 1,000,000,000 upokt
(1,000 POKT). Application `max_delegated_gateways` is 7.

## 4. Check which services have suppliers on Beta

This step decides what your application can relay. List the suppliers and
count them per service:

```bash
pocketd query supplier list-suppliers --network=beta -o json > suppliers.json
jq -r '.supplier[] | .services[]?.service_id' suppliers.json | sort | uniq -c | sort -rn
```

Verified Dec 9, 2026: Beta has 60 suppliers. **The `eth` service has
zero suppliers on Beta**, so a gateway serving `eth` there can never
relay. The services with real coverage are `pnf-anvil` (41 suppliers)
and `pnf-pocket-beta` (32 suppliers). Everything else has 1 to 3.

This guide stakes the application for `pnf-anvil`, an EVM JSON-RPC test
service. It mirrors the quickstart's `eth_blockNumber` test exactly, with
a service that actually has suppliers. Section 9 shows how to verify a
relay independently with `pnf-pocket-beta`.

## 5. Stake the gateway

Write the stake config. The amount must be at least the live minimum:

```yaml
# gateway_stake_config.yaml
stake_amount: 5000000000upokt
```

```bash
pocketd tx gateway stake-gateway --config gateway_stake_config.yaml \
  --from my-gateway --keyring-backend test --network=beta \
  --gas=auto --fees=1upokt --yes
```

Wait one block (about 30 seconds on Beta), then confirm it:

```bash
pocketd query gateway show-gateway <gateway-address> --network=beta
```

Worked example: stake txhash
`4BCB1810C8420CF44A845EE38586AD322E0D260AE555F4BA85E41FB380F123E7`,
code 0, and `show-gateway` returns stake 5,000,000,000 upokt. The stake
is locked, not spent, and returns after the unbonding period (1 session)
if you unstake.

## 6. Stake the application and delegate it

The application stake declares exactly one service. Use the service you
verified in section 4:

```yaml
# app_stake_config.yaml
stake_amount: 1000000000upokt
service_ids:
  - pnf-anvil
```

```bash
pocketd tx application stake-application --config app_stake_config.yaml \
  --from my-app --keyring-backend test --network=beta \
  --gas=auto --fees=1upokt --yes
```

Then delegate the application to the gateway, so the gateway may sign
relays for it:

```bash
pocketd tx application delegate-to-gateway <gateway-address> \
  --from my-app --keyring-backend test --network=beta \
  --gas=auto --fees=1upokt --yes
```

Confirm both:

```bash
pocketd query application show-application <app-address> --network=beta
```

Worked example: app stake txhash
`0B69528EF6FFEF014ED6589F12F4129EB1F5758CDDF9940C7847BD0CBBB9AF52`,
delegation txhash
`D514DB7E149CCAAFC4033576D2EA037104638714947F3D773DE5D903D0D14AFE`,
both code 0. `show-application` returns service `pnf-anvil`, stake
1,000,000,000 upokt, and `delegatee_gateway_addresses` listing the
gateway. Balances after all three transactions matched the arithmetic
exactly (gateway 94,999,999,999 upokt, app 98,999,999,998 upokt: stakes
plus 1 upokt per transaction fee).

Two gotchas, both hit live:

- A broadcast error does not mean the transaction failed. One delegation
  attempt returned a 502 while its response was lost, but the transaction
  had landed. Always check on-chain state before retrying. A retry of an
  already-executed delegation returns `AlreadyExists`.
- A restake must use a HIGHER amount than the current stake, or the chain
  rejects it. A restake also takes effect at the NEXT session only, so
  after changing services, wait for the session boundary (sessions are
  20 blocks, about 10 minutes on Beta) before the new service works.

## 7. Install SAGE

Download the release binary and verify its checksum:

```bash
VERSION=v0.1.0
curl -fsSLO "https://github.com/pokt-network/sage/releases/download/${VERSION}/sagegw-linux-amd64"
curl -fsSLO "https://github.com/pokt-network/sage/releases/download/${VERSION}/checksums.txt"
sha256sum --ignore-missing -c checksums.txt
chmod +x sagegw-linux-amd64
```

Verified Dec 9, 2026: v0.1.0 is the latest release (released Dec 5,
2026), and the checksum check prints `sagegw-linux-amd64: OK`. The
install reference is https://docs.pocket.network/sage/installation

## 8. Run the mock backend first

The mock backend runs the full middleware chain with canned responses.
No keys, no POKT, no network. It proves the binary starts and serves
before you point it at the real network. The mock config lives in the
SAGE repo:

```bash
git clone --branch v0.1.0 --depth 1 https://github.com/pokt-network/sage.git
./sagegw-linux-amd64 -config sage/bench/mock-config.yaml
```

In another terminal:

```bash
curl -s http://localhost:3069/health
curl -s -X POST http://localhost:3069/v1 \
  -H "Content-Type: application/json" \
  -H "Target-Service-Id: eth" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
curl -s http://localhost:3069/ready/eth
```

Verified results: health `{"status":"ok"}`, blockNumber
`{"jsonrpc":"2.0","id":1,"result":"0x10d4f3a"}` (a canned mock answer),
and `/ready/eth` `{"endpoint_count":10,"ready":true,"service":"eth"}`.
The startup log says `SAGE gateway initialized`, version
`v0.1.0 (807b47c)`, and warns that the mock protocol backend is active
with canned responses and no real relays. Stop it with Ctrl-C. The mock proves the
gateway runs. It is not the real test. The real test is next.

## 9. Configure SAGE for Beta TestNet

Write this config. The signing key is NOT in the file. It comes from
the environment, and SAGE refuses to start if the variable is unset or
empty.

```yaml
# sage-beta-config.yaml
full_node_config:
  rpc_url: https://sauron-rpc.beta.infra.pocket.network
  grpc_config:
    host_port: sauron-grpc.beta.infra.pocket.network:443
    insecure: false
gateway_config:
  gateway_mode: centralized
  # Beta reality, verified Dec 9, 2026: 6 of the 7 pnf-anvil endpoint URLs
  # are dead, but 32 of 41 suppliers share the one live URL. Retries rotate
  # to a new endpoint each time, so 10 retries reliably lands on a live
  # supplier. SAGE defaults max_retries to 0 (no retry) when unset.
  retry_config:
    max_retries: 10
  gateway_address: "<your-gateway-pokt1-address>"
  gateway_private_key_hex: "${SAGE_GATEWAY_KEY}"
  owned_apps_addresses:
    - "<your-application-pokt1-address>"
  services:
    - id: pnf-anvil
      type: evm
      rpc_types: [json_rpc, websocket]
```

The service type comes from the SAGE configuration reference:
`evm | cosmos | solana | tron`, anything else is passthrough.
`pnf-anvil` is an EVM JSON-RPC service, so `type: evm` with
`rpc_types: [json_rpc, websocket]`, the same shape as the quickstart's
`eth` example. The endpoints are the Beta public full node from
https://docs.pocket.network/get-started/networks/

Export the gateway key from your keyring into the environment. The
`--yes` flag matters: without it the export hangs on a confirmation
prompt.

```bash
export SAGE_GATEWAY_KEY=$(pocketd keys export my-gateway \
  --unarmored-hex --unsafe --yes --keyring-backend test)
```

Never print this value, never write it to a file you commit, and never
paste it into the config. The config above keeps it out of the file by
design.

## 10. Run it and test real relays

```bash
./sagegw-linux-amd64 -config sage-beta-config.yaml
```

Read the startup log. It must say `SAGE gateway initialized` with your
service listed, and it must show a session fetched for `pnf-anvil` with
a supplier count. It also reports every config key it ignored or handled
differently. Read those lines before assuming your config took effect.

```bash
curl -s http://localhost:3069/health
curl -s http://localhost:3069/ready
curl -s http://localhost:3069/ready/pnf-anvil
```

Then send real relays. `eth_blockNumber` and `eth_chainId` are answered
from SAGE's height tracking and do not by themselves prove a relay, so
test with methods that must go to a supplier:

```bash
curl -s -X POST http://localhost:3069/v1 \
  -H "Content-Type: application/json" \
  -H "Target-Service-Id: pnf-anvil" \
  -d '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x0000000000000000000000000000000000000000","latest"],"id":1}'

curl -s -X POST http://localhost:3069/v1 \
  -H "Content-Type: application/json" \
  -H "Target-Service-Id: pnf-anvil" \
  -d '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x0",false],"id":2}'
```

Verified results, Dec 9, 2026, in session 890781-890800 and again in
session 890821-890840:

- `eth_getBalance` for the zero address: `{"jsonrpc":"2.0","id":1,"result":"0x0"}`
- `eth_getBlockByNumber` for block 0: a full block object with hash
  `0x2c308b9ff3334fa68ab543e4fd4dfd173d1594e960be9b690e06723bf7af44f8`,
  `parentHash` zero, miner the zero address, 0 transactions. The same
  hash came back on a repeat call. Anvil sits at block 0 because it only
  mines on demand and nothing has transacted.
- `eth_blockNumber`: `0x0`. `eth_chainId`: `0x7a69` (31337, Anvil's chain
  ID). `net_version`: `31337`. Consistent, and consistent with the block.
- `/ready` reads `{"ready":true,"services":{"pnf-anvil":true},"warm":true}`
  once the gateway is warm. `/ready/pnf-anvil` reads
  `{"endpoint_count":41,"ready":true}`.

### Proof that the relays are real

SAGE does not log successful relays at INFO level, so the log alone
does not prove them. The metrics endpoint does. After the test relays:

```bash
curl -s http://localhost:9090/metrics | grep -E 'circuit_breaker_outcome_total.*success|heuristic_verdicts_total.*reason="success"|client_requests_total.*origin="chain"'
```

Verified output for the run above:

```
sage_circuit_breaker_outcome_total{domain="rm.beta.infra.pocket.network",outcome="success",service_id="pnf-anvil"} 7
sage_heuristic_verdicts_total{attribution="none",reason="success",rpc_type="json_rpc",service_id="pnf-anvil"} 7
sage_client_requests_total{origin="chain",service_id="pnf-anvil",status="200"} 7
```

Seven client requests, seven successes, all against
`rm.beta.infra.pocket.network`, the one live pnf-anvil endpoint.
`origin="chain"` means a supplier's answer delivered as it was, and
`sage_cache_misses_total` was 7, so nothing was served from cache.

### WebSocket

The config in section 9 declares `rpc_types: [json_rpc, websocket]`, so
the WebSocket path was tested too. Connect to the gateway over WebSocket
and send a request that must reach a supplier:

```js
const ws = new WebSocket("ws://localhost:3069/v1", {
  headers: { "Target-Service-Id": "pnf-anvil" },
});
ws.send(JSON.stringify({ jsonrpc: "2.0", method: "eth_getBlockByNumber", params: ["0x0", false], id: 1 }));
ws.send(JSON.stringify({ jsonrpc: "2.0", method: "eth_subscribe", params: ["newHeads"], id: 2 }));
```

Verified result, Dec 9, 2026, on a second machine with direct internet
(jayanng, a Linux VM, same config, fresh keys, fresh stakes): the gateway
accepts the connection, the bridge to the supplier starts
(`websocket: bridge started`, supplier `wss://rm.beta.infra.pocket.network`),
`eth_getBlockByNumber` for block 0 returns the Anvil genesis block hash
`0x2c308b9ff3334fa68ab543e4fd4dfd173d1594e960be9b690e06723bf7af44f8`,
and `eth_subscribe` for `newHeads` is accepted with subscription id
`0x517a6e5a733651766250733775763650`. The bridge held open for the full
90 second test. No new-head notification arrived in that window, which is
expected: Anvil only mines on demand and nothing transacted, so no new
head existed to notify about.

The metrics prove the relay went through the supplier:

```
sage_websocket_answer_seconds_count{operator="pocket.network",service_id="pnf-anvil"} 2
sage_websocket_subscribe_acks_total{operator="pocket.network",outcome="ok",owner="pokt1zer0ft70k8kfrwenshwqx2nazysjw7shgmrvq8",service_id="pnf-anvil"} 1
sage_websocket_frames_total{direction="client_to_endpoint",service_id="pnf-anvil"} 4
sage_websocket_frames_total{direction="endpoint_to_client",service_id="pnf-anvil"} 4
```

Two supplier answers over WebSocket, one subscribe ack with outcome ok,
four frames each way. Note that WebSocket answers are counted in the
`sage_websocket_*` metrics, not in `sage_heuristic_verdicts_total`,
which only carries the JSON-RPC relays.

Why a second machine: the first build machine reaches the internet only
through an HTTP egress proxy, and SAGE's WebSocket dialer does not use the
proxy, so the bridge dial there fails with `tls: first record does not
look like a TLS handshake`. The supplier is not the problem. Dialing the
same endpoint through a proxy reaches the RelayMiner, which answers HTTP
400 `{"error":"missing service ID"}` without a service ID and opens the
WebSocket when `Target-Service-Id: pnf-anvil` is sent. On a machine with
direct internet, the dial reaches the live endpoint and the relay works,
as proven above. A raw client cannot complete a relay through the supplier
directly, because the RelayMiner needs a signed Pocket session, which is
what the gateway provides.

### Independent check: relayed data matches the chain

To confirm a relay returns true chain data and not just a plausible
answer, restake the application for `pnf-pocket-beta` (remember: the
restake amount must be HIGHER than the current stake), change the
service in the config to `type: cosmos` with
`rpc_types: [rest, comet_bft, json_rpc]`, wait for the next session
boundary, and relay a Pocket block:

```bash
curl -s -X POST http://localhost:3069/v1 \
  -H "Content-Type: application/json" \
  -H "Target-Service-Id: pnf-pocket-beta" \
  -d '{"jsonrpc":"2.0","method":"block","params":{"height":"1"},"id":1}'
```

Verified Dec 9, 2026: the relayed block 1 hash is
`43D60C4DC5BFEC0084F4044C506AFCD840E113851C77AE0514606231CFE3F074`,
and a direct query to the public Beta RPC returns the same hash.
Identical. The relay returns true chain data. (Restake the application
back to `pnf-anvil` with a higher amount when you are done, and wait for
the next session boundary before relaying again.)

## 11. Stop and restart

Stop SAGE with Ctrl-C, or kill its process. To restart, export the key
again and run the same command:

```bash
export SAGE_GATEWAY_KEY=$(pocketd keys export my-gateway \
  --unarmored-hex --unsafe --yes --keyring-backend test)
./sagegw-linux-amd64 -config sage-beta-config.yaml
```

A changed config applies without a restart through `SIGHUP` or
`POST /admin/reload`. The admin API listens on `localhost:9091` and is
unauthenticated by default. Set `admin_config.auth_token` or
`SAGE_ADMIN_TOKEN` before exposing it anywhere. Prometheus metrics are
on `:9090`.

## Troubleshooting

**`pocketd query block` or any transaction fails with
`malformed HTTP status code "Other"`.**
pocketd's CometBFT RPC client does not use the proxy environment
variables, so on a machine that reaches the internet only through an
HTTP proxy, its direct connection is intercepted and returns garbage.
gRPC queries still work. If you are on such a machine, run a local
reverse proxy that re-issues requests with a proxy-aware client (this
build used a small Python proxy on 127.0.0.1:26657 shelling out to
curl) and pass `--node=http://127.0.0.1:26657` to pocketd. SAGE's block
poller uses the same CometBFT client, so point
`full_node_config.rpc_url` at the same local address. On a normal
machine this does not apply. Use the public RPC URL.

**`pocketd faucet fund` fails with `EOF`.**
The CLI faucet backend (`shannon-testnet-grove-faucet.beta.poktroll.com`)
was not answering on Dec 9, 2026: TLS connects, then the server closes
the connection with an empty reply. Use the web faucet at
https://faucet.beta.pocket.network, or its own API endpoint
`GET send/beta-pokt/<address>` as shown in section 2.

**Relays fail with `relay send failed` and the log shows timeouts.**
First check which endpoints are alive. On Dec 9, 2026, 6 of the 7
pnf-anvil endpoint URLs were dead (timeouts from curl as well as from
SAGE), including two `.test.com` domains and one `.example.com`
placeholder. Only `https://rm.beta.infra.pocket.network` answered.
With `max_retries` unset, SAGE tries one endpoint and stops. Set
`retry_config: max_retries: 10` as in section 9 and the retries rotate
onto a live supplier.

**Relays are rejected with HTTP 403 from the RelayMiner.**
The session SAGE is using has expired, usually because the block poller
cannot reach the full node (see the first item) and SAGE cannot tell the
session ended. Fix the poller's connectivity and the sessions rotate on
time.

**`GetSession` fails with `application in session not staked for
requested service`.**
You changed the application's service, but the current session still
carries the old one. A restake takes effect at the next session only.
Wait for the boundary (sessions are 20 blocks, about 10 minutes on
Beta) and retry.

**Restake rejected with `must be higher than previous stake amount`.**
A restake must increase the amount. Stake one upokt more, or round up
as this build did (1,000 to 1,100 POKT).

**`/ready` stays false.**
`/ready` is false until the gateway is warm: a session fetched plus
successful traffic. It flipped to true in this build after the first
successful relays. Check `/ready/<service>` for the per-service state.
On the mock backend the gateway-level ready stays false because the
mock never warms reputation.

**`pocketd keys export` hangs.**
It waits on a confirmation prompt. Add `--yes`.

**`tar` fails with `Cannot change ownership to uid 1001`.**
The release tarball stores numeric ownership. Extract with
`tar xzf <file> --no-same-owner`.

**WebSocket requests hang and the log shows
`tls: first record does not look like a TLS handshake`.**
SAGE's WebSocket dialer does not use the proxy environment variables, so
on a machine behind an HTTP egress proxy the dial hits the proxy's plain
HTTP reply. The supplier endpoint is live: it answers through the proxy
with `missing service ID` when no service ID is sent, and opens the
WebSocket when `Target-Service-Id` is sent. There is no config option in
the guide to redirect the dial, so a WebSocket relay cannot be proven
from a proxy-only machine. Run the test on a machine with direct internet
instead, as section 10 shows. JSON-RPC relays are unaffected.

## Proof bundle for S2-HI-05

- Preapproval: granted by Jerry in the ambassador Discord channel,
  Dec 9, 2026 ([message link](https://discord.com/channels/553741558869131266/1471227849552957494/1580129530851360809)).
  Beta TestNet approved, mock-only not accepted, guide must
  include setup steps, sanitized configuration, and evidence of
  successful real relays.
- This guide, with the sanitized config in section 9 (no private key,
  the key comes from `${SAGE_GATEWAY_KEY}`).
- Gateway staked 5,000 test POKT, txhash
  `4BCB1810C8420CF44A845EE38586AD322E0D260AE555F4BA85E41FB380F123E7`.
- Application staked 1,000 test POKT for `pnf-anvil`, txhash
  `0B69528EF6FFEF014ED6589F12F4129EB1F5758CDDF9940C7847BD0CBBB9AF52`,
  delegated to the gateway, txhash
  `D514DB7E149CCAAFC4033576D2EA037104638714947F3D773DE5D903D0D14AFE`.
- Real relays: 7 successes on `rm.beta.infra.pocket.network` for
  `pnf-anvil` (metrics in section 10), genesis block hash
  `0x2c308b9ff3334fa68ab543e4fd4dfd173d1594e960be9b690e06723bf7af44f8`,
  plus the `pnf-pocket-beta` cross-check where the relayed block 1 hash
  equals the direct RPC hash
  `43D60C4DC5BFEC0084F4044C506AFCD840E113851C77AE0514606231CFE3F074`.
- WebSocket: proven Dec 9, 2026, on a second machine with direct
  internet (jayanng). Gateway
  `pokt14cwla5uxrutd9qfhj8736r4wjct7uctpfuvq8n` staked 5,000 test POKT,
  txhash `3AC4741AF562A0340D6ABBEF31BB776A4A7357A5ED3BDEEF7CFB979622E56722`.
  Application `pokt1yz4wa2uqv77nfvxhh7ql0v7dcf8j56g3f4u25z` staked 1,000
  test POKT for `pnf-anvil`, txhash
  `01D2F4ED7167D51780E90D240E0B770785CC308E1398AA450ABC60631E38D67F`,
  delegated to the gateway, txhash
  `1C70C8532ECF94483E1224FD8F93606D3694EF5F5B70B255C21114CE7B6F2843`.
  `eth_getBlockByNumber` over WebSocket returned the genesis hash,
  `eth_subscribe` was accepted, metrics in section 10.

## Sources

- https://docs.pocket.network/sage/
- https://docs.pocket.network/sage/quickstart
- https://docs.pocket.network/sage/installation
- https://docs.pocket.network/sage/configuration
- https://docs.pocket.network/get-started/networks/
- https://docs.pocket.network/gateways/staking
- https://docs.pocket.network/pocketd/
- https://explorer.pocket.network/params

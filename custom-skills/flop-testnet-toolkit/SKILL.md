# FLOP Testnet Toolkit (community, vetted 2026-12-13)
Source: github.com/qlueID/flop-testnet-toolkit, clone ~/workspace/bug-bounty-reports/flop-testnet-toolkit/
Clean: no exfil, password env-only, endpoints flop.network + miner picker. Uses official @flop-labs/cli.
Key lessons: faucet claim fails from shared/VPS IP (429/503/fetch failed) — claim from own IP, retry loop nonce+1 per failure, 1/min. Refill = 2x settled inference spend (min refill 10, min spend 0.425, cap 1000/24h, no cooldown if eligible). Voucher ~1 per FLOP spent; unspent locked. Session escrow paid in full to miner on settle; min escrow m16 3.5 FLOP; --rpc-timeout 60000.
Our state: DID 5H5VUrQHMHMzBxrbvAVAks83zHXka72uEFC6gpJAiqDyUvwZ balance 0, VM POST blocked, keystore ready in wallet-vault/flop-did.

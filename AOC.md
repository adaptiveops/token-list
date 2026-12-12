# Adaptive Ops Coin (AOC)

## Token

| Field | Value |
|---|---|
| Name | Adaptive Ops |
| Symbol | AOC |
| Mint address (Solana mainnet) | `7buveBsgfQUjEqNYGXkt9oCDuEfjA895rLYFWUsYGgR1` |
| Token program | `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` (SPL Token) |
| Logo | <https://raw.githubusercontent.com/adaptiveops/crypto/main/AOL.png> |

## Registry status

This repository is a copy of the Solana `token-list` registry, which has been
retired. Wallets and aggregators no longer read it, so the AOC entry in
`src/tokens/solana.tokenlist.json` is kept for historical reference only.
Nothing in this repository needs to be deployed. Archiving this repository is
a decision for Aros and has not been done.

## On-chain check (2026-12-11)

Read from Solana mainnet RPC (`getAccountInfo`, jsonParsed):

- The mint account exists, is initialized, and is owned by the SPL Token program.
- Decimals: **9** on-chain. The registry entry lists `decimals: 0`, which does not match.
- Supply: `1000000000000000000` base units, i.e. 1,000,000,000 AOC at 9 decimals.
- Mint authority: `FuFTfT4rXrr57GbtmouPGWRcFKGJgMBkhsBLJkKEFSVs` (still set, so more tokens could be minted).
- Freeze authority: none.
- DAS `getAsset`: no metadata URI, no files, empty metadata, so no Metaplex metadata was found for this mint.

## Metadata location (record here, non-secret)

- On-chain metadata account / program: _TBD_
- Metadata URI: _TBD_
- Aggregator or explorer listing: _TBD_

## Authority and custody notes (record here, non-secret)

Record wallet **addresses**, who controls them, and recovery steps only.
Never write private keys, seed phrases, or keystore files in this repository.

- Mint authority `FuFTfT4rXrr57GbtmouPGWRcFKGJgMBkhsBLJkKEFSVs`, custodian: _TBD_
- Update authority: _TBD_ (none found on-chain)
- Treasury wallet(s): _TBD_
- Recovery steps (where backups are stored, not the backups themselves): _TBD_

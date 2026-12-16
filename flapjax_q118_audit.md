wallet=0xe83C8CA2Ef123341fCB77320dd8d93d3eB2B644a
uncovered_tx=0x494d26693997baf2ff429f16115545ca4540ae1d318a11158a23401495884ce2
handle=bgdnkor
src=taskmarket
audit_page=https://github.com/bgdnkor/extra-flapjax-q118

# FlapJax Series 3 Q118 — Treasury Outflow Audit (12-09 COT)

- **Handle:** `bgdnkor`
- **Source:** `src=taskmarket`
- **Token:** FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BSC, 18 decimals)
- **Treasury:** `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- **Window:** 2026-12-09 00:00:00 → 24:00:00 COT (UTC-5) = 2026-12-09 05:00:00 → 2026-12-10 05:00:00 UTC
- **Block window checked:** 138278882 → 138470760
- **Uncovered tx:** `0x494d26693997baf2ff429f16115545ca4540ae1d318a11158a23401495884ce2`

## Method (chain-only)

1. Treasury nonce at block 138278881 is **1339**; at block 138470760 it is **1343**. That proves exactly **4** outbound transactions from the treasury in the window (nonces 1339–1342).
2. Located each nonce's block by binary-searching historical `eth_getTransactionCount`, fetched the tx/receipt, and decoded FLAPJAX `Transfer` logs.
3. For each recipient, found the first block where its BNB balance became > 0 via archive `eth_getBalance` binary search, then identified the first BNB sender in that block.

## Treasury outflows

| Nonce | Tx hash | Block | Time (COT, UTC-5) | Recipient | Amount (FLAPJAX) |
|---:|---|---:|---|---|---:|
| 1339 | `0x6000dd68be1284db2a704d20450aa4b920e154e659edf7aa93afe9ec1b60153d` | 138310464 | 2026-12-09 03:57:14 | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 24999.999999999996362021 |
| 1340 | `0x228fb5d5351c7d164b8b8ce2ec697ba8700e06f90f6f5ed60ec6ae2f0f54ab0c` | 138310486 | 2026-12-09 03:57:24 | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 24999.999999999996362021 |
| 1341 | `0x5a6c38b80c2a6ea511751a3b001ddeaef827f8983f2a44f75279af421a118d3c` | 138387731 | 2026-12-09 13:37:03 | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 24999.999999999996362021 |
| 1342 | `0x494d26693997baf2ff429f16115545ca4540ae1d318a11158a23401495884ce2` | 138435882 | 2026-12-09 19:38:17 | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 24999.999999999996362021 |

## First BNB funder per recipient

| Recipient | First BNB funder | First funding block | First funding time (UTC) | BNB |
|---|---|---:|---|---:|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | 137527805 | 2026-12-05 07:04:15 | 3e-05 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | 126835408 | 2026-10-10 13:25:31 | 0.0005 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | 132005597 | 2026-11-06 12:04:40 | 0.000193009353538407 |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | **none** (balance 0, nonce 0, no code) | — | — | 0 |

Treasury's own first BNB funder: `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (block 123473817, 2026-09-23 01:03:46 UTC).

## Summary

- **Total sent:** **99999.999999999985448085 FLAPJAX** (raw `100000000000000000000000`)
- **Distinct recipients:** **4**
- **Uncovered transfers (no BNB funder):** 1

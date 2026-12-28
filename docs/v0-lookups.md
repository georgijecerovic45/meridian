# v0 transactions and address lookup tables

This page is for contributors. It explains the lookup step on its own, apart
from a full receipt walkthrough: how a v0 transaction names some accounts
through an address lookup table (ALT) instead of listing every address in the
message, how the validator resolves those names into addresses, and what a
failed lookup does to a receipt check.

Every statement below comes from `proof/test_validator.py`. The line names
are functions, not fixed lines, so they survive edits. The legs described here
run on a local validator (Surfpool, LiteSVM-based, or Agave
`solana-test-validator`); they are not Agave consensus and not an audit.

## Legacy and v0 messages

A legacy transaction lists every account it touches as a 32-byte key in the
message. A v0 transaction (versioned message, version 0) can instead point at
an on-chain table account and an index inside it. The runtime loads the table
account, reads the address at that index, and places it in the account list
before the program runs. A table can hold up to 256 addresses.

The two formats differ in one byte at the start: a legacy message starts with
its header byte, while a v0 message starts with `0x80`, the version prefix
with the high bit set (`build_v0_transaction`).

## How Meridian builds a v0 message

`build_v0_transaction` takes the same instruction shape as the legacy builder
plus a lookup list: `[(table, [(index, address), ...] writable,
[(index, address), ...] readonly)]`. The caller writes both the index and the
address it expects to find there.

The builder splits accounts into two groups.

| Group | What goes here | Where it sits in the account list |
| --- | --- | --- |
| Static keys | Fee payer, other signers, program ids, and every account not named in a lookup | First, ordered fee payer, then signers, then writable non-signers, then readonly non-signers |
| Loaded addresses | Every lookup entry | After all static keys: all writable entries first, then all readonly entries |

v0 rules the builder enforces before encoding (each raises `ValueError`):

- A fee payer, a signer or a program id cannot resolve through a lookup
  table; v0 sanitization refuses such a transaction anyway.
- The same account cannot be named twice across lookups.

The reverse case is left to the validator on purpose: an index past the end
of the real table is still encodable, and refusing it is the runtime's job
(the leg checks that it does).

The encoded message then ends with the lookup list: for each table, its
32-byte address, a compact-u16 count of writable indexes and their bytes,
then a compact-u16 count of readonly indexes and their bytes.

## Worked example

The v0 leg creates a table, extends it with three addresses and freezes it,
then sends one transaction that calls the pinned SPL Token program
(`TransferChecked`) and the pinned Memo program. The token source and
destination resolve through the table as writable entries, the mint as a
readonly one. Program ids and the signer stay static keys.

| Lookup entry | Index | Address | Kind |
| --- | --- | --- | --- |
| 0 | 0 | Token source account | Writable |
| 1 | 1 | Token destination account | Writable |
| 2 | 2 | Mint account | Readonly |

The resolved account list:

| Position | Account | Why it is here |
| --- | --- | --- |
| 0 | Fee payer | Static key, signer, writable |
| 1 | SPL Token program id | Static key, program id |
| 2 | Memo program id | Static key, program id |
| 3 | Token source | Loaded, writable |
| 4 | Token destination | Loaded, writable |
| 5 | Mint | Loaded, readonly |

So the `TransferChecked` accounts are indexes 3, 5, 4, 0, and the Memo
instruction names index 0. The header says one required signature and two
readonly unsigned static keys.

After the transaction lands, the leg reads `loadedAddresses` from
`getTransaction` and checks it against the table: writable
`[source, destination]`, readonly `[mint]` (`loaded_match`).

One timing detail: addresses added by an extend become usable from the slot
after the extend, so the leg waits until the processed slot passes the
table's `last_extended_slot` before freezing and spending through it.

## Failure modes

| Failure | What the legs show | Source |
| --- | --- | --- |
| Index past the end of the table | The RPC `sendTransaction` call refuses the transaction itself, before a signature exists; the token accounts and the table bytes are unchanged | `_send_v0` docstring, `out_of_range_rejected`, `unchanged_after_out_of_range` |
| Wrong authority trying to extend a table | Lands and is refused by the program; table bytes unchanged | `extendWrongAuthority` step |
| Extending a frozen table | Lands and is refused; table bytes unchanged | `extendAfterFreeze` step |
| Missing table account | Not exercised in these legs | — |
| Entry that cannot be fetched | Not exercised in these legs | — |

A deactivated table stays usable through its cooldown window, which is why the
legs do not try to show a refusal for deactivation or close.

## What a lookup failure does to a receipt check

A refused lookup means the transaction never lands, so there is no
transaction evidence to compare: nothing was executed and nothing moved.

Receipt verdicts come from somewhere else. `proof/receipt.py` verifies a
receipt by re-reading the pinned program accounts and comparing them with the
bytes in the receipt: `fresh` when they still match, `stale` when the program
bytes changed, `inconsistent` when the receipt file itself was edited.
Lookups and transactions play no part in that check.

So an unresolvable lookup must not be reported as a stale receipt. The two
are different failures: a lookup failure is a transaction that never landed,
and a stale receipt is a program whose bytes changed since the receipt was
pinned.

## Limits

The legs cover one table, three addresses and one v0 transaction shape. They
say nothing about mainnet, and they are not an audit. Agave consensus is not
exercised when the run uses Surfpool.

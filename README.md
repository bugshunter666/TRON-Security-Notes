# TRON-Security-Notes

Notes on reviewing TRON contracts (TVM) and the places they differ from EVM
contracts in ways that matter for security. Written while working on TRON
targets, kept because the differences are where reviews go wrong.

The review method itself is in [security-notes](https://github.com/bugshunter666/security-notes).

## Where TRON is not Ethereum

- **Energy and bandwidth instead of gas.** A call can fail for resource reasons
  that have nothing to do with the logic: the account ran out of energy, or the
  contract's owner stopped delegating. A proof of concept that only works with
  unlimited energy may not be reproducible by anyone else.
- **Resource delegation is an attack surface of its own.** Energy can be
  delegated to another account and taken back. Contracts that assume a caller
  can always pay for execution are assuming something the chain does not
  guarantee.
- **TRC20 is not ERC20.** `transfer` and `transferFrom` may return nothing at
  all, so a contract that checks the return value reverts on a token that is
  otherwise fine, and one that ignores the return value treats a failed transfer
  as a success. Fee on transfer tokens are common enough to assume.
- **Permissions are richer than `onlyOwner`.** An account can have several
  permission levels, each with its own threshold and set of keys, and a contract
  owner can be a multi-signature permission rather than a single address. "Only
  the owner can call this" needs the owner's actual permission setup, not just
  the modifier.
- **Contract creation and addresses.** Addresses are derived differently from
  Ethereum, and a contract address can be predicted the same way. CREATE2-style
  assumptions do not transfer.
- **The compiler and opcodes drift from solc's EVM output.** Reading the source
  is not always reading the bytecode; check the compiler version and settings the
  deployment used.

## What I look at first in a TRON contract

1. The permission model: who is the owner, is it a multi-sig, what are the
   thresholds, can a single key move funds.
2. Every place a TRC20 return value is checked, or not.
3. Resource assumptions: functions that can only be called by an account with
   enough energy, and what happens when it does not have it.
4. Freeze, unfreeze and delegation flows, which are TRON-specific and rarely
   modelled in the tests.
5. Whether the deployed contract matches the repository, which is the same check
   as on EVM and just as often skipped.

## Method

Fork at a pinned block where a fork endpoint is available, otherwise reproduce on
a local TVM node. Invariants over balances and permissions, handlers that only do
what a real account could do. The harness pattern is the same as
[evm-invariant-harness](https://github.com/bugshunter666/evm-invariant-harness).

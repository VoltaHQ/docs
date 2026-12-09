# Quantum Readiness

Stellar is moving to post-quantum signatures in stages (see Stellar's [quantum preparedness update](https://stellar.org/blog/foundation-news/stellars-quantum-preparedness-update)). This page explains what that means for Volta vaults on Stellar and what owners should do.

## Summary

- **Vaults need no upgrade.** A vault checks each owner's and executor's approval with Stellar's own account authorization, so it works with whatever signature schemes those accounts use.
- **A vault is as quantum-safe as its owners' keys.** If enough owners to reach the approval threshold still sign only with Ed25519 keys, a quantum attacker who can break Ed25519 could approve and execute proposals, including upgrades.
- **Owners migrate their own keys**, either by using a post-quantum smart account as their owner address today, or by adding a post-quantum signer to their existing `G…` account once Stellar supports it.

## Stellar's stages

| Stage | What changes | When |
|---|---|---|
| 1 | ML-DSA signature verification for contract accounts (CAP-87) | Live on mainnet since Protocol 30 |
| 2 | Post-quantum signers for classic `G…` accounts, optionally alongside Ed25519 | Planned for Q1 2027 |
| 3 | Ed25519 retired, with a recovery path for accounts that don't migrate | Prepared by Q2 2027; timing set by the threat and the community |

These dates are Stellar's plans and may change.

## How vault approvals work

Every vault action that needs an owner or executor (`propose`, `vote`, `execute`, `invoke`, `invoke_batch`, `revoke_proposal`) calls `require_auth()` on that address. Stellar then checks the approval according to the type of address:

- **A `G…` account:** its signers, their weights and the account's thresholds. Once stage 2 is live, an owner can protect every vault they're on, keeping the same address and with no vault proposal, by making the post-quantum signer **required**. Adding a post-quantum signer is not enough on its own: while the Ed25519 key alone can still meet the account's threshold, an attacker who breaks Ed25519 can still approve for that owner.
- **A `C…` smart account:** the account contract's own `__check_auth`. A smart account that verifies ML-DSA signatures can be a vault owner or executor today.

## What to do now

1. **Know your exposure.** A `G…` address is the account's Ed25519 public key, so it's already public. Count how many of your vault's owners sign only with Ed25519.
2. **Plan the stage 2 migration.** When your wallet supports post-quantum signers, change each owner and executor account so that no approval can be made without the post-quantum signer:
    - **Hybrid (recommended during the transition):** set the weights and thresholds so that only the Ed25519 and post-quantum signers together reach the threshold. For example, give each a weight of 1 and set the thresholds to 2.
    - **Post-quantum only:** set the Ed25519 key's weight to 0 once Stellar recommends retiring it.

    Check the result: if the Ed25519 key's weight alone meets the medium threshold, the account is still exposed.
3. **If you need post-quantum protection before stage 2**, make some owners ML-DSA smart accounts. Replace owners with a normal owner change proposal. See the limits below.

## Post-quantum smart accounts as owners

The vault's test suite includes a vault whose owner and executor are ML-DSA-65 smart accounts signing real authorizations. It has also been run on testnet:

| Measure | ML-DSA-65 owner |
|---|---|
| Signature size | 3,309 bytes per signer |
| Public key size | 1,952 bytes, stored once in the account contract |
| Vote transaction size | About 4.1 KB |
| CPU per vote | About 4.2M instructions, around 4% of the per-transaction limit |
| Vote fee on testnet | About 0.0024 XLM |

Current limits:

- **The dashboard can't yet sign as a smart-account owner.** It connects `G…` wallets and signs the whole transaction. A smart-account owner signs an authorization entry, and another account pays the fee. Smart-account owners currently need their own tooling to vote.
- **No mainstream Stellar wallet signs with ML-DSA yet.** Plan where the ML-DSA keys are held before relying on them.
- **Smart account contracts need their own audit.** Volta's test account contract is for testing only and is not for production use.
- **Passkeys don't protect against quantum attacks.** Passkey (secp256r1) signers are elliptic-curve keys too.

## Volta-operated keys

Volta holds no keys that can approve, execute or upgrade a customer's vault. Vaults are deployed and controlled by their owners.

When you deploy an asset from the dashboard, the vault becomes the asset's admin. If the dashboard creates a new issuer account, it also locks it so it has no signers. If you use an issuer account you already have, that account's keys still need migrating like any other.

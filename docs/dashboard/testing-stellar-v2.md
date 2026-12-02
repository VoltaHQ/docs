# Testing Stellar Vault v2

This guide tests the Stellar vault v2 controls end to end: timelocks, execution, cancellation, executor wallets, the reject threshold and batched calls. Test on **[dashboard.dev.voltacircuit.com](https://dashboard.dev.voltacircuit.com)** with **Stellar** and **Testnet** selected. v2 is on testnet only.

The contract side is documented in [Vault v2](../stellar/v2.md), and each dashboard flow in [Using the dashboard](flows.md#vault-rules).

## Setup

You need two dashboard accounts in **different organisations** and four testnet wallets. Use short timelocks (2 to 5 minutes) so a full cycle fits in one session.

| Wallet | Role | Dashboard account |
|---|---|---|
| Owner A | Vault owner; proposes | Account 1 |
| Owner B | Vault owner; approves | Account 1 (switch wallets) or a teammate |
| Owner C | Vault owner; rejects and cancels | Account 1 (switch wallets) or a teammate |
| Executor E | Executor only, not an owner | **Account 2**, in another organisation |

1. Follow the [testing guide setup](testing.md#setup) for each account: sign up, set up two-factor sign-in, fund each wallet with testnet XLM, and switch each wallet to **Testnet**. In the wallet picker, Freighter is listed as **Varial**.
2. With Owner A connected, create a Stellar testnet vault with Owners A, B and C and **2 of 3** approvals. New testnet vaults are created on v2.
3. Send some testnet XLM to the vault's `C…` address.

## Test checklist

| # | Test | Steps | Expected result |
|---|---|---|---|
| 1 | Set the vault rules | On the vault page, **Vault rules → Change rules**. Set the *Payment and contract call timelock* to 2 minutes, the *Owner, rules and upgrade timelock* to 5 minutes, add Executor E under **Executors**, then **Review and propose**. Approve with Owner B. | The review lists each changed rule with Executor E marked as added. With no timelock yet, the change runs on Owner B's approval and **Vault rules** shows the new values. |
| 2 | Rule validation | In **Change rules**, try a rules timelock shorter than the payment timelock, then a No-vote rule of 1. | The shorter timelock is refused. The No-vote rule shows *A minority could block proposals*. |
| 3 | Payment through the timelock | Send a payment with Owner A and approve it with Owner B. Wait 2 minutes on its page, then select **Execute** with any owner. | After approval: **Timelocked**, with when it becomes executable and when the window closes, and no vote buttons. After 2 minutes: **Ready to execute** without reloading. After executing: *Executed. The proposal ran on chain.*, then **Completed**, with who executed it. |
| 4 | Contract call through the timelock | Repeat test 3 with a call from **Tx builder**. | Same as test 3. The detail page shows the call's arguments as labelled rows. |
| 5 | Overview and sidebar | Set up three payments: one waiting for Owner B, one timelocked, one ready to execute. Connect Owner B and open **Overview**, then **Payments**. | **Open proposals** lists all three, grouped by what they're waiting for. The sidebar counts the one to approve and the one ready to execute, not the timelocked one. Payments has a **Ready to execute** tab with a count. |
| 6 | Switch wallets | On the Overview, switch to Owner C, then to a wallet that isn't on the vault. | The lists reload for each wallet. The outside wallet shows *Nothing open* and *This wallet is not a vault owner*. |
| 7 | Executor wallet | Sign in as Account 2 and connect Executor E. Propose and approve a payment as Account 1, then follow it as Account 2 and select **Execute** when it's ready. | *Your signing access* shows *This wallet is an executor*. Account 2 sees the vault and the payment while it waits for approval, while timelocked and when ready, never sees vote buttons, and can execute it. The detail page credits Executor E. |
| 8 | Cancel a timelocked payment | Get a payment to **Timelocked**. With Owner C, select **Propose cancellation** and confirm, then approve the cancellation with Owner A. | *Cancellation proposed. The owners vote on it like any proposal.* The cancellation isn't timelocked: on Owner A's approval the payment shows **Cancelled** and can't be executed. |
| 9 | Cancel a pending payment | Propose cancellation on a payment that is still waiting for approvals, and approve it. | The payment shows **Cancelled**. |
| 10 | Reject threshold | Change the No-vote rule to reject after 1 No vote, and execute the change after its timelock. Propose a payment with Owner A and vote No with Owner C. | The payment is **Rejected** at once. With the default rule, it's rejected only once 2 approvals can no longer be reached. |
| 11 | Rules timelock and cancelled proposals | Leave a payment waiting for approval. Remove Executor E in a rules change and approve it. | The rules change is **Timelocked** for 5 minutes, not 2, and the review marks Executor E as removed. After it executes, the earlier payment shows **Closed on chain** with no actions, and Account 2 no longer sees the vault. |
| 12 | Batch of calls | In **Tx builder**, enter a call, select **Add to batch**, and repeat for 2 or 3 token transfers. Propose the batch, approve it, wait for the timelock and execute it. | The detail page lists every call with its arguments, and executing runs all of them. **Add to batch** disappears once the batch reaches 10 calls. |
| 13 | Batch that fails | Repeat test 12 with one transfer larger than the vault's balance. | Execute fails, none of the transfers take effect, and the batch stays **Ready to execute**. Cancel it to close it out. |
| 14 | Removing a call from a batch | Stage 3 calls, tick the confirmation, then remove one call. | The confirmation clears, and you confirm again before proposing. |
| 15 | Actions outside the dashboard | Propose a payment in the dashboard, then approve it with Owner B using the `stellar` CLI or [Stellar Lab](https://lab.stellar.org) (`vote` on the vault). Also create a proposal there with `invoke`. | The dashboard payment moves to **Timelocked** within seconds without reloading. The CLI proposal appears marked *Read from the vault; not in your history yet*, and leaves the open lists once it closes. |
| 16 | Ready-to-execute notification | During test 3 or 7, wait until the payment is ready. | Within about 30 seconds, every owner and Executor E get one notification in the bell, and no duplicates afterwards. |
| 17 | Upgrade an older vault | Open a testnet vault created before v2. Try **Tx builder** and the rules page, then propose the upgrade and approve it. | Before the upgrade: the new-version notice, *This vault needs an upgrade first* and *Upgrade this vault first*. After it, every timelock is 0, payments run on approval as before, and the rules can be changed. |

### Optional: the 7-day window

Leave a payment at **Ready to execute** without executing it.

- 24 hours before the window closes, owners and executors get a second notification.
- After 7 days it shows **Window closed**, with no **Execute** button. The timeline shows that the approval completed and the execution window closed.

## Known limitations

- **v2 is testnet only.** Mainnet vaults stay on their current version until v2 is released there.
- **Without a timelock, the final approval runs the proposal** in the same transaction, as before v2. There's no separate execute step, so executors have nothing to do.
- **With a timelock, nothing runs when it ends.** The proposal waits at **Ready to execute** until an owner or executor executes it, for up to 7 days.
- **A rules, owner or upgrade change cancels every older open proposal**, including timelocked ones. Propose them again afterwards.
- **Open proposals are read from the vault contract**, covering the 100 most recent proposals on each vault.

## Reporting a problem

Include everything listed under [Reporting a problem](testing.md#reporting-a-problem), plus:

- The vault address and the proposal number
- The status the dashboard showed, and whether the wallet was an owner or an executor
- For timelock issues, the time you checked, and the executable and window-close times shown on the proposal

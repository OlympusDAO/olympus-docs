---
title: "V1 to V2 Migration (Legacy)"
description: "Legacy reference - the historical guide for migrating from Olympus V1 (sOHM) to V2 (gOHM), which introduced on-chain governance and auto-staking for bonds."
sidebar_label: "V2 Migration"
---

# V2 Migration

## Why do I need to migrate?

V2 migration introduces new features such as on-chain governance and auto-staking for bonds.

Transitioning from sOHM V1 to gOHM allows for multiple bonds to be taken at one time, as opposed to one bond per vesting period as it was in v1.

Partial liquidity will remain for v1 OHM while the migration is in progress. This provides sufficient liquidity for borrowers to close or move their borrowing position.

You can read more about this on the [Olympus Medium page](https://olympusdao.medium.com/introducing-olympus-v2-c4ade14e9fe).

:::note
For this article, we added V1 and V2 after each token name to help you differentiate between the old and new tokens. Partner websites, price aggregators, or your wallet will not display the version information.
:::

## What is the TLDR?

- wsOHM V1 (wrapped, staked OHM) will be replaced by gOHM (Governance OHM). They function exactly the same, but gOHM is set up for on-chain governance.
- OHM and sOHM tokens will have their identical V2 counterparts. OHM V1 becomes OHM V2, and sOHM V1 becomes sOHM V2.
- Token tickers will remain the same for V1 tokens. For example, after migration, your wallet will show "OHM" instead of "OHM V1". Make sure to update the token contract in your wallet with the [V2 addresses](../contracts/tokens) to show your balances.
- When migrating OHM V1 and/or sOHM V1, you will get gOHM in return. Although the token balance will be different (gOHM price is calculated differently, which is based on the Current Index), the **dollar amount remains the same.**
- After the migration, OHM V1 pools such as OHM-DAI will utilize OHM V2. This applies to new bonds as well. Partners like Abracadabra will only accept new deposits in gOHM. So, you will need to migrate if you want to use these features. **Otherwise, you can sit tight and migrate only when you want to.**

## What if I don't migrate?

You don't get to enjoy the new features introduced by V2. Some partners such as Rari Capital will only accept V2 tokens once they are deployed, so you would need to migrate if you want to spend more tokens (e.g. make new deposits) on these platforms.

:::note
You would not miss any rebase rewards if you don't migrate. Even if you chose to migrate at a later time, you will receive the same amount of gOHM that you would have received had you migrated immediately.
:::

## Gas fees are high now, will I lose my rebase rewards if I delay the migration?

No, you can migrate at your leisure once it goes live. The smart contract will keep track of your entitled rebase rewards so you wouldn't miss any of them.

## What is the migration process?

When the migration is live, the Olympus front-end will be updated to allow the migration of all your V1 tokens (i.e. OHM, sOHM, and wsOHM) to gOHM.

The migration process requires two steps: one to approve the contract for each of your V1 tokens, and another that actually migrates all your tokens to gOHM.

:::note
Each V1 token type requires its own approval step. For example, if you have OHM V1 and sOHM V1 in your wallet, you need to perform two token approvals, but only one migration operation (three transactions in total).
:::

## Can I migrate a specific type of V1 token and leave out the others?

No. You can either migrate all your V1 tokens (i.e. OHM, sOHM, and wsOHM) or none at all.

## Can I switch back to V1 tokens after migrating them to gOHM?

No, you can't switch back from gOHM to V1 tokens through our migration tool.

## How much gOHM can I expect from the migration?

The Index at the time of migration was `46.721314322` and will be used for the migration.

- For OHM v1 and sOHM v1 the amount of gOHM you will receive is `(amount of [s]OHM v1) / 46.721314322`.&#92;
  So if you have 10 OHM or sOHM you will receive `10 / 46.721314322` → `0.214035074678779` gOHM.&#92;
  That gOHM will be worth much more (s)OHM v2 than you had (s)OHM v1 because it accounts for missing rewards.
- For wsOHM you will receive exactly the same amount in gOHM.&#92;
  So if you have 0.5 wsOHM you will receive 0.5 gOHM.

:::note
As a reminder, if you're migrating from a non-index-based token (OHM, sOHM) to an index-based token (gOHM), you won't receive the same amount of tokens after the migration, but they still worth the same in dollar term.
:::

## Will my gOHM still earn rebase rewards?

Yes. Although gOHM does not change in quantity upon rebase like sOHM does, it still earns you rebase rewards. This is because the price of gOHM is tied to the Current Index:

$$
gOHM_{price} = OHM_{price} * CurrentIndex
$$

Every rebase event will cause the Current Index to go up, and your gOHM is worth more as a result (provided that OHM's price stays constant).

## How are bonds affected after the migration?

In V2, you can purchase multiple bonds of the same type without resetting the bond vesting period.

Also, there is no need to claim bond rewards and stake them manually, as this process will be automated. The bonders will receive their entitled sOHM at the end of the vesting period.

Learn more about how bonds will behave in V2 from the [Olympus Medium page](https://olympusdao.medium.com/introducing-olympus-v2-c4ade14e9fe).

## Is Olympus V2 audited?

All V2-related contracts are live, and some of them are still under audit process. We are working with Runtime Verification for the audit, and the results will be published once they become available.

## How to Wrap sOHM to gOHM

Users can wrap sOHM (v2) into gOHM. sOHM v1 cannot be wrapped: unstake it to OHM v1
and migrate instead (see [How to Migrate to V2](#how-to-migrate-to-v2)).

1. Go to the [Wrap section of Olympus App](https://app.olympusdao.finance/#/ohm/wrap).
   Select gOHM under the drop-down menu.

2. If this is your first time wrapping sOHM, you need to approve the smart contract
   to use your token. Click "Approve" and confirm the transaction on your wallet.

3. After the approval transaction is confirmed, enter the amount of sOHM that
   you wish to wrap. You can also hit "Max" for the full amount. Then, click "Wrap"
   and sign the transaction.

4. When the wrap transaction is confirmed, your gOHM balance will be updated.
   Please add the [gOHM token contract](../contracts/tokens#gohm) to your wallet
   if you can't see it.

## How to Migrate to V2

:::info
The old TokenMigrator contract has been defunded and is no longer functional. Migration is now handled by the **V1Migrator policy**, which uses an allowlist system.
:::

With the V1Migrator policy, eligible users can migrate their OHM v1 tokens to OHM v2.

**To migrate:**

1. Check if you are eligible for migration through the Olympus app or governance announcements.

2. Connect your wallet on Ethereum and go to [My Balances](https://app.olympusdao.finance/#/ohm/balances). Work through
   the legacy rows in order: **Unwrap** on wsOHM (gives sOHM v1), **Unstake** on sOHM v1 (gives OHM v1), then
   **Migrate** on OHM v1.

3. Approve the migration contract to transfer your OHM v1 tokens.

4. Execute the migration. The frontend will handle the allowlist verification automatically.

5. You will receive OHM v2 directly—no additional steps required.

:::note
Only users on the allowlist can migrate. Contact the Olympus team on Discord if you believe you should be eligible.
:::

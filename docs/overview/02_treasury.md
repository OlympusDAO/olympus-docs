---
title: "Olympus Treasury: Reserves Backing OHM"
description: "The Olympus Treasury holds the on-chain assets backing OHM: reserve assets and OHM liquidity positions. Reserves fund Cooler Loans and market operations."
sidebar_label: "Treasury"
---

# Treasury

The Treasury is a key component of the Olympus protocol. The Treasury represents all assets owned and controlled by the protocol.

The primary responsibility of the Treasury is to hold the reserves behind OHM and to provide OHM liquidity on open markets.

The treasury is comprised of reserves and OHM liquidity positions, which are held in the on-chain treasury contract. Reserves are held in stablecoins, including yield-bearing stablecoins, and in Cooler Loans: stablecoins lent to borrowers against gOHM collateral. Governance sets the treasury's major allocations and delegates day-to-day deployment.

**How backing is measured.** Liquid backing is the value of the treasury's liquid assets, excluding any OHM the treasury holds, including OHM inside its liquidity positions. Backed supply is the OHM not held by the protocol: total supply minus the OHM in the treasury and in protocol-owned liquidity. Liquid backing per OHM divides the first by the second. The Treasury Dashboard and the Olympus MCP report these figures live.

:::info
A full list of Olympus assets is available on the [Olympus Treasury Dashboard](https://app.olympusdao.finance/#/dashboard)
:::

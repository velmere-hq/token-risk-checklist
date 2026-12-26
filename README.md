# Token risk checklist

A plain checklist for reading a token contract before you trust it. Written by the team behind [Velmère](https://velmere.si).

This is general education. It is not investment advice and it is not a security audit. A checklist helps you decide where to look. It does not replace a human review of the code.

## 1. Who can change the rules

- **Minting.** Can anyone create new tokens after launch? If yes, who, and is there a cap?
- **Pausing and blocking.** Can an address pause transfers or block specific wallets?
- **Fees and taxes.** Can the owner change buy or sell fees? A fee that can be raised to a very high value is a way to trap holders.
- **Ownership.** Is ownership renounced, or only transferred to another wallet? Check the actual owner address on chain, not the label on a website.
- **Unclaimed ownership.** Can a stranger become the owner? In November 2017 someone took over a shared Parity wallet library that nobody had initialised, then destroyed it. [Every wallet that relied on it was frozen](https://github.com/openethereum/parity-ethereum/issues/6995), about $150 million at the time.

## 2. Can the code change after you read it

- **Proxy contracts.** A proxy can swap its logic later. Find out who holds the upgrade key. Renounced ownership does not settle this, because the upgrade key can belong to a separate admin.
- **Renamed upgrade functions.** Do not search only for `upgradeTo`. In the [original 2021 SQUID contract on BNB Chain](https://repo.sourcify.dev/56/0x87230146E138d3F296a9a77e497A2A83012e9Bc5) the function that replaces the code is called `approveTo`. Read the EIP-1967 admin slot as well as `owner()`: here the owner is empty, but one ordinary wallet still holds the upgrade right (read on 26 December 2026).
- **Timelock.** Is there a delay between an upgrade being announced and being applied?
- **Admin keys.** Is the admin a single wallet or a multisig? How many signers?
- **Updates after an audit.** An audit covers the code that was checked, not the version that comes later. Compare the audit date with the last change of the live code. [The Nomad bridge lost about $190 million in August 2022](https://www.halborn.com/blog/post/explained-the-nomad-hack-august-2022) after an update let unproven withdrawals pass as proven.

## 3. Liquidity

- **Where it sits.** Which pool, how deep, how much of the supply.
- **Who controls it.** Is the liquidity locked, burned or held by a wallet that can withdraw it?
- **What the lock covers.** Which pool is locked, what share of its LP tokens, and when do they unlock? A lock on a small pool can look impressive while most trading happens in another one.
- **Concentration.** If a few wallets hold most of the supply, price can move against you quickly.
- **Selling rules.** Can you sell at any time, or only under conditions? In 2021 many SQUID holders [could not sell because of an "anti-dump" rule](https://coinmarketcap.com/academy/article/i-lost-everything-how-squid-game-token-collapsed) while the price was still rising.
- **Growth that may not be real.** A rising price is not proof of demand. [A study of 34,988 meme coins](https://arxiv.org/abs/2507.01963) found signs of artificial growth in 82.8% of those that more than doubled. Check how much a few wallets hold and what happens to the pool if they sell together.
- **Exchange support.** If the token is moving to a new contract or chain, does your exchange support the move? Write down the last day to trade and the last day to withdraw. PNUT was up sharply in the week when [Bybit ended its spot trading](https://announcements.bybit.com/en/article/notice-of-pnut-delisting--artd7568f75fb51/) on 24 December 2026.
- **What a sale would cost.** A pool can look big and still be shallow for your size. Our free [liquidity check](https://velmere.si/en/tools/liquidity) reads live reserves on Uniswap V2, SushiSwap and V3 pairs with WETH and shows the loss for a given sale, plus what happens if most of the liquidity is pulled.

## 4. Permissions and delegation

- **External calls.** Does the contract call out to other contracts, and can those be changed?
- **Failed transfers.** Some tokens return `false` instead of reverting when a transfer fails. A contract that takes such a token without checking the result can record a deposit that never arrived. [ForceDAO lost about $367,000 this way in April 2021](https://www.halborn.com/blog/post/explained-the-forcedao-hack-april-2021).
- **Approvals.** Approve only the amount you need. An unlimited approval usually stays in place after the swap is done. Check what you have approved and revoke what you do not need.
- **Signatures, not only transactions.** Permit and Permit2 requests look like a harmless signature but can grant the same allowance as an approve. Paste the request into our free [pre-sign check](https://velmere.si/en/tools/pre-sign) to see what it does. Nothing is signed, sent or stored.
- **Fake signatures.** If a contract moves tokens on a signature, what does it do with an invalid one? In December 2021 the code of Polygon's MATIC token did not reject a broken signature and did not check the sender's balance. [About 9.28 billion MATIC was at risk and 801,601 MATIC was stolen before the fix](https://immunefi.com/blog/bug-fix-reviews/polygon-lack-of-balance-check-bugfix-review-2-2m-bounty/).
- **Delegation of account code (EIP-7702).** An account that delegates to contract code can behave differently from a plain wallet. Treat unexpected delegations as a warning sign.

## 5. Before you act

- Read the verified source if it exists. No verified source is a reason to be careful.
- Test with a small amount before a large one.
- Look at the first transactions and who funded the deployer.
- If anything above is unclear, treat that as information.

## About Velmère

Velmère is a risk intelligence tool for crypto and smart contracts. Basic checks are free at [velmere.si](https://velmere.si). Automated analysis is a first filter, not a full audit, and we say so in every report.

Found a mistake or want something added? Open an issue.

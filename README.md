<div align="center">

<img src="banner.png" alt="Calyx. Own real assets. Let them grow in private." width="100%">

### Own real assets. Let them grow in private.

Tokenized stocks, ETFs and treasuries on Robinhood Chain, wrapped in a privacy layer only you control.

<p>
  <a href="https://calyx.markets"><img src="badges/site.svg" alt="calyx.markets"></a>
  <a href="https://x.com/calyxmarkets"><img src="badges/x.svg" alt="X @calyxmarkets"></a>
  <img src="badges/chain.svg" alt="Robinhood Chain 4663">
  <a href="https://calyx.markets/rwa/shield"><img src="badges/shield.svg" alt="Shield live"></a>
  <a href="https://calyx.markets/rwa/private-perps"><img src="badges/private-perps.svg" alt="Private Perps live"></a>
  <a href="https://calyx.markets/rwa/privacy-baskets"><img src="badges/privacy-baskets.svg" alt="Privacy Baskets live"></a>
  <a href="https://github.com/calyxmarkets/verify"><img src="badges/bytecode.svg" alt="Bytecode reproducible"></a>
  <img src="badges/groth16.svg" alt="Groth16 zero-knowledge">
</p>

</div>

---

Markets were built so that everyone can see your hand. On-chain, it got worse: every wallet is a glass box, and every
balance, trade and transfer is public forever. **Calyx** is the sepal that guards a bud until it blooms. You keep custody,
you sign every move, and what you hold stays yours to reveal.

## Shield is live

<table>
<tr>
<td width="50%" valign="top">

**A shared private pool for ETH and USDG.**

Deposit, and your funds become encrypted notes that only your key can open. From there:

- **Send** privately to any Shield address
- **Swap** privately between ETH and USDG
- **Withdraw** to any wallet, with no link back to your deposit

Every move carries a zero-knowledge proof, made in your browser.

**[Open Shield →](https://calyx.markets/rwa/shield)**

</td>
<td width="50%" valign="top">

| | |
| --- | --- |
| Proofs | Groth16, made in the browser |
| Proving key | Calyx's own phase-2 ceremony |
| Tree | Poseidon, depth 32, every asset |
| Swaps | 10-minute batches at the Chainlink price |
| Swap fee | 0.10% of what a filled order receives |
| Upgradeable | No |
| Withdrawals pausable | Never |

</td>
</tr>
</table>

## Private Perps is live

<table>
<tr>
<td width="50%" valign="top">

**Leverage on US stocks and Ethereum, with positions nobody can see.**

- Long or short, market or limit, with take-profit and stop-loss, like any perps app
- Size, side, leverage, entry, liquidation price and PnL stay **encrypted**; only batch totals are public
- Orders settle in sealed batches at the **Chainlink price**: no slippage, nothing to front-run
- Liquidations need a **zero-knowledge proof**: there is no public list of liquidation levels to hunt

**[Open Private Perps →](https://calyx.markets/rwa/private-perps)**

</td>
<td width="50%" valign="top">

| | |
| --- | --- |
| Markets | ETH 25x · NVDA, TSLA, AAPL 10x · SPY, QQQ 15x |
| Proofs | Groth16 batch and close proofs, made in the browser and by the settler |
| Proving keys | Phase-2 ceremony, beacon at block 127,444,322 |
| Settlement | Sealed batches at the oracle price |
| Escape hatch | Anyone settles a waiting order after 6 h |
| Upgradeable | No |

</td>
</tr>
</table>

## Privacy Baskets is live

<table>
<tr>
<td width="50%" valign="top">

**Own a basket of tokenized stocks without a public trail.**

- Add USDG to one shared vault; your balance becomes notes only you can open
- Buy and sell baskets in fixed lots, sent by a relayer with a **PLONK** proof made in your browser
- Batches net buys against sells at the **Chainlink price**; only the difference is swapped
- Create your own basket from 17 listed assets

**[Open Privacy Baskets →](https://calyx.markets/rwa/privacy-baskets)**

</td>
<td width="50%" valign="top">

| | |
| --- | --- |
| One order | 25 USDG buy · 0.2 unit sell |
| Batch | ≥ 10 min and ≥ 5 orders |
| Refund | every lot after 24 h if unsettled |
| Slippage bound | 1 % from Chainlink |
| Fee | 0.10 % of settled volume |
| Setup | PLONK, universal (no ceremony) |
| Upgradeable | No |

</td>
</tr>
</table>

## How Shield works

<div align="center"><img src="flow.png" alt="Deposit, private balance, then send, swap or withdraw" width="100%"></div>

1. **Deposit.** ETH or USDG goes into the pool from your wallet, and a note commitment joins the tree.
2. **Hold.** Your balance is a set of encrypted notes. Your Shield key is derived from a wallet signature on your device and never leaves it.
3. **Move.** To send, swap or withdraw, your browser proves you own unspent notes in the tree without saying which. A relayer submits it and pays the gas, so a fresh wallet needs no ETH.

### Private swaps without a price you can be front-run on

Orders collect in **10-minute batches**. Buys and sells in the same batch cross each other at the **Chainlink price**. Only
the leftover touches the Uniswap v4 ETH/USDG pool, once, and **never more than 1% away from the oracle**. Anything that
does not fit inside that bound returns to your private balance. Nothing ever fills at a bad price.

## What stays private

| | Stays private | Visible on chain |
| --- | --- | --- |
| **Deposit** | What you do with it afterwards | Your wallet, the asset, the amount |
| **Send** | Sender, recipient, amount | That a send happened |
| **Swap** | Which orders are yours, where the output goes | Each batch's order sizes and totals |
| **Withdraw** | Which deposit it came from | Recipient, asset, amount |

The more people use the pool, the harder it is to link any withdrawal to any deposit.

## Shield contracts on Robinhood Chain (4663)

| Contract | Address | Role |
| --- | --- | --- |
| **CalyxShieldPool** | [`0xf0017CBE8E6D4D760d3E9D923C4CD36823d9306a`](https://robinhoodchain.blockscout.com/address/0xf0017CBE8E6D4D760d3E9D923C4CD36823d9306a) | Holds every note, verifies proofs, runs batches and payouts |
| **CalyxShieldExecutor** | [`0x6597d59ee34C44895669d23eff5189F7317f1664`](https://robinhoodchain.blockscout.com/address/0x6597d59ee34C44895669d23eff5189F7317f1664) | Swaps a batch remainder once on Uniswap v4 and hands it straight back |
| **JoinSplitVerifier** | [`0x19C00CBe332Cf5e5e598131910347ab45417d572`](https://robinhoodchain.blockscout.com/address/0x19C00CBe332Cf5e5e598131910347ab45417d572) | Groth16 verifier from the Calyx ceremony key |
| **PoseidonT4** | [`0x9735E268Bc86931848BB9f7B8D8A29B8C708d993`](https://robinhoodchain.blockscout.com/address/0x9735E268Bc86931848BB9f7B8D8A29B8C708d993) | Poseidon hash, three inputs: note commitments |
| **PoseidonT3** | [`0x30Bf4ff2a7918BCfBDc9F831f24c1A04356eD448`](https://robinhoodchain.blockscout.com/address/0x30Bf4ff2a7918BCfBDc9F831f24c1A04356eD448) | Poseidon hash, two inputs: the Merkle tree |

### Private Perps contracts

| Contract | Address | Role |
| --- | --- | --- |
| **CalyxPrivatePerps** | [`0x740297941f1efc0c102D62a9beb01576F73D80E6`](https://robinhoodchain.blockscout.com/address/0x740297941f1efc0c102D62a9beb01576F73D80E6) | Notes, hidden orders, batch settlement, funding and the liquidity vault |
| **PerpBatchVerifier** | [`0x225f1E3191629d82FdA612a9431e285dAB995A68`](https://robinhoodchain.blockscout.com/address/0x225f1E3191629d82FdA612a9431e285dAB995A68) | Groth16 verifier of the batch circuit |
| **PerpCloseVerifier** | [`0xbC22520df7049E3A48cC4F8619213f2630922713`](https://robinhoodchain.blockscout.com/address/0xbC22520df7049E3A48cC4F8619213f2630922713) | Groth16 verifier of the close circuit |

### Privacy Baskets contracts

| Contract | Address | Role |
| --- | --- | --- |
| **PrivacyVault** | [`0x1ABbEE31Ab1BC08E7BaD28D805B826003922B450`](https://robinhoodchain.blockscout.com/address/0x1ABbEE31Ab1BC08E7BaD28D805B826003922B450) | One shared vault: notes, proofs, batches, claims and withdrawals |
| **PrivacyBasketFactory** | [`0xFda8E993281894D0DF6237C601768e472fd9FA80`](https://robinhoodchain.blockscout.com/address/0xFda8E993281894D0DF6237C601768e472fd9FA80) | Creates baskets and registers them with the vault |
| **SpendPlonkVerifier** | [`0xE1730F1d857d13C982Ec7d9d50cBb1700296d3d6`](https://robinhoodchain.blockscout.com/address/0xE1730F1d857d13C982Ec7d9d50cBb1700296d3d6) | PLONK verifier for the spend circuit |
| **PublicBasketCreator** | [`0x1Af1e94aB31A03AfC4513e464EC30D89e9A09bA8`](https://robinhoodchain.blockscout.com/address/0x1Af1e94aB31A03AfC4513e464EC30D89e9A09bA8) | Lets anyone create a basket from listed assets |
| **CalyxFeeSink** | [`0xfc054cB816Ea53939A66d3213076ea6de776862C`](https://robinhoodchain.blockscout.com/address/0xfc054cB816Ea53939A66d3213076ea6de776862C) | Receives the 0.10 % protocol fee for the treasury |

### Baskets at launch

| Basket | Address | Recipe (weights in %) |
| --- | --- | --- |
| **CTECH** · Big Tech | [`0x9Fe2305d8FE785a25a0eD9e8166E3E8600eCECCc`](https://robinhoodchain.blockscout.com/address/0x9Fe2305d8FE785a25a0eD9e8166E3E8600eCECCc) | AAPL 25 · NVDA 25 · MSFT 20 · GOOGL 15 · AMZN 15 |
| **CCORE** · US Core | [`0x89B07869349359234f9FdA6981382Fc736257B7d`](https://robinhoodchain.blockscout.com/address/0x89B07869349359234f9FdA6981382Fc736257B7d) | SPY 60 · QQQ 40 |
| **CCHIP** · AI Chips | [`0x2E596F7625fFA3cCe7923da0013DA47860011AA6`](https://robinhoodchain.blockscout.com/address/0x2E596F7625fFA3cCe7923da0013DA47860011AA6) | NVDA 40 · AMD 30 · TSM 30 |
| **CCRYP** · Crypto Stocks | [`0x9a286b5936b5f987dFFdfA787951aa9AFe051464`](https://robinhoodchain.blockscout.com/address/0x9a286b5936b5f987dFFdfA787951aa9AFe051464) | COIN 50 · MSTR 50 |
| **CSAFE** · Safe Haven | [`0x00008406a79422289811CFFE9173697244d9CaC5`](https://robinhoodchain.blockscout.com/address/0x00008406a79422289811CFFE9173697244d9CaC5) | GLD 40 · SGOV 40 · SLV 20 |
| **CDISR** · Disruptors | [`0x43Bc4e2841109aB5465827d92707502464638360`](https://robinhoodchain.blockscout.com/address/0x43Bc4e2841109aB5465827d92707502464638360) | TSLA 35 · PLTR 35 · META 30 |

Every contract above is verified on [Blockscout](https://robinhoodchain.blockscout.com) through Sourcify. Do not take our word for it:

```bash
git clone https://github.com/calyxmarkets/contracts && cd contracts && npm ci && forge build
git clone https://github.com/calyxmarkets/verify ../verify && node ../verify/verify.mjs --out out
```

`verify` fetches the code of all 16 contracts from the chain, compares it byte for byte with your build, and checks every contract points at
the others. It ends with `All checks passed: the chain runs exactly this source.`

## Repositories

| Repository | What is inside |
| --- | --- |
| [**contracts**](https://github.com/calyxmarkets/contracts) | Shield and Privacy Baskets in Solidity 0.8.26, their Circom circuits, the Shield ceremony transcript, unit, fuzz, invariant, proof and fork tests |
| [**verify**](https://github.com/calyxmarkets/verify) | One dependency-free script that proves the chain runs exactly the source above |
| [**interfaces**](https://github.com/calyxmarkets/interfaces) | ABIs, addresses and TypeScript exports for Shield and Privacy Baskets |
| [**docs**](https://github.com/calyxmarkets/docs) | How Shield and Privacy Baskets work: notes, proofs, batches, fees, privacy and safety |
| [**api**](https://github.com/calyxmarkets/api) | Public APIs: Shield and Privacy Baskets state, batches and relayer quotes |

## Calyx Veil

Shield and Privacy Baskets are the first petals of **Calyx Veil**, Calyx's family of privacy tools. Dark Pools come next,
published here on the day they open.

---

<div align="center">

[calyx.markets](https://calyx.markets) · [X @calyxmarkets](https://x.com/calyxmarkets) · [Docs](https://calyx.markets/docs) · [Whitepaper](https://calyx.markets/whitepaper)

<sub>Calyx is an interface to markets that run on-chain. It never holds funds or keys. Nothing here is financial advice.</sub>

</div>

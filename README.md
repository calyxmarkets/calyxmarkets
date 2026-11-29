<div align="center">

<img src="banner.png" alt="Calyx. Own real assets. Let them grow in private." width="100%">

### Own real assets. Let them grow in private.

Tokenized stocks, ETFs and treasuries on Robinhood Chain, wrapped in a privacy layer only you control.

<p>
  <a href="https://calyx.markets"><img src="badges/site.svg" alt="calyx.markets"></a>
  <a href="https://x.com/calyxmarkets"><img src="badges/x.svg" alt="X @calyxmarkets"></a>
  <img src="badges/chain.svg" alt="Robinhood Chain 4663">
  <a href="https://calyx.markets/rwa/shield"><img src="badges/shield.svg" alt="Shield live"></a>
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

## How it works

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

## Contracts on Robinhood Chain (4663)

| Contract | Address | Role |
| --- | --- | --- |
| **CalyxShieldPool** | [`0xf0017CBE8E6D4D760d3E9D923C4CD36823d9306a`](https://robinhoodchain.blockscout.com/address/0xf0017CBE8E6D4D760d3E9D923C4CD36823d9306a) | Holds every note, verifies proofs, runs batches and payouts |
| **CalyxShieldExecutor** | [`0x6597d59ee34C44895669d23eff5189F7317f1664`](https://robinhoodchain.blockscout.com/address/0x6597d59ee34C44895669d23eff5189F7317f1664) | Swaps a batch remainder once on Uniswap v4 and hands it straight back |
| **JoinSplitVerifier** | [`0x19C00CBe332Cf5e5e598131910347ab45417d572`](https://robinhoodchain.blockscout.com/address/0x19C00CBe332Cf5e5e598131910347ab45417d572) | Groth16 verifier from the Calyx ceremony key |
| **PoseidonT4** | [`0x9735E268Bc86931848BB9f7B8D8A29B8C708d993`](https://robinhoodchain.blockscout.com/address/0x9735E268Bc86931848BB9f7B8D8A29B8C708d993) | Poseidon hash, three inputs: note commitments |
| **PoseidonT3** | [`0x30Bf4ff2a7918BCfBDc9F831f24c1A04356eD448`](https://robinhoodchain.blockscout.com/address/0x30Bf4ff2a7918BCfBDc9F831f24c1A04356eD448) | Poseidon hash, two inputs: the Merkle tree |

All five are verified on [Blockscout](https://robinhoodchain.blockscout.com) through Sourcify. Do not take our word for it:

```bash
git clone https://github.com/calyxmarkets/contracts && cd contracts && npm ci && forge build
git clone https://github.com/calyxmarkets/verify ../verify && node ../verify/verify.mjs --out out
```

`verify` fetches the code from the chain, compares it byte for byte with your build, and checks every contract points at
the others. It ends with `All checks passed: the chain runs exactly this source.`

## Repositories

| Repository | What is inside |
| --- | --- |
| [**contracts**](https://github.com/calyxmarkets/contracts) | Shield in Solidity 0.8.26, its Circom circuit, the ceremony transcript, unit, fuzz, invariant, proof and fork tests |
| [**verify**](https://github.com/calyxmarkets/verify) | One dependency-free script that proves the chain runs exactly the source above |
| [**interfaces**](https://github.com/calyxmarkets/interfaces) | ABIs, addresses and TypeScript exports for building on Shield |
| [**docs**](https://github.com/calyxmarkets/docs) | How Shield works: notes, proofs, batches, fees, privacy and safety |
| [**api**](https://github.com/calyxmarkets/api) | The public Shield API: pool state, batches, orders and relayer quotes |

## Calyx Veil

Shield is the first petal of **Calyx Veil**, Calyx's family of privacy tools. Dark Pools, ZK credentials and Privacy
Baskets come next, each published here on the day it opens.

---

<div align="center">

[calyx.markets](https://calyx.markets) · [X @calyxmarkets](https://x.com/calyxmarkets) · [Docs](https://calyx.markets/docs) · [Whitepaper](https://calyx.markets/whitepaper)

<sub>Calyx is an interface to markets that run on-chain. It never holds funds or keys. Nothing here is financial advice.</sub>

</div>

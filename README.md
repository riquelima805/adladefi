#  Adla DeFi Interface & WooSDK Template

Welcome to the repository for the standard DeFi interface used within the **Adla** (Fandom Finance) ecosystem. 

This React application was designed to operate seamlessly within the Adla app, connecting directly to an injected wallet. However, its modular architecture serves as the **official foundation for developers building on the WooSDK**.

If you want to create your own Layer 3 infrastructure, a DEX, or instantiate the **Woo Wallet**, this is your starting point.

---

##  How to adapt for WooSDK (Woo Wallet)

This code is pre-configured to look for the Adla wallet object (`window.adlaWallet`). To use this front-end as a base for the **Woo Wallet** or any other dApp powered by WooSDK, the change is simple and straightforward.

Simply change the global injected object and the method prefixes.

**1. Change the typing and detection:**
Change the interface from `window.adlaWallet` to `window.wooWallet` (or your wallet provider's name).

**2. Update the RPC methods:**
Replace the `adla_` prefix with the WooSDK standard. For example:
* From `adla_requestAccounts`  to `woo_requestAccounts`
* From `adla_sendTransaction`  to `woo_sendTransaction`

And so on in the `callBridge` function calls. The rest of the interface (UI/UX, state management, swap and stake calculations) will work perfectly.

---

##  Included Features

This interface is a complete DeFi package (A-Side & B-Side), ready for production:

* ** Home/Portfolio:** Total balance visualization, history chart (waveform), and asset distribution (allocation ring).
* ** Swap (Asset Remix):** Token exchange interface with price impact calculation, routing, and configurable slippage.
* ** Stake & Pools (Fan Club):** System to lock tokens, earn per-block rewards, and add/remove liquidity from pools.
* ** Governance (Fan Council):** Proposal voting system with percentage progress bars for community decisions.
* ** Activity Log:** Complete history of pending and confirmed transactions.
* ** Built-in Demo Mode:** Allows users to test the interface and all functions without needing the browser extension installed.

---

##  Provider Contract (Bridge)

The interface does not store private keys. It delegates all signatures and heavy interactions to the injected extension/wallet. The wallet needs to expose the following interface:

### Expected Methods
- `adla_requestAccounts` → `string[]` *(Opens the connection popup)*
- `adla_accounts` → `string[]` *(Silent query)*
- `adla_sendTransaction` → `{ txId }` *(Deposits and withdrawals)*
- `adla_swap` → `{ txId }`
- `adla_addLiquidity` / `adla_removeLiquidity` → `{ txId }`
- `adla_stake` / `adla_unstake` / `adla_claimRewards` → `{ txId }`
- `adla_vote` → `{ txId }`

### Expected Events (`provider.on`)
- `accountsChanged (string[])`
- `chainChanged (string)`
- `disconnect ()`

---

##  Running the project

To start the local development environment:

```bash
# Install dependencies
npm install

# Start the server
npm start

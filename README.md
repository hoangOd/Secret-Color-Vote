# Secret Color Vote — Private FHE Poll on Zama FHEVM (Sepolia) 🛡️🗳️

A compact dApp + Solidity contract for **privacy-preserving categorical voting**.
Voters submit an **encrypted choice** (`euint8`), the contract updates **encrypted counters** on-chain with Fully Homomorphic Encryption (FHE), and—after closing—the **public histogram** is revealed via `publicDecrypt`. **Individual votes are never stored or revealed.**

> **Contract:** `contracts/SecretColorVote.sol` (FHE `euint8` → encrypted `euint64[]` counters)
> **Frontend:** single-file UI (Ethers v6 + Zama Relayer SDK)

---

## ✨ Features

* 🔐 **No plaintext choices** — votes come as encrypted `euint8` + proof; only ciphertext counters are kept.
* 🧮 **Encrypted updates** — for each category: `counts[i] += (choice == i ? 1 : 0)` computed **under FHE**.
* 🚫 **One address → one vote** — participation fact is public, choice remains private.
* 📊 **Public histogram** — owner can publish category totals; **only numbers** are revealed, never who voted what.
* ⚙️ **Configurable categories** — `constructor(uint8 numCategories_)` sets the dimension.

---

## 🧰 Tech Stack

* **Solidity** `^0.8.24`
* **Zama FHEVM (FHE.sol)**: `@fhevm/solidity/lib/FHE.sol`
* **Network config**: `@fhevm/solidity/config/ZamaConfig.sol` (Sepolia)
* **Ethers** `v6` (ESM) + **Zama Relayer SDK JS** (browser)

> Set these in your frontend:
>
> ```js
> const CONTRACT_ADDRESS = "0x...";                 // deployed SecretColorVote
> const KMS_ADDRESS      = "0x1364cBBf2cDF5032C47d8226a6f6FBD2AFCDacAC"; // Zama Sepolia KMS
> const RELAYER_URL      = "https://relayer.testnet.zama.cloud";
> ```

---

## 🚀 Quick Start

### Prerequisites

* **Node.js** 18+
* **MetaMask** on **Sepolia** with a bit of test ETH
* A dev server that sets **COOP/COEP** headers (WASM workers need cross-origin isolation)

### Install & Compile

```bash
npm i
npx hardhat compile
```

### Deploy (example: Sepolia)

```bash
# deploy with your desired number of categories (e.g., 5)
npx hardhat run scripts/deploy.ts --network sepolia
# copy the deployed address into CONTRACT_ADDRESS in your frontend
```

### Serve the Frontend

```bash
node server.js
# open http://localhost:3000
```

*Any server is fine if it sets `Cross-Origin-Opener-Policy: same-origin` and
`Cross-Origin-Embedder-Policy: require-corp`.*

---

## 🖥️ Frontend Usage

**Cast an encrypted vote (category index 0..N-1)**

```js
// 1) Encrypt a single uint8 choice
const buf = relayer.createEncryptedInput(CONTRACT_ADDRESS, user);
buf.add8(choiceIndex); // 0..N-1

// 2) Encrypt -> get handle + attestation proof
const { handles, inputProof } = await buf.encrypt();
const hChoice = handles[0];

// 3) Submit vote on-chain
await contract.vote(hChoice, inputProof);
```

**Owner closes voting & publishes histogram**

```js
await contract.closeVoting();
await contract.publishHistogram(); // makes each counter publicly decryptable
```

**Read the public histogram**

```js
// Get all handles, then public-decrypt them in the browser
const handles = await contract.getHistogramHandles();
const out = await relayer.publicDecrypt(handles);

// 'out' maps handle -> encrypted value (as hex). Convert to numbers:
const counts = handles.map(h => Number(BigInt(out[h])));
/*
  counts[i] = total votes for category i
*/
```

---

## 📜 Contract API (summary)

```solidity
// Ownership
function owner() external view returns (address);
function transferOwnership(address n) external;

// Version
function version() external pure returns (string);
// "SecretColorVote/1.0.0-sepolia"

// Public info
function categoriesCount() external view returns (uint8);
function votingOpen() external view returns (bool);
function histogramPublished() external view returns (bool);

// Actions
function vote(externalEuint8 choiceExt, bytes calldata proof) external;
function closeVoting() external;          // onlyOwner
function publishHistogram() external;     // onlyOwner

// Histogram
function getHistogramHandles() external view returns (bytes32[] memory);
```

**Events**

```solidity
event Voted(address indexed voter);
event VotingClosed(address indexed by);
event HistogramPublished(uint8 indexed category, bytes32 handle);
event AllHandles(bytes32[] handles);
```

---

## 🔒 Privacy & Rules

* **Choice privacy**: individual selections are **never stored**; only aggregate counters exist.
* **One-person-one-vote**: `hasVoted` prevents duplicates (reveals participation, not the choice).
* **Public totals only**: after `publishHistogram()`, anyone can `publicDecrypt` per-category totals.
* Demo code — **not audited**; don’t use on mainnet without review. Do not commit secrets/mnemonics.

---

## 🧯 Troubleshooting

* **`Please switch to Sepolia`** → change/add network in MetaMask.
* **`SharedArrayBuffer` / COEP errors** → serve with proper **COOP/COEP** headers.
* **Relayer/KMS 5xx** → testnet hiccup; try later.
* **`Already voted` / `Voting closed`** → respect one-vote rule and timing.

---

## 📚 Useful Links

* Zama FHEVM Docs: [https://docs.zama.ai/fhevm](https://docs.zama.ai/fhevm)
* Solidity Guides (encrypted inputs, decrypt flows): [https://docs.zama.ai/protocol/solidity-guides/](https://docs.zama.ai/protocol/solidity-guides/)

---

## 📄 License

MIT — see [`LICENSE`](LICENSE).


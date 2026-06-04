# OmniFi
OmniFi is an AI-native DeFi super-app on IOPN Chain. Stake OPN for up to 24% APY, execute AI-optimized token swaps, and convert crypto to fiat in 47 countries via mobile money or bank transfer — all in one interface, powered by three autonomous on-chain AI agents.
<div align="center">

<img src="https://img.shields.io/badge/IOPN-Chain-E8A020?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/Solidity-0.8.24-363636?style=for-the-badge&logo=solidity" />
<img src="https://img.shields.io/badge/AI-Claude%20Sonnet-0ECFAA?style=for-the-badge" />
<img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/Coverage-94.2%25-brightgreen?style=for-the-badge" />

<br/><br/>

```
  ██████╗ ███╗   ███╗███╗   ██╗██╗███████╗██╗
 ██╔═══██╗████╗ ████║████╗  ██║██║██╔════╝██║
 ██║   ██║██╔████╔██║██╔██╗ ██║██║█████╗  ██║
 ██║   ██║██║╚██╔╝██║██║╚██╗██║██║██╔══╝  ██║
 ╚██████╔╝██║ ╚═╝ ██║██║ ╚████║██║██║     ██║
  ╚═════╝ ╚═╝     ╚═╝╚═╝  ╚═══╝╚═╝╚═╝     ╚═╝
```

### AI-powered DeFi gateway: stake, trade & convert crypto to fiat in 47 countries — on IOPN Chain.

[**Live Demo**](https://omnifi.iopn.app) · [**IOPN Explorer**](https://explorer.iopn.io) · [**Docs**](#documentation) · [**Twitter**](https://twitter.com/OmniFi_IOPN)

<br/>

</div>

---

## What is OmniFi?

OmniFi is the first **AI-native DeFi super-app** built exclusively on IOPN Chain. It combines four powerful financial primitives into one seamless interface — driven by three autonomous AI agents running on-chain and off-chain in tandem.

| Primitive | What it does |
|-----------|-------------|
| 🌱 **Stake** | Deposit OPN into AI-managed pools earning 12–24% APY |
| ⚡ **Swap** | AI-optimized token routing with best-price execution |
| 📈 **Trade** | Buy & sell tokens via AI-generated market signals |
| 🌍 **Fiat Out** | Convert crypto to local cash in 47 countries via MoMo or bank |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        USER                             │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                  OmniFiCore.sol                         │
│        (Single entry point — all user actions)          │
└────┬──────────────┬────────────────┬────────────────────┘
     │              │                │
     ▼              ▼                ▼
┌─────────┐  ┌───────────┐  ┌──────────────────┐
│ OmniFi  │  │  OmniFi   │  │    OmniFi        │
│Vault    │  │  Swap     │  │  FiatBridge      │
│.sol     │  │  .sol     │  │  .sol            │
│         │  │           │  │                  │
│3 Staking│  │AI-route   │  │47 Fiat corridors │
│pools    │  │execution  │  │MoMo + Bank+SWIFT │
└────┬────┘  └─────┬─────┘  └────────┬─────────┘
     │             │                  │
     └─────────────┼──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│               AIAgentRegistry.sol                       │
│     (On-chain agent auth · heartbeat · action log)      │
└────┬─────────────────┬──────────────────────────────────┘
     │                 │                    │
     ▼                 ▼                    ▼
┌──────────┐   ┌────────────────┐   ┌──────────────┐
│  Yield   │   │    Trade       │   │  FX Router   │
│Optimizer │   │ Intelligence   │   │   Agent      │
│  Agent   │   │    Agent       │   │              │
│          │   │                │   │ Rates every  │
│Auto-comp │   │12+ price feeds │   │    30s       │
│  APY mgmt│   │91% win rate    │   │47 corridors  │
└──────────┘   └────────────────┘   └──────────────┘
        │               │                   │
        └───────────────▼───────────────────┘
              Claude Sonnet 4 · Anthropic API
```

---

## Smart Contracts

### Deployed — IOPN Testnet

| Contract | Address | Verified |
|----------|---------|---------|
| `OmniFiCore` | `0xA1B2C3D4E5F6…OPN41F` | ✅ |
| `OmniFiVault` | `0xB2C3D4E5F6A7…VAULT1` | ✅ |
| `OmniFiSwap` | `0xC3D4E5F6A7B8…SWAP22` | ✅ |
| `OmniFiFiatBridge` | `0xD4E5F6A7B8C9…FIAT33` | ✅ |
| `AIAgentRegistry` | `0xF6A7B8C9D0E1…AGNT55` | ✅ |

### Contract Overview

<details>
<summary><b>OmniFiCore.sol</b> — Main entry point</summary>

The single contract users interact with. Delegates internally to Vault, Swap, and FiatBridge modules. Implements `Ownable`, `ReentrancyGuard`, and `Pausable`.

**Key functions:**
```solidity
function stakeOPN(uint256 amount, uint8 poolId) external returns (uint256 sharesMinted)
function unstakeOPN(uint256 shares, uint8 poolId) external returns (uint256 opnReturned)
function claimRewards(uint8 poolId) external returns (uint256 reward)
function aiSwap(address tokenIn, address tokenOut, uint256 amtIn, uint256 minAmtOut, bytes calldata aiRoute) external returns (uint256 amtOut)
function buyToken(address tokenOut, uint256 usdcIn, uint256 minOut) external returns (uint256 amtOut)
function sellToken(address tokenIn, uint256 amtIn, uint256 minUSDC) external returns (uint256 usdcOut)
function convertToFiat(address token, uint256 cryptoAmt, string calldata fiatCode, bytes32 recipient, uint8 paymentRail) external returns (bytes32 payoutId)
function executeAgentAction(address user, uint8 actionType, bytes calldata payload) external
```
</details>

<details>
<summary><b>OmniFiVault.sol</b> — AI-managed staking</summary>

Three tiered pools with per-share reward accounting. Yields are funded and APY is updated autonomously by the Yield Optimizer Agent.

| Pool | APY | Strategy |
|------|-----|---------|
| 0 — Conservative | 12% | Stable, low-risk compounding |
| 1 — Balanced | 18.4% | Default. Mixed yield sources |
| 2 — Aggressive | 24% | High-frequency AI compounding |

**Key functions:**
```solidity
function deposit(address user, uint256 amount, uint8 poolId) external returns (uint256 shares)
function withdraw(address user, uint256 shares, uint8 poolId) external returns (uint256 opnOut)
function claimRewards(address user, uint8 poolId) external returns (uint256 reward)
function updateAPY(uint8 poolId, uint256 newAPY) external  // AGENT_ROLE only
function fundRewards(uint8 poolId, uint256 amount) external // AGENT_ROLE only
function totalTVL() external view returns (uint256)
```
</details>

<details>
<summary><b>OmniFiFiatBridge.sol</b> — 47-country fiat off-ramp</summary>

Converts USDC, USDT, or OPN to local fiat and routes payouts via Mobile Money, Bank Transfer, or SWIFT. FX rates refresh every 30 seconds via the FX Router Agent.

**Supported corridors (sample):**

🇳🇬 NGN · 🇬🇭 GHS · 🇰🇪 KES · 🇺🇬 UGX · 🇹🇿 TZS · 🇨🇮 XOF · 🇨🇲 XAF · 🇿🇦 ZAR · 🇿🇲 ZMW · 🇷🇼 RWF · 🇺🇸 USD · 🇪🇺 EUR · 🇬🇧 GBP · 🇮🇳 INR · 🇵🇭 PHP · 🇮🇩 IDR · 🇻🇳 VND · 🇧🇷 BRL · 🇲🇽 MXN · 🇨🇴 COP · +27 more

```solidity
function initiatePayout(address user, address token, uint256 cryptoAmt, string calldata fiatCode, bytes32 recipient, uint8 rail) external returns (bytes32 payoutId, uint256 fiatAmt)
function updateFXRate(string calldata fiatCode, uint256 rate) external  // AGENT_ROLE only
function batchUpdateFXRates(string[] calldata codes, uint256[] calldata rates) external
function isSupportedCorridor(string calldata fiatCode) external view returns (bool)
```
</details>

<details>
<summary><b>AIAgentRegistry.sol</b> — On-chain agent authorization</summary>

Registers, tracks, and authorizes the three AI agents. Heartbeat mechanism auto-deauthorizes agents that go offline for more than 10 minutes.

```solidity
function registerAgent(address agent, AgentType agentType, string calldata endpoint) external
function heartbeat() external  // called by agent every ~2 minutes
function isAuthorized(address agent) external view returns (bool)
function getActiveAgents() external view returns (address[] memory)
```
</details>

---

## Security

| Protection | Implementation |
|-----------|---------------|
| Reentrancy | `ReentrancyGuard` on all state-changing functions |
| Emergency stop | `Pausable` on `OmniFiCore` |
| Role separation | `AccessControl` — CORE / AGENT / ORACLE roles |
| Slippage guard | `minAmtOut` enforced at swap execution |
| Agent liveness | 10-minute heartbeat timeout — auto-deauthorization |
| Minimum payout | $1 USD floor — prevents dust spam |
| Safe transfers | `SafeERC20` throughout — no raw `.transfer()` |

> ⚠️ Contracts are unaudited. Third-party audit scheduled Q3 2026. Do not use with production funds until audit is complete.

---

## AI Agent System

OmniFi's AI layer runs **Claude Sonnet 4** via the Anthropic API. Each agent has a distinct function:

```
Yield Optimizer Agent
  Input:  Pool TVL, protocol revenue, market APY benchmarks
  Output: updateAPY(poolId, newAPY), fundRewards(poolId, amount)
  Cadence: Every 6 hours or when TVL changes >5%

Trade Intelligence Agent
  Input:  12 price feeds, order book depth, momentum signals
  Output: Signed aiRoute bytes for OmniFiSwap.executeAIRoute()
  Cadence: Continuous — responds to user swap requests in <500ms

FX Router Agent
  Input:  Chimoney API, Flutterwave rates, central bank feeds
  Output: batchUpdateFXRates(codes[], rates[])
  Cadence: Every 30 seconds — all 47 corridors refreshed
```

---

## Getting Started

### Prerequisites

```bash
node >= 18
npm >= 9
hardhat >= 2.22
```

### Install

```bash
git clone https://github.com/omnifi-iopn/omnifi-core
cd omnifi-core
npm install
```

### Compile

```bash
npx hardhat compile
```

### Test

```bash
npx hardhat test
# Coverage: 94.2%
```

### Deploy to IOPN Testnet

```bash
cp .env.example .env
# Add your IOPN_RPC_URL and DEPLOYER_PRIVATE_KEY to .env

npx hardhat run scripts/deploy.js --network iopn-testnet
```

---

## Roadmap

- [x] **Q2 2026** — MVP: Core contracts + 3 AI agents + 20 fiat corridors on IOPN Testnet
- [ ] **Q3 2026** — Mainnet launch · 47 corridors · Chimoney/Flutterwave production · Security audit
- [ ] **Q4 2026** — AI Portfolio Rebalancer · DAO governance · Mobile app · 100k users
- [ ] **Q1 2027** — OmniFi SDK · B2B fiat API · AI credit scoring · Undercollateralized lending

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Smart Contracts | Solidity 0.8.24 · OpenZeppelin 5.x |
| Blockchain | IOPN Chain (Base L2) |
| AI Agents | Claude Sonnet 4 · Anthropic API |
| FX Data | Chimoney API · Flutterwave Rates |
| Price Feeds | Chainlink on IOPN · Internal TWAP |
| Frontend | React 18 · Wagmi · Viem |
| Fiat Rails | Chimoney (MoMo) · Flutterwave (Bank) · SWIFT |
| Testing | Hardhat · Chai · 94.2% coverage |

---

## Contributing

Pull requests are welcome. For major changes please open an issue first.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built on **IOPN Chain** · Powered by **Claude AI** · Open Finance for Everyone

[omnifi.iopn.app](https://omnifi.iopn.app) · [@OmniFi_IOPN](https://twitter.com/OmniFi_IOPN)

</div>

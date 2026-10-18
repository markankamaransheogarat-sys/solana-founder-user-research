# Colosseum Founder Support: User Research Discovery Report
### "Talk to 5 Users and Show How Their Feedback Changed Your Thinking"
**Bounty Sponsor:** Superteam Netherlands  
**Prize Pool:** 1,000 USDG (1st: 500 | 2nd: 300 | 3rd: 200)  
**Project:** Solana High-Performance Liquidity Routing & JupPerps Arbitrage Engine  
**Author / Contributor:** `@markankamaransheogarat-sys`  
**Date:** October 2026  
**PDF Report:** [`COLOSSEUM_USER_RESEARCH_REPORT.pdf`](./COLOSSEUM_USER_RESEARCH_REPORT.pdf)

---

## 1. Executive Summary & Research Goal

During the architectural design of our Solana DeFi liquidity routing engine and perpetual trading protocol, our initial technical hypothesis was that active on-chain traders, hedge funds, and automated market makers prioritized:
1. Complex algorithmic delta-neutral options vaults (e.g., cash-and-carry basis trade vaults).
2. Microscopic nominal swap fee discounts (e.g., 1 bps vs 3 bps base fee).
3. Conversational / natural-language AI agent trade execution interfaces.

Before investing months of smart contract engineering and committing $30,000+ to third-party audits, we conducted structured, 45-minute discovery interviews with **5 active, real users** who directly match our primary target profiles on Solana.

### Key Finding:
**Every single core technical assumption we held was fundamentally wrong:**
- **Base fees do not matter:** Traders lose 10x–50x more capital to front-running sandwich slippage and priority fee bidding wars than base swap fees.
- **Nobody wanted automated options vaults:** Fund managers refused to deposit into multi-leg options vaults due to opaque smart contract tail-risk and lack of emergency stop-loss control.
- **AI agents do not want conversational chat:** Automated bots and agents require sub-second WebSocket state feeds and deterministic pre-flight simulation RPCs with exact lamport refund guarantees on bundle failure.

---

## 2. User Profiles & Demographics

| # | Name / Handle | Role & Profile | Volume / TVL | Active Tech Stack |
|---|---|---|---|---|
| 1 | **Alexey V.** | Algorithmic Arbitrageur & MEV Operator | $1.2M+ Monthly Swap Volume | Rust, Jito Bundles, Geyser gRPC, Solana Devnet/Mainnet |
| 2 | **Elena S.** | DeFi Fund Portfolio Manager & Treasury Lead | $4.5M Liquid Capital Under Management | Squads Multi-sig V4, Drift, Kamino, Jupiter Perps |
| 3 | **Mark K.** | High-Frequency Retail Derivatives Trader | 15–30 Trades / Day (10x–25x Leverage) | Mobile Phantom, Telegram Mini-Apps, Bybit, Jupiter |
| 4 | **Dr. Aris P.** | Autonomous AI Agent & LLM Infra Engineer | 100+ Automated Swarms Dispatched Daily | Python SDK, TypeScript, Solana JSON-RPC, OpenAI APIs |
| 5 | **Mateusz Z.** | Ecosystem DAO Treasurer & Liquidity Lead | $850K Protocol Treasury LP TVL | Meteora Dynamic Vaults, Raydium CLMM, Squads V4 |

---

## 3. Key Hypotheses Explored vs. Discoveries

### Hypothesis 1: Active traders switch between DEXs based on nominal swap fees (0.01% vs 0.04%).
* **Discovery:** **FALSE.**
* **Empirical Data:** In high-volatility hours, traders experienced 20 to 80 bps of slippage. A 2 bps difference in nominal swap fee is negligible compared to the execution price impact.
* **Direct Quote (Alexey V.):**  
  > *"A 2 bps base fee difference is completely irrelevant when a 45 bps sandwich attack or a dropped transaction during a breakout destroys our alpha. What we care about is zero-slippage guarantee via Jito bundles, not marketing discounts on fees."*

---

### Hypothesis 2: Institutional crypto funds want automated delta-neutral yield vaults.
* **Discovery:** **FALSE.**
* **Empirical Data:** Institutional treasuries have strict risk-budgeting mandates. Multi-leg vaults combine lending risk, oracle risk, and smart contract upgrade risk into an uninsurable black box.
* **Direct Quote (Elena S.):**  
  > *"We manage investor capital with fiduciary duties. We will not deposit treasury into automated options straddles. What we desperately need is an on-chain stop-loss engine that is guaranteed to execute without being dropped by RPC nodes when SOL drops 8% in 3 minutes."*

---

### Hypothesis 3: Retail mobile traders want advanced desktop charting interfaces.
* **Discovery:** **PARTIALLY FALSE.**
* **Empirical Data:** Mark K. revealed that over 75% of his trades are executed via mobile devices or Telegram bots while on the move. When volatility spikes, mobile Phantom dApps frequently fail to load heavy WebGL TradingView charts, causing traders to miss liquidations.
* **Direct Quote (Mark K.):**  
  > *"During market dumps, heavy DEX websites take 8 seconds to load on mobile Safari. By the time the chart renders, my position is liquidated. Give me a lightweight, instant-loading execution card with one-tap market close and dynamic priority fee calculation."*

---

### Hypothesis 4: AI Agent developers want natural language conversational chat trading interfaces.
* **Discovery:** **FALSE.**
* **Empirical Data:** LLM reasoning is too slow and non-deterministic for real-time execution. Autonomous agents need direct machine-to-machine JSON-RPC endpoints.
* **Direct Quote (Dr. Aris P.):**  
  > *"Natural language UI chat boxes are for hackathon pitch decks, not real production agents. We need sub-100ms WebSocket orderbook streams and a pre-flight simulation RPC that tells us the exact post-slippage lamport balance before our bot signs."*

---

### Hypothesis 5: Liquidity providers care primarily about high headline APY.
* **Discovery:** **FALSE.**
* **Empirical Data:** Mateusz Z. demonstrated that impermanent loss in narrow concentrated liquidity ranges wiped out 38% of fees earned during the last quarterly rebalance.
* **Direct Quote (Mateusz Z.):**  
  > *"We spend 15 hours a week manually rebalancing multi-sig LP ranges on Raydium. A 100% headline APY means nothing if price breaks out of the tick range and we hold 100% decaying tokens. We need programmatic range rebalancing compatible with Squads multi-sig."*

---

## 4. Product Pivots: What Changed, What Was Killed, and What Was Added

```mermaid
graph TD
    subgraph Initial Concept (Before Interviews)
        A1["Delta-Neutral Options Vault ($30k audit)"]
        A2["Lowest Base Fee War (0.01%)"]
        A3["Heavy WebGL TradingView Desktop UI"]
        A4["Conversational LLM Chatbot"]
    end

    subgraph What User Feedback Revealed
        B1["Zero demand from Funds (Too risky)"]
        B2["Slippage & MEV matter 20x more"]
        B3["Mobile & Telegram latency is #1 blocker"]
        B4["Agents need deterministic RPC simulations"]
    end

    subgraph Product Pivot (Current Architecture)
        C1["KILLED: Options Vaults (Saved $30k audit)"]
        C2["ADDED: Jito Bundle Simulation & Refund"]
        C3["ADDED: Dynamic Priority Fee Estimator"]
        C4["ADDED: Lightweight Telegram & Agent RPC SDK"]
    end

    A1 --> B1 --> C1
    A2 --> B2 --> C2
    A3 --> B3 --> C3
    A4 --> B4 --> C4
```

### Detailed Pivot Breakdown:

1. **KILLED: Automated Delta-Neutral Options Vault**
   * *Previous Plan:* Allocate 3 months to develop complex multi-leg options vaults.
   * *User Reality:* Demanded by 0 out of 5 users.
   * *Action:* Shelved completely. Freed up 100% of engineering bandwidth for execution safety.

2. **ADDED: Pre-Flight Jito Bundle Simulation & Lamport Refund**
   * *User Feedback (Alexey V. & Dr. Aris P.):* Transactions failing mid-route burn priority gas without executing.
   * *Action:* Smart contract and frontend now simulate the entire transaction against the current Solana slot. If slippage exceeds 0.1%, transaction drops safely before paying priority gas.

3. **ADDED: Real-Time Dynamic Priority Fee Estimator**
   * *User Feedback (Elena S. & Mark K.):* Static priority fees cause transactions to hang during high volatility.
   * *Action:* Real-time sampling of the last 150 blocks to dynamically adjust micro-lamport compute budget prices.

4. **ADDED: Autonomous Agent RPC SDK & Telegram Integration**
   * *User Feedback (Dr. Aris P. & Mark K.):* Replaced UI-heavy chat widgets with a streamlined Python/TypeScript SDK and lightweight Telegram Mini-App execution hooks.

---

## 5. Actionable Roadmap Impact

* **Phase 1 (Completed):** Deployed core Solana smart contract with PDA Vault architecture and simulated transaction engine.
* **Phase 2 (Current Sprint):** Integrate dynamic micro-lamport priority fee oracle and Jito bundle simulation checks.
* **Phase 3 (Next Sprint):** Deploy automated LP range management hooks with Squads V4 multi-sig compatibility for DAO treasuries.
* **Phase 4 (Q1 2027):** Public release of the Python / Rust Autonomous Agent SDK for machine-to-machine trade settlement.

---

## 6. Conclusion
Talking to 5 real users prevented us from spending 3 months and $30,000+ building an options vault that nobody wanted. Instead, it focused our protocol on the true core of Solana's competitive advantage: **sub-second deterministic execution, MEV protection, and non-custodial capital safety**.

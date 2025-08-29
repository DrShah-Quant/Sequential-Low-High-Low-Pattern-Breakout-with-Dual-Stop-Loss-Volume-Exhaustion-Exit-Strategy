# **Sequential Low-High-Low Pattern Breakout with Dual Stop-Loss & Volume-Exhaustion Exit Strategy**

## 📌 Strategy Description

This strategy systematically detects **sequential Low-High-Low-High-Low structures** to capture **reversal breakout entries**.
It integrates **dual stop-loss protection** (percentage-based & structural) and exits using **volume exhaustion signals** for stronger capital preservation.

---

### **Steps Followed in the Strategy**

1. **Trend Classification**

   * Evaluates the last 4 close prices:

     * **Uptrend** → `1`
     * **Downtrend** → `0`
     * **Sideways/Unclear** → `-1`

2. **Macro Structure Detection**

   * Identifies **macro lows (L)** and **macro highs (H)**.
   * Forms the **entry signal sequence**:

     ```
     L1 < H1 < L2 < H2 < L3
     ```
   * This indicates a **Low-High-Low-High-Low breakout pattern**.

3. **Position Entry**

   * Once pattern confirmed:

     * Enters with **3% of available capital**.
     * If price < last buy → raises allocation to **5% of available capital**.

4. **Dual Stop-Loss Protection**

   * Stop-loss formula:

     ```
     stop_loss = current_price – max(0.08 × current_price, current_price – previous_low)
     ```
   * Combines **8% protection** and **macro low protection**.

5. **Volume-Exhaustion Sell Signal**

   * Condition:

     ```
     current_volume > 1.05 × avg_volume(3)
     AND close_price > open_price
     ```
   * Triggers **limit sell order** to capture gains.

6. **Forced Exit Condition**

   * If **macro lows fail** (fewer lows across cycles), reversal invalidates.
   * Strategy issues a **market sell order** to close positions immediately.

---

### 📊 **Trading Interpretations**

* **Buy Trigger** → Confirmed `L1 < H1 < L2 < H2 < L3` pattern.
* **Exit Trigger** → Volume spike exhaustion OR macro structure collapse.
* **Capital Deployment** → 3–5% of balance, scaling with price action.
* **Risk Management** → Dual stop-loss for layered safety.

---

## 🛠 Libraries Used

* **AlgoAPI** – for order placement & event-driven backtest.
* **datetime** – for timestamped order references.


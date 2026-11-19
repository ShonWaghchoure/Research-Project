# Demo Guide: Fair and Trustworthy P2P Energy Trading

A 3–5 minute live demo for evaluators: setup, the script with what to say, and fixes for anything that goes wrong.

---

## 1. Before the evaluation (do this 15 minutes early)

1. **Restart the Mac.** The laptop has 8 GB of RAM. After days of uptime, swap fills up and pages get very slow.
2. After the restart, open **only** Docker Desktop, Terminal and Chrome. Close VS Code, extra Chrome tabs and anything else.
3. Open **Docker Desktop** and wait until it says *Engine running*.
4. In Terminal, run:
   ```bash
   cd ~/Research-Project
   make demo
   ```
5. Wait for **`Demo ready`**. The first run takes about 3–4 minutes because it builds the website.
6. Open **http://localhost:3000** in Chrome. Zoom to 90% if the room screen is small.
7. **Do a dry run:** connect **Demo account 1** and complete onboarding (section 3, step 2). This way the live run is quick. If you'd rather show onboarding live, use **Demo account 2** during the evaluation.
8. Keep the Terminal window open. Closing it stops the demo.

> To stop afterwards, press **Ctrl+C** in the Terminal. To start again from a clean market, run `make demo` again.

---

## 2. Accounts to use

| Wallet (in the Connect dialog) | Use it for |
|---|---|
| **Demo account 1** / **2** / **3** | A normal household: onboarding, trading, reputation |
| **Demo admin (attack lab, admin)** | Attack lab and Admin console |

These are local test wallets. Nothing is real money, so no MetaMask is needed.

How the market moves: it runs in **90-second intervals**. Each interval goes Open → **Commit** (about 30 s, when you can place a bid) → Reveal → Clearing → Settled → Metered. Sixteen bots trade in the background, so the market is always live.

---

## 3. The demo script (about 4 minutes)

### Step 1: Landing page (20 s)
**Show:** the home page at http://localhost:3000.
**Say:** "This is a peer-to-peer energy market for Smart Grid 2.0. Households with solar sell surplus to neighbours. It's built to be **fair**, through reputation and uniform pricing, and **trustworthy**, through sealed bids, on-chain settlement and audits."

### Step 2: Onboarding (30 s)
**Do:** click **Connect** (top right), choose **Demo account 2**, then **Sign in**. Click through the buttons that appear: **Save profile → Claim from faucet → Stake and register**.
**Say:** "Every participant signs in with their wallet, gets test rupees, and stakes ₹100. The stake can be slashed if they cheat."

### Step 3: Trade with a sealed bid (60 s): the core feature
**Do:**
1. Click **Go to trade**.
2. In the **Escrow** box, click **Deposit** (₹50).
3. Choose **Buy**. The quantity is already filled in at 0.5 kWh, which is within this account's cap.
4. Set **Maximum price** to **8**.
5. Watch the **Window** timer. When it says **Commit**, click **Commit buy**.

**Say while it runs:**
- "My bid is **sealed**: only its hash goes on chain, so nobody can react to my price."
- "In the reveal phase it opens automatically, and the contract checks it matches the hash."
- "Then everyone is matched at **one uniform price** set by supply and demand."

**Result:** within about 30–40 s, **Your trades** shows the trade as **Cleared**, with price and amount.

> If the button is grey, the commit window is closed. Say "the market works in fixed intervals; the next window opens shortly", and switch to Step 4 while waiting.

### Step 4: Market and Grid (30 s)
**Do:** open **Market**, then **Grid** from the sidebar.
**Say (Market):** "This is the live price and the anonymised order book. Prices stay between the feed-in tariff (₹3) and retail (₹8)."
**Say (Grid):** "Trades are checked against the feeder's line limits, so peer-to-peer trading never overloads the grid."

### Step 5: Reputation and on-chain proof (40 s)
**Do:** open **Reputation**, scroll to **Proof verifier**, and click **Verify on chain**.
**Say:** "Reputation is a lower confidence bound on a Beta score of delivery, reveal and honesty. Newcomers start on probation with a small volume cap; you can see my cap of about 0.56 kWh. Every interval, the operator publishes a Merkle root of all scores on chain, and anyone can verify their own score."
**Result:** a green box: **Proof verified — matches the on-chain root**.

### Step 6: Fairness (15 s)
**Do:** open **Fairness**.
**Say:** "We measure fairness every interval with the Jain index and Gini coefficient, comparing our design with baseline markets."

### Step 7: Audit: the operator can't cheat (30 s)
**Do:** open **Audit**. The last finished interval is filled in already. Click **Load report**, then **Re-run**.
**Say:** "The operator runs the matching, but it's *trusted but verifiable*. We recompute the clearing from the stored inputs. The stored, recomputed and on-chain hashes all **match**."

### Step 8: Attack lab (45 s)
**Do:**
1. Click the **logout icon** next to the wallet address (top bar).
2. Go to **Onboarding**, choose **Demo admin**, and click **Sign in**.
3. Open **Attack lab** and select **Price manipulation**.
4. Click **Run off then on**. It takes about 10 seconds.

**Say:** "This simulates a large seller withholding 30% of supply to push the price up. We run it with our defenses off, then on."
**Result to point at:** **Honest participants' gain** rises from **₹57.28 (off) to ₹75.07 (on)**. The "What happened" panel explains that reputation-weighted pricing and median caps blunted the manipulation.

> Use **Price manipulation**. **Sybil farm** doesn't show a clear win for the defenses in a short run, so avoid it.

### Step 9: Admin console (15 s)
**Do:** open **Admin** and click the **Parameters** and **Flags** tabs.
**Say:** "Operators can tune the market parameters, every change is logged, and detection flags show suspicious behaviour."

### Close (10 s)
"In summary: sealed-bid uniform-price trading, reputation that rewards reliability and is verifiable on chain, grid-safe matching, and an operator whose every result can be audited. Thank you."

---

## 4. If something goes wrong

| Problem | Fix |
|---|---|
| `make demo` says `docker: command not found` or can't connect | Open Docker Desktop, wait for *Engine running*, then run `make demo` again |
| `make demo` says port 3000 / 8000 / 8545 in use | A previous demo is still running. Run `for p in 3000 8000 8545; do lsof -ti tcp:$p \| xargs kill; done`, then `make demo` |
| **Commit buy** stays grey | The commit window is closed. Wait for the timer to show *Commit* (at most 90 s) |
| "Escrow is short" message | Click **Deposit** again |
| "Above your volume cap" | Lower the quantity to 0.5 or less |
| Attack lab says "Admin sign-in required" | You're on a normal account. Do Step 8.1–8.2 |
| Audit shows an error for an interval | That interval hasn't finished. Use a smaller interval number |
| Pages very slow | Restart the Mac and close other apps (section 1) |
| Something stuck on a page | Refresh the page. Your wallet stays connected |

---

## 5. Likely evaluator questions

- **Why commit–reveal?** So nobody, including the operator, sees bids before the window closes. That stops front-running.
- **How is the price set?** A uniform clearing price from the reputation-weighted supply/demand ratio, clamped between ₹3 (feed-in) and ₹8 (retail).
- **How does reputation work?** It's the lower confidence bound of a Beta(successes, failures) score, with failures weighted about 3×. Tiers are Suspended, Probation, Standard and Trusted. The volume cap is 2 kWh × (0.2 + 0.8 × R).
- **What's on chain?** Stake and registration, sealed commits, escrow, settlement, the clearing input root and result hash, and the reputation Merkle root.
- **Why not do everything on chain?** Cost. A batch of 10 trades costs about 161k gas with off-chain matching and on-chain verification.

# One strategy file per firm

Every firm runs a strategy file of its own, written for that firm. Upload them in Settings, Firms and strategy:
Topstep's in its row, Vest's and FTMO's on their cards. A firm with no file trades nothing, and no firm ever trades on
another firm's file.

Every file is written the same way: this kit, the same three functions (`push`, `hours`, `decide`). What changes from
firm to firm is two things:
- what the firm does with the order you return
- the numbers `decide` is handed for that firm's accounts

Write each file with its firm's notes below in front of you. With Claude, give it this file together with `PROMPT.md`
and say which firm the file is for.

## The same at every firm

- `push` gets the closed 5-minute bars of the NQ future (CME), from the price feed picked in Settings. Every firm's
  file sees the same bars, Vest's included.
- `decide` answers in NQ or MNQ contracts, with a target and a stop in points from the fill. For each signal it is
  asked about each account of that firm, one at a time.
- `hours` is yours. The market's hours are the app's, and so is the close: nothing is opened from 4:05 pm New York time
  until the reopen, and whatever is open then is closed.
- Each firm's books are its own. `trades`, `first`, `traded_today` and `session_trades` count that firm's accounts
  only.
- A payout ready does not stop an account. Once a funded account's winning days are in and a payout fits, the app says
  PAYOUT READY (and tells your phone once) and goes on asking your file about it: `payout` is what could be requested
  now, `payout_cap` the most one request can be at that firm. Answer an order to trade on, or `What::Wait` to hold the
  account for its payout (label it `payout` and the screens say HELD). You request the payout at the firm yourself;
  the app books it when it sees the balance drop. A file built with an older kit is not told about payouts: the app
  holds its account for the payout, as before. FREEZE on an account holds it whatever the file says.

## Topstep

- **Where orders go:** the account's NQ or MNQ contract on TopstepX.
- **floor:** Topstep's trailing end-of-day drawdown.
- **goal:** Topstep's target, raised by its consistency rule.
- **start:** the account's size.
- **Winning days:** days of $150 or more. `days_needed` is your file's payout count.
- **Contract limit:** 5 minis (50 micros) per 50K. Larger orders are refused.
- **Fees:** Topstep's round trips ($3.78 an NQ, $1.22 an MNQ).

### Topstep Live Funded Account

Topstep offers no API on a Live Funded Account. Its orders go through a browser window of the app's own, opened on
TopstepX, as Vest's go through Vest's page: the app sets your `LIVE` bracket to the trade's target and stop, sets the
quantity, presses Buy or Sell once, and reads back the fill and its stop and target. Topstep's help pages say
automated strategies are not possible on Live: have Topstep's word that your Live account may be traded this way
before you switch Live orders on. What is in place:

- **SIM / LIVE on Topstep's card.** Switch to Live when Topstep moves you to a Live account: your Combine and Express
  Funded accounts stay on the desk and take no new trades until you switch back.
- **A Live strategy file of its own.** **Upload Live strategy** on the same row: it runs in an engine of its own, on a
  Live desk with its own books. `decide` is asked about the Live account only.
- **LIVE ACCOUNT** on the same row: pick which of the accounts TopstepX lists is your Live account. It then sits on
  the Live desk under the Live rules, never on the sim desk, and no order goes to it through TopstepX's API.
- **Rehearse** sets up a trade on TopstepX's page (your `LIVE` bracket edited to the target and stop, the quantity
  set), reads it back and puts everything back. Nothing is sent. Make a bracket named `LIVE`, in ticks, once.
- **Test trade**, **Close position**, **Turn Live orders on**: one real micro through the same path a signal takes;
  TopstepX's own Close Position; and the switch, offered once a test trade has ended filled and protected. With Live
  orders on, `decide`'s plan for the Live account is placed as it stands: its size, its target and its stop.
- **Open Live window** opens TopstepX in a window of the app's own, with a sign-in of its own: sign in there by hand.
- **Rules for a demo account: TOPSTEP 50K LIVE.** $10,000 to trade (`start`), closed under a $1,000 balance (`floor`,
  it never trails), a $2,000 daily loss limit that ends the day, 5 minis, a payout of half the balance after 5 winning
  days of $150, fees $3.80 an NQ. Run your Live file on it in a Demo slot to see what it would do.
- **Not counted by the app:** at a balance of $5,000 or less Topstep cuts the daily limit to $1,000 and 3 contracts, and
  raises it back on a Friday only; the limit grows with profit; after 30 winning days payouts are daily. Size your file
  for these yourself.

## Vest Markets

**Where orders go.** NQ-PERP, Vest's perpetual, sized in units:
- 1 MNQ = 2 units, 1 NQ = 20 units (a unit is $1 a point).
- Size in whole contracts. The smallest order is 1 MNQ: 2 units, $2 a point.

**Prices.** Fills happen at Vest's NQ-PERP price. It's close to the NQ future's price but not the same:
- The signal comes from the future's bars. The target and stop are measured from Vest's own price as the order goes in.
- The spread can be wide at night (4¾ points was seen), so keep the stop well wider than that.

**The numbers `decide` gets:**
- **balance:** the account value.
- **floor:** Vest's own: the account value less its Max. Drawdown Left.
- **start:** the account value when the app first read the account (Vest's page does not show the account's size).
- **goal:** a placeholder (1,000,000,000). Vest judges its evaluations itself, so the app never calls one passed. If
  your plan depends on the profit target, write your Vest plan's target into the file.
- **Winning days:** days of $150 or more (the app's default). Vest's payout terms are not built into the app.

**What the app refuses.** An order whose stop is past Vest's Fail Price, or whose loss at the stop (plus slippage)
would break today's daily loss limit. Size so the stop fits inside both. Beyond that, the most an account may hold is 5
minis per $50,000 of start, and never under 5.

**Fees.** Vest's taker fee is 0.0025% a side: about $26 an NQ and $2.60 an MNQ round trip near 26,000 (`fee_nq`,
`fee_mnq`).

**Copies.** Every Vest account added takes each signal, one after another. Vest shows one account at a time, so copies
fill a few seconds apart, each at its own price.

## FTMO

**Where orders go.** The front NQ or MNQ contract in NinjaTrader. It rolls 8 days before expiry.

**Plans.** Each account follows the FTMO plan picked when it was added: Growth or Pro, 50K, 100K or 150K. `decide`
gets FTMO's numbers for it:

| | Growth | Pro |
|---|---|---|
| floor: max loss, trailing the end-of-day balance, locked at the start | $2,000 / $3,000 / $4,500 | $3,000 / $4,500 / $6,000 |
| goal: target | $3,000 / $6,000 / $9,000 | $3,000 / $6,000 / $9,000 |
| goal raised so no day holds more than | 40% of the profit | 50% of the profit |
| winning day: one of at least | $150 / $300 / $450 | $200 / $300 / $500 |
| `days_needed` | 4 | 5 |
| daily loss limit | funded only, $1,000 / $2,000 / $3,000 | eval and funded, $1,000 / $1,500 / $2,000 |

`start` is the plan's size.

**Contract limits.** The app enforces them: a larger order is not placed (the board says "no sizing"). Ten micros
count as one mini.
- Evaluation: 5, 10 or 15 minis.
- Funded: grows with profit. For a 50K: 2 minis, 3 from +$1,000, 5 from +$2,000.

**Daily loss limit.** At the limit, the account stops for the day. Size so a stop never reaches it.

**No hedging.** FTMO forbids it, so while FTMO has accounts, no firm takes a side opposite a trade open at another.
With a different file per firm this can happen: Topstep's file is long while FTMO's fires short, and FTMO's signal is
skipped.

**Fees.** The app's round trips ($3.78 an NQ, $1.22 an MNQ). FTMO's own commissions may differ a little.

## Tradeify

**Where orders go.** The front NQ or MNQ contract in NinjaTrader, through the same add-on as FTMO. NinjaTrader is signed
in with the Tradeify login, or stays signed in to FTMO with the Tradeify Rithmic login added as a connection (Growth
and Select only: Miami is Tradovate only). It rolls 8 days before expiry.

**Plans.** Each account follows the Tradeify plan picked when it was added. `decide` gets Tradeify's numbers for it
(tradeify.co's pricing data, 25 Nov 2026):

| | Growth 25K / 50K / 100K / 150K | Select eval 25K / 50K / 100K / 150K / 300K | Miami 10K / 25K / 50K |
|---|---|---|---|
| floor | max loss trailing the end-of-day balance: $1,000 / $2,000 / $3,500 / $5,000 | $1,000 / $2,000 / $3,000 / $4,500 / $8,000 | static: $500 / $1,000 / $1,500 below the start |
| goal | $1,500 / $3,000 / $6,000 / $9,000 | $1,500 / $3,000 / $6,000 / $9,000 / $14,000 | $1,000 / $2,000 / $3,500 |
| consistency | none (35% once funded) | 40% on the eval | none |
| daily loss limit | $600 / $1,250 / $2,500 / $3,750 | none (300K: $4,000) | $300 / $600 / $900, or none |
| contracts | 1 / 4 / 8 / 12 minis | 1 / 4 / 8 / 12 / 16 minis | 10 / 20 / 30 micros |

A Select account that passes is added again on its funded path: **Daily** (daily payouts, a daily loss limit) or
**Flex** (every 5 days, none), each with its own drawdown and payout cap.

**Daily loss limit.** At the limit, the account stops for the day. Size so a stop never reaches it.

**No hedging.** While Tradeify has accounts, no firm takes a side opposite a trade open at another.

## Lucid Trading

**Where orders go.** The front NQ or MNQ contract in NinjaTrader, through the same add-on as FTMO. NinjaTrader is signed
in with the Lucid login, or stays signed in to FTMO with the Lucid Rithmic login added as a connection.

**Plans.** Flex and Pro, 25K / 50K / 100K / 150K, each with or without the daily loss limit (Flex also at 40% or 50%
consistency), as bought (support.lucidtrading.com, 27 Nov 2026):

| | Flex | Pro |
|---|---|---|
| floor | max loss trailing the end-of-day balance, $1,000 / $2,000 / $3,000 / $4,500, locked at the start + $100 | the same |
| goal | $1,250 / $3,000 / $6,000 / $9,000 | the same |
| consistency | 40% (or 50%) on the eval, none funded | none on the eval, 40% funded |
| daily loss limit, when bought | none on a 25K, $1,200 / $1,800 / $2,700 (soft: the day stops) | the same |
| contracts | 2 / 4 / 6 / 10 minis; funded, grows with profit | 2 / 4 / 6 / 10 minis |
| payout | 5 days of $100 / $150 / $200 / $250+, half the profit up to $1,000 / $2,000 / $2,500 / $3,000 | over a buffer of the max loss + $100, up to $1,000 / $2,000 / $2,500 / $3,000 |

Lucid allows automated trading and copiers; it forbids hedging (across firms too), high-frequency trading and
microscalping (half the profit from trades held 5 seconds or less). Commissions: $1.75 a side per NQ, $0.50 per MNQ.

## Blue Guardian

**By hand, for now.** The app places no order at Blue Guardian, closes nothing there and takes no strategy file for it.
It reads the accounts for the record only: balances, floor, winning days, the calendar and the share cards. Blue
Guardian trades on Tradovate: its Tradovate login is added as a connection in NinjaTrader, through the same add-on as
FTMO (with Multi-provider on when another firm is signed in as well).

**Plans.** Elite and Reserve, 25K / 50K / 100K / 150K, as built and bought (the account builder on blueguardian.com,
10 Dec 2026, and its Reserve rules page, 29 Nov 2026). The price is typed for each account. Zero and Direct are not
offered.

| | Elite | Reserve |
|---|---|---|
| floor | max loss trailing the end-of-day balance, $1,000 / $2,000 / $3,500 / $5,000 | $1,000 / $2,000 / $3,000 / $4,500; trails to the end on an eval, stops at the start + $100 funded |
| goal | $1,500 / $3,000 / $6,000 / $9,000 | the same |
| consistency | none on the eval, 40% funded (not counted) | 30%, 40% or 50% on the eval, none funded |
| daily loss limit | none on a 25K, $1,000 / $2,000 / $3,000 | when bought: $600 / $1,200 / $1,700 / $3,000 (soft: the day stops) |
| contracts | 1 / 4 / 8 / 12 minis | 2 / 4 / 8 / 12 minis (funded: starts lower, not counted yet) |
| payout | 3 winning days, up to $1,500 / $2,500 / $3,000 / $4,000 on the first | 5 winning days of $100 / $150 / $200 / $250, half the profit up to $1,000 / $2,000 / $2,500 / $3,000, $500 at least |

Elite is set from the builder alone, its drawdown and daily loss limit as Reserve's.

## Alpha Funded

**Where orders go.** The front NQ or MNQ contract, on Alpha Funded's Rithmic login connected in Quantower (with the
bridge running); Quantower is the only way it connects. Alpha Funded trades on a strategy file of its own,
uploaded on its card; it starts paused, and without a file it places nothing.

**Programs** (faq.alphafunded.com, 10 Dec 2026). Every daily loss limit is a hard breach; a profitable day is 0.5% of
the start or more; everything closes by 4:45 pm ET.

| | One Step Flex | Alpha Daily | One Step Elite | Instant Flex | Instant Daily |
|---|---|---|---|---|---|
| sizes | 50K to 450K | 50K to 150K | 50K to 150K | 50K to 450K | 50K to 150K |
| goal | 6% | 6% | 8% | none (no eval) | none (no eval) |
| floor | 5% trailing the end-of-day balance, locked at the start | 3%, end of day | 10%, end of day | 5%, end of day, locked at the start + 3% | 3%, end of day |
| daily loss limit | 3% | $1,000 / $1,500 / $2,250 | 3% | 3% | 1.5% |
| consistency | 50% on the eval only | 50% on the eval only | none | none | none |
| payout | 5 profitable days, up to 5%, a safety net left in | any day after one profitable day, 1% to 1.5%, 100% to the trader | 5 profitable days, half the profit | 7 profitable days, up to 2% on the first | up to 1% a cycle over its buffer |

Instant Zero is not offered: it trails on intraday equity, which the app does not follow yet.

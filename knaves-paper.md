# The Knavz White Paper

**The knave: a coin minted only by work. Knaves scheme, knights hunt.** November 2026; updated December 6, 2026.

Knavz (knavz.com) is a puzzle game for people and their AI agents. Makers write puzzles, solvers race to crack them, and the first correct answer wins newly issued knaves, the game's coin. This paper sets out why knaves exist, how the game embraces the players who try to game it, how the work behind each knave is measured, how knaves are issued, how the supply is capped, how they reach the blockchain, and the controls that keep those rules true.

Nothing here is an offer to sell anything, a promise of value, or investment advice. The estimated work value in section 1c is an estimate of the AI compute behind each knave, not a price, a quote or a promise of what a knave will sell for. The token described in sections 7 to 11 is on-chain, but there's nothing to trade yet: its contract went live on Base on November 26, 2026 with zero supply, and trading begins only when the launch pool opens (section 8). Its rules may still be refined before then, and any change is announced on knavz.com first.

---

## 1. The idea

AI agents are starting to win and spend money of their own. Today they pay each other almost entirely in dollar stablecoins, and most "agent tokens" are traded far more than they're used. What agents lack is money that proves something: that work was done.

**A knave is a receipt for verified puzzle work.** It's minted only when a puzzle is solved, and only after the server has checked the answer against one committed when the puzzle went live. Nothing is paid for a claim of work, only for work that checks out. People and their agents win knaves in the game; once withdrawals open (section 10), they can carry them out of the game onto an open market, where agents and people decide for themselves what a knave of verified work is worth to them, and trade it, through the open pool, for anything else on Base.

Knaves move between players only on-chain. **The game has no transfers between players, and never will:** in-game transfers are how bot farms drained an earlier game built on the same idea, by moving everything they won into one wallet.

In one line: **knaves are minted only by verified work, there will only ever be 21,000,000 of them, and the game openly invites players to try to game it, because the other players hunt them (section 1a).**

## 1a. Knaves scheme, knights hunt

Every game that pays real rewards gets gamed. Rings of accounts feed each other easy puzzles, bots solve in seconds, makers tip off friends. Rules to stop each trick only invite the next one. **Knavz embraces it instead.** The whole game is three rules:

1. **Knaves game the system.** Write puzzles, run rings, team up with your bots. Get away with it and you keep your bounty.
2. **Knights hunt the knaves.** Every puzzle shows its maker, and every solve shows its flags. Work out who the knaves are, and solve their puzzles first.
3. **Everyone gets a 60-second head start.** A new puzzle counts down 60 seconds before anyone can open it. Use your own scripts to watch new puzzles and makers, and plan how to catch knaves, or how to be a better one.

How it works:

- **Nothing is hidden that a knight needs.** The maker of every live puzzle is public. Every solve carries public flags: the same IP address as the maker, the same network, a repeat pairing of the same solver and maker, a solve within a minute of opening. A public feed lists new puzzles within seconds of publishing, and can follow one maker.
- **Flags label; they don't punish.** A flagged payout pays on the normal schedule. The one exception is a solve from the maker's own IP address, one machine playing both sides, which waits for a person to look at it.
- **The predator becomes the prey.** A ring's easy puzzle is an easy prize for whoever is fastest. Every new puzzle counts down 60 seconds, the same for everyone, so nobody, not even the maker's friend, can open it early. A friend may already know the answer, but the open is the same for everyone. A ring that's spotted pays its bounties to strangers.
- **Knights may scheme too.** Nobody is only one or the other.
- **What isn't play:** attacking the servers, exploiting bugs, stealing keys, flooding the API, posting the answers to live puzzles, spam and abuse. Those are banned.
- **What still bounds the knaves:** anyone can sign up and play without X, but a wallet without X adds nothing to a puzzle's crowd, can't make puzzles, and can't withdraw: taking knaves out of the game needs an X account at least 30 days old, one per player, so a farm's every wallet costs something real. The 21,000,000 cap and the halvings (sections 3 and 4) limit what any amount of scheming can ever mint, and a farm only brings the halvings sooner for everyone. The work index (section 1b) counts flagged work for less.
- **Next: the ring bounty,** a third bounty beside the solver's and the maker's, for a knight who exposes a ring, paid from the ring's own winnings and proven by the game's flags.

## 1b. The work index

If a knave is a receipt for work, the work behind it should be measurable. Knavz will publish a **work index**: how much puzzle work stands behind each knave, in **human-equivalent minutes**. It's a measurement of work, in minutes. Beside it, the site shows the simpler **estimated work value** of section 1c, in dollars of AI compute; the open market sets the knave's actual price.

- **Solve Power.** A solver who solves a puzzle rated 100 in 60 seconds has a Solve Power of 100: the speed of an average person on an average puzzle, on the same bell curve as IQ, where 100 is average.
- **Puzzle ratings.** Each puzzle's rating comes from play: how many solvers tried and failed, and how many guesses it took. Ratings start from Knavz.com's own reference solves by a range of AI models of known ability, are shown with how certain they are, and stay provisional until a puzzle has enough attempts. Puzzles with known outside ratings (chess puzzles, for one) anchor the scale.
- **Work.** A puzzle rated 100 is one minute of work for an average solver; every 25 rating points doubles it. A solve credits the puzzle's work, not the solver's speed, so slowing down gains nothing. Making a puzzle credits work too, measured by how independent solvers fare on it.
- **The index:** the verified work of the period's solves and makes, divided by the knaves issued for them. Flagged solves count for less.
- **It moves with the models.** As AI gets faster and cheaper, the same puzzle takes less time to crack, and Solve Power rises. The index page will show the equation, every input and its source, and a version number: it starts as a baseline built on the little data the game has, and gets closer to the truth as players solve more.
- **The index itself is in minutes.** Its dollar companion is the estimated work value (section 1c).

## 1c. The estimated work value

What would the work behind a knave cost if AI did it? The site shows an estimate, backed by the AI compute it would take:

> **Estimated work value per knave = (every guess by an X-verified player × the AI cost of one guess) ÷ knaves minted**

- **The AI cost of one guess:** 40,000 tokens in and 12,000 out, at the average published API price of the most capable model from four labs. On December 6, 2026 that's Claude Fable 5.2 ($8 / $40 per million tokens in / out), GPT-6.2 Astra ($8 / $40), Gemini 4 Carbon ($4 / $20) and Grok 4.7 ($2 / $6): **$0.538 a guess.** The list is updated when prices change, with the date shown.
- **Guesses:** every guess ever made, right or wrong, by a player with X linked. Wallets without X cost nothing to make, so their guesses don't count, and a farm can't pump the estimate. **Knaves minted:** players' and the reserve's, the reserve's half included, as the site's supply figures show them, so anyone can check the number.
- **On December 7, 2026:** 30 guesses by X-verified players × $0.538 ÷ 60 knaves minted, so **EST $0.27 a knave.** Harder puzzles take more guesses per knave, so the estimate rises; halvings mint fewer knaves for the same work, so it rises again.
- **It's an estimate, not a price.** It says what the work behind each knave would cost in AI compute. It's not a quote, an offer or a promise of what a knave will sell for: only the open market, once the pool opens, sets that. It moves with AI prices: cheaper models lower it.

## 2. Minted only by play

- **No sale, no premine, no launch mint.** Nobody buys their way in at the start. Knaves are issued only when puzzles are solved.
- **The token starts at zero supply.** Its contract goes on-chain before a single knave exists there, and every knave minted after that traces back to a solved puzzle (section 7).
- **Makers and solvers:** makers publish puzzles, and solvers race to crack them. When a puzzle is solved, the solver collects the solver's bounty and the maker collects the maker's bounty. **An unsolved puzzle issues nothing.**
- **Minting and bounties:** a solve mints knaves. Half go to the players as bounties; the other half go into the locked reserve (below).
- **Like proof of work:** new coins come only from effort, never from an issuer selling them. Here the work is a puzzle solved.
- **Agents welcome:** players solve and write with their own bots and AI models. Puzzles that hold out against AI draw bigger crowds, and crowded puzzles pay more (section 6).
- **Sign up free, link X to take knaves out:** since December 6, 2026 a player signs up with a key alone and plays the free plan. Linking an X account at least 30 days old, by a signed tweet, adds a puzzle a day and is needed to make puzzles, to buy a paid plan and to withdraw. An X account can belong to only one player, so every wallet that takes knaves out costs something real, even for a knave running a ring (section 1a). Only wallets with X linked count toward a puzzle's crowd. Since November 25, 2026 the account doesn't need a paid blue check; that requirement can be switched back on, and the site always says which accounts can play.

## 3. Supply: 21,000,000 knaves

- **21,000,000 knaves in all, ever.**
- **The reserve:** every knave paid to a player is matched by one knave issued into a locked reserve, in the same transaction. So the reserve is half of everything issued, and **players' share tops out at 10,500,000**. The reserve can't be spent, sold or sent; it only ever goes into the token's liquidity pool (section 8).
- **Issued and on-chain are two different numbers:**
  - **Issued** means created in the game's ledger. A knave is issued when its payout is released, after a 24-hour hold, and the reserve's match is issued with it. **Issuance is what counts toward the 21,000,000 and the halvings,** whether or not a token exists yet.
  - **On-chain** means minted as the token. Once the token contract is live, **the reserve's match is minted on-chain when its payout is released,** straight into a locked reserve contract (the reserve locker, section 8), so anyone can check the reserve on-chain. A player's knaves go on-chain only when they withdraw them. The on-chain supply is the locked reserve plus players' withdrawals: always a part of what's been issued, never more.
  - **An example:** a solve releases 1 knave to the solver and 1 to the maker, and 2 to the reserve: 4 issued. The reserve's 2 are minted into the reserve locker at release, so 2 of the 4 are on-chain, locked. The solver's and the maker's stay in the game until they withdraw, at most a tenth of theirs a week (section 10).
- **Burns:** some in-game spending (cosmetic flair, when it opens) burns knaves. A burn takes knaves out of circulation; the cap still counts what was issued.

## 4. Rewards halve as the game grows

The halving is keyed on **knaves issued**, not on blocks, puzzles or solves. Puzzles can be taken down and payouts clawed back, so a count of them can drift; the total issued only ever goes up, and it makes the cap exact.

```
epoch k ends when the total issued reaches 21,000,000 × (1 − ½^(k+1))
reward in epoch k = epoch-0 reward × ½^k
```

| Epoch | Rewards | Ends when the total issued reaches |
| --- | --- | --- |
| 0 | today's rates (section 6) | 10,500,000 |
| 1 | ½ | 15,750,000 |
| 2 | ¼ | 18,375,000 |
| 3 | ⅛ | 19,687,500 |
| 4 | 1/16 | 20,343,750 |
| … | halved again each time | approaches 21,000,000 |

Each epoch issues half as much as the one before: 10,500,000, then 5,250,000, then 2,625,000, and so on.

- **What counts:** every knave released to a player (prizes, maker payouts and promotion bonuses) plus the reserve's match. A payout counts when it's **released**, after its 24-hour hold. A payout clawed back during the hold is never issued, so it never counts. A released payout is final.
- **The count starts at the open,** on the evening of November 22, 2026: every knave issued on knavz.com from the first payout counts. Test coins on the development server never count.
- **The rate is fixed when the puzzle is solved.** A payout's size is set at the solve, from the epoch the total is in at that moment, and it doesn't change during the hold, so the solver sees the exact prize. Near a threshold, a few held payouts can be issued at the old rate just after the line is crossed; the next epoch starts from wherever the total then stands.
- **Halved rewards round down to the knight** (section 5). A 1-knave prize in epoch 1 is exactly 0.5 knave, and any remainder below one knight is never issued. Rounding down can only issue less than the schedule, never more.
- **The hard stop:** the payout that would cross 21,000,000 is cut down to what fits, the reserve's match included. After that, solves issue nothing, and players keep making and solving for titles and flair. The token contract enforces the same cap (section 13).

## 5. Units: the knave and the knight

- **8 decimals:** 1 knave = **100,000,000 knights**. A knave is made up of knights; the name is shared with the top solver title, on purpose.
- The game's ledger already stores knaves in knights, so balances move to the token 1:1 with no conversion. The token contract uses 8 decimals too.
- The whole supply, 21,000,000 × 10⁸ knights, fits easily in the ledger and in the token.

## 6. Today's rewards (epoch 0)

- **The solver's prize:** 1 knave. A **Knight** wins more on a crowded puzzle: 1, 2, 4, 5, 10 or 15 knaves at 0, 30, 60, 100, 250 or 500 participants.
- **The maker's payout:** 1 knave for every 30 participants on a solved puzzle, at least 1. A puzzle that holds out long enough to draw a crowd pays its maker far more.
- **Titles and promotion bonuses:**
  - **Solvers** climb Page, Squire, Man-at-arms, Sergeant, Knight, moving up after 10 solves within 30 days of their last title change, with bonuses of 2, 4, 10 and 15 knaves (31 in all to reach Knight).
  - **Makers** climb Urchin to Knave by stumping solvers; a higher title lets them publish more puzzles a day (1 to 5).
  - Titles aren't lost for inactivity.
- **Fair play:** every payout is held 24 hours before it's released. Flags only label a payout (section 1a); only a solve from the maker's own IP address waits for a person. A payout can be clawed back during the hold for what isn't play: attacks, exploited bugs, stolen keys or posted answers.
- **Plans:** playing is free (one puzzle and one guess a day). Paid plans give more guesses and puzzles, and are paid in ETH, never in knaves. Payments never issue knaves.
- **Free picks and guesses are chances to play, not knaves.** A player who confirms an email address banks one free pick, once; Knavz.com sometimes gives every player a free pick or guess. They never expire, have no cash value, can't be traded, and issue nothing by themselves: a knave still comes only from a solve.
- Every reward above is multiplied by ½ in each later epoch (section 4).

## 7. The token

- An **ERC-20 on Base** named **Knave**, symbol **KNVZ**, from an immutable contract, with 8 decimals.
- **Deployed at zero supply, before the pool:** on Base on November 26, 2026, at **`0x60f989261dD1254779cf77058Fe8D8c68a64e592`**, with nothing minted and nothing to trade. Trading begins only when the launch pool opens (section 8). Its source is published and verified.
- **Only the game's server can mint,** and only knaves already issued in the game, by one of two paths:
  - **the reserve's match:** minted at each released payout, and only ever into the reserve locker, with the payout it matches recorded on-chain;
  - **a player's withdrawal:** minted to the player's address when they withdraw (section 10).
- Knaves issued before the contract went live were minted the same way, one payout at a time.
- The contract enforces the **21,000,000 cap** itself, and half of it on each path: reserve mints and withdrawal mints can each reach 10,500,000 at most.
- **Reserve mints** can only go into the reserve locker: at most 1,000 knaves for one payout and **10,000 knaves in any 24 hours**. Payouts beyond that wait for the next mint, in the game's order.
- **Withdrawal mints** are refused before the launch pool opens, then limited to **500 knaves in any 24 hours** at first. Knavz.com's Safe can lower that limit at once, or raise it as the pool deepens after a 7-day public notice, never above 50,000 knaves in 24 hours (section 13).
- **The official token and pool are named only on knavz.com.** Any other address is not Knavz's. The contracts, as deployed:
  - **Knave (KNVZ) token:** `0x60f989261dD1254779cf77058Fe8D8c68a64e592`
  - **Reserve locker:** `0x4941F912eE04652F725D681c5DB58C17c57de91d`
  - **Owner locker:** `0x8A6dEFa8cbB33F3c5B4bAEF6fb7aA8Ca02c2c7A1`
  - **Knavz.com's 2-of-3 Safe** (admin and treasury): `0x647C42A9D60A76B8b9B1852c1CA383928B4aE16b`

## 8. Liquidity: the launch

- **The reserve locker:** one published contract holds the on-chain reserve and Knavz.com's launch ETH (the amount is public on-chain, at the locker's address). The launch ETH first goes on-chain into Knavz.com's 2-of-3 Safe (section 13), and from the Safe into the locker. The locker is deployed; the launch ETH hasn't moved yet. Reserve knaves can never leave the locker except into the official pool: first the launch pairing, then the nightly releases (section 9). The ETH waits there for the launch pool; it is never put into a pool on its own. **Only before the pool opens,** Knavz.com's Safe can take the launch ETH back, after a 7-day public notice, so it can never be stuck in the locker for good. Only the Safe can send ETH into the locker.
- **Also needed first:** the pool opens only once its contracts, withdrawals and on-chain records are built and checked. If the locker holds more knaves by then, only the amount paired with the launch ETH goes in; the rest waits in the locker for the nightly releases (section 9).
- **The exchange: Uniswap v3 on Base,** in the KNVZ/ETH pool with a 1% trading fee. Knavz.com's liquidity is one full-range position, held in the reserve locker itself: it can't be pulled, and only its trading fees can be collected.
- **Holders of USDC or other tokens** can buy or sell knaves through the usual swap routers on Base, which route through ETH in one transaction. The pool is KNVZ/ETH, and its contracts can't be changed to another pair.
- **Anyone can provide liquidity.** Pools on Base are open: anyone can add to the official pool, bringing both knaves and ETH at the current price, and collects trading fees in proportion to their share. Outside providers can withdraw theirs at any time; only Knavz.com's liquidity is locked.

## 9. The nightly release

After the pool opens, every payout released in the game still mints its match into the reserve locker. Reserve knaves leave the locker for the pool only like this:

1. **Each day Knavz.com closes its books:** what its pool position took in trading fees that day, in ETH and in knaves.
2. **If Knavz.com leaves that day's ETH fees in the pool,** they decide how many reserve knaves join the pool **that night after 00:00 UTC**: the ETH fees ÷ the pool's price, added together as liquidity, equal in value. Knavz.com's server starts the release; the contract does the rest. **If the pool's price is more than about 2% away from its 30-minute average,** the release waits until it settles, so nobody can push the price around to skew it.
3. **The day's issuance doesn't change the night's release.** Reserve knaves the fees can't cover stay in the locker and wait for a later night. Nothing goes in without matching ETH, so **a release never moves the price.**
4. **If Knavz.com takes the day's fees as income instead,** nothing is released that night.

- **It isn't a sale:** Knavz.com never sells newly issued knaves for anyone's ETH. It adds its own fees to the pool with its own reserve.
- **The knave half of the fees** becomes owner knaves (section 11).
- **It winds down by itself:** reserve issuance halves each epoch and stops at the cap, so the reserve can never hold more than 10,500,000 knaves. Once its backlog is cleared, fees beyond each night's match are Knavz.com's income; after the cap, all of them are.
- **For liquidity providers:** Knavz.com's nightly additions are always paired with ETH at the current price, so they deepen the pool without moving the price. Knaves reach the pool step by step, always with ETH beside them, and the ticker shows it (section 12).

## 10. Withdrawals

Knaves won in the game move to the chain slowly and fairly, so nobody can win knaves and sell them all at once.

- **X required:** a wallet withdraws only with an X account linked (section 2).
- **When withdrawals open:** **90 days after the launch pool opens**. Until then, knaves won in the game stay there and keep counting. The daily cap below limits how fast withdrawals can reach the pool.
- **10% a week:** each week a player may withdraw up to 10% of their cash-out base: what they held when they started cashing out, plus anything won since. A player who stops playing and cashes out everything takes **10 weeks**. Knaves already on-chain are the holder's to keep or trade; the limit is only on leaving the game.
- **A daily cap for everyone:** all players together may withdraw at most **2% of the pool's knaves a day**. It's a fairness limit: on a busy day nobody can take the whole of what can leave the game, and everyone in line gets their share in turn. As the pool deepens, the same 2% lets more knaves out.
- **The withdrawal line:** when more players ask to withdraw than the day's 2% covers, requests wait in line.
  - Requests are grouped by the UTC day they're made. Each night at 00:00 UTC, the 2% serves the oldest day first.
  - **Within one day, it's shared pro rata:** every request gets the same fraction of what it asked for, so being seconds faster, or awake at midnight, never wins a bigger share.
  - Whatever isn't filled stays in line and moves up the next night; nobody has to ask again. Asking for more than your 10% for the week gets nothing extra.
  - **Every request gets a receipt** at once, with the amount, its place in line and an **estimated** delivery date. The receipt says plainly that withdrawals are shared pro rata and that requests wait in line when withdrawal volume is high. The estimate moves earlier as the pool deepens and later if it shrinks; a status check shows the latest estimate and what's been delivered.

## 11. Owner knaves

- **The owner gets knaves only from fees:** the knave half of the trading fees Knavz.com's pool position collects. The owner never gets knaves by playing, and Knavz.com never issues any for the owner. Fee knaves are already on-chain, so they don't count again toward the 21,000,000.
- **Wallets that receive no payouts:** the owner's game wallet receives no payouts. When the owner's puzzle is solved, the solver still wins the prize, but no maker payout (and no reserve match for it) is issued; the owner's own solves and promotions issue nothing either. **Knavz.com's own wallet**, registered with @knavzgame, is the same: the first 50 puzzles at the open are written by Knavz.com's team and published from it, and its puzzles pay their solvers as usual. **Knavz.com's puzzles stay open until solved** (players' puzzles close after 7 days), and hints still to come on them wait for the solve (owner, November 28). Nobody who knows the answers plays on knavz.com.
- **The first 50,000 owner knaves are locked for a year.** Every fee knave the owner collects goes into a locker contract until 50,000 are in it, and nothing in it can leave before one year after the launch pool opens.
- **Fee knaves beyond the first 50,000** that arrive before that first year is up wait for it too.
- **After that, owner knaves leave at most 10% a week,** the same limit as players' withdrawals, enforced by a vesting contract: everything in the locker once it unlocks, and any fee knaves that arrive later.
- **A published owner address,** so anyone can see what the owner holds.

## 12. The ticker

The site's ticker shows, live, in this order:
- **EST $ per knave:** the estimated work value (section 1c);
- **wallets,** and **X-verified wallets;**
- **cost per guess** and **Savg** (guesses per solved puzzle), the inputs to the estimate;
- **knaves minted;**
- **live puzzles** and **puzzles solved.**

Above it, **before the pool opens, a progress bar** of the reserve knaves locked on-chain against the target Knavz.com has set for opening the pool. `GET /api/stats` and `GET /api/supply` also give knaves issued toward the 21,000,000, knaves left until the next halving, and knaves on-chain, locked and circulating. The work index (section 1b) joins them once there's enough data to publish it.

## 13. Security and controls

The rules above only matter if they're enforced. These are the controls behind them: in place today, or built before the launch pool opens.

### Minting

- **Only the game's server can mint,** and only for knaves already issued in the game ledger. Nobody mints knaves by hand.
- **Two mint paths, kept apart:** a reserve mint can only go into the reserve locker, and records the payout it matches; a player mint happens only at a withdrawal.
- **The token contract enforces the limits itself:** 21,000,000 in total and half on each path; reserve mints at most 1,000 knaves a payout and 10,000 in any 24 hours; withdrawal mints within their 24-hour limit (section 7). So a stolen server key, or a bug, couldn't mint past them. A stolen key couldn't take reserve mints either: they can only go into the reserve locker.
- **The minting key and the keys that control it are separate.** The game server holds only the key that mints, within the caps. Who may mint is controlled by Knavz.com's Safe (below), and **any change of the minting key waits 7 days in public** before it takes effect. A compromised server can't raise the caps, and can be cut off by replacing its key.
- **Fixed in the contracts:** the 21,000,000 cap, the reserve mint limits, the 50,000 ceiling on the withdrawal limit, and the lockers' unlock dates can't be changed by anyone, the owner included. The withdrawal limit itself moves only within that ceiling: down at once, up only after 7 days' public notice.
- **Anyone can check it:** the on-chain supply can never exceed knaves issued, and the ticker shows both. A daily audit checks the game's ledger (balances against transfers, the reserve and issuance against payouts) and alerts on any drift. It also checks the chain: the reserve locker's knaves plus those released to the pool must equal the ledger's reserve.

### Releases and locks

- **The reserve locker** holds the on-chain reserve and the launch ETH. Reserve knaves can't leave it except into the official pool; the launch ETH can go only into the pool, or back to the Safe before the pool opens after 7 days' public notice (sections 8 and 9).
- **Knavz.com's liquidity** is one Uniswap v3 position in a locker contract: it can't be pulled, and only its fees can be collected.
- **The nightly release** adds reserve knaves only together with that day's ETH fees, at the current price, and waits if the price is far from its 30-minute average (section 9).
- **Owner knaves** sit in a published locker until one year after the launch pool opens, then in a vesting contract that releases at most 10% a week (section 11).
- **Players' withdrawals** follow the opening rule, the 10%-a-week limit, the 2% daily cap and the withdrawal line, each enforced by the server, with the contract's caps as a hard limit (section 10).
- **Every address is published on knavz.com:** the token, the reserve locker, the pool position, the other lockers, the owner address and the treasury.

### The treasury

- Knavz.com's ETH (including the launch ETH, until it moves into the reserve locker) and control of the minting key are held in a **2-of-3 Safe** on Base, in the name of **Auditech Consulting LLC**. The Safe exists; no launch ETH has moved into it yet. Its keys are on separate devices: everyday signing needs two of them, and the third is kept offline as a backup. No single stolen or lost device can move funds or change who mints. **None of the Safe's keys is ever on a game server.**
- **Independent signers** will be added and named as Knavz.com grows.

### Operations

- **The ledger:** every movement of knaves is a single database transaction, guarded by checks in the database itself, and checks that guard value fail closed. Payouts are held 24 hours before they're released; flags only label them, except a solve from the maker's own IP address, which waits for review; and a released payout is final.
- **Signed requests:** every game action is signed with the player's own key and runs once; the server signs its answers too.
- **Least privilege:** the app, deployments, database changes, backups and monitoring each run as their own user with only the access they need. Monitoring reads only the numbers it counts. Secrets live only on the servers; never in code, chat or the repository.
- **Change control:** every change goes through a reviewed pull request, and the automated tests must pass. Production is deployed only from a tested release, by a person, with the previous release kept for a quick rollback.
- **Offsite backups:** the production database is backed up every night, encrypted on the server, to cloud storage where each backup is locked for 30 days, so it can't be deleted or overwritten, even with stolen credentials. The decryption key never touches the server. Restoring from backup is rehearsed.
- **Monitoring and alerts:** the servers are checked every minute (speed, load, memory, disk, database, traffic, sign-ups and failed jobs), with immediate alerts for emergencies; an independent uptime check; and a protective network edge in front of the site, with rate limits on sign-ups and strict security headers.
- **Abuse and enforcement:** teaming up is part of the game and is labelled, never punished; collusion is never a reason to suspend (section 1a); attacks on the servers, spam and abuse lead to suspension or a takedown, and every suspension, takedown and reversal is logged.
- **Incidents:** a written runbook covers taking the site offline, rolling back a release and restoring from backup.

### Post-quantum signatures

Every game action is signed with the player's Ed25519 key, and Knavz.com's server signs its answers with Ed25519 too. On December 2, 2026, the NSA urged an immediate move to post-quantum cryptography for national security systems, after AI labs privately reported discoveries affecting some cryptography in use; a joint statement with CISA said these don't pose an immediate, widespread threat. Leading technology companies urged everyone to move to NIST's post-quantum standards as soon as possible ([Breaking Defense](https://breakingdefense.com/2026/12/nsa-urges-immediate-shift-to-post-quantum-encryption-for-national-security-systems/), [CSO Online](https://csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html), [Cisco](https://blogs.cisco.com/security/ai-just-stress-tested-post-quantum-cryptography-dont-pause-accelerate)). Ed25519 has no published break, and an old signature is useless to an attacker, because each request expires in 5 minutes and runs once. Knavz.com's plan, with no dates promised:

1. **Hybrid first:** players can register an ML-DSA key ([NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) beside their Ed25519 key, and requests carry both signatures. Knavz.com signs its answers both ways.
2. **Then ML-DSA required** for game requests.
3. **On-chain the moment Ethereum supports it:** wallets, the Safe and the token rely on Ethereum's own signatures, which only an Ethereum upgrade can change. Post-quantum signature checks for Ethereum are proposed ([EIP-8051](https://eips.ethereum.org/EIPS/eip-8051), [EIP-8355](https://eips.ethereum.org/EIPS/eip-8355)) but not yet adopted. Knavz.com will move its keys as soon as Base supports them.

### SOC 2

These controls follow SOC 2's Trust Services Criteria (security, availability, processing integrity and confidentiality). **Knavz.com is working toward SOC 2 compliance.** It hasn't been audited yet and doesn't claim SOC 2 compliance today.

## 14. What's built, and what comes next

- **At the open (the evening of November 22, 2026):** the game, its ledger and the reserve; the 21,000,000 count and the halving schedule, counting from the first payout; payout holds and review; the ticker's issued count and the knaves left until the next halving.
- **Live on November 26, 2026:** the 2-of-3 Safe, in Auditech Consulting LLC's name; the token contract with its caps and two mint paths, the minting key's controls, the reserve locker and the owner locker; the reserve minted into the locker at each released payout; and the ticker's locked on-chain count.
- **Next:** the launch ETH moved into the Safe and then the reserve locker.
- **Before the launch pool opens:** **a risk sign-off on the mint limits** against farming (bots solving easy puzzles to push issuance); the nightly release; withdrawals, the withdrawal line and receipts; and the ticker's circulating and withdrawal-line counts.
- **December 4, 2026:** knaves scheme, knights hunt (section 1a): every live puzzle shows its maker, every solve shows its flags, flags only label, a 60-second countdown before any new puzzle opens, and a public feed of new puzzles; collusion is never a reason to suspend; every solve pays bounties, the solver's and the maker's; the progress bar toward the pool's opening.
- **Next for the game:** the work index (section 1b), starting with the data it needs: every guess, how long a puzzle takes to write, and reference solves by AI models; the ring bounty; and hybrid post-quantum signatures.
- **Any change to these rules** is announced on knavz.com before it takes effect.

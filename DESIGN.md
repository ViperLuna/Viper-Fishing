# Viper Fishing — Design Doc

Status: **alpha / evolving**. This captures everything decided so far. Treat numbers
(times, ranges, thresholds) as starting points to tune once the game is playable, not
final balance.

## Overview

A browser-based (no install, no app store) fishing game. Core philosophy: **fun and
fair over predatory**. No mechanics designed to manufacture frustration or pressure
real-money spend (no multi-hour timers, no pay-to-skip waits, no premium currency).
There is no monetization planned at all.

Not realistic on purpose — fish weights, sizes, and rarities are chosen for fun, not
biology. A goldfish can weigh an ounce or five pounds. Doesn't matter.

## Tech Stack

- **TypeScript**, compiled to JS, runs entirely in the browser. Chosen over plain JS
  because the game is data-heavy (fish/gear/event manifests) and types catch
  shape/typo mistakes early.
- Single-page app: menus, popups, and toasts overlay the game without navigation or
  reloads, so game state is never disturbed by opening a menu.
- `beforeunload` warning on refresh/close to reduce accidental loss (browser-native
  text, can't be customized) — a backstop, not the primary safety net once autosave
  exists.

## Core Loop

Cast → interactive minigame to catch (moving slider / stop-in-zone mechanic,
hold-to-catch timing, etc. — mechanics TBD in detail) → fish is added to inventory →
list it in your storefront → it sells (instantly-ish or after a short simulated wait)
→ currency → buy/upgrade gear and bait → repeat.

## Gear System

Three gear types, all owned/equipped (not consumed):

- **Rods** — control power = reel-in speed.
- **Bobbers** — control (a) how many fish are caught at once, and (b) how deep they
  reach. Depth gates access to better/rarer fish pools — deeper is better.
- **Bait** — the one *consumable*. Provides a buff, not a passive stat. More
  expensive bait = stronger buff. Buffs should have **tradeoffs** (e.g. +luck/−strength
  vs +strength/−luck) rather than one bait being strictly best, so spending more is a
  real choice, not just a bigger number.

Two core stats bait can influence:
- **Luck** — biases which fish species/rarity you get.
- **Strength** — biases the weight roll upward (stronger = tends to land bigger
  specimens of whatever fish you got).

Luck decides *what*, strength decides *how big*. Kept separate on purpose.

## Fish

- Each species has its own 256×256 PNG (AI-generated), same size for every fish.
- Naming convention: image filename matches the fish's `id` for trivial lookup.
- A data manifest (JSON/TS) lists every fish: `id`, display name, image, rarity tier,
  weight range.
- **Rarity tiers**: common well-known fish (bass, goldfish, etc.) trend toward low
  tier. Exotic/unusual fish trend toward legendary/mythical. Beyond that, rarity
  assignment doesn't need to be deeply considered — not a huge issue if it's loose.
- **Weight**: each fish has a min–max weight range (own scale per rarity tier).
  Weight is rolled per catch, to the **hundredth** decimal place, so near-misses on
  the next weight threshold feel tense. Strength (from bait) biases this roll upward.
- **Sell price scales with weight** — heavier catch of the same fish sells for more.

## Weather / Event System

- **Simulated in-game cycle**, not real-world time/weather (deliberately simpler, no
  API, fully controllable, and consistent with the game not caring about realism
  elsewhere).
- Randomized interval between changes — e.g. roughly 9–11.4 minutes, re-rolled after
  each change. A simple `setTimeout`-based loop is sufficient.
- Runs independently per player. No cross-client sync needed. If a tab is
  backgrounded and the timer fires late (even several minutes late), that's fine —
  not a precision-critical system.
- Each event/weather state has a **flavor name and a mechanical effect**. Names can
  be silly (rain → "waterlogged", thunderstorm → "electric", alien invasion →
  "alienated") but the mechanical effect stays simple and grounded — currently: an
  independent RNG roll decides whether a given catch is affected by the current
  event, and if so it **adds value** to that fish. (Room to expand later, e.g. to
  rarity-pool shifts, but start simple.)

## Currency & Economy

- **Single currency**, earned by selling caught fish. No premium/secondary currency
  — there's no monetization to gate, so no reason for a second currency.
- Stored as **`BigInt`**, not a regular JS `number`. Regular numbers lose precision
  past ~9 quadrillion (`Number.MAX_SAFE_INTEGER`); an idle economy that scales into
  Qa/Qi/Sx-and-beyond territory needs exact whole-number math with no ceiling.
  Currency is always a whole-number coin count, so `BigInt`'s lack of decimal support
  isn't a loss. Display uses the standard idle-game abbreviation scale (K, M, B, T,
  Qa, Qi, Sx, Sp, Oc, No, Dc, ...).

## Storefront (idle sell mechanic)

- Caught fish go into a storefront to be sold, not sold instantly on catch.
- Store has a **max fish capacity**, upgradeable.
- Simulated background "shoppers" buy fish over time — including while the player is
  doing something else in-game, or **fully offline** (tab/browser closed).
- Offline progress uses a **catch-up calculation**: save a timestamp when the player
  leaves; on return, compute elapsed real time and simulate what would have sold in
  that window all at once (e.g. "Welcome back — you sold 12 fish for 340 coins while
  you were away"). No server needs to run continuously — the catch-up happens
  client-side on return.
- **Sell time scales with item value but stays short** — explicitly rejecting the
  "wait 1–12 hours to sell/open something" pattern from other games as manipulative.
  Rough starting range: ~30 seconds (cheap fish) up to ~5–10 minutes (priciest fish),
  to be tuned once playable.

## Accounts & Persistence

- **No traditional username/password login.**
- **Firebase Authentication** with Google Sign-In: one click, uses the player's
  existing Google account, no forms/passwords to build. Free at this project's scale
  (Spark tier), no credit card required.
- **Firestore** (Firebase's database, also free tier) is the shared save store —
  needed (not just `localStorage`) because of offline-selling across sessions/devices
  and the social features below, which require data visible to more than one player.
- Security: Firestore security rules constrain writes (e.g. a player can only write
  to their own save doc, only in valid shapes/ranges) to block casual tampering.
  Full server-side validation of every catch is explicitly **not** planned for now —
  acceptable risk at this stage; revisit only if cheating becomes an actual problem.

## Social Features (async, not real-time multiplayer)

Explicitly **not** building real-time multiplayer (players fishing together live) —
out of scope, "a whole other can of worms." Instead, asynchronous features built on
the same shared Firestore data:

- **Leaderboard** — e.g. top players by biggest fish caught, queried from the shared
  save collection.
- **Catch gallery** — a public view of other players' notable catches (fish, weight,
  maybe the weather event active at the time). Likely filtered to catches above some
  threshold so it's not flooded with common low-weight catches.

## Assets

- Fish art: AI-generated PNGs, uniform 256×256, stored directly in the repo (fine at
  this scale — keep only web-optimized versions in-repo, not raw/upscaled AI output).
- A fish data manifest maps each fish `id` to its metadata and image path; catch
  logic and rendering both key off `id`.

## Open / Not Yet Decided

- Exact bait buff numbers and which tradeoff pairs exist.
- Full fish roster and their individual rarity/weight ranges.
- Exact sell-time curve formula (value → seconds).
- Catch gallery inclusion threshold.
- Detailed shape of the catch minigame (slider/hold-to-catch specifics).
- Store upgrade costs/capacity curve.

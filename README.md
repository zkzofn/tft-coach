# TFT Coach Overlay

A free, read-only in-game companion overlay for **Teamfight Tactics**, built on the [Overwolf](https://www.overwolf.com/) platform.

> **Status:** In development. Pending Riot Games product approval and Overwolf app review.

## What it does

TFT Coach helps players **understand the math behind their decisions** — it is an educational coaching tool, not a play-for-you tool.

- **Shop roll probability calculator** — pick target units and see the probability of hitting them for a given amount of gold, based on the public per-level shop odds table (the same numbers shown in the game UI) and standard pool-size math. Includes "gold needed for 50% / 80% confidence" readouts.
- **Leveling & economy coach** — contextual, rule-based tips (interest break-points, leveling timing conventions, roll-down planning), each displayed **with the numbers that justify it**.
- **Team composition recommendations** — scores curated meta compositions against your current board/bench/items and suggests the best fits, with a transparent score breakdown and a pivot plan (keep / buy / sell).
- **Session HUD** — level, gold, HP, round, and data-freshness indicators.

## What it does NOT do

- **No automation.** The app never buys, sells, moves units, or injects any input. It only displays information.
- **No game client modification.** All game-state data comes from the officially supported [Overwolf Game Events Provider (GEP)](https://dev.overwolf.com/ow-native/live-game-data-gep/live-game-data-intro).
- **No hidden information.** Everything shown is derived from information already visible to the player in-game (shop odds, own board/bench, public leaderboard data) plus standard probability math.
- **No Riot Games API usage at this time.** If API usage is added later, it will follow the Riot Developer policies for the approved product.

## Monetization

Free for players. Ad-supported via the standard Overwolf advertising framework.

## Compliance

Built to comply with:

- [Riot Games third-party application policies](https://developer.riotgames.com/policies/general)
- Overwolf platform compliance and Riot-specific rules for Overwolf apps

Contact: via GitHub issues on this repository.

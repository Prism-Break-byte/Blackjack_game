# Blackjack — Bankroll Test

A single-file blackjack simulator for seeing how the odds play out over time. Play hand by hand, follow your results in the session panel, then run a simulation to see what the house keeps over thousands of hands.

---

## The Goal

Pick a starting bankroll (presets from 50 to 1,000, or any custom amount, default 250). Play until you reach **2×** it or **lose it all**.

## Features

- **Hand-by-hand play:** hit, stand, double down, and split
- **Session stats:** hands, win rate, net result, blackjacks, and a session chart
- **Lifetime stats:** saved in your browser across visits, with an estimated house edge and a button to clear them
- **Odds simulator:** run 100 to 20,000 hands at a fixed bet
- **Keyboard shortcuts:** `H` hit · `S` stand · `D` double · `P` split
- **Sound toggle:** remembered between visits

## How to Play

| Action | What it does |
|---|---|
| **Hit** | Take another card |
| **Stand** | Keep your total and end your turn |
| **Double** | Double your bet and take exactly one more card |
| **Split** | Split a matching pair into two hands, each with its own bet |

## House Rules

- Blackjack pays **3 to 2**. Hitting or doubling on it turns it into a normal hand.
- You can hit on any total, including 21.
- The dealer draws to 17 and **stands on all 17s**, soft ones included.
- Doubling gives you one extra card for twice the bet.
- Splits are allowed on matching ranks only, once per round, with a second bet of the same size.
- Going over 21 loses the bet.

## Odds Simulator

Choose a hand count (100, 1,000, 5,000, or 20,000) and a bet size, then run it. The simulator plays hit-or-stand only, with no doubles or splits, and reports wins, losses, pushes, blackjacks, net result, and house edge.

For reference, the game notes that with perfect play the house keeps about 0.5% of every bet. The simulator's number will come out higher, since it skips doubles and splits.

## Play It

1. Download or clone this repo
2. Open `index.html` in any browser

No install or server needed. You can also use the live link once GitHub Pages is enabled.
https://prism-break-byte.github.io/Blackjack_game/ 

## Tech

Plain HTML, CSS, and JavaScript in a single file. No dependencies, no build step.

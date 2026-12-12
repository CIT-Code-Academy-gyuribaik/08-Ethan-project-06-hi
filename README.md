# Megadeal Showdown

A neon bullet-hell RPG boss fight. The mall is closed, but the shopping channel is not:
MR. MEGADEAL, a TV-headed robot salesman, has a *limited time offer* for your party.

**Play:** open `index.html` in a browser, or visit the Netlify deploy.

## How to play
- Pick an action for each party member: **FIGHT**, **ACT**, **ITEM**, **SPARE**, **DEFEND**.
- **FIGHT** = press at the right moment on the timing bar (PERFECT hits do extra damage).
- On the boss's turn, dodge with your heart inside the box. Grazing bullets fills **HYPE**, which powers skills.
- Two ways to win: knock his HP to zero, or raise **TRUST** to 100% with ACTs and **SPARE** him.
- The boss upgrades to **DELUXE EDITION** at 40% HP and makes a **FINAL OFFER** at 15%.

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move / choose | Arrow keys or WASD | Tap buttons, drag anywhere to dodge |
| Confirm | Z / Enter / Space | Tap |
| Back | X / Backspace | BACK button |
| Pause | P / Esc | Pause button (top left) |
| Music | M | Speaker button (top left) |

Modes: **Normal** and **Casual** (less damage, slower bullets). Best rank per mode is saved in the browser.

## Tech
One self-contained `index.html` (HTML5 canvas + Web Audio, no libraries, no build step).
Fonts load from Google Fonts. `netlify.toml` tells Netlify to publish the folder as-is.

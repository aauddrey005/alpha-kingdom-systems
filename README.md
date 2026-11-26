# Alpha Kingdom: Slot, Shop & Animation Systems

![gameplay gif](demo.gif)

**Alpha Kingdom** is a 2D tower-defense game built in C++ by a team of 5 at DigiPen Institute of Technology Singapore. Players defend their kingdom against waves of enemies and a boss by buying build slots and placing towers (Knight, Archer, Shield, Wizard) and wall defences.

This repo shows the systems I designed and programmed, plus the art I made for the game.

---

## My role
**Gameplay programmer · Systems designer · Environment artist**

| What I built | Files |
|---|---|
| Slot unlock and tower placement system | `slots.cpp`, `slots.hpp` |
| Tower shop and wall shop | `Shop.cpp`, `Shop.hpp` |
| Sprite-sheet animation class | `Animation.cpp`, `Animation.hpp` |
| Game logo and in-game background (composed in Godot) | — |

---

## 1. Slot unlock system
The slot system is the core of the game's economy. It decides where players can build and how much expanding costs.

- **Two build areas:** a 4 × 5 grid (20 slots) for normal towers, and 6 wall slots for wall defences.
- **Grow outward from your base:** players start with one unlocked slot. A locked slot can only be bought if it sits **next to a slot they already own**, so the kingdom expands step by step instead of jumping anywhere.
- **Rising prices:** grid slots start at 200 gold, and the price goes up by 50 after every 3 purchases. Wall slots cost 150. Early expansion is cheap, but players have to plan later on.
- **Permanent choices:** once a tower is bought on a slot, it can't be replaced, so every placement matters.
- **Clear visual states:** locked, unlocked and starting slots each have their own texture, so players can read the board at a glance.

# Eero's Rocket Software

A model rocket design and launch simulator made by Eero with Claude Code.

## Current state
- Start screen with an animated starfield and a rocket
- **Builder:** pick a preset Estes-style kit or build your own (nose cone shape, body length and diameter, 3 or 4 fins, fin shape, motor, parachute size). The rocket drawing updates live, with proportions based on real Estes rockets, plus stats like mass, stability, estimated altitude and thrust-to-weight.
- **Saved designs:** save and reload your own rockets (browser `localStorage`, key `eeros_saved_rockets`)
- **Launch:** 5-4-3-2-1 countdown and "IGNITION!", then the rocket flies up with real physics. The sky fades from blue to space, with clouds, smoke trail, a flame with shock diamonds, and a live altitude / speed / G-force display.
- **Flight phases:** powered, coasting, parachute descent, landed
- **Results:** max altitude in metres and feet, flight time, and a personal best (key `eeros_rocket_best`)
- The old built-in "rocket assistant" chat was removed.

## Preset kits
| Name | Length | Mass (no motor) | Motor |
|---|---|---|---|
| Estes Alpha | 43 cm | 28 g | B6-4 |
| Estes Viking | 48 cm | 31 g | C6-5 |
| Estes Big Bertha | 69 cm | 113 g | B6-4 |
| Estes Wizard | 38 cm | 22 g | A8-3 |
| Estes Mosquito | 20 cm | 9 g | 1/2A3-2T |
| Estes Bull Pup | 51 cm | 43 g | D12-3 |

## Motor data (Estes)
| Motor | Avg thrust | Total impulse | Burn time | Delay | Propellant |
|---|---|---|---|---|---|
| 1/2A3-2T | 3.3 N | 0.6 N·s | 0.18 s | 2 s | 1.3 g |
| A8-3 | 8.0 N | 2.5 N·s | 0.32 s | 3 s | 3.1 g |
| B6-4 | 6.0 N | 5.0 N·s | 0.85 s | 4 s | 5.0 g |
| C6-5 | 6.0 N | 10.0 N·s | 1.9 s | 5 s | 11.0 g |
| D12-3 | 12.0 N | 20.0 N·s | 1.7 s | 3 s | 20.7 g |
| E12-4 | 12.0 N | 40.0 N·s | 3.0 s | 4 s | 37.0 g |

Motor code `C6-5`: `C` is the impulse class, `6` is average thrust in newtons, `5` is the delay in seconds before the parachute fires.

## How the physics works
Simple Euler steps every animation frame. Thrust pushes up, weight (mass × 9.81) and drag (0.5 × Cd × air density × area × speed²) pull down. Cd is 0.5 and sea-level air density is 1.225 kg/m³. Mass falls as propellant burns. A stability check compares fin area with body size.

## Ideas not built yet (Eero's ideas, not requirements)
- Things that can go wrong: tipping over with small fins, motor misfires, structural failure from an over-powerful motor, crash animation

## Files
- `index.html` holds the whole game (HTML, CSS and JavaScript on canvas). No external dependencies, works offline.

## How to run
Open `index.html` in any browser, or use the play link above.

## Notes
- Check `git log` for the most recent changes.

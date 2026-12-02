# 99 Nights in the Wilds — EMBERFALL

A standalone, browser-based survival game set in a dangerous, atmospheric wilderness. Explore the forest, gather supplies, craft tools, rescue survivors, and keep your campfire burning through the night. The forest changes with the weather—and the darkness brings danger.

## Getting started

1. Download `EMBERFALL-FNAL.html` and keep it in a folder on your computer.
2. Open the HTML file in a modern desktop or mobile browser (Chrome, Edge, Firefox, or Safari).
3. Select **Begin / Start** from the opening menu and wait for the world to load.
4. Play directly in the browser. There is no installer or build step.

An internet connection is not required for the game logic. The page requests fonts from Google Fonts, so the intended typography may fall back to system fonts when offline.

## Objective

Survive the nights in the Wilds. During the day, explore and prepare; after dusk, hostile creatures emerge and the cold becomes a threat. Keep the campfire supplied, stay warm, and improve your camp to make each night more manageable.

Key things to do:

- **Gather resources:** collect wood, stone, berries, herbs, ore, and other supplies.
- **Prepare your equipment:** craft tools, weapons, ammunition, and herbal wraps.
- **Protect the camp:** feed the fire and develop camp defenses and projects.
- **Explore:** search wilderness sites and abandoned structures for supplies and useful discoveries.
- **Rescue survivors:** find people in the Wilds and bring them back to camp. Rescued companions can provide support.
- **Survive the night:** keep close to a fueled fire or shelter to avoid freezing, and defend yourself from enemies.

## Controls

### Keyboard

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` or arrow keys | Move |
| `Space` | Dash |
| Mouse move | Aim |
| Left mouse button | Attack / use the selected weapon (hold to repeat) |
| `E` | Interact: gather/use nearby campfire, shelter, survivor, site, cache, or pickup |
| `1`–`7` | Select hotbar slot |
| `Tab`, `I`, or `C` | Open / close inventory |
| `M` | Open / close world map |
| `J` | Open / close mission journal |
| `G` | Open / close camp projects when near camp |
| `R` | Reload / prepare the selected ranged weapon |
| `F` | Eat a berry |
| `Esc` | Close the open map or inventory panel |
| `F3` | Toggle the performance readout |

### Touch

On touch devices, use the on-screen movement and action controls. Drag on the left side of the play area to move; use the action controls for attacking, dashing, interacting, and eating.

## Survival tips

- Gather wood early. You need it to keep the fire burning and to craft useful equipment.
- Return to camp before nightfall. The game warns you shortly before dusk.
- At night, stay within the campfire's safe radius or take shelter indoors. A depleted fire leaves the camp exposed and can become deadly.
- Watch your **health**, **hunger**, and **warmth** indicators. Hunger depletion and severe cold both damage you.
- Search structures and marked locations. Some caches contain supplies or special equipment.
- Use the inventory to review resources and craft recipes. Select crafted equipment from the numbered hotbar slots.
- Rescued companions have different camp roles and can help maintain or defend the camp.

## Features

- Day/night survival cycle with escalating nighttime threats
- Dynamic weather, including rain, fog, storms, and snow
- Resource gathering, inventory management, and crafting
- Melee and ranged combat
- Campfire upkeep, camp projects, and defensive improvements
- Shelters, searchable locations, and loot caches
- Rescuable companions with support roles
- World map, minimap, mission journal, and contextual guidance
- Responsive layout and touch controls
- Procedural background music and sound effects, with audio preferences
- Canvas-based rendering with performance-focused visibility and update optimizations

## Performance and compatibility

The game is delivered as one HTML file containing its markup, styles, and JavaScript. It uses the HTML Canvas API and browser features such as `requestAnimationFrame`, pointer and keyboard events, and (for audio) the Web Audio API.

For the best experience, use an up-to-date browser and close unusually demanding background tabs. On supported browsers, the game can run on desktop and mobile devices. Performance depends on device capability, screen resolution, and browser settings.

Press `F3` during play to show the built-in performance readout.

## Project files

```text
EMBERFALL-FNAL.html   The complete playable game
README.md             This guide
```

## Notes

- The game runs locally in the browser; no server or package installation is needed.
- Audio starts after the first user interaction, as required by common browser autoplay policies.
- The game stores audio preferences in browser local storage. This file does not provide a general save/load system for game progress.

---

**Have a good run. Keep the fire alive.**

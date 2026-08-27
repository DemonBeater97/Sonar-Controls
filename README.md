# Sonar Controls v1.2

**Developer / Maintainer:** MrMaik240  
**Copyright (Modifications):** © 2026 MrMaik240  
**Platform:** Windows + Elgato Stream Deck+  
**Requires:** SteelSeries GG with Sonar enabled

Sonar Controls is a custom Stream Deck+ plugin for controlling SteelSeries Sonar.

## Features

- Channel Dial – Classic
- Channel Dial – Streamer
- ChatMix Dial
- Profile Selector – Dial
- Volume control via Stream Deck+ encoders
- Mute/unmute on supported channel dials
- Fixed ChatMix support for current SteelSeries Sonar
- Strong blue/green ChatMix balance bar
- Dynamic ChatMix display:
  - 50/50: 🎮 | 💬
  - More Game: e.g. 🎮 70%
  - More Chat: e.g. 💬 60%

## Installation

1. Install or update **SteelSeries GG**.
2. Open SteelSeries GG and enable **Sonar**.
3. Install the current **Elgato Stream Deck** software.
4. Open the `release` folder in this repository.
5. Download `Sonar-Controls-v1.2.streamDeckPlugin`.
6. Double-click the `.streamDeckPlugin` file.
7. Confirm the installation in the Stream Deck software.
8. Open Stream Deck and find **Sonar Controls** in the action list.
9. Drag the desired dial action, for example **CHATMIX Dial**, onto a Stream Deck+ encoder.

SteelSeries GG / Sonar must be running for the plugin to control and display Sonar values.

## ChatMix behavior

The ChatMix balance bar uses:

- **Blue** for the Chat side
- **Green** for the Game side
- **Center** for 50/50 balance

Display behavior:

- At 50/50: `🎮 | 💬`
- When Game is favored: the Game icon plus the current Game percentage
- When Chat is favored: the Chat icon plus the current Chat percentage

## Troubleshooting

### Plugin does not react
Make sure SteelSeries GG is running and Sonar is enabled. Restart SteelSeries GG and Stream Deck if necessary.

### ChatMix does not move
Open SteelSeries GG → Sonar and verify that ChatMix is available and working there.

### Plugin is not visible in Stream Deck
Fully close and reopen the Stream Deck software.

## Project status

This repository is maintained as a custom community project by **MrMaik240**.

The current modifications and packaging are © 2026 MrMaik240.

## License and credits

Parts of this project are based on MIT-licensed open-source code. The original MIT copyright and license notice are preserved in the `LICENSE` file as required by that license.

This project is not affiliated with or endorsed by SteelSeries or Elgato.

SteelSeries, Sonar, Elgato and Stream Deck are trademarks of their respective owners.

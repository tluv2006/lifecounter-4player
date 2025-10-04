# Lifecounter (4-Player Edition)

A Flipper Zero life tracker for collectible card games such as Flesh and Blood, Magic the Gathering, Sorcery, Lorcana etc. **Now supports 4 players!**

This is a modified version of the [original Lifecounter](https://github.com/antsy/Lifecounter) by antsy, extended to support 4-player games.

## Features

- Track life totals for up to 4 players simultaneously
- 2x2 grid layout optimized for the Flipper Zero's 128x64 display
- Configurable starting life values (0, 10, 20, 40, 100)
- Audio feedback for life changes
- Backlight control
- Persistent settings

## Controls

The app displays 4 players in a 2x2 grid:
```
Player 1 | Player 2
---------+---------
Player 3 | Player 4
```

### Navigation & Life Changes

The controls work differently depending on which player is selected:

**When Player 1 (top-left) is selected:**
- **Up**: Increase life
- **Right**: Move to Player 2
- **Down**: Move to Player 3
- **Left**: Decrease life

**When Player 2 (top-right) is selected:**
- **Up**: Increase life
- **Right**: Increase life
- **Down**: Move to Player 4
- **Left**: Move to Player 1

**When Player 3 (bottom-left) is selected:**
- **Up**: Move to Player 1
- **Right**: Move to Player 4
- **Down**: Decrease life
- **Left**: Decrease life

**When Player 4 (bottom-right) is selected:**
- **Up**: Move to Player 2
- **Right**: Increase life
- **Down**: Decrease life
- **Left**: Move to Player 3

**Other controls:**
- **OK (center button)**: Open menu to configure settings or reset all players

## Development setup

- Buy a [Flipper Zero](https://flipperzero.one) device
- Install [ufbt](https://github.com/flipperdevices/flipperzero-ufbt) (=micro Flipper Build Tool)
- Connect to your Flipper device with USB cable and run `ufbt launch` in the repository directory to upload and run the project in the device

_Buying yourself a [developer board](https://shop.flipperzero.one/products/wifi-devboard) is highly recommended for development._

## Credits

Based on the original [Lifecounter](https://github.com/antsy/Lifecounter) by [antsy](https://github.com/antsy).

Modified to support 4 players by extending the UI to a 2x2 grid layout and updating the control scheme.

## License

MIT.

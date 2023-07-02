Creating an arena in MiniGameEngine involves defining the arena's boundaries and setting up player spawn points. Here is a simplified step-by-step guide:

1. **Select Your Arena Location**: Navigate to the area where you want the arena to be.

2. **Define Arena Boundaries**: 
   - Use the command `/arena setpos1` at one corner of your intended arena.
   - Navigate diagonally across your intended arena and use the command `/arena setpos2`. This will define the opposite corner of the arena.

3. **Set Spawn Points**: Within the defined boundaries, decide where you want your players to spawn. Use the command `/arena setspawn` at each desired spawn location. Each spawn point will be marked by an armor stand for clear visual representation.

4. **Confirm and Save Your Arena**: Use the command `/arena save <arena-name>`. Replace `<arena-name>` with your desired name for this arena.

## Commands Breakdown

- `/arena setpos1`: Sets the first boundary point of the arena. Used at one corner of your desired area.
- `/arena setpos2`: Sets the second boundary point of the arena. Used at the opposite corner of your desired area.
- `/arena setspawn`: Marks a spawn point for players within the arena. An armor stand is generated to visualize this.
- `/arena save <arena-name>`: Saves your configured arena with the name you give.

## Visual Guide

Visual representation is key when setting up your arenas. Here's how MiniGameEngine helps you:

- **Armor Stands**: Whenever a spawn point is set, an armor stand is automatically created. These stands are placed in the middle of the block to provide an accurate representation of where players will spawn. 

## Spawn Locations

Spawn locations are rounded to the center of the blocks, ensuring fairness for all players at the start of the game.

## Display

MiniGameEngine provides a visual guide to your arenas' configurations. Armor stands signify spawn points, and the defined boundaries can be visualized with a chosen block or particle effect.

Using these commands and features, creating an arena becomes a breeze! Happy gaming!

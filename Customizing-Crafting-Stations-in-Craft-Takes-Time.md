# Customizing Crafting Stations in Craft Takes Time

## Introduction

The *Craft Takes Time* mod allows you to configure custom crafting stations by modifying the configuration file located at:

```
config/crafttakestime/craft_time_config.json
```

This configuration file defines various settings for crafting time behavior, including global multipliers and individual container configurations.

## Configuration Structure Overview

The JSON file contains several key sections:

- **`debug`**: Enables debug mode, which is useful for identifying GUI container class names for custom workbenches.
- **`enableCraftingSound`**: Toggles crafting sound effects.
- **`globalCraftingTimeMultiplier`**: Adjusts the overall crafting time for all workstations.
- **`containers`**: A list of configured crafting containers, each defining parameters such as:
  - `containerName`: The registry name of the crafting station (e.g., `minecraft:crafting_table`).
  - `enabled`: Whether this container is active.
  - `guiContainerClassName`: The GUI class responsible for rendering the crafting interface.
  - `craftingTimeMultiplier`: Adjusts crafting time for this specific container.
  - `containerMultiplier`: Further modifies crafting duration.
  - `outputSlot`: The slot index where crafted items appear.
  - `ingredientSlots`: The range of slots used for crafting inputs.
  - `drawCraftingOverlay`: Whether to render an overlay during crafting.
  - `overlayTexture`: The texture file for the overlay.
  - `overlayX`, `overlayY`, `overlayWidth`, `overlayHeight`: Defines the position and size of the overlay.
- **`ingredientConfig`** and **`outputConfig`**: Define custom crafting time multipliers for specific mods and items.

## How the Mod Works

The *Craft Takes Time* mod operates by intercepting crafting actions and introducing a delay before the final crafting output is available. Here’s how it works:

1. When a player interacts with a crafting station, the mod reads the `guiContainerClassName` from the configuration to determine if the GUI matches a configured container.
2. If the player attempts to take an item from the `outputSlot`, the mod cancels the normal click action and instead starts a crafting delay.
3. The length of the delay is calculated based on:
   - The items in the `ingredientSlots` and `outputSlot`.
   - The configured `craftingTimeMultiplier` and `containerMultiplier` values.
4. During the delay, the mod renders a progress overlay on the GUI using the `overlayTexture`, positioned based on the `overlayX`, `overlayY`, `overlayWidth`, and `overlayHeight` parameters.
5. Once the delay completes, the mod triggers the actual click event, allowing the item to transfer to the player’s cursor as it normally would in vanilla Minecraft.

This system ensures that crafting takes time while maintaining compatibility with various custom crafting interfaces.

## Enabling Debug Mode

Before adding support for a new crafting station, you need to identify its `guiContainerClassName`. To do this, set the `debug` field to `true` in the configuration file:

```json
"debug": true
```

With debug mode enabled, the game will log GUI container class names when opening different workstations. This information is essential for adding custom crafting station support.

## Identifying Required Information from Logs

Once debug mode is enabled, follow these steps to gather the necessary details for adding a new crafting station:

1. **Enter the game and open the GUI of the desired crafting station.**
2. **Click on an item slot within the GUI.** The game log will output relevant information, including:
   - **`guiContainerClassName`**: The Java class name of the GUI. This is the key identifier used by the mod to intercept crafting interactions.
   - **`outputSlot`**: The slot ID where crafted items appear. Clicking this slot triggers the crafting delay.
   - **`ingredientSlots`**: A list of slot IDs used for crafting materials. These are used to calculate the total crafting time.
   - **Overlay parameters**: Information related to overlay positioning and size, which determines where the progress bar appears on the GUI.

Using this data, you can configure a new entry in the `containers` section of the configuration file to support the custom crafting station.

## Reloading Configuration in Game

To avoid restarting the game when testing configuration changes, you can reload the configuration using the following commands:

- **Reload configuration file:**
  ```
  /crafttakestime config reload
  ```
  This applies any changes made to the configuration file without requiring a full game restart.

- **Print the current configuration:**
  ```
  /crafttakestime config print
  ```
  This displays the current loaded configuration in the game log, useful for debugging and verifying changes.

## Compatibility and Limitations

Since the mod works by delaying player click actions, it is theoretically compatible with any crafting station GUI. However, due to the variety of implementations used by different mods, some workstations may not fully support the *Craft Takes Time* system or may exhibit unexpected behavior.

We appreciate the understanding and support from both developers and players as we continue to refine compatibility and improve the mod experience.


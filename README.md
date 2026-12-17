[![Download Latest Release](https://img.shields.io/badge/Download-Latest_Release-orange?style=for-the-badge&logo=github)](https://github.com/rittermod/FS25_AdjustStorageCapacity/releases/latest/download/FS25_AdjustStorageCapacity.zip)

# Adjust Storage Capacity

Need more room in your silos and trailers, or less to make the game harder? Adjust Storage Capacity lets you set the capacity of silos, production storage, animal pens, and vehicles to any value, without editing XML files.

Press K near a building or vehicle, press K while driving, or use the K button in the Production, Animals, Workshop, and Construction screens. A dialog lists every fill type or fill unit: double-click a row to type a new capacity. Capacities are saved with the savegame.

## Features

- Silos and storage tanks: set the capacity of each fill type, or the shared capacity when all fill types share one
- Production storage: set the capacity of each input and output
- Animal pens: storage such as straw, water, milk, and manure, plus the food trough
- Vehicles: each fill unit of trailers, harvesters, sprayers, spreaders, tankers, and loader shovels and buckets
- Lowering a capacity never destroys product: it stops at the current fill level and says so
- Reset All restores a building's or vehicle's original capacities
- Press K near a building or vehicle, or while driving to pick your vehicle or an attached implement
- K button in the Production, Animals, Workshop, and Construction screens
- Auto-scaled weight, on by default: an expanded vehicle's full load weighs what its original full load did, so it stays drivable
- Auto-scaled speed, on by default: expanded storage loads trailers faster, and a vehicle unloads at a speed that follows its capacity
- A setting hides the K prompt near buildings and vehicles; K while driving and the menu buttons stay
- Rebind the K key in the game's controls
- Multiplayer support: the host and admins adjust any farm's storage and vehicles, farm managers their own farm's; the host or an admin changes the settings

## Notes

- Only bulk storage: bunker silos, manure heaps, pallets, bales, and big bags can't be adjusted
- Vehicle fill units the game sizes itself or counts in pieces stay locked, such as baler chambers, bale loaders, tree planters, and levelers
- Buildings and vehicles that no farm owns can't be adjusted, not even by an admin

## Console Commands

For advanced users, the following console commands are available:

### Placeable Commands

| Command | Description |
|---------|-------------|
| `ascList` | Show all storages with their capacities |
| `ascSet <index> <fillType> <capacity>` | Set a custom capacity |
| `ascReset <index> [fillType]` | Reset to original capacity |

**Examples:**

```
ascSet 1 WHEAT 100000
ascSet 2 -1 50000          (husbandry food uses -1)
ascReset 1 WHEAT
ascReset 1                  (reset all fill types)
```

### Vehicle Commands

| Command | Description |
|---------|-------------|
| `ascListVehicles` | Show all vehicles with fill units |
| `ascSetVehicle <index> <fillUnit> <capacity>` | Set a custom capacity |
| `ascResetVehicle <index> [fillUnit]` | Reset to original capacity |

**Examples:**

```
ascSetVehicle 1 1 50000     (set fill unit 1 to 50000L)
ascResetVehicle 1 1         (reset fill unit 1)
ascResetVehicle 1           (reset all fill units)
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full changelog.

## Support

Found a bug or have a feature request? [Open an issue](https://github.com/rittermod/FS25_AdjustStorageCapacity/issues)

# Support

## WebSocket
Port No: `14711`

## Socket Connection
Port No: `14712`

## API

### Command

#### `world.getPlayerIds`

Get player IDs.

```
world.getPlayerIds()
```

##### Argument
- None

##### Return
- Player IDs separated "|"

[Return example]

```
1|31|24|15
```


#### `world.getBlockWithData`

Get block info at specified coordinate.

```
world.getBlockWithData(x, y, z)
```

##### Argument
- `x`: x-coordinate
- `y`: y-coordinate
- `z`: z-coordinate

##### Return
- Block Info at specified coordinate.

[Return example]

(`1.12.2`)  

Returned `blockID, blockData`

```
1,0
```

(`1.16.5`)

```
block.minecraft.stone
```

#### `world.setBlock`

Set specified block at specified coordinate.

(`1.12.2`)
```
world.setBlock(x, y, z, blockID, blockData)
```

##### Argument
- `x`: x-coordinate
- `y`: y-coordinate
- `z`: z-coordinate
- `blockID`: integer block ID
- `blockData`: integer blockData

(`1.16.5`)
```
world.setBlock(x, y, z, itemID)
```

##### Argument
- `x`: x-coordinate
- `y`: y-coordinate
- `z`: z-coordinate
- `itemID`: string Item ID

##### Return
- None


#### `world.setBlocks`

Set specified block at specified region.

(`1.12.2`)

```
world.setBlocks(startX, startY, startZ, endX, endY, endZ, blockID, blockData)
```

##### Argument
- `startX`: start x-coordinate for filled region
- `startY`: start y-coordinate for filled region
- `startZ`: start z-coordinate for filled region
- `endX`: end x-coordinate for filled region
- `endY`: end y-coordinate for filled region
- `endZ`: end z-coordinate for filled region
- `blockID`: integer block ID
- `blockData`: integer blockData

(`1.16.5`)

```
world.setBlocks(startx, starty, startz, endx, endy, endz, itemID)
```

##### Argument
- `startX`: start x-coordinate for filled region
- `startY`: start y-coordinate for filled region
- `startZ`: start z-coordinate for filled region
- `endX`: end x-coordinate for filled region
- `endY`: end y-coordinate for filled region
- `endZ`: end z-coordinate for filled region
- `itemID`: string Item ID

##### Return
- None

#### `world.spawnEntity`

Spawn specified entity at the specified coordinate.

```
world.spawnEntity(entityName, x, y, z)
```

##### Argument
- `entityName`: entity name
- `x`: x-coordinate
- `y`: y-coordinate
- `z`: z-coordinate

##### Return
- `None`

#### `world.changeWeather`

#### `world.changeGameMode`

#### `world.changeDifficulty`

#### `world.spawnParticle`

#### `entity.getPos`

#### `entity.setPos`

#### `chat.post`

#### `giveEnchant`

### Agent

#### `agent.summon`

#### `agent.move`

#### `agent.stepForward`

#### `agent.jumpForward`

#### `agent.rotate`

#### `player.getPos`

#### `startStage`

#### `moveCamera`


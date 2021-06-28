# Support

## WebSocket
Port No: `14711`

## Socket Connection
Port No: `14712`

# API

## Command

### `world.getPlayerIds`

Get player IDs.

```
world.getPlayerIds()
```

#### Argument
- None

#### Return
- Player IDs separated "|"

[Return example]

```
1|31|24|15
```


### `world.getBlockWithData`

Get block info at specified coordinate.

```
world.getBlockWithData(x, y, z)
```

#### Argument
- `x`(int): x-coordinate
- `y`(int): y-coordinate
- `z`(int): z-coordinate

#### Return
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

### `world.setBlock`

Set specified block at specified coordinate.

(`1.12.2`)
```
world.setBlock(x, y, z, blockID, blockData)
```

#### Argument
- `x`(int): x-coordinate
- `y`(int): y-coordinate
- `z`(int): z-coordinate
- `blockID`(int): integer block ID
- `blockData`(int): integer blockData

(`1.16.5`)
```
world.setBlock(x, y, z, itemID)
```

#### Argument
- `x`(int): x-coordinate
- `y`(int): y-coordinate
- `z`(int): z-coordinate
- `itemID`(string): string Item ID

#### Return
- None


### `world.setBlocks`

Set specified block at specified region.

(`1.12.2`)

```
world.setBlocks(startX, startY, startZ, endX, endY, endZ, blockID, blockData)
```

#### Argument
- `startX`(int): start x-coordinate for filled region
- `startY`(int): start y-coordinate for filled region
- `startZ`(int): start z-coordinate for filled region
- `endX`(int): end x-coordinate for filled region
- `endY`(int): end y-coordinate for filled region
- `endZ`(int): end z-coordinate for filled region
- `blockID`(int): integer block ID
- `blockData`(int): integer blockData

(`1.16.5`)

```
world.setBlocks(startx, starty, startz, endx, endy, endz, itemID)
```

#### Argument
- `startX`(int): start x-coordinate for filled region
- `startY`(int): start y-coordinate for filled region
- `startZ`(int): start z-coordinate for filled region
- `endX`(int): end x-coordinate for filled region
- `endY`(int): end y-coordinate for filled region
- `endZ`(int): end z-coordinate for filled region
- `itemID`(string): string Item ID

#### Return
- None

### `world.spawnEntity`

Spawn specified entity at the specified coordinate.

```
world.spawnEntity(entityName, x, y, z)
```

#### Argument
- `entityName`(string): entity name
- `x`(int): x-coordinate
- `y`(int): y-coordinate
- `z`(int): z-coordinate

#### Return
- `None`

### `world.changeWeather`

Change weather.

```
world.changeWeather(weather)
```

#### Argument
- `weather`(string): clear or rain or thunder

#### Return
- None

### `world.changeGameMode`

Change GameMode

```
world.changeGameMode(gamemode)
```

#### Argument
- `gamemode`(int): 0(survival), 1(creative), 2(adventure), 3(spectator)

#### Return
- None

### `world.changeDifficulty`

Change difficulty.

```
world.changeDifficulty(difficulty)
```

#### Argument
- `difficulty`(int): 0(peaceful), 1(easy), 2(normal), 3(hard)

#### Return
- None

### `world.spawnParticle`

Spawn particle.

```
world.spawnParticle(particleName, startX, startY, startZ, endX, endY, endZ, speed, count)
```

#### Argument
- `partcleName`(string): partcle name.
- `startX`(int): start x-coordinate
- `startY`(int): start y-coordinate
- `startZ`(int): start z-coordinate
- `endX`(int): end x-coordinate
- `endY`(int): end ​y-coordinate
- `endZ`(int): end ​Z-coordinate
- `speed`(int): particle speed
- `count`(int): particle count

#### Return
- None

### `entity.getPos`

Get specified player position.

```
entity.getPos(playerID)
```

#### Argument
- `playerID`(int): player ID

#### Return
- player position coordinate separated by comma.

[example]
```
16,56,-130
```

### `entity.setPos`

Set entity position.

```
entity.setPos(playerID, x, y, z)
```

#### Argument
- `playerID`(int): player ID
- `x`(int): x-coordinate
- `y`(int): y-coordinate
- `z`(int): z-coordinate

#### Return
- None

### `chat.post`

Post chat message.

```
chat.post(message)
```

#### Argument
- `message`(string): chat message

#### Return 
- None

### `giveEnchant`

Give enchant to appropriate item.

```
giveEnchant(enchantID, level)
```

#### Argument
- `enchantID`(int): enchant ID
- `level`(int): enchant level

#### Return
- None

## Agent(`1.16.5` only)

### `agent.summon`

Summon agent at specified coordinate.

```
agent.summon(x, y, z)
```

#### Argument
- `x`(int): x-coordinate
- `y`(int): y-coordinate
- `z`(int): z-coordinate

#### Return
- None

### `agent.stepForward`

Step forward agent.

```
agent.stepForward()
```

#### Argument
- None

#### Return
- None

### `agent.jumpForward`

Jump forward agent.

```
agent.jumpForward()
```

#### Argument
- None

#### Return
- None

### `agent.rotate`

Rotate agent.

```
agent.rotate(direction)
```

#### Argument
- `direction`(string): right, left, back

#### Return
- None

### `player.getPos`

Get first player position.

```
player.getPos()
```

#### Argument
- None

#### Return
- player position separated by comma.

[example]
```
16,56,-130
```

### `startStage`

Start new stage.

```
startStage(stage)
```

#### Argument
- `stage`(string): stage name.('1-1','1-2','1-3','1-4','1-5')

#### Return
- None

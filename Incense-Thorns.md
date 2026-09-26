
| Incense Thorns                                                             |
| -------------------------------------------------------------------------- |
| <img align="center" img src='https://i.imgur.com/uhiuH4B.png' width='200'> |

| Property         | Value    |
| ---------------- | -------- |
| Renewable        | Yes      |
| Stackable        | Yes (64) |
| Tool             | Any Tool |
| Blast resistance | 0.4      |
| Hardness         | 0.4      |
| Flammable        | No       |
| Map color        | GRASS    |

An incense thorns is a plant block that converts resin into incense smoke, which can be used to apply status effects to nearby entities.
## Obtaining

### Breaking
Incense thorns can be mined without tools, breaking instantly and always dropping itself as an item. Any stored resin within the incense thorns is discarded.
### Crafting
Incense thorns can be crafted using 5 [[bramble|Bramble]], a [[block of resin|Block of Resin]], and a [[amber valve|Amber Valve]].

## Usage
### Imbuing 
Incense thorns can be imbued with a status effect by crafting them with four items of the appropriate type.

The following items imbue incense thorns:

| Item                | Effect       |
| ------------------- | ------------ |
| [[Bramble]]         | Strength     |
| [[Eyeblossom Bush]] | Poison       |
| [[Nightlight Bulb]] | Speed        |
| [[Pallid]]          | Weakness     |
| [[Stiffpod]]        | Slowness     |
| [[Weird Root]]      | Regeneration |

The item used to imbue an incense thorns is consumed in the crafting process. The resulting incense thorns retains its stored status effect when placed.

### Lucid
<img align="right" img src='https://i.imgur.com/C6RHp0b.png' width='100'>
At night, incense thorns can become lucid during a block random tick. A nearby [[eyeblossom]] opening can also cause incense thorns to become lucid.

During the day, the incense thorns becomes dormant. A nearby eyeblossom closing can also cause it to become dormant.

While lucid or awakened, the incense thorns manages its internal stored resin. If it has less than 32 stored resin, it checks every second for nearby resin bulbs and requests 8 resin through [[resin flow]].

If the incense thorns has more than 0 stored resin, it becomes awakened.

### Awakened
<img align="right" img src='https://i.imgur.com/oFd1irc.png' width='100'>
When awakened, the incense thorns emits incense smoke particles from itself and incense mist above nearby blocks. 

While awakened, incense thorns consumes 1 stored resin every 16 seconds. If the incense thorns has a stored status effect, it instead consumes 1 stored resin every 6 seconds.
#### Incense mist
The incense thorns attempts to spawn decorative incense mist at random positions within 5 blocks of itself. The mist appears on the nearest available surface, searching downwards first and upwards if the position is inside a block or none was found.

If the incense thorns has a stored status effect, the particles for smoke and mist are tinted according to the effect's color.
#### Potion effects
When awakened, every second the incense thorns checks within an 11x11x11 area around itself using taxicab distance, forming a diamond-shaped area.

Entities within this area are given the status effect stored on the thorns for 1.05 seconds (21 ticks).

## History
| Version | Changes              |
| ------- | -------------------- |
| 1.0.0   | Added Incense Thorns |

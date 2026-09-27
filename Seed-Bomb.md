
| Seed Bomb                                                                  |
| -------------------------------------------------------------------------- |
| <img align="center" img src='https://i.imgur.com/FAw88FV.png' width='200'> |

| Property         | Value    |
| ---------------- | -------- |
| Renewable        | Yes      |
| Stackable        | Yes (64) |
| Tool             | Shears   |
| Blast resistance | 0.4      |
| Hardness         | 0.4      |
| Flammable        | No       |
| Map color        | TNT      |

A seed bomb is an explosive block that can be activated by being mined without shears or Silk Touch, or flint and steel.

When active, a seed bomb becomes an active seed bomb, a gravity-affected entity that produces a blast that spreads [[pale moss|Pale Moss Block]] and inflicts Wither 3 to nearby entities.
## Obtaining

### Breaking
Seed bombs can easily be mined without tools, although only drops itself if mined using shears or a Silk Touch tool. If mined without either, the block drops nothing and becomes activated.
### Crafting
Seed bombs can be crafted using 3 gunpowder, 3 [[pale creeper husks|Pale Creeper Husk]], 2 dirt, and 1 [[block of resin|Block of Resin]].

## Usage
### Activation 
Seed bombs can be activated by:
* Using a flint and steel or a fire charge without sneaking
* Being mined without shears or silk touch

### Behavior 
When activated, a seed bomb is replaced by an active seed bomb entity that creates a blast after a short time. Active seed bombs are affected by gravity, and will burst after 40 ticks (2 seconds).
#### Blast 
When an active seed bomb bursts, it will place [[pale moss blocks|Pale Moss Block]] within a 9x9 area centered at the active seed bomb, following the placement rules as pale moss bonemealing. 

The blast targets all entities within an 8x4x8 area, with the following effects:
* Entities are inflicted with Wither III, with the duration scaling linearly based on the distance from the center of the blast, following this formula:
$$\text{Duration (seconds)} = 16 \times \left(1 - \frac{\text{Distance}}{4}\right)$$
	* The effect only applies if the target is close enough to receive over 1 second, and is capped at 16 seconds.
* Any Creepers within the blast radius are instantly converted into Pale Creepers.
* Pale entities are immune to the entire blast.


## History
| Version | Changes          |
| ------- | ---------------- |
| 1.0.0   | Added Seed Bombs |


| Creaking Heart                                                             |
| -------------------------------------------------------------------------- |
| <img align="center" img src='https://i.imgur.com/2TxLGGw.png' width='200'> |

| Property         | Value    |
| ---------------- | -------- |
| Renewable        | Yes      |
| Stackable        | Yes (64) |
| Tool             | Axe      |
| Blast resistance | 10       |
| Hardness         | 10       |
| Flammable        | No       |
| Map color        | QUARTZ   |

A creaking heart is a living block that activates when between two [[pale oak logs|Pale Oak (block set)]]; at night, it spawns a creaking and protects it from damage. Breaking a creaking heart kills the creaking. Hitting the creaking produces particles leading to its linked heart and places [[resin clumps|Resin Clump]].

## Obtaining
### Breaking
Creaking Hearts are mined fastest with axes, although only drops itself if mined using a Silk Touch tool. If mined without, the block drops 1-3 [[resin clumps|Resin Clump]]; Fortune can increase the maximum drops by 1 per level.

Destroying a naturally-generated creaking heart also drops 20-24 experience, _and an [[amber valve|Amber Valve]]⁽¹⁾_. This occurs regardless of Silk Touch.
### Natural generation
Creaking hearts have a _10% chance⁽¹⁾_ to generate inside of pale oak trees in the pale garden. They always generate covered in [[pale oak logs|Pale Oak (block set)]] on all sides. _Pale oak trees grown from pale oak saplings do not generate creaking hearts⁽¹⁾._
### Post-generation
Creaking hearts have a _20% chance⁽¹⁾_ to generate inside of a blooming pale oak tree, including when grown from saplings. _The generated creaking heart is considered naturally-generated⁽¹⁾._
### Crafting
Creaking hearts can be crafted using 2 pale oak logs, and 1 [[block of resin|Block of Resin]].


## Usage
<img align="right" img src='https://i.imgur.com/CVo2H6S.png' width='50'>
Creaking Hearts can be placed with rotations similar to logs. They have three states; uprooted, dormant, and awake. The creaking heart is uprooted by default, but becomes dormant during day and awakened at night when placed between two [[pale oak logs|Pale Oak (block set)]] with the same rotation. The appearance of the block changes based on its state.

### Creaking spawning
<img align="right" img src='https://i.imgur.com/rW7aNWC.png' width='100'>
If a creaking heart is not uprooted, it becomes awakened at night. If the awake creaking heart has no creaking, it tries finding a position in a 33x17x33 area to spawn one. While the creaking heart has a spawned creaking, it will not become uprooted, even if the connected logs are removed.

The position must:
* Be atop a solid surface.
* No be on leaves.
* Not be within liquid.
* Have at least 3 blocks of vertical space.
* Not be within the hitbox of another entity.
#### Resin generation
An active creaking heart will attempt to place [[resin clumps|Resin Clump]] on nearby pale oak logs when its spawned creaking is attacked during night by a player or any player-source (such as a tamed pet, projectile, or tnt). This attempt tries placing 2-3 resin clumps on the sides of pale oak logs in a 3x3x3 area around itself using taxicab distance, forming a diamond shaped area. 

There is a 5 second cooldown before a creaking heart can generate more resin.
#### Despawning
Breaking the creaking heart kills its spawned creaking, and attributes the kill to the player who mined it.

During day, an awake creaking heart becomes dormant, despawning its spawned creaking unless it is named via a nametag.

If the spawned creaking moves over 34 blocks away from the heart, the creaking despawns.
### Grafting 
Creaking hearts can be grafted onto [[pale moss cloaks|Pale Moss Cloak]] using pale oak sap. Grafting a creaking heart adds the ability that attempts to half any damage taken by the wearer by consuming resin from nearby resin bulbs.
### Redstone component
Creaking hearts give a redstone comparator output based on how close its spawned creaking is to the heart. This distance is calculated as:
$$\text{output} = 15 - \left(\frac{\text{Distance}}{32}\times15\right)$$
This level is always 0 if there is no spawned creaking.
### _Resin bulb⁽¹⁾_
Active Creaking hearts can be detected by [[resin bulbs|Resin Bulb]] at night, and give the resin bulb _8 resin⁽¹⁾_. This check occurs every 15 seconds, checking every block within a 21x21x21 area centered on the bulb. A creaking heart must be active and have a creaking to provide resin.


## History
| Version | Changes               |
| ------- | --------------------- |
| 1.0.0   | Added Creaking Hearts |
***
1. ↑ Features are configurable.
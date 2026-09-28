
| Resin Bulb                                                                 |
| -------------------------------------------------------------------------- |
| <img align="center" img src='https://i.imgur.com/BJMOKfp.png' width='100'> |

| Property         | Value                                                 |
| ---------------- | ----------------------------------------------------- |
| Renewable        | Yes                                                   |
| Stackable        | Yes (64) without Resin inside<br>No with resin inside |
| Tool             | Any Tool                                              |
| Blast resistance | 0                                                     |
| Hardness         | 0                                                     |
| Flammable        | No                                                    |
| Map color        | ORANGE_STAINED_HARDENED_CLAY                          |

A resin bulb is a block that collects and stores resin. I can harvest resin from nearby pale plants during day, and active [[creaking hearts|Creaking Heart]] at night. 

## Obtaining

### Breaking
Resin bulbs drop an amber valve and any stored resin as [[resin clumps|Resin Clump]] when mined without Silk Touch. If a Silk Touch tool is used, any stored resin remains inside the bulb and it drops itself.

### Crafting
Resin bulbs can be crafted using an [[amber valve|Amber Valve]], 4 [[resin clumps|Resin Clump]], and 2 [[pale moss blocks|Pale Moss Block]].

## Usage

### Resin storage 
<img align="right" img src='https://i.imgur.com/ixmlVNV.gif' width='100'>
A resin bulb can store up to 64 resin. Any resin collected beyond this is discarded.

The appearance of the resin bulb changes based on the amount of resin contained. It has four stages, each corresponding to a different amount stored. Changes in stages adjusts the size of the bulb and plays a sound.
### Reaping resin
During the day, a resin bulb attempts to harvest resin every 3 seconds. Each attempt randomly checks a block within a 9x11x9 area centered on the bulb.

If the selected block provides resin, the bulb collects the amount provided by the block. The collection is indicated by orange resin particles flowing from the block to the bulb, and a sound effect.

The following blocks provide resin:


| Block                                                        | Resin amount |
| ------------------------------------------------------------ | ------------ |
| [[Blooming Pale Oak Sapling\|Blooming Pale Oak (block set)]] | 1            |
| [[Closed Eyeblossom\|Eyeblossom]]                            | 1            |
| [[Pale Hanging Moss]]                                        | 1            |
| [[Pale Moss Block]]                                          | 1            |
| [[Pale Oak Leaves\|Pale Oak (block set)]]                    | 1            |
| [[Pale Oak Log\|Pale Oak (block set)]]                       | 1            |
| [[Pale Oak Sapling\|Pale Oak (block set)]]                   | 1            |
| [[Pale Petals]]                                              | 1            |
| [[Pale Pumpkin\|Pale Pumpkin (block set)]]                   | 1            |
| [[Peeping Birch Sapling\|Peeping Birch (block set)]]         | 1            |
| [[Blooming Pale Oak Leaves\|Blooming Pale Oak (block set)]]  | 2            |
| [[Eyeblossom Bush]]                                          | 2            |
| [[Open Eyeblossom\|Eyeblossom]]                              | 2            |
| [[Pallid]]                                                   | 2            |
| [[Stiffpod]]                                                 | 2            |
| [[Creaking Heart]]                                           | 3            |

If a resin bulb is full, no resin will be harvested as the bulb instead emits particles flowing upward.

### Creaking hearts 
At night, a resin bulb searches for an active [[creaking heart|Creaking Heart]] every 15 seconds. The search checks blocks within a 7x7x7 area centered on the bulb using taxicab distance, forming a diamond shaped area. A creaking heart must be active and have a summoned creaking to provide resin. If no valid heart is found, the resin bulb must wait 45 seconds before attempting another search.

Once a valid creaking heart is found, the resin bulb rechecks that heart for future harvest attempts.

A valid creaking heart provides 8 resin when harvested.

## Resin Flow
Resin bulbs supply Resin to nearby plants, items, and entities that require it. These features search for nearby resin bulbs and draw Resin from the nearest available bulbs.

See [[Resin Flow]] for more information.

## History
| Version | Changes           |
| ------- | ----------------- |
| 1.0.0   | Added Resin Bulbs |
| 1.1.0   | Resin Bulbs now only check for Creaking Hearts in a 7x7x7 taxicab distance.<br>Found Creaking Hearts are now cached and rechecked during future harvest attempts.<br>Failed searches for a Creaking Heart now put the search on a 45 second cooldown. |



***
1. ↑ Duration is configurable. If set to 0, the effect is not applied.
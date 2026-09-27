
| Pollenhead                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <img align="center" img src='https://i.imgur.com/VXBi3D5.png' width='125'><br><br><img align="center" img src='https://i.imgur.com/JpSIDNw.png' width='75'> |

| Property         | Value    |
| ---------------- | -------- |
| Renewable        | Yes      |
| Stackable        | Yes (64) |
| Tool             | Any Tool |
| Blast resistance | 0.4      |
| Hardness         | 0.4      |
| Flammable        | No       |
| Map color        | GRASS    |

A pollenhead is a plant block that converts resin into poisonous pollen, and hybridizes normal plants into pale plants.
## Obtaining

### Breaking
Pollenheads can be mined without tools, breaking instantly and always dropping itself as an item. Any stored resin within the pollenhead is discarded.
### Crafting
Pollenheads can be crafted using 6 [[open eyeblossoms|Eyeblossom]], 2 sticks, and 1 [[amber valve|Amber Valve]].

## Usage
### Lucid
<img align="right" img src='https://i.imgur.com/mdeqtQH.png' width='100'>
At night, the pollenhead can become lucid during a block random tick. A nearby [[eyeblossom|Eyeblossom]] opening can also cause a pollenhead to become lucid.

During the day, the pollenhead becomes dormant. A nearby eyeblossom closing can also cause it to become dormant.

While lucid or awakened, the pollenhead manages its internal stored resin. If it has less than 32 stored resin, it checks every second for nearby resin bulbs and requests 8 resin through [[resin flow|Resin Flow]].

If the pollenhead has more than 0 stored resin, it becomes awakened.
### Awakened
<img align="right" img src='https://i.imgur.com/7e5lKRD.png' width='100'>
When awakened, the pollenhead emits glowing pollen particles and plays ambient sounds. It also applies Poison to nearby entities and attempts to hybridize nearby plants.

While awakened, the pollenhead consumes 1 stored resin every 10 seconds.
#### Poison
When awakened, every second the pollenhead checks within an 8x8x8 area around itself using taxicab distance, forming a diamond shaped area.

Entities within this area are inflicted with Poison for 6.9 seconds (138 ticks). Creepers below half of their maximum health in this area are converted into Pale Creepers. Pale entities are entirely immune to these effects.
#### Hybridization 
While Awakened and with at least 8 stored resin, every second the pollenhead makes 10 attempts to hybridize nearby plants. Each attempt randomly checking a block within an 8x8x8 area centered at the north-west corner of the pollenhead.

If the selected block can be hybridized, the pollenhead spends 8 stored resin to convert the block. Hybridization is indicated by orange resin particles flowing from the block towards the pollenhead and upward from the block, accompanied by a sound effect.

The following blocks can be hybridized:

| Base block       | Resulting block                                              |
| ---------------- | ------------------------------------------------------------ |
| Lilac            | [[Stiffpod]]                                                 |
| Rose Bush        | [[Eyeblossom Bush]]                                          |
| Peony            | [[Pallid]]                                                   |
| Birch Sapling    | [[Peeping Birch Sapling\|Peeping Birch (block set)]]         |
| Dark Oak Sapling | [[Pale Oak Sapling\|Pale Oak (block set)]]                   |
| Dandelion        | [[Pale Petals]]                                              |
| Poppy            | [[Pale Petals]]                                              |
| Blue Orchid      | [[Pale Petals]]                                              |
| Allium           | [[Pale Petals]]                                              |
| Azure Bluet      | [[Pale Petals]]                                              |
| Red Tulip        | [[Pale Petals]]                                              |
| Orange Tulip     | [[Pale Petals]]                                              |
| White Tulip      | [[Pale Petals]]                                              |
| Pink Tulip       | [[Pale Petals]]                                              |
| Oxeye Daisy      | [[Pale Petals]]                                              |
| Pumpkin          | [[Pale Pumpkin\|Pale Pumpkin (block set)]]                   |

Pale Petals are always placed in a random quantity and rotation


## History
| Version | Changes           |
| ------- | ----------------- |
| 1.0.0   | Added Pollenheads |
| 1.1.0   | Pollenheads no longer convert [[Pale Oak Saplings\|Pale Oak (block set)]] into [[Blooming  Pale Oak Saplings\|Blooming Pale Oak (block set)]] |

## Trivia
* Pollenheads are inspired by the spathe of queen palm trees, which are woody sheaths that protect the palm's flower clusters, before splitting open to release thousands of yellow flowers. 
* The mechanic of Poisoning nearby mobs is inspired by eyeblossoms poisoning bees when pollenating them; the poisoning is pollen being spread in the air.
* **Developer Note:** The flower/seed pods from queen palms make such an annoying mess, I hate them.
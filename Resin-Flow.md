
Resin flow is a gameplay mechanic that allows resin to be transferred from resin bulbs to nearby blocks, entities, and items (collectively referred to as features). 

Resin flow is non-physical, allowing resin to be transferred between features without a physical connection. Within resin flow, 1 resin is equivalent to 1 resin clump.

Resin bulbs are the source and storage of resin within the system.

## Mechanics
Resin flow occurs when a feature requests resin from nearby resin bulbs. The transfer is represented by a trail of orange particles travelling from contributing resin bulb(s) to the feature, accompanied by sounds.
### Resin sources
Resin enters the resin flow through resin bulbs, which harvest and store resin.

Resin bulbs during day will harvest resin from nearby pale plants. At night, they will harvest resin form nearby active creaking hearts.
### Resin consumption
When a feature requests resin, it searches for resin bulbs within a 21x21x21 area centered on itself. Resin is drawn from the nearest resin bulbs with resin first.

Features have two types of requests:
* Single Pull - The request is only fulfilled if a single nearby resin bulb contains the entire requested amount. Resin is not drawn if no individual bulb can provide the full amount.
* Multiple Pull - Resin will be drawn from multiple bulbs until the requested amount is reached or no more resin is available.
### Resin-using features
The following features use Resin:

| Feature                                      | Condition              | Quantity requested | Frequency            | Pull type | Usage                                      |
| -------------------------------------------- | ---------------------- | ------------------ | -------------------- | --------- | ------------------------------------------ |
| [[Gardengrafted Tools]]                      | Below max durability   | 1                  | Every 1 second       | Multiple  | Repairs durability                         |
| [[Incense Thorns]]                           | Below 32 Resin         | 8                  | Every 1 second       | Multiple  | Allows itself to become Awakened at night  |
| [[Nightlight]]                               | Below max growth stage | 10                 | On Block Random Tick | Single    | Advances growth stages                     |
| [[Pale Moss Cloak]] (Creaking Heart Ability) | Wearer is damaged      | Varies             | Wearer is damaged    | Multiple  | Reduces damage taken by wearer             |
| [[Pale Oak Hollow]]                          | Below 32 Resin         | 8                  | Every 6 seconds      | Multiple  | Advances sap stages                        |
| [[Pollenhead]]                               | Below 32 Resin         | 8                  | Every 1 second       | Multiple  | Allows itself to become Awakened at night  |
| [[Reaping Willow Sapling]]                   | Below max growth stage | 4                  | Every 1 second       | Multiple  | Advances growth stages                     |
| Reaping Willow                               | Below max health       | 10                 | Every 5 seconds      | Single    | Gives itself Regeneration IV for 3 seconds |

## Trivia
* During development and internally, resin flow is referred to as 'ressinomics'
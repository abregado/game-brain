# Nutrient Plant Combination prototype
## Data Structure
Each Pot Prototype has
- a number of slots
- A set of string tags used to match it to customer desires
Each Pot instance has
- a list of current Qualities
Each Slot has
- Maximum size (tiny/small/medium/large)
- A Plant instance
Each Plant Prototype has
- A set of Growth Stage Prototypes
Each Plant Instance has
- A set of current Qualities
- A current Stage
Each Growth Stage has
- Daily water need
- A set of string tags used to match it to customer desires
- Stage length in ticks
- One or more Growth conditions
Each Growth condition has
- requirements of Pot Qualities, Plant tags
- a destination Growth Stage (if null, then the plant will die if this condition triggers)
- an item loot table
- a warning that will show on the plant if this stage will occur
A Quality has
- a text tag
- a Duration. Time can be -1, in which case it lasts until the plant stage ends or the pot is deleted.

Plant Instances grow each night if they are watered

## Gameplay
There are simple plants which just need to be watered, and repotted every few days so they can grow.
There are some plants with a special Growth stage that only occurs if specific Qualities are active when it triggers.
Discovering certain plant combinations is key to producing the more complex plants
Knowing what to sell, and when to sell is not super important. Mostly the player earns money just by continuing to play.
Experimentation should be rewarded, so money can be given just for trying out and finding new combinations.

## Loop
Player has a shop and a nursery.
The player first spends the day selling plants that are in the shop
Then the player spends the evening (as long as they want) in the nursery
When they sleep, growth occurs

During the shop section the player can buy shelves and decorate the store. Any plants that are moved from the nursery last night are in a pile to be placed.
During the nursery section the player can buy pots and water tanks.

## Goals
Collector players will have a pokedex to complete containing:
- All plants in all Stages.
- Fruit from all plants that give fruit
Decorator players will have the shop to decorate
Base Building players will have the nursery to fill with stuff
Social players will have customer interactions

## Customer desires
Customers pick which combination of desires they have based on the DLC packs you own, but with heavy weights toward the plants you currently have.
Traits you have now get 3x weight
Traits that plants you own could get in the future, or had the possibility of getting, are lower weight.
Traits of plants you have never seen have weight zero.
You can ask a customer to wait. Which adds their request to the quest log for later.
Requests can be cancelled from the quest log, with no penalty.

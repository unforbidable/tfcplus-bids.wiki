### Description

Drying surface allows items to be processed naturally without player interaction over a period of time.

### Construction

Place a valid item on a valid surface to create Drying Surface. Up to 4 items can occupy a single Drying surface.

### Processing

Items are processed according to the conditions of the environment specified by recipes. The following environmental parameters are considered:

* Humidity
* Exposure to rain and sunlight
* Temperature
* Rainfall

When environmental conditions change and no longer meet the requirements, the processing can either be paused or cancelled, or depending on each recipe.

In extreme cases, items can get ruined.

Environmental conditions can be adjusted the player in the following ways:

* Proximity to fire source enhances temperature and greatly reduces effective humidity.
* Roof above prevents exposure to rain.

Rain causes humidity to raise to 100 even indoors, so a fire source is usually needed to continue drying during rain.

Some recipes require items to be dampened in  rain. The rainfall value is considered when determining the amount of rainfall that occurs during rain.

### Recipes

Recipe parameters:
* Input item
* Output item 
* Surface block
* Requires dry
* Requires damp
* Requires warm
* Requires freezing
* Requires roof
* Ruined when damp
* Ruins into item
* Dampness capacity

#### Mud bricks

Mud bricks are dryed in 2 stages - first on their belly, then on their side.

Rain can pause or revert progress, including reverting to stage 1.

#### Retting plants

Retting plants requires repeated dampening by rain. Progress occurs during and after rain while the plant is damp.

#### Drying plants

Drying plants is paused during and after rain, while the plant is damp.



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
* Roof above prevents exposure to rain, but slightly reduces drying speed.

Rain causes humidity to raise to 100 even indoors, so a fire source is usually needed to continue drying during rain.

Some recipes require items to be dampened in  rain. The rainfall value is considered when determining the amount of rainfall that occurs during rain.

Lack of cover speeds up drying during the day due to breeze and exposure to direct sunlight, but presents a risk of rain.

#### Mud bricks

Mud bricks are dryed in 2 stages - first on their belly, then on their side.

Rain can pause or revert progress, including reverting to stage 1.

#### Retting plants

Retting plants requires repeated dampening by rain. Progress occurs during and after rain while the plant is damp.

#### Drying plants

Drying plants is paused during and after rain, while the plant is damp.

#### Drying clothes

Drying damp clothes is possible when just placed on the ground, and they will get wet if rained on.

### Notes

* Drying Surface is suitable for retting plants, but less ideal for drying than [Drying Rack](Drying-Rack).

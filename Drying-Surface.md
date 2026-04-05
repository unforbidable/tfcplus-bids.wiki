### Description

Drying surface allows items to be processed naturally without player interaction over a period of time.

### Construction

Place a valid item on a valid surface to create Drying Surface. Up to 4 items can occupy a single Drying surface.

### Processing

Items are processed according to the conditions of the environment specified by recipes. The following environmental parameters are considered:

* Humidity
* Exposure to direct sunlight
* Exposure to rain
* Temperature
* Time of day
* Rainfall

When environmental conditions change and no longer meet the requirements, the processing can either be paused or cancelled, or depending on each recipe.

In extreme cases, items can get ruined.

Environmental conditions can be adjusted the player in the following ways:

* Proximity to fire source enhances temperature and greatly reduces effective humidity.
* Roof above prevents exposure to rain and direct sunlight.

Rain causes humidity to raise to 100 even indoors, so a fire source is always needed to continue drying during rain.

Some recipes require items to be soaked in  rain. The rainfall value is considered when determining the amount of soaking that occurs during rain.

### Recipes

#### Mud bricks

Mud bricks are dryed in 2 stages, first on their back, then on their side with the following conditions:

* Direct sunlight pauses the process
* Rain can pause, revert or reset progress, including reverting to stage 1
* Low humidity

### Retting plants

Retting plants requires repeated soaking in rain, with most progress occuring after rain when the plant is soaked until it dries out.




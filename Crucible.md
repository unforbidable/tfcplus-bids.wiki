### Description

Clay crucible and Fireclay crucible offer an alternative mechanics for smelting ores and alloying compared to a classic TFC crucible. The clay crucible is available in the Stone Age and is designed to replace the pottery kiln smelting, it has limited capabilities.

### Recipes

Clay and Fireclay crucible are crafted from clay and fireclay respectively, using the following knapping pattern.

```
.....
#...#
#...#
#...#
#####
```

Additionally, a Fireclay crucible can be converted to and from a classic TFC crucible, as long as there are no items, retaining the melted metal content and temperature.

### Usage

A crucible needs to be placed on top of a lit forge to function. If the fire goes out during the operation, input materials will stop heating up and the liquid metal may solidify. Simply lit the forge up again to resume the function.

Crucible can smelt multiple stacks of material at once, but it might take a very long time to happen. As materials melt, they disappear from the input slots and their resulting metal is added to the molten metal inside the crucible. 

The materials in the input slots can be manipulated freely at any time, but doing so will result in the input material temperature to reset to zero. There is also a short delay before the input materials begin heating up.

Should the total volume of resulting metal of all the input materials exceed the remaining storage capacity of the crucible, the heating won't start.

Liquid metal can be added directly into the crucible, e.g. from an unshaped ingot mold, as long as the metal melting temperature does not exceed the maximum temperature of the crucible.

Liquid metal can be removed from the crucible into a mold. Make sure the resulting alloy is valid or you will end up with an UNKNOWN metal in your mold. Liquid metal cannot be removed while input materials are being smelted, or while liquid metal is being added into the crucible.

### Comparison

The following are the differences from the classic TFC crucible:
* Allows smelting of multiple input materials at once
* Items inside are dropped when the crucible block is broken
* Crucible block tooltip displays the content and temperature in the inventory
* Cannot be used to catch pig iron under a blast furnace (conversion recipe is available)
* Optionally, displays the expected output in the GUI (see Config section below)

Capabilities of all crucibles:
|Crucible|Input|Size|Max Volume|Max Temp|Notes|
|---|---|---|---|---|---|
|Classic|1 item|Any|3000|?|Can catch pig iron|
|Clay|4 stacks|Small only|1500|1100|Cannot smelt larger items (such as anvil)|
|Fireclay|12 stacks|Any|3000|1800||

### More on the temperature

A crucible keeps track for two separate temperatures - solid input temperature and molten metal temperature. The temperature of the crucible itself, as a container, is not considered, pre-heating the crucible has no benefit. The temperature displayed to the player is the combined temperature, which takes into account the volume and the heat capacity of all the respective metals.

Neither temperature can exceed the maximum allowed temperature of the crucible, however raising the temperature of the forge can still be useful, as higher temperature of the heat source helps reaching the maximum allowed temperature faster. This means that coal, blowpipe and bellows (and especially the automation of bellows) may all help with the speed of the smelting.

Molten metals inside the crucible are heated or kept hot from the heat source. Adding solid input materials will not lower their temperature, because the temperature of the solid materials is tracked separately, however the combined temperature will be lowered. Removing the solid input materials will also not affect the temperature of the molten metals. Removing all input materials will render the combined temperature equal to that of the molten metals temperature.

Solid input materials are heated up from the heat source, as well as from any molten metals inside the crucible that have higher temperature. This means that smelting additional ores in a crucible that already contains molten metals will progress faster. How much faster depends on the properties of the materials. For example smelting Copper ore into a tiny amount of molten Tin will help only marginally.

Bellow is some rough estimation of alloying Bronze depending on amount and additional air flow:
|Amount|No interaction|Blowpipe|Manual bellows|
|---|---|---|---|
|700|10h|7h|5h|
|1400|14h|10h|7h|

When alloying Bronze, it is recommended to increase the air flow after the temperature reaches Orange in order to speed up the last stage of melting.
A blowpipe is suitable for a few ingots worth of Bronze, however for a larger amount bellows are recommended.
For alloys of higher tier than Bronze, automatic bellows are necessary to reach the melting temperature.

### Config
* `enableCrucibleOutputDisplay` - Set to `true` if you wish to see the expected crucible output in the GUI

### Notes
* Fireclay crucible has a blueish/gray color as to be distinguished from classic TFC crucible

### Planned features
* Native metal ore chunks will smelt faster, as well as ready ingots of metal
* Clay crucible will replace the smelting of ores in kilns which will be disabled
* Fireclay crucible will be able to catch pig iron under a blast furnace (pending TFC API interface)

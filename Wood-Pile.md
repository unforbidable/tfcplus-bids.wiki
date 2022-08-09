### Description

Wood Pile serves for storing and seasoning wood material such as fresh [Peeled Logs](Peeled-Log).

### Construction

Right click while **sneaking** and holding a wood item in your hand to start a Wood Pile. A solid top surface is required to place a Wood Pile.

Right click without sneaking while holding more wood items in your hand to add them to an existing wood pile.

![WoodPile](https://user-images.githubusercontent.com/14938119/183241947-64d683c9-ac40-4d6b-ae05-ef3f337c8b78.png)

Right click without holding a wood item in your hand to open the Wood Pile GUI that allows you to add or remove wood items. Attempting to add wood to a wood pile that is full will also open the GUI.

![WoodPileGUI](https://user-images.githubusercontent.com/14938119/183241833-5da44d0b-ec6d-4260-8d84-f3429721a094.png)

Right click with an empty hand while **sneaking** to retrieve the log you are pointing at from the wood pile. If you use WAILA, it will show you the name of the item and also the total count in the Wood Pile.

A wood pile will also accept TFC logs, chopped logs and large logs. TFC logs, chopped logs and large logs cannot be used to create a Wood Pile, but they can still be added by right clicking or via the GUI.

A [Small Bundle of Sticks](Stick-Bundle) can be used to create a wood pile. Right click while **sneaking** and holding a [Small Bundle of Sticks](Stick-Bundle) in your hand to start a Wood Pile. A [Small Bundle of Sticks](Stick-Bundle) cannot be added to a wood pile however, so instead the GUI opens. This allows you to place any accepted items that cannot themselves create a wood pile, such as normal logs. If you do not place any times in the wood pile, it will simply disappear when the GUI is closed.

### Seasoning

The purpose of seasoning wood is to allow its moisture to slowly evaporate, and thus rendering the wood suitable for construction or as fuel.

Wood that is freshly cut will automatically dry out in a wood pile over time. 

The default seasoning duration is 5 days, but depending on the type of wood, and the type of wood item, it can take less time. Hardwood will take longer to season than softwood. Wood will also dry faster when protected from the rain and snow, under a roof, or inside a cave.

|Input material|Seasoned material|
|---|---|
|[Peeled Logs](Peeled-Log)|[Seasoned Peeled Logs](Peeled-Log)|

### Notes

* A wood pile can accept items by other mods and can also season them if desired, via the API.
* By default odd rows are rotated similar to TFC log pile but this can be disabled in the options.
* Chopped logs take advantage of Log Wall textures and render differently than that do in a TFC log pile.
* Wood Pile can be oriented in all 4 horizontal directions.
* Neither [Peeled Logs](Peeled-Log) or [Seasoned Peeled Logs](Peeled-Log) can be used as fuel in a fire pit.

### Future Features

* It will be possible to make charcoal by setting wood piles on fire and covering them up with dirt.
* It will be possible to season [Firewood](Firewood) and TFC logs pending making fire pit accept other than hard coded fuels.

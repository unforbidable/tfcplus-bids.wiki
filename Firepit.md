### Description

Firepit is a replacement block for the classic TFC firepit with additional functionality.

### Construction

Firepit construction requires [Kindling](Kindling), and two loose rocks. You can craft a basic [Straw Kindling](Kindling) from sticks and straw.

Drop two loose rocks on the ground where you want your firepit to be and then right click the top of the block while holding [Kindling](Kindling) in your hand.

A firepit is unlit when placed.

### Starting fire

To start a fire you need a fire starter and some kind of kindling in the very bottom fuel slot. When you have just created a firepit, the kindling you used to create the firepit is now in this slot. When relighting a firepit that has gone off, more kindling will be needed.

![FirepitKindling](https://user-images.githubusercontent.com/14938119/183415819-30e114ff-d39d-4c42-bf6d-0df673a544f7.png)

Loose sticks, TFC bundles of sticks, [Small Bundle of Sticks or Tied Bundle of Sticks](Stick-Bundle) can be used as kindling, but it will be less effective than a [Kindling with tinder](Kindling).

Right click the firepit while holding a fire started to start the fire. The rate of success depends on the kindling material and the kind of fire starter used.

### Fuel

Firepit accepts additional material as fuel compared to a classic TFC firepit. 

* [Seasoned Firewood](Firewood)
* [Small Bundle of Sticks and Tied Bundle of Sticks](Stick-Bundle)
* Charcoal, which burns at a lower temperature than it does in a forge, but it also lasts longer than it does in a forge (optional)
* The damaged fire starter that you have no use for at the moment

![FirepitCharcoal](https://user-images.githubusercontent.com/14938119/183417363-20b5c1e0-ead5-4a0e-83a9-356008f7d903.png)

### Ash

As with the original TFC firepit, ash is generated over time as fuel is consumed.

A shovel can be used to remove Ash from an unlit firepit without the need to destroy it.

Ash can be used as an ingredient when making glass or [Soap](Soap). 

### Usage

By default, the new Firepit offers only limited use. It will provide cold protection, allow you to cook food directly in it, smoke food and bees, and probably few other things.

### TFC Compatibility

If you enjoy the new Firepit and you want to use it in place of the classic TFC firepit, there is an option that allows TFC to recognize it as a valid firepit. However, this will in turn cause existing TFC firepits to stop working. This mod will not replace existing TFC firepits already placed in the world. You can change your mind and revert the setting anytime without consequences.

When enabled, creating a firepit the classic way, by using a fire starter and sticks dropped on the ground, creates the new firepit as well, and it will be lit.

|Name|Group|Description|Default|
|:--|---|---|---|
|`replaceFirepitTFC`|`firepit`|Set this to true if you want to replace TFC firepit|`false`|

### Notes

* Firepit can accept fuel and kindling from other mods, however one of the predefined taste profiles needs to be used.
* By default, TFC logs and chopped logs are not a valid fuel for the new Firepit, although this can be changed in the configuration.
* Instead of fire particles, a scaled fire block that reflects the current temp is rendered on top of the firepit.
* Light provided by the firepit changes dynamically and reflects the current temp.

### Future Features

* Firepit will be used as part of [Wood Stove](Wood-Stove) multi block, extending the fuel capacity and allowing fuel automation.
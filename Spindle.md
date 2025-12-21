### Description

Spindle is a tool that is used for spinning various fibers into yarn.

### Recipe

First make a whorl. 

A stone whorl can be created by drilling a rock.

<img width="180" height="114" alt="image" src="https://github.com/user-attachments/assets/49009d4c-0f1e-4e4b-a967-60d009967e8e" />

Combine a whorl and a stick in the crafting grid to craft a spindle.

<img width="180" height="114" alt="image" src="https://github.com/user-attachments/assets/525fb066-35a2-48bb-8153-d26b705babea" />

### Usage

Right click while holding a spindle to attach and start spinning a suitable fiber that is present on your hotbar. If multiple fibers are present on your hotbar, the most left one will be used. Fiber is consumed once successfully attached to the spindle.

Right click and hold the spindle to spin the fiber that has been attached. This process may take several seconds. The progress is indicated with the damage bar filling up as well as spun yarn being visually added on the spindle item.

When the spinning process is complete, right click the spindle while sneaking to retrieve the spun yarn.

By default, the process of spinning takes about 5 real time seconds. Feel free to change the value of `crafting.spinningDurationMultiplier` in the configuration to adjust the duration according to your needs.

### TFC Compatibility

Unlike TFC Spindle, this spindle cannot be used to process fibers using the crafting grid. By default, TFC Spindle is still available.

Set the value of `crafting.removeOriginalSpindleFiberRecipes` in the configuration to `true` to disable TFC Spindle fiber processing recipes in the crafting grid.

### Fibers

The following fibers can be spun.

| Fiber | Yarn |
|---|---|
| Flax fiber | Linen string |
| Cotton bool | Cotton yarn |
| Wool | Wool yarn |

### Notes

* In contrast to TFC spindle, this spindle attempts to simulate the spinning of yarn as a time consuming and laborious activity.
* A spinning wheel device will be added as faster and more convenient means to spin yarn.
* Spinning recipes are listed in NEI if installed.

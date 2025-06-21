# Link API

## link.getOverlay()
returns a table full of overlay functions, more about this in the overlay tab

## link.getInfo()
returns information about the player, such as username, position, dimension, health, hunger, etc

## link.swingMainHand()
yeah this uh doesn't work at all, idk why, it's suppose to, but it just doesn't

## link.raycastBlk(double range)
this will raycast to a block from your looking direction, and will return info such as position, display name, and id

## link.raycastEntity(double range)
same as the block one, but with entities instead. will return thing such as uuid, id (so like minecraft:pig I think), and if it's a entity that's alive (aka that has health) then it will show health, and other related things.

## link.consume(int slot)
this will eat any food item from any inventory slot, please note that it starts from 0 not 1. I can eventually change this if people don't like this.

## link.lookAtBlock(double x, double y, double z)
this will make your player look at a certain block.

## link.lookAt(double x, double y)
this will take in a yaw and pitch and rotate the players head accordingly 

## link.list()
returns a table similar to chest.list(). The functionality is going to change in the future, right now when it sees a empty slot it just skips it, so you could go from slot 1 to slot 20 and it will still be list[1] and list[2]

## link.getSlot(int slot)
returns data about the item slot in your inventory.

## link.moveItem(int fromSlot, int count, int toSlot)
this will move a item from a slot, to another slot, at the time of writing this there is a item deletion glitch that WILL be fixed and the wiki will be updated

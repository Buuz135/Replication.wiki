_This page will explain how to use the mod (even though the [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/replication) already does so) by listing what each block does in addition to an explanation of their UI._

Every block requires power (in the form of Forge Energy), which must be supplied from an external mod of your choice.

The mod's config file allows you to customize power usage rates and the time taken per operation.

<br />

### Matter Network Pipe

**Matter Pipes** are used to transfer Matter between machines. In addition, they will transfer power to any connected machines.

<br />

### Matter Tank

**Matter Tanks** store up to 256,000 of one type of Matter. They are not required, but can be useful on larger Matter Networks.

![](https://github.com/Buuz135/Replication/blob/master/wiki_pics/tank_ui.png)

<br />

### Identification Chamber

Scans any item placed inside of it, storing the replication pattern in a Memory Chip inserted into the dedicated slots (starting with the top slot).

Pattern scans are required in order to replicate items.

![](https://github.com/Buuz135/Replication/blob/master/wiki_pics/chamber_ui.png)

1) Power bar
2) Input slot
3) Chip storage - each Memory Chip can hold 16 item patterns in it, which can then be used by any connected Replicators.

<br />

### Disintegrator

Converts items into Matter, which can be stored in any Matter Tanks connected to the Network. 

![](https://github.com/Buuz135/Replication/blob/master/wiki_pics/disintegrator_ui.png)

1) Power bar
2) Input slots
3) Progress bar
4) Matter tanks

<br />

### Replicator

Converts Matter into the specified item.

![](https://github.com/Buuz135/Replication/blob/master/wiki_pics/replicator_ui.png)

1) Power bar
2) Progress bar
3) Input slot. If Infinite Mode is toggled on, it will keep producing the desired item until the Network runs out of Matter.
4) Output slots

<br />

### Chip Storage

Stores Memory Chips and allows the Network to utilize the Replication Patterns on them. Each one can store up to 8 Memory Chips, and only has one valid Network Connection Slot.

![](https://github.com/Buuz135/Replication/blob/master/wiki_pics/chip_storage_ui.png)

<br />

### Replication Terminal

When connected to a Network, the Replication Terminal allows you to request multiple Replication Operations at once in addition to listing the total volume of Matter the Network currently has.

![](https://github.com/Buuz135/Replication/blob/master/wiki_pics/terminal_ui.png)

1) Pattern list. Lists all the Replication Patterns available from connected Chip Storages.
2) Output slots
3) Matter list. Taken from all connected Matter Tanks.
4) Player inventory

_Note: REI's item panel will overlap the Matter List, which can make it a bit annoying to read._

![](https://github.com/Buuz135/Replication/blob/master/wiki_pics/terminal_ui_rei.png)
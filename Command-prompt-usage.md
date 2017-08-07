Open a [command prompt](https://www.lifewire.com/how-to-open-command-prompt-2618089) and go to the SMBEdit folder.
To see the help, type:

```
python smbedit.py --help 
```

(or just `smbedit --help` if you installed SMBEdit using pip)

Several command line arguments are available and (most) can be used all at once.  

### Display all available command line arguments
```
-h, --help
```

### Read StarMade block config
```
-sm STARMADE_DIR, --starmade_dir STARMADE_DIR
```

Directory path to the StarMade folder, attempting to read block-config file there.  
This has to be done only once.  
The location will then be saved in a config file in your home folder.
This is required to ensure correct hit point values are given to replace blocks 
or if old blocks are converted to the newest version of blocks which have different hit point values.

### Print summary of blueprint
```
-s, --summary  
```

This can be combined with '-verbose' to display more information.  
Using '-debug' detailed information about ALL blocks will be shown and is not recommended unless the entity contains but a few blocks. 

### Save the blueprint
```
-o PATH_OUTPUT, --path_output PATH_OUTPUT
```

The path can be a directory or a '.sment' file path.  
No modification is saved unless this argument is provided.
Using this argument without any other will simply copy a blueprint and give it a new name if so desired.
An output directory will be created if given.  
If the directory or .sment file exists the script will abort to prevent accidental overwriting of an existing blueprint.  
__Important__: Manually changing a blueprint folder name will break it, use the this script to rename a blueprint or use the StarMade client.

### Update entity
```
-u, --update
```

Removes outdated blocks and replaces old docking blocks with basic rails  
In many cases this will be done in any case.  

### Change entity type
```
-et {0,1,2,3,4}, --entity_type {0,1,2,3,4}
```

Available entity types are:  
0: Ship
1: Shop
2: Space Station
3: Asteroid
4: Planet

Changing entity type will automatically update the entity.

### Change entity class
```
-ec {0,1,2,3,4,5,6,7,8}, --entity_class {0,1,2,3,4,5,6,7,8}
```

Classes can only be set for ships and stations.  
Available entity classes are:  
0: General  
1: Mining  
2: Support / Trade  
3: Cargo / Shopping  
4: Attack / Outpost  
5: Defense  
6: Carrier / Shipyard  
7: Scout / Warp Gate  
8: Scavenger / Factory  

### Relocate core/center
```
-m MOVE_CENTER, --move_center MOVE_CENTER
```

The argument can be either a block id or a directional vector like "0,0,1".

#### Move core/center in the direction of x,y,z 
A positive x moves the core to the right.  
A positive y moves the core up.  
A positive z moves the core forward.  

#### Relocate core/center to position of block id
It is possible move the core/center to the position of another block.
If several have the same id, the first hit is used.
In case of a ship, the core will replace the block.  
The ids of blocks can be found at [starmadepedia](https://starmadepedia.net/wiki/ID_list) and on various other websites.

### Mirror entity at axis

```
-ma {x,y,z,xr,yr,zr}, --mirror_axis {x,y,z,xr,yr,zr}
```

Mirror entity at core/center at a specific axis:
x Left to Right  
y Top to Bottom  
z Front to Back  
Add a 'r' to reverse mirror

### Remove blocks
```
-rm REMOVE_BLOCKS, --remove_blocks REMOVE_BLOCKS
```

It is possible to remove all blocks of a specific block id, or a list of comma separated block ids

### Replace blocks
```
-r {old_id}:{new_id}
```

Replace a block of a specific id with another one.  
In most cases, hit points can only be set correct if the '--starmade_dir' is used.
If this is not done, blocks will be set to 1 hp.  
Ids can be looked for at [starmadepedia](https://starmadepedia.net/wiki/ID_list).


### Replace Hull
```
-rh {old_hull_type}:{new_hull_type}
```

Replaces all hull armor of a specific type with another.  
Corners will stay corners, wedges will stay wedges and also keep the same colour.  
Attention: Changes to hazard armor can cause errors, as only yellow and green are available.

h: "Hull"
s: "Standard Armor"
a: "Advanced Armor"
c: "Crystal Armor"
z: "Hazard Armor"

Example to replace advanced armor with hull:

```
python smbedit.py directory/my_station_blueprint -o directory/new_ship_blueprint -rh a:h
```


<!--
### Turn/Tilt entity
```
-t {0,1,2,3,4,5}, --turn {0,1,2,3,4,5}
```
A specific change is represented by a number:  
0: "tilt up",
1: "tilt down",
2: "turn right",
3: "turn left",
4: "tilt right",
5: "tilt left"
-->

The orientation of blocks is not changed.  
A relocation of the core is always done before the entity is turned/tilted.

### Reset hull/armor blocks of ship hull.
```
-rs, --reset_hull_shape
```

Set shape of outer hull/armor blocks of ship hull to cube.
This is done before auto shaping and can be combined with it.

### Auto-shape of hull/armor edges and corners
```
-aw, --auto_wedge
-at, --auto_tetra
-ah, --auto_hepta
-ac, --auto_corner
```

Use either one argument or all at once and hull/armor blocks will be replaced automatically.  
Only  shaped hull/armor blocks will be changed.  
__Important__: 
 * Only the outer cube shaped hull/armor blocks of ship hull will be affected.  
 * The 'inside' of the entity must be closed off from the 'outside' to work right. Plug all holes in the hull!  
    Note: The algorithm does not move diagonally.  
 * The entity must be a single connected entity, the algorithm looks for only one.
 * Docked entities do not count as 'plug' in a hole in the hull.
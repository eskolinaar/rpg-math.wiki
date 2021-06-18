# map structure

Maps can be edited and genereated with the map editor (/map.html).
As there is no dynamic backend, one must store the output manually to a file.

Which maps are loaded is defined in (/scripts/game.js).

## attributes of the map file

**version**

you can choose whatever you want here. when you change something in the file, it would be best to also increase the version number but there is no technical need for that.

**mapname**

to be removed

**height**

the height of the fielddata grid, where every floor/wall tile of the map is defined

**width**

the height of the fielddata grid, where every floor/wall tile of the map is defined

**x**

x component of the starting position of the player in this map

**y**

y component of the starting position of the player in this map

**direction**

the starting direction the player will look. (0==Down, 1==Right, 2==UP, 3==Left) (bug?)

**fielddata**

an array that contains height*width values. each value represents a floor/wall tile at a defined position in the world. 
the first value is the most top/left element in the map editor and the most north/west element in the 3d-world of the game.
the values of the array are the id ob the object in the objectindex (/objects/objectIndex.json) 


                   North
       |---------------------------------|
       |    1       2       3    ...   w |
       |---------------------------------|
       |  w+1     w+2     w+3    ... 2*w |
       |---------------------------------|  East
       | 2w+1    2w+2    2w+3        3*w |            
       |---------------------------------|
       |  ...                            |
       |---------------------------------|
       |                             h*w |
       |---------------------------------|
                  South

**mobs**

* id       -- id of the glb-model in objectIndex
* x        -- starting position from west to east
* y        -- starting position from north to south
* life     -- how many hits this mob can take before being defeated
* movement -- (optional) a value of "none" will make it stay at a spot and not turn. good use for a guard.
* rotation -- (optional) the starting rotation. specially useful in combination with movement=none

**token**

* id       -- id of the glb-model in objectIndex
* x        -- starting position from west to east
* y        -- starting position from north to south
* rotation -- (optional) rotating the token to face a certain direction

**quest**

* event -- the internal event name the quest should listen to, to make progress
* amount -- how many events shall be caught gefore the quest fires the quest_complete event.
* template -- translation for the quest progress text shown at the top right of the screen. One entry per language.

**introtext**

Translations to be shown at the starting screen of the map. One entry per language.

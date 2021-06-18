Welcome to the rpg-math wiki!

## Installation

Since there is no database involved setup is as easy as dropping the repo into a webroot.
There is no build-process needed as well. So you can point your ide to the same directory as the webserver-root and you should be fine.

On windows i can recommend a package like https://www.wampserver.com/en/. But any webserver will do.

## Technical overview

1. The project is based on Three-JS. It is used as a wrapper to the WebGL functions of the browser.
2. jQuery (https://jquery.com/) is used for ui-Animation and ease of use.
3. The shown objects are made with https://www.blender.org/ and exported as GLB-files. They are stored in the ["/object/models"-Directory](https://github.com/eskolinaar/rpg-math/tree/main/objects/models).
4. The map editor ([/map.html](https://github.com/eskolinaar/rpg-math/blob/main/map.html)) ([Live-Version](http://rpg.maurer1108.at/map.html)) can load the maps and change them. Since there is no dynamic backend it cant store the data by itself. One must copy the produced output themselves into a new map file or over the old one. 

A good start into the project is understanding the map files ([/maps](https://github.com/eskolinaar/rpg-math/tree/main/maps)) together with the ObjectIndex [/objects/objectIndex.json](https://github.com/eskolinaar/rpg-math/blob/main/objects/objectIndex.json).

The file ObjectIndex ([/objects/objectIndex.json](https://github.com/eskolinaar/rpg-math/blob/main/objects/objectIndex.json)) defines an id and metadata for every object in the game. Every new model (=glb-file) must be added before use in the game. At startup time the game loops over this index and loads every object into browser memory.

![technical overview fielddata](https://raw.githubusercontent.com/eskolinaar/rpg-math/main/documentation/technical_overview_fielddata.png)

### maps

Maps are stored in [/maps](https://github.com/eskolinaar/rpg-math/tree/main/maps). They are JSON-based and therefore human readable.
The core of every map is the fielddata array together with height and width. The fieldata array contains the object-IDs as stored in the objectIndex. Every floor/wall tile shown in the map is defined there. \
[Read more about map structure](https://github.com/eskolinaar/rpg-math/wiki/map-structure)

### scripts

**main scripts** 

1. [index.html](https://github.com/eskolinaar/rpg-math/blob/main/index.html)  --- everything comes together here
2. [game.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/game.js)     --- startup function & helpers
3. [World.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/World.js)    --- handling webgl. creating the world, render loop, movement animation
4. [movement.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/movement.js)  -- catching player input, moving the player, moving mobs, picking up token
5. [combat.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/combat.js)   --- everything about combat except the math (that is in math.js)
7. [MapManager.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/MapManager.js) - loading a map (inclusive quests and corresponding texts)


**Minor helpers**

These scripts contain logic about a small task abstracted from the core.

* [combatAnimations.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/combatAnimations.js) --- lighting effects on hitting and being hit
* [helper.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/helper.js)     --- Vectors, Positions, parseJSON-Wrapper
* [statistics.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/statistics.js) --- collect statistics to show at the end of the map
* [ui-globe.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/ui-globe.js)   --- ui element that shows mob and player life
* [Math.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/Math.js)       --- logic around math tasks to solve in combat
* [quests.js](https://github.com/eskolinaar/rpg-math/blob/main/scripts/quests.js)     --- all about the objectives to complete the map

**Styles**

* [main.css](https://github.com/eskolinaar/rpg-math/blob/main/scripts/main.css) --- CSS for the game ui
* [map.css](https://github.com/eskolinaar/rpg-math/blob/main/scripts/map.css)  --- CSS for the map editor ui

**External; Three-JS & jQuery**

* three-r124.min.js - main library (see [ThreeJS-Homepage](https://threejs.org/))
* three.module.js - extension for using modules
* GLTFLoader-r124.js - module for loading glb/gltf-files
* jquery-3.3.1.min.js - JavaScript animation & conveniance library (see [jQuery-Homepage](https://jquery.com/))






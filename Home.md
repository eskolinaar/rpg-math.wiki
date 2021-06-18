Welcome to the rpg-math wiki!

## Installation

Since there is no database involved setup is as easy as dropping the repo into a webroot.
There is no build-process needed as well. So you can point your ide to the same directory as the webserver-root and you should be fine.

On windows i can recommend a package like https://www.wampserver.com/en/. But any webserver will do.

## Technical overview

1. The project is based on Three-JS. It is used as a wrapper to the WebGL functions of the browser.
2. jQuery (https://jquery.com/) is used for ui-Animation and ease of use.
3. The shown objects are made with https://www.blender.org/ and exported as GLB-files. They are stored in the "/object/models"-Directory.
4. The map editor (/map.html) can load the maps and change them. Since there is no dynamic backend it cant store the data by itself. One must copy the produced output themselves into a new map file or over the old one. 

A good start into the project is understanding the map files (/maps) together with the ObjectIndex (/objects/objectIndex.json).

The file ObjectIndex (/objects/objectIndex.json) defines an id and metadata for every object in the game. Every new model (=glb-file) must be added before use in the game. At startup time the game loops over this index and loads every object into browser memory.

### maps

Maps are stored in /maps. They are JSON-based and therefore human readable.
The core of every map is the fielddata array together with height and width. The fieldata array contains the object-IDs as stored in the objectIndex. Every floor/wall tile shown in the map is defined there.
(Add link to map structure page here)

### scripts

**main scripts** 

1. index.html  --- everything comes together here
2. game.js     --- startup function & helpers
3. world.js    --- handling webgl. creating the world, render loop, movement animation
4. movement.js  -- catching player input, moving the player, moving mobs, picking up token
5. combat.js   --- everything about combat except the math (that is in math.js)
7. mapManager.js - loading a map (inclusive quests and corresponding texts)


**Minor helpers**

These scripts contain logic about a small task abstracted from the core.

* combatAnimations.js --- lighting effects on hitting and being hit
* helper.js     --- Vectors, Positions, parseJSON-Wrapper
* statistics.js --- collect statistics to show at the end of the map
* ui-globe.js   --- ui element that shows mob and player life
* math.js       --- logic around math tasks to solve in combat
* quests.js     --- all about the objectives to complete the map

**Three-JS**

* three-r124.min.js
* three.module.js
* GLTFLoader-r124.js

**Styles**

main.css --- CSS for the game ui
map.css  --- CSS for the map editor ui








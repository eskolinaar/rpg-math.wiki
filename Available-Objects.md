## Attributes

Objects are registered in the objectIndex. In the objectIndex the following attributes may be defined.

* id - obligatory. This is the id that will be used in maps to reference this object.
* name - A name to recognize the object
* mesh - The file from which the object should be loaded
* symbol - the image that will be used in the map editor
* type - one of the following
* --- floor - for objects/map tiles that can be walked on (or in)
* --- wall - a object/map tile that cannot be walked on
* --- mob - for enemies. they should have a idle and a move animation
* --- token - for something to be picked up when walked on
* orientation(=calc) - optional for floor and wall tiles. defines that the block is rotated with an internal algorithm. equal blocks that sit side by side wont appear identical.

**Deprecated Attributes**

* life
* type=floor-deprecated

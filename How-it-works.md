In basic games, usually entities and players are rendered in layers, one on top of another. However, that may cause overlapping of sprites, like the player being rendered on top of an object or enemy, when he/she is behind. 

##Solution 

There are many ways to solve this. I chose the method where sprites are held in a queue with a priority depending on its position. The way it works is all around the y value of the position of every object. Sprites are ordered from top to bottom (of the screen position) in the queue and are rendered this way. With this method, every sprite will be rendered where it belongs and overlapping will be corrected.

#How to do it
If you want to check the code, besides this notes you can download the Solution release and check the code of every TODO.
###Create a Sprite class
It will have :

•	priority value (float recommended)

•	it’s position

•	it’s Rect & texture.

###Double ended queue
Create a double ended queue in Render module of the class you just have created. It is a double ended queue because it is easier to iterate.

###Method that pushes player sprites to the queue
Create a method that pushes back the sprites of the player and its priority to the queue.
Call it from the player update, and put as its priority the y position of the player in screen plus his height.


### Method that pushes entities sprites to the queue
Basically the same method but with the entities and set the priority as you did with the player
### Iterate and blit!
Iterate the queue and blit every element that its in it.
For now there should be no order or priority done.
###Reorder de queue.
Iterate the queue before it blits!
swap the elements so that they stay in an order from lower to higher priority value.

###Done!

Now it should work and link should not overlap any entity in the map.


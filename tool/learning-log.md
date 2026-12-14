# Tool Learning Log

## Tool: **Study Tool**

## Project: **Godot**

---

### 10/25/2026:
* Started watching [this video](https://www.youtube.com/watch?v=oED12Mo2018) for about 8 minutes
    * Used to make all sorts of games
    * Game engine to make video games
    * Learned how to input a character avatar into the screen
* Some challenges were tring to figure out how to use the tool and how to get the sprite

* Next time gonna try to do more tinkering and see whether or not this tool is the right one for what I want to make or switch my topic to a app. 

### 11/02/2026:
* Continue watching [this video](https://www.youtube.com/watch?v=oED12Mo2018)
    * Learned how to add in a sprite
        * Go to other node
        * Go to node2D
        * Go to collisionObject2D and then physicsBody2D then characterBody2D
        * Allows for you to add in your own sprites
            * Can use pixel adventure for sprite
* Some challenges were tring to actually find the parts within node2D as it was difficult trying to find collisionObject2D and also trying to figure out what link the person used to find the sprite.
* Next time gonna try and make a platform and figure out how to put Godot into my IDE.

### 11/22/2026:
* Continue watching [this video](https://www.youtube.com/watch?v=oED12Mo2018) and [this video](https://www.youtube.com/watch?v=Lh9xOh7nhLo)
    * First one is how to use godot and the second one is how to connect godot to IDE
* Attempted to add godot onto IDE including installling godot had some issues that still has to be resolved which will be continued over Thanksgiving break. 
* SOme challenges were finding a up to date video and just figuring out how to install godot because most of the stuff we need are already on our IDE but that was a struggle. 
* Next time gonna finish the setup and fix my sprite and start to build a platform

### 11/23/2026
* Continue watching [this video](https://www.youtube.com/watch?v=oED12Mo2018) and [this video](https://www.youtube.com/watch?v=Lh9xOh7nhLo)

``` java
# Create a vector with coordinates (2, 5).
var a = Vector2(2, 5)
# Create a vector and assign x and y manually.
var b = Vector2()
b.x = 3
b.y = 1
```
* Used to create two vectors one is set with coordinates while the other one is assgined manually

``` java
var c = a * 2  # (2, 5) * 2 = (4, 10)
var d = b / 3  # (3, 6) / 3 = (1, 2)
var e = d * -2 # (1, 2) * -2 = (-2, -4)
```
* Is also used to make vectors but increases the distance between the points using scalar which multiplies or divdies the distance between the dots.

* Challenges were trying to understand the code as it is different compared to what we have been learning.
* Next steps is continuing to tinker with Godot and fixing the IDE connect situation. 


### 11/30/2026
* Continue watching [this video](https://www.youtube.com/watch?v=oED12Mo2018) and [this video](https://www.youtube.com/watch?v=Lh9xOh7nhLo)

``` java
float area_range = 5.0 

void set_param(value: float)

float get_param()
```
* Shows the range of the area in the units of meters and shows the maximum distance between two points

``` java
bool debug_fill = true 

void set_enable_debug_fill(value: bool)

bool get_enable_debug_fill()
```
* If boolean is true then it will fill in with a solid fill color

* Challenges were trying to understand the code and figuring out how to change the stuff without it crashing
* Next steps is continuing to tinker and learn my tool

### 12/13/2026
* Continue watching [this video](https://www.youtube.com/watch?v=oED12Mo2018)

``` js
$Left.target = $Right.get_node("Receiver")

# Left
var target: Node
func execute():
	# Do something with 'target'.

# Right
func _init():
	var receiver = Receiver.new()
	add_child(receiver)
```
* Nodes are siblings and the parent-child relationsip also applies towards the relations of objects

``` js
const MyNode = preload("my_node.gd")
const MyScene = preload("my_scene.tscn")
var node = Node.new()
var my_node = MyNode.new() # Same method call.
var my_scene = MyScene.instantiate() # Different method call.
var my_inherited_scene = MyScene.instantiate(PackedScene.GEN_EDIT_STATE_MAIN) # Create scene inheriting from MyScene.
```
 * Creating node and scene and the larger and more complex the node is, the more of a reason to build a scene

 * Challenges were to find time to do this and also figure out what the lines mean
 * Next steps continue to tinker especially during winter break
<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->

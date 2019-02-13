## BLACK BOX REPRESENTATION
![black box](https://user-images.githubusercontent.com/46929012/52626287-def62e00-2ed8-11e9-9189-8474b8d8f68f.png)

## MAIN FUNCTIONS
1. Gesture controlled propagation.
 
2. Notify the user by sensing of obstacles.

3. Lifting obstacle and placing it when stopped.

## USER INTERACTION-SYSTEM BEHAVIOR TABLE
# MOVEMENT

|USER|SYSTEM|
|-|-|
|Switch the device on|The device starts|
|Provide signals through gestures|Move according to the gestures given|

# OBSTACLE NOTIFICATION
|USER|SYSTEM|
|-|-|
| Provide gestures so that the bot reaches the obstacle.     |Sense the obstacle|
| |Stop|
|       |Notify the user|

# PLACE OBJECT
|USER|SYSTEM|
|-|-|
|       |Lift the object.|
|Move the bot through gestures.|Moves the object.|
|Stops giving gestures when the bot is at the place where the object is to be dropped. |Stops|
|        |Places the object.|

## FUNCTIONAL TREE

![function tree](https://user-images.githubusercontent.com/46929012/52624645-32667d00-2ed5-11e9-9a32-e9133bb4ddae.png)

## GLASS BOX REPRESENTATION

![glass box](https://user-images.githubusercontent.com/46929012/52626405-1f55ac00-2ed9-11e9-8e9a-d614ff264c7d.png)


## MORPHOLOGICAL CHART

|FUNCTION|1ST ALTERNATIVE|2ND ALTERNATIVE|3RD ALTERNATIVE|

|-|-|-|-|

|MOVEMENT |Chain drives|4-wheeled structure|3-wheeled structure|

|INDICATION|LED lights | Buzzer|  |

|PICK AND PLACE OBSTACLE| Linkage arm| Scissor arm|



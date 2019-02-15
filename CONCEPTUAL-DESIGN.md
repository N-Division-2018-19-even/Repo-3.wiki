## Design a gesture based crane for a museum, it must be user friendly and must have maximum range of gesture control,and it should have an alternate mode for control from a device.It must have dimensions 10 *10 *15 inch,weighing not more than 3kg and and must be able to pick and place the object of upto 50 grams,the total budget should not exceed more than Rs.4000.It must be able to change its direction and must have maximum range. It must notify if there is any obstacle in the path.
## BLACK BOX REPRESENTATION
![black box](https://user-images.githubusercontent.com/46929012/52626287-def62e00-2ed8-11e9-9189-8474b8d8f68f.png)

## MAIN FUNCTIONS
1. Gesture controlled propagation.
 
2. Notify the user by sensing of object.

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
| Provide gestures so that the bot reaches the object.     |Sense the object|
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

![glass box 01](https://user-images.githubusercontent.com/46929012/52787930-6b455400-3085-11e9-9b8c-8117f87ac6c8.png)


## MORPHOLOGICAL CHART

## FUNCTION-MOVEMENT

SUB-FUNCTION|1ST ALTERNATIVE|2ND ALTERNATIVE|3RD ALTERNATIVE
-|-|-|-
SENSING GESTURES|Gyroscopic sensor|Accelerometer|IR sensor
MOVEMENT|Chain drives|4 wheeled structure|3 wheeled structure |

##FUNCTION-SENSING OBJECT

SUB-FUNCTION|1ST ALTERNATIVE|2ND ALTERNATIVE|3RD ALTERNATIVE
-|-|-|-
SENSING THE OBJECT|Proximity sensor|IR sensor| |
NOTIFYING THE USER|LED|Buzzer|  |

##FUNCTION-PICKING AND PLACING OBJECT

SUB-FUNCTION|1ST ALTERNATIVE|2ND ALTERNATIVE|3RD ALTERNATIVE
-|-|-|-
PICKING AND PLACING THE OBSTACLE|Linkage arm|Scissor mechanism| Pulley mechanism

## CONCEPTS

CONCEPT 1
![]( ![design 1bb](https://user-images.githubusercontent.com/46929012/52836206-d5a2d680-310f-11e9-9b6b-a62b4315e4a3.jpg))

CONCEPT 2

![](![design 2 e](https://user-images.githubusercontent.com/46929012/52836372-5366e200-3110-11e9-84f3-c7cc810f1040.jpg))

CONCEPT 3 

![](![whatsapp image 2019-02-14 at 6 00 20 pm](https://user-images.githubusercontent.com/46929012/52792134-a5682300-3090-11e9-9d9f-7b9099bbc585.jpeg))

CONCEPT 4

![](![aeb23c2d-1dd5-4111-8e43-683495f14d59](https://user-images.githubusercontent.com/46929012/52793056-d9dcde80-3092-11e9-992a-f8cdd95162b6.jpg)


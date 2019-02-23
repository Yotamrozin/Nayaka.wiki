## Goal
Every key pressed has a relationship with the previous ones, depending on their proximity and the overall direction and rhythm of the movement. In order to understand those relations, the keys have to be mapped out spatially. While each keyboard has a little difference of layout, we will begin with the most standard _BS 4822 QWERTY_.

## Simulating the keyboard
Therefore, the keyboard should be regarded as a physical 2D space, regarding the proximity of keys and the motion tangents going through the layout. To work easily with this information, the input should drive a simulation of the keyboard. 

## Challenges
* The spacebar and other keys are wide and do not tell where the player is on the layout.

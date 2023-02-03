![](https://github.com/jogardiaz/aparejador/blob/main/documentation/build.png?raw=true)Welcome to the aparejador wiki!

Aparejador is a modular autorig for maya (still being developed) 

By the moment you have to run the follow lines to generate the guide, you can modify the name, the amount or the color, but the type has to be one of those since they are the modules that currently exist
NOTE: Be sure to place Foot_ball and Foot_toes guides in the same position of Leg_Ball to get proper movements

![](https://github.com/jogardiaz/aparejador/blob/main/documentation/generate%20guides.png)

For the colors you have the follow options

![](https://github.com/jogardiaz/aparejador/blob/main/documentation/colors.png)

An optional steps are the guide_sizes and mirror_guides, guide_sizes will be automatically done in the future but right now you can use the function to rescale the guides, this is just a visualization thing.

To use mirror_guides you have to tell the correct_side and the side that will be mirrored, just be carefull to mirror the same modules (L_hand to R_hand for example)

![](https://github.com/jogardiaz/aparejador/blob/main/documentation/optionals.png?raw=true) 

Next step is to pivot correctly the guides, it doesn't matter the rotations, since next step is to generate some joints to have correct rotations, visibility usually is off since the orient joint from maya use to work fine and you can jump to generate rig, but if you aren't completly sure, you can generate the joints with visibility on and then modify their axis manually, the final rig is going to follow this rotations. 

![](https://github.com/jogardiaz/aparejador/blob/main/documentation/create%20joints.png)

Finally you have to run the follow lines in order to build the rig, if you did everything right, your rig will be done after this point

![](https://github.com/jogardiaz/aparejador/blob/main/documentation/build.png?raw=true)
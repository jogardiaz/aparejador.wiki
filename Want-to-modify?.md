If you want to add new modules, you can add they to modules folder, but you have to add their guides to guides module inside of generate_guides function, also you have to add them to guideType function so the code knows what to do

![](https://github.com/jogardiaz/aparejador/blob/main/documentation/generate%20guides%20develop.png)

Not enough colors for your controls? you can add more in guideType>colorCtl dictionary, this use maya code for colors

![](https://github.com/jogardiaz/aparejador/blob/main/documentation/colors.png)

guides_sizes are something that helps visualization, if you want to use any other shape, you can modify all the functions for guides or you can modify them in this function
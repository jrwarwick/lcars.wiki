This is just my personal notebook for brainstorming, TODO-s, arguing with myself, goofing about,etc.

***
## Expanding existing features

Audio module: 
 * new JS lcarsAudio Module Play Functions:  
   * Processing() chlrllLrrrLrlrlrrb
   * InputOutput() (a.k.a. scrolling?) drdrrdrdrdrdrdrdrdr
   * ChannelOpen() & ChannelClosed()
   * Hailing
   * UserInquery()/ConfirmationRequired()
   * Confirm() / Cancel()
 * Maybe have alternating instances/channels of high-frequency-usage sounds. Such as: have two button press sounds so they can overlap just a smidge during rapid button pressing frenzies (instead of having one button press sound just get missed). Would need also a global/module variable to alternate on every event trigger.
 * look into xenziffen modifications with caching and background loop option

SVG Geometry
 * ?

## Elements/Components to create styling rules for, and then demo/doc:

HTML Tables handled both as:
 * Cartesian grid map, include example with brackets
 * border-less aligned "spreadsheet" grid, "real", original-intent for tables.
   * e.g., https://photos.google.com/share/AF1QipP3NHUTywmTJ7FTf9KGipFpXmVIG7bs9sRm5Zen1u9tlSHokvJQTGJN0COFu-zuyA/photo/AF1QipN4dSmdl7K1x34TLcyq9wQdzxr39yjA87h-EqcD?key=bmpuV2tXekQwcUF2eXVBTGlyT3dHUGxpY1pIeXln
   * respect the Grid (i.e., table should fill in grid-size increments)


https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl  ==>  https://photos.google.com/share/AF1QipP3NHUTywmTJ7FTf9KGipFpXmVIG7bs9sRm5Zen1u9tlSHokvJQTGJN0COFu-zuyA/photo/AF1QipPu6DKvofLVl29byjBAAYevKCDjDxGLSlqSltgA?key=bmpuV2tXekQwcUF2eXVBTGlyT3dHUGxpY1pIeXln
	and/or: OL/UL/dt-dd width-first. displays items LR then wraps down a line and repeats, responsively reflowing. ideally according to grid.


Some kind of basic typical modal popup dialog. Consider the impact of popping up/overlapping, getting a safe reflow. 
maybe even have a little bit of optional popup logic that will look for and prioritize a certain id/class to toggle out, 
but then fall back to just overlapping a corner, but also try to match existing grid increments so we don't get chunks hanging out from underneath.

Responsive multi column, graceful reflow to single column template

"LCARS_mode" module: optional include
Distinct from animation, I think.
 .SetRedAlert apply css classes to everything to make everything red. Or maybe just a desaturation and recolor in filters?
 .SetDisabled apply greyed out to everything and deny beeps actions
 .setGlitchy text scramble, a few random colors
 .SetNominal clear everything Any other mode may have done


Animation module: optional inclusion. 
 * some jquery effects animation like routines for text streaming, highlighting, and maybe some randomization options. 
 * Gentle, but quick fade-in and fade-out to/from black
 * progress bar, warp engine pulsing type thing
 * scan sweep

Microtemplating (or vanilla, there is now an official open standard html5 template spec!) examples

Documented mentions/recommendations (probably not Stylus code for now) of letterspacing and worspacing and line-height adjustments for a few different alternative fonts and where to get the fonts.

## Miscellaneous/Meta things
Capture and refine barjack's design rant
  add to it: current modern, standard design tropes, and their "equivalent" in lcars (e.g., tabs at the top)
  and/or css zen garden approach to semantic markup

Featured projects/things that use this project page:
volunteer usages ? maybe we get a lot of crap this way though. ask Joern. 
glitch.com template project
oracle apex theme
pure, and highly semantic markup

explore polymer/web components and this project as possible partial refactoring

Really read and harvest from here: https://github.com/AllThingsSmitty/css-protips#readme

It seems to me that Bulma css framework is the most genetically similar framework. Grok it some and see what we should/could be doing. Include it in our readme explanations.

Turns out CSS is now doing their own ootb built-in grid system:
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout
Consider refactoring to use the "native" css grid system.


Template/Starter library:
Template Type 0: just blank with centered vert-and-horiz div

Super-templates that can accommodate standard templates in the following ways:
(and hopefully achieve with existing lcars-rows and columns
```
_________________   Simple 2-column: leftside-rightside 
  SECTOR|  SECTOR  
        |
        |
________|________


________________  Simple 2-row: top, bottom
    SECTOR
----------------
    SECTOR
________________


________________  Two-col subdivide on top,
SECTOR|   SECTOR  all the way across on the bottom
------+---------
    SECTOR
________________



________________  Two-col subdivide on bottom,
  SECTOR          all the way across on the top
------+---------
SECTOR|   SECTOR    
______|_________


________________  Quarters
 SECTOR | SECTOR  
--------+-------
 SECTOR | SECTOR
________________

```

Then each SECTOR is one of these (in a container div):
Template types 2-5 need a Left-facing and Right-facting variant
"region"/"sector" terminology.

```
 _   _________________   _
(_| |_________________| |_)

     Type 1 Template


 _   _________________   _
(_| |_________________| |_)



  _____________________   _
 /    _________________| |_)
/    /
|   |
|   |  Type 2 Template
|   |
|   |
|   |
 \   \_________________   _
  \____________________| |_)
  

  
 ___ 
|   |        Type 3 Template
\   \_______________________
 \__________________________|
  __________________________
 /    ______________________|
/    /
|   |
|   |  
|   |
|___|



 _____      _______________
|     \    /               |
|____  \  / _______________|
     \ | | /
     | | | | Type 4 Template
     | | | |  
     | | | |
     | | | |
     | | | |
 ____/ | |  \______________
|______/  \________________|
  


           _________________
          /                 |
         /   _______________|
         |  /
         | |  Type 5 Template 
         | |  
         | |
         | |
         | |
 _______/  |
|_________/ 
```


### maybe some other day
Trapezoid element via css alone:
https://jsfiddle.net/esedic/yf3095ya/


## References and Examples and Inspirations
https://cran.r-project.org/web/packages/lcars/readme/README.html
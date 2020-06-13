This is just my private notebook for brainstorming, TODO-s, arguing with myself, goofing about,etc.

***


HTML Tables handled both as:
 * Cartesian grid map, include example with brackets
 * border-less aligned "spreadsheet" grid

some kind of basic typical modal popup dialog. Consider the impact of popping up/overlapping, getting a safe reflow. 
maybe even have a little bit of optional popup logic that will look for and prioritize a certain id/class to toggle out, 
but then fall back to just overlapping a corner, but also try to match existing grid increments so we don't get chunks hanging out from underneath.

responsive multi column, graceful reflow to single column template

animation module: optional inclusion. 
 * some jquery effects animation like routines for text streaming, highlighting, and maybe some randomization options. 
 * Gentle, but quick fade-in and fade-out to/from black
 * progress bar, warp engine pulsing type thing
 * scan sweep

microtemplating (or vanilla, there is now an html5 template spec!) examples


Capture and refine barjack's design rant
  add to it: current modern, standard design tropes, and their "equivalent" in lcars (e.g., tabs at the top)
  and/or css zen garden approach to semantic markup

featured projects:
volunteer usages ? maybe we get a lot of crap this way though. ask Joern. 
glitch.com template project
oracle apex theme
pure, and highly semantic markup

explore polymer/web componenents and this project as possible partial refactoring

Turns out CSS is now doing their own ootb built-in grid system:
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout
Consider refactoring to use the "native" css grid system.

## Overview

Most of the information the boat needs to know to complete this challenge is concisely described as the location in space of various field elements. Those will be encoded as [tf](http://wiki.ros.org/tf) frames (coordinate systems) relative to which waypoints and locations can be 

This isn't fully implemented yet (see [#25](../issues/25)), but this wiki page describes what that will eventually look like.

## tf tree
tf frames are organized in a tree structure. I propose that our tf tree looks like this:

[![](http://i.imgur.com/724Bd1T.png)](http://i.imgur.com/724Bd1T.png)

The leftmost column is standard ROS stuff. After that, there is a "stable" version of the boat frames that doesn't pitch in the waves and is useful for reasoning on a 2D plane.

To the right is all the transforms for the course, which are initialized manually and updated when proximity is close enough for useful sensor readings to be available.

Also take a look at [ROS standard practices](http://www.ros.org/reps/rep-0105.html) to see how this fits in.


## Next steps
We probably want to invent a file format to quickly edit, load, and save the 2D transformations for all of the field objects. This will hopefully make it easier to create and edit multiple layouts. As we define that format, we should start making a node to read that file, with the eventual intention of updating those positions as sensor data becomes available.
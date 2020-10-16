# ROS tutorials

First, you will need to do the basic [ROS tutorials](https://wiki.ros.org/ROS/Tutorials).
We have a few twists on it for you to follow:

# `catkin_make` vs. `catkin`
There are two tools for using catkin: `catkin_make` and `catkin` (aka [catkin tools](http://catkin-tools.readthedocs.io/en/latest/)).
The ROS tutorials assume you use `catkin_make`, but we recommend using `catkin`.
With `catkin`, it is easier to visualize concurrent builds, and, best of all, you do not have to be in the root directory of your workspace to run `catkin build` (you do if you use `catkin_make`).
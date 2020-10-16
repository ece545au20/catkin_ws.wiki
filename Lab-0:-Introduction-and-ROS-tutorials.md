# ROS tutorials

First, you will need to do the basic [ROS tutorials](https://wiki.ros.org/ROS/Tutorials).
We have a few twists on it for you to follow:

# `catkin_make` vs. `catkin`
There are two tools for using catkin: `catkin_make` and `catkin` (aka [catkin tools](http://catkin-tools.readthedocs.io/en/latest/)).
The ROS tutorials assume you use `catkin_make`, but we recommend using `catkin`.
With `catkin`, it is easier to visualize concurrent builds, and, best of all, you do not have to be in the root directory of your workspace to run `catkin build` (you do if you use `catkin_make`).

## Initializing a New Workspace
``` bash
source /opt/ros/melodic/setup.bash          # Source ROS indigo to use Catkin
mkdir -p ~/catkin_ws/src                    # Make a new workspace and source space
cd ~/catkin_ws                              # Navigate to the workspace root
catkin init                                 # Initialize it with a hidden marker file
```

## Adding Packages to the Workspace
In order to build software with Catkin, it needs to be added to the workspace’s **source space**. You can either download some existing packages, or create one or more empty ones. As shown above, the default path for a Catkin **source space** is ./src relative to the workspace root. A standard Catkin package is simply a directory with a `CMakeLists.txt` file and a `package.xml` file. For more information on Catkin packages see [*workspace mechanics*](https://catkin-tools.readthedocs.io/en/latest/mechanics.html). The shell interaction below shows the creation of four empty packages: `pkg_a`, `pkg_b`, `pkg_c`, and `pkg_d`:

``` bash
cd /tmp/quickstart_ws/src                  # Navigate to the source space
catkin create pkg pkg_a                    # Populate the source space with packages...
catkin create pkg pkg_b
catkin create pkg pkg_c --catkin-deps pkg_a
catkin create pkg pkg_d --catkin-deps pkg_a pkg_b
catkin list                                # List the packages in the workspace
```

After these operations, your workspace’s local directory structure would look like the following (to two levels deep):

``` bash 
cd /tmp/quickstart_ws # Navigate to the workspace root
tree -aL 2            # Show prebuild directory tree
```
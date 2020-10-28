# PID Controller

Watch this video: [PID For Driving](https://www.youtube.com/watch?v=4Y7zG48uHRo)

<iframe width="560" height="315" src="https://www.youtube.com/embed/4Y7zG48uHRo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

![image-20201028102651019](https://i.imgur.com/XBxDKfX.png)



## PID controller in Mushur Car.

Let’s use function `get_rot` function to generate roation matrix:

```python
import numpy as np
"""
	rotation matrix in 2D
"""
def get_rot(theta):
		rot = np.array([[np.cos(theta),  -np.sin(theta)]
             				[np.sin(theta),   np.cos(theta)]])
    return rot
```

Notation Note: (2D case, only considering rotation about z axis)

- Pose: P = [x, y, θ]
- Pose of car B: P<sub>B</sub> = [x<sub>B</sub>, y<sub>B</sub>, θ<sub>B</sub>]
- Pose of car B w.r.t world frame: <sup>w</sup>P<sub>B</sub> = [<sup>w</sup>x<sub>B</sub>, <sup>w</sup>y<sub>B</sub>, <sup>w</sup>θ<sub>B</sub>], or P<sup>w</sup><sub>A</sub>.
- Rotation matrix of car B w.r.t world frame: <sup>w</sup>R<sub>B</sub> = `get_rot`(<sup>w</sup>θ<sub>B</sub>) =

```
| cos(theta) -sin(theta) |
| sin(theta)  cos(theta) |
```

(theta here means:  <sup>w</sup>θ<sub>B</sub>)

- Rotation matrix of world frame w.r.t car B: <sup>B</sup>R<sub>w</sub> = <sup>w</sup>R<sub>B</sub><sup>-1</sup> = `get_rot`(-<sup>w</sup>θ<sub>B</sub>) =

```
| cos(theta)  sin(theta) |
| -sin(theta) cos(theta) |
```

- Translation of car B w.r.t world frame: <sup>w</sup>t<sub>B</sub> = [<sup>w</sup>x<sub>B</sub>, <sup>w</sup>y<sub>B</sub>]

- Transformation matrix of car B w.r.t world frame: 

    <sup>w</sup>T<sub>A</sub> =    

    ​		| <sup>w</sup>R<sub>B</sub>  <sup>w</sup>t<sub>B</sub> |
    ​		|  0    1 |

    ​	=

    ​		| cos(<sup>w</sup>θ<sub>B</sub>) -sin(<sup>w</sup>θ<sub>A</sub>)  <sup>w</sup>x<sub>B</sub> |
    ​		| sin(<sup>w</sup>θ<sub>B</sub>)  cos(<sup>w</sup>θ<sub>A</sub>)  <sup>w</sup>y<sub>B</sub> |
    ​		| 0          0        1  |

### Steps to designing a controller

1. Given a planned trajectory `T(t)` to track(eg. when t = 1, T(1) = [x<sub>1</sub>, y<sub>1</sub>, θ<sub>1</sub>]), w.r.t world frame. Given the current pose of our mushur car `A`, [x<sub>A</sub>, y<sub>B</sub>, θ<sub>A</sub>]

1. Pick a specific reference point(Say it’s reference car `B`) on trajectory

1. Compute error to reference point

    - Translation: Cross track error

    ![image-20201028110225343](https://i.imgur.com/MAD5ZqK.png)

    - Rotation: Heading angle error, simply θ<sub>A</sub> - θ<sub>ref</sub> 

1. Compute control law to minimize error

![image-20201028104911793](https://i.imgur.com/QQCqldl.png)

![image-20201028105137355](https://i.imgur.com/WCbrNlI.png)

![image-20201028115615876](https://i.imgur.com/j64qiy9.png)

![image-20201028120336854](https://i.imgur.com/tAeQmuU.png)


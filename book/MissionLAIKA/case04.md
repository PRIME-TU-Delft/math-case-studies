# Linear transformations: Facing wind - I
{bdg-primary}`Animation` {bdg-success}`Slides`

## Mission LAIKA: Facing wind - I
{bdg-primary}`Animation` 

<iframe src="https://collegerama.tudelft.nl/mediasite/Play/242931b67c374b6482d053ad2f7dcd1d1d" style="width: 100%; height: 500px;" title="Collegerama video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Mission LAIKA: Pitch, roll, yaw
{bdg-success}`Slides`

An aircraft in flight is free to rotate in three dimensions about the pitch, roll and yaw axes:

<img src="../MissionLAIKA/img/case4-1.png">

What kind of matrix operations do we need to control the aircraft?

In three dimensions, control systems work with the following rotation matrices:

$$\text{Roll: } R_x(\theta) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos (\theta) & - \sin (\theta)  \\ 0 & \sin (\theta) &  \cos (\theta)  \end{bmatrix}$$


$$\text{Pitch: } R_y(\theta) = \begin{bmatrix} \cos (\theta) & 0 & \sin (\theta) \\ 0 & 1 & 0  \\ - \sin (\theta) & 0 &  \cos (\theta)  \end{bmatrix}$$

$$\text{Yaw: } R_z(\theta) = \begin{bmatrix} \cos (\theta) & - \sin (\theta) & 0 \\ \sin (\theta) & \cos (\theta) & 0  \\ 0 & 0 &  1 \end{bmatrix}$$

### Grasple 

<iframe height="560" src="https://embed.grasple.com/exercises/2714ec7d-39d8-4511-87f6-df2f5a361670?id=130617" title="Grasple Exercise 130617" width="100%" allow="clipboard-read; clipboard-write"></iframe>

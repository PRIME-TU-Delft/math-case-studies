# Invertibility of matrices: Looking from a different angle
{bdg-success}`Slides`

#### Mission LAIKA: Looking from a different angle

```{admonition} Tip
:class: tip
_The following can be set as slides in a lecture presentation introducing invertibility of matrices._
```

Let's say that the direction vector of the airplane is $\textbf{x} = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}$. 
After several maneuvers in the air (rotations) it changed. 


Let $\sigma_1 (\textbf{x})$ denote the yaw, $\sigma_2 (\textbf{x})$ the pitch and $\sigma_3 (\textbf{x})$ the roll, respectively with angles $\psi$, $\theta$, $\phi$. 
<!-- For their matrix representations $A_{yaw}(\psi)$, $A_{pitch}(\theta)$ and $A_{roll}(\phi)$, see the slides of lecture 4. -->
<img src="../MissionLAIKA/img/case7-1.png">

In three dimensions, control systems work with the following rotation matrices:

$$\text{Roll:  } R_x(\theta) = \begin{bmatrix}
1 & 0 & 0 \\ 0 & \cos(\theta) & -\sin(\theta) \\
0 & \sin(\theta) & \cos(\theta) \end{bmatrix}$$

```{figure} https://github.com/user-attachments/assets/f5b2b674-d16d-485e-9251-b9310c79a88b
---
width: 60%
name: roll
align: center
---
```



$$\text{Pitch:  } R_y(\theta) = \begin{bmatrix}
\cos(\theta) & 0 & \sin(\theta) \\ 0 & 1 & 0 \\
-\sin(\theta) & 0& \cos(\theta) \end{bmatrix}$$

```{figure} https://github.com/user-attachments/assets/3cad2319-58b0-435a-aa6f-a6dedaceb66b
---
width: 60%
name: pitch
align: center
---
```



$$\text{Yaw:  } R_z(\theta) = \begin{bmatrix}
\cos(\theta) & -\sin(\theta) & 0 \\ \sin(\theta) & \cos(\theta) & 0\\
0 & 0 & 1 \end{bmatrix}$$

```{figure} https://github.com/user-attachments/assets/416d8eca-644c-4b74-bb5c-74f59eefd88f
---
width: 60%
name: pitch
align: center
---
```


From the Grasple exercise on Mission LAIKA: Pitch Perfect, remember that the matrix expression for the combination of all rotations, performed in the order yaw, then pitch, and finally roll, is given by:

$$A = A_{roll}(\phi)A_{pitch}(\theta)A_{yaw}(\psi)$$
$$
A = \begin{bmatrix}
\cos(\theta)\cos(\psi) & -\cos(\theta)\sin(\psi) & \sin(\theta) \\
\sin(\phi)\sin(\theta)\cos(\psi)+\cos(\phi)\sin(\psi) & -\sin(\phi)\sin(\theta)\sin(\psi)+\cos(\phi)\cos(\psi) & -\sin(\phi)\cos(\theta) \\
-\cos(\phi)\sin(\theta)\cos(\psi)+\sin(\phi)\sin(\psi) & \cos(\phi)\sin(\theta)\sin(\psi)+\sin(\phi)\cos(\psi) & \cos(\phi)\cos(\theta)
\end{bmatrix}$$

::::{question}
:type: multiple-choice
:variant: single-select
:showanswer:

Given:

$A = A_{roll}(\phi)A_{pitch}(\theta)A_{yaw}(\psi)$

What is $A^{-1}$?
<img src="../MissionLAIKA/img/case7-2.png">


---
[ ] $A^{-1}=A_{yaw}(\psi)A_{pitch}(\theta)A_{roll}(\phi)$
[ ] $A^{-1}=A_{roll}(-\phi)A_{pitch}(-\theta)A_{yaw}(-\psi)$
[x] $A^{-1}=A_{yaw}(-\psi)A_{pitch}(-\theta)A_{roll}(-\phi)$
:::
[ ] $A^{-1}=A_{roll}(\phi)A_{pitch}(\theta)A_{yaw}(\psi)$
---
::::



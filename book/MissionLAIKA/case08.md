# Subspaces: Navigating Subspaces
{bdg-primary}`Animation` {bdg-success}`Slides`

## Will the wings fall off? - Part A
{bdg-primary}`Animation` 

The case Mission LAIKA: will the wings fall off? consists of three parts: A, B and C. 
Part A is an introduction of the model and sets the scene for the case on Subspaces. 
Part B and Part C are linked to the topic of Eigenvalues and eigenvectors.

<iframe src="https://collegerama.tudelft.nl/mediasite/Play/85c0cd9fa98b42bc860ff42a4587fda21d" style="width: 100%; height: 500px;" title="Collegerama video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>



## Mission LAIKA: Electricity in the cabin.
{bdg-success}`Slides`

```{admonition} Tip
:class: tip

_The following can be set as slides in a lecture presentation on subspaces._
```

Remember lecture 1: we solved the problem about an electric circuit in the Cessna cabin. To solve that problem we used a system of linear equations dictated by Kirchhoff's rule. Let's look at that problem again.

```{figure} ../MissionLAIKA/img/case1-1.jpg
---
width: 60%
name: intro1
align: center
---
Cessna Citation Dashboard
```
```{figure} ../MissionLAIKA/img/case1-3.png
---
width: 60%
name: intro2
align: center
---
Electrical Scheme of Cessna Citation
```


## Mission LAIKA: Kirchhoff's Laws
{bdg-success}`Slides`


::::{question} Exercise Kirchhoff's Laws:
:type: multiple-choice
:variant: single-select
:showanswer:

\begin{cases}
3I_1+3I_2 = 24 \\
3I_2 + 7I_3 = 29 \\
I_1 - I_2 + I_3 = 0
\end{cases} \Rightarrow A = \begin{bmatrix} 
3 & 3 & 0\\
0 & 3 & 7\\
1 & -1 & 1
\end{bmatrix}
$
Let's find Nul $A$. For which $\textbf{x}$ is $A \textbf{x} = \textbf{0}$.
---
[x] Only $\textbf{0}$
> $\textbf{Physical meaning: }$ only $\textbf{x}=\textbf{0}$ is a solution. This means there is no current if there is no voltage.
[ ] $
\textbf{x} = \begin{bmatrix} 24 \\ 29 \\ 0 \end{bmatrix}$
$
[ ] Any $\textbf{x}
:::
[ ] Span \begin{cases} \begin{bmatrix} 3 \\ 0 \\ 1 \end{bmatrix},\begin{bmatrix} 3 \\ 3 \\ -1 \end{bmatrix},\begin{bmatrix} 0 \\ 7 \\ 1 \end{bmatrix} \end{cases}
---
::::

$$
\begin{cases}
\begin{aligned}
3I_1 + 3I_2 &= 24 \\
3I_2 + 7I_3 &= 29
\end{aligned}
\;\Bigg\}\ \text{Voltage law (unit: Volts)} \\[1em]
I_1 - I_2 + I_3 = 0 \;\Big\}\ \text{Current law (unit: Ampères)}
\end{cases}
$$

It is hard to talk about Col $A$, because of the different units and meaning of the equations. Let's focus on the first two equations by substituting $I_1=I_2-I_3$ from the last equation.

New equations: $\begin{cases} 6I_2 - 3I_3 = 24 \\ 3I_2 + 7I_3 = 29 \end{cases}$


::::{question} Exercise Kirchhoff's Laws:
:type: multiple-choice
:variant: multiple-select
:showanswer:
$$
\begin{cases}
6I_2 - 3I_3 = 24 \\ 3I_2 + 7I_3 = 29
\end{cases} \Rightarrow B = \begin{bmatrix} 
6 & 3 \\
-3 & 7
\end{bmatrix}
$$
What is Col $B$?
---
[x] $\mathbb{R}^2$
[x] Span $\begin{cases} \begin{bmatrix} 6 \\ -3 \end{bmatrix},\begin{bmatrix} 3 \\ 7 \end{bmatrix} \end{cases}$
[ ] $\mathbb{R}^3$
:::
[ ] Span $\begin{cases} \begin{bmatrix} 6 \\ -3 \end{bmatrix} \end{cases}$
---
::::

## Mission LAIKA: Physical Meaning

$\textbf{v}=\begin{bmatrix} 24 \\ 29 \end{bmatrix} = \begin{bmatrix} v_1 \\ v_2 \end{bmatrix}$ vector of voltages (input).

Col $B \Rightarrow \textbf{v} = I_2 \begin{bmatrix} 6 \\ -3 \end{bmatrix} + I_3 \begin{bmatrix} 3 \\ 7 \end{bmatrix}$

$\textbf{Meaning: }$ input voltage can be only a linear combination of these vectors. So due to Ohm's law change of input in voltage changes only weights ($I_2, I_3$) a.k.a. current, but not the matrix of the system (the resistance).


### Grasple

<iframe height="560" src="https://embed.grasple.com/exercises/53943641-c383-49f0-8237-309192844013?id=118467" title="Grasple Exercise 118467" width="100%" allow="clipboard-read; clipboard-write"></iframe>

## Navigating Subspaces
<iframe src="https://www.youtube.com/embed/f3VHGpBfLKM?si=jfcom7qB30awlmK_" style="width: 100%; height: 500px;" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


### Grasple

<iframe height="560" src="https://embed.grasple.com/exercises/b7291351-2f7c-4921-b5ab-c815f91084d3?id=131839" title="Grasple Exercise 131839" width="100%" allow="clipboard-read; clipboard-write"></iframe>

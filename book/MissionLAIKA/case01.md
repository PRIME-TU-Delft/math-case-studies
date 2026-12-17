# Linear systems and echelon forms: Cleared for take-off?
{bdg-primary}`Animation` {bdg-success}`Slides`

## Mission LAIKA: Cleared for take-off?
{bdg-primary}`Animation` 
<iframe src="https://collegerama.tudelft.nl/mediasite/Play/6714987703274d2e94b7ad68e944c2981d" style="width: 100%; height: 500px;" title="Collegerama video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


## Mission LAIKA: Electricity in the cabin.
{bdg-success}`Slides`

```{admonition} Tip
:class: tip

_The following can be set as slides in a lecture presentation introducing Kirchhoff's Laws._
```
What is the current distribution in the dashboard?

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


The images show the dashboard of a Cessna Citation II and the electrical scheme of it.

## Mission LAIKA: Kirchhoff's Laws
{bdg-success}`Slides`


1. Kirchhoff's voltage law: The sum of all the voltages around a loop must equal 0.

```{figure} ../MissionLAIKA/img/case1-4.png
---
width: 40%
name: kirchhoffs1
align: center
---
```


$$V_{ab}+V_{bc}+V_{cd}+V_{da}=0$$

2. Kirchhoff's current law: The sum of all the currents entering and exiting a node must equal 0.

```{figure} ../MissionLAIKA/img/case1-5.png
---
width: 40%
name: kirchhoffs2
align: center
---
```

$$I_1+I_2+I_3-I_4-I_5=0$$

<img style="float: left; margin: 40px;" width="300" src="../MissionLAIKA//img/case1-2.png">

System of equations:

Loop 1: $I_1R_1+I_2R_2=V_1$

Loop 2: $I_2R_2+I_3(R_3+R_4)=V_2$

Junction b: $I_1 - I_2 + I_3 = 0$


$
\begin{cases}
3I_1+3I_2 = 24 \\
3I_2 + 7I_3 = 29 \\
I_1 - I_2 + I_3 = 0
\end{cases}
$



<div style="clear: both;">

</div>


::::{question} Exercise Kirchhoff's Laws:
:type: multiple-choice
:variant: single-select
:showanswer:

Find $I_1, I_2, I_3$
$
\begin{cases}
3I_1+3I_2 = 24 \\
3I_2 + 7I_3 = 29 \\
I_1 - I_2 + I_3 = 0
\end{cases}
$

---
[ ] $
\begin{cases}
I_1 = \frac{11}{2} \\
I_2 = \frac{27}{4} \\
I_3 = \frac{5}{4}
\end{cases}
$
[x] $
\begin{cases}
I_1 = 3 \\
I_2 = 5 \\
I_3 = 2
\end{cases}
$
[ ] $
\begin{cases}
I_1 = \frac{6}{5} \\
I_2 = 5 \\
I_3 = \frac{3}{2}
\end{cases}
$
:::
[ ] $
\begin{cases}
I_1 = - \frac{1}{4} \\
I_2 = -4 \\
I_3 = \frac{2}{3}
\end{cases}
$
---
::::

### Grasple

<iframe height="560" src="https://embed.grasple.com/exercises/0393e32a-ef88-46a1-ace0-702b1ac4a3c0?id=115128" title="Grasple Exercise 115128" width="100%" allow="clipboard-read; clipboard-write"></iframe>
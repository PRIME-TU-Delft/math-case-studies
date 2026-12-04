# Spans and vector equations: Into the span!
{bdg-success}`Slides`

## Mission LAIKA: Into the span!

```{admonition} Tip
:class: tip

_The following can be set as slides in a lecture presentation introducing the definition of a Linear combination._
```



The Cessna Citation II flies in the $xyz$-coordinate system. The aircraft starts turning from its current position $\textbf{x}_0$ (assume $\textbf{x}_0=0$), with velocity $\textbf{v}_0$ and acceleration $\textbf{a}$.

<img src="../MissionLAIKA/img/case2-1.png">


We can approximate its position $\textbf{x}(t)$ after $t$ seconds by 
$\textbf{x}(t) = \textbf{x}_0 + \textbf{v}_0 t + \textbf{a} \dfrac{t^2}{2}$.

<img src="../MissionLAIKA/img/case2-2.png">

This means that the trajectory of the airplane lies in the plane spanned by the vectors $\textbf{v}_0$ and $\textbf{a}$.

<img src="../MissionLAIKA/img/case2-3.png">

$\textbf{x}(t) \in \text{Span} \{\textbf{v}_0,\textbf{a}\}$

The future trajectory of the aircraft is predetermined by the set of vectors $\textbf{v}_0$, $\textbf{a}$ and any point in which the aircraft can end is in the span of the characteristics of the flight.

### Grasple

<iframe height="560" src="https://embed.grasple.com/exercises/ab0c1e9e-4b0a-4ddb-b7ad-6b8f57871cce?id=115631" title="Grasple Exercise 115631" width="100%" allow="clipboard-read; clipboard-write"></iframe>

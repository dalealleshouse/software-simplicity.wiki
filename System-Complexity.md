
An important distinction is that *system complexity* is a different concept than
*localized complexity*. Software is composed of many individual parts (modules,
classes, etc...).
- *Localized Complexity* - complexity as viewed from within an individual part
    of the system (this is where more developers concentrate their time)
- *System Complexity* - the sum of the complexity created by the way individual
    parts interact within the system weighted by the amount of time developers
    spend managing the interactions.

More formally, *System Complexity* is defined as:
> The overall system complexity (![C](https://latex.codecogs.com/gif.latex?C))
> is determined by the complexity of each part
> (![c_{p}](https://latex.codecogs.com/gif.latex?c_{p})) weighted by the
> fraction of time developers spend working on that part
> (![t_{p}](https://latex.codecogs.com/gif.latex?t_{p}))
>
> ![Complexity](https://latex.codecogs.com/gif.latex?C=&space;\sum_{p}&space;c_{p}t_{p})

Localized complexity is no doubt unfavorable. However, system complexity is
cataclysmic.

When measuring complexity, it is important to look holistically at coupling,
cohesion, SQL complexity, use of frameworks, and algorithmic complexity.

It is often possible to lower system complexity by raising localized complexity.
(more on this later)

[[Next ->|Wrap it All Up]]

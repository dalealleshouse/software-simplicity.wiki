Every concept discussed up to this point can be considered _naive complexity_.
- Think Georg Cantor's Naive Set Theory
- Immensely important, but does not account for advanced scenarios






Like any competency, understanding software complexity isn't binary. There are
levels of understanding (think Bloom Taxonomy). Your ability to combat
complexity is limited by your competency.

![Complexity Comprehension Levels](complexity-comprehension.png)

1. Automated Complexity
1. Localized Complexity
1. System Complexity

## Automated Complexity Measures
There are amazing algorithms that are capable of identifying complexity via
static code analysis. This is the easiest type of complexity to mitigate.

Cyclomatic Complexity 
- First introduced in 1976 by Thomas J. McCabe in seminal paper *A Complexity
    Measure*
- Code is modeled as a graph where a Node = computation and an Edge = transfer
    of control
    * ![Cyclomatic
        Complexity](https://latex.codecogs.com/gif.latex?M=E-N&plus;2)
        (Complexity = (number of edges) - (number of nodes) + 2)
- The most common accepted limit is 10, but it's just a guideline
    * For those fascinated by Psychology, look up *The Magic Number 7, Plus or
        Minus Two* for some insight into that number
- Many attempts to improve:
    * LCOM4
    * NPath
    * etc...

Coupling is another popular automated complexity measure
- Afferent Coupling (Ca) = number of incoming references
- Efferent Coupling (Ce) = number of outgoing references
- Instability (I) =  The ratio of efferent coupling (Ce) to total coupling (Ce +
    Ca)
    ![I = Ce / (Ce + Ca)](https://latex.codecogs.com/gif.latex?I&space;=&space;Ce&space;/&space;(Ce&space;&plus;&space;Ca))

Measuring software complexity is an ongoing academic pursuit (some would even
call it a holy grail). The subject is WAY to deep to give it justice here.

Most controversial of all complexity reduction techniques. However, its' the
**ONLY** technique that is backed by actual empirical data.
- 1989 - Software Defect Prevention Using McCabe's Complexity Metric by William
    T. Ward found "64% statistical correlation between cyclomatic complexity and
    defect density"

Automated Complexity measures are easy and IMPORTANT. Ignore them at your own
peril. They encourage things like (non-exhaustive):
- Simple logic
- Small functions
- Modular design

Automated measure are not perfect. There are some shortcomings because they:
- Overly focused on Algorithmic Complexity
- Can not access how easy software is for a human to understand.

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

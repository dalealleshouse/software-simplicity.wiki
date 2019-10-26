There are amazing algorithms that are capable of identifying complexity via
static code analysis. This is the easiest type of complexity to mitigate; simply
obtain a static analysis tool and get to analysing your code base.

The most popular automated complexity metric is Cyclomatic Complexity 
- First introduced in 1976 by Thomas J. McCabe in seminal paper _A Complexity
    Measure_
- Code is modeled as a graph where a Node = computation and an Edge = transfer
    of control
    * Complexity (M)
    * Count of Edges (E)
    * Count of Nodes (N)
    * ![Cyclomatic
        Complexity](https://latex.codecogs.com/gif.latex?M=E-N&plus;2)
- The most common accepted Cyclomatic Complexity limit is 10, but it's just a
    guideline
    * For those fascinated by Psychology, look up _The Magic Number 7, Plus or
        Minus Two_ that was published in the Psychological Review for some
        insight into that number
- Many attempts to improve:
    * LCOM4
    * NPath
    * etc...

Coupling is a popular automated complexity measure for architectures
- Instability (I)
- Afferent Coupling (Ca) = number of incoming references
- Efferent Coupling (Ce) = number of outgoing references
- ![I = Ce / (Ce + Ca)](https://latex.codecogs.com/gif.latex?I=\frac{Ce}{Ce&plus;Ca})

There are many more which fall outside the purview of this workshop
- Branching complexity (Sneed Metric)
- Data access complexity (Card Metric)
- Data complexity (Chapin Metric)
- Data flow complexity (Elshof Metric)
- Decisional complexity (McClure Metric)

Measuring software complexity is an ongoing academic pursuit (some would even
call it a holy grail). The subject is WAY too arcane to give it justice here.
- Although automated complexity metrics are supremely relevant in academic
    circles, they are a recondite concept in practice (outside of cyclomatic
    complexity)
    * Don't interpret this as a value judgement
- For a full treatment of this topic, please read _Software complexity: Measures
    and Methods_ by Horst Zuse






Most controversial of all complexity mitigation techniques. However, its' the
**ONLY** technique that is backed by actual empirical data.
- _Software Defect Prevention Using McCabe's Complexity Metric_ by William T.
    Ward found "64% statistical correlation between cyclomatic complexity and
    defect density"

Automated Complexity measures are easy and IMPORTANT. Ignore them at your own
peril. They encourage things like (non-exhaustive):
- Simple logic
- Small functions
- Modular design






Automated measure are not perfect. There are some shortcomings because they:
- Gameable
- Overly focused on Algorithmic Complexity
- Can not access how easy software is for a human to understand.

On the down side, in spite of the many advantages, automated measures can never
truly access how easy software is for a human to understand. Algorithmic
complexity doesn't access even simple things such as meaningful variable names.
Additionally, 
Therefore, it's never a good idea to impose oppressive controls based on
automated complexity measures.

> Key Concept:
>
> It is possible to game automated complexity measurements. Additionally, lower
> complexity measures don't necessarily equate to lower perceived complexity.
> However, they are an excellent "canary" metric.

[[Next ->|Localized Complexity]]

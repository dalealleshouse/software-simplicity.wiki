There are amazing algorithms that are capable of identifying complexity via
static code analysis. This is the easiest type of complexity to mitigate; simply
obtain a static analysis tool and get to analysing your code base.

The most popular automated complexity metric is Cyclomatic Complexity 
- First introduced in 1976 by Thomas J. McCabe in his seminal paper _A
    Complexity Measure_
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

Coupling is a popular automated complexity measure for architecture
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
call it a holy grail). The subject is WAY too convoluted to give it justice
here.
- Although automated complexity metrics are supremely relevant in academic
    circles, they are a recondite concept in practice (outside of cyclomatic
    complexity)
    * Don't interpret this as a value judgement
- For a full treatment of this topic, please read _Software Complexity: Measures
    and Methods_ by Horst Zuse

Automated Complexity measures are **EASY and IMPORTANT**; ignore them at your
own peril.
- Encourage behaviors such as (non-exhaustive):
    * Simple logic
    * Small functions
    * Modular design
- The **ONLY** complexity mitigation technique that is backed by actual
    empirical data.
    * _Software Defect Prevention Using McCabe's Complexity Metric_ by William
        T. Ward found "64% statistical correlation between cyclomatic complexity
        and defect density"

Automated complexity metrics have a dark side. 
- It's **never** favorable to dogmatically enforce a target complexity metric
    * Control Theory 101: never place pressure directly on a measure point
    * Goodhart's Law: "Any observed statistical regularity will tend to
        collapse once pressure is placed upon it for control purposes" (More
        concisely, when a measure becomes a target, it ceases to be a good
        measure)
   * Perverse Incentives (concept common in both game and system theory):
       Enforcing a measurable target often results in unintended consequences
       because people tend to find "creative" methods for achieving results
   * To sum it up, it's fairly easy to "game" complexity metrics
- Can never access cognitive complexity (complexity as perceived by humans)
    - Variable naming, proper decomposition, readability, superfluous features,
        etc..
    - e.g. If you have written a lot of C, the second function is much simpler.
        However, the !! confuses many people.
        ``` JavaScript
        // cyclomatic complexity = 4
        function isValid(value) {
            if (value === null || value === undefined || value === "" || value === 0) {
                return false;
            } else {
                return true;
            }
        }

        // cyclomatic complexity = 1
        function isValid(value) {
            return !!value;
        }
        ```
- It may be necessarily to increase an automated complexity measure in order to
    decrease local or global complexity

**Official Recommendation**: Use automated complexity measures as "canary
metrics" to guide your complexity mitigation endeavors.

> ### Key Concept:
>
> Imposing draconian controls around automated complexity measures will likely
> induce unintended behavior. However, employing them as "canary metrics" can
> greatly reduce the complexity of the code base.

> ### Exercise:
>
> According to the static analysis tool
> [`es6-plato`](https://www.npmjs.com/package/es6-plato), the cyclomatic
> complexity of each function in the class below is:
>
> - constructor = 9
> - getCentury = 6
> - getNationality = 6
>
> What technique(s) would you use to reduce the cyclomatic complexity of the
> following JavaScript class?
> ``` JavaScript
> class Philosopher {
>   constructor(name) {
>     if (
>       name !== 'Descartes' &&
>       name !== 'Kant' &&
>       name !== 'Hegel' &&
>       name !== 'Nietzsche' &&
>       name !== 'Husserl'
>     )
>       throw new Error('Philosopher not found');
>
>     this.name = name;
>   }
>
>   getCentury() {
>     if (name === 'Descartes' || name === 'Kant') return 18;
>
>     if (name === 'Hegel' || name === 'Nietzsche') return 19;
>
>     if (name === 'Husserl') return 20;
>
>     return null;
>   }
>
>   getNationality() {
>     if (name === 'Descartes') return 'French';
>
>     if (
>       name === 'Kant' ||
>       name === 'Hegel' ||
>       name === 'Nietzsche' ||
>       name === 'Husserl'
>     )
>       return 'German';
>
>     return null;
>   }
> }
> ```
>
> <details>
>     <summary>Answer</summary>
>
> There are several correct answers. The most common approach is to use Object
> Oriented principals. The code below demonstrates how to implement a factory
> pattern. According to the `es6-plato` tool, the `philosopherFactory` has a
> cyclomatic complexity of 2 and everything else is 1.
>
> ``` JavaScript
> class Descartes {
>  name = 'Descartes';
>
>  getCentury() { return 18; }
>
>  getNationality() { return 'French'; }
> }
>
> class Kant {
>  name = 'Kant';
>
>  getCentury() { return 18; }
>
>  getNationality() { return 'German'; }
> }
>
> class Hegel {
>  name = 'Hegel';
>
>  getCentury() { return 19; }
>
>  getNationality() { return 'German'; }
> }
>
> class Nietzsche {
>  name = 'Nietzsche';
>
>  getCentury() { return 19; }
>
>  getNationality() { return 'German'; }
> }
>
> class Husserl {
>  name = 'Husserl';
>
>  getCentury() { return 20; }
>
>  getNationality() { return 'German'; }
> }
>
> function philosopherFactory(name) {
>   try {
>       const philosopher = eval(`new ${name}()`);
>   } catch (ReferenceError) {
>       throw new Error('Philosopher not found');
>   }
>
>   return philosopher;
> }
> ```
> **Important Note**: Don't interrupt this as a canonical example of good
> software design practice. This may or may not be appropriate for your
> situation.
> </details>

[[Next ->|Local Complexity]]

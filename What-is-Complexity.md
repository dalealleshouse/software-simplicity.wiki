High Level Definition of Complexity:
> Complexity is anything related to the structure of a software system that
> makes it hard to understand and modify - *A Philosophy of Software Design* by
> John Ousterhout 

At this point, the devil's advocate will often state: "my problem domain is
complex so my software is complex" (too bad they didn't read the following two
papers)

Two papers about complexity that every software professional should read:
- No Silver Bullet, Fred Brooks, 1986
- Out of the Tar Pit, Ben Moseley and Peter Marks, 2006

Fred Brooks introduced the concept of complexity bifurcation. He postulated that
there are two types: essential and accidental. Ben Moseley and Peter Marks
expanded the concept. 

Two Types of Complexity:
- *Essential Complexity* - "is inherit in, and the essence of, the problem (as
    seen by the user)" (Out of the Tar Pit)
- *Accidental Complexity* - "Complexity with which the development team would
    not have to deal in the ideal world (complexity arising from performance
    issues and from suboptimal language and infrastructure)" (Out of the Tar
    Pit)

> ### Key Concept:
>
> From here forward, assume *complexity* refers to *accidental complexity*

> ### Quiz 1
> Classify each source of complexity as either essential or accidental:
> 1. Design patterns
> 1. Regulatory Laws
> 1. Requirements
> 1. Friction between software tools (e.g. Karma and IntelliJ)
> <details>
>     <summary>Answers</summary>
> Classify each source of complexity as either essential or accidental:

> 1. Accidental - a design pattern is a tool used to manage complexity, but also
>    has inherit complexity of it's own
> 1. Essential - the laws regulating a process should never be eliminated
> 1. Essential - software must meet requirements regardless of the inherit
>    complexity
> 1. Accidental - the tools used to create software have little bearing on the
>    problem domain. This is the absolute worst type of accidental complexity
>    because it adds *NO* value to the solution.

> Is it possible to completely eliminate accidental complexity?

> No, accidental complexity is an asymptote. Unless computers are completely
> removed from the solution, accidental complexity will exist.
> </details>
>
> Is it possible to completely eliminate accidental complexity?
> - Yes
> - No

<details>
    <summary>Answers</summary>
Classify each source of complexity as either essential or accidental:

1. Accidental - a design pattern is a tool used to manage complexity, but also
   has inherit complexity of it's own
1. Essential - the laws regulating a process should never be eliminated
1. Essential - software must meet requirements regardless of the inherit
   complexity
1. Accidental - the tools used to create software have little bearing on the
   problem domain. This is the absolute worst type of accidental complexity
   because it adds *NO* value to the solution.

Is it possible to completely eliminate accidental complexity?

No, accidental complexity is an asymptote. Unless computers are completely
removed from the solution, accidental complexity will exist.
</detials>





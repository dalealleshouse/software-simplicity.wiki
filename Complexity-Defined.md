My favorite definition of complexity:
> Complexity is anything related to the structure of a software system that
> makes it hard to understand and modify - *A Philosophy of Software Design* by
> John Ousterhout 

At this point, the devil's advocate will often state: "my problem domain is
complex so my software is complex" (too bad they didn't read the following two
papers)

Two papers about complexity that every software professional should read:
- _No Silver Bullet_ by Fred Brooks
- _Out of the Tar Pit_ by Ben Moseley and Peter Marks

Fred Brooks introduced the concept of complexity bifurcation. He postulated that
there are two types: essential and accidental. Ben Moseley and Peter Marks
expanded the concept. 

- *Essential Complexity* - "is inherit in, and the essence of, the problem (as
    seen by the user)" _Out of the Tar Pit_ by Ben Moseley and Peter Marks
    * Amortization algorithm
    * Flight plan algorithm
- *Accidental Complexity* - "Complexity with which the development team would
    not have to deal in the ideal world (complexity arising from performance
    issues and from suboptimal language and infrastructure)" _Out of the Tar
    Pit_ by Ben Moseley and Peter Marks
    * Tool chains
    * Build processes
    * Frameworks

Accidental Complexity is far more prevalent than essential complexity
- "Much of the complexity that [a programmer] must master is arbitrary
    complexity, forced without rhyme or reason by the many human institutions
    and systems to which his interfaces must conform." _No Silver Bullet_ by
    Fred Brooks

Essentially complex code is different than accidentally complex code
- Essentially complex code is difficult to understand because the problem domain
    is complex
- Accidentally complex code has a measurable level of complexity that makes it
    difficult to understand (cyclomatic complexity, psychological complexity,
    etc...)
- Essentially complex code becomes understandable via research into the domain
- Accidentally complex code will be difficult to understand until it's
    re-written

The bifurcation of complexity isn't binary, it's a continuum
- Accepting some sources of accidental complexity can restrict even greater
    complexity
    * e.g. unit test frameworks
- It is highly context dependant; one team's accidental complexity is another's
    complexity mitigation

It's interesting that accidental complexity is unique to software development.
In other domains, it's considered common sense to avoid it.
- Newtonian physics is often invoked because it's sufficient even though special
    relativity is more accurate
- Mathematicians often employ naive set theory instead of Zermelo Fraenkel set
    theory in spite of Russel's paradox
- Nobody uses a semi truck to pick up groceries

![XKCD](./images/xkcd-simplicity.png)

> ### Key Concept:
>
> Accidental complexity is anything not requite to the end solution that makes
> the system difficult to understand and modify.
>
> From here forward, assume *complexity* refers to *accidental complexity*

> ### Quiz
> Classify each source of complexity as either essential or accidental:
> 1. Design patterns
> 1. Regulatory Laws
> 1. Requirements
> 1. Friction between software tools (e.g. Karma and IntelliJ)
> <details>
>     <summary>Answers</summary>
>
> 1. Accidental - a design pattern is a tool used to manage complexity, but also
>    has inherit complexity of it's own
> 1. Essential - the laws regulating a process should never be eliminated
> 1. Essential - software must meet requirements regardless of the inherit
>    complexity
> 1. Accidental - the tools used to create software have little bearing on the
>    problem domain. This is the absolute worst type of accidental complexity
>    because it adds *NO* value to the end user.
> </details>
>
> Is it possible to completely eliminate accidental complexity?
> - Yes
> - No
> <details>
>     <summary>Answer</summary>
> No, accidental complexity has an asymptote. Unless computers are completely
> removed from the solution, accidental complexity will exist.
> </details>

[[Next ->|Conservation of Energy]]

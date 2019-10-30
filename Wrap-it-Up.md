Summary of Key Concepts

- Axiom #1 of software engineering: Every software professional's primary goal
    should be to create the _simplest solution possible_ that _meets the current
    need_.
- Accidental complexity is anything not requite to the end solution that makes
    the system difficult to understand and modify.
- The law of the conservation of energy applies to software systems. Any energy
    expended that does not directly contribute to the end goal is wasted and
    potentially destructive.
- Unconstrained complexity is a tragedy that increases cost, defects, and
    employee turnover. 
- Simplicity is difficult to combat because it's a concept that can't be
    codified and is therefore difficult to teach.
- On a subjectivity continuum with art at one end and science at the other,
    software complexity sits between the two in the category of craft.
    Controlling complexity requires a data aware, pragmatic approach with an
    empathises on ascetics. Mastering a craft requires skill.
 - Elegant software has congruence with its intended purpose and is expressed in
     the simplest possible way. It's not possible to remove any constructs
     without sacrificing correctness.
- Your ability to recognize complexity is limited by your progression across the
    Dreyfus model continuum. Beginners require explicit rules whereas experts
    typically operate by intuition. Knowing where you are on the continuum
    increases your effectiveness.
- The complexity taxonomy is comprised of _Automated Complexity_, _Local
    Complexity_, and _Global Complexity_. The ability to mitigate specific
    categorizations of complexity is proportional to your skill level. It is
    sometimes necessary to increase the complexity in one classification to
    reduce it in another.
    * Imposing draconian controls around automated complexity measures will
        likely induce unintended behavior. However, employing them as "canary
        metrics" can greatly reduce the complexity of the code base.
    * Local complexity mitigation techniques are not checklist item to be
        applied like a recipe. Rather, they are guidelines and principles that
        require an awareness of the context in which they are applied.
    * Global Complexity
        - The interface of a component should be much less complex than the
            functionality it's hiding.
        - A properly designed interface should hide all implementation details
            from the consumer. Abstraction leakage is likely due to poorly
            planned bounded contexts.
        - Avoid dependencies whenever possible
- Complexity can be difficult to recognize due to psychological phenomenon;
    however, there are some simple heuristics can help identify complexity.
- Regardless of the specific cause of complexity, humans are always the root
    cause. The price of simplicity is the right mindset, commitment to
    continuous improvement, and eternal vigilance.
- Mastering complexity requires cultivating expertise through deliberate
    practice, maintaining a felicitous attitude, and committing oneself to
    pragmatism.

### Check out the [[Bibliography]] for links to all the suggested reading
    materials.

> ### Discussion Questions:
>
> 1. What was the most important concept you learned in this workshop (assuming
>    you learned something)?
>
> 1. What was the least relevant concept you learned today?
>
> 1. What topic do you wish had been covered by wasn't?

[[Next ->|Thank You]]

"The trick is first to strive for that elegance, and then, if we can't achieve
it with an appropriate expenditure of resources, to make sure that, if we are
forced to a complex solution, it's because the problem is complex, not just our
solution." _Software Creativity 2.0_ by Robert Glass

Elegance is often cited yet seldom fully understood. The term, as it applies to
software, originates in the mathematics domain.

In order to understand elegance, one must first understand _symmetry_. Humans
have an almost inexplicable obsession with symmetry.
- Life on this planet evolved with bilateral symmetry, which may account for
    the preoccupation
- Research indicates that the symmetry is highly correlated to perceived beauty
    (Psychology Today)
- The neurotic feeling of trepidation one feels when they encounter stacks of
    multi-colored post-it notes strewn about in a desultory manner stems from
    the perception of a lack of symmetry
- Although of symmetry wasn't understood at the time, Plato's conception of
    beauty as applied to "Platonic Solids" correlates with our modern conception
    of symmetry.

At it's very essence, math is built upon the concept of symmetry.
- Math is an abstraction that allows us to reason about categories of objects
    that are assumed to be symmetrical
- In order to perform basic mathematical function, an artificial symmetry is
    imposed

As a demonstration, in order to express the cardinality of the people in this
room, each person is assumed to be symmetrical meaning that each individual
counts as one regardless of their unique attributes.

![Cardinality](./images/cardinality.png)

By imposing this artificial symmetry, it's possible to reason using abstract
concepts.

![Operations](./images/operations.png)

In this same vain, assume you want to weigh the 3 cakes shown above. A different
type of symmetry must be imposed. The weight is only an _approximation_ because
it would be impossible to calculate the weight to infinite precision.

![Weight](./images/weight.png)

This type of artificial symmetry is obviously useful but it would be **difficult
to categorize it as elegant**. Elegance is a much deeper concept.

There are several popular examples of elegance in mathematics. It's difficult to
conceive them without a sense of awe; they are truly beautiful.
- Pi is the ratio of a circle's circumference to it's diameter  
    ![Pi](https://latex.codecogs.com/gif.latex?\pi=\frac{C}{d})
- The wave equation describes how waves propagate  
    ![Wave Equation](https://latex.codecogs.com/gif.latex?\frac{\partial^2{u}}{\partial{t^2}}=c^2\nabla^2u)
- Einstein field equation explains how the universe has changed over time and
    provides clues to the origin of the universe  
    ![Einstein Field Equation](https://latex.codecogs.com/gif.latex?R_{\mu&space;\nu}-{1&space;\over&space;2}Rg_{\mu&space;\nu}={8\pi&space;G\over&space;c^4}T_{\mu&space;\nu})
- [INSERT YOUR FAVORITE EQUATION HERE]
- so on, and so on, ad nauseam

> ### Discussion Question:
>
> Before reading ahead, answer the following questions.
>
> 1. What makes the formulas above elegant?
>
> 1. What is the difference between the elegant formulas and forced symmetries
>    demonstrated above?

Two essential attributes of elegant math:
1. Maintain _perfect symmetry_ (congruence) with the physical world
1. It's impossible to express any more concisely
    - "Perfection is achieved, not when there is nothing more to add, but when
        there is nothing left to take away." _Wind, Sand, and Stars_ by  Antoine
        de Saint-Exupéry

Elegant math is the simplest possible form of _perfect symmetry_ with the world.
The same is true of software: **elegant code boils away superfluous constructs
and has perfect symmetry with its real world purpose**.

> ### Side Bar:
>
> In mathematics, perfect symmetry implies continuous rather than discrete
> measurement. This is a bit of minutia that we'll ignore. For our purposes,
> assume perfect symmetry implies congruence with reality.

Elegance is something you have to develop and intuition for which is best
achieved via careful examination of existing elegant code.

Is the study of algorithms a waste of time?
- On the one hand, many would say yes because modern tools shield developers
    from them. When was the last time you wrote a sorting algorithm?
- The value isn't in regurgitating code, the value lies in the opportunity to
    assiduously scrutinize the "greatest hits" of elegance in software
- Studying examples of elegant code will greatly increase your chances of
    writing elegant code.

The time deficit prevents review of elegant code during this workshop. However,
here are some amazing sources:
- _How to Write a Spell Corrector_ by Peter Norvig
- _Programming Pearls_ by Jon Bentley
- _Introduction to Algorithms_ by Thomas Cormen, et al

> ### Key Concept:

> Elegant software has congruence with its intended purpose and is expressed in
> the simplest possible way. It's not possible to remove any constructs without
> sacrificing correctness.

[[Next ->|Dreyfus Model]]

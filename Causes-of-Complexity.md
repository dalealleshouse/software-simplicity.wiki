
 ## What Causes Complexity

 1. Dependencies
    - One of the goals of software design is to reduce the number of
        dependencies and make the necessary ones as obvious as possible.
 1. Obscurity
    - Important information is not obvious
    - Inconsistency often contributes to obscurity
    - The need for extensive documentation is a sign that your design is too
        obscure

# Why Complex?

- There is no single development, in either technology or in management
    technique, that by itself promises even one order-of-magnitude improvement
    in [software] productivity, in reliability, in simplicity. — Fred Brooks

- The one thing you can be sure of is when you get any number of people
    together, they will disagree. Topics of disagreement include the problem,
    the solution, and the implementation of the solution.
    - Framing in this way is silly. The are multiple dynamic problems as seen by
        different people in the system.

- Any meaningful program will become complex over time

Blindly following rules leads to complexity
- DRY
- SOLID
- Composition over inheritance

No control over software you must consume (3rd party libs, legacy, etc...)
    * The software "we" write makes up a surprisingly small portion of the
        system

[[Next ->|Managing Complexity]]

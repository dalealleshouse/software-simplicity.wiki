Local complexity is the amount of cognitive difficulty that a human experiences
while attempting to comprehend an individual component (file, module, class,
etc...) of a software system.

This workshop provides only a cursory treatment of this topic because it is the
focus of most software books and tutorials. Additionally, local complexity is
the primary focus of the software craftsmanship movement. The two most prolific
sources of information:
- _Clean Code_ by Robert Martin
- _Agile Software Development, Principals, Patterns, and Practices_ by Robert
    Martin

The focus of local complexity mitigation is:
- Readability
    * Meaningful names for variables, methods, classes, etc..
    * Self describing code that doesn't require comments
    * Small focused functions with limited arguments
- Testability
    * Dependency inversion
- Consistency
    * Code reuse
    * DRY - Don't Repeat Yourself
- Code Structure/Form
    * SOLID
        - Single Responsibility Principle
        - Open Close Principle
        - Liskov Substitution Principle
        - Interface Segregation Principle
        - Dependency Inversion Principle

These are great concepts! Everyone should know, understand, and apply them.
There's only one problem: **Most people write significantly worse code after
ingesting these principles**.
- These are not _checklists_, they are guidelines and mitigation techniques
- Application requires judgement and understanding of context
    * Recall from the _Subjectivity_ section that this is not completely
        subjective endeavor: "Controlling complexity requires a data aware
        pragmatic approach with an empathises on ascetics."
- Recall the _Dreyfus Model_, proper application of this concept requires
    Competent+ skill level


SOLID principals

DRY

[[Next ->|Global Complexity]]

Local complexity is the amount of cognitive difficulty that a human experiences
while attempting to comprehend an individual component (file, module, class,
etc...) of a software system.

This workshop provides only a cursory treatment of this topic because it is the
focus of most software books and tutorials. Additionally, local complexity is
the primary focus of the software craftsmanship movement. The two most prolific
sources for taming local complexity:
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
    * Reuse of code

Requires skill and understanding of context:
- Recall the _Dreyfus Model_, proper application of this concept requires
    Competent+ skill level
- There is very little ambiguity with automated complexity measures
- Accessing cognitive complexity requires judgement and understanding of context
    * Recall from the _Subjectivity_ section that this is not completely
        subjective endeavor: "Controlling complexity requires a data aware
        pragmatic approach with an empathises on ascetics."



SOLID principals

DRY

[[Next ->|Global Complexity]]

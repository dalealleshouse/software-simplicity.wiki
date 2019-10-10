Complexity is never caused by a single catastrophic oversight. It accumulates
slowly like filth in a floor crack. The path to simplicity is one of determined
vigilance.

Specific causes of complexity
- Poor Dependency Management
    * One of the goals of software design is to reduce the number of
        dependencies and make the necessary ones as obvious as possible.
    * Poor module decomposition
        - For more info, read _On the Criteria to be Used in Decomposing Systems
            into Modules_ by David Parnas
- Obscurity
    * Important information is not obvious
    * Inconsistency often contributes to obscurity
    * The need for extensive documentation is a sign that your design is too
        obscure
- Lack of Architectural Congruence
    * Competing factions
    * Switching pairs too frequently
    * Design by committee
    * Partial refactoring
- Under-Engineering
    * Not using a design pattern when one is warranted
    * Failure to create bounded contexts
- Over-Engineering
    * Using a design pattern when one is NOT warranted
    * Solving problems you don't have (trying to predict the future)
    * Oddly enough, trying to manage complexity often leads to rampant
        over-engineering
        - "He who fights too long against dragons becomes a dragon himself; and
            if you gaze too long into the abyss, the abyss will gaze into you" -
            Friedrich Nietzsche
- Misapplication of Tools
    * Following the latest fads (resume-driving development)
    * Over reliance on frameworks
    * Tools chosen by authorities that aren't close enough to daily development
        - Information is power and the power should reside with those who have
            the information

Regardless of the specific cause, humans are always the root cause of complexity
- Dale's law of software entropy - if you have a ball of mud, it's not the fault
    of the tools, it's the fault of the team

Toxic attitudes that breed complexity
- Hubris
    * I can write an all-encompassing system that will meet every need
        - This NEVER works, for the love of all that is good in the world, don't
            so this!
        - ![I've done it again](./images/done_it_again.jpg)
    * _Second System Effect_ - concept popularized by Fred Brooks
- Narcissism 
    * Lack of empathy or awareness of developers using your code
    * Writing more code than you read
        - Contributing to open source builds empathy
- Zealotry
    * Espousing a **RIGHT** way to build software
    * Blindly following rules (DRY, SOLID, etc...)
    * Procrustian bed
- Fashionista
    * Software giant [INSERT YOUR FAVORITE] does it, we should do it
    * It's the _industry standard_
    * Quite possibly the most pernicious problem is software development today
- Minifelia (person who is obsessed with decreasing key strokes)
    - Reducing key strokes is NOT removing complexity!
    - Obfuscation is a much bigger problem than verbose code

It's not just the responsibility of the programmer, PMs and Designers play a BIG
role
- Unnecessary features breed complexity
- Poor designs breed complexity e.g. superfluous branching
        
        
-----

    * Fear of refactoring








Plan for the future but never try to predict it - This is a load of garbage.
Nothing more than talking about of both sides of the mouth.

In order to master complexity - you have to WANT to

Deep understanding mitigates complexity better than any other thing

Making code too generic - if you are tempted to cut and paste code, made
something on as generic as required for that single case


Many code bases are full of "solutions" to "bugs" that are actually just guesses
and these "solutions" are a significant source of complexity in the codebase.
- Actual debugging is accomplished by gathering data until you understand the
    cause of the problem

Common sense 

[[Next ->|Wrap it Up]]


- Code as art
    * Geek Sublime - The difference between poetry and art is that art has
        intrinsic value.

[[Next ->|Managing Complexity]]

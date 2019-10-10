Complexity is never caused by a single catastrophic oversight. It accumulates
slowly like filth in a floor crack. The path to simplicity is one of determined
vigilance.

- Dependencies
    * One of the goals of software design is to reduce the number of
        dependencies and make the necessary ones as obvious as possible.
    * Bounded contexts problems
- Obscurity
    * Important information is not obvious
    * Inconsistency often contributes to obscurity
    * The need for extensive documentation is a sign that your design is too
        obscure
- Lack of architectural congruence
    * Competing factions
    * Switching pairs too frequently
    * Partial refactoring
    * Design by committee
- Improper use of design patterns
    * Design patterns are always a trade off, use them accordingly
    * Blindly following rules (DRY, SOLID, etc...)
    * Not using a design pattern when one is warranted
    * Using a design pattern when one is NOT warranted
    * Fear of refactoring
- Misapplication of tools
    * Following the latest fads
    * Tools chosen by authorities that aren't close enough to daily development
    * Information is power and the power should reside with those who have the
        information
- Code that solves perceived problems instead of actual problems
    * Trying to predict the future
    * Resume-driven development

Toxic attitudes that breed complexity
- Hubris - I can write an all-encompassing system that will meet every need
    * ![I've done it again](./images/done_it_again.jpg)


Reducing key strokes is NOT removing complexity!
- Obfuscation is a much bigger problem than verbose code

Oddly enough, trying to manage complexity often leads to rampant
over-engineering
- Design patterns make it easy to make a system more complex. They achieve
    flexibility and variability by introducing levels of indirection, which can
    complicate a design.
- "He who fights too long against dragons becomes a dragon himself; and if
    you gaze too long into the abyss, the abyss will gaze into you" - Friedrich
    Nietzsche

![XKCD](xkcd-simplicity.png)

Hubris can often lead developers into thinking they can build something complex
enough to meet all future needs. It never works, don't do it. For the love of
all that is good in the world, don't do it!


People who write far more code than they read
- Contributing to open source builds empathy

Plan for the future but never try to predict it - This is a load of garbage.
Nothing more than talking about of both sides of the mouth.

In order to master complexity - you have to WANT to

Designing software by committee is a cause of complexity

Deep understanding mitigates complexity better than any other thing

Making code too generic - if you are tempted to cut and paste code, made
something on as generic as required for that single case

It's not just the responsibility of the programmer, PMs and Designers have a BIG
roles in simplicity
Don't add features you don't need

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

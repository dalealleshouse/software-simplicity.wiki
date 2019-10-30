All [simple software] is alike; each [ball of mud] is [complex] is its own way -
Anna Karenina

Complexity is never caused by a single catastrophic oversight. It accumulates
slowly like filth in a floor crack. The path to simplicity is one of determined
vigilance.

## Specific Causes of Complexity
- Poor Dependency Management
    * Dependencies that add more complexity than they mitigate
    * Extraneous dependencies
- Poor module decomposition
    * For more info, read _On the Criteria to be Used in Decomposing Systems
        into Modules_ by David Parnas
    * Ineffective bounded contexts
- Obscurity
    * Important information is not obvious
    * Inconsistency
- Lack of Architectural Congruence
    * Competing factions
    * Switching pairs too frequently
    * Design by committee
    * Partial refactoring
- Under-Engineering
    * Not using a design pattern when one is warranted
    * Failure to decompose
- Over-Engineering
    * Using a design pattern when one is NOT warranted
    * Solving problems you don't have (trying to predict the future)
    * ![XKCD](./images/xkcd-simplicity.png)
    * What you actually need will ALWAYS be something different than what you
        first envision
    * Oddly enough, trying to manage complexity often leads to rampant
        over-engineering
        - "He who fights too long against dragons becomes a dragon himself; and
            if you gaze too long into the abyss, the abyss will gaze into you"
            _Beyond Good and Evil_ by Friedrich Nietzsche
- Misapplication of Tools
    * Following the latest fads (resume-driving development)
    * Over reliance on frameworks
    * Tools chosen by authorities that aren't close enough to daily development
        - Information is power and the power should reside with those who have
            the information

## Dale's Law of Software Entropy
Regardless of the specific cause, humans are always the root cause of complexity

**Dale's law of software entropy**: if you have a ball of mud, it's not the
fault of the tools, it's the fault of the team
- When complexity gets out of hand, it's tempting to attempt a re-write using
    different tools. This NEVER works, for the love of all that is good in the
    world, don't do this!  
    ![I've done it again](./images/done_it_again.jpg)
- It's typically best to address the complexity iteratively whenever possible
- In extreme cases, some lengthy chores are required to address complexity (suck
    it up PMs...)
    * Obviously, keep each chore as short as possible to mitigate risk;
        sometimes short just isn't an option.

## Attitudes
Toxic attitudes that breed complexity
- Hubris
    * I can write an all-encompassing, future proof system that will meet every
        need
    * _Second System Effect_ "is the tendency of small, elegant, and successful
        systems, to be succeeded by over-engineered, bloated systems, due to
        inflated expectations and overconfidence" _The Mythical Man-Month:
        Essays on Software Engineering, Anniversary Edition_ by Fred Brooks
    * Huge upfront design
- Narcissism 
    * Lack of empathy or awareness of developers using your code
    * Writing more code than you read
- Zealotry
    * Espousing a **RIGHT** way to build software
    * Blindly following rules (DRY, SOLID, etc...)
    * My stack is the ONLY stack! (Procrustian bed)
        - Procrustes was a son of Poseidon who would offer travelers a free bed
            for the evening. If they were too short for the bed, he would
            stretch them on a rack. If they were too tall, he would chop off
            their feet.
- One Trick Ponies
   * If you pick a stack before you understand the inherit essential complexity,
       you're most likely a zealot
   * Tools are not architecture
- Minifelia (person who is obsessed with decreasing key strokes)
    - Reducing key strokes is NOT removing complexity!
    - Obfuscation is a much bigger problem than verbose code
- Fashionista
    * Software giant [INSERT YOUR FAVORITE] does it, we should do it
    * It's the _industry standard_
    * **Quite possibly the most pernicious problem is software development
        today**

It's not just the responsibility of the programmer, PMs and Designers play a BIG
role
- Unnecessary features breed complexity
- Poor designs breed complexity e.g. superfluous branching

> ### Key Concept:
>
> Regardless of the specific cause of complexity, humans are always the root
> cause. The price of simplicity is the right mindset, commitment to continuous
> improvement, and eternal vigilance.

> ### Exercise:
>
> Open a psychiatric practice that specifically caters to toxic attitudes that
> breed complexity. Ensure you accept all major insurance providers and provide
> cost effective alternatives for the uninsured.

> ### Discussion Question:
>
> 1. What are your favorite techniques for mitigating complexity?
> 
> 1. Once a code base is corrupted with a foul infestation of complexity, is
>     amelioration possible?

[[Next ->|Mastering Complexity]]

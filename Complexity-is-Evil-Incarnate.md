Complexity even has a logo:

![Evil Incarnate](./images/evilincarnate_large.jpg)

Complexity has many undesirable side effects:
- Complex software is _unreliable_
    * "Bugs most commonly come from somebody's failure to reduce complexity"
        _Understanding Software_ by Max Kanat-Alexander
    * "I conclude that there are two ways of constructing a software design: One
        way is to make it so simple that there are obviously no deficiencies and
        the other way is to make it so complicated that there are no obvious
        deficiencies." - _The Emperor's Old Clothes_ by Tony Hoare
- Complex software is _confusing_
    * Increased probability of misuse
    * Increased cycle time
- Complex software is _brittle_
    * The global effects of localized changes aren't clear
- So on, and so on, ad nauseam

It's difficult to quantitatively assess the cost of complexity; however,
according to _Technical Debt in Large Systems: Understanding the cost of
complexity_ by Dan Sturtevant;, complexity results in:
- 2X increase in cycle time (50% decrease in developer productivity)
- 310% increase in defect density
- 10X increase in employee turnover

"The most detestable wickedness, the most horrid cruelties, and the greatest
miseries, that have afflicted the human race have had their origin in this thing
called [software complexity]" _The Age of Reason_ by Thomas Paine (not an exact
quote but I'm pretty sure that's what he meant)

**Most Importantly** complex software is **RIGID**
- "The primary responsibility of software is that it remain **soft**" (as in
    malleable) _The Single Responsibility Principal_ by Robert Martin
- The primary advantage to agile development is being able to pivot quickly, the
    only way to achieve this is via simplicity
- Malleability is the key to creating code and architectures that evolve over
    time

One of the more sinister aspects of software complexity is that, on some level,
it's a _philosophical concept_
- Concepts are impossible to codify and therefore difficult to teach
- "There is something satisfying (and easy!) about teaching and testing a
    collection of facts. There is something unsettling (and difficult!) about
    teaching a collection of ideas" _Software Creativity 2.0_ by Robert Glass
- This is why learning a new framework is significantly easier than learning
    about asymptotic complexity

> ### Exercise:
>
> Illustrate why demonstration is important with the Instructor led "following
> instructions" exercise

Simplicity defies demonstration
- Examples small enough to comprehend in a workshop aren't complex enough to
    demonstrate salient concepts
- Demonstrating advanced techniques with simple examples encourages pupils to
    overcomplicate simple code
- Simplicity is more of a philosophical concept


> ### Key Concept:
>
> Unconstrained complexity is a tragedy that increases cost, defects, and
> employee turnover. 
>
> Simplicity is difficult to combat because it's a concept that can't be
> codified and is therefore difficult to teach.

[[Next ->|Subjectivity]]

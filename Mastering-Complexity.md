At this point, it should be obvious that there isn't a recipe for mastering
complexity. Every guideline must be tempered with wisdom and applied to a
context. Managing complexity is about:
- Commitment to createing the _simplest_ solution that meets the _current_ need
- Eliminating superfluous dependencies
- Jettison any source of complexity that does not contribute directly to the end
    product
- Use automated complexity measures as "canary" metrics
- Mitigate local complexity to make code more readable and testable
- Mitigate global complexity to keep the software soft (malleable)
- Cultivate expertise through deliberate practice in order to apply wisdom

There is no short cut to expertise; however, I can offer a few avenues
opportunities for deliberate practice.
- Critical self examination
    * Do you posses any of the toxic attitudes that breed complexity? (see
        below)
    * Are you a victim of any of the psychological blocks that prevent
        recognizing complexity?
- Read other people's code 
    * Contribute to open source
    * People who write more code than they read tend to write _questionable_
        code
- Talk to people who consume your code
    * Develop empathy for your consumers
    * If a consumer says your code is difficult to understand, it is, accept it
- Understand first principals 
    * Focus more on understanding underlying technologies and less on frameworks
        and tools
    * Create personal projects at a level below your typical layer of
        abstraction
    * Expertise is not cultivated via rote memorization; if you understand the
        underlying concepts you get the details for free
- Read a wide range of material
    * "In my whole life, I have known no wise person (over a broad subject area)
        who didn't read all the time - none, zero." _Poor Charlie's Almanac_ by
        Charles T. Munger
    * Read points of view that cause you cognitive dissonance and learn to
        tolerate and even enjoy the experience
- Participate in a mentorship program

## Attitudes
A large part of mastering complexity is simply cultivating the right attitude;
that is the opposite of the toxic attitudes mentioned earlier (what's the
opposite of toxic? Hygienic?)
- Desire
    * People who care write simple code
- Continuous Improvement
    * Relentless pursuit of better ways
    * Constantly questioning underlying reasoning
- Humility
    * It's impossible to improve when you already know everything
    * Understand that _your stack_ of choice may be not be the _only stack_ or
        even the _most appropriate stack_
- Low Level Expertise (is that even an attitude? Who wrote this content?)
    * As a rule of thumb, it's desirable to have comprehension below the layer
        of abstraction in which you work
        - React programmers should understand JavaScript
        - Java programmers should understand the Java VM
        - C programmers should understand assembly
        - All programmers should understand computation
        - Astronauts should understand rocket propulsion
        - Electricians should understand electron theory
    * "People who have a deep understanding of technology write simple code"
        _Understanding Software_ by Max Kanat-Alexander
- Polymath/Polyglot
    * Understanding a domain from various angles stimulates simple solutions
    - Familiarity with several coding paradigms will often produce superior
        solutions
- **Pragmatism** (bold font denotes importance)
    * Understand that code has no value other then the utility it provides to a
        user
    * Unyielding commitment to providing value
    * Stage Six Critical Thinking as described in _Critical Thinking
        Development: A Stage Theory_ by Linda Paul and Richard Elder
        - Continually revising thinking based on observations
        - Ability to comfortably operate in the "grey areas"
    * Understanding that there are no good or bad solutions; just trade-offs
        that make certain approaches superior in specific contexts

## Complexity Progression
A common stumbling block is that developers feel as if they have failed when
complexity finds it's way into a project. 
- Waxing and waning complexity is a natural progression
- You will undoubtedly discover more simple solutions as you progress

Complexity is not a monotonic function
- A monotonic function always progresses in the same direction.
- For instance, ![g(x) = x^3](https://latex.codecogs.com/gif.latex?g(x)=x^{3})
    is monotonic  
    ![monotonic function](./images/monotonic.png)

It's difficult to access the amount of complexity being added to a system on a
story by story basis. Development teams should be vigilant when they see
complexity to address with intelligent refactoring.
- A healthy complexity progression looks more like
    ![cos](https://latex.codecogs.com/gif.latex?g(x)=\cos(x))  
    ![COS](./images/cos.png)
- It's common for levels of complexity to be somewhat erratic, the key is to
    remain ever watchful
    
When complexity goes unbounded for a long period of time, it becomes more and
more difficult to mitigate.








# Notes

- The fewer the parts, the simpler the program
- Separating from general to specific is simplifying
- Simplicity is tantamount to brevity

Move from specific to general
    * Fisher's Fundamental Theorem - that the better adapted a system is to a
        particular environment, the less adaptable it is to new environments.

The goal is to remove accidental complexity via smart architecture and choice of
tools

- Eliminate all sources of complexity that do not directly contribute to the end
    purpose of the system

- Avoid any code that solves a problem you don't have
- Do NOT try to engineer for the future (XP Concept)

- Don't go to far, the reader has some responsibility for understanding
    * Your responsibility is writing clear code with the expectation that the
        future programmer reading your code understand the basics of programming

Keep data together is easy to understand

Two Approaches
1. Make code simpler and more obvious
1. Encapsulate it so that programmers can work on a system without being exposed
   to all the complexity at once

Making code too generic - if you are tempted to cut and paste code, made
something on as generic as required for that single case

Many code bases are full of "solutions" to "bugs" that are actually just guesses
and these "solutions" are a significant source of complexity in the codebase.
- Actual debugging is accomplished by gathering data until you understand the
    cause of the problem

Common sense 

As Satre says, "existence precedes essence"
The essence of the code should exist before writing it

Mastering complexity requires:
- Building expertise through deliberate practice
- A commitment to pragmatism
- Cultivating a felicitous attitude

> ### Quiz:
>
> How much did you love the humor?
> 1. It was amazing, my elated smile will never again leave my face as long as I
>    draw breath. I've never known such joy.
>
> 1. It changed my entire outlook on life. I was a nihilist at the beginning of
>    the workshop, now I'm filled with hope and zeal for life.
>
> 1. It reconfigured my DNA to make me smarter and more attractive.
>    Additionally, it lengthen my life and engorged my bank account with cold
>    hard cash. Thank you! Thank you so so so so so much!!
>
> 1. All of the above

> ### Discussion Questions:
>
> 1. What was the most important concept you learned in this workshop (assuming
>    you learned something)?
>
> 1. What was the least relevant concept you learned today?
>
> 1. What topic do you wish had been covered by wasn't?


[[Next ->|Wrap it Up]]  

At this point, it should be obvious that there isn't a recipe for mastering
complexity. Every guideline must be tempered with wisdom and applied to a
context. Managing complexity is about:
- **Commitment to creating the _simplest_ solution that meets the _current_
    need**
- Do not event attempt to predict the future (unless of course you have a
    crystal ball and bohemian headband)
- Eliminating superfluous dependencies
- Smart architecture, framework, and tool choices
- Use automated complexity measures as "canary" metrics
- Mitigate local complexity to make code readable and testable
- Mitigate global complexity to keep the software soft (malleable)
- Cultivate expertise through deliberate practice

There is no short cut to expertise; however, I can offer a few avenues
opportunities for deliberate practice.
- Critical self examination
    * Do you posses any of the toxic attitudes that breed complexity? 
    * Are you a victim of any of the psychological blocks that prevent
        recognizing complexity?
- Read other people's code 
    * Contribute to open source (at a bare minimum examine open source code)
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
    * Read perspectives that cause you cognitive dissonance and learn to
        tolerate and even enjoy the experience
- Participate in a mentorship program

## Attitudes
A large part of mastering complexity is simply cultivating the right attitude;
that is, the opposite of the toxic attitudes mentioned earlier (what's the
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
- **Pragmatism** (the bold font denotes importance)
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
A common misconception is that one can totally prevent any accidental complexity
by assiduously writing clean code.
- This is unequivocally false; complexity creeps up you without warning
- The inability to recognize complexity from its onset is not a failure;
    refusing to address it after identifying it is
- Waxing and waning complexity is a natural progression

Complexity is not a monotonic function
- A monotonic function always progresses in the same direction. e.g.  ![g(x) =
    x^3](https://latex.codecogs.com/gif.latex?g(x)=x^{3}) is monotonic  
    ![monotonic function](./images/monotonic.png)
- A healthy complexity progression looks more like
    ![cos](https://latex.codecogs.com/gif.latex?g(x)=\cos(x))  
    ![COS](./images/cos.png)
- It's common for levels of complexity to be somewhat erratic, the key is to
    remain ever watchful

As a side note, when complexity goes unbounded for a long period of time, it
becomes more and more difficult to mitigate.

> ### Key Concept:
>
> Mastering complexity requires cultivating expertise through deliberate
> practice, maintaining a felicitous attitude, and committing oneself to
> pragmatism.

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

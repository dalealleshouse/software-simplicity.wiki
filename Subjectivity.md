It was stated earlier that simplicity is a _philosophical concept_, does that
mean it's completely subjective?
- There is no denying that there is subjective component. For instance, which of
    the following is least complex?
    ``` javascript
    var answer = 1 + 1;
    vs.
    var answer = add(1, 1);
    ```
- For any given code you want to write, there are likely multiple way to write
    it, and not a lot of wisdom about which one to choose.
    * Too many choices cause anxiety _Paradox of Choice_ by Barry Schwartz
    * e.g. "Exercises in Programming Style" by Cristina Videira Lopes shows how
        to write a valid program using 33 different styles in Python
- The real question is, just how subjective is it?

### Subjectivity Continuum
![Subjectivity Continuum](./images/subjectivity.png)

> ### Discussion Question
>
> Before reading ahead, where would you place software on the subjectivity
> continuum shown above?

Is software complexity a science?
- "The word "science" is derived from the Latin word scientia, which is
    knowledge based on demonstrable and reproducible data" Miriam Webster
    Dictionary
    * Those prescribing to the postmodernist view of philosophy will take
        exception to this definition, but at least for the purposes of this
        workshop let's assume it's accurate.
- Is there "demonstrable and reproducible data" for complexity?
    * Complexity measures such as cyclomatic complexity exist; however, they
        only tell part of the story (more on this later in the workshop)
    * "One of the tragedies of software engineering is that, in industry at
        least, we've successfully avoided the metrics-based quality revolution
        that transformed manufacturing." _Taming Complexity_ by Jack Ganssle
    * "We shall be hampered by our inability to measure the goodness of programs
        on an absolute scale. But can we perhaps measure them on a relative
        scale—can we say that program A is better or worse than program B?
        Unfortunately, we will generally not even be able to do that, for
        several reasons. First of all, when is there ever another program with
        which to compare?" _The Psychology of Computer Programming_ by Gerald
        Weinberg




_Simplicity_ and _complexity_ are subjective on some level. Without any standard
and repeatable means of accessing the virtue of a software system, it's open to
interpretation.

We are forced to identify complexity the same way Justice Potter identifies
pornography: "I know it when I see it".
- The result is attitudes reassembling gnosticism and arguments based on
    ascetics (FYI ascetics is a fascinating branch of philosophy)
    * Which of these is the least complex?
 
It's reminiscent of one of the one of the great debates in philosophy: the
existence of objective truth
- Desecrates conception of solipsism denied absolute knowledge of anything
    outside of one's own mind
- Kant postulated that it's impossible to perceive objects in the world with
    subjectivity because the perceiving subject filters the object through their
    senses
- The philosophy of scientism teaches that the scientific method is sufficient
    to overcome one's biases and arrive at objective truth
- Nietzsche denies the existence of truth at all, there are actually multiple
    truths depending on perspective
- Husserl  points out that math represents objective truth so it much exist. One
    plus one is two regardless of how it is encountered

The question remains, is complexity completely subjective? Many people say
software engineering is an art and art is completely subjective. 

It's true that code and art share many qualities; however, there is a
elephantine difference: **art has intrinsic value in and of itself**. 
- In _Critique of Judgment_, Kant said that art, particularly beautiful art, is
    purposiveness without purpose.
    * Software most definitely has a purpose!
- Art has many properties that code does not
    * Invoke emotions
    * Illuminate societal attitudes
    * Convey political perspectives
- The only intrinsic value that code has is the utility it provides to a user.
- For a full treatment of this topic, read _Geek Sublime: The Beauty of Code,
    the Code of Beauty_ by Vikram Chandra




Simplicity is a craft, not an art





The natural conclusion is:
- Libraries and frameworks have no value unless they reduce complexity
- Design patterns have no value unless they reduce complexity

> ### Key Concept:
>
> On some level, software complexity is subjective. However, it is not
> subjective in the same way art is. Any software construct that does not
> directly contribute to its utility has **NO VALUE**. The only value that code
> has is the utility it provides to a user.

[[Next ->|Elegance]]

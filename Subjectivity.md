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
    * e.g. _Exercises in Programming Style_ by Cristina Videira Lopes shows how
        to write a valid program using 33 different styles in Python
- If complexity is completely subjective, how is it any different from
    gnosticism?

It's established that there is a subjective aspect to software complexity; the
question remains, just how subjective is it?

> ### Discussion Question:
>
> Before reading ahead, where would you place software complexity on the
> subjectivity continuum shown above? Why?
>
> ![Subjectivity Continuum](./images/subjectivity.png)

### Is software complexity a science?
- "The word "science" is derived from the Latin word scientia, which is
    knowledge based on demonstrable and reproducible data" Merriam-Webster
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

**Final prognosis**: Although there are a few sources of demonstrable and
reproducible data, it would be difficult to categorize software complexity as a
science. Generally, we are forced to identify complexity the same way Justice
Potter identifies pornography: "I know it when I see it".

### Is software complexity an art?
- "Art, particularly beautiful art, is purposiveness without purpose" _Critique
    of Judgment_ by Immanuel Kant 
- "The program construct, unlike the poet’s words, is real in the sense that it
    moves and works, producing visible outputs separate from the construct
    itself. … The magic of myth and legend has come true in our time. One types
    the correct incantation on a keyboard, and a display screen comes to life,
    showing things that never were nor could be." Problem with Software by Adam
    Barr
- The departure between art and software
    * **art has intrinsic value in and of itself** 
    * **software's only value is the utility it provides to users**
- Art has many purposes that software does not
    * Invoke emotions
    * Illuminate societal attitudes
    * Convey political perspectives
- Many sources place a high degree of value on aesthetics (an absolutely
    fascinating branch of philosophy) in software which seems to imply a shared
    kinship with art.
    * Aesthetics do not contribute to the value of the software; however, they may
        make it easier to maintain which lowers cost
- For a full treatment of this topic, read _Geek Sublime: The Beauty of Code,
    the Code of Beauty_ by Vikram Chandra

**Final Final prognosis**: There are very few similarities between art and
software complexity. The divergence between the two is in where the value lies.
Art has intrinsic value in and of itself whereas the only value software has is
the utility it provides to users.

### Is software complexity a craft?
- A craftsman is defined as "one who creates or performs with skill or dexterity
    especially in the manual arts" Merriam-Webster Dictionary
- Craft seems accurate because I'm positive I've seen code that looked like it
    was created by a kindergartner in art class...
- Craft sits somewhere between the two extremes
    * Utilizes as much data as possible
    * Makes qualitative judgements based on observations
    * Commitment to aesthetics
    * Implies a measure of **pragmatism**
- Craftsmanship requires **skill earned through experience** (more on this
    later)
- For a full treatment of the topic, read _The Software Craftsman:
    Professionalism, Pragmatism, Pride_ by Sandro Mancuso

**Final Final Final Prognosis**: Software complexity has more in common with
craftsmanship than either art or science. 

![Complexity Subjectivity](./images/complexity_subjectivity.png)

<details>
    <summary>Random Observation</summary>

This section is reminiscent of one of the one of the great debates in
philosophy: the existence of objective truth
- Desecrates' conception of solipsism denied absolute knowledge of anything
    outside of one's own mind
- Kant postulated that it's impossible to perceive objects in the world with
    subjectivity because the perceiving object filters the subject through their
    senses
- The philosophy of scientism teaches that the scientific method is sufficient
    to overcome one's biases and arrive at objective truth
- Nietzsche denies the existence of truth at all, there are actually multiple
    truths depending on perspective
- Husserl  points out that math represents objective truth so it much exist. One
    plus one is two regardless of how it is encountered

</details>

> ### Key Concept:
>
> On a subjectivity continuum with art at one end and science at the other,
> software complexity sits between the two in the category of craft. Controlling
> complexity requires a data aware, pragmatic approach with an empathises on
> aesthetics. Mastering a craft requires skill.

> ### Discussion Question:
>
> 1. How do you define elegance as it applies to software?
>
> 1. Does elegance necessitate complexity?
>
> 1. Can you think of any examples of elegant code?

> ### Crafts:
>
> Using construction paper, crayons, barbed wire, concrete, natural herbs,
> iowaska, latex, aardvarks, breakfast cereal, and a glue stick create a
> software complexity diorama that captures the very essence of the concept.

[[Next ->|Elegance]]

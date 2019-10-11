In spite of all the unfavorable outcomes, developers rarely recognize complexity
they have created. I've rarely spoken to a developer whom, despite the state of
their code, believed that they lacked profundity with complexity and how to
prevent it.

Why is complexity difficult to recognize?
- Avoiding complexity seems simple, so it is often approached with hubris
- Without meaningful measurement methodology, we are forced to identify
    complexity the same way Justice Potter identifies pornography: "I know it
    when I see it". This leads to subjectivity and arguments based on ascetics.
    For example:
    ``` JavaScript
    var answer = 1 + 1;
    ```
    vs.
    ``` JavaScript
    var answer = add(1, 1);
    ```
    * This leads to approaches resembling gnosticism
    * "One of the tragedies of software engineering is that, in industry at
        least, we've successfully avoided the metrics-based quality revolution
        that transformed manufacturing." - Jack Ganssle
    * "We shall be hampered by our inability to measure the goodness of programs
        on an absolute scale. But can we perhaps measure them on a relative
        scale—can we say that program A is better or worse than program B?
        Unfortunately, we will generally not even be able to do that, for
        several reasons. First of all, when is there ever another program with
        which to compare?" - Gerald Weinberg 
- For any given code you want to write, there are likely multiple way to write
    it, and not a lot of wisdom about which one to choose.
    * Paradox of choice by Barry Schwartz - more choices do not make us happier
    * Case in point, the book _Exercises in Programming Style_ by Cristina
        Videira Lopes shows how to write a valid program using 33 different
        styles
- Identifying complexity requires a certain amount of experience and there is no
    shortcut to experience. (more on this in part 2)
- Familiarity is often conflated with simplicity
    * See _Simple Made Easy_ by Rick Hickey for full treatment
    * See the "sunk-cost" fallacy. People tend to pugnaciously defend
        technologies for which they are familiar.
- Cognitive Dissonance - mental discomfort experienced by a person who holds two
    or more contradictory ideas which is triggered when a belief clashes with
    evidence
    * "I have mastered complexity" vs evidence of complex code
- "People tend to hold overly favorable views of their abilities in many social
    and intellectual domains." - Dunning-Kruger Effect
    * _Second Order Incompetence_ - condition of being unskilled and unaware of
        it

<details>
    <summary>Supplementary</summary>

Dunning-Kruger really isn't a new revelation. It's been well known for thousands
of years.

- Charles Darwin said, "Ignorance more frequently begets confidence than does
    knowledge"
- William Shakespeare said, "The fool doth think he is wise, but the wise man
    knows himself to be a fool."
- Plato's Socrates said "although I do not suppose that either of us knows
    anything really beautiful and good, I am better off than he is – for he
    knows nothing, and thinks that he knows. I neither know nor think that I
    know"

</details>

A few heuristics for identifying complexity
- Any code that elicits a visceral reaction is complex
    * Fear of changing
    * Angst associated with working on it
- Change amplification
    * A simple change requires many code modifications
- Cognitive load
   * APIs with many methods, global variables, inconsistencies, dependencies
       between modules
   * Sometimes an approach that requires more lines of code is simpler because
       it reduces cognitive load
- Opacity
    * It is not obvious which pieces of code must be modified to complete a
        task, or what information a developer must have to carry out a task
    * These are by far the worst

> ### Key Concept:
>
> Complexity can be difficult to recognize due to psychological phenomenon and
> subjectivity. However, there are some simple heuristics can help identify
> complexity.

> ### Discussion Question:
>
> Can you think of any examples of code in your current projects that can be
> identified as complex using the heuristics above.

[[Next ->|Causes of Complexity]]

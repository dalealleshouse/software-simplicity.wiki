Heuristics for identifying complexity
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
    * The need for extensive documentation is a sign that your design is too
        obscure
- Opacity
    * It is not obvious which pieces of code must be modified to complete a
        task, or what information a developer must have to carry out a task
    * These are by far the worst

In spite of all the unfavorable outcomes, developers seldom recognize complexity
they have created. I've rarely spoken to a developer whom, despite the state of
their code, believed that they lacked profundity with complexity and how to
prevent it.

Why is complexity difficult to recognize?
- Avoiding complexity seems simple, so it is often approached with hubris
- Identifying complexity requires a certain amount of experience and there is no
    shortcut to experience (recall the Dreyfus model)
- Familiarity is often conflated with simplicity
    * "Mere-Exposure Effect" (clinical psychology term): People tend to
        pugnaciously defend technologies for which they are familiar
    * See _Simple Made Easy_ by Rick Hickey for full treatment
- Cognitive Dissonance - mental discomfort experienced by a person who holds two
    or more contradictory ideas which is triggered when a belief clashes with
    evidence
    * "I have mastered complexity" vs evidence of complex code
- Dunning-Kruger Effect: "People tend to hold overly favorable views of their
    abilities in many social and intellectual domains."
    * _Second Order Incompetence_  condition of being unskilled and unaware of
        it
    * _Unskilled and Unaware of It: How Difficulties in Recognizing One's Own
        Incompetence Lead to Inflated Self-Assessments_ by, Justin Kruger and
        David Dunning

<details>
    <summary>Random Observation</summary>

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

> ### Key Concept:
>
> Complexity can be difficult to recognize due to psychological phenomenon;
> however, there are some simple heuristics can help identify complexity.

> ### Discussion Questions:
>
> 1. Can you think of any examples of code in your current projects that can be
>    identified as complex using the heuristics above.
>
> 1. What do you see at the root causes of complexity?

[[Next ->|Causes of Complexity]]

### Alleshouse Software Complexity Taxonomy
![Alleshouse Software Complexity Taxonomy](./images/complexity_taxonomy.png)

> ### Exercises:
>
> 1. Spontaneous break into uproarious applause and fits of elation to celebrate
>    the beautiful elegance of this seminal taxonomy that will surely solve all
>    the world's problems.
>
> 1. Drink the _Alleshouse Software Complexity Taxonomy_ Kool-Aid (mmmmmm, good
>    stuff) and embrace the burgeoning religion.

A more comprehensive exploration of each classification in the taxonomy is
coming posthaste. 

The taxonomy was designed for two specific purposes
- Provide a _holistic_ conception of software complexity
    * Holistic: "characterized by comprehension of the parts of something as
        intimately interconnected and explicable only by reference to the
        whole." Merriam-Webster Dictionary
    * Understanding each classification in the taxonomy provides synergistic
        insight into the concept as a whole
- Act as a forcing function to move adherents along the Dreyfus model continuum
    by providing salient mental models

The taxonomy maps cleanly to the Dreyfus Model
- Novices can apply _automated complexity_ mitigation techniques with little to
    no training but will struggle with the other two
- Advanced beginner thru competent practitioners can apply _local complexity_
    mitigation techniques but struggle with global complexity
- _Global complexity_  mitigation requires competent thru expert practitioners
 
![Taxonomy Dreyfus Overlay](./images/taxonomy_dreyfus_overlay.png)

The taxonomy classifications do **not** form a hierarchy
- A decrease in local complexity may lead to an increase in global complexity
- Often times, trade offs are necessary

Each successive classification in the taxonomy requires a greater time
commitment for mastery
- Automated Complexity - mastery in weeks
- Local Complexity - mastery in months
- Global Complexity - mastery in years

![Complexity Comprehension Levels](./images/complexity-comprehension.png)

> ### Key Concept:
>
> The ability to mitigate specific categorizations of complexity is proportional
> to your skill level. It is sometimes necessary to increase the complexity in
> one classification to reduce it in another.

> ### Quiz:
>
> Specify where each source of complexity falls in the Alleshouse Complexity
> Taxonomy
>
> 1. Excessive branching
>       ``` JavaScript
>       if(foo) {
>           if (bar) {
>              if (fizz && buzz) {
>                  console.log("Fizz Buzz");
>              } else if (fizz and !buzz) {
>                  console.log("Fizz");
>              } else if (!fizz and buzz) {
>                  console.log("Buzz");
>              } else {
>                  console.log("Not Fizz or Buzz");
>              }
>          }
>       }
>       ```
>
>    <details>
>        <summary>Answer</summary>
>
>    **Automated Complexity**: This is the type of complexity that a algorithm
>    can identify
>    </details>
>
> 1. Complicated constructors
>       ``` JavaScript
>       const dep1 = new SuperService(new KindaUsefulService(), 
>                                       new BarelyUsefulService());
>       const superUseful = new SuperUseful(dep1, new KindaUselessService());
>       ```
>    <details>
>        <summary>Answer</summary>
>
>    **Global Complexity**: Complicated constructors often lower local
>    complexity because they make testing easier. From a global perspective,
>    they make it difficult to consume.
>    </details>
>
> 1. Poorly named variables
>       ``` JavaScript
>       class MonkeyPunch {
>           // Seriously, what kind of name is this?
>           var somethingIntersting;
>
>           // I know they are arguments!?!? What is the purpose?
>           public doItNow(argument1, argument2) {
>               ...
>           }
>       }
>       ```
>
>    <details>
>        <summary>Answer</summary>
>
>    **Local Complexity**: Poorly named variables make it nearly impossible to
>    infer the original author's intention without thoroughly reading the code.
>
>    You get a half point if chose Global complexity because poor _method_ names
>    are an interface design concern.
>    </details>

[[Next ->|Automated Complexity]]

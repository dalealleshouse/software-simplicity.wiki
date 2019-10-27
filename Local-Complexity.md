Local complexity is the amount of cognitive difficulty that a human experiences
while attempting to comprehend an individual component (file, module, class,
etc...) of a software system.

This workshop provides only a cursory treatment of this topic because it is the
focus of most software books and tutorials. Additionally, local complexity is
the primary goal of the software craftsmanship movement. The two most prolific
sources of information are:
- _Clean Code_ by Robert Martin
- _Agile Software Development, Principals, Patterns, and Practices_ by Robert
    Martin

The focus of local complexity mitigation is (non-exhaustive):
- Readability
    * Meaningful names for variables, methods, classes, etc
    * Self describing code that doesn't require comments
    * Small focused functions with limited arguments
- Testability
    * Inversion of Control
- Consistency
    * DRY - Don't Repeat Yourself
- Structure/Form
    * SOLID
        - Single Responsibility Principle
        - Open Close Principle
        - Liskov Substitution Principle
        - Interface Segregation Principle
        - Dependency Inversion Principle

These are great concepts that everyone should know, understand, and apply.
There's only one problem: **Most people write significantly worse code after
ingesting these principles**.
- Application of these principles require judgement and understanding of context
    * Recall from the _Subjectivity_ section that this is not a completely
        subjective endeavor: "Controlling complexity requires a data aware,
        pragmatic approach with an empathises on ascetics."
- Recall the _Dreyfus Model_, proper application of this concept requires
    a "Competent+" skill level
- This is not the fault of the books, as mentioned in _Complexity is Evil
    Incarnate_, simplicity defines demonstration
    * Examples small enough to comprehend in a workshop aren't complex enough to
        demonstrate salient concepts
    * Demonstrating advanced techniques with simple examples encourages pupils
        to overcomplicate simple code
- Simplicity is more of a philosophical concept
- **The principles are not _checklists_**, they are guidelines and mitigation
    techniques

**WARNING**: a piece of my soul dies every time I encounter code that resembles
the examples set forth below; continuing is likely to result in depression, loss
of faith, heartburn, radioactive decay of the optic nerve, pancreatic dryness,
loss of spleen hair, impaired sense of smell, and general ennui.  
A few examples of **MISAPPLICATION**: 
- Meaningful Names - taking the principle to a ridiculous extreme
    ``` JavaScript
    // Orginal
    for(var i = 0; i < someArray.length; i++) {
      conole.write(someArray[i]);
    }
    ```

    ``` JavaScript
    // Inappropriately refactored to conform to meaningful name principle
    let currentPostionInTheLoop = 0;
    let numberOfItemsInArray = someArray.length;

    for (
      currentPostionInTheLoop;
      currentPostionInTheLoop < numberOfItemsInArray;
      currentPostionInTheLoop++
    ) {
      writeAnArrayItemToTheConsole(someArray, currentPostionInTheLoop);
    }
    ```
- DRY - failure to discern between _knowledge_ duplication and _code_
    duplication
    ``` JavaScript
    // Orginal
    class Epistemology  {
      constructor(id) { this.id = id; }
      getId() { return this.id; }
      ...
    }

    class Philosopher  {
      constructor(id) { this.id = id; }
      getId() { return this.id; }
      ...
    }
    ```

    ``` JavaScript
    // Inappropriately refactored to conform to DRY principle
    class PossessorOfId {
      constructor(id) { this.id = id; }
      getId() { return this.id; }
    }

    class Epistemology  extends PossessorOfId {
      constructor(id) { super(id); }
      ...
    }

    class Philosopher  extends PossessorOfId{
      constructor(id) { super(id); }
      ...
    }
    ```
- Single Responsibility Principle - refers to a "single reason to change" not a
    "single behavior"
    ``` JavaScript
    // Orginal
    class Kant {
      getNationality() {
        return 'German';
      }

      getBooks() {
        return [
          'Critique of Judgment',
          'Critique of Practical Reason',
          'Critique of Pure Reason',
          'Groundwork of the Metaphysic of Morals',
          'Metaphysical Foundations of Natural Science',
          'The Metaphysics of Morals',
          'Observations on the Feeling of the Beautiful and Sublime',
          'The Only Possible Argument in Support of a Demonstration of the Existence of God Opus Postumum',
          'Prolegomena to Any Future Metaphysics',
          'Religion within the Bounds of Bare Reason',
          'Thoughts on the True Estimation of Living Forces',
          'Universal Natural History and Theory of the Heavens',
        ];
      }
    }
    ```

    ``` JavaScript
    // Inappropriately refactored to conform to Single Responsibility Principle
    class NationalityService {
      getNationality() {
        return 'German';
      }
    }

    class BookService {
      getBooks() {
        return [
          'Critique of Judgment',
          'Critique of Practical Reason',
          'Critique of Pure Reason',
          'Groundwork of the Metaphysic of Morals',
          'Metaphysical Foundations of Natural Science',
          'The Metaphysics of Morals',
          'Observations on the Feeling of the Beautiful and Sublime',
          'The Only Possible Argument in Support of a Demonstration of the Existence of God Opus Postumum',
          'Prolegomena to Any Future Metaphysics',
          'Religion within the Bounds of Bare Reason',
          'Thoughts on the True Estimation of Living Forces',
          'Universal Natural History and Theory of the Heavens',
        ];
      }
    }

    class Kant {
      constructor(bookService, nationalityService) {
        this.bookService = bookService;
        this.nationalityService = nationalityService;
      }

      getNationality() {
        return this.nationalityService.getNationality();
      }

      getBooks() {
        return this.bookService.getBooks();
      }
    }
    ```
> ### Key Concept:
>
> Local complexity mitigation techniques are not checklist item to be applied
> like a recipe. Rather, they are guidelines and principles that requires
> understanding the context in which they are applied.

> ### Exercise:
>
> Communicate the concept of Global complexity via the ubiquitous language of
> beauty and expression known as interruptive dance.

[[Next ->|Global Complexity]]

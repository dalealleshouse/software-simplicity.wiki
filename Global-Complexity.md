Global complexity is a holistic measure of the complexity of a system as well as
the malleability of the architecture.
- Most difficult complexity categorization to understand as it requires _wisdom_
    * There is no doubt an exception to every concept presented here; don't let
        that distract from the general truth
- Local complexity requires an awareness of context; global complexity requires
    context mastery tempered with _wisdom_
    * It's the difference between knowing _how_ to implement a design pattern
        and _when you should_ implement a design pattern
- Includes coupling, cohesion, data design, frameworks, interface design, etc...
- Most significant factor in the "evolveablity" of a system
- Local complexity is no doubt unfavorable; however, system complexity is
    cataclysmic

The local/global dichotomy is a shift in thinking
- Mitigating _local_ complexity requires _tactical_ thinking
- Mitigating _global_ complexity requires _strategic_ thinking
- As a developer/architect, you must learn to switch between the two modes of
    thoughts on demand

## Global/Local Opposition
Before going any further, understand one thing: **this is NOT an indictment on
local complexity mitigation** (this is your first opportunity to apply wisdom)
- The intent it to illustrate the relationship between local and global
    complexity
- **Complexity mitigation techniques aren't checklist items**
- Temper techniques with _wisdom_ (there's that word again)

On some aspects, local and global simplicity are opposed

![Complexity Balance](./images/complexity_balance.png)

The antagonistic relationship between local and global complexity can be summed
up in one concept: _Deep Interfaces_.

## Deep Interfaces
![Deep Interface](./images/deep_interface.png)

The term _Deep Interface_ originates from the book _A Philosophy of Software
Design_ by John Ousterhout
- Typically results in fewer large files as opposed to many small files
- Deep interfaces hide _smart implementations_ behind _stupid interfaces_
- The consumer of a deep interface requires little to no understanding of
    implementation details
- A popular example of shallow interfaces
    ``` Java
    // Marshalling an object stored in a file
    FileInputStream fileStream = new FileInputStream(fileName);
    BufferedInputStream bufferedInput = new BufferedInputStream(fileStream);
    ObjectInputStream objectStream = new ObjectInputStream(bufferedStream);
    ```

> ### Discussion Question:
>
> Can you come up with other popular examples of deep and shallow interfaces

The concept is best illustrated via a simple formula
- ![V](https://latex.codecogs.com/gif.latex?V) = Component value  
    ![C sub i](https://latex.codecogs.com/gif.latex?C_{i}) = Interface
        complexity  
    ![C sub f](https://latex.codecogs.com/gif.latex?C_{f}) = Complexity hidden
    behind the interface   
    ![V = C sub i - C sub
        f](https://latex.codecogs.com/gif.latex?V=C_{f}-C_{i})

> ### Key Concept:
>
> The interface of a component should be much less complex than the
> functionality it's hiding.

## Information Hiding
Information hiding is the ability of an interface to shield consumers from
implementation details
- Deep interfaces hide a lot of information
- There is always going to be a few particularly ugly implementation details,
    the only option is to hide the ugliness behind an attractive interface
    * Oh beautiful deep interface, shall I compare thee to a summers day? Thou
        art more lovey and more temperate
- Hiding ugly code behind an interface that seldom requires attention will
    reduce global complexity

Again, a simple formula illustrates the concept concisely
- ![G](https://latex.codecogs.com/gif.latex?G) = Global complexity  
    ![c](https://latex.codecogs.com/gif.latex?c_{p}) = Component
    ![C_{c}](https://latex.codecogs.com/gif.latex?C_{c}) = Complexity of
    component  
    ![T_{c}](https://latex.codecogs.com/gif.latex?T_{c}) = Time per component  
    ![Complexity](https://latex.codecogs.com/gif.latex?G=&space;\sum_{c}&space;C_{c}T_{c})

The opposite of Information Hiding is _Abstraction Leakage_ which occurs when a
consumer is forced to understand implementation details
- A popular example is a React `ref`; the consumer is forced to understand
    the DOM which is what the abstraction is meant to hide
    ``` JavaScript
	class MyComponent extends React.Component {
	  constructor(props) {
		super(props);
		this.myRef = React.createRef();
	  }
	  render() {
		return <div ref={this.myRef} />;
	  }
	}
    ```
- The largest contributing factor to abstraction leakage is poor _Bounded
    Contexts_. A full treatment of bounded contexts are outside of the scope of
    this workshop. However, it's an **immensely important** concept. See the
    sources below for a full treatment of the concept.
    * _Building Evolutionary Architectures: Support Constant Change_ by Neal
        Ford, Rebecca Parsons, and Patrick Kua
    * _Domain-Driven Design: Tackling Complexity in the Heart of Software_ by
        Eric Evans

> ### Key Concept:
>
> A properly designed interface should hide all implementation details from the
> consumer. Abstraction leakage is likely due to poorly planned bounded contexts.

## Managing Dependencies
**NOTE**: This section is sparse due to time constraints, there is much more
that could be said

There are two types of dependencies:
1. Dependencies between modules in the system
1. External dependencies on frameworks and libraries

A critical component of global complexity is the number of dependencies;
concisely stated, fewer dependencies is always better.
- Every dependency has the potential of unpredictable side effects
    - Chaos theory applies to software systems and every dependency has
        _butterfly effects_
- "One of the goals of software design is to reduce the number of dependencies
    and make the necessary ones as obvious as possible" _A Philosophy of
    Software Design_ by John Ousterhout
- **Dependencies should should never be added unless the net effect is reduced
    global complexity**

> ### Key Concept:
>
> Avoid dependencies whenever possible

**Recommend Reading**
- _A Philosophy of Software Design_ by John Ousterhout
- _Building Evolutionary Architectures: Support Constant Change_ by Neal Ford,
    Rebecca Parsons, and Patrick Kua
- _Domain-Driven Design: Tackling Complexity in the Heart of Software_ by Eric
    Evans

> ### Discussion Question:
>
> How do you recognize complexity in a system?

[[Next ->|Complexity Heuristics]]

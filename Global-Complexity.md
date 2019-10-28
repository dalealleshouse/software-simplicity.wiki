Global complexity is the measure of understandability of the system as as whole
as well as the malleability of the architecture.
- Most difficult complexity categorization to understand
- Local complexity requires an awareness of context; global complexity requires
    context mastery tempered with wisdom.

Before going any further, understand one thing: **this is NOT an indictment on
local complexity mitigation**.
- The intent it to illustrate the relationship between local and global
    complexity
- Complexity mitigation techniques aren't checklist items
- Temper techniques with wisdom

On some aspects, local and global simplicity is opposed

![Complexity Balance](./images/complexity_balance.png)


Global complexity is the sum of the local complexity contributed by individual
system components weighted by the amount of time expended in each component.
More formally, Global Complexity is defined as:
- ![C](https://latex.codecogs.com/gif.latex?C) = Global complexity  
    ![c_{p}](https://latex.codecogs.com/gif.latex?c_{p}) = Complexity of part  
    ![t_{p}](https://latex.codecogs.com/gif.latex?t_{p}) = Time per part  
    ![Complexity](https://latex.codecogs.com/gif.latex?C=&space;\sum_{p}&space;c_{p}t_{p})

Locate problematic code and sequester it from the rest of the system


Most significant factor to evolveablity

Localized complexity is no doubt unfavorable. However, system complexity is
cataclysmic.

When measuring complexity, it is important to look holistically at coupling,
cohesion, SQL complexity, use of frameworks, and algorithmic complexity.

It is often possible to lower system complexity by raising localized complexity.
(more on this later)

At it's core, Global complexity is about managing dependencies, drawing smart
bounded contexts and shrewd interface design
- Reduce dependencies to a bare minimum and make the remaining ones obvious

_A Philosophy of Software Design_ by John Ousterhout
"Deep Interfaces"

Strategic vs tactical programming

Modules have much simpler interfaces than their implementations
Cost benefit ratio
Benefit = functionality
cost = interface

Any element must reduce complexity by more than would be present without it

Know when to apply design patters and when not too...

Heuristics



Classitis

``` Java
FileInputStream fileStream = new FileInputStream(fileName);
BufferedInputStream bufferedInput = new BufferedInputStream(fileStream);
ObjectInputStream objectStream = new ObjectInputStream(bufferedStream);
```



[[Next ->|Wrap it All Up]]

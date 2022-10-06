# Notes

Is software development really hard, or are software developers not that good at
it? Certainly there are parts of software that are hard, but software developers
seem to do everything in their power to make even the easy parts harder by
wasting an inordinate amount of time on reinvention and inefficient approaches.

Much of what has been espoused in software engineering in the last twenty
years—Agile development, unit testing, the debate about errors versus
exceptions, and the benefits of different programming languages—has been
presented without any experimental backing.

Sturgeon’s law, coined by the science fiction writer Theodore Sturgeon, which
posits that “90% of everything is crap.”

“Researchers solve problems that are solvable, not necessarily ones that are
real.”

If you’re like me, you dream of a day when software engineering is studied in a
thoughtful, methodical way, and the guidance given to programmers sits atop a
foundation of experimental results rather than the shifting sands of individual
experience.
*The Problem With Software: Why Smart Engineers Write Bad Code*, Adam Barr

Today we have faster hardware, more expressive programming languages, and better
debugging tools. But if you read the old books, it is clear that the fundamental
issues have not changed.

Internet theory, “If you want somebody to explain something to you, then give a
wrong explanation in public.”

 insight from Socrates: “The good craftsmen seemed to have the same fault as the
 poets: each of them, because of his success at his craft, thought himself very
 wise in other most important pursuits, and this error of theirs overshadows the
 wisdom they had.”

Software engineering is gravely hampered today by immature practices. Specific
problems include:
- The prevalence of fads more typical of a fashion industry than of an
    engineering discipline
- The lack of a sound, widely accepted theoretical basis 
- The huge number of methods and method variants, with differences little
    understood and artificially magnified 
- The lack of credible experimental evaluation and validation 
- The split between industry practice and academic research

[Software simplicity] demands the same skill, devotion, insight, and even
inspiration as the discovery of the simple physical laws which underlie the
complex phenomena of nature. It also requires a willingness to accept objectives
which are limited by physical, logical, and technological constraints, and to
accept a compromise when conflicting objectives cannot be met. — Tony Hoare

- A programming language is low level when its programs require attention to the
    irrelevant. — Alan Perlis


The latest and greatest introduces chaos
- Programmers are not to be measured by their ingenuity and their logic but
    by the completeness of their case analysis. — Alan Perlis


if the core value you deliver is technology, it is rarely a good idea to adopt
tools that your best developers don’t want to work with.

our industry right now is far too worried with following the lead of the big
tech giants to realize that sometimes their tools don’t add a lot of value to
our projects.

A lot of developers right now seem to be so obsessed with the technical wizardry
of it all that they can’t step back and ask themselves if any of this is really
needed.

Our answer to the growing complexity of doing business cannot be adding
complexity to the development process – no matter how elegant it may seem.

We must find ways to manage complexity by simplifying the development process.
Because even though managing complexity is our second most important
responsibility, we must always remember the most important responsibility of
software developers: delivering value through working software.
https://www.simplethread.com/software-complexity-killing-us/





# Subjectivity
The goal of this workshop is to push participants toward the expert end of the
Dreyfus Model spectrum.

    * Fisher's Fundamental Theorem - that the better adapted a system is to a
        particular environment, the less adaptable it is to new environments.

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

---
The Design of Design
Frederick P. Jr. Brooks

“Elegance” in a technical design demands that the basic structural concept of
the design be plainly evident and, if not logically straightforward, easily
explained.
---

"Computing machines have become so complex that we do not know how much trust we
can place on them." - Computational Thinking (MIT Book)

"“Elegance” in a technical design demands that the basic structural concept of
the design be plainly evident and, if not logically straightforward, easily
explained. - The Design of Design Frederick P. Jr. Brooks

# Subjectivity
- Add information about the debate about calling it a science from Computational
    Thinking MIT book
- Algorithmic Barriers Falling - Page 75
- Find Donald Knuth Turing Award Lecture outlining the difference between
    science and art

"Managing complexity is the most important technical topic in software
development. In my view, it's so important that Software's Primary Technical
Imperative has to be managing complexity." Steve McConnell, Code Complete

# Simple Made Easy by Rich Hickey
https://www.infoq.com/presentations/Simple-Made-Easy/

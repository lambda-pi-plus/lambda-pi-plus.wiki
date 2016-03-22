# LambdaPiPlus: Learn and Hack Dependent Types

LambdaPiPlus is a small, dependently typed programming language
intended for research purposes.

The language has a small set of features, and a relatively simple code-base, which makes it
ideal for students learning to use dependent types,
as well as for researchers looking for a language in which to test new features.

LambdaPiPlus is based off of [LambdaPi](http://www.andres-loeh.de/LambdaPi/) and the corresponding paper [ A Tutorial Implementation of a Dependently Typed Lambda Calculus](https://www.andres-loeh.de/LambdaPi/LambdaPi.pdf) by Löh, McBride and Swierstra. It has been extended with metavariables, existential types, and higher-order unification.

In particular, the implemented unification algorithm is based off of [A tutorial implementation of dynamic pattern unification](http://adam.gundry.co.uk/pub/pattern-unify/) by Gundry and McBride.

## Goals
- [x] Small set of core language features, simple syntax
- [x] Easy to modify code-base
- [ ] Well documented code base
- [ ] High-quality error messages. (This is the subject of ongoing research, which you can support by [trying the language](http://lambda-pi-plus.github.io) The current error messages are quite low quality).

## Non-goals

* Real-world or large-scale programming
* Succinct syntax
* Speed of compilation or execution
* Consistency (`*`, the type of types, is a member of itself). 
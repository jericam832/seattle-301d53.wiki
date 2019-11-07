# Functional Programming
It is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing state and mutable data — Wikipedia (Links to an external site.)

## Pure Functions
* It returns the same result if given the same arguments (it is also referred to as deterministic)
* It does not cause any observable side effects
## Immutability
When data is immutable, its state cannot change after it’s created. If you want to change an immutable object, you can’t. Instead, you create a new object with the new value.

## Referential Transparency
**pure functions + immutable data = referential transparency**

## Functions as first-class entities
Functions as first-class entities can:

* refer to it from constants and variables
* pass it as a parameter to other functions
* return it as a result from other functions
## Higher-Order Functions
* takes one or more functions as arguments, or
* returns a function as its result
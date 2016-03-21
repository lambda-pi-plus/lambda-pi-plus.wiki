
For an example of a syntactically valid file, see the [prelude](prelude)

## Statements

A source file consists of a number of statements, separated by newlines

A statement is either of the form `let varname = ...` or `assume x :: ...`.

## Functions

All functions are defined using lambda syntax:

```haskell
(\ x y -> x)
```
Multiple arguments are handled through currying. The above function is identical to this one:

```haskell
(\ x -> (\ y -> x) )
```
Unused arguments can be replaced with an underscore `_`.

```haskell
(\ x _ -> x)
```

## Function calls/application

A function is applied to arguments simply by placing them beside each other.

```haskell
(f x y)
```

Again, currying is used, so the above code is equivalent to:

```haskell
((f x) y)
```

## Pairs

A pair consists of two elements in parentheses, separated by a comma:

```
(x , y)
```

## Types

Top level expressions can be annotated with their types. Top-level pairs and functions *must* be
annotated with their types.

The `::` operator denotes "is-type-of"

```haskell
let f = (\ x y -> plus x (plus y y)
```

### The type of types

The type of all types is `*`. Any time we write `x :: type`, then `type :: *`.
We lose consistency by allowing that `* :: *`.

### Function types

Basic functions are written using an infix arrow:

```haskell
let x = (\x -> plus x 2) (Nat -> Nat)
```

Dependent functions bind the value of an argument to be used further on in the type,
using the `forall` keyword.

```haskell
let id = (\a x -> x) :: forall (a :: *)
```

## Data Types

### Natural Numbers

Numeric literals can be specified normally.
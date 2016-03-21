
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

Since functions are all anonymous, recursion is prohibited.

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
let id = (\a x -> x) :: forall (a :: *) . a -> a
```

In general, a function `\x -> body` has type `forall (x :: S) . T`, where `x` may occur in `T`, 
if `body` has type `T` whenever `x` has type `S`.

`S -> T` is equivalent to `forall (_ :: S) . T`.

### Existential types

A dependent-pair type is denoted with the `exists` keyword:

```haskell
let id = (\a x -> x) :: forall (a :: *) . a -> a
```

A pair `(a,b)` has type `exists (x :: S) . T ` if `x` has type `S`, 
and if `b` has type `T'`, 
where `T'` is `T` with all occurrences of `x` replaced with `a`.

The prelude library defines a function `Prod`, where `Prod S T`
is equivalent to `exists (_ :: S) . T`.

## Data Types

### Natural Numbers

All natural numbers have the type `Nat`.

Numeric literals can be specified normally:

```haskell
let x = 3 :: Nat
```

The language also has built-in constructors `Zero :: Nat` and `Succ :: Nat -> Nat`.
Many more functions, such as `plus`, are defined as the prelude.

#### Natural Number Elimination

Since there is no recursion, there are custom *eliminator* functions which allow us to
fold over data types.

`natElim` takes lets us take a number-indexed return type, a zero-case, and a function
which builds up a result for `Succ n` from the result for `n`.

```haskell
natElim :: 
  forall (m :: Nat -> *) . 
  m 0 ->
  (forall (l :: Nat) . (m l) -> m (Succ l) ) ->
  forall (n :: Nat) . m n 
```
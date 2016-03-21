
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

## Natural Numbers

Numeric literals can be specified normally.
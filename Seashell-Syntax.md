# Documentation

This page describes the behavior and syntax of Seashell.

##### Table of Contents
- [Types](#types)
- [Assignment](#assignment)  
- [Functions](#functions)
- [Arrays](#arrays)
- [Loops](#loops)
<a name="headers"/>

## Types

### Available Types
- float
- int
- bool

### Type Aliases
Create a type alias like so:
```
type number = int;
```
Then `number` can be used in place of `int` anywhere in your program.

## Assignment

Assign an expression to a variable (no type declaration required):
```
let x = 2;
```

Reassign an expression to an already bound variable:
```
x := 5;
```

## Functions
Define a function with the following syntax:
```
func my_func(array_arg: int[10] bank(5), int_arg: int) {
  ...
}
```
Functions in Seashell represent hardware functions. These must be called from host code written in C.

### Argument Annotations
Arguments require type annotations. For arrays, you must supply the size. Supplying the banking factor as in the example above is optional: the default banking factor (if none is supplied) is 1.

### Return Statements
There are no return statements in Seashell.

## Arrays

### Declaration
Currently arrays cannot be explicitly declared: they are passed in as function arguments from the host code. The type annotations in the function will impose the appropriate type constraints on the body of the function.

### Access

There are **two** ways to access arrays in Seashell: _implicitly_ and _explicitly_.

#### Explicit Access

To access an array explicitly, you must supply the bank of the memory as well as an index into this bank. In the following example, array `a` is of size 9, and has a banking factor of 3.
```
for (let i = 0..9) {
  let x = a[0][i];
  let y = a[1][i];
  let z = a[2][i];
}
```

In general, the bank accessor must be **static**. This means it should be a static int, usually. Another way to specify a bank accessor is with a loop variable in a **completely unrolled loop**. In the following example, `i` is an index type with completely static information, no dynamic; therefore it's a legal program.

```
for (let i  = 0..9) unroll 10 {

  let x = a[i][0];

}
```

You'll be able to use a dynamic value when the **mux** feature is implemented.

#### Implicit Access

To implicitly access an array, you must use an unrolled loop (see [loops](#loops)). In the following example, array `a` is of size 10, and has a banking factor of 5. With this loop, we are able to index into every bank at once. In the first iteration we'll access the first element in each bank, and in the second and final iteration we'll access the second.

```
for (let i = 0..10) unroll 5 {
  access(a[i]);
}
```

#### Constraints on Array Accesses

For explicit access, you can only index into a particular bank **once**. This means that in the body of a for loop, the expression `a[0][1]` cannot appear more than once. It's overly restrictive, as it would be safe to access it multiple times for reads - but to accomplish this, you'll need to make use of a local variable to store the array access read.

For implicit access, say we have a loop that's unrolled 5 times: an implicit access like in the implicit access example would index into every single bank of the array at once, so no more array accesses would be permitted.

## Loops

Loops have this syntax:
```
for (let i = 0..9) {
  ...
}
```
You can also specify an unrolling factor like this:
```
for (let i = 0..9) unroll 3 {
  ...
}
```

The `unroll` keyword will influence the type of `i`; indeed, it will become a special index type with a static component and a dynamic component - it'll represent multiple values simultaneously. See the [access](#access) section for information on its usage.
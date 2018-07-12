# Documentation

This page describes the behavior and syntax of Seashell.

##### Table of Contents  
- [Functions](#functions)
- [Arrays](#arrays)  
<a name="headers"/>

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

#### Implicit Access

### Updates

Updates use the following syntax:
```
a[0][i] := 2;
```
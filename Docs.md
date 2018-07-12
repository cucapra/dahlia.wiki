# Documentation

This page describes the behavior of Seashell.

##### Table of Contents  
[Functions](#functions)
[Arrays](#arrays)  
<a name="headers"/>

## Functions
Define a function with the following syntax:
```
func my_func(array_arg: int[10] bank(5), int_arg: int) {
  ...
}
```
### Argument Annotations
Arguments require type annotations. For arrays, you must supply the size. Supplying the banking factor as in the example above is optional: the default banking factor (if none is supplied) is 1.

### Return Statements
There are no return statements in Seashell.

## Arrays
Currently arrays cannot be explicitly declared: they are passed in as function arguments from the host code. The type annotations in the function will impose the appropriate type constraints on the body of the function.
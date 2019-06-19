# A New Learner's Guide to Fuse
---
## The Blind Leading the Blind

This page is written as an aid for the docs with additional information valuable to someone first learning the language.  It is written by a new learner of the language to help clarify the documentation for someone just starting.  

# Overview
"Fuse is a programming language for designing hardware accelerators. It provides abstractions that guarantee hardware realizability after type checking."

This guarantee implies that the language is friendlier with hardware.  This means that the language works more with the hardware instead of acting as an emulation of C, and it should be synthesizable in hardware.

While you are coding, this goal means that a program does not execute line by line.  To separate parts of the program is to use the `---` tool discussed later.  Another practical implication of this execution is that you cannot reference the element at the same time, such as arrays.  You can use banking (also discussed later) or `---` to solve this problem.

# Language Constructs
### Constants
The currently available types: 
* **sized integers** are similar to standard integers where "x" is the number of bits, can be in decimal, octal, and hexadecimal.  They are sized, which means that you can either define the size or let the computer infer the correct size.
* **booleans** are either true or false, not 1 or 0 and declared as a bool, such as `decl a: bool`
* **floats** are standard floating point numbers, but doubles are not yet enabled

You can cast between floats and integers.  `(y as float) + x` is how to add an integer `y` and a float `x`.  `(x as bit<32>)` also works, but it will raise a warning about losing precision.

Basic math functions (addition, subtraction, division, and multiplication) are available in fuse, but more complicated functions (exponentiation, trigonometry, square root, etc.) are unsupported, at present.

### Arrays 
Array operation is fairly standard, and you can initialize them like you would many languages `let arr : float[3] = {0.0, 4.0, 2.0};`.  The arrays are all elements of one type (records are allowed), and multiple dimensional arrays are supported. You would refer to an element using a standard `let two = arr[2];` 

Be careful with multidimensional arrays.  Individual elements cannot be initialized in the let declaration, so you need to use loops.  (This `let x: bit<32>[10][10] = {1, 2, 3}` code will fail to compile.)  You can only reference a single element, not an entire sub-array.   

Fuse supports banking, which allows the computer to access different parts of the array simultaneously.  The best place in the documentation to find an explanation is [here](https://capra.cs.cornell.edu/seashell/docs/seashellintro.html). 

### Records
The cheatsheet gives good examples of defining records, but it is important to note that the last line is not terminated with a semicolon.

You can access a literal inside a record through `point.x;` (from a point defined on the cheatsheet) however, you cannot overwrite a literal of a record, so you may have to declare a new record. 

### Conditionals
If statements accept any boolean value or a boolean expression, such as `x = 5`, `2 > 1`, or `false`.

### Loops
For-loops must have numbers, not variables, as the upper and lower bounds of a function, but while loops are serviceable when using variables as the bounds.

### Sequential composition
The code is executed approximately simultaneously, so line by line order (sequential composition) is not followed.  To force sequential composition, use `---`.  Unlike most other items, it does not require a semicolon terminating the line.  The lack of sequential composition can become an issue whenever trying to interpret access an element repeatedly, such as accessing elements in an array. 

### Let bindings
All three methods of let binding work well for basic types.

`let <iden>: <type> = <expr>` is how to let bind for literals in a record, such as `let p: point = {x = 0; y = 1};`

`let <iden>: <type>;` is also viable for declaring an unitialized record, such as `let p: point;` 

### Declarations 
These are the equivalent of the values passed into a program.  

### Functions
Be careful to place them correctly in the program and remember that they can only modify buffers.  This means that you cannot use them in conditional statements because it expects a boolean value.

# Using Fuse
Much of fuse has changed over its lifetime, ranging from the syntax to the name, so remember that elements could be out of date.  Fuse, the language formerly known as seashell, will continue to change in the future (note to anyone reading this, ask Adrian about his idea to name the language lols), so be careful what information and resources you use.  For example, ignore [this](https://capra.cs.cornell.edu/seashell/) online compiler because, at the time of this writing, it is very outdated.








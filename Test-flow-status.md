This page is a sequence of language and compiler goals on the way to a milestone where we can compile and run a simple convolution benchmark.
In fact, our goal is somewhat loftier than just compiling a single function: we want to be able to explore a reasonable *design space* for each program by twiddling certain parameters to get a high-performance hardware design.
It's divided into three stages: smaller benchmarks first and then the full convolution example.
(The latter two are empty at the moment; we'll fill those out when we get to them.)

The primary language features we're focusing on here are memory banking and unrolling.

## Stage 1: Vector/Scalar Add and Vector/Vector Add

The first goal in this stage is to run the [vsadd](https://github.com/cucapra/seashell/blob/master/examples/vsadd) example, which has both banking and unrolling.
It should then be straightforward to run the similar [vvadd](https://github.com/cucapra/seashell/blob/master/examples/vvadd).
As an intermediate goal, we'll run a [version of vsadd without unrolling](https://github.com/cucapra/seashell/blob/master/examples/vsadd_nrl).

- [x] Generate valid C output.

  We can generate [reasonable C code](https://github.com/cucapra/seashell/blob/master/examples/vsadd.md#intermediate-hls-input) from the *non-unrolled* code that seems to produce the right output. :tada:

- [ ] Functions.

  To run the C code through the SDSoC compiler, we need to link together C code written for the host (i.e., the CPU) and HLS-ified C code for the FPGA kernel.
  The current plan is to provide manually-written host code in a separate file.
  The Seashell compiler needs to generate code inside of proper functions (with arguments and names that aren't `main`) that this hand-written code can invoke.

  Here's what we'll need to do:

  - [ ] Change the Seashell syntax to allow code written inside C-like function definitions.
  - [ ] These function should have parameters and return types.
  - [ ] Add function call expressions so functions can call each other. (But probably not themselves---there's no need to handle recursion at the moment.)

- [ ] Type variables.

  Numeric data types can have a surprisingly large impact on hardware efficiency: a design that operates on 16-bit numbers might be up to twice as big as one that operates on 32-bit numbers, for example.
  So it's important to have an easy way to switch a program between different numerical representations.
  (The idea is that the programmer might try a few different number types, running the program on test inputs each time to see if the precision is good enough, and then select the smallest size that yields good overall output accuracy.)

_6. Limited flexibility to select between selected data types?_

_7. Flexibility to specify data type/ or opt for a default?_

In order to run complete vsadd, unrolling is needed. Needful for that would be,

_2. Support unroll with factor_

_3. Set range in for loop (Should it be size of array (n) or (n-1)?)_

_4. Fold array accesses within the loop to a single index_

In order to make sure data is not streamed,

_6. Explicitly specify no streaming for vsadd like loop structure_

## Stage 2: Matrix/Matrix Multiplication

## Stage 3: Convolution

This page is a sequence of language and compiler goals on the way to a milestone where we can compile and run a simple convolution benchmark.
It's divided into three stages: smaller benchmarks first and then the full convolution example.
(The latter two are empty at the moment; we'll fill those out when we get to them.)

The primary language features we're focusing on here are memory banking and unrolling.

## Stage 1: Vector/Scalar Add and Vector/Vector Add

The first goal in this stage is to run the [vsadd](https://github.com/cucapra/seashell/blob/master/examples/vsadd) example, which has both banking and unrolling.
It should then be straightforward to run the similar [vvadd](https://github.com/cucapra/seashell/blob/master/examples/vvadd).
As an intermediate goal, we'll run a [version of vsadd without unrolling](https://github.com/cucapra/seashell/blob/master/examples/vsadd_nrl).

_1. Check if C output is valid_  
Verified. [Intermediate HLS flow](https://github.com/cucapra/seashell/blob/master/examples/vsadd.md#intermediate-hls-input)

***

_5. Include function name, argument, void/return type through seashell_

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

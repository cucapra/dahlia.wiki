### Memory banking and unrolling with no streaming

## 1. vector-scalar add and vector vector add

The goal is to run [vsadd](https://github.com/cucapra/seashell/blob/master/examples/vsadd) which has banking and unrolling.

Intermediate goal is [vsadd with no unroll](https://github.com/cucapra/seashell/blob/master/examples/vsadd_nrl).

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

## 2. Matrix matrix multiplication

## 3. Convolution
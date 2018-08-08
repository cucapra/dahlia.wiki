# Seashell Roadmap

This document details some plans for where Seashell is headed.

Plans have priorities:
 - 1️⃣: High Priority
 - 2️⃣: Medium Priority
 - 3️⃣: Low Priority (long-term goal)

Plans also have different types:
 - 🚧: Design/Organization
 - 💻: Implementation

Plans may also have a list of dependencies, which are other plans we must first see through.

## Multidimensional Array Access
We need to ensure that we have sound typing rules for multidimensional array accesses with multiple index types.
### Tasks:
 - [ ] 1️⃣ 🚧 Write down type rules and justifications in our notes.
 - [ ] 1️⃣ 💻 Implement type rules.
 - [ ] 1️⃣ 💻 Write a working `mmadd`.
 - [ ] 3️⃣ 🚧 Design rules for **multibanking**, where we can bank finely across each dimension of a logical Seashell array. 

## Read-Write Problem
We would like a mechanism to enforce the property that we can either read many times from a memory **or** write to it once.

### Tasks:
 - [ ] 1️⃣ 🚧 Design type rules and document in our notes.
 - [ ] 1️⃣ 💻 Implement explicit read/write capability language construct.
 - [ ] 2️⃣ 🚧 Design desugaring rules from normal Seashell read/writes to our explicit read/write capability types.

## Multiplexing
We would like to create a mechanism for programmers to explicitly specify muxing in their Seashell programs.
### Tasks:
 - [ ] 2️⃣ 🚧 Design mux language construct, and detail in our notes.
 - [ ] 2️⃣ 💻 Create example Seashell programs that require multiplexers, i.e. linear or binary search.
 - [ ] 2️⃣ 💻 Implement mux language construct.

## Convolution
We would like to implement enough features to make a convolution expressible as a Seashell program.

### Dependencies:
 - [ ] 1️⃣ 💻 Finish [multidimensional array access](#multidimensional-array-access) with index types.
 - [ ] 1️⃣ 💻 Implement [read/write capability](#read-write-problem) constructs, either with or without the desugaring.
 - [ ] 1️⃣ 💻 Write a working `mmult`.

### Tasks:
 - [ ] 1️⃣ 💻 Write a working `convolution`.

## Future Features
These items will likely be expanded into their own sections in the future.
 - [ ] 3️⃣ 🚧 Compute-reduce.
 - [ ] 3️⃣ 🚧 Polymorphism and inference.
 - [ ] 2️⃣ 🚧 Clarify operations on index types.
 - [ ] 2️⃣ 🚧 Create Seashell tutorial in our notes with examples of legal and illegal programs.
 - [ ] 3️⃣ 💻 Write a language service for Seashell.

## Miscellaneous 
These items don't fit into any particular section.
 - [ ] 1️⃣ 💻 Unify integers, static integers, and index types in the implementation. **Note**: this will affect the fully-unrolled index type rule implementation we have.
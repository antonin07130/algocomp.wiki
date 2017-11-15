# Report Algorithms and Complexity mini-project



## Goal of the project

Use the Turing machine simulator to create a machine capable of writing an ordered repetition of letters.

The goal is to write the `R(r)J(j)B(b)` with `R(l) = RRR..R (r times)`, `J=JJJ..J (j times)` and `B=BBB..B(b times)`. we want `r+j+b = k` and `r<= j <= r+1` and `r <= b = r+1`.


## [Analysis](https://github.com/antonin07130/algocomp/wiki/Problem-analysis)

This section is about how I analysed the given problem, and tried to find some solutions.

## Implementations

We will describe here the implementation of the solution we came up with in the analysis part.


To start we have the following data on the tape :

```
 ####XXXXXXX(k times)XXXXX######
    ^
    head
```

### [Fill the word with repetitions of RJB patterns](https://github.com/antonin07130/algocomp/wiki/Initialize-the-band)

This section explains in details the algorithm to fill the initial word with repetitions of `RJB` pattern.

### [1st sort : Push B to the right](https://github.com/antonin07130/algocomp/wiki/First-Sort-(push-Bs))

This section explains in details the algorithm to sort `B`s and keep them on the "right" of the word.
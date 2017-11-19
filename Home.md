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

### O(n^2) implementation

#### 1st step : [Fill the word with repetitions of RJB patterns](https://github.com/antonin07130/algocomp/wiki/Initialize-the-band)

This section explains in details the algorithm to fill the initial word with repetitions of `RJB` pattern.

#### 2nd step : [1st sort : Push B to the right](https://github.com/antonin07130/algocomp/wiki/First-Sort-(push-Bs))

This section explains in details the algorithm to sort `B`s and keep them on the "right" of the word.

#### 3rd step : [2nd sort : Push R to the left](https://github.com/antonin07130/algocomp/wiki/First-Sort-(push-Bs))

TODO (same thing as 2nd step).


### O(nlog(n)) implementation

I did not study the moving counter solutions we talked about in work sessions, which are overcomplicated for a 1 band Turing machine.


In a very restrictive set of instances, I found a way to solve this problem with a n*log(n) complexity. This only works on instances where `k=3^l` with  `1 < l < +infinity`.


#### 1st step, [Separate the initial word in 3](https://github.com/antonin07130/algocomp/wiki/Separe-the-initial-word-in-3).

In this step, we use `M` markers to separate our input in 3 equal parts.

#### 2nd step, [Fill the flag with RJB](https://github.com/antonin07130/algocomp/wiki/Fill-the-flag-with-RJB) :

In this step, using the markers from the previous step, we fill the flag with `R`s `J`s `B`s, giving it it's final form.

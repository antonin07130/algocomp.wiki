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

### o(n^2) implementation

#### 1st step : [Fill the word with repetitions of RJB patterns](https://github.com/antonin07130/algocomp/wiki/Initialize-the-band)

This section explains in details the algorithm to fill the initial word with repetitions of `RJB` pattern.

#### 2nd step : [1st sort : Push B to the right](https://github.com/antonin07130/algocomp/wiki/First-Sort-(push-Bs))

This section explains in details the algorithm to sort `B`s and keep them on the "right" of the word.

#### 3rd step : [2nd sort : Push R to the left](https://github.com/antonin07130/algocomp/wiki/First-Sort-(push-Bs))

TODO (same thing as 2nd step).


### o(nlog(n)) implementation

I did not study the moving counter solutions we talked about in work sessions, which are overcomplicated for a 1 band Turing machine.


In a very restrictive set of instances, I found a way to solve this problem with a n*log(n) complexity. This only works on instances where `k=3*3*l` with  `1 <= l < +infinity` so `r =3l` `j=3l` and  `b=3l`.


#### 1st step, separe the initial word in 3 :


The idea would be to mark the first character every 3 character. Then redo the same operation on the marked characters to select only one character every 3 marked characters and so on.


* initial band (note that there are 9 characters (3*3*3))
```
 ####XXXXXXXXXXXXXXXXXXXXXXXXXXX######
    ^
    head
```

* 1st pass : mark (with `M`) every 3 character. Replace any unknown character (but `#`) by `X`
```
 ####MXXMXXMXXMXXMXXMXXMXXMXXMXX######
                                ^
                                head
```

* In between passes : check if only 3 `M`s in the word, if so, we have found our 3 thirds, otherwise we go for another pass :

* 2nd pass : mark (with M) every 3 marked character and replace unmarked (during this pass) by X.
```
 ####MXXXXXXXXMXXXXXXXXMXXXXXXXX######
    ^
    head
```

* In between passes : check if only 3 `M`s in the word, if so, we have found our 3 thirds. In this example, we have only 3 `M`s in our resulting word : we can go to the second part of the algorithm : fill with Flag letters.


Notes :

 * At first, I though of a simpler algorithm without in between pass checks, the would stop when only one M remains in the final word. But depending on the initial word length, we would end up in trivial and wrong solutions, selecting the first character of the word instead of the first of the last third.


#### 2nd step, fill the flag with RJB :

This step is very simple : between the first `M` and the second `M`, we fill with `R`s, then between the second `M` and the third, with `J`s, and the rest of the band with `B`s.


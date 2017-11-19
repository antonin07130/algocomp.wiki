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

In a very restrictive set of instances, there is a way to solve this problem wit a n*log(n) complexity. I did not select the moving counter solutions which are overcomplicated for a 1 band Turing machine.

The idea would be to mark a box every 3 box. Then redo the same operation on the marked box to select only one marked box every 3 marked boxes and so on.

```
 ####XXXXXXXXXXXXXXXXXXXXXXXXXXX######
    ^
    head
```

1st pass : mark (with `m`) every 3 character and back to first m. Replace any unknown character (but `#`) by `X`
```
 ####XXmXXmXXmXXmXXmXXmXXmXXmXXm######
       ^
       head
```

2nd pass : mark (with M) every 3 marked character and replace unmarked by X and back to first M
```
 ####XXXXXXXXMXXXXXXXXMXXXXXXXXM######
             ^
             head
```

3rd pass : same as 1st pass with one exit condition : only 3 M detected on the band : select the first M when going back.
```
 ####XXXXXXXXMXXXXXXXXXXXXXXXXXX######
             ^
             head
```
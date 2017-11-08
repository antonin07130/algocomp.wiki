# Report Algorithms and Complexity mini-project



## Goal of the project

Use the Turing machine simulator to create a machine capable of writing an ordered repetition of letters.

The goal is to write the `R(r)J(j)B(b)` with `R(l) = RRR..R (r times)`, `J=JJJ..J (j times)` and `B=BBB..B(b times)`. we want `r+j+b = k` and `r<= j <= r+1` and `r <= b = r+1`.


## Implementations

### Analysis

Separating a world in 2 equal parts is something we have seen while exercising. We go back and forth, filling different symbols on the right and on the left. It has a o(n^2) complexity because for each symbol go one way and return (actually we can prove tat it is less complex because going back and forth is shorter and shorter).
By extension, we could separate words in 4 or any other power of 2 : we separate the first word in 2 and separate each half in 2 etc etc...

But (and there is a big BUT, [...](https://youtu.be/reTx5sqvVJ4?t=28) which I don't like may I write) here, we want to separate in 3 parts. One idea that pops up in minds quite quickly is to sort symbols.
The final word is a sorted list of symbols, if we replace R by 1, J by 2 and B by 3, it is 111(r times)222(j times)333(b times).
One way to start with an even distribution of symbols is to start by filling the line with RJB patterns and sort them out afterwards.

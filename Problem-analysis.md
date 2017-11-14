# Analysis of the problem

This part is about making sense of the problem, and try to refer to known techniques to implement a solution.

## Fisrt Idea

Separating a world in 2 equal parts is something we have seen while exercising. We go back and forth, filling different symbols on the right and on the left. It has a o(n^2) complexity because for each symbol go one way and return (actually we can prove that it is less complex because going back and forth is shorter and shorter).
By extension, we could separate words in 4 or any other power of 2 : we separate the first word in 2 and separate each half in 2 etc etc...

But (and there is a big [BUT, ... w](https://youtu.be/reTx5sqvVJ4?t=28)hich I don't like may I write) here, we want to separate in 3 parts.

## Second thoughts

One other idea that pops up in minds quite quickly is to sort symbols.

The final word is a sorted list of symbols, if we replace R by 1, J by 2 and B by 3, it is 111(r times)222(j times)333(b times).

One way to get that would be to start with a list of Rs,Js and Bs unordered and order them, R go first, J next and finally B.

So we separated the problem into 2 smaller problems :
 1. write R,J,B to the band (with as many R as J as B)
 2. order R, J, B.

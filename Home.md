# Report Algorithms and Complexity mini-project



## Goal of the project

Use the Turing machine simulator to create a machine capable of writing an ordered repetition of letters.

The goal is to write the `R(r)J(j)B(b)` with `R(l) = RRR..R (r times)`, `J=JJJ..J (j times)` and `B=BBB..B(b times)`. we want `r+j+b = k` and `r<= j <= r+1` and `r <= b = r+1`.


## Implementations

### Analysis

#### Fisrt Idea

Separating a world in 2 equal parts is something we have seen while exercising. We go back and forth, filling different symbols on the right and on the left. It has a o(n^2) complexity because for each symbol go one way and return (actually we can prove that it is less complex because going back and forth is shorter and shorter).
By extension, we could separate words in 4 or any other power of 2 : we separate the first word in 2 and separate each half in 2 etc etc...

But (and there is a big [BUT, ... w](https://youtu.be/reTx5sqvVJ4?t=28)hich I don't like may I write) here, we want to separate in 3 parts.

#### Second thoughts

One other idea that pops up in minds quite quickly is to sort symbols.

The final word is a sorted list of symbols, if we replace R by 1, J by 2 and B by 3, it is 111(r times)222(j times)333(b times).

One way to get that would be to start with a list of Rs,Js and Bs unordered and order them, R go first, J next and finally B.

So we separated the problem into 2 smaller problems :
 1. write R,J,B to the band (with as many R as J as B)
 2. order R, J, B.

### Implementations

To start we have the following data on the tape :

```
 ####XXXXXXX(k times)XXXXX######
    ^
    head
```

#### Fill the word with repetitions of RJB patterns.
we can start by filling the line with RJB patterns. As we start by writing Rs they are more likely to be more numerous than Js which are more likely to be more numerous than Bs (because we "cut" the last word earlier) :
  
 * if `k%3 = 0`, then the last motif was completely written, we have as many R as J as B :  `r = j = b = k/3`
 * if `k%3 = 1`, then the last motif was just started : we have one additional R :  `r >= j` and  `j = b`
 * if `k%3 = 2`, then the last motif was just started : we have one additional R :  `r = j`  and  `j >= b`

The implementation is quite simple, when we see an X, we alternatively replace it by R, J or B, the state of the machine cycles between (I have just put an R, I have just put a J, I have just put a B).

![initialize Turing machine](https://raw.githubusercontent.com/antonin07130/algocomp/master/wiki/initialize.png)

##### Complexity

We go through the word once, visiting each symbol exactly once, it has a complexity `o(k)`.

##### Illustration

sample input :
```
 ####XXXXXXXXXX######
    ^
    head
```

sample output :
```
 ####RJBRJBRJBR######
               ^
               head
```

#### 1st sort : Push B to the right

 
 * Main loop : we start from the right of the initialised band, and every-time we see a symbol which is not `B`, we look for the first `B` further on the left, and we switch. then we move to the next symbol on the left.

 * End condition : We are done sorting `B`s when there is no `B` further on the left after having read something that is not a `B` on the right.

![sort Bs Turing machine](https://raw.githubusercontent.com/antonin07130/algocomp/master/wiki/sort_b.png)

The top branch is taken when we detect an switch a 'J'. Note that we use a `j` (small caps) as a marker to find the return position for the switch and where to place the `B` we took from the left of the band. This has a side effect : the last symbol is not switched as there is no `B` to switch with (see end condition).

Similarly, the bottom branch is taken wen we detect an 'R'.

##### Complexity

We go through 1/3rd of the word once, and should stop after that (we are sorting the B which is the rightmost part of the word and our stop condition makes sure that we do not loop when there are no Bs remaining to sort in the word).
 * For the first `J` or `R`, we go `2` steps away on the left, and back,
 * For the second `J` or `R`, we go `2 + 2` steps away on the left, and back,
 * For the third `J` or `R`, we go `2 + 2 + 2` steps away on the left, and back,
 * For the fourth `J` or `R`, we go `2 + 2 + 2 + 2` steps away on the left, and back,
  
...
  
 * For the `i`th `J` or `R`, we go `2 * I` steps away on the left, and back,
  
...
  
`k/3` times

  

If we put `U(0) = 2`, `U(1) = 2 + 2` ... `U(k) = 2*(k-1)`, we have approximatively `2 * [ U(0) + U(1) + ... U(k/3-1) ]` operations.

We recognise the sum of an arithmetic series of reason 2, which is unfortunately quadratic : our complexity is in `o(k^2)`

##### Illustration

sample input
```
 ####RJBRJBRJBR######
               ^
               head
```

sample output (note the small j)
```
 ####RJjRJRRBBB######
    ^
    head
```



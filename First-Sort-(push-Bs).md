
#### 1st sort : Push B to the right

 
 * Main loop : we start from the right of the initialised band, and every-time we see a symbol which is not `B`, we look for the first `B` further on the left, and we switch. then we move to the next symbol on the left.

 * End condition : We are done sorting `B`s when there is no `B` further on the left after having read something that is not a `B` on the right.

![sort Bs Turing machine](https://raw.githubusercontent.com/antonin07130/algocomp/master/wiki/sort_b.png)

The top branch is taken when we detect an switch a 'J'. Note that we use a `j` (small caps) as a marker to find the return position for the switch and where to place the `B` we took from the left of the band. This has a side effect : the last symbol is not switched as there is no `B` to switch with (see end condition).

Similarly, the bottom branch is taken wen we detect an 'R'.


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


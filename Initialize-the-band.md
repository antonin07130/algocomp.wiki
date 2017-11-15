# Description

We want to fill the initial word with repetitions of RJB patterns.

As we start by writing Rs they are more likely to be more numerous than Js which are more likely to be more numerous than Bs (because we "cut" the last word earlier) :
  
 * if `k%3 = 0`, then the last motif was completely written, we have as many R as J as B :  `r = j = b = k/3`
 * if `k%3 = 1`, then the last motif was just started : we have one additional R :  `r >= j` and  `j = b`
 * if `k%3 = 2`, then the last motif was just started : we have one additional R :  `r = j`  and  `j >= b`
  
We respect the constraint from the subject.
  
The implementation is quite simple, when we see an X, we alternatively replace it by R, J or B, the state of the machine cycles between (I have just put an R, I have just put a J, I have just put a B).

![initialize Turing machine](https://raw.githubusercontent.com/antonin07130/algocomp/master/wiki/initialize.png)

  
## Illustration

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


## Complexity

We go through the word once, visiting each symbol exactly once, it has a complexity `o(k)`.


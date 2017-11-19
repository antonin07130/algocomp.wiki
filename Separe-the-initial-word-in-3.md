# Description
 * Step `A` : Initial : The idea would be to mark the first character every 3 character. Initially we work on `X` characters.

  
![OneOverThreeX](https://github.com/antonin07130/algocomp/blob/master/wiki/nlogn/OneOverThreeX.png)

  

 * Step `B` : repeating : Then check if we have divided our input word in 3 equal parts already :
We know that we separated our flag in 3 equal parts when we only have 3 `M` markers remaining on our band after a division step.
  
    * If we we have divided our input in 3 equal parts, we go back to the beginning of the band, and mark the initial padding character with `O` to indicate that we can go to the next stage of our algorithm : [Fill the flag with RJB](https://github.com/antonin07130/algocomp/wiki/Fill-the-flag-with-RJB)
    * Otherwise, we just return to the beginning of the tape, and run the step `C`.

 We implemented a very simple algorithm that checks that we only have 3 M's in our band in one pass :
  
![Only3M](https://github.com/antonin07130/algocomp/blob/master/wiki/nlogn/Only3M.png)

  

 * step `C` : repeating : If we have not divided our flag in 3 equal parts yet, we redo the same operation on the marked characters `M` to select only one character every 3 marked characters. Then we check if we are done (step `B`) and repeat...

![OneOverThreeM](https://github.com/antonin07130/algocomp/blob/master/wiki/nlogn/OneOverThreeM.png)




This is also used to return the Turing machine pointer back to the beginning of the word.

# Illustration

* initial band (note that there are `27` characters (`3^2`))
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


# Complexity

How many passes on the word : if the word has `k=3^l` characters, then we need `log3(k) = l` passes (which are divisions by 3) to reduce to only 3 marked characters.
Each division is a step that reads the whole band back and forth (`2k` operations). Thus, the complexity of our algorithm is proportional to `2klog(k)`, we can say that our algorithm has a `O(k*log(k))` complexity.

Notes :
 * a demonstration of the complexity of our algorithm can also be carried out by recursive induction. Initial case, l=2, subsequent case l=3, and proof that Cplx(3^(l+1)) = Cplx(3^l) + 1 = log3(l+1) 
 * that we can always reduce the complexity of our algorithm using a different alphabet (speedup theorem). 
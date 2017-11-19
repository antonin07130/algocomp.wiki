# Explanation
This step is very simple : between the first `M` and the second `M`, we fill with `R`s, then between the second `M` and the third, with `J`s, and the rest of the band with `B`s.


_Note : in our implementation we used a special marker : `O`that the "check if only 3 `M`s in the word" step inserts in the beginning of the word. This special character triggers the "fill the flag with RJB" step and is erased at the beginning this this step._

# Illustration :


* Initial data
```
 ###OMXXXXXXXXMXXXXXXXXMXXXXXXXX######
    ^
    head
```


* Final data
```
 ####RRRRRRRRRJJJJJJJJJBBBBBBBBB######
                                ^
                                head
```

# Complexity :

One pass over the input data : complexity is `k`.
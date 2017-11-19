
To start we have the following data on the tape :

```
 ####XXXXXXX(k times)XXXXX######
    ^
    head
```

### [[O(n^2) implementation]]

This implementation is the implementation [I came up at first](https://github.com/antonin07130/algocomp/wiki/Problem-analysis#second-thoughts). This is not efficient but works for the general case.

You can try and download this implementation [here](https://github.com/antonin07130/algocomp/blob/master/machine1.tur).

I provide samples of different sizes to prove that this machine works in the general case (samples which are of size multiple of 3 or not).

### [[O(nlog(n)) implementation]]

This is a more efficient implementation [that came to me while thinking about this freaking problem over and over again and a few nights of good sleep](https://github.com/antonin07130/algocomp/wiki/Problem-analysis#after-some-sleeping-over-it) (that does not happen this much lately).

  
You can try and download this implementation [here](https://github.com/antonin07130/algocomp/blob/master/machine2.tur).

I provide samples of different sizes to prove that this machine does not work for all cases : for the provided case k=18 (!= 3^l), the machine fails to converge.
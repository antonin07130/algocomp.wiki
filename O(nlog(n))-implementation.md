
I did not study the moving counter solutions we talked about in work sessions, which are overcomplicated for a 1 band Turing machine.


In a very restrictive set of instances, I found a way to solve this problem with a n*log(n) complexity. This only works on instances where `k=3^l` with  `1 < l < +infinity`.


#### 1st step, [Separate the initial word in 3](https://github.com/antonin07130/algocomp/wiki/Separe-the-initial-word-in-3).

In this step, we use `M` markers to separate our input in 3 equal parts.

#### 2nd step, [Fill the flag with RJB](https://github.com/antonin07130/algocomp/wiki/Fill-the-flag-with-RJB) :

In this step, using the markers from the previous step, we fill the flag with `R`s `J`s `B`s, giving it it's final form.


#### Final complexity evaluation :

 * First step : `O(klog3(k))`,
 * Second step : `O(k)`.

**This algorithm is in `O(klog3(k))`.**
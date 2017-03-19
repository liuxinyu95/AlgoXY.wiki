# Enumerate _k_-Combination

**Given a list of _n_ elements, how to enumerate all combinations of _k_ elements.**

Different from the permutation, we don't care the order of the elements. Denote the list as {_x1_ , _x2_ , ..., _xn_}. Start from the first element _x1_, we can either pick it or not to form the result.

* If _x1_ is selected, we can next recursively enumerate _k_-1 out of the rest _n_-1 elements; By adding _x1_ to each of the combination of _k_-1 elements, we can get a result of length _k_;
* Otherwise, we skip _x1_, and recursively enumerate _k_ out of the rest _n_-1 elements;

Put the above 2 cases together, we can generate all the combinations with and without _x1_. In order to terminate the recursion, we need figure out the edge cases. There are 3 in total:

* Enumerate combinations of 0 elements always yields empty result;
* If _r_ > _n_, enumerate combination of _r_ elements yields empty result;
* if _r_ = 1, the result is _n_ combinations. They are {{_x1_}, {_x2_}, ..., {_xn_}}.

Summarize all these together, we can develop a solution as below example Haskell code.

    comb _  0 = []
    comb xs 1 = [[x] | x <- xs]
    comb xs r | length xs < r = []
              | otherwise = let (x:xs') = xs in 
                    [x:ys | ys <- comb xs' (r-1)] ++ comb xs' r

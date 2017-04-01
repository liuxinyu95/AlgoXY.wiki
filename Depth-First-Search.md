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

```Haskell
comb _  0 = []
comb xs 1 = [[x] | x <- xs]
comb xs r | length xs < r = []
          | otherwise = let (x:xs') = xs in [x:ys | ys <- comb xs' (r-1)] ++ comb xs' r
```

If we want to eliminate the recursion to develop a purely imperative solution, we can use the *depth-first search* approach. We maintain a stack of states. Each state contains a list of selected elements so far like _xs = {xp, xq, ..., xm}_ , and a number _i_ which records how many elements we've examined. Every time, we pop a state from the stack. If the length of _xs_ is _r_ (_|xs| = r_), it means we find a solution, we record it and continue; Otherwsie, unless the length of _xs_ is less than _r_, and _i_ indicates that there are still elements we haven't examined, we have two options:

* We can either select the next element to _i_, to form a new candidate _xs' = {xp, xq, ..., xm, xj}_, where _j = i+1_; then push _xs'_ and _j_ as a new state to the stack;
* Or skip the next element, and go on searching. For this, we keep _xs_ unchanged, and increase _i_ to _i+1_ as the new state. Then push them back to the stack.

When the stack is empty, we've examined all the possible candidates. At this time, we can return the recorded combinations as the final result.

Below Java example code illustrates this solution.

```Java
static class Tuple {
    List<Integer> xs;
    int i;

    Tuple(List<Integer> xs, int i) {
        this.xs = xs;
        this.i = i;
    }
}

public static <T> List<List<T>> comb(final List<T> xs, final int r) {
    List<List<T>> res = new ArrayList<>();
    if (xs.size() < r || r <= 0) { return res; }
    Stack<Tuple> stack = new Stack<>();
    stack.push(new Tuple(Collections.emptyList(), 0));
    while(!stack.empty()) {
        Tuple t = stack.pop();
        if (t.xs.size() == r) {
            res.add(t.xs.stream().map(i -> xs.get(i)).collect(Collectors.toList()));
        } else if (t.xs.size() < r && t.i < xs.size()) {
            List<Integer> ys = new ArrayList<>(t.xs);
            ys.add(t.i++);
            stack.push(new Tuple(ys, t.i));
            stack.push(new Tuple(new ArrayList<>(t.xs), t.i));
        }
    }
    Collections.reverse(res);
    return res;
}
```

With recursion, there is another approach. When picking the elements from _xs_ to form a combination _ys_, we start from the empty _ys_. There are _n_ options to choose the first element, from _x1_, _x2_, to _xn_. For each option _xj_, we record the selection _j_, then current combination candiate _ys = xj_, then go on choosing the second elements. This time, we have _n - j_ options, from the _j+1_ th to the _n_ th. (We need skip the first _j_ elements as they were processed.) Everytime when the length of the candidate _ys_ is _r_, we find a solution. We can record it in an accumulator. After examine all the possible solution, we can return the accumulator as the final result.

Below Python example program shows this solution:
```Python
def comb(xs, r):
    n = len(xs)
    acc = []
    def dfs(i, ys):
        if len(ys) == r:
            acc.append(ys)
        else:
            for j in range(i, n):
                dfs(j + 1, ys + [xs[j]])
    dfs(0, [])
    return acc
```

The relative Java example can be found here:
https://github.com/liuxinyu95/AlgoXY/blob/algoxy/others/appendix/list/src/Comb.java#L38

End.

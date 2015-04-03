# Computing merge-compatibility between trees

These thoughts arose from thinking about how to improve smasher, but it's possible they might have application elsewhere.

Assume that node sets of trees are disjoint between trees, that
all tips have labels, and that different tips in the same tree have different labels.

Recall the definitions we've been kicking around:

* A 'phylogenetic statement' ('PS' or 'split') s is determined by an
  ingroup in(s) and outgroup out(s), which are disjoint

* A node n in tree t determines a phylogenetic statement ps(n) by
  in(ps(n)) = labels of tips reachable from n, out(ps(n)) = {labels of
  tips in t} minus in(ps(n))

* Phylogenetic statements s1 and s2 are 'merge compatible' if
  in(s1) intersect out(s2) = empty set and out(s1) intersect in(s2) =
  empty set.

* By abuse of terminology we say that nodes n1 and n2 are 'merge
  compatible' if ps(n1) and ps(n2) are merge compatible.

The problem I want to consider first is that of finding, for two trees
t1 and t2, all node pairs (n1,n2) with n1 in t1, n2 in t2, and n1
merge compatible with n2.  Later we ought to talk about (a) dealing
with any number of trees, not just 2, and (b) also computing the
'nestedchildof' relation.

Cody (I think) has described a way to find merge-compatibility
relationships between two trees t1 and t2 as follows:

1. realize as bit-set data structures the sets in(ps(n)) and
      out(ps(n)) for every node n in t1 or t2

1. for every node n1 in t1, check every node
      n2 in t2 to see if the condition for merge-compatibility holds between
      ps(n1) and ps(n2), by checking for intersections between in(ps(n1)) 
      and out(ps(n2)) and between in(ps(n2)) and out(ps(n1)).

If N = the number of nodes in a tree, then this method requires N^2
space and N^5 time (at least). The use of bit sets makes the constant factors small,
and this might be practical for small trees. But for the large trees that smasher deals with (e.g. the NCBI and GBIF taxonomies), I don't think this will work.

I want to investigate the possiblity of using common ancestor
calculations as a substitute for bit-set calculations.

* Define tree(n) = the tree in which node n occurs
* Define labels(t) = labels of tips in tree t
                 = in(ps(n)) union out(ps(n)) for any n in t
* Define labels(n) = labels of tips reachable tipward from n
                 = in(ps(n))
* Define Q = labels(t1) intersect labels(t2)
* Define a 'Q-label' to be a label in Q
* Define 'the Q-labels of a node n' (or Q-labels(n)) to be {labels(n) intersect Q}

Observe that:

> n1 and n2 are merge-compatible if and only if
> Q-labels(n1) = Q-labels(n2)

Define nca(L, t) = nearest common ancestor of those nodes in t that have
Q-labels in L

Define: n is 'clean' if n = nca(L, t) for some L a subset of Q, and
for some tree t.

Suppose n1 is a clean node in tree t1.
Let

> n2 = nca(Q-labels(n1), t2)

n2 has all of n1's Q-labels, and maybe more.  If it does not have
more, then n1 and n2 are merge-compatible.

So, how do we figure out whether n1 and n2 are merge-compatible,
i.e. whether or not Q-labels(n2) is equal to Q-labels(n1), and not bigger?

We could iterate over Q-labels(n2) to see whether any of them is not in
Q-labels(n1).  That would be similar to doing bit-set intersections.

But we can do it using common ancestors.  Just reverse the above process:

> m1 = nca(Q-labels(n2), t1)

This is the mirror image of the above: m1 has all of n2's Q-labels,
and maybe more.  If it does not have more, then n1 and n2 are
merge-compatible.

But m1 will have the same Q-labels than n2 if and only if m1 = n1.  That should not be hard to see.  (It depends on the fact that m1 and n2 are clean.)

So, if m1 = n1, ps(n1) and ps(n2) are merge-compatible.  We have
eliminated bit-set operations and replaced them by common ancestor
computations.

This gives us all merge-compatibility relationships between clean
nodes.  There are additional relationships involving their not-clean
ancestors (if any).  Let A = n1 and its not-clean ancestors going up to be not including the next clean ancestor,
and B = similarly for n2.  Then every member
of A is merge-compatible with every member of B.

The complexity is better than the bit-set approach, but still not great.  However, there is an
important optimization, which is to memoize the nca calculations,
e.g. associate n2 with n1 and m1 with n2.  This is very helpful
because the calculation is compositional - the nca in t2 of
Q-labels(n1) is a function of the ncas in t2 of the respective
Q-labels of n1's children.  If we do this, then a bottom-up process
can calculate all of the merge-compatible pairs without having to
traverse the entire subtree at every node to calculate or check the set of Q-labels.

With this refinement the procedure looks close to linear to me.

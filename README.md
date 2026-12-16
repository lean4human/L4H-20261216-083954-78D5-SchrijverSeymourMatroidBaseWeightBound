# The Schrijver–Seymour conjecture on matroid base weights

## Original statement

For a finite matroid $M$ weighted in an abelian group $G$, let $S$ be its set of base weight sums and $H$ its full translation stabilizer. Is $|S|\ge |H|(1-r(M)+\sum_{Q\in G/H}r(w^{-1}(Q)))$?

## Source or original work

Alexander Schrijver and Paul D. Seymour proposed the nonzero-period alternative in Conjecture 4.2. DeVos, Goddyn and Mohar state the stabilizer form as Conjecture 1.13.

## Definitions and assumptions

Label the finite ground set by $0,\ldots,n-1$. Weights may repeat. The group may be infinite. Empty fibers have rank zero.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Bases of many weights

https://web.archive.org/web/20241212173433id_/http://www.openproblemgarden.org/op/bases_of_many_weights

File SHA-256: dcf87deeb41b4d8ce2924f7e3ff445e88bfeba922bf7d7392b2c204097dbf1b2

Open Problem Garden, node 369, Conjecture, base weights

Conjecture Let $ M $ be a matroid on $ E $, let $ w : E \rightarrow G $ be a map, put $ S = \{ \sum_{b \in B} w(b) : B \mbox{ is a base} \} $ and $ H = {\mathit stab}(S) $. Then $$|S| \ge |H| \left( 1 - rk(M) + \sum_{Q \in G/H} rk(w^{-1}(Q)) \right).$$

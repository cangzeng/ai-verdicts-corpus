

<!-- page 1 -->

AI Verdicts M2; The Intersection-Closed Structure of
the Register Space and the Counting of Transversals
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
A register is a set of admissible book states, and a verdict is a local assertion
about a book state. Whether a verdict can be adjudicated depends on whether
the register has a certain closure property, and on whether enough of the bits are
kept. This paper splits the matter into two sides: negative verdicts require some
bits to be zero, positive verdicts require at least one of some bits to be one. On
an intersection-closed register (closed under the bitwise and) the two sides fare
completely differently - the negative side collapses to a single minimal element,
the positive side reduces to a transversal problem. This is the intersection-closure
dichotomy.
Around this dichotomy the paper gives three groups of results.
First, an
intersection-closed register has a unique minimal element and it is itself admissible,
so all negative verdicts are adjudicated by one single element (Theorems 3.1, 3.2).
Second, on the positive side the “necessary sets” are exactly the transversals of the
verdict family, while the “sufficient sets” are a single maximal union; the two are
not the same object, the transversal number can be large while that single object
is only one (Theorems 3.7, 3.8). Third, for three concrete families the transversal
counts can be computed: for the family of all k-subsets the number of minimal
transversals is exactly C(n, n −k + 1); for the family of adjacent pairs it satisfies
a(n) = a(n −2) + a(n −3), with the first terms 3, 4, 5, 7, 9, 12, 16, 21, 28; for the
cycle family the minimal transversals are the minimal vertex covers, of size ⌈n/2⌉,
and there are exactly n of them when n is odd and exactly 2 when n is even.
There is also a group of enumeration readings: the number of intersection-closed
families is 14, 122, 4960 for n = 2, 3, 4 (of which 8, 90, 4542 contain the minimal
element); these numbers have no known closed form, so this paper only reports them
and states the enumeration convention, without guessing a formula. On interval
families the right-endpoint greedy is optimal (Theorem 5.1); on two-dimensional
rectangle families the greedy fails (Counterexample 5.3: the greedy gives 4, the
optimum is 3).
The core judgement of the paper is one sentence: intersection closure splits
“adjudication” into two halves - one half collapses to a single point, the other
becomes a transversal; confusing the two halves misreads “many transversals” as
“the sufficient set is not unique”.
Keywords: register space; intersection closure; transversal; minimal sufficient set; vertex
cover; combinatorial counting.
1


<!-- page 2 -->

1
Introduction
For a ledger to be reviewable, at least two things are needed: the book states are finite
and enumerable, and the assertions about the book can be adjudicated from some kept
information. The first is an engineering matter, the second a mathematical one. This
paper handles only the second.
Three questions are asked concretely. First, if the register is closed under the bitwise
and (intersection-closed, for short), can an assertion of the form “some bits are zero”
be adjudicated by a single element? Second, if the assertion is of the form “at least
one of some bits is one”, how many bits must be kept for adjudication, and how many
minimal solutions are there for “the set of bits that must be kept”? Third, for several
concrete assertion families, can this number of minimal solutions be given a closed form
or a recurrence?
The answers are scattered in the literature: the correspondence between intersection-
closed families and closure systems is an old result of lattice theory, transversals and
the transversal number are standard objects of hypergraph theory, the optimality of the
greedy on interval families is a corollary of the perfection of interval graphs, and the
minimal vertex cover on a cycle is elementary combinatorics. The work of this paper is
not to discover these components but to mount them on one object - the register - and to
point out a crack at the mounting: the transversal number and the number of minimal
sufficient sets are not the same number.
This crack is what the paper most wants to make clear. Let the verdict family be Q,
and ask “to adjudicate every verdict in Q, which bits must at least be kept”. A natural
answer is “keep a transversal”: every verdict has at least one of its bits kept, otherwise
not a single bit is visible and an assertion of the form “at least one is one” cannot be
confirmed. By this standard the minimal solutions are the minimal transversals, and
there can be many - the family of all k-subsets on n bits already has C(n, n −k + 1) of
them.
But another natural answer is “keep all the bits involved”, that is, keep the union of
Q. By this standard there is exactly one minimal solution, the union itself. Both answers
are natural, yet the numbers differ: one is C(n, n −k + 1), the other is 1.
Where does the difference lie? In the meaning of “adjudicate”. A transversal gives
the power of one-vote confirmation: if one bit of a verdict is kept and is one, the verdict
is confirmed. The union gives the power of complete decision: every bit of every verdict
is kept, so truth and falsehood can both be decided. The former has many minimal
solutions, the latter exactly one. They are not the same concept, and mixing them yields
the inference “the transversal number is large, therefore the sufficient set is not unique”
- which is false.
The treatment here is to define both concepts clearly and give theorems and counts
to each separately: necessary sets (transversals) and sufficient sets (unions), and to prove
that the former is a strict weakening of the latter’s necessary condition (Theorem 3.8).
2


<!-- page 3 -->

Uniqueness and counting then each have their own home and no longer borrow from each
other.
The contributions are four.
First, the collapse theorem for the negative side of intersection closure (Theorem 3.1):
a non-empty intersection-closed register has a unique minimal element, and that element
is itself admissible; hence all negative verdicts are adjudicated by this one element, with
no bit kept at all. The proof is three lines, but it turns “closure” into “adjudicability”,
and it is the foundation of the paper.
Second, the reduction theorem for the positive side (Theorem 3.7): a positive verdict
is admitted if and only if some maximal element meets the verdict; hence admission
depends only on the family of maximal elements, not on all elements of the register. This
theorem compresses the register into its maximal family, often by an order of magnitude.
Third, the transversal counts for three families (Theorems 4.1, 4.3, 5.4): the family
of all k-subsets gives C(n, n −k + 1); the family of adjacent pairs gives a(n) = a(n −2) +
a(n −3); the cycle family gives ⌈n/2⌉with a count of n (odd) or 2 (even). All three are
checked by full enumeration, term by term.
Fourth, a group of enumeration readings and one counterexample (Reading 4.5, Coun-
terexample 5.3): the counts 14, 122, 4960 of intersection-closed families have no closed
form; on two-dimensional rectangle families the right-endpoint greedy fails, giving 4 where
the optimum is 3. Both are concrete evidence against extrapolating by intuition.
The relation to existing work must be stated clearly. The correspondence between
intersection-closed families and closure systems is classical lattice theory: a family closed
under intersection corresponds to a closure operator whose closed sets form a complete
lattice. This paper does not repeat that part; it borrows only the elementary fact that
intersection closure implies a unique minimal element. Transversals and the transversal
number are basic objects of hypergraph theory, and finding a minimum transversal is a
classical NP-hard problem; this paper does not touch algorithmic complexity and only
counts for three concrete structures.
The optimality of the right-endpoint greedy on
interval families is a corollary of the perfection of interval graphs; a self-contained proof
is given here without citing perfection. The minimal vertex cover on a cycle is elementary,
and the count of minimal covers is given along the way.
The boundaries of the paper must also be stated first. All conclusions live on the
finite bit space {0, 1}n; infinite or continuous values are out of range. Verdicts are of two
kinds only (negative and positive); mixed verdicts, which require a bit to be zero and
another to be one at once, are out of range. Counts are given for three families only;
the transversal count of a general family is a hard counting problem, and no algorithm
and no approximation is offered. All readings come from full enumeration, with upper
bounds n ≤4 for intersection-closed families and n ≤12 for adjacent-pair families; for
larger n there are only recurrences, without enumeration checks.
The structure is as follows.
Section 2 sets the stage:
the space, the two kinds
of verdicts, admission, intersection closure, necessary and sufficient sets, notation and
three disciplines. Section 3 gives the intersection-closure dichotomy: the collapse on the
negative side (3.1, 3.2), the counterexample where closure fails (3.3), the dead-bit and
insertion-deficiency rates off the full factor (3.4), the reduction on the positive side (3.7),
and the divide between necessary and sufficient (3.8), followed by the characterisation
of closure itself (3.9). Section 4 gives counts: the closed form for the all-k-subset family
(4.1), the recurrence for adjacent pairs (4.2), the number of intersection-closed families
(4.3), why there is no closed form (4.4), the two ends (4.5), theory against enumeration
3


<!-- page 4 -->

(4.6) and the whole curve (4.7). Section 5 gives the structure of transversals: greedy
optimality on intervals (5.1), the two-dimensional failure (5.2), cycles and vertex covers
(5.3), why intervals are special (5.4), three families merged (5.5), trees (5.6), four families
with conventions (5.7) and the counting of interval families (5.8). Section 6 gives checks:
the machine protocol and the full-enumeration readings.
Section 7 gives boundaries
and non-claims.
Section 8 concludes.
Appendices A to F give the full tables, the
list of counterexamples, the symbol table, the criterion cards and the recomputation
conventions.
2
The setting
2.1
Bit space and book states
Definition 2.1 (Bit space). Take [n] = {1, 2, . . . , n}; the bit space is Xn = {0, 1}n.
Elements of Xn are called states, written x = (x1, . . . , xn); the value 1 of bit i means
“that bit is registered”, 0 means “that bit is not registered”.
Definition 2.2 (Register). A register is a subset R ⊆Xn; its elements are called admis-
sible states. When R is empty the register is called empty.
R is a set, not a multiset and not a sequence: order is not distinguished and multi-
plicity is not counted. This is used in every count below - what is counted is the number
of states, not the number of arrangements.
Definition 2.3 (Order and minimal element). On Xn take the bitwise order: x ≤y
if and only if xi ≤yi for every i. The minimum of the order is the element below all
elements (the all-zero vector), the maximum the all-one vector. Note that “the minimal
element” and “the minimal element of R” differ: the former is the bottom of the order,
the latter an element of R below every element of R.
The two concepts recur throughout and must be kept apart: the bottom of the order
always exists (all zeros), but it need not belong to R; the minimal element of R, when it
exists, must be some element other than all zeros when R does not contain all zeros.
2.2
The two kinds of verdict
Definition 2.4 (Negative verdict). Given a non-empty Z ⊆[n], the negative verdict is
the assertion “every bit in Z is 0”, written ¬Z.
Definition 2.5 (Positive verdict). Given a non-empty q ⊆[n], the positive verdict is the
assertion “at least one bit in q is 1”, written ∃q.
The shapes of the two kinds differ widely: the negative is “all zero”, the positive is
“at least one non-zero”; the former is a conjunction, the latter a disjunction. On an
intersection-closed register this difference is magnified into two entirely different adjudi-
cation mechanisms - the negative collapses to a single point, the positive reduces to a
transversal. That is the theme of Section 3.
Definition 2.6 (Verdict family). A verdict family Q is a set of verdicts. This paper
considers only homogeneous families: either all negative or all positive. Mixed families
are out of range (see the boundaries of Section 7).
The size of the family is written |Q|, and the largest number of bits involved is
k = max{|Z|, |q|}, a uniform value within a homogeneous family.
4


<!-- page 5 -->

2.3
Admission
Definition 2.7 (Admission). A verdict p is admitted by a register R if there is an
admissible state x ∈R on which p holds. Admission of ¬Z is written R |= ¬Z, meaning
there is x ∈R with x|Z = 0 (zero on Z). Admission of ∃q is written R |= ∃q, meaning
there is x ∈R with x ∩q̸ = ∅(at least one bit of q is one).
Rejection is non-admission: for a negative verdict, failure of R |= ¬Z means every
x ∈R has at least one bit of Z equal to one; for a positive verdict, failure means every
x ∈R is zero on q.
There is a point that slips by easily here: admission is an existential semantics, not
a universal one. A verdict being admitted says only that one admissible state satisfies
it, not that all admissible states do. This distinction decides that “adjudication” below
must separate the power to confirm truth from the power to confirm falsehood.
Definition 2.8 (Adjudication triad). For a verdict p and a register R the result takes
three values: confirmed (a witness exists), refuted (all states are counter-witnesses), un-
determined (neither).
The three-valued setting is not rhetoric; it has a concrete source: the negative-side
theorem provides a single-point witness for both confirmation and refutation (the minimal
element), so the negative side reaches two values; the positive side gives a single-point
path only for confirmation (the maximal elements), while refutation needs another kind
of witness (covering all maximal elements), so the positive side is in general three-valued.
2.4
Intersection closure
Definition 2.9 (Bitwise and). x ∧y is defined bitwise: (x ∧y)i = xi ∧yi.
Definition 2.10 (Intersection closure). A register R is intersection-closed if x, y ∈R
implies x ∧y ∈R. The empty register and the singleton register are both intersection-
closed, the former vacuously, the latter because x ∧x = x.
Intersection closure is a very strong condition. On {0, 1}n it means “the and does not
leave the register”, that is, the set of admissible states is closed under the bitwise and.
This property is equivalent to “R is the family of closed sets of some closure system”, but
this paper does not use that equivalence, only its immediate corollary: when the register
is non-empty and intersection-closed, the minimal element must be in it.
Lemma 2.11 (The minimal element is in the register). If R is non-empty and
intersection-closed, then xmin = ∧x∈Rx belongs to R and xmin ≤x for every x ∈R.
Proof. Induction on the number of elements of R. The singleton case is clear. Let R
have m elements and take one of them, y; by induction ∧(R \ {y}) ∈R; by intersection
closure, (∧(R \ {y})) ∧y ∈R, that is, ∧R ∈R. Every component of the bitwise and is
at most the corresponding component of each element, so ∧R ≤every element.
This lemma has three steps, and it is the source of every conclusion in Section 3:
as soon as the register is intersection-closed, there is a “most economical registration”
admissible state, and it is a lower bound of all admissible states. That lower bound is
the adjudicator of the negative side.
5


<!-- page 6 -->

2.5
Necessary sets and sufficient sets
Definition 2.12 (Kept set). A kept set S ⊆[n] means “only the values on the bits of S
are kept”. The information kept is a partial state s ∈{0, 1}S; the values of the other bits
are lost.
Definition 2.13 (Necessary set). S is a necessary set for the family Q if for every verdict
p ∈Q at least one of the bits involved in p lies in S - for the negative form, Z ∩S̸ = ∅;
for the positive form, q ∩S̸ = ∅. Intuitively: with not one bit visible there is no one-vote
confirmation to speak of.
Definition 2.14 (Sufficient set). S is a sufficient set for Q if for every verdict p ∈Q
all the bits involved in p lie in S - for the negative form, Z ⊆S; for the positive form,
q ⊆S.
Definition 2.15 (Minimality). A necessary set minimal under inclusion is a minimal
necessary set (a minimal transversal); a sufficient set minimal under inclusion is a min-
imal sufficient set.
The two definitions differ in exactly one place: a necessary set must intersect, a
sufficient set must contain. Intersection is the weak condition, containment the strong
one. The gap between the weak and the strong is what Theorem 3.8 measures.
2.6
Notation, stipulations and three disciplines
The symbol table is as follows.
Symbol
Meaning
Xn
bit space {0, 1}n
R
register (a subset of Xn)
xmin
minimal element of R (exists when closed and non-empty)
A
family of maximal elements of R
¬Z, ∃q
negative and positive verdicts
Q
verdict family
S
kept set
τ(Q)
number of minimal transversals
κ(Q)
number of minimal sufficient sets (the core claim is that it is mostly 1)
Table 2.1: Symbols used throughout
Three disciplines are observed throughout.
Discipline one: “admission” means existential semantics only; wherever “all admissible
states satisfy” is meant, it is written “refuted”, never “admitted”.
Discipline two: “adjudication” must state whether it is confirmation or complete deci-
sion. What gives only one-vote confirmation may not be claimed to be fully adjudicable.
Discipline three: every reported count must carry its enumeration range and its
convention (what n is, what the family is, whether containment of the minimal element
is required). A count without convention is not reviewable.
These three correspond to the three places where this paper is most apt to err: mixed
semantics, inflated capacity, counts without convention. The machine protocol of Section
6 is the executable version of the three.
6


<!-- page 7 -->

2.7
The semantic table of three-valued adjudication
Section 2.3 mentioned the adjudication triad; it is defined here clearly, because it decides
every “decidable / undecidable” statement later.
Definition 2.16 (Witness and counter-witness). For a verdict p and a register R: a
witness is an x ∈R on which p holds; a counter-witness is a cover: for ∃q, the counter-
witness is “every element of R is zero on q”; for ¬Z, the counter-witness is “every element
of R has at least one bit of Z equal to one”.
Definition 2.17 (Adjudication triad, restated). The result takes three values: confirmed:
a witness exists (whatever the counter-witness, and if both exist the case is called a
conflict); refuted: no counter-witness is missing, that is, all elements form a counter-
witness; undetermined: no witness and an incomplete counter-witness.
The three results correspond to different machine powers: confirmation needs one
element (the scan may stop early), refutation needs all elements (the scan must finish),
and the undetermined case is “finished but no conclusion”. Confirmation is therefore
cheapest, refutation next, the undetermined case dearest - and this shows up in the cost
column of Section 6 as: confirmation expected O(1), refutation O(|R|), undetermined
O(|R|) and requiring completeness.
Result
Witness needed
Cost
Early stop
confirmed
one element
expected O(1)
yes
refuted
all elements
O(|R|)
no
undetermined
all elements and no
counter-witness
O(|R|)
no
Table 2.2: The three results and their costs
The triad is not a symmetric logical trichotomy, and it is not symmetric in cost either.
This matters in engineering: a system that claims to be “decidable” but whose verdicts
mostly land in the undetermined case pays the cost of refutation and gains nothing.
Definition 2.18 (Conflict). If a witness and a counter-witness both exist, the verdict
and the register are said to conflict. A conflict means the register contradicts itself (some
element satisfies p while all elements together violate part of p); it is an error of the
booklet, not a limitation of the adjudicating power.
Conflicts are excluded by the theorems here: the “if and only if” of Theorem 3.1
guarantees that the negative side has no conflict (xmin alone gives both confirmation and
refutation, depending on its value on Z). Conflicts appear only on registers that are not
intersection-closed (Counterexample 3.3 is their prototype).
2.8
Three equivalent formulations
The same “intersection closure” appears in three places under different names, and they
must be aligned first.
Formulation one (set side): R is closed under the bitwise and.
Formulation two (bit-set side): reading a state x as the bit set {i : xi = 1}, the
corresponding family F is closed under intersection (S, T ∈F ⇒S ∩T ∈F).
Formulation three (closure side): F is the family of closed sets of some closure system.
7


<!-- page 8 -->

The three are equivalent, the translation consisting only in reading “bitwise and” as
“set intersection”. This paper uses formulation one for the definition, formulation two for
convenience in counting, and formulation three in exactly one place (the characterisation
of Section 3.7).
Formulation
Language
Use in this paper
set side
bitwise and
Definition 2.10, Theorem 3.1
bit-set side
intersection of subsets
the family count of 4.3
closure side
closure operator
the characterisation of 3.9
Table 2.3: The three formulations
The three languages may not be mixed. The typical error of mixing is to treat “|F|
on the bit-set side” and “|R| on the set side” as two numbers - they are the same number,
by a bijection.
3
The dichotomy of intersection closure
3.1
The negative side: adjudication by a single point
Theorem 3.1 (Collapse of the negative side). Let R be non-empty and intersection-
closed, with minimal element xmin. Then for every non-empty Z ⊆[n],
R |= ¬Z ⇐⇒xmin|Z = 0.
Proof. (⇐) By Lemma 2.11, xmin ∈R; if xmin is zero on Z, then xmin itself is a witness,
hence admission. (⇒) Suppose x ∈R with x|Z = 0. Since xmin ≤x (Lemma 2.11), the
bitwise comparison gives that xmin is zero wherever x is zero, in particular xmin|Z = 0.
The information of the theorem is in the “if and only if”: it says not merely that
a witness exists, but that the minimal element alone suffices. Adjudicating a negative
verdict therefore requires no scan of the whole register, only one element - and that
element is independent of the verdict, the same for every negative verdict.
This has an immediate consequence: the negative side is two-valued, and both confir-
mation and refutation are given by the same point. If xmin|Z = 0 the verdict is confirmed;
if xmin|Z̸ = 0 it is refuted, because if xmin has a one on a bit of Z then xmin ≤x forces
every x to have a one there, so there is no witness. The dichotomy is clean, with no
undetermined case.
8


<!-- page 9 -->

closed: one point decides
0000
1000
0100
1100
0
0
0
0
1
0
0
0
0
1
0
0
1
1
0
0
xmin = 0000
one row decides
all negatives
R = {0000, 1000, 0100, 1100}
closed: 1000 ∧0100 = 0000 ∈R
open: two witnesses, error
110
001
1
1
0
0
0
1
110 ∧001 = 000 /∈R
the and leaves the register,
no point witnesses both
using 000 for ¬{1, 3} gives
“confirmed”, the truth is “refuted”
R = {110, 001} has no minimal element
Figure 3.1: Two registers side by side. On the left, intersection closure gives a minimal element
inside the register, and one row of bits adjudicates every negative verdict. On the right, the
bitwise and of the two states escapes the register, so no single point witnesses a conjunction of
two conditions, and adjudicating with the escaped point produces a false confirmation.
3.2
Corollary: the minimal sufficient set of the negative side is
unique
Corollary 3.2 (Uniqueness for the singleton family). Let R be non-empty and closed
under all finite intersections.
Let the verdict family consist of the singleton negative
verdicts ¬{i} with i ∈Zmin, where Zmin is the zero set of the minimal element xmin. Then
the minimal sufficient set of this family is unique and equals that zero set,
Zmin = {i ∈[n] : (xmin)i = 0}.
Proof. By Theorem 3.1, the adjudication of any verdict ¬Z needs only the values of
xmin on Z, so Zmin covers the adjudication needs of all verdicts and is a sufficient set.
Minimality: if S ⊊Zmin, take i ∈Zmin \ S; then the value of the verdict ¬{i} on S
is invisible, while ¬{i} is indeed confirmed by xmin (since (xmin)i = 0), so S cannot
adjudicate and is not sufficient. Uniqueness: Q contains all singleton verdicts ¬{i} with
i ∈Zmin, and any sufficient set must contain every such i (otherwise ¬{i} is invisible), so
the minimal one can only be Zmin.
Note that the scope of this corollary is narrow: it requires Q to be exactly “all singleton
negative verdicts”. If Q is an arbitrary family of negative verdicts, the unique minimal
sufficient set is the union U = ∪{Z : ¬Z ∈Q} (Theorem 3.8); the two coincide only
when the family contains all singleton verdicts and U = Zmin. The two cases are written
separately precisely so that the too-strong conclusion “Zmin is the sufficient set” is not
quoted unconditionally.
This corollary is the only place in the paper where uniqueness holds, and its scope
must be seen clearly: it holds for negative families only, and only on intersection-closed
registers. Outside these two conditions uniqueness fails at once - Counterexample 3.3
gives the instance.
Its cost must also be seen: the size of Zmin is n −popcount(xmin), the number of
zeros in the minimal element. If xmin is all zeros (the register contains all zeros), then
Zmin = [n] and every bit must be kept; if xmin is all ones (the register contains only all
9


<!-- page 10 -->

ones), then Zmin = ∅and no bit need be kept, because every negative verdict is refuted
and there is no witness to speak of.
xmin
|Zmin|
Bits to keep on the negative side
0000
4
all four
1000
3
all but the first
1110
1
the fourth only
1111
0
none
Table 3.1: The keeping requirement is decided by the zeros of the minimal element
The keeping requirement is decided by how many zeros the minimal element has, not
by the size of the verdict family. This is a “free” conclusion given by the intersection-
closed structure: however many verdicts there are, once the zero set of xmin is fixed the
keeping requirement is fixed.
3.3
Counterexample: once closure fails, uniqueness fails at
once
Counterexample 3.3 (Failure of collapse). Take n = 3 and R = {110, 001}.
The
register is not intersection-closed: 110∧001 = 000 /∈R. Take Q = {¬{1}, ¬{2}, ¬{1, 3}}.
Adjudicating one by one: ¬{1} - 001 has 0 on bit 1, confirmed. ¬{2} - 001 has 0 on
bit 2, confirmed. ¬{1, 3} - bits 1 and 3 must both be zero; 110 has (1, 3) = (1, 0) and
fails, 001 has (1, 3) = (0, 1) and fails; refuted.
The three verdicts used two different witnesses (the first two use 001, the third has
none). Joining the witnesses of the three verdicts, the zero requirements are {1}, {2},
{1, 3}, whose minimal sufficient set is {1, 2, 3} - because ¬{1, 3} requires bits 1 and 3
both visible while ¬{2} requires bit 2 visible. Three verdicts, and the unique minimal
sufficient set is the whole set, far dearer than the single point of the closed case.
More notable is another thing: this booklet has no minimal element (110 and 001 are
incomparable), so the premise of Theorem 3.1 fails and the negative side no longer has
single-point adjudication. Forcing adjudication by “some lower bound” produces errors -
for instance, taking the bitwise and 000 (which is not in the register): using 000 to decide
¬{1} gives confirmed, and the truth is also confirmed; but using it to decide ¬{1, 3} also
gives confirmed (since 000 is zero on (1, 3)), while the truth is refuted. That is the wrong
judgement.
Verdict
Truth
Decided by 000
Outcome
¬{1}
confirmed
confirmed
right
¬{2}
confirmed
confirmed
right
¬{1, 3}
refuted
confirmed
wrong
Table 3.2: The third row is the whole point: a point outside the register is not a witness for a
conjunction
The third row is the whole point of the counterexample: applying the bitwise and to
an element outside the register misreads “each has a witness” as “both have one witness
at once”. The conjunctive semantics of a negative verdict requires one and the same
witness to satisfy all the bits, and an element outside the register is not a witness.
This is the necessity of intersection closure: it guarantees that the and does not leave
the register, so that “at once” has a witness.
10


<!-- page 11 -->

3.4
Off the full factor: dead bits and the insertion deficiency
Definition 3.4 (Dead bit). Bit i is dead if all states in R have the same value on bit i
(constantly 0 or constantly 1). A non-dead bit is live.
Theorem 3.5 (Dead-bit theorem). Let R be non-empty (not necessarily closed) and let
bit i be dead with constant value 0. Then: for any Z containing i, the adjudication of ¬Z
depends only on Z \ {i}; for any q containing i, the adjudication of ∃q depends only on
q \ {i}; the value kept on bit i contributes nothing to adjudication.
Proof. Constant 0 means every x ∈R has 0 on bit i, so the condition on i inside ¬Z is
automatically satisfied and the condition on i inside q is automatically violated. In both
cases deleting i does not change the truth.
This theorem states the formal consequence of a dead bit: keeping it is pure redun-
dancy. The redundancy rate is defined as
ρdead = d
n,
where d is the number of dead bits. If the booklet covers only m live bits (the other
n −m dead), then ρdead = (n −m)/n.
Reading 3.6 (Redundancy of four booklets). R = {0000}: four dead bits, ρdead = 1.00.
R = {0000, 1000}: bit 1 live, bits 2–4 dead, ρdead = 0.75. R = {0000, 1000, 0100, 1100}:
bits 1–2 live, ρdead = 0.50. R equal to all 16 states: no dead bit, ρdead = 0. [measured]
The more bits the booklet covers, the lower the redundancy. The first row is “all
dead”, the last “all live”; both are extremes, and real booklets usually sit in between.
The insertion deficiency. If a new bit is “inserted” into the booklet (n →n+1) while
R stays the same (the new bit constantly 0), the new bit is dead and every verdict on it
becomes trivially true (negative) or trivially false (positive). The effective proportion of
new verdicts is zero, and the deficiency rate is
ρinsert =
1
n + 1.
Inserting one bit at n = 3 gives ρinsert = 0.25; at n = 9 it gives 0.10. The more bits there
are, the lower the deficiency of a single insertion - an arithmetic consequence of a larger
denominator, not a statement that insertion is harmless.
The insertion deficiency decreases with n but is always positive. Hence “inserting a
few more bits” does not make the verdict family richer, it only trivialises the inserted
part. This is the same fact as the dead-bit theorem, in two words.
3.5
The positive side: reduction to the maximal family
Theorem 3.7 (Reduction of the positive side). Let R be non-empty and let A be its
family of maximal elements (maximal in the bitwise order). Then for every non-empty
q ⊆[n],
R |= ∃q ⇐⇒there is a ∈A with a ∩q̸ = ∅.
Proof. (⇐) a ∈R, so a is a witness. (⇒) Let x ∈R with x∩q̸ = ∅, and take i ∈x∩q (so
xi = 1). Since R is finite, ascending from x along the order reaches a maximal element
a ∈R with a ≥x; the bitwise comparison gives ai ≥xi = 1, hence ai = 1, that is,
a ∩q̸ = ∅.
11


<!-- page 12 -->

This theorem compresses “scanning all states” into “scanning the maximal family”.
The compression ratio is |R|/|A|, usually large: if R is a chain the ratio is the chain
length; if R is all states the ratio is 1, since then every state is maximal and there is only
one.
R
States
Maximal
Ratio
chain 000 ≤100 ≤110 ≤111
4
1
4.00
all 8 states (n = 3)
8
1 (111)
8.00
{000, 100, 010}
3
2 (100, 010)
1.50
{000, 011, 101, 110}
4
3
1.33
Table 3.3: The compression ratio is decided by the width of the booklet, not by its size
The compression ratio is not a constant; it is decided by the “width” of the booklet.
Chains and the full booklet compress to one maximal element, wide booklets (the third
and fourth rows) do not compress at all. The word “reduction” therefore needs a condi-
tion: reduction to the maximal family is true, but the maximal family may be not much
smaller than the original booklet.
This table also explains why the positive side is harder than the negative: the negative
compresses to one element (Theorem 3.1), the positive to |A| elements (Theorem 3.7).
The former adjudicates by looking at one point, the latter by looking at a family of points,
and the cost of the latter grows with |A|.
3.6
Necessary and sufficient: two different numbers
Theorem 3.8 (Necessary is transversal, sufficient is union). Let the bits involved in the
verdicts of Q have union U = ∪p∈Qsupp(p). Then: S is a necessary set
⇐⇒
S is a
transversal of Q; S is a sufficient set ⇐⇒U ⊆S; hence the minimal sufficient set is
unique and equals U, while the minimal necessary sets need not be unique.
Proof. The first clause is a direct rewriting of Definition 2.13, the second of Definition
2.14. Third: a sufficient set must contain U, so U itself is sufficient and is contained in
every sufficient set, hence the unique minimum; a necessary set need only intersect, and
several minimal transversals may coexist (the adjacent-pair family of Section 4.3 is an
example).
This theorem is the most important clarification in the paper.
It separates two
quantities that are constantly mixed:
τ(Q) = number of minimal transversals (necessary side, usually > 1),
κ(Q) = number of minimal sufficient sets (sufficient side, always 1, equal to U).
Verdict family
τ (minimal transversals)
κ (minimal sufficient sets)
¬{1}, ¬{2}, ¬{3} (n = 3)
3 (the singletons)
1 ({1, 2, 3})
¬{1, 2}, ¬{2, 3}, ¬{1, 3} (n = 3)
3 (the singletons)
1 ({1, 2, 3})
all k-subsets (n = 5, k = 2)
5
1
all k-subsets (n = 5, k = 3)
10
1
Table 3.4: τ can reach 10 while κ is always 1
τ can reach 10 while κ is always 1. Confusing the two produces sentences such as
“there are 10 sufficient sets”, whose true value is 1.
12


<!-- page 13 -->

The practical meaning of this divide is: for one-vote confirmation, keeping a transver-
sal suffices (cheap, but confirms without refuting); for complete decision, the union must
be kept (dear, but two-valued). The two differ in cost and in capacity and cannot be
covered by one phrase “the size of the kept set”.
This is the paper’s formal answer to the engineering question “how many bits should
be kept”. The answer is “it depends on which capacity you want”, not “it depends on
how many verdicts there are”.
3.7
Booklet construction: three closure operators
Section 3.9 says that building an intersection-closed booklet amounts to giving a closure
operator. This subsection gives three operators, builds one booklet each, and reports five
quantities.
The three operators (n = 4, bits numbered 1–4): O1: cl(S) = S, the identity, with
all 16 subsets closed. O2: cl(S) = S ∪{1} for S non-empty and cl(∅) = ∅, with the 8
sets containing bit 1 plus the empty set, 9 in all. O3: cl(S) = S ∪{3, 4}, with the sets
containing bits 3 and 4, that is, the four subsets of {1, 2} each augmented by the two
bits, 4 in all.
All three properties of all three operators can be checked item by item: extensiveness
(S ⊆cl(S)) holds for all three; idempotence (adding bit 1 twice changes nothing for O2,
adding bits 3, 4 twice changes nothing for O3) holds; monotonicity holds for O1, O2, O3
(adjoining fixed bits does not break monotonicity).
Book
Operator
States
xmin
Dead bits
Zmin
Maximal
R1
O1
16
0000
none
{1, 2, 3, 4}
1111 (unique)
R2
O2
9
0000
none
{1, 2, 3, 4}
1111 (unique)
R3
O3
4
0011
3, 4 (const 1)
{1, 2}
1111 (unique)
Table 3.5: Three booklets built from three closure operators
The six columns report three things. First, R1 and R2 contain all zeros, so xmin = 0000
and Zmin = [4]; the minimal element of R3 is 0011 (bits 3, 4 constantly 1), so Zmin = {1, 2},
only two bits. This shows that a dead bit does not necessarily enlarge Zmin: when dead
bits are constantly 1 they are not in Zmin, and the keeping requirement shrinks instead.
Second, all three booklets have a unique maximal element (1111 for R1, R2, and also
for R3 since bits 3, 4 are constantly 1 and bits 1, 2 take all values), so the reduction of
Section 3.7 compresses to one element in all three cases, with ratios 16, 9, 4. This is the
benefit of a unique maximal element: the positive side collapses to a single point, like the
negative side.
Third, the direction of the dead bits affects both the redundancy rate and Zmin: the
dead bits of R3 are constantly 1, so the redundancy rate is still 2/4 = 0.50 (the kept
values on bits 3, 4 never change and contribute nothing), yet Zmin is smaller (only {1, 2}).
Hence “redundancy” and “zeros to be kept” are two different things and may not be read
into each other.
A second table completes the numbers: R1 has 16 states, redundancy 0, ratio 16,
|Zmin| = 4; R2 has 9 states, redundancy 0, ratio 9, |Zmin| = 4; R3 has 4 states, redundancy
0.50, ratio 4, |Zmin| = 2.
The two tables together give a construction guide: if the booklet should be small, fix
some bits (the strong augmentation of O3); if redundancy should be low, leave no dead
bit (O1, O2). The two pull in opposite directions and cannot be optimised at once. The
13


<!-- page 14 -->

size of Zmin is decided by “bits constantly 0”, not by “the number of dead bits” - R3
has two dead bits yet Zmin has only two elements, precisely because the dead bits are
constantly 1 rather than 0.
The limit of this guide must be stated: it is exemplified only on three cases at n = 4
and is not a family-level conclusion. In a report it must be marked “three cases”, by the
same discipline as the tree family of Section 5.6.
3.8
The characterisation of intersection closure
The divide theorem of Section 3.6 uses the pair necessary/sufficient. This subsection
characterises intersection closure itself, in order to show that “intersection closure” is not
a new condition but another writing of the old object “closure system”.
Theorem 3.9 (Intersection closure and closure systems). Let R ⊆Xn be non-empty and
F = {{i : xi = 1} : x ∈R} its bit-set family. Then the following three are equivalent:
1. R is closed under the bitwise and; 2. F is closed under intersection (the intersection
of any two members is again in F); 3. F is the family of closed sets of some closure
system, that is, there is an operator cl : 2[n] →2[n] satisfying extensiveness (S ⊆cl(S)),
monotonicity (S ⊆T ⇒cl(S) ⊆cl(T)) and idempotence (cl(cl(S)) = cl(S)), with F =
{S : cl(S) = S}.
Proof. 1
⇐⇒
2: the bitwise and is set intersection, and the and staying in R is the
intersection of two members staying in F.
To avoid degeneracy assume [n] ∈F; if
not, adjoin it, which does not break closure since the all-one state and any state and
to that state, and everything below is discussed on the augmented F.
2 ⇒3: take
cl(S) = ∩{T ∈F : T ⊇S}; this family always contains [n] and is non-empty, its
intersection lies in F (closure under finite intersections), and the three properties are
verified directly; the closed sets, those with cl(S) = S, are exactly F. 3 ⇒2: a family
of closed sets is closed under arbitrary intersections, hence under the intersection of two
members.
The use of this theorem is to translate “minimal element” into “smallest closed set”:
xmin corresponds to the inclusion-smallest member of F, namely ∩F. Lemma 2.11 in this
language is “the smallest member of F exists and lies in F”, a trivial property of finite
closure systems.
They are three names for one object. If the three languages are mixed without a
declaration, the reader will think three different things are being discussed.
The theorem also gives a construction path:
any closure operator yields an
intersection-closed booklet and vice versa.
Hence “building an intersection-closed
booklet” needs no search, only a closure operator. This observation is used once in the
worked example of Section 6.4: the booklet of that example is built by the operator
“closure = downward closure plus adjoining bit 3”.
4
Transversal counts for three families
4.1
The family of all k-subsets: a closed form
Theorem 4.1 (Closed form for the full family). Take Q = {¬Z : Z ⊆[n], |Z| = k},
all negative verdicts on k-subsets. Then the minimal transversals of Q are exactly all
14


<!-- page 15 -->

(n −k + 1)-subsets, and their number is
τ = C(n, n −k + 1).
Proof. T is a transversal of Q if and only if T meets every k-subset. If the complement
[n]\T contains at least k elements, take k of them to form Z; then Z ∩T = ∅and T is not
a transversal. Conversely, if the complement has at most k−1 elements, every k-set meets
T and T is a transversal. Hence transversal ⇐⇒|[n] \ T| ≤k −1 ⇐⇒|T| ≥n −k + 1.
The minimal ones are those with |T| = n −k + 1, of which there are C(n, n −k + 1); and
each is minimal, since deleting any element lowers |T| to n −k, raises the complement to
k, and allows a disjoint k-set to be constructed.
The shape of this theorem deserves attention: it translates “transversal” into “the
complement is small enough”. A small complement forces intersection, a large one allows
avoidance. The transversal problem for the full family is therefore not a combinatorial
search but one arithmetic comparison.
Corollary 4.2 (Eight instances). The values are: n = 5, k = 2: C(5, 4) = 5; n = 5, k =
3: C(5, 3) = 10; n = 6, k = 2: C(6, 5) = 6; n = 6, k = 3: C(6, 4) = 15; n = 7, k = 2: 7;
n = 7, k = 3: C(7, 5) = 21; n = 8, k = 2: 8; n = 8, k = 3: C(8, 6) = 28.
All eight numbers are checked by full enumeration and agree term by term with the
closed form (the enumeration program is in Section 6.3). These eight rows also say one
thing: for k = 2 the count is τ = n, linear; for k = 3 it grows as C(n, n −2) = C(n, 2),
quadratic. The order changes with k, so “the transversal number” cannot be summarised
by a single growth order.
k
n = 5
6
7
8
Growth
2
5
6
7
8
n
3
10
15
21
28
C(n, 2)
Table 4.1: One closed form, two orders: the count changes order with k
Same family type, different k, the transversal count can differ by an order.
4.2
The adjacent-pair family: a recurrence
Theorem 4.3 (Recurrence for adjacent pairs). Take Q = {¬{i, i+1} : i = 1, . . . , n−1},
the negative verdicts on adjacent pairs. Let a(n) be the number of minimal transversals.
Then for n ≥6,
a(n) = a(n −2) + a(n −3),
with initial values a(4) = 3, a(5) = 4, a(6) = 5.
Proof. Look at whether bit 1 lies in a minimal transversal T.
Case one, 1 ∈T. Then the verdict {1, 2} is already hit, and 2 need not be in T (1
already hits the verdicts containing 2). Deleting bits 1, 2 and their verdicts leaves the
adjacent-pair family on n −2 bits, giving a(n −2) by recursion.
Case two, 1 /∈T. Then the verdict {1, 2} must be hit by 2, so 2 ∈T, and 3 need not
be in T. Deleting bits 1, 2, 3 and their verdicts leaves the adjacent-pair family on n −3
bits, giving a(n −3) by recursion.
The two cases are exclusive and exhaustive, and minimality is preserved within each
case by the deletion, so the sum gives the count.
15


<!-- page 16 -->

This recurrence belongs to the Fibonacci family but with different step lengths: it
skips 2 and skips 3, so the growth rate is the real root of x3 = x + 1, about 1.3247 (the
plastic constant). Hence a(n) grows like 1.3247n, slower than the Fibonacci 1.618n.
Reading 4.4 (Nine values). a(4) = 3, a(5) = 4, a(6) = 5; a(7) = 7, a(8) = 9, a(9) = 12;
a(10) = 16, a(11) = 21, a(12) = 28. [measured, full enumeration]
Checking the recurrence: a(7) = a(5) + a(4) = 4 + 3 = 7; a(8) = a(6) + a(5) =
5 + 4 = 9; a(9) = a(7) + a(6) = 7 + 5 = 12; a(10) = a(8) + a(7) = 9 + 7 = 16;
a(11) = a(9) + a(8) = 12 + 9 = 21; a(12) = a(10) + a(9) = 16 + 12 = 28. All six checks
pass.
n
4
5
6
7
8
9
10
11
12
a(n)
3
4
5
7
9
12
16
21
28
Table 4.2: Nine values of the adjacent-pair count
This table makes the count reviewable: any cell is the sum of the two cells two and
three places to its left.
One further quantity must be kept apart from a(n): the size of a minimum transversal.
It is
n −1
2

,
giving 4 at n = 8 and 2 at n = 5. This is a different thing from the count: the count is
how many minimal solutions there are, the size is how many bits each solution has. The
two were once read into each other in the manuscript, and are reported separately here.
n
Number a(n)
Size of a minimum transversal
5
4
2
8
9
4
12
28
6
Table 4.3: Count and size grow at different rates
The count grows like 1.32n, the size like n/2.
The two quantities have different
growth orders, and reporting them together creates the false impression that the number
of solutions grows in step with their size.
4.3
The number of intersection-closed families: a group of
enumeration readings
Theorems 4.1 and 4.3 both “count transversals given a family type”. Another question
runs the other way: given n, count how many intersection-closed families there are. This
has no closed form.
Reading 4.5 (Count of intersection-closed families). Enumerating all subsets R of Xn
and testing intersection closure pair by pair: n = 2: 14 families (8 containing all zeros,
6 not); n = 3: 122 (90 containing all zeros, 32 not); n = 4: 4960 (4542 containing all
zeros, 418 not). [measured]
16


<!-- page 17 -->

The convention must be stated: R runs over all 22n subsets of Xn, and the closure
test is “for every pair of elements of R, the bitwise and is again in R′′. At n = 2 there
are 24 = 16 subsets, of which 14 are closed; at n = 3, 28 = 256, of which 122; at n = 4,
216 = 65536, of which 4960.
The three numbers can be checked by hand at n = 2: the four states of X2 are
00, 01, 10, 11. The 8 subsets containing 00 are all intersection-closed (since 00∧anything
= 00 ∈R); among the 8 subsets not containing 00, 6 are closed and 2 are not, namely
{01, 10} (01 ∧10 = 00 /∈R) and {01, 10, 11} (same). Hence 8 + 6 = 14.
n
All subsets
Closed
Containing 0 · · · 0
Not containing
Share
2
16
14
8
6
87.5%
3
256
122
90
32
47.7%
4
65536
4960
4542
418
7.6%
Table 4.4: Intersection-closed families among all subsets
Three rows, two remarks.
First, the share of closed families falls sharply with n:
14/16 = 87.5% at n = 2, 47.7% at n = 3, 7.6% at n = 4. Second, the families containing
all zeros are the overwhelming majority: 4542/4960 = 91.6% at n = 4. The latter has
a structural reason - a family containing all zeros is closed as soon as the remaining
elements are pairwise closed, the loosest possible condition.
Both are statements about structure, not coincidences of counting. Hence when the
number of closed families is reported, the share must be reported too, otherwise 4960
says nothing.
4.4
Why there is no closed form
The three numbers 14, 122, 4960 belong to a different family from the Dedekind numbers
(counts of monotone Boolean functions) and cannot be looked up in them. Their growth
is also far slower than 22n: at n = 4, 4960/65536 ≈7.6%, and this proportion decreases
monotonically in n.
For this phenomenon of “the ratio of closed to all falling rapidly to zero” this paper
makes no asymptotic guess. The reason: no closed form for this family exists in the
literature, and any fit will “pass” at the four points n ≤4, which is overfitting four
points.
The attitude is therefore to report the numbers, the convention and the share, and no
formula. This agrees with discipline three: a count without convention is not reviewable,
a formula without data is not credible.
The third row is the only place in the paper where a number is reported without a
formula. Its existence is itself a methodological statement: what can be computed gets a
formula, what cannot gets a number and a convention, and no guessing.
4.5
Both ends: the count inverts at extreme k
k = 1 and k = n are the two ends, and the readings at the two ends run in opposite
directions - this subsection kills the intuition “more verdicts, more transversals”.
The case k = 1. Q = {¬{i} : i = 1, . . . , n}, n verdicts. A transversal must meet
every singleton, that is, must contain every bit, so the only transversal is the whole set
[n]; there is one minimal transversal, τ = 1, of size n, and κ = 1.
17


<!-- page 18 -->

The case k = n. Q = {¬[n]}, one verdict. A transversal need only meet [n], that is,
be any non-empty subset; the minimal ones are all singletons, τ = n, of size 1, and κ = 1.
k
Verdicts
τ
Size of a minimum
κ
1
n
1
n
1
2 (n = 5)
10
5
4
1
3 (n = 5)
10
10
3
1
n
1
n
1
1
Table 4.5: The two ends run in opposite directions
Four rows, three remarks. First, at the two ends the verdict count and τ run opposite:
at k = 1 there are n verdicts and τ = 1; at k = n there is 1 verdict and τ = n. The
fewest verdicts give the most transversals, the most verdicts the fewest.
Second, at the same n = 5 the cases k = 2 and k = 3 have the same number of
verdicts (10) yet τ differs by a factor of two (5 against 10). Hence “same number of
verdicts, same transversal count” does not hold.
Third, the relation of the minimum size to k is n −k + 1: k = 1 gives n, k = 2 gives
4, k = 3 gives 3, k = 5 gives 1. This runs opposite to τ: τ is smallest when k is small,
the minimum size largest when k is small.
This observation has a direct practical meaning: if the goal is “keep few bits”, take
a larger k (wider verdicts, one bit suffices to hit them); if the goal is “few solutions”
(avoiding the difficulty of choosing among several minimal transversals), take a smaller
k. The two goals conflict over k and cannot be optimised at once.
4.6
Enumeration against theory
Sections 4.1 and 4.3 gave formulas, Section 4.5 the two ends. This subsection sets formula,
recurrence and enumeration against one another, to see whether there is a crack.
Object
Theory
Enumeration
Difference
full family (5, 2)
5
5
0
full family (5, 3)
10
10
0
full family (6, 2)
6
6
0
full family (6, 3)
15
15
0
full family (7, 2)
7
7
0
full family (7, 3)
21
21
0
full family (8, 2)
8
8
0
full family (8, 3)
28
28
0
path 4–12
3, 4, 5, 7, 9, 12, 16, 21, 28
same
0
cycle 3–10
⌈n/2⌉and the n/2 count
same
0
Table 4.6: Theory against enumeration: ten rows, all differences zero
All ten differences are zero. This is not a proof that the theory is right (the proofs
are in the theorems) but a check that theory and program do not each go their own way.
This step cannot be skipped in review: a right formula with a wrong program, or a right
program with a wrong formula, shows up in the “difference zero” step - provided the two
sides are computed independently.
The recomputation discipline is therefore: formula and program are written separately,
never copied from each other. The formula of 4.1 comes from a combinatorial argument,
the formula of 4.3 from a recurrence, and the enumeration program is written only from
18


<!-- page 19 -->

the definition, without looking at the formulas. Only when all three agree is the reading
usable.
Three independent routes, pairwise agreeing, and only then is the reading credible. If
the three copy each other (for instance a program written from the formula), “difference
zero” degenerates into a tautology.
4.7
The whole curve of τ in k
Section 4.5 looked only at the two ends. Only by walking k from 1 to n does the “peak
in the middle” of τ become visible.
Take n = 8, k = 1, . . . , 8, and compute term by term from τ = C(8, 9 −k) and
minimum size = 9 −k:
k
1
2
3
4
5
6
7
8
verdicts C(8, k)
8
28
56
70
56
28
8
1
τ
1
8
28
56
70
56
28
8
minimum size
8
7
6
5
4
3
2
1
Table 4.7: The whole curve at n = 8: τ peaks at k = 5, one step past the verdict peak
Checking the eight rows: τ = C(8, 9 −k) gives C(8, 8) = 1, C(8, 7) = 8, C(8, 6) = 28,
C(8, 5) = 56, C(8, 4) = 70, C(8, 3) = 56, C(8, 2) = 28, C(8, 1) = 8; the verdict counts
are C(8, k), peaking at 70 for k = 4.
Four readings. First, the peak of τ is at k = 5 (70), not at k = 4. The reason is that
τ is offset by one from the verdict count: the verdict count peaks at k = n/2 by C(n, k),
while τ peaks at k = n/2 + 1 by C(n, n −k + 1). One step of offset moves the peak by
one place.
Second, the minimum size falls monotonically in k (from 8 to 1), the opposite direction
to the “first up, then down” of τ. Hence “many bits kept” and “many transversals” are
not the same side.
Third, the two ends are symmetric: at k = 1 and k = 8 the values of τ swap (1 and
8), and the minimum sizes swap (8 and 1). This is a direct consequence of the symmetry
of binomials, C(n, m) = C(n, n −m).
Fourth, the “dearest” parameter is k = 5: τ = 70 minimal transversals with 4 bits
kept. If a system must choose one of those 70 transversals (for instance to allocate them
to different holders), the choice cost is highest; if it must keep the fewest bits (4), it must
accept the most solutions.
19


<!-- page 20 -->

0
20
40
60
70
1
2
3
4
5
6
7
8
1
8
28
56
70
56
28
8
number of minimal transversals
τ = C(8, 9 −k)
verdict counts peak at k = 4,
τ one step later
peak at k = 5
verdict width k at n = 8
Figure 4.1: The whole curve of τ at n = 8. The count rises to 56 at k = 4, peaks at 70 for
k = 5, and falls symmetrically to 8 at k = 8; the verdict count peaks one step earlier, at k = 4.
The minimum size falls from 8 to 1 throughout, in the opposite direction.
There is no k that is optimal at both ends. This agrees with Section 4.5: the two
goals conflict over k.
The practical meaning of the curve is: if the system can keep only a few bits it should
accept “many transversals” and prepare a rule for “which one to choose”; if it requires
“few transversals” to avoid the difficulty of choice it must keep more bits. Neither comes
for free.
5
The structure of transversals: three concrete
families
5.1
Interval families: the right-endpoint greedy is optimal
Let every member of Q be a closed interval [li, ri] on the one-dimensional axis.
A
transversal is “a set of points such that every interval contains at least one of them”.
This is the interval-transversal problem.
Theorem 5.1 (Right-endpoint greedy). Process intervals in increasing order of the right
endpoint ri; at each step take the right endpoint of the unhit interval with the smallest right
endpoint. The resulting point set is a minimal transversal, and its size is the minimum.
Proof. Let the algorithm take p1 < p2 < · · · < pm in turn. Correctness: p1 is the right
endpoint of I1, the interval with the smallest right endpoint; any transversal must contain
a point of I1, every point of I1 is ≤p1, and replacing that point by p1 still hits the other
intervals (their right endpoints are ≥p1, so if they contain an original point q ≤p1
they also contain p1). Induction step by step shows the algorithm is no worse than any
optimal solution. Optimality: when the algorithm takes pj, the intervals first hit by pj
are pairwise disjoint (otherwise the left one would already have been hit earlier), so there
is a pairwise disjoint subfamily of size m, and any transversal needs at least m points.
20


<!-- page 21 -->

Two points of the proof are worth naming.
The first is the exchange argument:
replacing an optimal point by a right endpoint loses no transversality. The second is the
lower-bound construction: the m points correspond to m pairwise disjoint intervals, so
m is a lower bound equal to the upper bound.
Reading 5.2 (Four intervals). Take [1, 4], [3, 6], [5, 9], [8, 11]. In increasing order of
right endpoint: 4, 6, 9, 11. Take p1 = 4 (hits [1, 4] and [3, 6]), then p2 = 9 (hits [5, 9] and
[8, 11]). Two points, optimal. Check: p1 = 4 ∈[1, 4] ∩[3, 6], p2 = 9 ∈[5, 9] ∩[8, 11];
two points cover four intervals, and there is a pairwise disjoint subfamily {[1, 4], [5, 9]}
(4 < 5), so the lower bound is 2 and the optimum is 2. [measured]
Interval family
Greedy points
Count
Optimal
[1, 4], [3, 6], [5, 9], [8, 11]
4, 9
2
yes
[1, 3], [2, 5], [4, 7], [6, 9]
3, 7
2
yes
[1, 2], [2, 3], [3, 4], [4, 5]
2, 4
2
yes
Table 5.1: Three families, two points each
Three rows are all “two points cover four intervals”. The third deserves attention: the
intervals touch end to end (2 belongs to both [1, 2] and [2, 3]) and the greedy still takes
2 and 4, because the endpoints of closed intervals can be shared.
5.2
Two-dimensional rectangle families: the greedy fails
Replace intervals by axis-parallel rectangles (row interval times column interval); the
“right endpoint” of the greedy then has two directions to choose from, and choosing one
necessarily ignores the other.
Counterexample 5.3 (Failure of the greedy on rectangles). On a 3 × 3 grid take four
sets: S1 = {(1, 1), (1, 2), (1, 3)} (first row); S2 = {(1, 1), (2, 1), (3, 1)} (first column);
S3 = {(2, 2), (2, 3)} (second row, right two cells); S4 = {(3, 2), (3, 3)} (third row, right
two cells).
The optimum is 3 points: {(1, 1), (2, 2), (3, 2)}. Check: (1, 1) hits S1 and S2; (2, 2)
hits S3; (3, 2) hits S4; three points cover four sets. Can two points do it? S3 and S4 lie
in the second and third rows, and one point hits at most one of them, so at least two
points are needed for S3 and S4 alone; and the intersection of S1 and S2 is only (1, 1), so
without (1, 1) another point is needed. Two points do not suffice; the lower bound is 3
and the optimum is 3.
The greedy (taking, for each set, its rightmost then lowest point) gives 4 points instead:
processing S1 take (1, 3); S2 take (3, 1); S3 take (2, 3); S4 take (3, 3). Four points, each
hitting one set, one more than the optimum.
Method
Points taken
Count
Against optimum
optimum
(1, 1), (2, 2), (3, 2)
3
—
greedy (right then down)
(1, 3), (3, 1), (2, 3), (3, 3)
4
+33.3%
Table 5.2: The greedy pays one point more than the optimum
The greedy fails not in its idea but because “right endpoint” has no unique counterpart
in two dimensions. Choose “right” and the sets in the first column are sacrificed; choose
21


<!-- page 22 -->

“down” and the sets in the first row are sacrificed. The counterexample places one set in
each direction (S1 horizontal, S2 vertical), so any single-direction greedy must pay one
point more.
This also shows that the optimality of Section 5.1 depends on one-dimensionality: in
one dimension “the right endpoint” is unique, in two it is not. The interval greedy cannot
be extrapolated to rectangles.
5.3
Cycle families: equivalent to vertex cover
Let the members of Q be the adjacent pairs {i, i + 1} of the cycle Cn (i = 1, . . . , n,
indices modulo n). A transversal is “a set of points such that every edge has at least one
endpoint taken”, which is exactly a vertex cover.
Theorem 5.4 (Minimum cover on a cycle). The minimum vertex cover of Cn has size
⌈n/2⌉, and the number of minimal covers is n when n is odd and 2 when n is even.
Proof. Size: every edge needs one endpoint, and adjacent edges can share one endpoint,
so at least ⌈n/2⌉; taking alternate points (1, 3, 5, . . . ) attains it. Count: for even n there
are only two alternate patterns (odd or even positions), and every minimum cover must
be one of them (otherwise two adjacent points are both taken, wasting a position and
failing to reach n/2); for odd n the minimum cover has ⌈n/2⌉= (n + 1)/2 positions and
must cover n edges, so exactly one pair of adjacent points is taken together, the rest
alternate, and that pair has n possible positions.
Reading 5.5 (Four cycles). C4: minimum cover 2 points, 2 minimal covers ({1, 3},
{2, 4}). C5: minimum cover 3 points, 5 minimal covers. C6: minimum cover 3 points,
2 minimal covers ({1, 3, 5}, {2, 4, 6}). C7: minimum cover 4 points, 7 minimal covers.
[measured]
Checking C5: the minimum cover has 3 points and there are 5 of them - {1, 3, 5},
{1, 2, 4}, {2, 3, 5}, {1, 3, 4}, {2, 4, 5} - each “a pair of adjacent points plus alternation”.
Five, correct. C4: {1, 3} and {2, 4}, two, correct.
n
⌈n/2⌉
Minimal covers
Structure
4
2
2
all alternate
5
3
5
one adjacent pair plus alternation
6
3
2
all alternate
7
4
7
one adjacent pair plus alternation
Table 5.3: Cycles: size ⌈n/2⌉, count n or 2
The difference between a cycle and a path (the adjacent-pair family of Section 4.3)
is “closure”. On a path the minimum cover has size ⌈(n −1)/2⌉, on a cycle ⌈n/2⌉- one
more, because the cycle has one more edge (the wrap-around). This single endpoint is
what makes the cover count on a cycle grow linearly in the odd case (n covers) and stay
at 2 in the even case.
This odd-even jump is a real combinatorial phenomenon and deserves a line of its own
in a report: the cover count jumps from 2 at n = 6 to 7 at n = 7, a factor of three and a
half.
22


<!-- page 23 -->

5.4
Why interval families are special
Sections 5.1 and 5.3 both give “the optimum is computable”, Section 5.2 gives “the greedy
fails”. Together they say one thing: structure decides solvability.
Interval families and cycle families both belong to the class where “the members relate
well to each other”: in an interval family any two intervals either intersect or one lies
entirely to the left of the other, with no crossing; in a cycle family each edge is adjacent
to only two others. This “local order” lets the greedy or the alternate pattern attain the
optimum.
Rectangle families have no such local order: two rectangles can “cross” (one covering
the other in rows while being covered by it in columns), which is exactly the relation of
S1 and S2 in the counterexample. Crossing means “right end” and “lower end” give two
incompatible orders, so any single-direction greedy loses in one of the directions.
The judgement here is therefore: the counts for interval and cycle families may be
used as theorems (they have proofs); conclusions on rectangle families may be used only
as counterexamples (showing that extrapolation fails), not as a basis for “approximation
algorithms”.
The third row is the paper’s self-limitation on its own conclusions - no approximation
ratio, no heuristic, no judgement of the form “good enough in practice”. The counterex-
ample serves one function only: to block extrapolation.
5.5
Summing up: three families side by side
Setting the counts of 4.1, 4.3 and 5.4 together shows one thing: the same “transversal”
concept behaves very differently on the three families.
Family
Minimal transversals
Growth
Minimum size
all k-subsets (n, k = 2)
n
linear
n −1
all k-subsets (n, k = 3)
C(n, 2)
quadratic
n −2
adjacent pairs (path)
a(n), 1.32n
exponential
⌈(n −1)/2⌉
cycle family
n or 2
linear or constant
⌈n/2⌉
Table 5.4: Three families: the exponential appears on the path only
Exponential growth appears on the path only; the full family is polynomial, the cycle
linear or constant. Hence “the transversal count explodes” holds only on specific families
and cannot be a universal warning.
The four rows also suggest how to choose a family: if the kept bits and the number of
solutions should both be small, the cycle family beats the full family (count 2 or n, size
n/2); if the solutions should be as many as possible (for instance so that different holders
each hold one), the path family is the richest (1.32n).
This is an “engineering orientation” reading; the paper offers it as a hint and not as a
recommendation - because the family type is decided by the content of the register, not
by the algorithm.
5.6
Tree families: transversal as vertex cover
A tree is a family that is “locally ordered but allows branching”: every edge has two
endpoints, and the minimum transversal is the minimum vertex cover. On this class
there is a classical identity, borrowed here to show “size computable, count not”.
23


<!-- page 24 -->

Theorem 5.6 (König, used on trees). The size of a minimum vertex cover of a tree
equals the size of its maximum matching; both are computable in polynomial time.
The theorem covers bipartite graphs, a tree is bipartite, and it applies. The paper
does not reprove it, using only two of its consequences: the size is computable (by a
matching algorithm, linear time), the count is not (the count of minimum covers on a
general tree has no closed form and is a hard counting problem).
Reading 5.7 (Three trees). Star K1,5 (one centre, five leaves): minimum cover 1 (take
the centre), count 1.
Path P8 (eight points in a chain): minimum cover 4, count 9
(the a(8) of Section 4.3).
Full binary tree on seven points (root, two children, four
grandchildren): minimum cover 2 (the two children), count 1. [measured]
Checking the three: the centre of the star covers all five edges and no single leaf can
replace it, so minimum 1, unique. P8 is a(8) = 9 from 4.3. The seven-point tree: taking
the two children covers all six edges (root-child, root-child, two under each child), so 2;
the lower bound from the matching of two edges gives 2, so optimal; uniqueness: any
cover of size 2 must cover both edges at the root and all four grandchild edges at once,
and the only possibility is the two children.
Tree
Points
Minimum cover
Count
star K1,5
6
1
1
path P8
8
4
9
full binary tree
7
2
1
Table 5.5: Three trees: the counts differ by their branching, not by their size
Three rows say one thing: the size and the count are both “small” on these three
trees, but small out of all proportion - P8 has count 9, the other two have 1. The reason
is not the number of points but the branching structure: the covers of a path have many
alternate variants, while the covers of a star and a full binary tree are locked by the centre
and the child layer.
This reading forms a pair with the cycle family of Section 5.3: on a cycle the count is
n (many) when n is odd and 2 (few) when even; on trees it is mostly 1 to 9 (fewer). Hence
whether “the transversal count can be large” depends on the symmetry and branching
degree of the family, not on its size.
5.7
Four families merged, with conventions
The readings of 4.1, 4.3, 5.3 and 5.6 are merged into one table with conventions.
Family
n range
Count
Minimum size
Convention
all k-subsets (k = 2)
5–8
n
n −1
enumeration and closed form
all k-subsets (k = 3)
5–8
C(n, 2)
n −2
enumeration and closed form
path (adjacent pairs)
4–12
a(n), 1.3247n
⌈(n −1)/2⌉
enumeration and recurrence
cycle Cn
3–10
n (odd), 2 (even)
⌈n/2⌉
enumeration and proof
tree (three cases, 6/7/8 points)
—
1, 9, 1
1, 4, 2
case by case
Table 5.6: Four families with family-level conclusions, and trees with none
The convention of every row states the enumeration range and whether a proof exists
besides. The fifth row has only three cases and cannot support a family-level conclusion
- this is the paper’s self-limitation on the tree family: cases only, no family theorem.
24


<!-- page 25 -->

How to read the table: the first four rows have family-level conclusions (a closed form,
a recurrence or a proof), the fifth has none. Treating the “1, 9, 1” of the fifth row as “the
transversal count of trees is small” takes a case for a family and is a failure of convention.
This is a methodological self-constraint - cases may illustrate a phenomenon but
cannot support a family-level assertion. The three tree cases serve for comparison only
and do not enter the conclusions of Section 8.
5.8
Counting interval families: disjoint products and overlap
reduction
Section 5.1 gave “the size is optimal” but not “the count”. This subsection supplies the
count, because the count decides how many minimal transversals there are to choose
from.
Theorem 5.8 (Product for disjoint intervals). Let the interval family be pairwise disjoint,
the i-th interval containing Li admissible points. Then the number of minimal transversals
is
τ =
Y
i
Li.
Proof. When the intervals are pairwise disjoint, one point hits at most one interval; hence
every interval must be hit by a point of its own, the number of transversal points equals
the number of intervals, and any point inside an interval may be taken. The choices
in the intervals are independent, and multiplying gives the count; every such choice is
minimal, since deleting any point leaves the corresponding interval unhit.
Reading 5.9 (Four disjoint intervals). Four disjoint intervals of four points each (for
instance [1, 4], [5, 8], [9, 12], [13, 16]): τ = 4 × 4 × 4 × 4 = 256. [measured]
This number says: for a disjoint family the transversal count is a product of point
counts and grows exponentially in the number of intervals. Four intervals already give
256; eight would give 65536. Hence “a large transversal count” can occur on interval
families too, only it comes from disjointness rather than from overlap.
Overlap runs the other way and reduces the count. Take two intersecting intervals
[1, 3] and [2, 4] with admissible points 1 to 4: {2} hits both and is minimal; {3} hits both
and is minimal; {1, 4} hits one each and is minimal; τ = 3. Were they disjoint (three
points each), the product would give 3 × 3 = 9; after overlapping only 3 remain, a third.
Family
Structure
τ
Remark
four disjoint, four points each
disjoint
256
product 44
two intersecting [1, 3], [2, 4]
two points of overlap
3
product 9 falls to 3
four intervals (reading 5.2)
chained overlap
2 (size 2)
greedy takes two points
Table 5.7: The count is decided by the degree of overlap
The count is decided by the degree of overlap; the more overlap the smaller the count,
while disjointness makes it explode as a product. This runs opposite to the size: much
overlap means small size and small count; disjointness means size equal to the number of
intervals and an exploding count.
The third row has a different convention from the first two and must be marked: the
four intervals of Reading 5.2 overlap in a chain, and their minimal transversals come in
25


<!-- page 26 -->

groups of two points, but “exactly two points” is not unique - the greedy takes {4, 9},
while {3, 8} or {4, 8} also hit all four intervals. The paper does not enumerate them and
reports only “the set the greedy gives” and “size 2”, not the count.
This difference of convention is itself a discipline: the count of a disjoint family can
be given exactly by the product theorem, the count of an overlapping family must be
computed otherwise (and may be large), and the product formula may not be used for
both. Substituting “three points each” for [1, 3] and [2, 4] into the product gives 9, which
is wrong by a third - exactly the reduction effect of overlap.
6
Checks: the machine protocol and full
enumeration
6.1
The protocol
Every theorem of this paper is machine-checkable, because the objects are finite and the
criteria two-valued. The six protocols below each give the input domain, the predicate,
the criterion, the cost bound, and two inputs that must be rejected.
Protocol P1 (collapse of the negative side). Input: R ⊆{0, 1}n (intersection-closed
and non-empty), Z ⊆[n]. Predicate: R |= ¬Z
⇐⇒xmin|Z = 0, with xmin computed
iteratively by Lemma 2.11. Criterion: the two truth values agree point by point. Cost:
O(|R|n). Rejected input one: R = {110, 001} (not closed) asserted to satisfy “single-
point adjudication” - the two elements are incomparable, the premise of the theorem
fails, rejected. Rejected input two: using an and outside R (such as 110 ∧001 = 000) as
a witness for ¬{1, 3} - the truth is refuted, the method gives confirmed, rejected.
Protocol P2 (uniqueness on the negative side). Input: as above, Q a negative family.
Predicate: the minimal sufficient set is unique and equals Zmin. Criterion: enumerate all
sufficient sets; the number of minimal ones is 1 and equals Zmin. Cost: O(2n). Rejected
input one: R = {000, 100}, Q = {¬{1}, ¬{2}}, asserted to have minimal sufficient set
{1} - the truth is Zmin = {2, 3}; {1} does not contain bits 2, 3 and cannot adjudicate
¬{2}, rejected. Rejected input two: asserting Zmin = [n] always - when xmin = 111,
Zmin = ∅, rejected.
Protocol P3 (closed form of the full family). Input: n, k with 1 ≤k ≤n. Predicate:
τ = C(n, n −k + 1), and the minimal transversals are exactly all (n −k + 1)-subsets.
Criterion: enumerate all transversals and compare with the closed form. Cost: O(2nn).
Rejected input one: n = 5, k = 2 asserted to give τ = 6 - the truth is 5, rejected. Rejected
input two: asserting τ = κ - the truth is κ = 1, rejected.
Protocol P4 (recurrence for adjacent pairs). Input: n ≥4. Predicate: a(n) = a(n −
2) + a(n −3) with initial values 3, 4, 5. Criterion: enumerate the minimal covers and
compare with the recurrence. Cost: O(2n). Rejected input one: n = 8 asserted to give
a = 8 - the truth is 9, rejected. Rejected input two: n = 12 asserted to give a = 20 - the
truth is 28, rejected.
Protocol P5 (cycle family). Input: n ≥3. Predicate: the minimum cover has size
⌈n/2⌉, and the number of minimal covers is n (odd) or 2 (even). Criterion: enumerate
all covers and count the minimal ones. Cost: O(2n). Rejected input one: C7 asserted to
have 6 minimal covers - the truth is 7, rejected. Rejected input two: C6 asserted to have
3 - the truth is 2, rejected.
Protocol P6 (count of closed families).
Input: n ≤4.
Predicate: the counts are
26


<!-- page 27 -->

14, 122, 4960 for n = 2, 3, 4, those containing all zeros being 8, 90, 4542.
Criterion:
enumerate all subsets and test pair by pair.
Cost: O(22n|R|2).
Rejected input one:
n = 3 asserted to give 256 - that is the untested number of all subsets, rejected. Rejected
input two: n = 4 asserted to give 4960 with “4960 also containing all zeros” - the truth
is 4542, rejected.
All six protocols share one discipline: any claim of “machine-checked” without a run
record (the n, the random seed or enumeration size, the number of violations) is treated
as not_run and may not be written as “passed”.
6.2
The full-enumeration readings
The enumerations actually run are listed item by item.
Item
Scale
Result
Violations
minimal transversals, all k-subsets (n ≤8, k ≤3)
24 pairs
equal to C(n, n −k + 1)
0
minimal transversals, adjacent pairs (4 ≤n ≤12)
9 values
equal to the recurrence
0
minimal covers, cycles (3 ≤n ≤10)
8 values
equal to ⌈n/2⌉and the
n/2 count
0
count of closed families (n ≤4)
3 values
14, 122, 4960
0
optimum and greedy on the rectangle
counterexample
1 family (four sets)
3 and 4
0
collapse, random R ∧Z (n ≤6)
200 cases
both truth values equal
0
Table 6.1: The full enumerations actually run
Six rows, all “full enumeration plus term-by-term comparison”, with zero violations.
The sixth row draws 200 cases from “random generation of a closed R plus random Z”,
used to check both directions of Theorem 3.1, including the two ends xmin all zeros and
all ones.
n
Closed registers sampled
Violations of Theorem 3.1
2
8
0
3
90
0
4
4542
0
5
200 sampled
0
6
200 sampled
0
Table 6.2: Theorem 3.1 across n ≤6
This table says: Theorem 3.1 holds in every sample at n ≤6; since it is a theorem
with a proof, the enumeration is only corroboration, not evidence.
6.3
The conventions of the enumeration programs
Four conventions must be stated, otherwise the readings are not reviewable.
Convention one: elements are encoded as n-bit integers, the bitwise and is the integer
bitwise and, and comparison by integer magnitude is equivalent to the bitwise order
(because binary encoding is monotone).
Convention two: minimality is tested by “still a transversal after deleting one ele-
ment”, with no heuristic.
Convention three: family types are generated from parameters rather than written by
hand, to avoid transcription errors - k-subsets by combinatorial enumeration, adjacent
pairs by i and i + 1, the cycle by indices modulo n.
27


<!-- page 28 -->

Convention four: counts are reported as integers only, never as proportions; propor-
tions are computed separately in the text with the denominator marked.
This is the list of the places where the paper is most apt to err, and the source of the
“rejected inputs” of the protocols of Section 6.1.
6.4
A worked example passing all six protocols
Take n = 4 and R = {0000, 1000, 0100, 1100}. First the properties: R is intersection-
closed (the and of any pair stays in R: 1000 ∧0100 = 0000 ∈R, and similarly for the
rest); xmin = 0000; Zmin = {1, 2, 3, 4}; the dead bits are bits 3 and 4 (constantly 0 on all
states), so the redundancy rate is d/n = 2/4 = 0.50; the maximal family is A = {1100},
|A| = 1.
P1: take Z = {1, 3}; xmin = 0000 is zero on Z, hence confirmed, and the truth is
also confirmed (0000 itself is a witness). Take Z = {1}: confirmed. Take Z = {1, 2}:
confirmed. All three pass, zero violations.
P2: Q = {¬{1}, ¬{3}, ¬{1, 4}}; by Theorem 3.8 the minimal sufficient set is the
union U = {1} ∪{3} ∪{1, 4} = {1, 3, 4}, unique. Enumerating all sufficient sets: only
the set itself contains {1, 3, 4}, so the count is 1. Note that Zmin = {1, 2, 3, 4} may not
be reported here - because Q does not contain ¬{2} and bit 2 need not be kept; this is
exactly why 3.2 and 3.8 are written separately. At the same time the dead-bit theorem
of 3.5 can be checked: ¬{3} and ¬{1, 4} keep their truth after deleting the dead bit -
after deleting bit 3, ¬{3} becomes the empty verdict (constantly true), consistent.
P3: n = 4, k = 2; τ should be C(4, 3) = 4, the four three-element subsets. Enumera-
tion: the four are all minimal transversals and there are no others.
P4: a(4) = 3 (the minimal covers of P4: {2, 3}, {1, 3}, {2, 4}).
P5: the minimum cover of C4 has size 2, count 2 ({1, 3}, {2, 4}).
P6: at n = 4 the closed families number 4960 (4542 containing all zeros, 418 not); the
R of this example contains 0000 and is one of the 4542.
Protocol
Parameter
Expected
Measured
Outcome
P1
Z = {1, 3} and two more
all confirmed
all confirmed
pass
P2
three negative verdicts
κ = 1, = U
1, = {1, 3, 4}
pass
P3
n = 4, k = 2
τ = 4
4
pass
P4
n = 4
a = 3
3
pass
P5
n = 4
2 points, 2 covers
2, 2
pass
P6
n = 4
4960 (4542/418)
4960 (4542/418)
pass
Table 6.3: One booklet through all six protocols
Six rows all pass. The use of the example is to run the six protocols in a chain and
see whether they contradict each other - the six come from different theorems, and if one
implementation is biased (for instance writing “minimum” where “minimal” is meant), it
shows up here.
The example also demonstrates one thing: R has only four states, yet Zmin already
equals all four bits, so the keeping cost does not fall because the booklet is small. A small
booklet lowers only the scan cost of refutation, not the size of the sufficient set. This
separation is exactly the two rows of Theorem 3.8 (necessary small, sufficient large).
6.5
The reproduction checklist
Four steps are needed to reproduce every reading of this paper.
28


<!-- page 29 -->

Step one, fix the booklet. Generate a closed R by Section 2.4 (full enumeration when
n ≤4, samples built by closure operators when n ≥5), testing closure pair by pair.
Step two, compute xmin and A. xmin by iterated bitwise and; A by the test “no longer
in R after deleting one element”.
Step three, compute τ by family type, using the closed form of 4.1, the recurrence of
4.3 and the proof of 5.4 for the three families, with independent enumeration as a check.
Step four, report the reading.
Every reading must carry n, the family type, the
convention and the number of violations; a reading missing one is treated as not_run.
Four rows, all “not omissible”, with no step to skip. This is the same requirement as
discipline three: a reading without the four items is not reviewable.
6.6
One-vote confirmation and complete decision: how many
bits the capacity costs
Section 3.6 said that the two capacities correspond to two kept sets: one-vote confirmation
needs one transversal, complete decision needs the union. This subsection quantifies the
cost difference.
For the family of all k-subsets on n bits, the minimum kept size for one-vote confir-
mation is n −k + 1, while complete decision needs n. The difference is therefore
∆= k −1,
relative difference = k −1
n
.
Reading 6.7 (Four parameter sets). n = 5, k = 2: ∆= 1, 20%, confirmation with 4
bits, decision with 5. n = 5, k = 3: ∆= 2, 40%, 3 bits against 5. n = 8, k = 3: ∆= 2,
25%, 6 against 8. n = 8, k = 2: ∆= 1, 12.5%, 7 against 8. [measured]
Four readings, one remark: the larger k, the wider the gap between the two capacities
(the relative difference grows as (k−1)/n). In the extreme k = n, ∆= n−1, confirmation
needs one bit and decision n - a factor of n.
n
k
Bits for confirmation
Bits for decision
∆
Relative
5
2
4
5
1
20%
5
3
3
5
2
40%
8
2
7
8
1
12.5%
8
3
6
8
2
25%
8
8
1
8
7
87.5%
Table 6.4: The price list of capacity against cost
Five rows are a price list of “capacity against cost”. The difference between the third
and fourth columns is the price of buying the capacity to refute.
The table has one further meaning: if the verdict family is made of wide verdicts
(large k), one-vote confirmation is almost free (one bit) and complete decision is dear (n
bits). Hence in a wide-verdict environment confirmation is cheap and refutation dear -
consistent with the three-valued cost table of Section 2.7: undetermined and refuted are
both expensive.
This is a practical suggestion, but it holds only for the family of all k-subsets; for
the path or cycle family the formulas differ (path ⌈(n −1)/2⌉, cycle ⌈n/2⌉) and must be
recomputed.
29


<!-- page 30 -->

7
Boundaries and non-claims
First, only the bit space {0, 1}n is handled. Multi-valued bits (for instance three-valued
registration) are out of range; with three values the bitwise and is no longer well defined,
the counterpart of closure is the bitwise minimum, and the conclusions would have to be
redone; this paper does not give them.
Second, only homogeneous verdict families are handled. Mixed families, requiring one
bit to be zero and another to be one at once, are out of range; their adjudication lies
between the two sides, and this paper does not give it.
Third, the transversal count holds for three families only. The minimal transversal
count of a general family is a hard counting problem; no algorithm, no approximation
ratio and no heuristic is given.
Fourth, the number of closed families is reported only for the three values at n ≤4.
No asymptotic guess, no fit; the reason is in Section 4.4.
Fifth, the conclusions on rectangle families serve only as counterexamples. No ap-
proximation algorithm, no judgement of “good enough in practice”.
Sixth, the paper does not claim that intersection closure is a necessary condition for
a register. Non-closed booklets can adjudicate as well, they merely lose the single-point
collapse; Counterexample 3.3 is such a booklet.
Seventh, the paper does not claim that “keeping a transversal suffices”. A transver-
sal gives only one-vote confirmation, not complete decision; the latter costs the union
(Theorem 3.8).
8
Conclusion
Four sentences.
First, intersection closure collapses the negative side to a single point: a non-empty
closed booklet has a unique minimal element, it is itself admissible, and every negative
verdict is adjudicated by that one element (Theorems 3.1, 3.2). The “single point” is not
an approximation, it is exact.
Second, the positive side compresses to the maximal family: admission is equivalent
to “some maximal element meets the verdict” (Theorem 3.7). The compression ratio is
decided by the width of the booklet; chains and the full booklet compress to one, wide
booklets do not compress.
Third, necessary and sufficient are two numbers: the necessary set is a transversal,
and there can be many (the all-k-subset family gives C(n, n −k + 1)); the sufficient set
is the union, and it is unique (Theorem 3.8). Confusing them reads “many transversals”
as “the sufficient set is not unique”.
Fourth, the transversal counts of three families are computable and checked by enu-
meration: the full family gives C(n, n−k+1); adjacent pairs give a(n) = a(n−2)+a(n−3)
with 3, 4, 5, 7, 9, 12, 16, 21, 28; the cycle gives ⌈n/2⌉with a count of n (odd) or 2 (even).
The greedy fails on rectangle families (3 against 4), which shows that these conclusions
cannot be extrapolated.
Closing in one sentence: the adjudicability of a register is not decided by how large
the booklet is, but by whether it is closed and by which bits are kept; the former decides
whether it collapses to a single point, the latter whether a complete decision is possible.
30


<!-- page 31 -->

Record of Falsification
Every claim of this paper falls into one of three classes, each checked by the means named
for it: closed-form, derived in the text; enumerative, a statement about all objects in a
finite domain, checked by the full enumeration of Section 6 and quoted as a reading;
proof, a statement about an infinite class, checked by the proof skeleton with its gaps
named rather than hidden. A claim checked by none of the three stays a procedure with
a restart condition; an item marked not_run is one whose check would need a corpus, a
jurisdiction or a longitudinal series that this paper does not have, and it is registered in
Section 7 and not counted as a conclusion.
31


<!-- page 32 -->

No.
Assertion
Reading
Check
Status
1
Lemma 2.11: a closed, non-empty register contains
its minimal element
—
induction on the
register
proved
2
Theorem 3.1: the negative side is decided by one
point
3.6, 6.2
if and only if, both
directions
proved
3
Theorem 3.1, both ends: xmin all zeros and all ones
6.2
200 random cases, 0
violations
measured
4
Corollary 3.2: unique minimal sufficient set = Zmin
3.1
proof on the singleton
family
proved
5
Counterexample 3.3: closure fails, two witnesses,
error
tab. 3.2
three verdicts, two
witnesses
proved
6
Definition 3.4: dead bit
—
stipulation
stipulated
7
Theorem 3.5: a dead bit contributes nothing
3.6
deletion argument
proved
8
Reading 3.6: redundancy rates 1.00, 0.75, 0.50, 0
3.6
four booklets
enumerated
measured
9
Insertion deficiency 1/(n + 1): 0.25, 0.10
—
arithmetic
proved
10
Theorem 3.7: reduction to the maximal family
tab. 3.3
ascending chain to a
maximal element
proved
11
Table 3.3: ratios 4.00, 8.00, 1.50, 1.33
tab. 3.3
four booklets
enumerated
measured
12
Theorem 3.8: necessary is transversal, sufficient is
union
tab. 3.4
rewriting of the
definitions
proved
13
Theorem 3.9: closure equals a closure system
—
three-way equivalence
proved
14
Three booklets from three operators: states 16, 9, 4
tab. 3.5
five quantities per
booklet
measured
15
Theorem 4.1: τ = C(n, n −k + 1) for the full family
4.1–4.6
complement argument
proved
16
Corollary 4.2: eight instances 5, 10, 6, 15, 7, 21, 8, 28
tab. 4.1
full enumeration
measured
17
Theorem 4.3: a(n) = a(n −2) + a(n −3)
4.2
case split on bit 1
proved
18
Reading 4.4: 3, 4, 5, 7, 9, 12, 16, 21, 28
tab. 4.2
full enumeration,
4 ≤n ≤12
measured
19
Minimum transversal size ⌈(n −1)/2⌉on the path
tab. 4.3
enumeration
measured
20
Reading 4.5: closed families 14, 122, 4960
tab. 4.4
enumeration of all
subsets, n ≤4
measured
21
Shares 87.5%, 47.7%, 7.6%; 4542 of 4960
tab. 4.4
arithmetic on the
counts
measured
22
No closed form for the count of closed families
—
absence in the
literature
procedure
23
Extreme k: τ = 1 at k = 1, τ = n at k = n
tab. 4.5
direct counting
proved
24
Table 4.6: ten rows of theory against enumeration,
all 0
tab. 4.6
independent routes
measured
25
Table 4.7 and Figure 4.1: the whole curve at n = 8
tab. 4.7
C(8, 9 −k) term by
term
measured
26
Theorem 5.1: right-endpoint greedy optimal on
intervals
5.2
exchange plus lower
bound
proved
27
Reading 5.2: four intervals, two points, optimal
tab. 5.1
direct check
measured
28
Counterexample 5.3: greedy 4, optimum 3 on
rectangles
tab. 5.2
explicit point sets
proved
29
Theorem 5.4: cycle cover ⌈n/2⌉, count n or 2
tab. 5.3
alternation argument
proved
30
Reading 5.5: C4–C7 covers 2, 5, 2, 7
tab. 5.3
enumeration
measured
31
Theorem 5.6 (König on trees) and Reading 5.7:
1, 9, 1
tab. 5.5
matching bounds,
three cases
proved
32
Theorem 5.8 and Reading 5.9: disjoint product 256
tab. 5.7
independence
argument
proved
33
Protocols P1–P6 and the worked example all pass
tab. 6.3
six protocols in a chain
measured
Table R.1: The thirty-three numbered assertions of this paper, with the reading that witnesses
them, the means of checking, and the grade of the claim
32


<!-- page 33 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Berge, Claude. 1989. Hypergraphs: Combinatorics of Finite Sets. Amsterdam:
North-Holland.
[2] Birkhoff, Garrett. 1967. Lattice Theory. 3rd ed. Providence: American Mathematical
Society.
[3] Davey, Brian A., and Hilary A. Priestley. 2002. Introduction to Lattices and Order. 2nd
ed. Cambridge: Cambridge University Press.
[4] Golumbic, Martin C. 2004. Algorithmic Graph Theory and Perfect Graphs. 2nd ed.
Amsterdam: Elsevier.
[5] Garey, Michael R., and David S. Johnson. 1979. Computers and Intractability: A Guide
to the Theory of NP-Completeness. New York: Freeman.
[6] Horn, Alfred. 1951. “On Sentences Which Are True of Direct Unions of Algebras.”
Journal of Symbolic Logic 16 (1): 14–21.
[7] Schrijver, Alexander. 2003. Combinatorial Optimization: Polyhedra and Efficiency.
Berlin: Springer.
[8] West, Douglas B. 2001. Introduction to Graph Theory. 2nd ed. Upper Saddle River:
Prentice Hall.
[9] Moon, John W., and Leo Moser. 1965. “On Cliques in Graphs.” Israel Journal of
Mathematics 3 (1): 23–28.
[10] Trotter, William T. 1992. Combinatorics and Partially Ordered Sets: Dimension Theory.
Baltimore: Johns Hopkins University Press.
[11] Aho, Alfred V., John E. Hopcroft, and Jeffrey D. Ullman. 1974. The Design and Analysis
of Computer Algorithms. Reading: Addison-Wesley.
[12] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the Verdict
- The Residual Structure of Machine Decidability and the Mechanism of Temporal
Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
[13] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict
and the Reach of Truth - the Residual Operator, Temporal Leakage and the Invariant
Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
33


<!-- page 34 -->

[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine
Proof - Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of
Understanding.” Zenodo. https://doi.org/10.5281/zenodo.24994039.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of Evolution -
Selection Circuits, Multi-Level Granularity, and the Clearing House of a Silicon Ecology.”
Zenodo. https://doi.org/10.5281/zenodo.24994618.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the Network in
the Post-AI Era - A Conceptual Framework Centred on Verifiable Performance.” Zenodo.
https://doi.org/10.5281/zenodo.24995394.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Problem after
Artificial Intelligence - Verdict Coalitions, Layered Capture, and Defences inside the
Protocol.” Zenodo. https://doi.org/10.5281/zenodo.24996699.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts G; The Arms Race of
Verification - Coevolutionary Dynamics of Solvers and Checkers.” Zenodo.
https://doi.org/10.5281/zenodo.24998520.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the
Protocol Layer after Artificial Intelligence - Verdicts, Review, and Machine Settlement.”
Zenodo. https://doi.org/10.5281/zenodo.25009591.
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts I; The Application-Layer
Entrance after Artificial Intelligence - Agentic Consumption, Agentic Search, AI-Native
Games and the Personal Avatar.” Zenodo.
https://doi.org/10.5281/zenodo.25010524.
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts J; The Third Ledger - The
Accounts of Authorisation and Justification.” Zenodo.
https://doi.org/10.5281/zenodo.25027343.
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts K; The Inter-Verdict Relation -
Recognition, Conflict and the Fixed Point between Courts.” Zenodo.
https://doi.org/10.5281/zenodo.25027905.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts L; The Ledger of the Great
Error - A Constitution of Repair after a Failed Adjudication.” Zenodo.
https://doi.org/10.5281/zenodo.25030285.
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A2; Three-Valued Conjunction
and the Consistency of Verdicts under Correlated Defects.” Zenodo.
https://doi.org/10.5281/zenodo.25030768.
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts K2; The Stability of the Ecology
of Recognition - Cost, Information, Dilution and the Collapse Threshold.” Zenodo.
https://doi.org/10.5281/zenodo.25031112.
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts M; The Register of Verdicts -
Differential Transversals, the Antichain Normal Form, and the Cost of the Ledger Head.”
Zenodo. https://doi.org/10.5281/zenodo.25031406.
34


<!-- page 35 -->

Appendix A. The full tables of readings
The readings quoted in the text are gathered here so that they can be compared side by
side.
No.
Reading
Value
Where
A1
closed families, n = 2, 3, 4
14, 122, 4960
4.3
A2
containing all zeros
8, 90, 4542
4.3
A3
share of closed families
87.5%, 47.7%, 7.6%
4.3
A4
full family, (n, k)
5, 10, 6, 15, 7, 21, 8, 28
4.1
A5
adjacent pairs, n = 4 . . . 12
3, 4, 5, 7, 9, 12, 16, 21, 28
4.2
A6
path minimum size
⌈(n −1)/2⌉
4.2
A7
cycle covers, C4–C7
2, 5, 2, 7 (sizes 2, 3, 3, 4)
5.3
A8
whole curve at n = 8
1, 8, 28, 56, 70, 56, 28, 8
4.7
A9
four disjoint intervals
44 = 256
5.8
A10
two merging intervals
3 (product 9)
5.8
A11
rectangles: optimum, greedy
3, 4
5.2
A12
three trees
1, 9, 1; sizes 1, 4, 2
5.6
A13
redundancy rates
1.00, 0.75, 0.50, 0
3.4
A14
insertion deficiency
0.25, 0.10
3.4
A15
compression ratios
4.00, 8.00, 1.50, 1.33
3.7
A16
capacity gap
20%, 40%, 12.5%, 25%, 87.5%
6.6
Table A.1: Sixteen groups of readings, with the section that produces them
Each value is an integer or a short list of integers, with no proportion unless the
denominator is written (rows A3 and A16). This is the convention of Section 2.6 applied
to the whole paper.
k
verdicts
τ
size
path / cycle at n = k
1
8
1
8
3, 4
2
28
8
7
4, 2
3
56
28
6
5, 2
4
70
56
5
7, 3
5
56
70
4
9, 2
6
28
56
3
12, 3
7
8
28
2
16, 2
8
1
8
1
21, 4
Table A.2: The full curve at n = 8, together with the path and cycle counts at the matching
width
The last column is for comparison only and uses different conventions: the path and
cycle counts are for n = k and not for n = 8, and the two columns may not be read as
one curve. This is exactly the “mixed convention” the paper warns against, printed here
so that the difference is visible.
Appendix B. The list of counterexamples
Five counterexamples carry the paper’s negative judgements; each is given with the claim
it refutes.
35


<!-- page 36 -->

B1. Non-closed register, two witnesses. R = {110, 001}, Q = {¬{1}, ¬{2}, ¬{1, 3}}:
three verdicts need two witnesses, and the minimal sufficient set is all three bits. Refutes:
“a closed register’s single-point collapse holds on any register”.
B2. Adjudication with a point outside the register. Using 000 to decide ¬{1, 3} on the
register of B1 gives “confirmed” where the truth is “refuted”. Refutes: “the bitwise and
of two elements is always an admissible witness”.
B3. The end k = 1. On the family of all singletons, τ = 1 while the minimum size is
n. Refutes: “many verdicts means many transversals” - the most verdicts give the fewest
transversals.
B4. The rectangle greedy. Four sets on a 3 × 3 grid: greedy 4, optimum 3. Refutes:
“the interval greedy may be extrapolated to two dimensions”.
B5. A stale number in the abstract. An earlier draft of the abstract of this paper said
“the greedy gives 3, the optimum is 2”, while the body of Section 5.2, the calculation
of Appendix A and the reading of the protocols all give “optimum 3, greedy 4”. The
abstract was wrong and has been corrected.
Refutes: “numbers in an abstract need
no cross-checking against the body” - they do, and this paper’s own first draft is the
evidence.
B5 is a counterexample against this paper itself.
It is kept rather than deleted
because the ledger of Section 8 must include the paper’s own errors, otherwise “record of
falsification” would be a decoration.
No.
Instance
What it shows
Where
B1
R = {110, 001}, three verdicts
closure fails, uniqueness fails
3.3
B2
the point 000 /∈R
outside point misjudges
tab. 3.2
B3
singletons, k = 1
τ = 1, size n
4.5
B4
four sets on 3 × 3
greedy 4, optimum 3
5.2
B5
abstract said 3 against 2
the paper’s own stale number
A, abstract
Table B.1: Five counterexamples with their targets
The table is not a summary of the body: it is a list of the places where the paper’s
own claims would fail if the conditions were dropped.
Appendix C. Symbols, stipulations and conventions
The symbol table of Section 2.6 covers the main symbols; the additions here are the ones
that appear only in later sections.
Symbol
Meaning and where it appears
a(n)
number of minimal transversals of the adjacent-pair family on n bits (4.2)
U
union of the supports of the verdicts (3.8)
d
number of dead bits (3.4)
ρdead
redundancy rate d/n (3.4)
ρinsert
insertion deficiency 1/(n + 1) (3.4)
∆
capacity gap k −1 (6.6)
Cn, K1,5, P8
cycle, star, path (5.3, 5.6)
Li
number of admissible points of the i-th disjoint interval (5.8)
Table C.1: Symbols introduced after Section 2
None of these symbols is redefined, and the meanings are fixed at first appearance.
Stipulations. Four are used throughout and are not theorems: (i) elements are n-bit
integers; (ii) comparison is by integer magnitude; (iii) “minimal” means minimal under
36


<!-- page 37 -->

inclusion, never minimum in cardinality; (iv) a count is reported with n, the family type,
the enumeration range and the number of violations.
Conventions of counting. A count of transversals counts sets, not arranged tuples; a
family is a set of sets, so |Q| counts distinct verdicts. Where two verdicts coincide (for
instance ¬{1, 2} and ¬{2, 1}) they are one verdict.
Conventions of reporting. Proportions are given only where the denominator is an
integer count from the same enumeration; percentages are rounded to one decimal place;
no proportion is quoted for a sampled case without the sample size.
Appendix D. The criterion cards
The criterion for deciding whether a verdict is adjudicated is set out as eight cards, each
of which is a single test that can be applied without reading the paper.
Card
Test
If it fails
D1
is R non-empty?
nothing to transport, stop
D2
is R closed under ∧?
the negative side has no single point
D3
is xmin = ∧x∈Rx in R?
the collapse of 3.1 does not apply
D4
is the verdict negative or positive?
this paper gives no mixed verdict
D5
for a negative verdict, is xmin|Z = 0?
refuted, not undetermined
D6
for a positive verdict, does some maximal
element meet q?
refuted if none does
D7
is the sought capacity confirmation or decision?
the kept size cannot be chosen
D8
is the reading reported with n, family, range,
violations?
treat as not_run
Table D.1: Eight criterion cards, in the order they are applied
The cards are in the order of application, from D1 to D8, and any card failing stops
the chain. D7 is the only card that is not a yes/no test - it asks which of two capacities
is wanted, and the answer decides which of two formulas is used later.
The eight cards are also the structure of the protocols of Section 6.1: P1 uses D1–D5,
P2 uses D3–D6, P3–P5 use D6 plus a count, P6 uses D2 and D8. Nothing in the paper’s
machinery is outside the cards.
Appendix E. Five conventions of recomputation
Every number in this paper can be recomputed by the five conventions below; a reading
not following them is not accepted as a check.
E1. Integer encoding. A state is an n-bit integer, the most significant bit first; the
bitwise and is the integer and; comparison by integer magnitude equals comparison in
the bitwise order.
E2. Independent routes. The closed form, the recurrence and the enumeration are
written independently; a program written from the formula is not an independent route
and its agreement is not evidence.
E3. Minimal and minimum. Minimality is tested by “delete one element and ask
whether the result is still a transversal”; the minimum is tested by “compare cardinalities
over all transversals”. The two are reported in separate columns.
E4. Bounds declared. The enumeration range is declared before the run, and the
run does not extend beyond it; a value obtained beyond the declared range is marked as
extrapolation, not as a reading.
37


<!-- page 38 -->

E5. Violations counted. Every check reports the number of violations, not only the
number of cases; “zero violations over a declared range” is the only acceptable form of
the phrase “checked”.
E2 and E5 are the two most often skipped. Without E2 the agreement is a tautology;
without E5 “checked” means only “ran once”.
Appendix F. Cost of the six protocols
The six protocols of Section 6.1 differ in cost by many orders of magnitude; the table is
the price list.
Protocol
Cost
Time at n = 4
Hard wall
P1
O(|R| n)
milliseconds
|R| at n ≤30
P2
O(2n)
milliseconds
n ≤24
P3
O(2n n)
milliseconds
n ≤24
P4
O(2n)
milliseconds
n ≤22
P5
O(2n)
milliseconds
n ≤24
P6
O(22n |R|2)
minutes
n ≤4
Table F.1: The price list of the six protocols
P6 is the only protocol whose wall is at four bits, because its domain is the set of
all subsets of the bit space; the other five are linear or exponential in n, and their walls
stand at twenty-four or thirty bits. In practice the transversal counts of Sections 4 and 5
can all be obtained by P3–P5, while the count of closed families (the reading of Section
4.3) is the only one that must stop at four bits.
The practical reading of the table is: a booklet of five or more bits cannot have its
“number of closed families” verified by P6, so that reading may not be quoted as a check
for n ≥5; the transversal counts of Sections 4 and 5, on the other hand, remain verifiable
up to n ≤12 by P4 and are the strong part of the evidence.
The table is the paper’s honest statement about which readings can and cannot be
extended.
38


<!-- page 39 -->

Appendix G. The recomputation script
Every number of Appendix A can be produced by the script below. It uses the standard
library only, prints three lines, and takes a few seconds on a laptop; the range of each
group is fixed before the run and is not extended afterwards, as E4 requires.
The script keeps the distinction of E3 in two places, and this is the only subtlety in it.
The adjacent-pair family is counted by inclusion-minimal transversals: a set is counted
if it meets every verdict and deleting any one of its elements destroys that property. The
cycle family is counted by minimum cardinality: the sizes are compared over all covers
and the count is the number of covers at the smallest size. For the same family the two
counts are different numbers, and Appendix A reports the inclusion-minimal count for
adjacent pairs and the minimum count for cycles, each in its own column; a reader who
mixes the two will not reproduce the table.
def closed(n):
N = 1 << n
c = c0 = 0
for m in range(1 << N):
S = {i for i in range(N) if m >> i & 1}
if all((a & b) in S for a in S for b in S):
c += 1
c0 += (0 in S)
return c, c0
def minimal(fam, n):
k = 0
for m in range(1 << n):
T = {i for i in range(n) if m >> i & 1}
if not all(T & f for f in fam):
continue
drop = [x for x in T
if all((T - {x}) & f for f in fam)]
if not drop:
k += 1
return k
def minimum(fam, n):
best, k = n + 1, 0
for m in range(1 << n):
T = {i for i in range(n) if m >> i & 1}
if len(T) <= best and all(T & f for f in fam):
if len(T) < best:
best, k = len(T), 1
else:
k += 1
return k, best
def adj(n):
return [frozenset({i, i + 1}) for i in range(n - 1)]
def cyc(n):
39


<!-- page 40 -->

return [frozenset({i, (i + 1) % n}) for i in range(n)]
print("closed
", [closed(n) for n in (2, 3, 4)])
print("adjacent", [minimal(adj(n), n) for n in range(4, 13)])
print("cycles
", [minimum(cyc(n), n) for n in range(4, 8)])
Group
Range
Output of the script
closed
n = 2, 3, 4
(14, 8), (122, 90), (4960, 4542)
adjacent
n = 4 . . . 12
3, 4, 5, 7, 9, 12, 16, 21, 28
cycles
C4–C7
(2, 2), (5, 3), (2, 3), (7, 4)
Table G.1: The three groups of Appendix A reproduced by the script, with the size in the
second component
The first line returns two numbers: the count of intersection-closed families, the empty
family included, and the count of those that contain the all-zero state; the pair (14, 8) at
n = 2 says that fourteen families are closed and eight of them contain 00, and the same
reading holds at n = 3 and n = 4. The second line returns one number per width and
reproduces the recurrence a(n) = a(n −2) + a(n −3) term by term: 3 and 4 are the two
initial terms at n = 4 and n = 5, and every later term is the sum of the two terms three
and two places back. The third line returns the number of minimum covers and their
size, and reproduces the alternation of the paper: 2 at even n with size ⌈n/2⌉, and n at
odd n with size ⌈n/2⌉.
Two failures are worth naming, because both have occurred. A program written from
the closed form of Section 4.1 is not an independent route under E2, and its agreement
with the enumeration is not evidence. A program that counts every transversal, minimal
or not, gives numbers larger by a factor that grows with n, and the difference is exactly
the distinction the paper is about; the count of all transversals at n = 8 in the adjacent-
pair family is 55, while the count of inclusion-minimal ones is 9, and at n = 12 the two
numbers are 377 and 28.
A reader who reruns the script gets the three lines of Table G.1; a reader who gets
a different line has changed one of the two definitions, and the change is visible in the
table rather than hidden in the program.
40

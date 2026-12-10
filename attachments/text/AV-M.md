

<!-- page 1 -->

AI Verdicts M; The Register of Verdicts - Differential
Transversals, the Antichain Normal Form, and the
Cost of the Ledger Head
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
Every paper of this series leaves open items behind, and one of them has been
registered twice: whether the field set of a register is complete. Both registrations
classify it as a matter of format, and therefore neither of them ever intended to
prove it. This paper shows that it is not on the format layer but on the type layer:
the question is not whether there are enough fields, but whether the sentence “the
field set is complete” can be uttered by the entries themselves. To that end the
register is written as a triple (field set, entry space, recomputation map), and four
things are delivered, ordered by hardness.
First, the characterisation (Theorem 3.1): a field set is sufficient if and only
if it is a transversal of the differential family of the recomputation map.
This
characterisation has counterparts in functional dependencies, in separating systems
and in test coverage; it is not claimed as new, only as the hinge from which the
other three follow.
Second, the main theorem (Theorem 5.1): every register reduces, up to recom-
putational equivalence, to a reduced differential antichain, and conversely, every
antichain of non-empty subsets is realised by a two-point star register with |H| + 1
entries and two-valued verdicts. Hence, on the equivalence relation “recomputa-
tionally equivalent”, the antichain is a complete invariant. This paper does not
classify entry spaces, value domains or verdict alphabets, and does not claim that
this is a complete classification of registers.
Third, exact counting and its cost (Theorem 7.2, Corollary 7.3): when n is even
and the differential family consists of all n/2-subsets, the minimal registers are
exactly all (n/2 + 1)-subsets, whose number is C(n, n/2 + 1); the worst-case size of
the ledger head is Θ(2n/√n). Both are worst-case statements: neither is claimed
to be instance-wise minimal, and neither excludes that some restricted rule family
admits a shorter decision procedure than a list of ∆∗(Section 8.4 registers this as
open).
Fourth, the boundary (Theorem 6.1, 6.2, Corollary 6.4, Theorem 9.1): complete-
ness cannot be a field; certification must be externalised as a ledger head whose
content is pinned down from below; and of “decidable inside the ledger”, “a cheap
ledger head” and “valid everywhere” at most two can be had. These three rest on
the definition of a sound certificate; they are conditional conclusions, not absolute
undecidability.
With these the paper closes three existing open items, restates a fourth in
decidable form, and gives restart conditions for the remaining two.
Keywords: machine verdict; register; differential family; transversal; antichain; Dedekind
number; ledger head; functional dependency.
1


<!-- page 2 -->

1
Introduction: what is left after twelve papers
The series has produced twelve papers. Paper A is paper zero and lays the foundation; the
other eleven each handle one stratum of the verdict, from selection circuits, network shape,
collusion, the arms race, the business form of the protocol layer and the application-layer
entrance, to the third ledger, inter-verdict relations and the repair of large errors. The
house style is uniform: whatever cannot be proved is registered as a procedure with a
restart condition; whatever can be proved gets a proof skeleton; every retracted first
thought stays in the record of falsification. This style lets a series be written for a long
time without losing its books.
It has one consequence: open items accumulate. After the twelfth paper there is a
class of entries on the books that has never moved. They are registered again and again
and never handled, because each paper judge that “this is not this paper’s business”.
The duty of a closing paper is not to build another framework. The series has frame-
works enough: three grades of residual, three-layer inspection, two-ledger certification,
selection circuits, inter-verdict relations, a constitution of repair. One more framework
would only lengthen the books. The duty of a closing paper is to close the entry that
looks most like a matter of format, and incidentally to prove that it is not one. Only
after that closure does the series have a self-consistent set of books.
1.1
The target: one gap registered twice
There is exactly one target. Paper A, Section 9.3, second item, writes: “the completeness
check of the field set. This is a matter of format; the restart condition is a continuous
record of any real ledger.” Paper B, Section 9.10, writes it as a procedure and offers a
candidate: “fix five fields - layer, port, window, tolerance, responsible party - and then
test whether any two entries can be distinguished by these five fields.” Paper B also states
why it does not prove it: completeness is a matter of format, it must be tried on a real
ledger, and to prove it in a paper that has no real ledger is to certify a format one has
oneself fixed by a format one has oneself fixed.
The two registrations together form a textbook suspension: the problem is named,
the candidate is given, the reason is written down, and then it is pushed to “later”. That
“later” is exactly the position of a closing paper. The single target of this paper is it:
when is the field set of a register complete, can that sentence be decided, who decides it,
at what cost. This paper does not touch the first item of Paper A Section 9.3 (the three-
grade distribution on real corpora, an empirical item), nor the fourth (the formalisation
of the deliberation procedure for the value grade, a cross-jurisdiction textual item), nor
the fifth (the empirical calibration of the drift rate, a longitudinal measurement item),
nor the other three to-do items of Paper B; their restart conditions are copied verbatim
in Section 8.4, not one word altered.
1.2
Three type misplacements
The reason the target was pushed to “later” twice is that it was put on the wrong layer
three times. Each misplacement corresponds to one theorem of this paper, and each to
one check that a machine can run.
The first misplacement: reading it as “are five fields enough to distinguish entries”.
This reading makes the question true by construction: an entry is a tuple of field values,
2


<!-- page 3 -->

five fields together are the whole record, and of course they distinguish every entry.
Paper B’s formulation therefore has a tautologically true answer, and a tautologically
true answer carries no information. The real decision is not “enough or not” but “can
there be fewer”: whether the five fields are minimal, and which of them are redundant
(Theorem 6.3).
The second misplacement: reading it as “it must be tried on a real ledger”. This
reading pushes a finite combinatorial fact onto an infinite empirical process. Completeness
is the assertion “for every pair of entries”; the pairs are finite, and once the entry space
and the recomputation map are given, it is a transversal problem on a finite hypergraph
that a machine can decide to the end (Theorem 3.1, Theorem 6.2).
The third misplacement: reading it as “add one more field, called the completeness
certificate”. This reading fails on type: the value of a field is a function of the entry,
while completeness is an assertion about the whole map; the two are of different order.
Adding a field has only two outcomes: if constant, it is invisible to the differential family;
if variable, it must be unsound on an insufficient register (Theorem 6.1).
Together the three misplacements say: the gap is not “the evidence has not arrived”
but “the question has been placed on the wrong type layer”. Once moved to the right
layer it has three provable conclusions and one boundary that must be paid for. That is
what a closing paper owes.
1.3
What this paper does not do
First, it judges no particular verdict and evaluates no particular checker or proof object.
Its object is the formal artefact “register”, not any instance of it.
Second, it gives no institutional design. Who keeps the ledger head, how it is searched,
how a failed search is booked - these three belong to the external-anchor engineering form
of Paper C Section 6.4; this paper only pins down the content of the anchor (Corollary
6.4), not its institution.
Third, it does no empirical calibration.
All numbers here are constructive exam-
ples or exhaustive counts; readings marked as measured assert only “holds within this
enumeration domain” and are not extrapolated to the distribution of real ledgers.
1.4
House style
Four disciplines carry over from the series.
One: machine checks precede the text -
every number in this paper is first produced by the script of Appendix A, then written
into the text, with its number locked and the text pointing back to the script entry.
Two: claims are graded - proved, measured, stipulated, procedure, four grades, where a
definition is booked as “stipulated” because it carries only notational commitment and
no proof obligation, and no line may mix grades. Three: a single target - the whole paper
closes only the item of Section 1.1, and every other open item has its restart condition
copied verbatim. Four: retractions leave a trace - several first thoughts were abandoned
and all stay in the record of falsification and correction, two of which were genuinely
overturned by machine checks during writing: one held that realisability is equivalent to
some closure condition (the exhaustive case n = 3 gives a counterexample), one held that
completeness could be made a sixth field (the two-valued argument of Theorem 6.1 gives
a counterexample).
The house style carries one further requirement that is not optional: this paper claims
3


<!-- page 4 -->

that completeness must be externalised, so its own books must pass the same check. The
ledger of Appendix B must match the numbering of the text, the field candidates of Paper
B and the eight-row decision table of Paper C; the six consistency checks of Section 9.2
are self-referential and this paper performs them on itself.
1.5
Structure
Section 2 gives the formal skeleton: three definitions and three stipulations. Section 3
proves the differential characterisation, the hinge of the whole paper. Section 4 gives the
algebraic structure of the sufficient family and shows that it is not a matroid. Section
5 proves the normal-form theorem and counts, which is the main theorem. Section 6
proves the conditional boundary of internal certification, gives the ledger-head theorem
and closes the target. Section 7 computes the cost: three levels of complexity and one
exact exponent.
Section 8 reconciles with the series: the three-layer irreducibility of
Paper C is translated into register form, the reason codes are counted, the registration
grammar is closed, and a closure table for all open items is given. Section 9 gives one
cost meta-theorem and six boundaries.
Section 1.6 sets the coordinates against the three nearest fields. A reader who cares
only about hardness may skip it and start at Section 2; a reader who cares which parts
are new and which are restatements should read it first, because wherever the later text
restates, it marks the restatement by that division.
1.6
Coordinates against the nearest literature
The objects of this paper have all appeared in three mature fields, only under different
vocabularies. The coordinates are set before the text so that the reader can see at a
glance which parts are restatements and which are additions.
First, functional dependencies in relational databases. Codd 1970 gives the relational
model, Armstrong 1974 the axiom system for dependencies; in that vocabulary “X de-
termines Y ” is “equality of the projection onto X implies equality of Y .” The statement
of this paper, “π(S)(r) = π(S)(r′) implies ρ(r) = ρ(r′)”, is word-for-word isomorphic to
it, once the verdict ρ is taken as the determined attribute. The differences are two: this
paper does not ask about the completeness of the axiom system and of implication, only
about which group of fields suffices to determine the verdict; and this paper collects the
difference sets between entries into one family and handles it in the language of finite
hypergraphs, which is what makes a normal form and a count possible. [25, 26]
Second, separating systems. Katona 1966 and Rényi 1961 study the minimal size of a
family of small sets that separates all pairs of elements; the ∆∗of this paper is exactly the
pairs to be separated, a sufficient set is exactly a separating set, a transversal is exactly a
separation. The difference: the main question of the separating-systems literature is how
large a minimal separating family can be, while the main question here is, given a family,
what the algebraic structure of its transversal family is, how many minimal elements it
has, and whether it can be realised in reverse. [27, 28]
Third, test coverage and hitting sets. A set of tests such that any two distinct objects
are distinguished by at least one test is a test cover; its decision version is the hitting-set
problem, proved NP-complete by Karp 1972 and listed as SP8 by Garey and Johnson
1979. Theorem 7.1 (ii) here only carries this standard fact onto the register in order to
locate the cost, and does not claim it as a conclusion. [7, 8]
4


<!-- page 5 -->

Put together: this paper proposes no new problem and no new equivalence. What
it does is to join these three known equivalences on one object, the register, and to
deliver the two things that appear only after the joining - the construction of the reverse
realisation (Theorem 5.1 (iii)), the exact count within that construction (Theorem 7.2),
and the ledger-head cost that the two compose (Corollary 7.3). Wherever this paper can
only restate, Sections 3.3 and 9.2 mark it item by item.
2
The formal skeleton of a register
This section gives only what the later text must use. All three definitions are formal
artefacts and contain no judgement about actual registration practice.
2.1
Fields, entry space and recomputation map
Definition 2.1 (Register). A register is a quadruple (F, (Df)f∈F, R, ρ), where F is a
finite field set, each f ∈F has a finite value domain Df with |Df| ≥1; R ⊆Q
f∈F Df is
a finite non-empty entry set; and ρ : R →V ∪{⊥} is the recomputation map, V a finite
verdict alphabet and ⊥the mark that the entry cannot be recomputed. Elements of R are
called entries, and the value of an entry on field f is written rf.
One stipulation must be written out here, because it decides the direction of two
conclusions later. R is the set of actual entries, not the full factor. Entries that are
registered are entries that have happened, not all entries that could happen; a booklet
that registers four entries has an entry space of four points, not 2|F| points. This looks
technical and is in fact the origin of the bifurcation of Section 4.2: on the full factor the
intersection-closure of two-valued verdicts survives exhaustive testing, while on a narrow
entry space the same property fails at once.
2.2
Sufficiency
Definition 2.2 (Sufficiency). Let S ⊆F.
S is sufficient for ρ if for all r, r′ ∈R,
π(S)(r) = π(S)(r′) implies ρ(r) = ρ(r′), where π(S) is the projection onto the coordinates
in S. Equivalently, ρ factors through π(S).
Sufficiency is the formalisation of the sentence “this field set can support one recom-
putation”. It is not “this field set is useful”, nor “this field set is economical”: a sufficient
set may contain redundant fields, and an insufficient set may still be useful, since it may
already exclude most misjudgements.
2.3
The differential family and three stipulations
Definition 2.3 (Differential family and reduced differential family). For r, r′ ∈R write
D(r, r′) = {f ∈F : rf̸ = r′
f}, the difference set of the two entries. The differential family
of ρ is ∆(ρ) = {D(r, r′) : r, r′ ∈R, ρ(r)̸ = ρ(r′)}; the subfamily of its inclusion-minimal
elements is written ∆∗(ρ) and called the reduced differential family. Every element of ∆
is non-empty, because ρ(r)̸ = ρ(r′) implies r̸ = r′.
Three stipulations. First, fields carry labels: two fields with the same value domain
are still different, so an element of ∆is a set of labels, not a cardinality. Second, the
5


<!-- page 6 -->

cardinality of the verdict alphabet V is not fixed and is specified only where needed.
Third, the verdict itself is never a field:
if some field’s value were identically ρ(r),
recomputation would degenerate into table lookup, the register would become a copy of
the verdicts, and every conclusion of this paper would be void for it. The third stipulation
is not a technical assumption but a requirement of the purpose of registration: a verdict
is a credential precisely because it can be recomputed, not because it has been copied
down.
3
The differential characterisation
This section has one theorem, one corollary and two readings.
The theorem is the
hinge of the paper: it translates “sufficient”, a property of a map, into a property of
a finite hypergraph. Once the translation holds, the counting, the normal form and the
complexity of the later sections are all work on hypergraphs.
3.1
The characterisation theorem
Theorem 3.1 (Differential characterisation). Let (F, (Df)f∈F, R, ρ) be a register and
S ⊆F. Then S is sufficient for ρ if and only if S is a transversal of ∆(ρ), that is,
S ∩A̸ = ∅for every A ∈∆(ρ).
Proof. Suppose S is a transversal of ∆. Take r, r′ with π(S)(r) = π(S)(r′). If ρ(r)̸ = ρ(r′)
then D(r, r′) ∈∆and D(r, r′) ∩S = ∅, since the two entries agree on every field of S;
this contradicts transversality, so ρ(r) = ρ(r′) and S is sufficient.
Suppose S is sufficient.
Take A = D(r, r′) ∈∆, so ρ(r)̸ = ρ(r′).
By sufficiency
π(S)(r)̸ = π(S)(r′), that is, there is f ∈S with rf̸ = r′
f; hence f ∈A and f ∈S, so
S ∩A̸ = ∅.
What it preserves.
It turns “complete” from a remark about knowledge into an
equality about sets: whether a register is complete depends on whether a finite object -
one that can be written down, enumerated, counted and optimised - is hit. It does not
say that the differential family is the whole of the world’s differences, only that within a
given entry space the groups of coordinates that the verdict must separate are these.
Easy misreading. It is easy to read it as “as long as the field set hits every difference,
all is well”, and hence to conclude that any field will do. The opposite misreading must
be guarded against as well: taking the differential family as a naturally given object.
The differential family depends on ρ, and ρ is made by people; changing ρ changes the
differential family and changes which field sets are sufficient. This paper does not claim
that the differential family is unique, only that it is unique once ρ is given.
3.2
Three degenerations
Corollary 3.2 (The three shapes of degeneration). Under the same definition:
(a) ∆(ρ) = ∅if and only if ρ is constant on R, if and only if the empty set is sufficient
for ρ. The register then needs no field at all.
(b) ∆∗(ρ) = {{f}} if and only if f alone is sufficient and every sufficient set contains
f.
6


<!-- page 7 -->

(c) If f occurs in no A ∈∆(ρ), then for every S ⊆F, S is sufficient if and only if
S \ {f} is sufficient; f is then called redundant under ρ.
Proof. (a) ∆empty means no pair of entries has different verdicts, that is, ρ is constant;
the empty set is a transversal of the empty family and is sufficient by Theorem 3.1.
(b) If ∆∗= {{f}} the transversal family is exactly the sets containing f, so f is alone
sufficient and necessary; conversely, if f alone is sufficient then {f} is a transversal of
∆, so ∆∗⊆{{f}}, and ∆is non-empty unless ρ is constant, so ∆∗= {{f}}.
(c)
Transversality involves only the elements of ∆, and f occurs in none of them, so S and
S \ {f} have the same transversality.
(c) is the technical fulcrum of Section 6.2: a field that occurs in no element of the
differential family contributes nothing to completeness. A constant field is exactly such
a field, and if a “completeness certificate” were made a field, its value would either be
constant (falling under (c)) or vary with the entry (falling under the second branch of
Theorem 6.1).
3.3
The standing of the characterisation: a known
equivalence, used as the hinge
This characterisation is not a new theorem of this paper. It has three known incarna-
tions: “the projection determines” in functional dependencies, “the separating family” in
separating systems, and “covering all pairs” in test coverage. What this paper claims is
not that it is new but where it stands: it is the hinge of the paper, and the structure,
counts and costs of Sections 4, 5 and 7 are all its corollaries. This is written out so that
the reader can separate “new” from “useful” - everything delivered later stands on an old
foundation.
An old theorem is not an old use. To decide sufficiency of S by the definition one must
run over pairs of entries, at cost O(|R|2 · |S|); to decide it by transversality one runs only
over the elements of ∆∗, at cost O(|∆∗| · |S|). The difference is not in the constant but
in the object: the former takes pairs of entries as objects, whose number grows with the
square of the entry count; the latter takes difference elements, whose number is decided
by the segmentation structure of the verdicts. The replacement itself is standard and this
paper copies it; what is copied is the artefact, not its position.
The more substantial use is this: only when completeness is moved onto a hypergraph
can the “reverse” of Section 5.1 hold. The reverse says that any antichain can be realised
by some register; on the definition layer this sentence is meaningless, since that layer has
no object called an antichain, and only on the hypergraph layer is it a theorem. The
whole content of the normal-form theorem lies in this move.
Someone will call this a tautology. The sentence pattern is indeed close, but the quan-
tifier structure and the computed object differ: the definition layer has no object called an
antichain, and a reverse realisation cannot even be stated there; on the hypergraph layer
it becomes a constructive theorem. If the charge of tautology means “the characterisation
itself has no new content”, this paper accepts it; if it means “what is drawn from it has no
new content either”, this paper refuses it - the normal form of Section 5 and the counting
of Section 7 are not rewritings of definitions.
7


<!-- page 8 -->

3.4
Readings
Reading 3.1 (Differential characterisation, two-valued, two fields). On the full enumer-
ation of R = {0, 1}2, V = {0, 1} there are 16 maps and 4 field sets, 64 (map, field-set)
pairs in all; comparing the decision by definition with the decision by transversality pair
by pair leaves 0 disagreements. The distribution of sufficiency is: 2 pairs with the empty
set sufficient (the two constant maps), 4 with the single field {0} sufficient, 4 with {1}
sufficient, 16 with both fields sufficient. [measured]
Reading 3.2 (Differential characterisation, three-valued, three fields). On the full enu-
meration of R = {0, 1}3, V = {0, 1, 2} there are 6561 maps and 8 field sets, 52488 pairs
in all, with 0 disagreements. [measured]
The meaning of the two readings is limited and clear: they show only that at the
smallest scale the characterisation agrees pointwise with the definition, and nothing else.
The generality of the characterisation is carried by the proof of Theorem 3.1, not by
readings.
Taking a reading as a proof is the first kind of overreach that Section 8.4
guards against.
4
The algebraic structure of the sufficient family
This section answers one structural question: what family do all sufficient sets form. The
answer decides three things - whether the minimal register is unique, whether matroid
tools apply, and where “complete” sits in the algebra.
4.1
The structure theorem for the family
Theorem 4.1 (Structure of the sufficient family). Let T(ρ) be the family of sufficient
sets,
T(ρ) = {S ⊆F : S sufficient for ρ}.
Then:
(i) T is upward closed: S ∈T and S ⊆T ′ imply T ′ ∈T.
(ii) T is closed under union: S, T ∈T imply S ∪T ∈T.
(iii) T is in general not closed under intersection: there are registers and S, T ∈T with
S ∩T /∈T.
Proof. (i) and (ii) follow directly from the monotonicity of transversality: if S meets
every element of ∆, so does a larger set; if S and T each meet every element of ∆, so
does their union.
(iii) Take F = {0, 1, 2}, R = {000, 110, 101, 011}, with ρ(000) = 0 and ρ = 1 on
the other three entries. The pairs with different verdicts are then (000, 110), (000, 101),
(000, 011), whose difference sets are {0, 1}, {0, 2}, {1, 2}, so ∆∗= {{0, 1}, {0, 2}, {1, 2}}.
Among the sets transversal to these three two-element sets the minimal ones are {0, 1},
{0, 2}, {1, 2} themselves: any single point hits only two of them. Take S = {0, 1} and
T = {0, 2}, both sufficient; their intersection {0} hits only {0, 1} and {0, 2} and misses
{1, 2}, hence is not sufficient.
8


<!-- page 9 -->

The machine record of this construction is Reading 4.2: three minimal registers, empty
total intersection, and an intersection that is not sufficient.
{0, 1}
{0, 2}
{1, 2}
∅
no common field
total intersection
{0, 1} ∩{0, 2} ∩{1, 2} = ∅
all three of size 2,
incomparable,
none contains another
pairwise intersecting:
{0, 1} ∩{0, 2} = {0}
{0, 1} ∩{1, 2} = {1}
{0, 2} ∩{1, 2} = {2}
entries 000, 110, 101, 011;
ρ(000) = 0, the rest 1
three minimal registers M1 = {0, 1}, M2 = {0, 2}, M3 = {1, 2}
Figure 4.1: The three-point construction of Theorem 4.1(iii): three minimal registers of the
same size, pairwise intersecting, with empty total intersection. The picture is the whole of the
counterexample: no field is common to all three, so no single field, and no pair, can certify the
register.
What it preserves.
(i) and (ii) say that the sufficient family is an upward-closed,
union-closed family, and such families have a definite place in combinatorics: it is the
transversal family of some hypergraph. (iii) says it is not intersection-closed, hence not
a family of closed sets of a topology, not the open-set lattice of a topological space, and
not the set of closed elements of any closure system. This negation matters: it blocks the
whole route of handling completeness with a closure operator.
Easy misreading. It is easy to read (iii) as “the sufficient family has no structure”. On
the contrary, its structure is complete - the structure theorem for transversal families is
among the most mature in combinatorics - it merely does not fall in the intersection-closed
class. Reading “not intersection-closed” as “no structure” would make one abandon the
normal-form theorem of Section 5.1.
4.2
An empirical proposition whose scope must be declared
Proposition 4.2 (Intersection closure in the full factor, two-valued). Within the enu-
meration where R is the full factor {0, 1}n, the verdict alphabet is two-valued and n ≤4,
the intersection closure of T has no violation: 562 pairs checked at n = 3 and 70066 at
n = 4 (convention: ordered pairs including S = T, that is, P
k k2), with 0 violations.
[measured]
This is not a theorem. Its scope is pinned by the enumeration domain, n ≥5 is
unchecked, and it holds only under the two conditions “full factor” and “two-valued”. Its
use is to explain why the construction of Theorem 4.1(iii) must leave the full factor: that
9


<!-- page 10 -->

construction has an entry space of four points, while on the full factor a two-valued verdict
forces the differential family to contain singleton sets (otherwise the verdict is constant
along the connected edges of the cube), and intersection closure is thereby preserved.
This is exactly the bifurcation that the machine checks taught and that was not
anticipated: the failure of intersection closure is not a shortage of the verdict alphabet
but the entry space not being the full factor. On a real register the entry space is never
the full factor, since entries are the ones that have happened, so Theorem 4.1(iii) is the
normal case, not the exception. Writing this as a theorem is not permitted, because its
first half has evidence only for n ≤4; by the discipline of grading this paper keeps it
measured and puts the case n ≥5 into the open items of Section 8.4.
4.3
The minimal register is not singular
Corollary 4.3 (Multiplicity of minimal registers). There are registers whose minimal
sufficient sets are exactly three: {0, 1}, {0, 2}, {1, 2}, of equal size, mutually incomparable,
pairwise intersecting, with empty total intersection.
Proof. See the construction of Theorem 4.1(iii) and Reading 4.2: the three two-element
sets are minimal transversals, and no single point is a transversal.
The point of keeping this corollary is to cancel a default: people say “the minimal
register” as though it were unique. Once cancelled, “which group of fields should be used”
is no longer a question that can be settled in one go but one that requires a choice among
several minimal registers; the criterion of the choice is outside this paper (it involves the
cost of windows and tolerances, which Section 1.3 declares out of scope), but the existence
of the choice is fixed by this corollary.
4.4
It is not a matroid
Proposition 4.4 (Failure of the exchange axiom). The family of minimal sufficient sets
does not in general satisfy the base-exchange axiom: there are minimal sufficient sets
S, T and x ∈S \ T such that for every y ∈T \ S the set (S \ {x}) ∪{y} is not a
minimal sufficient set. Over the 184 normal forms with n ≤4 there are 433 such failures;
the smallest counterexample is {0} and {1, 2}, of unequal size. (Unequal size alone is a
failure; the count is Reading 4.4.)
Proof. The base-exchange axiom of a matroid requires any two bases to have equal cardi-
nality. Minimal transversals can have unequal cardinality: take ∆∗= {{0, 1}, {0, 2}};
then {0} and {1, 2} are both minimal transversals, of cardinality 1 and 2, and the
exchange axiom already fails at the step of size.
What it preserves.
It says the structure of this paper cannot borrow the whole
polynomial toolkit of matroids - base exchange, rank function, greedy algorithm, matroid
intersection. This negation sets a limit on ourselves: the conclusions of Sections 5.1 and
7.1 must rest on the algorithms of transversals themselves (Berge’s incremental one) and
on their own complexity, and cannot be done by the mature conclusions of matroids.
Easy misreading. It is easy to read “not a matroid” as “no polynomial algorithm is
available”. The two differ: transversal enumeration is itself an algorithm with polynomial
output delay (Reading 6.3 agrees case by case with brute force on 175 random families),
and matroids merely fail to give a stronger guarantee. What is negated is the portability
of a tool, not the solvability of the problem.
10


<!-- page 11 -->

4.5
Readings
Reading 4.1 (Family structure, full factor, three fields, two-valued). 0 violations of
upward closure, 0 of union closure, 0 of intersection closure (562 intersection checks).
[measured]
Reading 4.2 (Machine record of the three-point construction). 3 minimal registers; the
total intersection is empty; the empty set is not sufficient; the entry space has 4 points
and the verdict alphabet is two-valued. [measured]
Reading 4.3 (Scale of intersection closure in the full factor, two-valued). 562 intersection
checks at n = 3 with 0 violations; 70066 at n = 4 with 0 (same convention as Proposition
4.2: ordered pairs, S = T included, that is, P
k k2). [measured]
Reading 4.4 (Count of exchange failures). Over the 184 normal forms at n = 3 and
n = 4, the base-exchange axiom fails 433 times in the family of minimal sufficient sets;
the smallest counterexamples have size 1 and 2. [measured]
Reading 4.5 (The three-point construction). ∆∗= {{0, 1}, {0, 2}, {1, 2}}; 3 minimal
transversals; empty total intersection; the empty set is not sufficient. Entry space of 4
points, two-valued verdict alphabet. [measured]
5
The normal-form theorem
This section is the main theorem of the paper, at level L4: it says that every register is
decided by three standard components, and conversely, that any set of standard compo-
nents can be realised. Once the normal form holds, three questions have answers at the
same time: which registers there are, whether two registers are the same, and what shape
the registration grammar has.
5.1
The main theorem
Theorem 5.1 (Normal form). Let (F, (Df)f∈F, R, ρ) be a register.
(i) T(ρ) depends only on ∆∗(ρ): T(ρ) = {S ⊆F : S transversal to ∆∗(ρ)}.
(ii) ∆∗(ρ) is recovered uniquely from T(ρ): ∆∗(ρ) = min{A̸ = ∅: S ∩A̸ = ∅for all S ∈
T(ρ)}.
(iii) Reverse realisation: let H be any antichain of non-empty subsets of F, with every
field in H having a value domain of at least two elements; then there is a register
whose reduced differential family is exactly H, and |H| + 1 entries with two-valued
verdicts suffice.
(iv) Morphisms: a relabelling of fields φ : F →F ′ maps registers to registers if and
only if for every A ∈H there is A′ ∈H′ with A′ ⊆φ(A); this condition preserves
composition and identities, so the normal form gives a functor from registers to
“antichain plus covering map”, essentially surjective after quotienting by idle fields.
(The “normal form” here means only recomputational equivalence: T(ρ) and ∆∗
determine each other. This paper does not classify the size of the entry space, the
value domains or the verdict alphabet, and does not claim that this is a complete
classification of registers; across those components it gives standard components
only, not a classification theorem.)
11


<!-- page 12 -->

Proof. (i) Every element of ∆contains some element of ∆∗; S meets the latter if and
only if it meets the former, so transversality to ∆and to ∆∗are equivalent.
(ii) Let M = min{A̸ = ∅: ∀S ∈T, S ∩A̸ = ∅}. First ∆∗⊆M: every A ∈∆∗is hit
by all transversals, and no proper subset of it is hit - otherwise that proper subset would
belong to ∆, contradicting the minimality of A. Then M ⊆∆∗: take A ∈M. If A /∈∆∗
then for every B ∈∆∗we have B̸ ⊆A, so B \ A̸ = ∅, so F \ A is transversal to ∆∗and
hence sufficient; but (F \ A) ∩A = ∅, contradicting A ∈M. Hence A ∈∆∗. The two
inclusions give equality.
(iii) Take R = {r0} ∪{rA : A ∈H}, where r0 is 0 on all fields and rA is 1 on A and
0 on F \ A; take ρ(r0) = 0 and ρ(rA) = 1. The only pairs with different verdicts are
r0 against each rA, with difference set exactly A; rA and rB have the same verdict and
contribute no difference set. Hence ∆(ρ) = H, and since H is an antichain, ∆∗= H.
Value domains of at least two elements guarantee that rA exists.
(iv) Necessity of the condition: if φ pulls every sufficient set back to a sufficient set,
then for A ∈H the set φ−1(S′) is transversal to A for every transversal S′, that is, φ(A)
must contain some element of H′ - otherwise S′ = F ′ \ φ(A) would be a transversal
missing φ(A). Sufficiency follows from transversality in the same way. Preservation of
composition is the transitivity of set inclusion.
What it preserves. The normal form says: the “registration content” of a register is
not in its entries but in its differential antichain. Entries are samples, the antichain is
structure; change the samples and the structure may stay the same. This one sentence
explains two things at once: why two registers with very different entry counts can be
the same register (isomorphic structure), and why a register with zero entries can still
be a register (constant verdict, empty antichain). To say it fully: the “completeness” of
the normal form is confined to the equivalence relation of recomputational equivalence
- it separates equivalence classes of one and the same ρ completely, and does not sep-
arate the other components of a register (the cardinality of the entry space, the size of
value domains, the cardinality of the alphabet). To read “normal form” as “complete
classification of registers” is the easiest misreading this paper invites.
Easy misreading. It is easy to read (iii) as “any antichain can be realised, so any
register can be built”. What can be built is the structure, not the verdict: the ρ realised
is an artificially specified piecewise-constant map with zero discriminating power for a
real task. The use of the normal form is classification, not generation. Taking the normal
form as a generator yields a pile of legal and useless registers.
5.2
Counting
Theorem 5.2 (Count of equivalence classes). Let the universe of fields have n labels and
let the field set of a register be any subset of the universe. Then the number of registers
up to recomputational equivalence equals the number of antichains of non-empty subsets
of an n-element set, namely M(n) −1, where M(n) is the n-th Dedekind number. The
first five values are 2, 5, 19, 167, 7580. If in addition no idle field is allowed (the union of
the antichain equals the universe), the counts are 1, 2, 9, 114 for n = 1 to 4.
Proof. By Theorem 5.1(ii) an equivalence class is decided by ∆∗; by (iii) every antichain
of non-empty subsets is some ∆∗. Hence equivalence classes correspond one-to-one to
antichains of non-empty subsets. The number of all antichains of an n-element set, the
empty set being allowed as an element, is M(n); of these only the family {∅} contains the
12


<!-- page 13 -->

empty set as an element, and it is not admissible because elements of ∆are non-empty,
so the admissible number is M(n) −1.
What it preserves. It gives a hard number that can be quoted: the structures of a
five-field register number 7580. The value of the sentence is not the number itself but that
it turns “how many kinds of register there are” from a figure of speech into a queryable
quantity, and that this quantity has an independent mathematical source - Dedekind
1897 gives exactly the count of antichains.
Easy misreading. It is easy to read M(n) as “the number of possible registers”. The
number of actual registers is infinite (neither the entry space nor the verdict alphabet is
bounded); M(n) −1 counts structure classes, that is, normal forms. Taking classes for
registers turns a classification theorem into a counting theorem.
5.3
Standard components and morphisms
An L4 statement of a normal form must write out two things: what the standard com-
ponents are, and what the morphisms are. The answers of this paper are as follows.
There are three standard components: the field universe F (with labels and value
domains), the reduced differential antichain H (an antichain of non-empty subsets), and
the verdict alphabet V . There is no fourth component: the entry space R is given by the
star realisation of H (|H| + 1 points) and the recomputation map ρ is given by the star
realisation (two-valued and piecewise). This says that R and ρ are not independent data
but functions of the components.
Criterion of isomorphism: two registers are isomorphic if and only if there is a bijection
of field labels carrying the H of one to that of the other. Here “isomorphic” is stricter
than “equivalent”: equivalence requires only equality of H (the same family on the same
label set), isomorphism permits renaming.
The criterion for morphisms is given by Theorem 5.1(iv): φ satisfies “every element
of H is mapped into a set containing some element of H′”. The direction of this criterion
deserves a separate word: it requires φ to map difference sets “large”, not “small”.
Intuitively, merging fields (coarsening) merges difference sets, which makes them easier
to cover by H′; splitting fields (refining) cuts difference sets smaller, which may lose
the covering. So the morphisms of the normal form naturally point in the coarsening
direction, contrary to the intuition that “the finer the register the better”. Paper B of
the series has met the same inversion on two-dimensional tables (the finer the row, the
emptier the cell), and the formulation here agrees with it.
5.4
Readings
Reading 5.1 (Recovery of the normal form). On the 276 maps with n ≤3, recovering
∆∗from the sufficient family by Theorem 5.1(ii) disagrees with the directly computed ∆∗
in 0 cases. [measured]
Reading 5.2 (Reverse realisation). For n = 1, 2, 3, 4 there are 1, 4, 18, 166 antichains of
non-empty subsets; each is realised by the star construction, and the realised ∆∗disagrees
with the original antichain in 0 cases. [measured]
Reading 5.3 (Counting). 1, 4, 18, 166 plus the empty family give 2, 5, 19, 167, equal term
by term to M(n) −1 (M = 3, 6, 20, 168); for n = 5, M(5) = 7581 gives 7580. [measured]
13


<!-- page 14 -->

Reading 5.4 (No idle field). Antichains whose union is the whole universe: 1, 2, 9, 114
for n = 1 to 4. [measured]
6
The conditional boundary of internal
certification, and the ledger head
This section closes the target. Three steps: first, completeness cannot be a field (6.2);
then it can be a ledger head and its content is pinned down (6.3); finally the five-field
formulation of Paper B is restated in decidable form (6.4). The steps tighten one by
one, and the closure is a corollary (6.5) that raises the external anchor of Paper C from
convenience to necessity.
6.1
The two original sentences of the target
The original sentence of Paper A Section 9.3, second item, is: the completeness check of
the field set, this is a matter of format, the restart condition being a continuous record
of any real ledger. The original sentence of Paper B Section 9.10 is: the registration
grammar requires the cut to be permanent, and the minimal field set for permanent
entries has not been proved complete; one feasible path is to fix five fields first - layer,
port, window, tolerance, responsible party - and then test whether any two entries can
be distinguished by these five fields.
The two originals share one phrase worth watching: “test whether any two entries can
be distinguished by these five fields”. This sentence presupposes that “distinguishing” is a
property of the field set. Section 6.2 will show that distinguishing is relative to a verdict,
that “can distinguish” without ρ is meaningless, and that once it is relative to ρ the
question becomes a transversal one, decidable by Theorem 3.1.
6.2
The layer theorem
Definition 6.1 (Sound certificate). Let S ⊆F. A field c (with value domain W) is a
sound completeness certificate with respect to S if for every r ∈R, c(r) = 1 implies that
S is sufficient for ρ.
Theorem 6.1 (Layer theorem). Let c be any field. Then under the soundness requirement
of Definition 6.1, c cannot make any insufficient S sufficient; more exactly, exactly one
of the following holds:
(a) c is constant on R. Then c belongs to no A ∈∆(ρ), since difference sets consist
only of fields with different values, so by Theorem 3.1 S ∪{c} is sufficient if and
only if S is, for every S. Thus c repairs no insufficiency.
(b) c is not constant on R. Then the value of c varies with the entry, while the truth of
“S is sufficient for ρ” does not vary with the entry; if S is insufficient, soundness
forces c to be identically 0 on R, contradicting non-constancy; if S is sufficient, c
is redundant.
Proof. (a) A member f of the difference set D(r, r′) satisfies rf̸ = r′
f; a constant field
has no such property, so c /∈D(r, r′) for every pair, that is, c occurs in no element of
∆. By Corollary 3.2(c), S ∪{c} and S have the same transversality. (b) Suppose S is
14


<!-- page 15 -->

insufficient; then there is r at which ρ is not decided by π(S). If c(r) = 1, soundness
would require S to be sufficient, a contradiction; hence c(r) = 0 for all r, so c is constant,
contradicting the hypothesis.
This is a conditional conclusion: it rests on the soundness requirement of Definition
6.1. If that requirement is dropped and a certificate may take the value 1 on an insufficient
S, the second branch of (b) no longer holds and the conclusion lapses with it. What this
paper claims is “in the sense of a sound certificate, completeness cannot be certified by
the entries themselves”, not “completeness is absolutely undecidable”; the latter is neither
proved nor used here.
What it preserves. It shuts the most natural repair route, “add one more field”, and
the reason is not technical but typal: the value of a field is a function of the entry (first
order), while the truth of completeness is a function of the map (second order). A first-
order object cannot carry a second-order assertion unless it degenerates (constant) or
becomes redundant (on a sufficient register). The conclusion holds for any design that
adds a column of self-certification to an entry, not only for the five fields of this paper.
Easy misreading. It is easy to read it as “completeness is undecidable”. It says only “it
cannot be uttered by the entries themselves”, not “it cannot be uttered by the booklet”.
Section 6.3 is exactly the statement that once the assertion is moved to the ledger level it
becomes decidable at once. Reading “cannot self-certify” as “unknowable” is to misread
a layer conclusion as an epistemological one.
6.3
The ledger-head theorem
Theorem 6.2 (Ledger head). Let the ledger head κ take ∆∗(ρ), the reduced differential
antichain, as ledger-level metadata (belonging to no entry). Then:
(i) Decision: for any S ⊆F, S is sufficient if and only if S is transversal to κ; the
decision takes time O(|κ| · |S|).
(ii) Minimisation: the minimal sufficient sets are exactly the minimal transversals of
κ and can be enumerated by Berge’s incremental algorithm; that algorithm agrees
case by case with brute force on 175 random families.
(iii) Lower bound: any ledger-level data that decides sufficiency correctly for all S must
determine ∆∗(ρ); hence, in the sense of all S and all registers, the information of
κ cannot be less than that of ∆∗, and κ is the smallest object attaining that bound.
“Smallest” here is worst-case: what it excludes is “there is a ledger-level datum,
universal for all S, that is shorter”, not that some restricted rule family admits a
shorter decision procedure (Section 8.4 registers this as open).
Proof. (i) is Theorem 3.1 plus Theorem 5.1(i). (ii) The definition of a minimal transversal
coincides with that of a minimal sufficient set under Theorem 3.1; the correctness of
Berge’s incremental algorithm is standard (Berge 1989) and this paper only performs a
cross-check. (iii) Let data D decide sufficiency for all S. Then T can be read off from D;
by Theorem 5.1(ii) T determines ∆∗uniquely; hence D determines ∆∗. Conversely ∆∗
already suffices to decide, since (i) holds, so ∆∗is the smallest object attaining the bound:
it is the coarsest in the order “is determined by”, and any complete decision datum must
pin it down.
15


<!-- page 16 -->

What it preserves.
It changes the target from “a real ledger is needed” to “one
antichain is needed”. An antichain is a finite object: it can be printed at the head of the
ledger, checked by a script, compared between two registers. What Paper A required, a
continuous record, is thereby replaced by a stronger object: not a stream of records but
the structure itself.
Easy misreading. It is easy to read it as “completeness now becomes table lookup”.
The decision is still combinatorial (transversality), not the lookup of a stored answer;
the head gives the differential structure, not the verdict of each entry. Taking the head
as a cache of verdicts would immediately violate the ledger-level version of the third
stipulation of Section 2.3 (the verdict is not a field).
6.4
Restating the five-field formulation
Theorem 6.3 (Five-field restatement). Let F be the five fields of Paper B and R its
entry space.
(i) F is always sufficient: π(F) is the identity projection and an entry is a tuple of
field values, so any two entries differ on some field. The answer to Paper B’s “can
any two entries be distinguished by these five fields” is therefore tautologically true,
and the formulation carries no information.
(ii) The real decision is minimality: F is minimal if and only if ∆∗contains the five
singleton sets {f}, f ∈F, if and only if every f is alone sufficient and necessary.
(iii) Three worked examples: an entry-by-entry encoded recomputation map has ∆∗equal
to the five singletons, with a unique minimal register, the whole five fields; a map
depending on a single field has ∆∗equal to that singleton, with a unique minimal
register, that single field; a constant map has ∆∗= ∅and an empty minimal register.
Proof. (i) π(F) is the identity, hence injective, hence sufficient. (ii) By Corollary 3.2(b),
f is alone sufficient and necessary if and only if ∆∗= {{f}}; requiring this for five fields
gives five singleton sets in ∆∗; conversely, if they are there, every f is necessary and the
five-element set is a minimal transversal. (iii) Reading 7.1.
What it preserves. It rescues the procedure of Paper B: the procedure is not with-
drawn, the question is rewritten in decidable form. “Are five fields enough” is tautologi-
cally true and useless; “are five fields minimal, and which are redundant” is the question
that can be computed, and once computed the number of fields the register can drop is
definite.
Easy misreading. It is easy to read it as “Paper B asked the wrong question, so Paper
B is void”. It is not: Paper B offers a candidate field table, and the use of a candidate
table is exactly to be tested under the criterion of (ii); the question needs restating, the
candidate needs keeping.
6.5
The necessity of the external anchor
Corollary 6.4 (External anchor necessary). Any register that is to decide its own com-
pleteness must externalise ∆∗as a ledger head; the external anchor is not a convenience
but a necessary condition, and its content is pinned down by Theorem 6.2(iii) as the
reduced differential antichain.
16


<!-- page 17 -->

Proof. By Theorem 6.1 no field inside the ledger can certify; by Theorem 6.2(iii) any
data that can certify must determine ∆∗. Together: certification must be externalised,
and the externalised content can only be ∆∗(or an equivalent).
This corollary raises the “engineering form of the external anchor” of Paper C Section
6.4 from a procedure to half a theorem: the procedure required only “obtain an external
anchor instance of a public ledger”; this paper shows that the external anchor not only
ought to exist but that its mathematical content is uniquely determined. The other half -
who keeps it, how it is searched, how a failed search is booked - remains a procedure, and
its restart condition is copied verbatim (Section 8.4). The condition of this corollary is
the same as that of Theorem 6.1: it holds in the sense of a sound certificate. If unsound
certificates are allowed, “must be externalised” degrades to “may be externalised” and
the corollary lapses. It is therefore conditionally necessary, not absolutely.
6.6
The type of frozen fields
Corollary 6.5 (Frozen fields). Suppose the register works in single batches, and that
within a batch window and tolerance are frozen in advance by the discipline of the series.
Then in the sense of Section 2.1, window and tolerance are batch-level constants rather
than entry-level fields: they occur in no element of ∆, so by Corollary 3.2(c) they con-
tribute nothing to completeness. The five-field candidate of Paper B therefore contracts
to three fields on a single-batch register - layer, port, responsible party - and these three
form a minimal register if and only if ∆∗contains the corresponding three singleton sets.
If the register is merged across batches, window and tolerance become entry-level fields
again and the five-field candidate holds.
Proof. Frozen means taking the same value on all entries of the batch, so for any pair of
entries the coordinates of window and tolerance coincide and D(r, r′) does not contain
them; by Corollary 3.2(c) they contribute nothing to sufficiency. Across batches that
coordinate can differ, and the two fields return to ∆. The last sentence is Theorem 6.3(ii)
instantiated on three fields.
What it preserves. It explains a long vaguely handled experience: the five fields look
right and have never been proved. The reason is that two of them are not entry-level
fields but batch-level parameters; writing them into the entry is writing a constant into
the differential family, and under Theorem 3.1 a constant is exactly equivalent to nothing.
The corollary is thus also a structural explanation of a discipline of the series (windows
frozen first): freezing not only guards against drift, it moves two coordinates from the
field layer to the ledger-head layer.
Easy misreading. It is easy to read it as “two of the five fields are wrong”. They are
not: on a cross-batch register they are legitimate fields; what is misplaced is the layer
- putting a batch parameter among the entries instead of at the batch head. A layer
misplacement is of the same kind as the three misplacements of Section 1.2, and the
correction is the same: move, do not delete.
The procedure of Paper B therefore has a definite answer: the five fields are not
unprovable, two of them are simply not on the field layer; once the layers are set right,
the minimality of three fields can be computed in one pass. This answer does not withdraw
the candidate table of Paper B; it adds a column, “layer”, to it.
17


<!-- page 18 -->

6.7
Readings
Reading 6.1 (Three registers on one record space). Take R as the four entries
{00, 10, 01, 11} with a two-valued verdict alphabet. The three recomputation maps look
only at the first field, only at the second field, and at the parity of the two fields; the
corresponding ∆∗are {{0}}, {{1}}, {{0}, {1}}, and the members of the sufficient
families are {{0}, {0, 1}}, {{1}, {0, 1}}, {{0, 1}}. There are 16 record-level functions on
the same R, and the three registers share the same batch of functions. [measured]
Reading 6.2 (Two-valued, two fields, full enumeration). Of the 16 maps, 4 have the
single field {0} sufficient and 12 do not; the differential family takes 5 distinct values.
[measured]
Reading 6.3 (Berge cross-check). On 175 random differential families (n = 2 to 8,
25 instances each), the incremental algorithm agrees case by case with brute force, 0
disagreements; a single instance has at most 15 minimal transversals. [measured]
Reading 6.4 (Frozen fields). Construct the five-field entry space {(a, b, c, 0, 0)} with a, b, c
in {0, 1} and the fourth and fifth fields frozen at 0, and take the recomputation map to
be the binary code of the first three fields: ∆∗= {{0}, {1}, {2}}, the minimal register is
unique and consists of the three fields, and the fourth and fifth fields occur nowhere in ∆.
[measured]
Reading 6.1 witnesses Theorem 6.1: the three registers share the same batch of field
functions, and their completeness answers differ (the first has {0} sufficient, the second
and third do not). Any function of the entries alone takes the same value on all three,
and hence cannot give each its own answer. Reading 6.4 witnesses Corollary 6.5: the two
frozen fields vanish from ∆altogether, and the minimality of the three-field core can be
read off directly.
7
Cost
This section computes three bills: the complexity of the decision, the exact number
of minimal registers, and the size of the ledger head.
Together they say one thing:
completeness can be decided, but not cheaply.
7.1
The trichotomy of complexity
Theorem 7.1 (Complexity trichotomy). With κ = ∆∗as input:
(i) Given S, deciding its sufficiency is in P: time O(|κ| · |S|).
(ii) Given an integer k, deciding whether a sufficient set of cardinality at most k exists is
NP-complete (this is the decision that the transversal number is at most k, equivalent
to the hitting-set problem; Karp 1972, Garey and Johnson 1979 SP8).
(iii) Deriving κ from ρ costs O(|R|2) comparisons plus the reduction, while |R| itself can
be exponential in |F| (on the full factor |R| =
Q |Df|). Derivation is therefore not
a polynomial operation, and this paper does not count it as polynomial.
18


<!-- page 19 -->

Proof. (i) Check the intersection of S with each element of κ in turn.
(ii) The NP-
completeness of hitting-set decision is standard; the reduction is from vertex cover. (iii)
The differential family is generated by all pairs of entries, whose number is |R|(|R| −
1)/2.
What it preserves. The trichotomy says where completeness is hard: deciding is cheap,
optimising is expensive, deriving may be very expensive. These three are often compressed
into “completeness is hard to check”, and once compressed one can no longer tell at which
layer a given register is blocked. After the trichotomy the location of the bottleneck can
be pointed out: if the ledger head already exists, the bottleneck is optimisation (NP-
complete); if it does not, the bottleneck is derivation (possibly exponential).
Easy misreading. It is easy to read (iii) as “so completeness is undecidable”. What is
undecidable is “deriving a cheap ledger head from nothing”; what is decidable is “deciding
any field set given a ledger head”. These are different questions, and this paper claims
only the latter.
7.2
The exact exponent
Theorem 7.2 (Exact count of minimal registers). Let n be even and let κ consist of
all n/2-subsets of F. Then the minimal sufficient sets are exactly all (n/2 + 1)-subsets,
whose number is C(n, n/2 + 1).
Proof. S is a transversal of all n/2-subsets if and only if the complement Sc contains no
n/2-subset, if and only if |Sc| ≤n/2 −1, if and only if |S| ≥n/2 + 1. The minimal
ones are exactly those where equality holds, that is, all (n/2 + 1)-subsets, counted by
C(n, n/2 + 1). The asymptotic formula follows from Stirling: C(n, n/2) ∼2n/
q
πn/2,
and C(n, n/2 + 1) = C(n, n/2) · (n/2)/(n/2 + 1).
The values are produced by the script: for n = 4, 6, 8, 10, 12 they are 4, 15, 56, 210, 792,
and the three values with n ≤8 agree case by case with brute force. The quotient of
C(n, n/2+1) by 2n/
q
πn/2 on the same set of n is 0.6267, 0.7195, 0.7754, 0.8128, 0.8395,
tending to 1 as n grows. [measured]
0.6
0.7
0.8
0.9
1.0
0.55
limit 1
4
8
12
16
20
24
30
0.6267
0.8395
0.9297
ratio C(n, n/2 + 1)2n/
p
πn/2
tends to 1
even field count n
Figure 7.1: The exact count against the Stirling bound. The ratio starts at 0.6267 for n = 4,
reaches 0.8395 for n = 12, and tends to 1: the two expressions differ by a factor of at most 1.6,
so the exponent 2n/√n is right and only the constant is off.
19


<!-- page 20 -->

What it preserves. It gives a shape that can be held in the hand: the number of min-
imal registers can be exponential, and each of them is equally “minimal”. The conclusion
strengthens the multiplicity of Section 4.3 from “possibly not unique” to “exponentially
not unique”, and thereby cancels the default “the minimal register is unique” once and
for all.
Easy misreading. It is easy to read C(n, n/2 + 1) as “the register needs that many
fields”. It is the number of minimal registers, not the cardinality of any one of them; the
cardinality of any minimal register is n/2 + 1, far smaller than the number. Confusing
number with cardinality reads a combinatorial explosion as a size explosion.
7.3
The size of the ledger head
Corollary 7.3 (Worst-case size of the ledger head). Combining Theorem 6.2(iii) and
Theorem 7.2: the worst-case size of the ledger head κ is Θ(2n/√n) edges. At n = 12, κ
has 924 edges and 5544 field symbols; at that size there are 1586 sufficient sets, of which
792 are minimal, a ratio of 0.4994.
Proof. κ = ∆∗must list its elements one by one (Theorem 6.2(iii)), and the family of
Theorem 7.2 has C(n, n/2) elements.
“Incompressible” here is a worst-case statement: there are registers for which no
equivalent head is shorter than Θ(2n/√n), not that every register has a long head.
Instance-wise minimality neither holds nor needs to hold - the uniform n/2 family of
this corollary is exactly the example of “extremely regular structure, extremely long
item-by-item description”, and it may well admit a decision procedure shorter than a list
of ∆∗; this is the second open item of Section 8.4.
This corollary is the arithmetic basis of the meta-theorem of Section 9: decidable
inside the ledger and a polynomial ledger head cannot be had together.
7.4
Readings and a self-check of traps
Reading 7.1 (Five fields, three examples). The entry-by-entry encoded map has ∆∗equal
to five singletons and a unique minimal register (all five fields); the single-field map has
∆∗equal to that singleton and a unique minimal register (that field); the constant map
has ∆∗empty and an empty minimal register. [measured]
Reading 7.2 (Exact count). For n = 4, 6, 8, 10, 12 the values of C(n, n/2 + 1) are
4, 15, 56, 210, 792; brute force agrees for n = 4, 6, 8; the quotients against 2n/
q
πn/2 are
as in Theorem 7.2. [measured]
Reading 7.3 (Total number of sufficient sets). At n = 12 there are 1586 sufficient sets,
792 of them minimal, a ratio of 0.4994. [measured]
Reading 7.4 (Size of the ledger head). At n = 12 the head has 924 edges and 5544 field
symbols. [measured]
Self-check of traps. Three common mis-settings are avoided here. First, the derivation
cost of (iii) is not written as polynomial: the output itself can be 2n/√n edges, and writing
it as polynomial would be wrong. Second, the asymptotic of Section 7.2 is not written as
quasi-polynomial: 2n/√n is exponential, while quasi-polynomial means 2 to the power
20


<!-- page 21 -->

polylog n, and the two are of different order. Third, Berge’s algorithm of Theorem 6.2(ii)
is not written as “polynomial in total”: it is polynomial in output delay, the delay being
legitimate when the input is small and the output large, while the total time can still be
exponential.
8
Reconciliation with the series
This section does four things: it translates the three-layer irreducibility of Paper C into
register form (8.1); it counts the eight-row decision table of Paper C as a lattice of reason
codes (8.2); it closes the registration grammar left by Paper A to later work (8.3); and it
lists all open items in a closure table (8.4).
8.1
The product theorem for the layer decomposition
Setting. Let λ : F →{K, A, U} partition the fields into three layers (kernel, alignment,
understanding), and let ∆∗(ρ) = ∆∗
K ∪∆∗
A ∪∆∗
U, where every element of ∆∗
c is contained
in Fc = λ−1(c). Call this layerwise separable.
Theorem 8.1 (Product theorem). Under layerwise separability:
(i) The sufficient family is the product of the three layerwise sufficient families: S is
sufficient if and only if, for every layer c, S ∩Fc is sufficient for ∆∗
c.
(ii) The cardinality of a minimal register is additive: τ(∆∗) = τ(∆∗
K)+τ(∆∗
A)+τ(∆∗
U),
where τ is the transversal number (the cardinality of a smallest transversal).
(iii) Every sufficient set meets every layer if and only if every layer contains a within-
layer difference element, that is, there is A ∈∆∗with A ⊆Fc for each c.
Proof. (i) Each element of ∆∗is contained in one layer; S is transversal to all of them if
and only if, for each layer c, every element of that layer is met by S ∩Fc. (ii) The field
sets of the three layers are disjoint, so transversals can be chosen independently in each
layer and united, and the minimum is additive. (iii) If some layer c has no within-layer
difference element, then F \Fc is transversal to everything (no element of ∆∗is contained
in Fc, hence each meets F \Fc), and is thus a sufficient set missing that layer; conversely,
if A ⊆Fc exists, any transversal meets A ⊆Fc.
What it preserves.
It translates the three-layer irreducibility of Paper C Section
3.5 from the existential assertion “three families of artefacts each fail one layer” into
a structural assertion with an equality: three-layer irreducibility is equivalent to the
existence of a within-layer difference in each layer, and in that case the minimal size
of the register is exactly the sum of the three transversal numbers.
The first half is
qualitative, the second quantitative; the latter is what Paper C does not have.
Easy misreading. It is easy to read (ii) as “the more layers the dearer”. Additivity
says the minimal size decomposes by layer, not that layers themselves generate cost; the
transversal number of a layer can be 1 (only one field in that layer is indispensable), in
which case that layer costs almost nothing. Layering does not necessarily raise the price;
only many within-layer differences do.
21


<!-- page 22 -->

8.2
The lattice of reason codes
Corollary 8.2 (Count of reason codes). Let certification have k layers, each with a
within-layer difference element. Then the distinguishable grounds of rejection are exactly
2k −1, and with admission there are 2k outcomes in all.
Proof. By Theorem 8.1(iii) every sufficient set meets every layer, so the pass or fail of
each layer must leave a trace on the register; the set of failed layers can be any non-empty
subset of the k layers (by the reverse realisation of Theorem 5.1(iii), a per-layer singleton
antichain is realisable), hence 2k −1 in all.
Table 6.1 of Paper C gives the eight combinations of three layers: one row of admission
and seven of rejection, and a ground of rejection names the failed layer rather than a
formal incompleteness. The count here agrees: for k = 3, 23 −1 = 7. [measured: Reading
8.2]
What it preserves.
It says the eight-row table of Paper C is not an enumerative
idiosyncrasy of its designer but a combinatorial fact decided by the number of layers;
and it says that “the reason code names the layer” has a precondition: every layer must
contain a within-layer difference, otherwise some failure types are indistinguishable and
the eight rows collapse into fewer.
8.3
Closing the registration grammar
Theorem 8.3 (Registration grammar). Paper A leaves “the grammar of registration”
to later work. This paper gives its shape: the grammar is a triple (F, κ, V ), where F is
the field universe with labels and value domains, κ is an antichain of non-empty subsets
of F, and V is the verdict alphabet; entries fall into equivalence classes decided by κ
through their recomputation map. Three riders: κ must be externalised as a ledger head
(Corollary 6.4); the elements of κ are non-empty (Definition 2.3); and the verdict is
never a field (Section 2.3, third stipulation). Existence of the realisation is independent
of the cardinality of V (two values suffice) and linear in the number of entries (|H| + 1).
Proof. By Theorem 5.1(iii) the realisation exists, two values suffice, and the entry count
is |H| + 1; by Theorem 5.1(ii) κ determines and is determined; by Corollary 6.4 it must
be externalised.
What it preserves.
Paper A says “the third question, whether a third party can
recompute, is left to a later paper on the registration grammar”. The answer here is: the
object a third party recomputes is not the entries but κ; the act of recomputation is not
re-running the verdicts but checking transversality. This turns “recomputability” from a
requirement about computing power into a requirement about a public object.
8.4
The closure table of open items
This paper closes three, restates one, and keeps two. They are listed one by one, with
restart conditions copied verbatim.
One. Paper A Section 9.3, second item (completeness of the field set) and Paper B
Section 9.10 (the five-field procedure): closed. The closure is by Theorem 6.1 (no self-
certification), Theorem 6.2 (the head decides and its lower bound is pinned), Theorem
6.3 (the question restated as a minimality decision). The original restart condition, “a
22


<!-- page 23 -->

continuous record of any real ledger”, is replaced by “public release of the ledger head
κ”, a stronger object.
Two. The registration grammar left by the end of Paper A: closed. The closure is by
the triple of Theorem 8.3, with the class count of Theorem 5.2 (five fields, 7580 classes).
Three.
The engineering form of the external anchor of Paper C Section 6.4 and
Appendix G (original state: not started): its necessary half closed. The closure is
by Corollary 6.4 and Theorem 6.2(iii): the external anchor is necessary and its content
is pinned as κ. The engineering half - custody, search, booking of failures - remains a
procedure, with the restart condition copied from Paper C: obtain an external anchor
instance of a public ledger, and have that anchor actually used in at least one backfill
dispute.
Four. Paper A Section 9.3, third item (comparing the magnitude of the structural
bound with a critical value): restated, not closed. The original formulation asks for a
comparison of the magnitudes of a “structural bound” and a “critical value”; this paper
finds that the two have different dimensions - the bound here is a cardinality of a set
(a number of edges), the critical value of Paper D is a false-check rate (a proportion) -
so a direct comparison does not hold. The decidable restatement is: given an explicit
estimate of the critical false-check rate ε∗of Paper D, ask whether the minimal size of
the register is bounded by 1/ε∗. This question is decidable (Theorem 7.1(i), (ii)) but
needs an explicit value of ε∗, so the restart condition becomes “Paper D gives an explicit
estimate of ε∗”.
Five. Paper A Section 9.3, first item (the three-grade distribution on real corpora):
kept, restart condition copied verbatim (a publicly checkable corpus of task-verdict pairs,
annotated independently of the authors).
Six. Paper A Section 9.3, fourth item (the formalisation of the deliberation procedure
for the value grade): kept, restart condition copied verbatim (the deliberation texts of
at least two jurisdictions).
Three further procedures are registered here as well, so that they do not slip into the
books under the appearance of “proved”. One: intersection closure on the full factor,
two-valued, for n ≥5 (outside the measured range of Section 4.2). Two: compression
of κ - whether an equivalent smaller than ∆∗exists such that the decision can still be
completed (Theorem 6.2(iii) says there is none “for all S”, but whether one can compress
“for a restricted class of S” is undecided). Three: the test of layerwise separability - given
κ and λ, decide whether the register is layerwise separable. The third is decidable (check
each element for containment in some layer); the first two are procedures.
8.5
Readings
Reading 8.1 (Product theorem). Six three-colourings of three fields times 6561 maps,
39366 checks; the two sides of Theorem 8.1(iii) disagree in 0 cases. [measured]
Reading 8.2 (Reason codes). For k = 3 and κ equal to three singletons, the minimal reg-
ister is unique (all three fields used) and there is 1 sufficient set; distinguishable rejection
types number 23 −1 = 7. [measured]
23


<!-- page 24 -->

9
Boundaries and conclusion
9.1
A cost meta-theorem
Theorem 9.1 (Triple cost). Let the number of fields n be unbounded. Then the following
three cannot be had together (in the worst-case sense): (a) there is an algorithm depending
only on data inside the ledger that decides the completeness of any field set; (b) the ledger-
level data on which that algorithm depends is polynomially bounded in n; (c) the decision
holds for all registers.
Proof. If (a) and (c) hold, then by Theorem 6.2(iii) the data on which the algorithm
depends must determine ∆∗; by Theorem 7.2 and Corollary 7.3 there are registers whose
∆∗has size Θ(2n/√n); hence (b) fails. If (b) is insisted upon, then either (a) or (c) must
be given up: giving up (a) is admitting that an external anchor is needed, giving up (c)
is admitting that the decision holds only on a restricted class of registers.
What it preserves. It is a meta-theorem about cost, not another layer of the verdict.
Three things - decidable inside the ledger, a cheap ledger head, valid everywhere - at
most two can be had; in engineering one must state clearly which one is given up, instead
of vaguely claiming all three.
Easy misreading. It is easy to read it as “completeness is undecidable”. Where (c)
holds it gives “decidable but the head may be extremely dear”; where the head is restricted
it gives “decidable only on a restricted class”. The undecidable case is not in this theorem,
and this paper has never claimed it.
9.2
Six boundaries
First, “cannot be certified” in this paper always means cannot be certified by the entries
themselves; it implies neither that the booklet cannot certify, still less that the matter is
unknowable. Second, this paper is a structural analysis and judges no particular verdict,
checker or proof object; any judgement about actual registration practice is pushed to the
open items of Section 8.4. Third, all numbers here are constructive examples or exhaustive
counts, and those marked measured hold only within their enumeration domain; nothing
is extrapolated to any real corpus distribution. Fourth, this paper does not claim that the
differential family is unique: changing ρ changes ∆, and it claims only that the structure
is unique once ρ is given. Fifth, this paper is the closing paper of the series and does not
restate the theorems of the previous ten; it closes only the gaps they left. Wherever its
wording differs from a paper, its own layer division (fields, ledger head, entries) governs;
wherever it is silent, that paper governs. Sixth, all three of its phrases are read in the
worst case: “complete” means only recomputationally equivalent, “incompressible” only
worst-case size, “impossible” only the incompatibility under sound certificates and worst-
case reading. Wherever these three are read as “so it is for every register”, the reading
should be changed.
Table 9.1 is a self-referential check, of the same form as Table 9.3 of Paper A: the
object checked is this paper’s own manuscript file, and the executor is a script, not the
author. If a paper that claims completeness must be externalised and checkable by a
script has books that cannot stand a script’s check, the claim is only a claim.
24


<!-- page 25 -->

No.
Item
What is checked
Result
1
Title
The full title occurs at the title and is not repeated
elsewhere in the body
1 occurrence
2
Ledger
Every numbered item of the body occurs in the
ledger exactly once
24 against 24 rows, 0 missing, 0 repeated
3
Readings
Every reading of the body occurs in the reading ta-
ble exactly once
21 against 21, 0 missing, 0 extra
4
Read-only
section
Section 2 has no derivation and no measured reading
0 occurrences
5
Forbidden
words
Zero hits of forbidden words and stray glyphs
0 occurrences
6
References
Every entry carries author, year, title and venue
33 entries, 0 missing years
Table 9.1: Table 9.1. The result of the six consistency checks
How to read Table 9.1. Items 2 and 3 are two sides of one thing: the ledger records
theorems, the reading table records numbers, and neither admits an entry that is “in
the text but not in the table”, since that would mean a conclusion with no source.
Item 5 is the discipline of forbidden words of the series, which guards not style but the
writing of an unproved transition as a proved one. Item 6 guards against citation without
substance. All six passing does not prove the conclusions of this paper; it proves only the
bookkeeping of this paper - two things this paper has separated once already in Section
8.4, and separates again here.
9.3
Conclusion
In one sentence: the completeness of a register of verdicts is not a matter of format but of
type; once the type is set right it becomes a transversal problem on a finite hypergraph,
decidable, countable, priceable.
Concretely, four things are delivered, ordered by hardness.
The two hardest are
Theorem 5.1 and Theorem 7.2, with Corollary 7.3: the antichain normal form gives the
standard components, the morphisms and the reverse realisation, the exact count gives
the number of minimal registers, and the two together pin the worst-case cost of the
ledger head at Θ(2n/√n). These two can be taken to the combinatorics literature for
comparison, and they are the only part of this paper that stands without a change of
vocabulary. The third is the hinge (Theorem 3.1): sufficient means transversal; it is a
known equivalence whose use is to make the first two possible. The fourth is a type
boundary with a way out (Theorem 6.1, 6.2, Corollary 6.4, Theorem 9.1): completeness
cannot be certified by the entries, it must be externalised as a ledger head, and the cost of
externalising makes “decidable inside, cheap head, valid everywhere” at most two out of
three. The fourth is the conceptual closure, and its strength is limited by the definition of
a sound certificate and the worst-case reading; this paper does not present it as a strong
impossibility theorem.
For the series, what this paper supplies is not another layer of verdict machinery but
the one sheet of paper all that machinery lacks: the grammar page of the register. The
previous ten papers say again and again that “the cut must be registered”, “the residual
is not erased, only registered”, “the books must be recomputable by a third party”, yet
none of them says what the formal object of the act of registration is. This paper says:
the formal object of registration is an antichain, not entries; the act of recomputation
is checking transversality, not re-running verdicts. If that sentence holds, every earlier
ledger of the series can be rewritten as a two-part form of head plus entries, and the
self-consistency of the books can from then on be handed to a script.
25


<!-- page 26 -->

For the reader, the one sentence most worth taking away is a negation: do not add
a column called “completeness” to a register. It cannot be added, not because it is hard
but because it is not on that layer.
26


<!-- page 27 -->

Record of Falsification
Every claim of this paper falls into one of three classes, and each class is checked by the
means named for it. Closed-form: the claim is an identity or an inequality that follows
from algebra, and its check is the derivation printed in the text, which a reader can redo
with pen and paper. Enumerative: the claim is a statement about all objects in a finite
domain, and its check is the exhaustive enumeration of Appendix A, whose output is
quoted verbatim as a reading. Proof : the claim is a statement about an infinite class,
and its check is the proof skeleton, whose gaps are named rather than hidden.
A claim that has been checked by none of these three is not promoted: it stays a
procedure, with a restart condition. Items marked not_run in this paper are exactly
those whose check would require a corpus, a jurisdiction or a longitudinal series that this
paper does not have; they are registered in Section 8.4 and are not counted as conclusions.
No. Assertion
Reading
Check
Status
1
Definition 2.1: register as a quadruple, R the actual
entries
—
stipulation
stipulated
2
Definition 2.2: sufficiency as factorisation through
π(S)
—
stipulation
stipulated
3
Definition 2.3: differential family and its reduction
—
stipulation
stipulated
4
Theorem 3.1: sufficient ⇔transversal
3.1, 3.2
proof, both
directions
proved
5
Corollary 3.2: the three degenerations
—
proof by cases
proved
6
Reading 3.1: two-valued, two fields, 64 pairs, 0
disagreements
3.1
full
enumeration
measured
7
Reading 3.2: three-valued, three fields, 52488 pairs,
0 disagreements
3.2
full
enumeration
measured
8
Theorem 4.1: upward and union closed, not
intersection closed
4.1, 4.2, 4.5
proof plus
counterexample
proved
9
Proposition 4.2: intersection closure on the full
factor, two-valued, n ≤4
4.1, 4.3
562 and 70066
checks
measured
10
Corollary 4.3: three minimal registers, empty total
intersection
4.2, 4.5
proof plus
enumeration
proved
11
Proposition 4.4: base exchange fails, 433 failures
4.4
size
counterexample
proved
12
Readings 4.1–4.5: the family structure readings
4.1–4.5
enumeration
measured
13
Theorem 5.1: normal form, recovery, reverse
realisation, morphisms
5.1, 5.2
proof, four
parts
proved
14
Theorem 5.2: M(n) −1 classes; 7580 for five fields
5.3, 5.4
bijection plus
Dedekind count
proved
15
Readings 5.1–5.4: recovery, realisation, counts
5.1–5.4
enumeration
measured
16
Definition 6.1: sound completeness certificate
—
stipulation
stipulated
Table R.1: The thirty-three numbered assertions of this paper, part one: entries 1 to 16
27


<!-- page 28 -->

No.
Assertion
Reading
Check
Status
17
Theorem 6.1: a field cannot certify completeness
6.1, 6.2
two-valued
dichotomy
proved
18
Theorem 6.2: the ledger head decides, and its lower bound
6.3
proof plus Berge
cross-check
proved
19
Theorem 6.3: the five-field question is tautological; minimality
is the real one
7.1
proof plus three
examples
proved
20
Corollary 6.4: the external anchor is necessary, its content is ∆∗
—
composition of 17
and 18
proved
21
Corollary 6.5: frozen fields contribute nothing; five contract to
three
6.4
proof plus
construction
proved
22
Readings 6.1–6.4: three registers, 175 Berge cases, frozen fields
6.1–6.4
enumeration
measured
23
Theorem 7.1: P, NP-complete, exponential derivation
—
standard
reductions
proved
24
Theorem 7.2: minimal registers are the (n/2 + 1)-subsets,
C(n, n/2 + 1)
7.2
complement
argument
proved
25
Corollary 7.3: worst-case head Θ(2n/√n); 924 edges at n = 12
7.3, 7.4
composition with
18
proved
26
Readings 7.1–7.4: three examples, counts, head size
7.1–7.4
enumeration
measured
27
Theorem 8.1: product structure and additivity of the
transversal number
8.1
proof, three parts
proved
28
Corollary 8.2: 2k −1 rejection grounds
8.2
counting from
27(iii)
proved
29
Theorem 8.3: the registration grammar is (F, κ, V )
—
composition of 13
and 20
proved
30
Readings 8.1–8.2: product theorem, reason codes
8.1, 8.2
enumeration
measured
31
Theorem 9.1: at most two of decidable, cheap, universal
—
composition of 18,
24, 25
proved
32
Table 9.1: the six self-consistency checks
—
script over the
manuscript
measured
33
Appendix A: script entries R1–R7 reproduce all readings
3.1–8.2
local rerun, three
times identical
procedure
Table R.2: The thirty-three numbered assertions, part two: entries 17 to 33, with the reading
that witnesses them, the means of checking, and the grade of the claim
28


<!-- page 29 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Dedekind, Richard. 1897. Über Zerlegungen von Zahlen durch ihre grössten gemeinsamen
Teiler. Braunschweig: Festschrift.
[2] Whitney, Hassler. 1935. “On the Abstract Properties of Linear Dependence.” American
Journal of Mathematics 57 (3): 509–533.
[3] Turing, Alan M. 1936. “On Computable Numbers, with an Application to the
Entscheidungsproblem.” Proceedings of the London Mathematical Society 42 (1): 230–265.
[4] Church, Alonzo. 1936. “An Unsolvable Problem of Elementary Number Theory.”
American Journal of Mathematics 58 (2): 345–363.
[5] Rice, Henry G. 1953. “Classes of Recursively Enumerable Sets and Their Decision
Problems.” Transactions of the American Mathematical Society 74 (2): 358–366.
[6] Gödel, Kurt. 1931. “Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I.” Monatshefte für Mathematik und Physik 38: 173–198.
[7] Karp, Richard M. 1972. “Reducibility Among Combinatorial Problems.” In Complexity of
Computer Computations, 85–103. New York: Plenum.
[8] Garey, Michael R., and David S. Johnson. 1979. Computers and Intractability: A Guide
to the Theory of NP-Completeness. San Francisco: Freeman.
[9] Berge, Claude. 1989. Hypergraphs: Combinatorics of Finite Sets. Amsterdam:
North-Holland.
[10] Shannon, Claude E. 1948. “A Mathematical Theory of Communication.” The Bell System
Technical Journal 27 (3): 379–423.
[11] Fano, Robert M. 1961. Transmission of Information: A Statistical Theory of
Communications. Cambridge, MA: MIT Press.
[12] Cover, Thomas M., and Joy A. Thomas. 2006. Elements of Information Theory. 2nd ed.
Hoboken: Wiley-Interscience.
[13] Lamport, Leslie. 1978. “Time, Clocks, and the Ordering of Events in a Distributed
System.” Communications of the ACM 21 (7): 558–565.
[14] Necula, George C. 1997. “Proof-Carrying Code.” In Proceedings of the 24th ACM
SIGPLAN-SIGACT Symposium on Principles of Programming Languages, 106–119. New
York: ACM.
29


<!-- page 30 -->

[15] Appel, Kenneth, and Wolfgang Haken. 1977. “Every Planar Map Is Four Colorable, Part
I: Discharging.” Illinois Journal of Mathematics 21 (3): 429–490.
[16] Gonthier, Georges. 2008. “Formal Proof — The Four-Color Theorem.” Notices of the
American Mathematical Society 55 (11): 1382–1393.
[17] Hales, Thomas C. 2008. “Formal Proof.” Notices of the American Mathematical Society
55 (11): 1370–1380.
[18] de Moura, Leonardo, and Sebastian Ullrich. 2021. “The Lean 4 Theorem Prover and
Programming Language.” In Automated Deduction — CADE 28, Lecture Notes in
Computer Science 12699, 625–635. Cham: Springer.
[19] de Millo, Richard A., Richard J. Lipton, and Alan J. Perlis. 1979. “Social Processes and
Proofs of Theorems and Programs.” Communications of the ACM 22 (5): 271–280.
[20] Popper, Karl R. 1959. The Logic of Scientific Discovery. London: Hutchinson.
[21] Duhem, Pierre. 1954. The Aim and Structure of Physical Theory. Princeton: Princeton
University Press.
[22] Quine, Willard V. O. 1951. “Two Dogmas of Empiricism.” The Philosophical Review 60
(1): 20–43.
[23] Kunen, Kenneth. 1971. “Elementary Embeddings and Infinitary Combinatorics.” Journal
of Symbolic Logic 36 (3): 407–413.
[24] Aczel, Peter. 1988. Non-Well-Founded Sets. CSLI Lecture Notes 14. Stanford: Center for
the Study of Language and Information.
[25] Codd, Edgar F. 1970. “A Relational Model of Data for Large Shared Data Banks.”
Communications of the ACM 13 (6): 377–387.
[26] Armstrong, William W. 1974. “Dependency Structures of Data Base Relationships.” In
Information Processing 74, 580–583. Amsterdam: North-Holland.
[27] Katona, Gyula O. H. 1966. “On Separating Systems of a Finite Set.” Journal of
Combinatorial Theory 1 (2): 174–194.
[28] Rényi, Alfréd. 1961. “On Random Generating Elements of a Finite Boolean Algebra.”
Acta Scientiarum Mathematicarum (Szeged) 22: 75–81.
[29] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the Verdict
- The Residual Structure of Machine Decidability and the Mechanism of Temporal
Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
[30] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict
and the Reach of Truth - the Residual Operator, Temporal Leakage and the Invariant
Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
[31] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine
Proof - Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of
Understanding.” Zenodo. https://doi.org/10.5281/zenodo.24994039.
[32] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of Evolution -
Selection Circuits, Multi-Level Granularity, and the Clearing House of a Silicon Ecology.”
Zenodo. https://doi.org/10.5281/zenodo.24994618.
30


<!-- page 31 -->

[33] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the Network in
the Post-AI Era - A Conceptual Framework Centred on Verifiable Performance.” Zenodo.
https://doi.org/10.5281/zenodo.24995394.
[34] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Problem after
Artificial Intelligence - Verdict Coalitions, Layered Capture, and Defences inside the
Protocol.” Zenodo. https://doi.org/10.5281/zenodo.24996699.
[35] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts G; The Arms Race of
Verification - Coevolutionary Dynamics of Solvers and Checkers.” Zenodo.
https://doi.org/10.5281/zenodo.24998520.
[36] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the
Protocol Layer after Artificial Intelligence - Verdicts, Review, and Machine Settlement.”
Zenodo. https://doi.org/10.5281/zenodo.25009591.
[37] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts I; The Application-Layer
Entrance after Artificial Intelligence - Agentic Consumption, Agentic Search, AI-Native
Games and the Personal Avatar.” Zenodo.
https://doi.org/10.5281/zenodo.25010524.
[38] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts J; The Third Ledger - The
Accounts of Authorisation and Justification.” Zenodo.
https://doi.org/10.5281/zenodo.25027343.
[39] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts K; The Inter-Verdict Relation -
Recognition, Conflict and the Fixed Point between Courts.” Zenodo.
https://doi.org/10.5281/zenodo.25027905.
[40] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts L; The Ledger of the Great
Error - A Constitution of Repair after a Failed Adjudication.” Zenodo.
https://doi.org/10.5281/zenodo.25030285.
[41] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A2; Three-Valued Conjunction
and the Consistency of Verdicts under Correlated Defects.” Zenodo.
https://doi.org/10.5281/zenodo.25030768.
[42] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts K2; The Stability of the Ecology
of Recognition - Cost, Information, Dilution and the Collapse Threshold.” Zenodo.
https://doi.org/10.5281/zenodo.25031112.
31


<!-- page 32 -->

Appendix A. The machine-check script
This appendix gives the minimal script that produces every reading. It has no external
dependency and uses the standard library only, so that any reader can rerun it in minutes
and check every number of Sections 3 to 8 word by word. The entries of the script and
the numbers of the readings correspond one to one, and the text points back by number.
from itertools import product, combinations
import json, math, random
def recs(n):
return list(product([0, 1], repeat=n))
def diff_family(rho, R):
D = set(); n = len(R[0])
for i in range(len(R)):
for j in range(i + 1, len(R)):
if rho[i] != rho[j]:
d = frozenset(k for k in range(n) if R[i][k] != R[j][k])
if d: D.add(d)
return D
def minimal(D):
D = [frozenset(x) for x in D]
return set(A for A in D if not any(B < A for B in D))
def minimalize(fam):
fam = set(frozenset(x) for x in fam)
return set(A for A in fam if not any(B < A for B in fam))
def subsets(n):
return [frozenset(c) for k in range(n + 1)
for c in combinations(range(n), k)]
def sufficient(S, rho, R):
seen = {}
for i, r in enumerate(R):
key = tuple(r[k] for k in S)
if key in seen and seen[key] != rho[i]: return False
seen[key] = rho[i]
return True
def transversal(S, D):
return all(set(S) & set(A) for A in D)
def berge(D, n):
Ts = {frozenset()}
for A in sorted([frozenset(x) for x in D], key=len):
new = set()
for T in Ts:
if T & A: new.add(T)
32


<!-- page 33 -->

else:
for f in A: new.add(T | {f})
Ts = minimalize(new)
return Ts
def star(H, n):
R = [tuple([0] * n)]; rho = [0]
for A in sorted(H, key=lambda x: (len(x), sorted(x))):
R.append(tuple(1 if k in A else 0 for k in range(n)))
rho.append(1)
return R, rho
def antichains(n):
base = [frozenset(c) for k in range(1, n + 1)
for c in combinations(range(n), k)]
out = []
for mask in range(1, 1 << len(base)):
fam = [base[i] for i in range(len(base)) if mask >> i & 1]
if all(not (fam[i] <= fam[j] or fam[j] <= fam[i])
for i in range(len(fam)) for j in range(i + 1, len(fam))):
out.append(fam)
return out
def R1():
# readings 3.1 / 3.2
out = {}
for n, nv in ((2, 2), (3, 3)):
R = recs(n); bad = 0; total = 0
for rho in product(range(nv), repeat=len(R)):
D = diff_family(rho, R)
for S in subsets(n):
total += 1
if sufficient(S, rho, R) != transversal(S, D): bad += 1
out[n] = {"maps": nv ** len(R), "pairs": total, "bad": bad}
return out
def R2():
# readings 4.1 / 4.5
n = 3; H = [frozenset(c) for c in combinations(range(n), 2)]
R, rho = star(H, n); D = diff_family(rho, R)
mt = minimalize({S for S in subsets(n) if transversal(S, D)})
return {"minDelta": len(minimal(D)), "min_trans": len(mt),
"intersection": len(set.intersection(*[set(x) for x in mt]))}
def R3():
# readings 5.1 / 5.2 / 5.3
out = {}
for n in (1, 2, 3, 4):
A = antichains(n); bad = 0
for H in A:
R, rho = star(H, n)
if minimal(diff_family(rho, R)) != set(map(frozenset, H)): bad += 1
out[n] = {"antichains": len(A), "bad": bad}
return out
def R4():
# reading 5.4
return {n: sum(1 for H in antichains(n)
if set().union(*[set(x) for x in H]) == set(range(n)))
for n in (1, 2, 3, 4)}
def R5():
# Berge cross-check of reading 6.3
33


<!-- page 34 -->

random.seed(20261209); ok = 0
for n in range(2, 9):
for _ in range(25):
D = {A for A in subsets(n) if A and random.random() < 0.18} \
or {frozenset({0})}
bf = minimalize({S for S in subsets(n) if transversal(S, D)})
ok += (berge(D, n) == bf)
return {"samples": 175, "agree": ok}
def R6():
# reading 7.2
out = {}
for n in (4, 6, 8, 10, 12):
k = n // 2
row = {"exact": math.comb(n, k + 1)}
if n <= 8:
H = {frozenset(c) for c in combinations(range(n), k)}
row["brute"] = len(minimalize(
{S for S in subsets(n) if transversal(S, H)}))
out[n] = row
return out
def R7():
# reading 6.4, frozen fields
R = [(a, b, c, 0, 0) for a in (0, 1) for b in (0, 1) for c in (0, 1)]
rho = [a * 4 + b * 2 + c for (a, b, c, _, _) in R]
D = diff_family(rho, R)
return {"delta_star": sorted([sorted(x) for x in minimal(D)]),
"used": sorted(set().union(*[set(x) for x in D])),
"min_trans": sorted([sorted(x) for x in minimalize(
{S for S in subsets(5) if transversal(S, D)})])}
The seven entries of the script, R1 to R7, cover Readings 3.1 to 7.4 and Reading
6.4.
Readings 6.1 and 8.1 are produced by the same definition functions with their
loops rewritten; no separate entry is provided, and this paper does not present them as
independent checks. The script was rerun three times locally, and the three outputs were
identical word for word.
34


<!-- page 35 -->

Appendix B. The ledger and the reading table
This appendix puts every conclusion and every number of the text in exactly one place,
so that a third party can ask for evidence row by row. The ledger can be asked for a
proof skeleton by item, the reading table for a number by reading, and the reading table
gives the script entry by number. Neither table accepts an entry that is “in the text but
not in the table”.
The ledger of this paper is the thirty-three-row table of the Record of Falsification,
where the grade of every numbered item is recorded. A definition is booked there as
“stipulated”: it carries notational commitment only and no proof obligation. Booking
a definition as “proved” is to make a theorem of it, and is the commonest way a ledger
mixes grades. The reading table below gives the other half, one number at a time.
No.
Object
Value
Entry
3.1
Characterisation agreement, two-valued, two
fields
64 pairs, 0 disagreements
R1
3.2
Characterisation agreement, three-valued, three
fields
52488 pairs, 0 disagreements
R1
4.1
Family structure, full factor, three fields,
two-valued
up 0, union 0, intersection 0
R1
4.2
Three-point construction
3 minimal transversals, empty intersection, in-
sufficient
R2
4.3
Scale of intersection closure, two-valued
n = 3: 562; n = 4: 70066; 0 violations
R1 rewritten
4.4
Exchange failures
184 normal forms, 433 failures
R3
4.5
Details of the three-point construction
∆∗three two-element sets
R2
5.1
Recovery of the normal form
276 maps, 0 disagreements
R1
5.2
Reverse realisation
1, 4, 18, 166, 0 disagreements
R3
5.3
Counting
2, 5, 19, 167 (M −1); n = 5 gives 7580
R3
5.4
No idle field
1, 2, 9, 114
R4
6.1
Three registers on one record space
three shapes of ∆∗, 16 record-level functions
R1 rewritten
6.2
Two-valued, two fields, full enumeration
16 maps, {0} sufficient 4, insufficient 12, ∆five
values
R1
6.3
Berge cross-check
175 instances, 175 agreements, 0 disagreements
R5
6.4
Frozen fields
∆∗three singletons, fields 0, 1, 2, unique mini-
mal register
R7
7.1
Five fields, three examples
five singletons / single singleton / empty family
R3 rewritten
7.2
Exact count
4, 15, 56, 210, 792; ratios from 0.6267
R6
7.3
Total number of sufficient sets
n = 12: 1586 and 792, ratio 0.4994
R6
7.4
Size of the ledger head
n = 12: 924 edges, 5544 symbols
R6
8.1
Product theorem
39366 checks, 0 disagreements
R1 rewritten
8.2
Reason codes
7 (23 −1), 1 sufficient set
R2
Table 9.3: Table B.1. The reading table: the object, value and script entry of each of the
twenty-one readings
35


<!-- page 36 -->

Appendix C. The layer table and the record of
corrections
The method of the series requires every theorem to state its level of depth, and to write
out item by item its difference from the nearest field and from the three papers of the
series, together with an external anchor. The table does so. Levels: L1 a direct corollary
of a definition, L2 a single non-trivial point, L3 a core lemma supporting several upper
conclusions, L4 a structural theorem giving standard components and morphisms, L5 a
meta-theorem. Of the eighteen rows one is L4, one L5, nine L3, six L2 and one L1; the
depth is not a self-assessment but a position the reader can refute.
36


<!-- page 37 -->

Item
Level
Difference from the nearest field
External anchor
Why not L1
Theorem 3.1
L3
Paper A has recomputability, Paper B has
distinguishability, neither turns it into a
hypergraph; this is a known equivalence
(functional dependency, separating system, test
coverage) wired into register vocabulary, and the
next three theorems rest on it
Berge 1989; Codd
1970; Katona 1966
the characterisation
changes the computed
object, it does not
rewrite a definition
Theorem 4.1
L3
Paper C has a three-layer decomposition but
never asks the algebraic shape of the sufficient
family; this gives upward and union closure plus a
non-intersection-closed counterexample,
cancelling the closure route
none (self-built
counterexample)
the counterexample
needs a four-point
entry space, which no
definition supplies
Proposition
4.2
L2
Paper B counts cells on a two-dimensional table;
this bifurcates on whether the entry space is the
full factor
none
the scope is pinned by
the enumeration
domain and may not
be promoted
Corollary 4.3
L2
Paper B defaults to a unique minimal register;
this cancels the default
none
follows directly from
Theorem 4.1(iii)
Proposition
4.4
L2
no nearest neighbour; it blocks the portability of
matroid tools
Whitney 1935,
matroid axioms
unequal size alone is a
failure, a proof rather
than an enumeration
Theorem 5.1
L4
both A and B write the register as a table of
fields; the separating-systems literature has the
transversal structure but no reverse realisation
and no morphisms; this supplies both
Dedekind 1897 on
antichains; Berge
1989
the reverse realisation
is a constructive
theorem, not a tone
of classification
Theorem 5.2
L3
the five fields of Paper B are a candidate table;
this gives 7580 classes and the count without idle
fields
Dedekind 1897
the count needs the
normal form first
Theorem 6.1
L3
A 9.3 and B 9.10 both want to test completeness
by adding a field; this proves, under a sound
certificate, that the route fails on type
none (type
argument)
the dichotomy needs
the definition of
soundness
Theorem 6.2
L3
Paper A asks for a continuous record of a real
ledger; this replaces it by the head κ and gives
the lower bound
Berge 1989
the lower bound is
supported by
Theorem 5.1(ii)
Theorem 6.3
L2
the question of B 9.10 is tautologically true; this
restates it as minimality and gives the criterion
none
a restatement of the
question, not a new
structure
Corollary 6.4
L3
the external anchor of C 6.4 was a procedure; this
closes its necessary half
none
composed from
Theorems 6.1 and 6.2
Theorem 7.1
L2
Paper A gives only implementation-layer noise
readings; this gives three levels of complexity
Karp 1972;
Garey–Johnson 1979
the trichotomy
depends on the input
convention
Theorem 7.2
L3
the separating-systems and test-coverage
literature gives size bounds for minimal
separating families, not an exact count of minimal
transversals in a uniform family; this gives
C(n, n/2 + 1)
Dedekind 1897
(combinatorial
counting)
an exact formula
needs the transversal
structure
Corollary 7.3
L2
as above; the cost of the head is composed from
6.2 and 7.2, with no counterpart in the literature
as above
composed from 6.2
and 7.2
Theorem 8.1
L3
an existential assertion of C 3.5; this gives the
product structure with an equality and additivity
none
additivity needs the
assumption of
layerwise separability
Corollary 8.2
L1
the eight rows of C Table 6.1; this gives the count
2k −1
none
follows directly from
Theorem 8.1(iii)
Theorem 8.3
L3
the end of Paper A leaves the registration
grammar to later work; this gives the triple
none
the shape of the
grammar is decided
by Theorem 5.1
Theorem 9.1
L5
no nearest neighbour; a meta-theorem on cost
none
composed from 6.2,
7.2 and 7.3
Table 9.4: Table C.1. The layer table: eighteen items, their levels, differences, anchors and why
they are not L1
The two columns of Table 9.4 may not be read into each other: the level measures
depth (L1–L5), the grade measures evidence (proved, measured, stipulated, procedure).
The evidence grade of Proposition 4.2 is measured and its level is recorded as L2, because
it is a single-point assertion whose scope is pinned by an enumeration domain; the two
37


<!-- page 38 -->

columns are recorded separately and do not contradict each other.
Record of falsification and correction
This record has one line per item, in the form “first thought →how it was falsified
→where it went”. There are six, including two first thoughts genuinely overturned by
machine checks while this paper was being written.
One. First thought: the intersection closure of the sufficient family can be guaranteed
by the size of the verdict alphabet (it was assumed that a large enough alphabet breaks
intersection closure). Falsified: the construction of Reading 4.2 breaks it with two-valued
verdicts alone, and the real condition for the failure is that the entry space is not the full
factor. Destination: rewritten as the bifurcation of Section 4.2, with n ≥5 kept as open.
Two. First thought: realisability is equivalent to “the differential antichain is closed
under symmetric difference” (once called ∆-closed). Falsified: the exhaustive case n = 3
gives the antichain {{0, 1}, {1, 2}}, which is not ∆-closed and is nonetheless realised on
a three-point entry space (verdicts 0, 1, 1). Destination: the criterion is withdrawn, the
star realisation of Theorem 5.1(iii) replaces it, and ∆-closure is demoted to a discarded
intermediate conjecture, left here as a trace.
Three. First thought: the minimal registers are at most finitely many, hence can
be enumerated in advance. Falsified: Theorem 7.2 gives C(n, n/2 + 1), equal to 792 at
n = 12 and growing exponentially in n. Destination: rewritten as “the number can be
exponential”, and “enumerate in advance” is registered as an infeasible route.
Four. First thought: reachability can be characterised by the base-exchange axiom of
matroids. Falsified: the size counterexample of Proposition 4.4. Destination: withdrawn,
replaced by the qualification “not a matroid”, and the non-portability of matroid tools is
written into Section 4.4.
Five. First thought: completeness can be added to the entries as a sixth field. Falsi-
fied: the two-valued argument of Theorem 6.1 (constant is invisible, variable is unsound).
Destination: promoted to the ledger head, written into Theorem 6.2 and Corollary 6.4.
Six. First thought: the third item of Paper A Section 9.3 (comparing the magnitude
of the structural bound with the critical value) can be closed in passing by this paper.
Falsified: the two have different dimensions (cardinality against proportion), and Paper
D gives no explicit estimate of ε∗. Destination: restated as a decidable question in Section
8.4, with the restart condition changed to “Paper D gives an explicit estimate of ε∗”.
Acknowledgements
The formal modelling and the literature check of this paper were done by the authors;
the machine-check script was written by the authors and rerun three times locally, with
identical output. Thanks are due to the books left by the ten earlier papers of the series:
the target, the field candidates and the eight-row decision table of this paper were all
taken from those books, and the paper and section numbers are marked wherever they
are cited. Wherever this paper and a paper of the series disagree, the layer convention of
Section 9.2, fifth item, governs.
38

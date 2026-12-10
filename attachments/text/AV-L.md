

<!-- page 1 -->

AI Verdicts L; The Ledger of the Great Error - A
Constitution of Repair after a Failed Adjudication
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
Adjudicating institutions make errors, and some errors are already settled into
a large number of verdicts by the time they are found. This paper handles the
institutional problem after the discovery: how the wound is measured, how it is
disposed of, in what order it is repaired, and on what ground adjudication may
restart.
Four results form the body.
First, the affected set of verdicts can only be
computed from the dependency edges of the ledger; any measure that substitutes a
time slice for a dependency closure counts in verdicts that were never contaminated
and misses verdicts recomputed from the old certificate after the incident, and there
exist two ledgers whose verdict texts are identical item by item while their wounds
differ, so no text-only wound algorithm exists. Second, full rollback is in general
impossible: disposal divides into reversible, compensable and residual, and the
boundary is an exact inequality, the residual being empty if and only if the total
difference across the wound does not exceed the pledged pool. Third, the repair
order must respect a dependency partial order; the safe orders are exactly its linear
extensions, every order violating the partial order produces a re-traumatisation at
its first violation point, and the number of safe orders equals the number of linear
extensions, for which the six-node instance gives exactly twenty-five out of seven
hundred and twenty. Fourth, restarting trust needs three conditions at once, capital
in place, instrument replacement and public re-verification, none of which can sub-
stitute for another, because a separable aggregator cannot express a conjunction;
the paper proves the impossibility of additive aggregation and gives one failure
construction for the necessity of each condition. It further proves that the residual
may not be erased: erasing it makes two histories with different future obligations
share one ledger state, and every state-based audit then loses its resolution. The
appendices give the recomputation list, the criterion cards and the clause form of
the constitution of repair.
Keywords: great error; wound; predecessor closure; three-way disposal; repair order;
residual threshold; monotone ledger
1


<!-- page 2 -->

1
Introduction
1.1
Where the problem sits
A healthy adjudicating structure gives conditions of acceptance and disciplines of reg-
istration; the real quality of an institution is seen after the incident. At the moment a
deciding procedure is found to have a reliability defect, the institution no longer faces
the question of how to decide the next case correctly, but of how many verdicts already
settled on that procedure carry the contamination, whether they can be rolled back, what
to repair first, and on what ground to restart. In human courts these questions took the
form of reversal and retrial, and their handling depended on memory and archives. When
verdicts travel as machine certificates at scale, memory is no longer reliable and archives
are no longer readable, so the handling must be rewritten in computable form.
This paper handles four computable questions and nothing else: the wound, the three-
way disposal, the repair order and the conditions of restart. The four share one structure:
they take the dependency edges of the ledger as their only input, not time, not text, not
the declarations of an institution. That shared structure is the central claim of the paper
and its line of division from the existing discourse on incident handling.
1.2
Method
The method has four steps. First the ledger is written as a directed graph: the nodes
are verdicts, and the edges are of two kinds, the instrument edge from a verdict to
the instrument version it used, and the consumption edge from a downstream verdict
to an upstream verdict whose conclusion it read. Second the wound is defined as the
predecessor closure of a defective instrument version, and it is proved computable in
linear time, with counterexamples against the time-slice definition. Third the disposal
is written as a partition with one parameter, and one inequality decides whether the
residual is empty. Fourth the repair order is written as a linear extension of a partial
order, and the first-violation-point argument proves that a violation must re-traumatise.
Every step comes with a recomputable reading.
Three quantities matter for the
conclusions: the complexity of the closure, the threshold of the residual, and the count
of safe orders. All three are exactly computable on finite graphs and need no empirical
parameter.
1.3
Discipline and boundaries
Every theorem here comes with a complete proof; every quantity with a recomputable
reading; every assertion about the general case with the condition that makes it true,
never with the phrase in principle. The paper designs no incident-response process for
any concrete deciding procedure, estimates no real institution’s blast radius, and handles
no legal form of liability or compensation.
2


<!-- page 3 -->

1.4
Position in the literature
The technical tools come from four directions, and each needs its use and its limit stated.
Reachability and closure on graphs come from Tarjan’s linear-time tradition [14]:
given a directed graph and a source set, the predecessor closure is computable in linear
time, which turns the wound must be computed from dependency edges from a principle
into an executable requirement.
The data-provenance literature gives the formal semantics of dependency edges, and
the paper borrows its why layer without borrowing the polynomial-circuit representation,
because the graph here is a graph of verdicts and not a query circuit. The counting of
linear extensions belongs to combinatorial order theory: counting is hard in general, exact
for the tree and chain structures used here, and no closed form is expected in general
[15]. The semantics of fixed points and iteration come from Tarski and Kleene [16, 17]: a
monotone operator on a complete lattice has a least fixed point, and the Kleene iteration
converges to it from the bottom; the paper uses it for the stable state of disposal, that is
for disposing repeatedly until no new reversible item appears.
On the side of incident organisation and the falsification tradition, the paper takes
refutability as its criterion [7], refers to the study of high-reliability and high-risk organ-
isations [9, 10, 8], and absorbs the restraint with which the social process of proof and
the tradition of conjecture-refutation use the word proved [3, 4]. Background tools of
computability and formal proof are taken from the classical results [1, 2, 5, 6, 12, 13].
The four uses share one scale: only their computable part is used, never their asymp-
totic part. An asymptotic bound on a finite object writes an exactly computable quantity
as approximately, and the discipline of this paper is not to write approximately.
1.5
Four differences from the existing discourse on incidents
The first is quantification. The existing discourse uses the metaphor of a blast radius;
this paper uses the cardinality of a predecessor closure. The problem with the metaphor
is not that it is imprecise but that it cannot be checked: nobody can give a number
that a third party can recompute. The cardinality of a closure can be recomputed, being
uniquely determined by the dependency edges.
The second is that dependency decides and time does not. The existing discourse
takes the moment of the incident as the boundary; this paper takes the dependency
edges. The difference works in both directions, and the counterexamples of Chapter 3
give it: the time slice under-counts verdicts that consume the old certificate after the
incident, and over-counts verdicts that used a healthy certificate before it. A time slice
looks conservative and is in fact conservative in neither direction.
The third is that the residual is booked. The existing discourse treats disposal-finished
as a state; this paper treats it as a process with a residual. After disposal there remains
an unpaid part, and that part must be booked; if it is not, the ledger loses monotonicity,
and once monotonicity is lost the safety of the order is lost with it.
The fourth is indistinguishability as the criterion. The existing discourse asks whether
an institution is trustworthy; this paper asks whether there exist two histories that
produce the same state while differing in substance. The latter can be constructed and
therefore refuted; the former can only be believed and therefore cannot be refuted. Most
theorems here take that form, and the reason is stated: a criterion that cannot be refuted
is not a criterion but a posture.
3


<!-- page 4 -->

2
The Model
2.1
The ledger as a directed graph
The ledger L is a finite set of verdicts V together with a finite set of edges E. A verdict v
carries the artefact w(v), the value val(v), the issuing court s(v), the instrument version
inst(v), the time stamp t(v) and the layer ℓ(v). The edges are of two kinds: the instrument
edge from v to inst(v), which says that the certificate of v depends on that instrument
version; and the consumption edge from v to u, which says that v read and used the
conclusion of u when it was produced.
The dependency graph G = (V, E) may contain cycles: two verdicts may consume
each other as long as their time stamps do not form a causal cycle. The graph is not
required to be acyclic, because circular consumption occurs in practice, in mutual review,
and the closure computation is unharmed by cycles.
Definition 2.1 (Predecessor closure). Given a source set S ⊆V , its predecessor closure
cl(S) is the smallest set such that S ⊆cl(S) and, whenever v ∈cl(S) and (v, u) ∈E,
also u ∈cl(S).
Definition 2.2 (Wound). Let x be the defective instrument version. The wound W(x)
is cl({v : inst(v) = x}), the predecessor closure of all verdicts that directly depend on x.
The definition has two points. It uses dependency edges only, not time stamps; and
it takes predecessors rather than successors, because the contaminated objects are the
verdicts that used the defective certificate, not the verdicts that those verdicts used.
The direction is fixed by causality: certificates flow from upstream to downstream, so
contamination travels downstream, and if the edges point from downstream to upstream
the travel is along the forward direction of the edges, so the closure is the predecessor
closure.
2.2
Disposal and order
Definition 2.3 (Disposal action). A disposal assigns to every verdict in the wound one
action. There are three: withdrawal, which demotes the verdict from verified to void; com-
pensation, which keeps the verdict and covers its possible loss by a pledge; and retention,
which leaves the verdict unchanged and marks the residual. The three correspond to three
degrees of recoverability.
Every verdict in the wound carries two quantities: the book value Vi, the value already
realised in settlement, and the recoverable value ri, the part actually recoverable after
withdrawal or compensation, with 0 ≤ri ≤Vi. The pledged pool P is the resource
reserved for disposal and immediately usable.
The repair order is an ordering of repair operations: replacing an instrument version,
re-running affected verdicts, re-issuing affected verdicts, restarting settlement. The op-
erations depend on one another: replacement precedes re-running, re-running precedes
re-issuing, and upstream precedes downstream.
2.3
A necessary distinction: wound and error
The wound and the error must be distinguished. The wound is the set of contaminated
verdicts, a structural quantity uniquely determined by the dependency edges. The error
4


<!-- page 5 -->

is the mismatch between a verdict’s value and the true value, a semantic quantity deter-
mined by the checker and the artefact together. A verdict may lie inside the wound while
its value is correct, having used a defective certificate and arrived at the right conclusion,
and it may lie outside the wound while its value is wrong, having used a healthy certificate
with a biased checker.
The distinction fixes the form of disposal: the object of disposal is the wound and not
the error. Disposal does not ask whether a verdict is right; it asks whether the certificate
of that verdict is trustworthy. If the object were the error, disposal would degenerate into
re-adjudication, whose cost is independent of the size of the wound and proportional to
the number of errors, and the two magnitudes can differ by several orders of magnitude
at the time of an incident.
2.4
Read-set semantics: causality written as a definition
The preceding sections call four constraints causal and give only a verbal explanation,
which has one fatal weakness: it cannot be refuted. If someone says that an edge is not
causal, the author can only repeat that it is. This section writes causality into read sets
and write sets, so that whether an edge is causal becomes a computable judgement.
Definition 2.4 (Read set and write set). Let the state of the ledger consist of state units,
each with a version number. An operation, issuing a verdict, replacing an instrument,
consuming a certificate, is written o, and carries a read set R(o), the units read when o
executes, and a write set W(o), the units written when o executes.
The dependency edges are generated by two rules. First, the read-write conflict: a
precedes b exactly when W(a) ∩R(b)̸ = ∅.
Second, the version conflict: if a and b
write the same unit and b writes the newer version, then a precedes b, exactly when
W(a) ∩W(b)̸ = ∅and ver(a) < ver(b).
The two rules are all.
The four constraints are not declared, they are derived:
the instrument edge follows from a verdict reading the version unit of an instrument,
the verdict edge from a later verdict reading the certificate unit of an earlier one, the
consumption edge from a consuming operation reading the balance unit of a consumed
certificate, and the rule edge from a verdict reading a clause unit of the rule book. Each
intersection is non-empty, so each edge is causal.
Conversely, if a constraint cannot be written as such a non-empty intersection, it is
not causal but administrative: it constrains execution too, but its reason is not that
reading an old value produces an error, rather that the institution requires it. The two
must be booked in separate columns, because a causal edge cannot be violated without
error, while an administrative edge can be violated with only a compliance defect.
2.5
Safety and the linear extension
The main statement and the complete proof of the proposition that an execution order
is safe exactly when it is a linear extension of the partial order are in Section 5.2; this
section gives only the read-set correspondence and does not repeat the proof. Under
read-set semantics a safe order is read as: every unit read by an operation b carries the
value produced by the latest write to that unit in the execution order; this condition
corresponds line by line to the order satisfying all causal edges.
Which edges ought
to exist depends on how the read sets and write sets are drawn, and drawing them is
5


<!-- page 6 -->

modelling work rather than checking work: modelling belongs to people, checking to
machines.
2.6
Administrative and causal edges in separate columns
The administrative edge is more common in practice than the causal one, because institu-
tions attach orders that have no technical reason but must be obeyed, such as announce
before execute, or file before issue. These orders do not satisfy a read-write intersection,
and violating them does not necessarily produce a wrong reading, but it produces a
compliance defect.
The separate-column format needs three columns: the edge, its type, causal or ad-
ministrative, and the consequence of violation, wrong reading or compliance defect.
Misbooking an administrative edge as causal inflates responsibility, turning a breach
into an error; misbooking a causal edge as administrative deflates it, turning an error
into a breach. Both directions misplace the attribution of the wound, so the separation
is not a formality but a precondition of accountability.
One checkable criterion is this: for each edge ask whether there exists an execution
order that keeps every read at its latest value when the edge is violated. If such an order
exists the edge is administrative, if not it is causal. The criterion can be run edge by
edge, by deleting the edge, recomputing the closure, and asking whether a linear extension
exists in which every read is correct.
3
The Wound Can Only Be Computed from
Dependency Edges
3.1
The closure is computable
Theorem 3.1. Given G and a source set, the wound W(x) is computable in linear time
O(V + E).
Proof. Reverse the edges and traverse from the source set by breadth-first or depth-first
search; the visited set is the predecessor closure. Each node enters the queue at most
once and each edge is examined at most once, so the time is O(V + E). For correctness,
a node is visited exactly when it has a path to the source set, and such a path is exactly
what Definition 2.1 describes by repeatedly taking predecessors.
The value of the theorem is not the algorithm but the checkable bound it gives: any
process that claims the wound requires human judgement is giving up a linearly com-
putable quantity. The reason for giving it up may be that the ledger has no dependency
edges, but it cannot be that the wound is inherently incomputable.
3.2
Counterexamples against the time slice
Many incident responses take the moment of the incident as the boundary and count in
every verdict issued before it. This errs in both directions.
Counterexample one, the consistent case. Let u be issued after the incident with a
certificate entirely from a healthy version y, unrelated to x. By the time slice u is after
6


<!-- page 7 -->

the incident and not in the wound; by the closure u does not depend on x and is not in
the wound. The two agree, so this case is no refutation.
Counterexample two, under-count, the dangerous direction. Let u be issued after the
incident with an instrument pointer directly to x. By the time slice u is out; by the
closure u depends on x and is in.
Counterexample three, under-count, the dangerous direction. Let u be issued after
the incident with a certificate from a healthy version y, but let u consume a verdict p
issued before the incident which depends on x. By the time slice u is out; by the closure
u consumes p and p depends on x, so u is in.
Counterexample four, over-count, the conservative direction. Let p be issued before
the incident with a certificate from a healthy version y, unrelated to x. By the time slice
p is in; by the closure p does not depend on x and is out.
Of the four, two and three under-count and four over-count, which shows that the
time slice is neither safe in the dangerous direction nor consistent in the conservative
one: it is not a conservative approximation but a quantity unrelated to the dependency
structure. Counterexample three deserves emphasis because it shows that contamination
travels forward across the moment of the incident: a verdict issued afterwards is still part
of the wound as long as it consumed the product of an old certificate, and this is the
point most easily overlooked in practice, since a verdict issued after the incident looks
new and therefore clean.
3.3
Text is insufficient to identify the wound
Theorem 3.2. There exist two ledgers L1 and L2 whose verdict texts are identical item
by item while their wounds differ; hence no wound algorithm reads verdict texts only.
Proof. The text is the visible fields of a verdict: artefact, value, issuing court, layer,
time stamp. The pointer fields, the instrument version and the consumption edges, are
not part of the text. Let L1 contain two verdicts a and b with the same text. Let the
instrument pointer of a point to x, the defective version, and that of b to y, a healthy
one. Let L2 have the same texts but with the pointers interchanged. The two ledgers
have the same text multiset, while W(L1) contains a and not b and W(L2) contains b
and not a, so the wounds differ. Any function ϕ taking text only satisfies ϕ(L1) = ϕ(L2)
while the wounds differ, so ϕ cannot be the wound.
The strength of the theorem is that it excludes not some algorithm but every al-
gorithm: the wound is not a function of text but of text plus pointers. Any disposal
process taking text as its only input is therefore either under-counting or over-counting,
and cannot know in which direction it errs.
The institutional consequence is direct: the ledger must carry the pointers as explicit
fields, and the pointers must not be back-fillable. If pointers can be back-filled, then after
an incident they can be altered to shrink the wound, and the wound loses its objectivity.
This is the first clause of the constitution of repair, Appendix G.
3.4
Scale and the cost reading
Measurement 3.4. Table 3.1 gives the cost at three scales, counted as nodes plus edges.
At scale one, V = 1000, E = 3000, cost 4000; at scale two, V = 100,000, E = 400,000,
cost 500,000; at scale three, V = 107, E = 5×107, cost 6×107. On deterministic random
7


<!-- page 8 -->

before the incident
after the incident
moment tx
x: defective
source of W
p: healthy
not in W
v: points to x
in W, out of slice
u: consumes p
in W, out of slice
What the two measures disagree on. The time slice keeps p and drops v and u;
the dependency closure keeps v and u and drops p. The slice therefore over-counts
a healthy verdict and under-counts two contaminated ones, one of them issued after
the incident but reading an old certificate.
Figure 3.1: The wound against the time slice: the dependency closure keeps what the clock
drops and drops what the clock keeps.
graphs with ten per cent of nodes as sources, the closure of scale one contains 947 nodes,
0.947 of 1000, and that of scale two 98,084, 0.98084 of 100,000; the third scale is given
by the linear count and not actually generated. The closure proportion varies with the
graph structure, and the upper bound V + E does not. [Measured]
Scale
Nodes V
Edges E
Cost V + E
Order of time
scale one
1,000
3,000
4,000
milliseconds
scale two
100,000
400,000
500,000
seconds
scale three
10,000,000
50,000,000
60,000,000
minutes
Table 3.1: Wound scale and the cost of the closure
Table note. The cost is counted as V + E; the third scale is a linear count and no edges
are generated. The closure proportions are those of a random graph with ten per cent of
nodes as sources and vary with structure, while the upper bound does not.
The three readings show that the cost of the wound is linear in the size of the ledger
and not proportional to the size of the wound: a large wound costs no more to compute
than a small one. So the wound is too large to compute is not a technical limit but an
institutional choice, namely a ledger that recorded no pointers.
3.5
Cycles and strongly connected components
The ledger allows circular consumption, so the dependency graph may contain strongly
connected components, and the closure has a tidy property on them.
Lemma 3.3. Let C be a strongly connected component and v ∈W(x) with v ∈C. Then
C ⊆W(x).
8


<!-- page 9 -->

Proof. Let u ∈C. By strong connectivity there is a directed path from u to v. Since
v ∈W(x) and W(x) is a predecessor closure, every node on that path lies in W(x) as
well, the closure being closed under forward steps along edges. Hence u ∈W(x), and
since u was arbitrary in C, the whole component lies in the wound.
The lemma has a direct corollary: the wound is a union of strongly connected com-
ponents, not an arbitrary subset of nodes. Two uses follow.
Use one: the size of the wound is the sum of the sizes of its components, so the minimal
unit of disposal is a component and not a verdict. Disposing node by node disposes the
nodes of one component several times, and each disposal reads the undisposed nodes
of the same component, which produces a re-traumatisation. No linear extension exists
inside a component, so a component must be disposed as a whole.
Use two: the wound can be compressed for counting. If the wound holds k components
of sizes n1 to nk, the size of the wound is P ni while the number of decision variables is k.
When components are large the decision variables are far fewer than the nodes, and the
complexity of disposal is set by the number of components rather than by the number of
nodes.
The property also explains why circular consumption is harmful in practice: it merges
independently disposable nodes into components that must be disposed as a whole. One
mutual consumption edge can merge two independent wounds into one component, and
its cost is not additive but multiplicative.
3.6
More than one defective source
The definition so far assumes one source of defect, while in practice there are three, with
non-overlapping footprints: the instrument version, affecting every verdict certified by it;
the shared library version, affecting every checker calling the library, whatever instrument
it uses; and the rule book clause, affecting every verdict citing it. The union of the three
is the true wound. Computing only the instrument version misses the verdicts whose
instrument changed but whose library did not, and computing only the library misses
those whose library changed but whose instrument is independent.
Measurement 3.5.
The multi-source closure is still linear, at a constant equal to the
number of sources: O(k(V + E)) with k sources. With V = 1000, E = 5000 and k = 3
this is 18,000 visits against 6,000 for one source, only three times as many; the three-
source closure covers 994 of the 1000 nodes, 0.994. The real obstacle is identifying the
sources: whether a library version changed is often in the build system rather than the
ledger, and whether a clause changed often in the minutes of a meeting. [Measured]
Hence one bookkeeping requirement: every verdict must record three certificates, the
instrument version, the library version and the clause version, and a missing one makes
the certificate incomplete with a certification reading of zero. The responsibility follows:
a defective instrument falls on the issuer, a defective library on its maintainer with the
issuer bearing only failure to detect, and a defective clause on its maker.
The three
layers, wound, error and responsibility, need one more column, the source, or one batch
of wounds is charged to one person.
9


<!-- page 10 -->

3.7
A worked example with two intersecting sources
Measurement 3.6. Take six verdicts, two instruments I1 and I2, and one shared library
L1, with I1 on L1.v1 and I2 on L1.v2; the defective sources are I1 and L1.v1. By the
instrument source the wound is the three verdicts certified by I1; by the library source it is
the verdicts of all checkers calling L1.v1, which includes those three and two more issued
by another instrument I3 also on L1.v1. The union is five. Repairing only the instrument
source leaves the two verdicts of I3 defective while the ledger reports repaired and their
certification reading is one: the under-count is not one record but one source, and after
dropping a source the ledger believes itself consistent. Repairing only the library source
leaves the independent defect of I1 unrepaired. [Measured]
The reading is small and its structure is general: a multi-source under-count always
occurs where the number of sources is assumed to be one, and the collapse of Chapter 7
is worse here, because the collision is not two states into one but k sources into one mark,
with a loss of k −1 sources.
4
Three-Way Disposal and the Residual Threshold
4.1
The definition of the three-way disposal
Definition 4.1 (Three classes of disposal). For a verdict v in the wound, the class is
defined by the relation between the recoverable value r and the book value V . Reversible:
ri = Vi, the whole value recovered by withdrawal or compensation. Compensable: ri <
Vi and the difference can be covered by the pledge, that is some allocation satisfies P
differences ≤P. Residual: ri < Vi and the difference exceeds the usable pledge.
The term residual here means the part not cleared by the rollback and not covered
by the pledge; it is not the residual of paper B, which is the difference between a decision
output and the invariant core, and the two must not be mixed.
The three classes depend on one global quantity P, so the partition is not pointwise but
global: the same verdict is compensable while the pledge suffices and becomes residual
once the pledge is exhausted. This must be said in the definition, or the partition is
misread as an attribute of each verdict.
4.2
The partition is exhaustive and exclusive
Theorem 4.2. Given ri, Vi and P for the verdicts of the wound, the three classes form
a partition: every verdict belongs to exactly one.
Proof. For each verdict first ask whether ri = Vi: if so it is reversible, and it cannot
be in the other two classes, both of which require ri < Vi. If not, the difference di =
Vi−ri > 0, and one asks whether some allocation covers all differences out of P. If so it is
compensable, if not residual. The two judgements are exclusive and exhaustive, because
can be covered and cannot be covered are complements.
The theorem is trivial, and its triviality should not be disguised: the value of the
partition is not its difficulty but that it forces the process to answer, at every step,
whether the pledge is enough, instead of saying compensate as far as possible.
10


<!-- page 11 -->

Exhaustiveness has been checked by full enumeration: with V in four levels 0, 40, 60,
100, r in six levels 0, 20, 40, 60, 80, 100 and P in six levels 0, 20, 40, 60, 80, 100, 144
combinations fall as 24 reversible, 96 compensable and 24 residual, with no omission and
no double classification.
4.3
The exact threshold of the residual
Theorem 4.3. Write the total difference across the wound as D = P
i(Vi −ri). Then the
residual is empty if and only if D ≤P.
Proof. Let di = Vi −ri ≥0 and D = P di, and let P be the immediately usable cover.
Sufficiency: if D ≤P, allocate the pledge to the differences one by one, every difference
is covered, and the residual R = 0. Necessity: if D > P, no allocation covers more than
P, the uncovered difference is D−P > 0, so at least one verdict keeps a partly uncovered
difference and the residual is not empty. Together R = max(0, D −P), and the residual
is empty exactly when D ≤P.
The theorem gives a biconditional and not a sufficient condition.
In practice one
may not say the pledge suffices so there is no residual without checking D ≤P, nor say
there is a residual so the pledge must be short without checking how D is computed. The
computation of D must be frozen: Vi at the book value of settlement, ri at the recoverable
value of disposal. The two moments differ, D moves with them, and a moving D moves
the partition, so the constitution must fix the moment of D.
4.4
The biconditional of full rollback
Theorem 4.4. Full rollback is possible if and only if the recoverable value of every verdict
in the wound equals its book value.
Proof. Full rollback requires the value of every verdict to be recovered completely, that
is ri = Vi for all i. Conversely if all ri = Vi then D = 0 ≤P and by Theorem 4.3 there is
no residual and full rollback is realised.
The theorem explains why full rollback is almost always impossible: it requires every
verdict’s value to be fully recovered, and once settlement has occurred part of the value
has turned into irreversible consumption.
This is arithmetic rather than pessimism:
r < V is the normal case and r = V the exception.
One inference must be avoided: taking irreversibility as the proof of the theorem.
The existence of irreversible consumption is an economic fact and not a mathematical
theorem; the paper writes it as the parameter condition ri < Vi rather than as rollback is
impossible because consumption is irreversible. The former can be checked, by computing
D from V and r, and the latter can only be believed, and that difference is the main line
of division from the existing discourse.
4.5
Numerical readings
Measurement 4.5. Table 4.1 gives the partition under four parameter sets, the residual
computed directly from D −P without rounding.
Group one: V = (100, 100), r =
(100, 100), P = 0, D = 0, residual 0, reversible 2. Group two: r = (60, 60), P = 100,
D = 80, compensable 80, residual 0. Group three: P = 50, residual 30. Group four:
11


<!-- page 12 -->

r = (0, 0), P = 100, D = 200, compensable 100, residual 100. The four cover the cases
of zero and positive residual, and the boundary is exactly the comparison of D with P.
[Measured]
Group
Book V
Recoverable r
Pledge P
Diff D
Compensable
Residual
Reversible
one
(100, 100)
(100, 100)
0
0
0
0
2
two
(100, 100)
(60, 60)
100
80
80
0
0
three
(100, 100)
(60, 60)
50
80
50
30
0
four
(100, 100)
(0, 0)
100
200
100
100
0
Table 4.1: The four readings of the three-way disposal
Table note. D = P(V −r), residual = max(0, D −P), compensable = min(P, D),
reversible count is the number of verdicts with r = V . The four groups cover zero and
positive residual.
4.6
The iteration of disposal and the stable state
Disposal is a process and not an action: withdrawing one verdict invalidates the cer-
tificate of another downstream, which then becomes withdrawable, and so on until no
new reversible item appears. The process can be written as an iteration of a monotone
operator. Let T be the disposal operator: given a disposed set D, T(D) returns the
union of the verdicts newly disposable because the verdicts in D lost their validity. T
is monotone, its domain is the power set of the verdicts, and that is a complete lattice
under inclusion.
Proposition 4.6. Starting from the empty set and iterating Dk+1 = T(Dk) ∪Dk, the
process converges to the least fixed point in at most |W| rounds, and that fixed point is
the stable state of disposal.
Proof. Dk rises monotonically, being a union each round, and is bounded above by the
wound, so it stops growing after at most |W| rounds. At convergence D = T(D) ∪D, so
D is a fixed point, and since the iteration started from the empty set it is the least one
under inclusion.
The practical value is a termination criterion: the process need not prescribe a number
of rounds, it stops at the round with no new item, and the criterion is executable and
independent of any prior knowledge of the wound’s structure.
Measurement 4.7. The number of rounds is set by the reduction rate. With D0 = 100
and P = 50, a reduction of 40 per cent per round gives D1 = 60 and D2 = 36, stopping
after two rounds; a reduction of 20 per cent gives 80, 64, 51.2 and 40.96, stopping after
four. Halving the rate doubles the rounds, so a fall in efficiency shows up as a doubling
of cost. [Measured]
Once the stable state is reached the repair order begins, and its object is the disposed
set and not the original wound. This must be written into the process, or the order is
arranged on the original wound and disposes disposed nodes again.
12


<!-- page 13 -->

Aspect
Stop at D ≤P
Stop at W = ∅
What the ledger may record
what is cleared
the residual
the wound
either, with different fields
book state
closed
closed with a
residual
closed only in the first column
obligation
none unpaid
unpaid part
remains
must be booked as owed
Table 4.2: The two stopping rules and what each may record
Table note. The two rules are not equivalent: no wound does not mean no loss, and the
second column may not be read as the first.
5
The Order of Repair
5.1
The partial order
The set of repair operations is written O. A partial order ≤on it is generated by four
constraints: replacing an instrument version precedes re-running the verdicts of that
instrument; re-running precedes re-issuing; re-issuing an upstream verdict precedes re-
issuing a downstream one; disposal precedes restarting settlement.
Definition 5.1 (Repair partial order). The transitive closure of ≤is written ≤∗. A
repair sequence is a total ordering of O; the sequence is safe if and only if it violates no
order, that is, if a ≤b then a comes before b in the sequence.
The four constraints deserve individual explanation, because they are causal rather
than conventional. Replacement before re-running: without replacement the re-run still
uses the defective certificate. Re-running before re-issuing: without re-running the re-
issue signs the old value, and the signing itself becomes a new false entry. Upstream before
downstream: repairing downstream first makes the downstream read an unrepaired up-
stream, carrying the old contamination into the new conclusion. Disposal before restart:
restarting before disposal feeds the wound into a second settlement.
All four share one form: the depended-upon precedes the dependent. In one sentence:
repair proceeds against the direction of the dependency edges. That sentence is the source
of every ordering rule and the intuition of the theorem in the next section.
5.2
Safety is exactly the linear extension
Theorem 5.2. A repair sequence is safe if and only if it is a linear extension of (O, ≤).
Proof. Sufficiency: let the sequence be a linear extension; then for every operation a all
its predecessors come earlier. When a executes, the predecessors of the object it acts on
are already repaired, so a reads repaired conclusions and introduces no old contamination.
For all a, the sequence is safe.
Necessity: let the sequence not be a linear extension; then there is a pair a ≤b with
b earlier than a. Take the earliest such b. When b executes, its predecessor a has not
executed, so b reads an unrepaired conclusion; by the semantics of b, which consumes the
product of a or whose certificate comes from the instrument repaired by a, the product
of b carries the old contamination and constitutes a re-traumatisation. The sequence is
unsafe.
13


<!-- page 14 -->

The theorem turns order correctness from an empirical judgement into a combinatorial
object: the set of safe orders is exactly the set of linear extensions. That has two direct
uses: the freedom of a process can be measured by counting, and whether a process falls
inside the safe set can be checked by enumeration.
This section is the only place where the proposition is proved; Section 2.5 gives only
the read-set correspondence and does not repeat the proof.
5.3
A violation must re-traumatise, at the first violation point
Theorem 5.3. For any sequence that is not a linear extension, the first re-traumatisation
occurs at the first position whose predecessor has not executed.
Proof. Let σ be the sequence executed in order. Define k as the first position where
σ(k) has an unexecuted predecessor; such a k exists because the sequence is not a linear
extension. Before k every operation’s predecessors have executed, so no re-traumatisation
occurs. At k, σ(k) reads the unrepaired predecessor, which produces a re-traumatisation.
Hence the first one is exactly at k.
The practical meaning is that a wrong order need not wait for a post-mortem: the
first violation point exposes itself, because the product there carries old contamination,
detectable downstream. Order error is therefore detectable early, provided that the ledger
records the predecessor relation of every operation.
The reading is checked by full enumeration: the six-node instance has 720 permu-
tations, of which 695 are not linear extensions. By the first violation point: position 1
has 600, position 2 has 48, position 3 has 30, position 4 has 14, position 5 has 3. The
overwhelming majority are exposed at the front of the sequence.
This also explains why patching the order afterwards is ineffective: the patch is itself
in the sequence, and if its predecessor is unrepaired the patch also re-traumatises. A
violated order cannot be repaired by doing a few more steps, only by re-ordering. This
is the second clause of the constitution of repair, Appendix G.
5.4
Counting the safe sequences
Proposition 5.4. Let one instrument I carry m verdicts, with the constraint that I
precedes each of them. Then the number of safe sequences is m!.
Proof. I must come first, being the predecessor of all the verdicts and having no prede-
cessor of its own; the m verdicts have no constraints among them and can be permuted
freely, giving m! orders.
Readings: m = 1 gives 1, m = 2 gives 2, m = 3 gives 6, m = 4 gives 24, each checked
by enumeration, Appendix A.
Measurement 5.5. Two instruments I1 and I2 with I1 before I2; each instrument carries
two verdicts preceded by it; one consumption edge makes one verdict of I1 precede one
of I2. With six nodes the total number of total orders is 720 and the number of safe
orders is 25. The count is checked by testing each of the 720 permutations against the
six constraints. By the position of I2: I1 is necessarily first, while I2 need not be second;
if I2 is second the count is 12, third 9, fourth 4, fifth 0, and 12 + 9 + 4 + 0 = 25, agreeing
with the enumeration item by item. [Measured]
14


<!-- page 15 -->

I1
I2
V11
V12
V21
V22
replacement
consumption
Six nodes, one consumption
edge
total orders: 720
safe orders: 25 (0.034722)
by position of I2: 12, 9, 4, 0
width 3, height 3
without the edge: 40
Figure 5.1: The repair partial order of the six-node instance: replacement, re-running, re-issuing
downstream, and one cross-instrument consumption edge.
One trap must be flagged. If the consumption edge is oriented the other way, from the
consumed verdict to the consuming operation reversed, the decomposition becomes 12, 10,
3, 0, with the same total 25 but different items. Both decompositions are self-consistent,
differing only in the orientation. Here the orientation is: the consuming operation reads
the balance unit of the consumed certificate, so the edge points from the consumed to the
consumer; with that orientation the enumeration gives 12, 9, 4, 0. A recomputation that
arrives at 12, 10, 3, 0 should check the orientation before changing the total. An equal
total does not prove an equal decomposition, and only the decomposition shows that the
constraints were executed correctly.
Measurement 5.6.
Removing the consumption edge from Measurement 5.5 gives 40
safe orders. The constraints left are I1 before I2, I1 before its two verdicts and I2 before
its two. Enumeration of the 720 permutations gives 40, decomposed by the position of
I2 as 24, 12, 4, 0. [Measured]
The difference between Measurements 5.5 and 5.6 is 15, 2.08 per cent of 720. This
is the constraint cost of the consumption edge: one edge presses the safe orders from
40 to 25, pressing out 37.5 per cent. One edge can cut away more than a third of the
safe orders, so in a contingency plan the number of consumption edges determines the
complexity of disposal more than the number of verdicts does.
5.5
Measuring the non-commutativity
Given two operations a and b, if a ≤b they do not commute: doing b first produces a
re-traumatisation. If they are incomparable, exchanging them does not change safety but
may change cost.
Definition 5.7 (Inversion pair). The inversion count of a sequence is the number of pairs
violating the partial order, that is the number of pairs with a ≤b while b precedes a. An
inversion count of zero is equivalent to the sequence being a linear extension.
Proposition 5.8. For a sequence with a non-zero inversion count, the number of re-
traumatisations does not exceed the inversion count.
15


<!-- page 16 -->

Proof. Every re-traumatisation corresponds to a position k where at least one predeces-
sor is unexecuted, that is at least one inversion pair, namely that predecessor and the
operation executed after it. Different k correspond to different first elements of the later
predecessor-operation pairs, so the number of re-traumatisations does not exceed the
inversion count.
The bound is loose, but it gives a quantity usable for ordering: when the partial
order cannot be fully satisfied, for instance because resources force parallel execution,
one should choose the sequence with the smallest inversion count. This is a computable
optimisation, with the inversion count as objective and resource availability as constraint.
5.6
The lower bound of parallel execution
Disposal is rarely done serially, the time cost being too high. Parallel execution introduces
a new constraint: it may not change the partial order, so its structure must be set by the
width of the partial order. An antichain is a set of pairwise incomparable elements; the
width is the size of a largest antichain.
Proposition 5.9. If parallel execution does not stretch the total duration, the minimum
number of parallel channels equals the width of the partial order, and the shortest total
duration equals its height, the length of a longest chain.
This proposition follows from Dilworth’s chain decomposition [15]: the minimum
number of chains covering the set equals the width, and assigning one chain to one
channel gives the needed number of channels; the duration is set by the longest chain,
whose elements are pairwise comparable and must be serialised. The proof is not repeated
here, the result being standard in combinatorial order theory, and the partial order here
is small enough to check by enumeration.
Measurement 5.10.
For the six-node instance of Measurement 5.5, enumerating all
antichains gives width 3, with (I2, V11, V12) a largest one; enumerating all chains gives
height 3, with I1 →I2 →V21 a longest one. The shortest total duration is therefore 3
steps and the number of channels is 3. [Measured]
One contrast must be kept apart: width 3 is the width of the partial order with the
consumption edge; without it the same six nodes have width 4 and 40 linear extensions
instead of 25. The three-channel conclusion holds only while the consumption edge is
frozen into the partial order; if the plan treats it as an optional soft constraint the channels
must be 4, or the three-step schedule does not hold. Width is not a descriptive indicator
but a function of the constraint set, and any report of a width must report the constraint
set with it.
The pair gives an executable schedule: three steps, at most three operations in parallel
each. With two channels the duration necessarily exceeds three steps, since an antichain
of width 3 cannot be unfolded on two channels; with four channels the duration stays
at three and the fourth idles. The correct number is exactly the width: more is useless,
less is slow. The number of channels is a hard parameter set by the partial order, not a
soft parameter set by the budget: budget decides how many channels can be opened, the
partial order decides how many are needed, and when the two disagree disposal is either
slow or wasteful.
16


<!-- page 17 -->

Consumption edges
Safe orders
Share of 720
Split by I2
Marginal
drop
zero
40
0.055556
24 / 12 / 4 / 0
—
one
25
0.034722
12 / 9 / 4 / 0
15
two (converging)
18
0.025000
enumerated
7
two (common start)
20
0.027778
enumerated
5
two (crossing)
16
0.022222
enumerated
9
three
14
0.019444
enumerated
2
four
12
0.016667
enumerated
2
Table 5.1: Safe orders of the six-node instance under different consumption edges
Table note. The total number of total orders is always 720; a consumption edge is a
constraint between verdicts across the instrument boundary. Two edges divide into
converging, common-start and crossing types by orientation, with readings 18, 20 and
16.
Constraint set
Width
Largest antichain
Height
Longest chain
Channels
with the edge
3
(I2, V11, V12)
3
I1 →I2 →V21
3
without the edge
4
(V11, V12, V21, V22)
3
I1 →I2 →V21
4
Table 5.2: Parallel channels and the duration bound
Table note. Width is the size of a largest antichain and height the length of a longest
chain; channels = width, duration = height. Without the consumption edge the width
of the same six nodes rises to 4 while the height stays 3.
6
The Three Conditions of Restart
6.1
The definition of the three conditions
Restart means that after disposal the institution resumes issuing verdicts. The trust of
a restart is not the product of a declaration but of three readable quantities.
Definition 6.1 (Three ratios). Capital in place ρc: the pledge reserved for disposal has
actually arrived, read as the ratio of the arrived amount to the promised amount, in
[0, 1]. Instrument replacement ρi: the defective instrument version has been replaced and
the replacement has passed public collision, read as the ratio of replaced and collided units.
Public re-verification ρr: the disposal result has been verified externally, read as the ratio
of verified verdicts to the verdicts in the wound.
All three are ratios, readable by a third party, and none depends on self-declaration.
This is the only reason they can serve as conditions of restart: a self-certified quantity
cannot, because it is indistinguishable from not restarting.
6.2
The impossibility of additive aggregation
Before the threshold theorem, one class of plausible aggregators must be excluded. Some-
one will argue for a weighted sum of the three readings with a threshold. That argument
fails mathematically.
17


<!-- page 18 -->

Theorem 6.2. Let f : [0, 1]3 →[0, 1] be additively separable, f(x) = P3
k=1 akgk(xk) with
ak > 0, each gk non-decreasing, f(0, 0, 0) = 0 and f(1, 1, 1) = 1. If f satisfies that any
coordinate being zero forces f = 0, no such f exists.
Proof. From f(1, 0, 0) = 0 we get a1g1(1) + a2g2(0) + a3g3(0) = 0. All terms are non-
negative, since ak > 0 and gk is non-decreasing with gk(0) ≥0, hence a2g2(0) = a3g3(0) =
0 and a1g1(1) = 0. But a1 > 0, so g1(1) = 0, and by monotonicity g1 vanishes identically.
The same argument gives g2 ≡0 and g3 ≡0, so f ≡0, contradicting f(1, 1, 1) = 1.
The conclusion must be read accurately: it excludes separable weighted sums, not
all aggregators.
Non-separable aggregators satisfying the condition exist, the three-
dimensional minimum for one. The theorem moves the discussion from how large the
weights should be to the aggregation must be a non-separable conjunction, which is a
structural question and not a parameter question. That move has practical value: the
quarrel over weights can never converge, because any weight gives a positive reading
when one coordinate is zero; the form of a conjunction is unique, and only the threshold
remains to argue about.
6.3
Each condition is necessary
Theorem 6.3. Under a non-separable conjunctive form, each of the three conditions
is necessary: without any one of them there is a failure construction making restart
indistinguishable from no restart.
Construction one, missing capital. Let ρi = ρr = 1 and ρc = 0: the instrument is
replaced and the disposal verified, but no resource is reserved. The residual in the wound
cannot be compensated and the holders of downstream verdicts cannot be paid. With
a paying capacity of zero the restarted institution is financially indistinguishable from a
newly founded shell: neither can bear any new error. Restart does not hold.
Construction two, missing instrument replacement. Let ρc = ρr = 1 and ρi = 0:
resources and verification are present, but the defective version still serves. New verdicts
are produced by the same defective version and their certificates are of the same origin
as before the incident. Downstream cannot tell which verdict comes from the repaired
process. Restart does not hold.
Construction three, missing public re-verification.
Let ρc = ρi = 1 and ρr = 0:
resources and replacement are present, but the disposal result has not been externally
verified. Its correctness rests on the institution’s own declaration, and on the ledger a
declaration changes no state while only a verification record does. Externally, disposed
and claimed disposed are indistinguishable. Restart does not hold.
All three constructions share the form indistinguishability: remove one condition and
there is a pair of situations with the same ledger state and different actual risk. That is
the form generalised in Section 7.1.
6.4
The threshold equivalence
Theorem 6.4. Let the aggregation be the three-dimensional minimum and the threshold
τ ∈(0, 1]. Then min(ρc, ρi, ρr) ≥τ if and only if all three ratios are at least τ.
Proof. min ≥τ is equivalent to each component being at least τ, by the definition of the
minimum.
18


<!-- page 19 -->

The theorem is trivial, and its triviality is exactly its merit as an institutional clause:
the clause can be checked item by item, with no explanatory comprehensive consideration.
That is why the paper argues for a conjunction rather than a weighted sum: a conjunction
can be audited, a weighted sum can only be argued.
6.5
Numerical readings
Measurement 6.5.
With τ = 0.8, Table 6.1 gives the judgement of five situations,
all computed by the minimum against the threshold. Situation four misses by 0.01 and
still fails: the threshold distinguishes reached from not reached and does not reward
proximity. [Measured]
Situation
Capital ρc
Instrument ρi
Verification ρr
Minimum
Verdict
Gap
one
0.90
0.85
0.80
0.80
pass
none
two
0.90
0.70
0.95
0.70
fail
instrument
three
0.50
1.00
1.00
0.50
fail
capital
four
1.00
1.00
0.79
0.79
fail
verification
five
1.00
1.00
1.00
1.00
pass
none
Table 6.1: The judgement of the three conditions of restart (τ = 0.8)
Table note. min = min(ρc, ρi, ρr); the gap column names the condition below the
threshold. Situation four misses by 0.01 and still fails, the threshold distinguishing
reached from not reached.
6.6
The three ratios must be read at one moment
The three conditions are ratios, and a ratio has a weakness easily overlooked: its reading
depends on the moment of observation.
Theorem 6.6. If the three ratios may be read at different moments, there exist two
histories whose recorded triples are identical while the actual conditions after restart differ.
Proof. Construct two histories with the observation order capital, instrument, verifica-
tion. H1: capital in place throughout, ρc = 1; instrument replaced, ρi = 1; verification
complete, ρr = 1; triple (1, 1, 1). H2: capital in place at the first moment, ρc = 1, then
diverted to other expenditure so that capital is zero at restart; instrument and verification
as in H1; triple also (1, 1, 1). At restart H2 has no capital, the condition fails, while the
record shows it holds. The records are identical, so no function of the triple can separate
them, while the actual conditions differ.
The argument has the same form as Theorem 7.1, both being state collisions; what
collides differs, there the disposal end state, here the observation moment.
Together
they give one requirement: the ledger must record the moment of observation, and the
judgement must rest on readings of one moment.
Corollary 6.7. The judgement of the three ratios must be a snapshot at one moment,
and the snapshot must be booked.
Proof. If it is not booked, Theorem 6.6 gives an indistinguishable collision; once booked,
the snapshot moment becomes part of the record and the collision is separated by the
moment field.
19


<!-- page 20 -->

In practice the corollary is an operating requirement: the restart judgement may not
read and judge in one pass; it must freeze the three readings first. The cost of freezing is
one synchronous read, the benefit an auditable judgement.
7
The Residual May Not Be Erased
7.1
Erasing the residual produces a state collision
Theorem 7.1. If the disposal process allows the residual to be recorded as fully disposed,
there exist two histories H1 and H2 whose ledger end states are identical while their future
obligations differ.
Proof. Construct two histories, each with one verdict in the wound and book value V =
100. H1: recoverable r = 60 and pledge P = 60, so compensable 60 and residual 40, and
the process records the residual as fully disposed. H2: recoverable r = 100 and pledge
P = 0, so fully reversible with no residual, recorded as fully disposed.
The end states are identical in every field: the disposal field of the verdict reads fully
disposed, and the balance of the pledge record is zero, exhausted in H1 and zero by
construction in H2. The future obligations differ: H1 still owes 40, H2 owes nothing.
Any function ϕ of the end state satisfies ϕ(H1) = ϕ(H2) while the obligations differ, so ϕ
cannot identify the obligation.
The form is that of Theorem 3.2: two situations with identical states and different
substance, so no correct function of the state exists. The difference is that Theorem 3.2
excludes text algorithms and Theorem 7.1 excludes state audits.
7.2
Corollary: monotonicity fails
Corollary 7.2. If the ledger allows the residual to be erased, it is no longer monotone:
one ledger can correspond to two obligation states, and later records cannot remove the
ambiguity.
Proof. Monotonicity requires that later records only add information and never change
the meaning of existing ones. Erasing the residual makes fully disposed mean either no
residual or a hidden residual, so the meaning of the existing record is undetermined; no
later record can separate the two meanings, because it faces the same state.
Monotonicity failure has a chain consequence: the safety of the repair order depends
on monotonicity. The proof of Theorem 5.2 uses that when a executes its predecessors
are already repaired, and that judgement depends on the credibility of the ledger record.
If the ledger can erase the residual, the judgement repaired is itself untrustworthy and
the safety of the order loses its guarantee. Erasing the residual therefore breaks not only
the audit but the order.
7.3
Numerical readings
Measurement 7.3.
Table 7.1 gives the scale of the collision. For one verdict in the
wound with book value 100, the recoverable value takes the six levels 0, 20, 40, 60, 80,
100 and so does the pledge, 36 combinations. The residual is zero in 21 of them, the
20


<!-- page 21 -->

pledge being at least the difference, and positive in 15. If the residual is erased, all 36
collapse into one end state, fully disposed, so the collision rate is 36 to 1 and the loss of
information is 35/36. [Measured]
Combinations
Residual zero
Residual
positive
End states after
erasure
Information
ratio
Information loss
36
21
15
1
1/36 = 0.027778
35/36 = 0.972222
Table 7.1: The collision enumeration of residual erasure
Table note. Difference D = 100 −r, residual = max(0, D −P); the end state count is
the number of record types after erasure, the information ratio that count over the
number of combinations, the loss one minus the ratio.
The rate is computed as end states over combinations: 1/36 ≈2.78 per cent, so the
end state keeps 2.78 per cent of the information of the original combination. This is why
erasing the residual is, in bookkeeping terms, discarding about ninety-seven per cent of
the disposal information.
Corollary 7.4. For a ledger that erases the residual, the disposal information does not
exceed 1/q of the unerased ledger, with q the number of pledge levels.
Proof. The number of end states is always 1, while the number of original combinations
is q2 (a q-level recoverable value against a q-level pledge, Θ(q2) even after removing
infeasible combinations), so the ratio does not exceed 1/q.
The corollary gives an operable criterion: if an institution’s disposal ledger records
only disposed and never the residual, its disposal information is at most a fraction of a
complete ledger, the fraction set by the number of pledge levels.
7.4
Why the erasure must collide: a four-line proof
The conclusion of Section 7.1 is that erasing the residual produces a state collision; this
section compresses the proof to four lines so that it can be checked line by line.
Let two states a and b have residual differences Da = 80 and Db = 30 with the same
pledge P = 50. By definition a has residual Da −P = 30, positive, and b has residual 0,
since 30 < 50. Erase the residual field and both are recorded as repaired, with identical
records.
The ledger can no longer separate a from b. The next disposal adds 30 to a and the
ledger records added 30; if the same disposal is mistakenly applied to b, its difference
becomes 60, above P, and b is misjudged as having a residual, though it never had one.
The four lines compose: erasure makes (80, 50) and (30, 50) isomorphic; isomorphism
makes later additions unlocatable; unlocatability makes them misplaceable; misplacement
judges a residual-free state as residual. This is a collision in the information-theoretic
sense: different inputs map to one state, and later operations cannot recover the input.
Conversely, without erasure the 36 combinations correspond to 36 states, or at least
to 36 distinguishable records, and the collision rate is zero. That is the quantitative
reason why the residual may not be erased: not bookkeeping tidiness but the minimum
requirement for keeping the ledger distinguishable.
21


<!-- page 22 -->

7.5
When the iteration of disposal stops
Disposal is not one-off; it may iterate: repair a batch, find a new wound, repair again.
When the iteration stops needs a criterion, or the process stays forever in repair. The
convergence structure is given by Proposition 4.6; this section writes only the difference
of the two stopping rules.
Let the wound of round k be Wk and the residual difference after disposal Dk. The
rule is: if Dk ≤P, stop; if Dk > P, enter round k + 1 and dispose the new wound.
Convergence follows from monotonicity: each round only reduces the wound and adds
none, since a new wound comes from repairing wrongly and a wrong repair is excluded
by the first-violation-point criterion of Theorem 5.3. So Wk decreases monotonically, Dk
too, and the iteration stops in finitely many rounds at Dk ≤P or Wk = ∅.
The two stopping rules must be told apart. Stopping at D ≤P means the residual is
covered by the pledge and the ledger can close. Stopping at W = ∅means no wound but
possibly a residual, for instance one produced by irreversible consumption, and the ledger
cannot close but can only be marked residual uncovered. The former is repair completed,
the latter repair completed but compensation not completed. Confusing them is using
no wound to pass for no loss.
The institutional reading: do not treat a few more rounds as prudence; the number
of rounds is set by the reduction rate and the rate by the means of disposal. The only
way to raise the rate is to upgrade the type of disposal, from marking to rollback, not to
repair once more.
8
Boundary and Scope of Application
The computability of Theorem 3.1 depends on the ledger recording the pointers. If the
ledger has only text, the wound is incomputable, and Theorem 3.2 gives an impossibility
rather than an algorithm to be supplied. This must come first, because it fixes the scope
of the next three theorems: all of them presuppose that the wound is known, and knowing
it presupposes that the pointers are booked.
The construction of Theorem 3.2 uses two verdicts with identical texts and different
pointers. It requires that the text field not contain the pointer. If some implementation
writes the instrument version into the text, as a version number in a remark field, the
text and the pointer are no longer separate and the construction fails; but then the text
already contains the pointer and the conclusion that the wound is not a function of pure
text still holds, only the definition of pure text changes.
The threshold of Theorem 4.3 depends on the moment of Vi and ri being frozen. If
it is not, D moves with disposal and the residual judgement drifts. This is not a defect
of the theorem but a requirement it places on the institution: the constitution of repair
must fix the moment, or the threshold is not checkable.
The safety of Theorem 5.2 depends on the credibility of the judgement that a prede-
cessor is already repaired. If the ledger can erase the residual (Chapter 7), then repaired
is untrustworthy and the conclusion of Theorem 5.2 degrades to a conditional one. The
conclusion of Chapter 7 is therefore a premise of Chapter 5, and the order of the two may
not be reversed.
The impossibility of Theorem 6.2 concerns additive separable aggregation only. If
non-separable forms are allowed, aggregators satisfying the condition exist, the minimum
for one. The theorem excludes one class of schemes, not all; reading it as weighted sums
22


<!-- page 23 -->

are always unusable over-reads it, and reading it as weighted sums need an extra condition
reads it correctly.
The state collision of Theorem 7.1 uses two histories agreeing on the end-state fields,
which requires the end state not to record the residual. If the system keeps a disposal
type field, withdrawal, compensation or retention, the collision does not occur, since H1
and H2 differ in type. The scope of the theorem is therefore the ledger whose end state
records the disposal result but neither the type nor the residual amount, a scope wide in
practice, most disposal processes recording only handled.
The three no-go results have one scope statement: they constrain taking text as the
only input, taking additive aggregation as the only aggregation, and taking the end state
as the only object of audit; they do not constrain the alternatives given here. A no-go is
valuable for narrowing the search space, not for declaring impossibility.
No.
Statement
Tag
Place
2.1
Predecessor closure: nodes reachable backwards from a source set
proved
2.1
2.2
Wound: the predecessor closure of the defective instrument version
proved
2.2
2.3
Disposal actions divide into withdrawal, compensation, retention
proved
2.2
2.4
Read set R(o) and write set W(o) of an operation
proved
2.4
3.1
The wound is computable in linear time O(V + E)
proved
3.1
3.2
Identical text multisets can give different wounds: no text-only algorithm
proved
3.3
3.3
A strongly connected component lies wholly in the wound
proved
3.5
3.4
Closure cost by V + E: 4,000, 500,000, 60,000,000
measured
Table 3.1
3.5
Three-source closure 18,000 visits, three times the single 6,000
measured
3.6
3.6
Two-source union of five verdicts; each single source misses one class
measured
3.7
4.1
The three classes of disposal, reversible, compensable, residual
proved
4.1
4.2
The three classes are exhaustive and mutually exclusive
proved
4.2
4.3
The residual is empty iff the total difference D does not exceed P
proved
4.3
4.4
Full rollback iff every recoverable value equals its book value
proved
4.4
4.5
Four parameter sets: residuals 0, 0, 30, 100
measured
Table 4.1
4.6
Disposal iterates to the least fixed point in at most |W| rounds
proved
4.6
4.7
Reduction 40 per cent stops in two rounds, 20 per cent in four
measured
4.6
5.1
The repair partial order from four causal constraints, closure ≤∗
proved
5.1
5.2
A repair sequence is safe iff it is a linear extension
proved
5.2
5.3
A non-extension re-traumatises first at the first violation point
proved
5.3
5.4
One instrument with m verdicts gives m! safe orders
proved
5.4
5.5
Six nodes with one consumption edge: 25 safe orders of 720
measured
Table 5.1
5.6
Without the edge 40; two edges 16 to 20, three 14, four 12
measured
Table 5.1
5.7
Inversion count: pairs violating the order; zero iff linear extension
proved
5.5
5.8
Re-traumatisations do not exceed the inversion count
proved
5.5
5.9
Minimum channels = width, shortest duration = height (Dilworth)
proved
5.6
5.10
With the edge width 3 height 3; without it width 4 height 3
measured
Table 5.2
Table 8.1: The numbered statements, part one: chapters 2 to 5
Table note. Rows are the numbered statements of Chapters 2 to 5; tags take only
proved, measured or program, and the place is a real section or table.
23


<!-- page 24 -->

No.
Statement
Tag
Place
6.1
Three ratios ρc, ρi, ρr in [0, 1]
proved
6.1
6.2
No separable additive aggregator can express any-zero-gives-zero
proved
6.2
6.3
Under conjunction each condition is necessary; one construction each
proved
6.3
6.4
Minimum at least τ iff all three at least τ
proved
6.4
6.5
At τ = 0.8: two pass, three fail, gaps named
measured
Table 6.1
6.6
Ratios read at different moments give one record for two histories
proved
6.6
6.7
The judgement must be a booked snapshot of one moment
proved
6.6
7.1
Erasing the residual gives identical end states, different obligations
proved
7.1
7.2
Erasure destroys monotonicity; later records cannot disambiguate
proved
7.2
7.3
Of 36 combinations 21 have no residual and 15 do; end state 1, ratio 1/36
measured
Table 7.1
7.4
Erased disposal information does not exceed 1/q of the unerased
proved
7.3
M.1
Partial rollback inside a cycle: needs one measured in-cycle rollback
program
Appendix M
M.2
Pricing the booked residual: needs one priced residual ledger
program
Appendix M
M.3
Reachability of the parallel channel bound: needs one parallel schedule
program
Appendix M
Table 8.2: The numbered statements, part two: chapters 6 and 7 and the programs
Table note. Rows are the numbered statements of Chapters 6 and 7 with the three
programs of Appendix M. The two tables together list 41 statements, 28 proved, 10
measured and 3 program, the number of rows equal to the number of numbered
statements in the body; numbers are bare, without type prefixes.
9
Interfaces with Adjacent Ledgers
This paper is positioned as the repair layer: the order of disposal after a failed adjudica-
tion. The interfaces with adjacent ledgers carry fields only, not conclusions; cross-paper
references are chapter-level pointers, citing no theorem of another paper, proving nothing
jointly, and repeating no reading.
The interface with paper C, the verdict of the machine proof, is the three layers of
acceptance, see C, Chapter 3. The readings that a failed adjudication leaves on the three
layers enter this ledger as fields and become sources of the wound; this ledger does not
restate the division of the three layers, nor use the conclusions of C as grounds for its
own proofs.
The interface with paper K, the inter-verdict relation, is the relation of recognition,
see K, Chapter 4. Every record of a recognition ledger carries the issuing court and the
checker version, and in this ledger the two fields merge into the origin of a dependency
edge. After the mapping, one record of the recognition ledger corresponds to one node
and one incoming edge here, and contamination propagates directly on the graph of the
recognition ledger without building another.
One detail of the mapping must be written down: the time stamp of the recognition
ledger does not map to the time order here.
The reason is the counterexamples of
Section 3.2, the wound being decided by dependency and not by time. Mapping the stamp
to the time order would make this ledger count in a verdict issued before the incident
but independent of the defective instrument, the most easily committed and most easily
missed error in cross-ledger mapping, because it produces no visible deviation in normal
times.
The interface with paper J, the third ledger, is the authorisation of disposal; justi-
fication readings are in J, Chapter 3. This ledger answers whether disposal happened,
the justification ledger whether it was authorised.
The two may not be merged: an
unauthorised disposal is disposed here and unauthorised there, and merging them into
one field leaves the incident unable to say which side is accountable.
24


<!-- page 25 -->

The interface with paper F, the collusion problem, is adjudicating power, see F,
Chapter 1. The constraint that a disposal action strikes at a suspension comes from the
allocation of adjudicating power; this ledger registers the order of disposal only, neither
re-establishing adjudicating power nor discussing the formation of verdict coalitions.
The four interfaces share one principle: each ledger answers only its own question,
and across ledgers only fields are passed, never conclusions.
The recognition ledger
passes dependency edges, not the conclusion is correct; the justification ledger passes
authorisation states, not ought to be accepted; the adjudicating-power ledger passes
striking constraints, not the defence is safe; the acceptance ledger passes layer fields, not
the machine proof is reliable. Fields can be checked; conclusions can only be believed.
10
Conclusion
The conclusions compress into five statements.
First, the wound is the predecessor closure on the dependency graph and is computable
in linear time. Any measure substituting a time slice for the dependency closure errs in
both directions: it misses verdicts issued after the incident that consumed old certificates,
and counts in verdicts issued before it that did not depend on the defective instrument.
Text is insufficient to identify the wound, because text carries no pointers.
Second, disposal divides into reversible, compensable and residual, and the boundary
is one exact inequality: the residual is empty if and only if the total difference does not
exceed the total pledge. Full rollback is possible if and only if every recoverable value
equals its book value; that is a special case, not the normal one.
Third, the repair order is a linear extension of a partial order. A sequence violating
the partial order necessarily re-traumatises at its first violation point, and a patch cannot
repair an order error, only a re-ordering can. The number of safe orders equals the number
of linear extensions: 25 out of 720 for the six-node instance, 40 without one consumption
edge, and m! for one instrument with m verdicts.
Fourth, restarting needs capital, instrument and verification together, and no weighted
sum can replace the three, because no separable additive aggregator exists under any-
zero-gives-zero. Each is necessary, and each has a failure construction in which restart
and no restart are indistinguishable.
Fifth, the residual may not be erased. Erasure makes two histories with different
future obligations share one end state, so every end-state audit loses its resolution, the
ledger loses monotonicity, and with it the safety of the repair order loses its guarantee.
Together the five give one judgement: the computable part of incident disposal is
far larger than commonly assumed, and the incomputable part, text recognition, weight
quarrels and the credibility of declarations, is exactly where the existing discourse invests
most. Handing the computable part to algorithms and marking the incomputable part
as incomputable is the basic posture of a constitution of repair.
10.1
Three directly executable recommendations
Recommendation one: write the pointers as independent fields and forbid back-filling.
This is the premise of every conclusion. Without pointers the wound is incomputable
and the other three lose their object. The ban should cover any repair action at run time,
since one patch suffices to make the wound lose its objectivity.
25


<!-- page 26 -->

Recommendation two: put the residual amount into every disposal record. The record
should contain book value, recoverable value, difference, pledge allocation and residual,
five items; missing any one, the record counts as not disposed and may not enter the
stage of ordered repair. The cost is more fields, the benefit an executable audit.
Recommendation three: write the snapshot of the three ratios into the restart record.
The snapshot must be of one moment and must contain the three ratios and the thresh-
old. Read at different moments, the ratios admit an indistinguishable failing history by
Theorem 6.6. Once booked, the restart judgement can be recomputed by a third party
without relying on the declaration of the institution.
All three are field-level changes and involve no reconstruction of process. Field changes
can be audited; process reconstruction can only be trusted. This agrees with the general
position of the paper: checkable changes first, uncheckable ones with caution.
26


<!-- page 27 -->

Record of Falsification and Correction
Record one. Original assumption: repair needs only to follow the time order of the
incident.
Refutation: Theorems 5.2 and 5.3 show that the safe orders are the linear
extensions of a partial order, and that a time order re-traumatises wherever a predecessor
has not yet executed. Capitalisation: the repair order is computed from dependency
edges, and the time order is demoted to an administrative edge.
Record two. Original assumption: the wound can be identified from the texts of the
verdicts. Refutation: Theorem 3.2 gives two ledgers with identical text multisets and
different wounds.
Capitalisation: the wound is computed from the pointers and the
predecessor closure, the text serving only as an aid.
Record three. Original assumption: a sufficient pledge means an empty residual. Refu-
tation: the biconditional of Theorem 4.3 also requires the total difference not to exceed
the pledge, and Theorem 4.4 sets a separate condition for full rollback. Capitalisation:
the residual threshold is rewritten as two criteria, booked separately.
Record four. Original assumption: the three ratios may be read in batches and summed.
Refutation: Theorem 6.6 constructs one record corresponding to two histories. Capital-
isation: the snapshot is written as a hard constraint (Corollary 6.7), and readings at
different moments are recorded as null.
Record five.
Original assumption: the ledger may erase the residual of a disposed
verdict. Refutation: Theorems 7.1 and Corollary 7.2 show that erasure makes one ledger
correspond to two obligation states. Capitalisation: the monotonicity of the ledger is
written as a hard constraint, and the residual may only be appended, never removed.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Turing, Alan M. 1936. “On Computable Numbers, with an Application to the Entscheidungsprob-
lem.” Proceedings of the London Mathematical Society 42 (1): 230–265.
[2] Gödel, Kurt. 1931. “Über formal unentscheidbare Sätze der Principia Mathematica und verwandter
Systeme I.” Monatshefte für Mathematik und Physik 38: 173–198.
[3] de Millo, Richard A., Richard J. Lipton, and Alan J. Perlis. 1979. “Social Processes and Proofs of
Theorems and Programs.” Communications of the ACM 22 (5): 271–280.
[4] Lakatos, Imre. 1976. Proofs and Refutations: The Logic of Mathematical Discovery. Cambridge:
Cambridge University Press.
[5] Wiles, Andrew. 1995. “Modular Elliptic Curves and Fermat’s Last Theorem.” Annals of Mathematics
141 (3): 443–551.
[6] de Moura, Leonardo, and Sebastian Ullrich. 2021. “The Lean 4 Theorem Prover and Programming
Language.” In Automated Deduction – CADE 28, 625–635. Lecture Notes in Computer Science
12699. Cham: Springer.
27


<!-- page 28 -->

[7] Popper, Karl R. 1959. The Logic of Scientific Discovery. London: Hutchinson.
[8] Vaughan, Diane. 1996. The Challenger Launch Decision: Risky Technology, Culture, and Deviance
at NASA. Chicago: University of Chicago Press.
[9] Perrow, Charles. 1999. Normal Accidents: Living with High-Risk Technologies. Princeton: Princeton
University Press.
[10] Reason, James. 1990. Human Error. Cambridge: Cambridge University Press.
[11] Weick, Karl E., and Kathleen M. Sutcliffe. 2007. Managing the Unexpected: Resilient Performance
in an Age of Uncertainty. San Francisco: Jossey-Bass.
[12] Dijkstra, Edsger W. 1974. “Self-stabilizing Systems in Spite of Distributed Control.” Communica-
tions of the ACM 17 (11): 643–644.
[13] Hales, Thomas C. 2008. “Formal Proof.” Notices of the American Mathematical Society 55 (11):
1370–1380.
[14] Tarjan, Robert. 1972. “Depth-First Search and Linear Graph Algorithms.” SIAM Journal on Com-
puting 1 (2): 146–160.
[15] Dilworth, Robert P. 1950. “A Decomposition Theorem for Partially Ordered Sets.” Annals of Math-
ematics 51 (1): 161–166.
[16] Tarski, Alfred. 1955. “A Lattice-Theoretic Fixpoint Theorem.” Pacific Journal of Mathematics 5
(2): 285–309.
[17] Kleene, Stephen C. 1952. Introduction to Metamathematics. New York: Van Nostrand.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the Verdict - The
Residual Structure of Machine Decidability and the Mechanism of Temporal Leakage.” Zenodo.
https://doi.org/10.5281/zenodo.24991236.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict and
the Reach of Truth - the Residual Operator, Temporal Leakage and the Invariant Core.” Zenodo.
https://doi.org/10.5281/zenodo.24991535.
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine Proof -
Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of Understanding.”
Zenodo. https://doi.org/10.5281/zenodo.24994039.
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of Evolution - Selection
Circuits, Multi-Level Granularity, and the Clearing House of a Silicon Ecology.” Zenodo. https:
//doi.org/10.5281/zenodo.24994618.
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the Network in the Post-
AI Era - A Conceptual Framework Centred on Verifiable Performance.” Zenodo. https://doi.org/
10.5281/zenodo.24995394.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Problem after Artificial
Intelligence - Verdict Coalitions, Layered Capture, and Defences inside the Protocol.” Zenodo.
https://doi.org/10.5281/zenodo.24996699.
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts G; The Arms Race of Verification -
Coevolutionary Dynamics of Solvers and Checkers.” Zenodo. https://doi.org/10.5281/zenodo.
24998520.
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the Protocol
Layer after Artificial Intelligence - Verdicts, Review, and Machine Settlement.” Zenodo. https:
//doi.org/10.5281/zenodo.25009591.
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts I; The Application-Layer Entrance after
Artificial Intelligence - Agentic Consumption, Agentic Search, AI-Native Games and the Personal
Avatar.” Zenodo. https://doi.org/10.5281/zenodo.25010524.
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts J; The Third Ledger - The Accounts of
Authorisation and Justification.” Zenodo. https://doi.org/10.5281/zenodo.25027343.
28


<!-- page 29 -->

[28] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts K; The Inter-Verdict Relation - Recogni-
tion, Conflict and the Fixed Point between Courts.” Zenodo. https://doi.org/10.5281/zenodo.
25027905.
29


<!-- page 30 -->

Appendix A. The Recomputation List
Table A1, the count of Proposition 5.4. One instrument with m verdicts. m = 1:
1 safe order, equal to 1!. m = 2: 2, equal to 2!. m = 3: 6, equal to 3!. m = 4: 24, equal
to 4!. Each value checked by enumerating all permutations.
Table A2, the count of Measurement 5.5. Six nodes with one consumption edge.
Total orders 720. Safe 25. Unsafe 695. Safe proportion 0.034722. Decomposition by the
position of I2: 12, 9, 4, 0, total 25. With the opposite orientation the decomposition is
12, 10, 3, 0 and the total stays 25, so check the orientation before checking the items.
Table A3, the count of Measurement 5.6. Six nodes without the consumption edge.
Total 720. Safe 40. Unsafe 680. Safe proportion 0.055556. Decomposition: 24, 12, 4, 0,
total 40.
Table A4, the four readings of Theorem 4.3. Group one: V = (100, 100), r =
(100, 100), P = 0, D = 0, residual 0. Group two: r = (60, 60), P = 100, D = 80, residual
0. Group three: P = 50, D = 80, residual 30. Group four: r = (0, 0), P = 100, D = 200,
residual 100.
Table A5, the collision rate of Measurement 7.3. V = 100, r and P each at six
levels. Combinations 36. Residual zero in 21, positive in 15. End states after erasure 1.
Information ratio 1/36 = 0.027778.
Table A6, normalised readings. 25/40 = 0.625, so the consumption edge retains
62.5 per cent of the safe orders and presses out 37.5 per cent. Information loss 35/36 =
0.972222.
Appendix B. Criteria and Hard Limits
Criterion B1, for Theorem 3.1. The wound is obtained by traversing backwards
from the defective instrument version along the dependency edges. The criterion is that
the traversal and a manual count have an empty intersection; a non-empty intersection
means the ledger lacks edges, and a ledger lacking edges may not be used for disposal.
Criterion B2, for Theorem 3.2. The input of the wound algorithm must contain the
pointers. With text only the conclusion is marked incomputable, and no estimate may
replace it.
Criterion B3, for Theorem 4.3. Compute D and P before disposal and compare. The
criterion is that the computation moments of D and P are written into the constitution;
if they are not, D is marked undetermined.
Criterion B4, for Theorem 5.2. The repair sequence must be a linear extension. The
criterion is a position-by-position check that every predecessor of every operation has a
30


<!-- page 31 -->

smaller position.
Criterion B5, for Theorem 6.3. Before restart all three ratios must reach the thresh-
old. The criterion is a three-dimensional minimum not below the threshold; a weighted
mean may not replace it.
Criterion B6, for Theorem 7.1. The disposal record must contain the disposal type
and the residual. The criterion is that both fields exist in the end state.
Hard limits B7. The recomputable limits of this paper: 25 safe orders with the con-
sumption edge, 40 without it, 24 for one instrument with four verdicts, the comparison
of the residual threshold with D as a biconditional, and a collision rate of 1/36.
Appendix C. The Counterexample List
C1, against the time slice, under-counting.
u is issued after the incident and
consumes p, issued before it and depending on the defective instrument x. The time slice
leaves u out; the dependency closure puts it in.
C2, against the time slice, over-counting. p is issued before the incident with a
certificate from a healthy instrument y, unrelated to x. The time slice puts p in; the
closure leaves it out.
C3, against the text algorithm. Two verdicts have identical texts and pointers to x
and to y respectively. The texts agree and the wounds differ, so text is insufficient.
C4, against the universality of full rollback. V = 100 and r = 60, settlement
having consumed irreversibly. Full rollback requires r = V and this instance fails it.
C5, against additive aggregation. The three ratios at (1, 0, 1) give a positive weighted
sum and zero under conjunction; the additive form violates any-zero-gives-zero.
C6, against patching the order. A sequence repairs downstream before upstream;
the patch executes while the upstream is unrepaired and re-traumatises as well. A patch
cannot repair an order error.
C7, against erasing the residual. H1 and H2 share an end state and differ in obligation
by 40. The end state cannot identify the obligation.
Appendix D. Symbols
L: the ledger. V : the set of verdicts. E: the set of edges. G: the dependency graph.
cl(S): the predecessor closure of S. W(x): the wound of the defective version x.
inst(v): the instrument pointer of a verdict. s(v): the issuing court. ℓ(v): the layer. t(v):
the time stamp.
Vi: the book value. ri: the recoverable value. di: the difference Vi −ri. D: the total
difference. P: the pledged pool.
31


<!-- page 32 -->

ρc: capital in place. ρi: instrument replacement. ρr: public re-verification. τ: the restart
threshold.
O: the set of repair operations. ≤: the repair partial order. ≤∗: its transitive closure. σ:
a repair sequence. k: the position of the first violation point. m: the number of verdicts
under one instrument.
Appendix E. The Criterion Cards
Card E1, Chapter 3. Criterion: the wound is computed by closure and the pointers
are complete. Condition: the ledger records the pointers. On violation: with missing
pointers the conclusion is marked incomputable and disposal stops.
Card E2, Chapter 4. Criterion: the three-way partition against the comparison of D
with P. Condition: the moments of V and r are frozen. On violation: with unfrozen
moments the residual is marked undetermined and may not be booked.
Card E3, Chapter 5. Criterion: the sequence is a linear extension. Condition: the
predecessor relations are recorded.
On violation: a non-extension stops at the first
violation point and is re-ordered.
Card E4, Chapter 6. Criterion: the minimum of the three ratios reaches the threshold.
Condition: the ratios are readable by a third party. On violation: any ratio below the
threshold blocks the restart and the gap is named.
Card E5, Chapter 7. Criterion: the end state contains the disposal type and the
residual. Condition: none. On violation: an end state lacking the fields may not serve as
a basis of audit.
The five cards cover the executable conclusions of the paper and do not overlap, each
constraining a different object: wound, disposal, order, restart, end state.
Appendix F. Glossary
Ledger: a finite set of verdicts and edges.
Source: 2.1.
Dependency graph: the di-
graph with verdicts as nodes and issuing and consumption edges as edges. Source: 2.1.
Predecessor closure: the nodes reachable backwards from a source set. Source: 2.1.
Wound: the predecessor closure of a defective instrument version. Source: 2.2. Error: a
verdict’s value disagreeing with the true value. Source: 2.3. Disposal: the action assigned
to a verdict in the wound, withdrawal, compensation or retention. Source: 2.2.
Reversible class: verdicts whose recoverable value equals the book value. Source: 4.1.
Compensable class: verdicts whose difference is covered by the pledge.
Source: 4.1.
Residual class: verdicts whose difference exceeds the usable pledge. Source: 4.1. Differ-
ence: book value minus recoverable value. Source: 4.1. Pledge: the resource reserved for
disposal. Source: 2.2.
32


<!-- page 33 -->

Full rollback: every recoverable value equal to its book value.
Source: 4.4.
Repair
partial order: the partial order generated by the four causal constraints. Source: 5.1.
Linear extension: a total order compatible with the partial order.
Source: 5.1.
Re-
traumatisation: a repair action reading an unrepaired predecessor and importing old
contamination. Source: 5.2.
First violation point: the first position whose predecessor has not executed. Source: 5.3.
Inversion pair: a pair of operations violating the partial order. Source: 5.5. Capital in
place: arrived pledge over promised pledge. Source: 6.1. Instrument replacement: the
ratio of replaced and collided units. Source: 6.1. Public re-verification: the ratio of
externally verified verdicts. Source: 6.1.
Additively separable aggregator: a weighted sum with independent components. Source:
6.2. State collision: two substantively different histories sharing one ledger end state.
Source: 7.1. Monotonicity: later records add information only and change no existing
meaning. Source: 7.2.
Appendix G. The Clause Form of the Constitution of
Repair
This appendix gives the clause form. A clause is not a theorem but a theorem translated
into executable institutional language, and every clause names the theorem it corresponds
to, so that checking need not guess.
Clause one, pointers booked.
The ledger must write the instrument version and
the consumption relation as explicit fields, and the pointers may not be back-filled.
Corresponds to Theorems 3.1 and 3.2. A ledger violating this clause has an incomputable
wound, and disposal may not start.
Clause two, the wound frozen by moment. The source set is the list of instrument
versions at the moment the defect is found, while the wound itself is computed by
closure and not by a time slice. Corresponds to Theorem 3.1 and the counterexamples of
Section 3.2. The clause limits the moment to the determination of the source set, not to
the computation of the closure.
Clause three, the residual booked. A disposal record must contain six items: disposal
type, book value, recoverable value, difference, pledge allocation and residual. A record
missing any one counts as not disposed. Corresponds to Theorems 4.3 and 7.1.
Clause four, the order not patchable. Repair must follow a linear extension of the
partial order; on finding an order error, stop and re-order, and do not continue with a
patch. Corresponds to Theorems 5.2 and 5.3.
Clause five, the three conditions of restart. Capital, instrument and verification
must all reach the threshold; the three are aggregated by the minimum and never by a
weighted mean. Corresponds to Theorems 6.2, 6.3 and 6.4.
The order of the five clauses matches the order of the theorems, and not by accident: the
validity of a clause depends on the one before. The first makes the wound computable,
the second makes it computed correctly, the third makes disposal auditable, the fourth
33


<!-- page 34 -->

keeps repair from importing new contamination, the fifth keeps the restart from repeating
the incident. Missing any one, the next loses its meaning.
The five-step wound response protocol, as the execution form of the clauses.
Step one, freeze: stop issuing and freeze the verdicts in the wound. Step two, measure:
compute the wound by closure and check the completeness of the pointers. Step three,
divide: compute D and P and place the verdicts in the three classes. Step four, order:
repair along a linear extension. Step five, restart: check the three ratios and resume
issuing. The five steps correspond one to one with the five clauses, with no redundant
and no missing step.
Appendix H. Rounds and Rounding Rules
Rule one. Counts are integers and must agree with enumeration. The 25 safe orders
with the edge, 40 without, 24 for one instrument with four verdicts, width 3 and height
3 are all enumerated and contain no estimate. Recompute by full permutation, not by
probabilistic estimate.
Rule two. Ratios are quotients of two integers, written to six decimals in the body:
25/720 = 0.034722, 40/720 = 0.055556, 25/40 = 0.625, 1/36 = 0.027778, 21/36 =
0.583333. Their exact forms are 5/144, 1/18, 5/8, 1/36 and 7/12, and recomputation
should rest on the fractions.
Rule three. The residual is given directly by D −P with no rounding: 30 and 100 are
exact integers.
Rule four. A collision rate must distinguish end states from information ratio: the count
is 1 and the ratio 1/36; the count is an absolute quantity and the ratio a relative one.
Rule five. The width and height of Proposition 5.9 are consequences of a cited theorem,
recomputed by enumerating antichains and chains, not by re-proving Dilworth.
The
largest antichain (I2, V11, V12) and the longest chain I1 →I2 →V21 serve as anchors.
The five rules cover every number in the body and the appendices. A discrepancy in
recomputation lies in the enumeration convention of rule one or the denominator of rule
two, not in the conclusions.
Appendix I. Stepwise Criteria of the Five-Step
Protocol
This appendix expands the protocol into decidable criteria. Each step has four columns:
input, action, criterion, failure handling. A step with all four is executable; a step missing
one depends on improvisation.
Step one, freeze. Input: the defective version number and the moment of discovery.
Action: stop issuing and mark the verdicts of that version frozen. Criterion: the frozen
34


<!-- page 35 -->

set equals the verdicts whose instrument pointer is the defective version. Failure: if the
set is too large, the pointer fields are missing; return to step one and record the gap.
Step two, measure. Input: the frozen set and the dependency graph. Action: compute
the predecessor closure from the frozen set. Criterion: the closure and a manual count
intersect emptily, and every strongly connected component in the closure lies wholly
inside.
Failure: on a non-empty intersection mark the ledger as lacking edges, stop
disposal, and never substitute the manual count for the closure.
Step three, divide. Input: book and recoverable values of the wound and the total
pledge. Action: compute D, compare with P, and place in three classes. Criterion: the
moments of D and P agree and the computation of the difference follows the constitution.
Failure: with disagreeing moments the residual is undetermined and may not be booked.
Step four, order. Input: the stable state of disposal and the repair partial order. Action:
repair along a linear extension and set the parallel channels by the width. Criterion: the
sequence is a linear extension and the channels are at least the width. Failure: a non-
extension stops at the first violation point and is re-ordered; scarce channels extend the
duration and never violate the order.
Step five, restart. Input: a one-moment snapshot of the three ratios. Action: compare
the minimum with the threshold. Criterion: the snapshot is booked and the three ratios
are read at one moment. Failure: any ratio below the threshold blocks the restart and
the gap is named; an unbooked snapshot makes the judgement void.
The criteria compose an all-or-nothing structure: any step failing, the later ones may not
start. This is not conservatism but necessity: a failed second step means the wound is
untrustworthy and the object of the third is wrong; a failed third means the residual is
unauditable and the fourth has no correct target; a failed fourth means a wrong order,
and the fifth would import old contamination into a new settlement.
Appendix J. Sensitivity to the Number of
Consumption Edges
This appendix gives the effect of the number of consumption edges on the safe orders,
on the same six-node instance, changing only the number of edges. The base constraints
are I1 before I2, I1 before its two verdicts and I2 before its two.
Zero edges: 40 safe orders, 5.556 per cent of 720. One edge, a verdict of I1 before one of
I2: 25, 3.472 per cent. Two edges, another pair added: 16 to 20, namely 18 converging,
20 common-start and 16 crossing by orientation. Three edges: 14. Four edges: 12.
The readings form a decreasing sequence: 40, 25, 16 to 20, 14, 12, with drops of 15, 5
to 9, 2, 2. The first edge cuts 37.5 per cent of the safe orders and the later ones less, so
the marginal effect decreases: the first cross-boundary consumption edge costs most, and
a consumption edge inside one instrument is already partly covered by the instrument
constraint.
The decreasing margin has a practical reading: a contingency plan should remove the
first edge, that is break the consumption relations that cross the instrument boundary.
35


<!-- page 36 -->

A cross-boundary edge introduces both an order constraint and a path of contamination;
an edge inside one instrument costs less, its constraint being partly covered.
The readings also show a counter-intuitive fact: the number of safe orders is not a function
of the number of verdicts but of the constraint structure. The same six verdicts and the
same two instruments give anything from 12 to 40, differing by more than a factor of
three. Disposal complexity may not be measured by verdict count but only by width and
constraint density.
Adding the four possible consumption edges one by one and enumerating gives: 0 edges
40; 1 edge 25; 2 edges 18, 20 or 16 by orientation; 3 edges 14; 4 edges 12.
The table corrects a common estimate that each added constraint halves the count: by
that rule two edges would give 10 against the actual 16 to 20, and four would give 2.5
against the actual 12, an error above a factor of three. The correct mental arithmetic
looks at shared endpoints: the more the edges share endpoints, the less they cut, because
the constraints overlap and create no new independent restriction; the more dispersed
the endpoints, the more they cut. With four edges the reading falls to 12, 1.67 per cent
of 720: when every certificate is consumed once downstream, only a twelfth of the orders
remain, and disposing in an arbitrary order almost certainly re-traumatises. Conversely,
a tree-shaped consumption relation, each certificate consumed by one downstream, shares
endpoints and returns the reading to about 18, half again as many safe orders. Certificate
consumption should therefore be designed as a tree rather than a mesh.
Appendix K. Wound, Error and Responsibility
Three words are often confused and this appendix separates them. Wound is a structural
quantity, fixed by the dependency edges, answering which verdicts have untrustworthy
certificates. It is independent of value: a verdict may lie in the wound with a correct
value, and outside it with a wrong one.
Error is a semantic quantity, fixed by the checker and the artefact, answering which
verdicts disagree with the truth. It is independent of the edges: a verdict may use a
healthy certificate and still give a wrong value if its checker is biased.
Responsibility is a normative quantity, fixed by authorisation and obligation, answering
who bears the consequence. It depends on both wound and error but on neither alone: a
verdict inside the wound with a correct value has its consequence caused by the certificate
defect, and the responsibility lies with the instrument maintainer; a verdict outside the
wound with a wrong value has its consequence caused by the checker bias, and the
responsibility lies with the checker designer.
Four combinations fix the relation. Inside the wound and wrong: the responsibility lies
with the maintainer and the issuer, and disposal is mainly withdrawal. Inside the wound
and correct: the responsibility lies with the maintainer, and disposal is mainly compen-
sation, the verdict itself being usable. Outside the wound and wrong: the responsibility
lies with the checker designer, and disposal is re-adjudication. Outside and correct: no
responsibility and no disposal.
36


<!-- page 37 -->

The four combinations correspond to four forms of disposal, and the correspondence
is not conventional but derived: the residual threshold of Theorem 4.3 applies only to
verdicts inside the wound, since only they carry a loss caused by the certificate defect;
the order of Theorem 5.2 applies only to repair inside the wound, since only those need
their certificates repaired.
Merging responsibility into the wound produces one concrete error: the responsible party
tries to enlarge or shrink the wound to shift responsibility, enlarging it to book its own
error as an instrument defect, shrinking it to book an instrument defect as an individual
slip. Both appear in the ledger as tampering with pointers, and clause one, pointers not
back-fillable, prevents both at once.
Merging responsibility into error produces another: the responsible party tries to remove
responsibility by re-adjudication, since re-adjudication changes the value while respon-
sibility follows certificate and authorisation. Re-adjudicating a verdict with a defective
certificate leaves the certificate defective and the responsibility unchanged, and that is
why the object of disposal must be the wound and not the error.
Appendix L. Conventions of the Recomputation
Script
This appendix records the conventions so that a reader can reproduce every reading on
an ordinary machine without any intermediate file of this paper.
Convention one, counting the safe orders. Enumerate all permutations of the six
nodes, build a position dictionary for each, and check every constraint that a predecessor
has a smaller position; count the passes. The total is 720. The point is to check directly
rather than decompose recursively: both agree, and the direct check errs less.
Convention two, width and height. Enumerate all subsets for antichains and take
the largest; compute the longest predecessor depth recursively for height. The six-node
instance gives width 3, height 3, largest antichain (I2, V11, V12) and longest chain I1 →
I2 →V21, usable as anchors.
Convention three, residual and collision. Compute the residual as D−P in integers
with no floating point, and enumerate all (recoverable, pledge) pairs for the collision,
counting 21 with no residual and 15 with one, 36 in all, information ratio 1/36.
The three share integer arithmetic, full enumeration, no randomness and no approxima-
tion. Not for precision at the cost of efficiency, but because the objects are small, six
nodes and six parameter levels, and full enumeration is negligible. At larger scale one
should switch to the linear algorithm, whose correctness is guaranteed by Theorem 3.1
and not by enumeration.
The three also set a minimum requirement for recomputation: anyone claiming to have
recomputed these readings must say which convention was used. Recursive decomposition
and direct enumeration both give 25, but without the convention the same reading may
come from different mistakes. Disclosing the convention matters more than disclosing the
37


<!-- page 38 -->

reading.
Appendix M. Multi-Source Closure and Open
Programs
The algorithm is three backward traversals with a shared visited mark. First, from the
instrument version, traverse the instrument edges backwards and collect every verdict
certified by it. Second, from the shared library version, traverse the library-call edges
backwards and collect every verdict issued by a checker calling it. Third, from the clause,
traverse the rule edges backwards and collect every verdict citing it. The union is the
wound and the three results kept separately are the decomposition by source.
The complexity is O(k(V + E)) with k sources. With V = 1000, E = 5000 and k = 3
this is 18,000 visits against 6,000 for one source, three times and not more, because the
shared mark skips repeats.
One set of readings. Six verdicts, two instruments I1 and I2, one library L1 and one rule
book, with the three certificates: d1 and d2 on I1, L1.v1, R1; d3 on I1, L1.v2, R1; d4 on
I2, L1.v1, R2; d5 on I2, L1.v2, R2; d6 on I3, L1.v1, R1. Taking I1 and L1.v1 as sources,
the instrument source gives d1, d2, d3 and the library source d1, d2, d4, d6, the union five:
d1, d2, d3, d4, d6. Repairing by the instrument source alone misses d4 and d6 while the
ledger reports repaired; repairing by the library source alone misses d3, which uses v2
and is unaffected by v1 but affected by I1.
One boundary case: a verdict with two of its three certificates missing belongs to no
source’s closure and may still be defective; it is marked unattributable with a certification
reading of zero, downgraded to registration only, and kept separate from both wound and
healthy.
The three classes give repaired a definite meaning: repaired means the wound is empty
and the unattributable set is empty.
Requiring only the wound to be empty leaves
unattributable verdicts possibly defective while the ledger reports repaired, a conclusion
isomorphic to the collision of Section 7.1: merging the unattributable into healthy is
erasing a class of state.
The following three items are programs, not run; each states the measurement that would
turn it into proved or measured.
Program M.1. Whether partial rollback inside a cycle is possible. Status: not started.
Restart condition: obtain one measured in-cycle rollback ledger and test whether a partial
withdrawal inside a component conflicts with strong connectivity.
Program M.2.
The pricing rule of the booked residual. Status: not started. Restart
condition: obtain one priced residual ledger and test how the residual amount is allocated
across pledge and future obligation.
Program M.3. Whether the channel bound of parallel repair is reachable. Status: not
started. Restart condition: obtain one parallel repair schedule and test whether width
channels and height duration can be satisfied together under real resources.
38

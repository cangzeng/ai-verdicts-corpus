

<!-- page 1 -->

AI Verdicts K; The Inter-Verdict Relation -
Recognition, Conflict and the Fixed Point between
Courts
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
A verdict carries a machine certificate, and the certificate can be recomputed;
but once a verdict leaves the court that issued it, it enters a different bookkeeping
question: on what ground may a receiving court enter a foreign, verified record as
its own asset. This paper writes recognition as a relation with a scope rather than
as an act, and answers three questions on finite sets: under which conditions the
entry produces no false acceptance, what proportion of false acceptance a chain of
recognitions produces, and whether the asset value of a recognition cycle is uniquely
determined.
The answers are obtained as follows. Three certificates, collision, integrity and
jurisdiction, are necessary and sufficient for the absence of false acceptance inside a
scope, and none of the three can be replaced by the other two; the failure families
are constructed one per certificate. Recognition is not transitive, and the degree
of its failure is countable: the forced-equality set of a two-step collision is the
intersection of the two scopes, and on the free positions the proportion of false
acceptance is exactly one minus q−v, which is two thirds at q = 3 and v = 1. Conflict
divides in two: same-layer records with different values cannot stand together, while
records on different layers can coexist, so the layer set must be frozen rather than
extended at will. The asset value of a mutual-recognition community is the least
fixed point of a linear system: when the spectral radius is below one the solution is
unique and converges geometrically, when no external anchor exists and every row
sums to one every constant vector is a solution, and no least fixed point leaves the
community without content. The minimal evidence set follows from the divergence
proportion and the price of the residue, and the residue itself is always strictly
positive: recognition is a decision with a residue, not a proof.
All quantitative readings are produced by a local script and are quoted to six
decimals where they are exact rational numbers; entries that were not actually
enumerated are labelled program and carry restart conditions.
Keywords: recognition relation; false acceptance; three certificates; fixed point; residual
risk; layer
1


<!-- page 2 -->

1
Introduction
1.1
Where the problem sits
A single adjudicating court already has the shape of a ledger: the certificate is recom-
puted to produce the verdict, prose does not change the state, and the registry leaves a
trace. But once a verdict leaves the court that issued it, it enters a second bookkeeping
question: on what ground may a receiving court enter a foreign verified record as its
own asset. Recognition across jurisdictions has mature practical forms in the traditional
legal setting [13, 15], and those forms assume slow, humanly produced credentials. When
verdicts travel as machine certificates on a large scale, the decision of recognition has to
be decomposed again into checkable steps, otherwise recognition degrades into a gesture.
This paper discusses no political meaning of recognition, only a narrower set of ques-
tions: under what conditions a receiving court’s entry of a foreign verdict produces no
false acceptance; when the conditions fail, what proportion of false acceptance results;
and when the recognition graph contains a cycle, whether the asset value is uniquely
determined. The three questions can be answered by exact counting over finite objects
and need no empirical parameter. The definition of adjudication power is in Chapter 1
of F, and this paper speaks about recognition above it without restating it.
1.2
Method
The method has three steps. First, recognition is rewritten from an act into a relation:
recognition is a predicate on triples (A, B, scope), where the scope is the set of artefacts
selected. This step is necessary, because transitivity is defined for relations only, and an
act has no transitivity to speak of; mixing the two makes the sentence recognition is not
transitive lose its truth value. Second, false acceptance is defined as a checkable event: A
enters a verified record while A’s own checker gives a different value on the same artefact.
Once the definition reaches that granularity, the necessary and sufficient condition and
the count both become finite combinatorial problems. Third, cyclic recognition is written
as a linear system and its least fixed point is computed, with uniqueness decided by the
spectral radius of a nonnegative matrix.
1.3
Discipline and boundaries
Every theorem of this paper comes with a complete proof, and no proof skeleton stands
in for a proof; every quantitative conclusion comes with a recomputable reading together
with the rule of the recomputation; every item that was not actually enumerated is
labelled program and is never written as verified. The paper designs no protocol message
between any two concrete courts, judges no actual recognition practice, and treats no
economic pricing of recognition, which belongs to the clearing layer, whose fields are in
Chapter 6 of H.
1.4
Position in the literature
The paper sits at the crossing of four lines of work, and the difference from each must be
stated, otherwise a reader will take it for an appendix of one of them.
The first line is undecidability and semantic properties. Rice’s theorem states that
every non-trivial property of a program’s extensional behaviour is undecidable [1]; in this
2


<!-- page 3 -->

paper the theorem is not decoration but the cause of the shape of a recognition procedure:
precisely because equivalence is undecidable, recognition can only be conditioned on the
absence of a discovered divergence. The paper does not restate Rice’s proof; it uses one
special case, the equivalence test against a constantly zero program, and writes it as
Proposition 2.4, so that the residual risk of Chapter 7 has a place to stand.
The second line is nonnegative matrices and iteration. The spectral theory of nonneg-
ative matrices gives the Perron properties of positive and irreducible matrices [3], and the
convergence conditions of iteration give the radius of the Neumann series. Theorem 6.1
is a direct application of the two, and its error bound, given as a power of the spectral
radius, follows the classical treatment. The contribution here is not the tools but their
alignment with the bookkeeping act: the coefficients of the asset equation are recognition
intensities, and the condition that the spectral radius be below one translates into mutual
recognition cannot amplify itself.
The third line is non-well-founded sets and coalgebra. Aczel’s non-well-founded set
theory gives a set-theoretic semantics to circular structures [4], and Rutten’s coalgebra
unifies such structures as terminal coalgebras [5]. The paper does not repeat those con-
structions; it notes that its system is a finite linear special case of them, so that uniqueness
can be decided by a spectral radius without invoking a general finality theorem. The value
of the observation is that the uniqueness of cyclic recognition is in practice a matrix
question, not a set-theoretic one; leaving it at the set-theoretic level turns a computable
problem into an uncomputable philosophical one.
The fourth line is learning theory. The relation between VC dimension and sample
complexity [6], and Hoeffding’s tail bound for bounded variables [7], are the standard
tools. Theorem 7.1 does not use them but uses the exact hypergeometric ratio, because
the artefact domain here is finite and the sampling is without replacement, so combi-
natorial counting is tighter than any asymptotic bound. The choice is deliberate: on a
finite domain an asymptotic bound would write an exactly computable quantity as an
approximation, and the discipline of this paper is not to write approximations.
Against these four lines the position of the paper can be put in one sentence: recog-
nition is rewritten from a posture between institutions into a relation predicate on finite
sets, so that each of its properties becomes countable and recomputable. This is not a
mathematicalization of an institutional question; it is the identification of the part of the
question that was already computable, together with an explicit marking of the part that
is not.
2
The Model
2.1
Courts, checkers and verdicts
The artefact domain is a finite set W, and its elements are called artefacts. The verdict
domain is Y = {0, 1, ⊥} with |Y | = q = 3; ⊥means that the checker gives no verdict on
that artefact, which in an actual system corresponds to insufficient evidence or to a case
outside the range of application.
A checker is a partial map f : W →Y , implemented in existing systems by a proof
checker or an SMT procedure [12]. A court is a triple (f, R, L): f is the checker at a
pinned version, R is a frozen version of the rule book, and L is a monotone ledger. The
ledger L is a finite sequence of records of the form (w, v, s, τ, ℓ), denoting artefact, value,
issuing court, time stamp and layer. L obeys three disciplines: it is append-only, the
3


<!-- page 4 -->

value of a written record cannot be changed, and every record carries the issuing court
and the checker version as pointers.
The jurisdiction is a set J ⊆W, the set of artefacts the court is entitled to decide.
Outside its jurisdiction the court’s checker returns ⊥; this is not a question of capacity
but of entitlement, and any non-suspended value given outside the jurisdiction is not
entered in the ledger.
2.2
Three granularities of recognition
The recognition by court A of court B is a decision with three granularities: full trust,
which enters B’s verdict directly as verified; comity, which enters it as an asset awaiting
review and starts an audit; and non-recognition, which enters nothing. The paper treats
only the first two, because only they produce a bookkeeping consequence; non-recognition
produces no record and needs no condition.
The key move is to write recognition as a relation with a scope.
Definition 2.1 (Recognition relation). R(A, B, S) holds if and only if A enters the
verdicts of B’s ledger whose artefacts lie in S as verified; S is called the scope. The
scope S is the set of artefacts corresponding to those records of B’s ledger that A has
selected, so that B has a record at every point of S.
Definition 2.2 (False acceptance). Suppose A enters a verified record of value v on
artefact w, with source B. If fA(w)̸ = v the record is called a false acceptance. The case
fA(w) = ⊥with v ∈{0, 1} counts as false acceptance.
Definition 2.3 (Checker equivalence). Two checkers are equivalent on a class S if and
only if fA(w) = fB(w) for every w ∈S, where suspension equals suspension.
2.3
Proposition: equivalence is undecidable, so recognition
handles evidence
Proposition 2.4. In the model where checkers are given as programs, the equivalence of
fA and fB on S is in general undecidable.
Proof. Take S to be all artefacts and take fB to be the constantly zero program. Then
the equivalence test degenerates into whether fA returns zero everywhere, which is a non-
trivial semantic property. By Rice’s theorem every non-trivial property of a program’s
extensional behaviour is undecidable [1, 2]; returning zero everywhere is extensional and
non-trivial, since there are programs that return zero everywhere and programs that do
not. Hence the test is undecidable.
The proposition fixes the shape of a recognition procedure: recognition cannot be
conditioned on a proof of equivalence, only on the absence of a discovered divergence
on the artefacts already collided. Chapter 7 quantifies that absence as residual risk and
proves that it is always positive. This is not a defect of the procedure but its domain of
definition.
2.4
Why the type distinction is necessary
Before the theorems, one thing must be fixed: recognition is a relation, not an act. Ordi-
nary language says that A recognises B, and that sentence is incomplete in bookkeeping
4


<!-- page 5 -->

terms because it gives no scope. A missing scope produces errors in two directions. A
narrow scope taken for a wide one records untested subject matter as verified; a wide
scope taken for a narrow one keeps an asset out of the ledger that should be in it. The
latter is conservative and the former is dangerous. Every conclusion of this paper takes
the scope as a parameter, which is why the non-transitivity of Chapter 4 has an exact
measure instead of a slogan.
Three granularities and one relation must not be confused. Full trust, comity and
non-recognition are values of a decision; the relation R(A, B, S) is the predicate that
the decision satisfies. A decision without a scope is not a value of the predicate but an
unfinished sentence, and the ledger has no field for it. The first practical consequence is
that a recognition entry without a scope is rejected at the point of entry, not at the point
of review, because no later step can reconstruct the scope that was never recorded.
The same distinction fixes what a dispute about recognition is about. Two courts
disagreeing whether A recognises B are, in this model, disagreeing about the scope, since
the relation itself is defined pointwise. That is why the disputes of Chapter 5 are about
layers rather than about recognition: the layer is the part of the scope that the two courts
read differently, and the resolution of a cross-layer dispute is a priority given by the order,
not a renegotiation of the relation.
3
The Three Certificates of Recognition
3.1
The theorem and its proof
Theorem 3.1 (Sufficiency and necessity of the three certificates). Let A recognise B with
scope S. A’s bookkeeping on S contains no false acceptance if and only if all three of the
following hold:
(i) collision: fA and fB agree on S;
(ii) integrity: every record of B inside S satisfies v = fB(w);
(iii) jurisdiction: S ⊆J(A).
Proof. Sufficiency. Let (w, v) be a verified record entered by A inside S. By (ii), v =
fB(w); by (i), fB(w) = fA(w); by (iii) and the definition of jurisdiction, fA is non-
suspended at w, so v = fA(w) and the record is not a false acceptance.
Necessity, by denying each condition in turn. Deny (i): let w ∈S with fA(w)̸ = fB(w).
By the definition of S, B has a record at w whose value is fB(w), assuming B’s ledger is
itself correct, the other case being the failure of (ii). A enters that record as verified, with
value fB(w)̸ = fA(w), which is a false acceptance. Deny (ii): let B’s record at w ∈S carry
v̸ = fB(w); even if fA = fB on S and S ⊆J(A), A enters v while fA(w) = fB(w)̸ = v,
which is a false acceptance. Note the independence of this clause: it constrains the ledger
of the source, not the relation between the two checkers. Deny (iii): let w ∈S with
w /∈J(A); by the definition of jurisdiction fA(w) = ⊥. If B’s record has v ∈{0, 1}, A
enters v as verified while suspended, a false acceptance; if v = ⊥, A enters a suspended
record as verified, which by the definition of verified, same value and non-suspended, is
a bookkeeping violation. Either way the absence of false acceptance fails.
The shape of the theorem deserves comment: it does not say that the three together
suffice for correct recognition, it says that the three together are exactly equivalent to the
5


<!-- page 6 -->

absence of false acceptance inside the scope. The former is a sufficient condition that a
stronger condition could replace; the latter is a biconditional that cannot be weakened.
In practice the difference means that any scheme replacing three certificates by two has
a counterexample, which is the content of the next section.
3.2
None of the three can be replaced
Proposition 3.2. There exist three failure families, in each of which exactly one con-
dition of Theorem 3.1 fails while the other two hold, and each of which produces a false
acceptance or a bookkeeping violation.
Proof. Take W = {a, b, c} and q = 3.
Family one denies (i) only. Let fA(a) = 0, fB(a) = 1, and let the two agree on b and
c. B has a record at a of value 1 and its ledger is correct. Let S = {a} ⊆J(A). A enters
the value 1 at a as verified while fA(a) = 0: a false acceptance. Here (ii) holds, since B’s
record equals fB(a), and (iii) holds, while (i) fails.
Family two denies (ii) only.
Let fA = fB on S = {a} with fA(a) = fB(a) = 0,
while B’s ledger records the value 1 at a, having been back-filled once in violation of
monotonicity. A enters 1 as verified and fA(a) = 0: a false acceptance with (i) and (iii)
both holding.
Family three denies (iii) only. Let S = {a}, fA(a) = ⊥since a /∈J(A), fB(a) = 1,
and B’s record is correct. If A enters the point as verified, the definition makes it a
false acceptance; if A does not enter it, recognition is incomplete on S and the ledger is
short of a record. The failure of (iii) therefore yields a dilemma, a false acceptance or an
incomplete recognition, not a pure false acceptance.
The independence of family three therefore needs a finer statement: it constrains the
completeness of recognition rather than the correctness of a single record. In practice
it corresponds to recognition beyond the jurisdiction, where the receiving court gives a
conclusion on subject matter it is not entitled to decide; even if the conclusion happens
to agree with the source, it is not a recognition, because the source is equally not entitled
on that subject matter.
The conclusion of Proposition 3.2 is that the three conditions correspond to three
independent failure mechanisms none of which follows from the other two. The theorem
of Section 3.1 gives their conjunction as the biconditional; this section gives their mutual
irreducibility. Together they are the complete form of three certificates that are sufficient
and irreducible.
3.3
What the three certificates cost
The three conditions differ in cost, and the difference fixes the practical shape of the
procedure.
The cost of (i), collision, is set by the size of the scope and the cost of generating
artefacts: each artefact must be run through both checkers at least once, at a cost of
|S| times the running time. By Proposition 2.4 a collision cannot establish equivalence
but only the absence of a discovered divergence, so the cost also contains the price of the
residual, treated in Chapter 7.
The cost of (ii), integrity, is set by the length of the ledger and the density of pointers:
every record must be checked for a traceable issuing pointer, a monotone time stamp and
6


<!-- page 7 -->

no back-filling. This is a purely structural check, linear in the number of records and
independent of artefact generation.
The cost of (iii), jurisdiction, is one set inclusion test, that is a constant.
The three costs are thus of three magnitudes: proportional to the scope, proportional
to the ledger length, and constant. This explains why recognition procedures in practice
always test (iii) first, then (ii), then (i): subject matter without entitlement is excluded
first, structural errors of the source ledger are excluded next, and only then is the cost
of artefact generation paid for a collision. The order does not change the condition, only
the expected cost.
3.4
A completed proof: why exactly three cover
The proof of Section 3.1 gives the skeleton, and each step of the skeleton deserves to be
opened out, because the phrase exactly cover is itself the conclusion.
Sufficiency first. Let the three certificates hold: the certificate is recomputable, the
conditions of application can be given, and the jurisdiction is authorised. What must
be shown is that no exploitable class of defect remains. Exploitable means that there
is an artefact w on which the receiver enters a verified record while its own checker
gives a value different from the issuer’s.
Every source of such an error is exhausted
by three cases: the issuer’s certificate is itself wrong, the issuer’s conditions of decision
differ from the receiver’s, or the issuer was not entitled to decide w. The three cases
exhaust the possibilities because every decision is constituted by three elements, the
input (certificate), the rule (condition) and the permission (jurisdiction), and a defect
can fall only in one of them.
The three certificates exclude the three classes one by one: a recomputable certificate
excludes the first, a statable condition excludes the second, since a statable condition
means the receiver can recompute independently and a difference then shows who is
wrong, and an authorised jurisdiction excludes the third. With all three, all three classes
are excluded and no exploitable defect remains.
Necessity next. Let one certificate be zero. (1) Certificate not recomputable: there is
an artefact whose certificate depends on a replaced checker version, so the issuer computes
a true value under the old version and the receiver a false value under the new one, the
two differ and the receiver cannot tell who is wrong, hence a false acceptance is possible.
(2) Condition not statable: there is an artefact on the boundary of the issuer’s term, the
receiver reads it literally as true and the issuer means false, the two differ and no dialogue
is possible, hence a false acceptance is possible. (3) Jurisdiction not authorised: there
is an artefact the issuer was not entitled to decide, its true value is held by a checker of
another jurisdiction, and the receiver enters the verdict while the true value is opposite,
hence a false acceptance is possible. Each construction uses one certificate at zero and
the other two at one, so the three are not substitutable.
The two directions together give: the three certificates hold if and only if no class of
defect is exploitable. The biconditional is conditional: it is limited to the model in which
a decision is constituted by input, rule and permission. If the model changes, for instance
when a decision also depends on a third-party data source, the elements become four and
the three certificates no longer cover, so a fourth must be added. The limitation must be
written down, otherwise covering is read as unconditional.
Recomputability here means what it means in the tradition of formal proof, where
the certificate is the proof object itself and the checking is mechanical [19, 11]: the
7


<!-- page 8 -->

point of the certificate is not that it persuades a reader but that it can be re-run. The
difference from that tradition is the scope of what is certified: a proof certifies a theorem,
and a recognition certificate certifies a relation between two courts, which includes the
entitlement of the receiving court and therefore cannot be fully mechanised.
3.5
Costs are not one price
The cost of the three checks differs by three orders of magnitude, so in practice the three
certificates are not all checked but checked in the order of cost, cheapest first.
This
section gives the cost model and the readings.
The jurisdiction check is constant: compare the jurisdiction list, at cost c3.
The
certificate traceback is linear in the length of the certificate chain: a verdict’s certificate
must be traced back to the instrument version, the library version and the clause version,
a chain of length ℓat unit cost c1, hence ℓc1. The collision check is linear in the number
of terms: the glossary has T items, each requiring its condition of application and its
counterexample condition to be checked, at unit cost c2, hence Tc2.
Measurement 3.3. C = ℓc1 + Tc2 + c3. With ℓ= 5, T = 8, c1 = 1, c2 = 3, c3 = 1 one
obtains C = 5 + 24 + 1 = 30, with the three shares 16.7%, 80.0% and 3.3%. The collision
check takes four fifths of the total, which is against intuition: one usually supposes that
recomputing the certificate is the expensive part, while in fact confirming that the other
court has understood is the expensive part, because the former is a comparison a machine
can do and the latter needs a human judgement of meaning. [Measured]
The cost structure fixes the order. In the order jurisdiction, certificate, collision, the
expected cost is
E[C] = c3 + (1 −p3)

ℓc1 + (1 −p1)Tc2

,
where p3 is the share of ultra vires verdicts and p1 the share of certifiably unrecomputable
ones. With p3 = 0.3 and p1 = 0.1 one obtains E[C] = 1 + 0.7 × (5 + 0.9 × 24) = 19.62,
a saving of 34.6% over the unsorted 30. The saving comes from two early interceptions:
the thirty per cent of ultra vires never reach recomputation, and the ten per cent of
unrecomputable certificates never reach the collision check.
If the order is reversed, collision first and jurisdiction last, then E[C] = 24 + 0.9 ×
(5 + 0.7 × 1) = 24 + 5.13 = 29.13, almost the unsorted cost. The comparison shows that
the order is not a matter of style: it is worth 34.6% of the cost. Institutionally the order
should be written into the rule book rather than left to the discretion of the operator.
Check
Cost term
Value at the reading
Share
Growth
jurisdiction
c3
1
3.3%
constant
certificate
ℓc1
5
16.7%
linear in ℓ
collision
Tc2
24
80.0%
linear in T
total unsorted
C
30
100%
—
sorted forward
E[C]
19.62
—
saving 34.6%
sorted reversed
E[C]
29.13
—
saving 2.9%
Table 3.1: Cost decomposition and the effect of the checking order
Table note. Parameters ℓ= 5, T = 8, c1 = 1, c2 = 3, c3 = 1, p3 = 0.3, p1 = 0.1; the shares are of the unsorted total 30,
and the savings are relative to it.
8


<!-- page 9 -->

3.6
A decision tree
The order can be written as a decision tree with two exits at each node and depth three,
four leaves in all: all passed, refused on jurisdiction, refused on certificate, refused on
collision.
The root tests jurisdiction at cost c3 with pass probability 1−p3; the second level tests
the certificate at cost ℓc1 with pass probability 1 −p1; the third level tests the collision
at cost Tc2 with pass probability 1 −p2. The four leaf probabilities are
P(all passed) = (1 −p3)(1 −p1)(1 −p2),
P(jurisdiction) = p3,
P(certificate) = (1 −p3)p1,
P(collision) = (1 −p3)(1 −p1)p2.
With p3 = 0.3, p1 = 0.1 and p2 = 0.2 the four probabilities are 0.504, 0.300, 0.070 and
0.126, summing to 1.000. Half of the verdicts reach the deepest level and thirty per cent
are stopped at the first step; the former bears the whole cost and the latter almost none.
If p3 could be raised to 0.6, for instance by a finer jurisdiction list, the all-passed share
falls to 0.288 and the average cost to about 14, nearly a further halving.
The tree has a second use: it locates the gap. If the collision-refusal share of a class
of verdicts is abnormally high, the glossary is at fault rather than the verdicts. A single
score cannot do this, because a score is one number while the tree has four leaves. The
reading follows the classical lesson of program testing, that a test can show the presence
of a defect and not its absence [9]: the collision leaf is a test, not a proof, and its refusal
rate is a measure of the glossary’s coverage rather than of the verdict’s correctness.
4
The Non-Transitivity of Recognition
4.1
The collision lemma: what a chain forces to be equal
Lemma 4.1. Suppose A and B pass a collision on scope A, and B and C pass a collision
on scope B, that is fA = fB on A and fB = fC on B. Then fA = fC on A ∩B.
Proof. Take w ∈A∩B. Since w ∈A, the first collision gives fA(w) = fB(w); since w ∈B,
the second gives fB(w) = fC(w). By the transitivity of equality, fA(w) = fC(w).
The strength of the lemma is that it delimits exactly what a chain of collisions
guarantees: the intersection A ∩B, not the union of the two endpoint scopes and not the
endpoint scopes themselves. False acceptance can therefore occur only on the difference
of the endpoint scope C and the intersection A ∩B. Call this difference the set of free
positions and denote its cardinality by v. What is preserved is that the chain forces
equality on the intersection; what is easily misread is that two passed collisions make the
endpoints agree on all their scopes.
4.2
The exact count of false acceptance
Theorem 4.2. Let the artefact domain have size n and the value domain size q, and let
the checkers take arbitrary values on W. Among all triples (fA, fB, fC) satisfying fA = fB
on A and fB = fC on B, the proportion of those in which A and C diverge on at least
one point of C \ (A ∩B) is exactly 1 −q−v, where v = |C \ (A ∩B)|.
9


<!-- page 10 -->

jurisdiction
cost c3 = 1
pass 1 −p3
refused
P = 0.300
certificate
cost ℓc1 = 5
pass 1 −p1
refused
P = 0.070
collision
cost Tc2 = 24
pass 1 −p2
refused
P = 0.126
recognised
P = 0.504
cost 30
fail p3
pass 1 −p3
fail p1
pass
fail p2
pass
Why the order is written into the rule book. Three of the four leaves are
refusals and they cost 1, 6 and 30 units respectively; sorting the tests so that the
cheapest refusal comes first turns the expected cost from 30 into 19.62, and leaves
the truth of the three certificates untouched.
Figure 3.1: The three certificates as a decision tree: depth three, four leaves, and an expected
cost that depends on the order rather than on the conditions.
Proof. First count the triples satisfying both collisions. The map fA is free on W, giving
qn choices; fB is pinned by fA on A and free off A, giving qn−|A|; fC is pinned by fB on
B and free off B, giving qn−|B|. The total is N = q3n−|A|−|B|.
Next count those in which A and C agree on every free position. Let U = C \(A∩B)
and split it into three classes. If w ∈A but w /∈B, then fA(w) is pinned through fB(w)
while fC(w) is free, so fC(w) = fA(w) with equal weight 1/q; if w ∈B but w /∈A,
symmetrically 1/q; if w lies in neither, both are free and the probability is again 1/q.
Each free position contributes one factor 1/q, and the values at distinct free positions are
independent coordinates in the count. Hence the number of triples agreeing everywhere
is N/qv, and the proportion diverging somewhere is 1 −q−v.
Two points must be stated. First, this is an exact count over a finite set and depends
on no probabilistic interpretation; reading it as a probability requires the additional
assumption of equal weight and independence, that is that the checkers take values
uniformly and independently at each position. If the errors of a real checker are correlated
10


<!-- page 11 -->

across artefacts, the equal-weight model over- or under-estimates the proportion, and
only the qualitative conclusion of Lemma 4.1 survives. Second, v = 0 gives a positive
conclusion: when C is covered by A ∩B, a chain of collisions guarantees agreement at
the endpoints, and transitivity holds on that scope.
4.3
When the transitive closure is safe
Corollary 4.3. Recognition is transitive on a family of scopes (A, B, C) if and only if C
is covered by A ∩B, that is C ⊆A ∩B.
Proof. Sufficiency is given by Lemma 4.1. Necessity: if there is w ∈C with w /∈A ∩B,
then by the construction of Theorem 4.2 there is a triple satisfying both collisions whose
endpoints diverge; that triple is a counterexample, so transitivity fails.
The corollary means that transitivity is not an intrinsic property of the recognition
relation but a property of the configuration of scopes. The same pair of courts may be
transitive under one configuration and not under another. The safety boundary of chained
carriage depends not on the reliability of the middle court B but on the intersection of
the scopes of A and C; the reliability of the intermediary guarantees only the values on
A ∩B, and the part of the endpoint scope outside that intersection has nothing to do
with B.
4.4
The general chain: how the loss accumulates
The three-step case is a special case. Real ledgers carry chains of seven or eleven steps,
and an estimate that applies one proportion to every step is unusable.
This section
generalizes the three-step result to any length and gives the accumulated form.
Let the chain have m steps with scopes S1 to Sm and value domain size q. Step i
is issued by court i upon the checker of court i + 1. Define the difference of step i as
vi = |Si \ (Si−1 ∩Si)| and set v1 = 0. The proportion of false acceptance at step i is
exactly 1 −q−vi, a per-step quantity and not a quantity of the whole chain.
The event that the receiver at the end finds everything in agreement has a probability
equal to the product of the per-step agreements, because each step’s decision depends
only on the values on its own difference set, and disjoint parts of the differences can
be filled independently by different checkers. Hence the whole-chain proportion of false
acceptance is
Pm = 1 −
m
Y
i=1
q−vi = 1 −q−V ,
V =
m
X
i=1
vi.
In logarithmic form, ln(1 −Pm) = −V ln q.
The reading is that the longer the chain and the larger the total difference, the closer
Pm is to one; the rate of convergence is set by the sum of the vi, not by the number of
steps. A chain of many steps each with zero difference remains perfectly safe; a chain of
few steps one of which has a huge difference can produce false acceptance almost surely.
An extra recognition costs safety only when vi = 0; as soon as a new step introduces
a new free position it cuts the whole-chain safety by a factor q−vi. The composition of
recognitions is multiplicative, not additive, and every factor is below one.
The whole-chain proportion depends only on the total difference V . This gives an
operable criterion: to require P ≤ϵ under the first reading, that the proportion of false
acceptance not exceed ϵ, one solves V ≥log3

1/(1 −ϵ)

; with q = 3 and ϵ = 0.05
11


<!-- page 12 -->

the bound is 0.047, that is at least one point, and at ϵ = 0.01 it is 0.009, again one
point. Under the second reading, that the residue q−V itself not exceed ϵ, one solves
V ≥log3(1/ϵ), which gives 2.727, at least three points, at ϵ = 0.05 and 4.192, at least five
points, at ϵ = 0.01. Both readings are quoted from the recomputation and the reading
in use must be named.
Steps m
v per step
Total V
Pm
Agreement
3
1
3
0.962963
0.037037
5
1
5
0.995885
0.004115
7
1
7
0.999543
0.000457
11
1
11
0.999994
0.000006
3
2
6
0.998628
0.001372
5
2
10
0.999983
0.000017
Table 4.1: Whole-chain false acceptance against the total difference at q = 3
Table note. Pm = 1 −q−V with q = 3; the six readings are computed from the closed form and agree with the
enumeration to the last digit.
Measurement 4.4.
Enumeration of triples, with n the size of the artefact domain,
q = 3 and v the number of free positions: at v = 1 there are 6561 triples of which 4374
are false acceptances, a proportion of 0.666667; at v = 0 there are none; at v = 2 there
are 5832, a proportion of 0.888889. For n = 5 in three asymmetric configurations: at
v = 2 there are 177147 triples with 157464 false acceptances, 0.888889; at v = 4 there
are 174960, 0.987654; at v = 3 there are 1594323 triples with 1535274 false acceptances,
0.962963. The six readings deviate from the closed form by zero to three decimals; the
rule of recomputation is in Appendix B. [Measured]
Measurement 4.5. In the other direction, if each step has two free positions then three
steps give P = 1 −3−6 = 0.998628 and five steps give 1 −3−10 = 0.999983. Raising the
difference from one to two is equivalent to doubling the length of the chain. This again
shows that the total difference, not the number of steps, is the only variable. [Measured]
A
B
C
A ∩B
free positions
v = |C \ (A ∩B)|
What the lens forces. Two passed collisions force equality only on A ∩B; the v free
positions of C carry the residue 1 −q−v, which is 2/3 at v = 1 and 0.888889 at v = 2.
Transitivity holds exactly when C ⊆A ∩B, that is when v = 0.
Figure 4.1: The scope of a chain of collisions: what the lens forces to be equal, and the v free
positions on which the endpoints may still diverge.
12


<!-- page 13 -->

4.5
Why the difference set is the only variable
One might ask whether the size q of the value domain is also a variable, and why enlarging
q does not simply make the chain safe. Enlarging q does lower the probability that a
single position is guessed, but it also enlarges the space that a collision must search, and
the two effects cancel.
If the checkers were compared point by point over the whole difference, the proportion
at step i would be 1 −q−vi, monotone decreasing in q, and enlarging the value domain
would appear beneficial.
But in real bookkeeping the receiver does not compare the
whole difference point by point; it compares the points that are sampled. If k points
are sampled, the effective difference is the sampled part of the vi, whose expectation is
vik/|Si|. What enters the formula is not vi but its sampled cover.
This explains why enlarging the value domain rarely works in practice: it enlarges
|Si|, lowers the coverage ratio, and the effective difference may even rise. Only two means
are effective: shrink the difference, by making C ⊆A ∩B, or raise the coverage, by
making k/|Si| approach one.
Hence the cost constraint. Let a single check cost c and the required coverage be κ;
then the cost at step i is cκ|Si| and the safety gain is −ln

1 −q−κvi

. Their ratio is the
marginal efficiency
ηi =
ln

1/(1 −q−κvi)

cκ|Si|
.
For small vi the numerator is close to q−κvi ln q, so ηi decays exponentially in vi; for large
vi the numerator is close to κvi ln q, so ηi tends to the constant ln q/c. The marginal
efficiency is therefore very low for small differences and flat for large ones: patching a few
points brings very little, while patching the whole difference is linear. The engineering
conclusion is not to patch scattered points: either patch nothing, or patch the difference
to zero.
5
Conflict: Same Layer Cannot Stand, Different
Layers Can
5.1
The two theorems
A set of verified records is consistent if and only if no two records on the same artefact
and the same layer carry different values. Consistency here is semantic and not syntactic:
two records may be textually identical and semantically different when their layers mean
different things, which is why the layer and the layer’s source enter the semantics of the
record rather than its annotation [20]. The predicate plays the part that the rule of
recognition plays in a legal system, deciding which records count as verified at all [13].
Theorem 5.1 (The division of conflict). Let A and C give verdicts with different values
on the same artefact w at the same layer, both entered as verified. Then at least one of
the two records is a false entry.
Proof. A checker is a function: given court and artefact the value is unique, so fA(w)
and fC(w) are each unique. If both records equal their checker’s value, the two values
being different means fA(w)̸ = fC(w); both records satisfy condition (ii) of Theorem 3.1,
since the ledger of each source is correct, but at least one side violated (i), collision, when
13


<!-- page 14 -->

recognising, because the two courts never passed a collision on that artefact and yet the
records carry different values. Hence at least one is a false acceptance.
Theorem 5.2 (Cross-layer coexistence). Records on different layers are not constrained
by the consistency predicate, so verdicts with different values on any number of layers
may coexist in one ledger.
Proof. The consistency predicate constrains only pairs of records on the same layer; a
cross-layer pair lies outside its range and can therefore be satisfied together.
The two theorems together give two rules of conflict handling. First, a same-layer
conflict must be resolved before entry: until it is resolved neither record may be marked
verified, both being marked as awaiting review. Second, cross-layer coexistence must
carry the layer’s source: every record states its layer, otherwise a legitimate cross-layer
coexistence is misread as a same-layer conflict and triggers an unnecessary freeze.
5.2
Counting
Proposition 5.3. Let one artefact carry L layers, each layer taking one of q values, with
at most one verified record per layer. Then the number of maximal consistent verified
profiles is (q + 1)L, and if every layer must carry a record it is qL.
Proof. The layers are independent: each takes one of q values or is silent, giving q + 1
possibilities, and L independent layers multiply to (q + 1)L. Requiring a record in every
layer removes the silence and gives qL.
Measurement 5.4.
With L = 3 and q = 3 one obtains (q + 1)L = 64 and qL = 27, a
silence gain of 37; with L = 4 it is 256 and 81, a gain of 175; with L = 5 it is 1024 and
243, a gain of 781. The rule is: the number of profiles allowing silence is (q + 1)L, the
number with every layer filled is qL, the gain is the difference and the denominator of
any ratio is the filled count. The reading shows that the layer must be an explicit field of
the ledger: if the layer is not entered, the 64 legal profiles are compressed into a spurious
conflict among three values and the conflict rate is artificially inflated. Conversely, if
layers may be added at will, conflicts can be diluted without limit, since every divergent
verdict can declare a new layer for itself. The layer set must therefore be part of the
frozen rule book and may not be extended by an issuing court on the spot. [Measured]
Quantities
L = 3, q = 3
L = 4, q = 3
L = 3, q = 2
L = 5, q = 3
profiles with
silence
64
256
27
1024
profiles fully
filled
27
81
8
243
silence gain
37
175
19
781
conflict rate
0.888889
—
0.750000
0.987654
Table 5.1: Profile counts, silence gains and the conflict rate bound
Table note. Profiles are (q + 1)L and qL; the conflict rate is 1 −q1−L from Section 5.9 and is given where a reading exists
(q = 2, L = 3: 0.750000; q = 2, L = 5: 0.937500; q = 3, L = 3: 0.888889; q = 3, L = 5: 0.987654).
14


<!-- page 15 -->

5.3
The format of double settlement
Theorems 5.1 and 5.2 fix the record format uniquely: every record must carry a layer
identifier and a layer source, the version of the rule book that defined the layer, and the
absence of either makes the record a same-layer record. The format is
(artefact, value, issuing court, rule book version,
layer, layer source version, time stamp).
Every item corresponds to a theorem or a counterexample: artefact and value to the
definition of false acceptance; issuing court and rule book version to clause (ii) of Theo-
rem 3.1; layer and layer source version to the coexistence condition of Theorem 5.2; time
stamp to the monotonicity of the ledger. Nothing is decoration. The fields of double
settlement are in Chapter 6 of H; this paper requires only that a record carry the source
of its layer and does not restate the settlement fields.
5.4
A three-layer example
Let an artefact w be decided on three layers: the fact layer, whose verdict says that
the artefact satisfies article three of rule R; the procedure layer, whose verdict says that
the decision was produced by checker C at version v; and the authorisation layer, whose
verdict says that the court is entitled on this subject matter. The three may be true
together or in any combination.
Case one, all three true: three records, all with value 1, on distinct layers, no conflict;
the asset is entered as full trust.
Case two, fact false, procedure true, authorisation true: the machine certificate is
complete but the conclusion does not match the fact. Procedure and authorisation are
not in conflict and the fact layer alone is false; by Theorem 5.2 the three may coexist, but
the false value of the fact layer must be entered and may not be covered by the truth of
the procedure layer. This is the shape of technically complete and factually wrong, and
its handling is to return the fact layer without withdrawing the procedure layer.
Case three, fact true, procedure true, authorisation false: the conclusion is correct,
the procedure complete, and the court not entitled. By clause (iii) of Theorem 3.1 such
a record is recognition beyond the jurisdiction: even if the value happens to be right it
is not a recognition. The handling is to mark the record ultra vires and freeze it, not to
enter it because it was right. This clause is the most often neglected in practice, because
correctness is convenient; but being right in the ledger is not being entitled.
Case four, fact true, procedure false, authorisation true: the conclusion is correct but
the certificate is not recomputable, for instance because the checker version was replaced.
The false value of the procedure layer makes the whole record unverifiable, and the fact
layer, though true, cannot be entered, because the ground of entry is the certificate and
not the conclusion. This clause shows why the procedure layer must be a layer of its own:
merged into the fact layer, a case with a right conclusion and a broken certificate would
be misrecorded as true.
The four cases have four different handlings and share one format. That is the use
of the layer field: one format, several dispositions. Without the layer the four cases are
compressed into two and the dispositions are distorted with them. Case two is the one
the legal tradition calls a hard case, in which rules point in different directions and no
rule settles the matter [14]; the difference is that here the directions are named by layers,
so the hardness is localised instead of being left to judgement.
15


<!-- page 16 -->

5.5
The two rules and their costs
Rule one: resolve a same-layer conflict before entry. Its cost is the delay of entry, equal
to the longest single review needed to resolve the conflict. The price is a loss of liquidity
and the gain is ledger consistency.
Rule two: cross-layer coexistence must carry its source. Its cost is two extra fields
per record, the layer and the source version, so storage grows linearly; the gain is that
coexistence is not misread as conflict and an unnecessary freeze is avoided.
The trade-off is not symmetric: the cost of rule one accumulates with time and the
cost of rule two is paid once. In a ledger that runs for long, rule two should therefore
be applied unconditionally, while rule one should carry a time limit, after which an
unresolved conflict is degraded to permanently awaiting review and no longer blocks
other records. The limit itself must be part of the frozen rule book, otherwise it can be
used to freeze an opponent’s records indefinitely.
5.6
The layer lattice: why same-layer conflict is inevitable
The preceding sections divided conflicts into same-layer and cross-layer but gave only
verdicts, not structure. This section writes the layers as a partial order and shows that
the difference between the two kinds is not a difference of degree but a difference in the
shape of the lattice.
Let the layer set be L with a partial order ≤denoting strength of jurisdiction: ℓ≤ℓ′
means that every verdict at ℓcan be overturned at ℓ′. If L is a lattice, any two layers
have a least upper and a greatest lower bound. Recognition requires consistency only
within a layer; across layers it requires only that the higher may overturn the lower, not
that they agree.
In this structure a same-layer conflict is two verdicts on the same layer ℓgiving
different values on one artefact and both passing the three certificates of that layer. A
cross-layer conflict is verdicts on ℓand ℓ′ that disagree while ℓ≤ℓ′, so that the value at
ℓ′ takes priority.
The two are of entirely different character. A same-layer conflict cannot be dissolved,
because dissolution needs an adjudicator above that layer, and there is no same-layer
adjudicator above it; if there were one it would not be above but another layer.
A
cross-layer conflict can be dissolved, with priority given directly by the order and no
adjudication needed.
The conclusion has a direct proof. Let two same-layer verdicts f and g differ at w. To
dissolve them one needs h on the same layer such that both take h as authoritative. But
if h is on the same layer it has the same standing as f and g, and each of them may refuse
h, so h is not an adjudicator; if h is on a higher layer the dissolution is not same-layer,
and cross-layer conflicts need no adjudication in the first place. Same-layer conflicts can
therefore be dissolved only by force, and force is not one of the three certificates but
an intrusion of power. That is why the handling of same-layer conflict is written as a
dichotomy: either admit the conflict and settle doubly, or flatten it by force and record
the flattening. There is no third road.
Cross-layer coexistence, by contrast, has a counting benefit. With L layers each taking
q values, the number of maximal consistent profiles is (q +1)L, where q +1 arises because
each layer either gives one of q values or declares itself silent. If silence is forbidden the
count is qL, and the difference (q + 1)L −qL is the expressive gain of allowing a layer to
be silent. At L = 3, q = 3 it is 64 −27 = 37; at L = 4 it is 256 −81 = 175; at L = 5
16


<!-- page 17 -->

it is 1024 −243 = 781. The gain grows exponentially in L, so the more layers the more
important silence is; conversely, if silence is forbidden at any layer, more layers narrow
the profile space and conflicts are more easily forced into one layer.
5.7
Dilution: why a temporary layer is a hole
The base text mentioned that a layer may be extended by an issuing court on the spot,
but only as a reminder. Under the lattice structure the sentence can be sharpened into
a theorem.
Let the current layer set be L and the number of conflicts k. If any court may add a
layer when a conflict arises, temporary extension, then each extension pushes a conflict
into a new layer where it is no longer same-layer, and the number of same-layer conflicts
falls. In the extreme, k conflicts can be turned into cross-layer conflicts by k extensions
and disappear.
This is not rhetoric. Let an extension cost cL and the handling of a conflict cost cK;
the net gain of an extension is cK −cL. As long as cL < cK a rational issuer extends, and
cK is usually far above cL, because handling a conflict needs double settlement, public
records and a loss of reputation, so extension is almost always profitable. This explains
why the number of layers in real systems only grows. The pattern is familiar from the
history of research programmes, where a hard core is protected by a belt of auxiliaries
that absorbs the objections one at a time [10]: the belt grows, the core is untouched, and
the growth is read as progress rather than as evasion.
There is one countermeasure: freeze the layer set into the version of the rule book.
Once frozen, an extension must go through a version change, whose cost is no longer cL
but cV , usually several orders higher; the net gain becomes cK −cV < 0 and extension is
no longer profitable. The technical consequence of freezing is that the number of conflicts
no longer falls with extension and must actually be handled.
Freezing has a side effect that must be stated: it leaves new kinds of artefact with
nowhere to go. If an artefact type falls outside the semantic range of the existing layers,
freezing forces it into one layer and thereby creates a new same-layer conflict. Freezing
must therefore be accompanied by a freezing of the semantic range of the layers, and the
rule book must state that artefacts outside the range are not accepted rather than entered
at the nearest layer. The former is a boundary, the latter another form of dilution.
5.8
A complete three-layer computation
Take L = 3 with a fact layer ℓ1, a procedure layer ℓ2 and a normative layer ℓ3, ordered
ℓ1 ≤ℓ2 ≤ℓ3, and q = 2, pass and fail. On an artefact w the three verdicts are (pass,
pass, fail).
By the definitions ℓ1 and ℓ2 agree, ℓ2 and ℓ3 disagree, and ℓ2 ≤ℓ3, so this is a cross-
layer conflict, handled by taking ℓ3 as authoritative and recording ℓ2 as overturned. Three
lines must be written: ℓ1 pass, ℓ2 pass, overturned by ℓ3, and ℓ3 fail. If only the final value
fail were written, the records of ℓ1 and ℓ2 would be erased and a reader could neither see
at which layer the overturning happened nor compute the rate of overturning.
Now a same-layer example: on ℓ1 there are two verdicts, one pass and one fail. Neither
can adjudicate ℓ1 itself, so the case goes up to ℓ2. After the ascent the verdict at ℓ2
becomes the final value of that artefact, but both verdicts at ℓ1 must be kept and marked
as a same-layer conflict, escalated. If ℓ2 also conflicts, the case goes to ℓ3; if ℓ3 conflicts,
17


<!-- page 18 -->

the conflict has reached the top and can only be settled doubly.
Double settlement requires two sets of values to be valid at once: one settled on pass
and one on fail, each carrying its own cost, and the two may not be merged into a partial
pass. The reading: an artefact in conflict at all three layers costs 23 = 8 times a single
layer, because both values of every layer must be kept. That is the real price of double
settlement and the economic reason why institutions prefer to extend layers.
5.9
An upper bound on the conflict rate
Let there be L layers, q values per layer and N artefacts, with the verdicts at each
layer independent and identically distributed. Then the expected number of same-layer
conflicts is E[k] = LN

1 −q1−L
.
Measurement 5.5.
The derivation is direct: one artefact has qL combinations across
the L layers, of which q are all-equal, so the conflict probability is 1 −q/qL = 1 −q1−L.
At q = 2, L = 3 it is 1 −2−2 = 0.75; at q = 2, L = 5 it is 1 −2−4 = 0.9375; at q = 3,
L = 3 it is 0.888889; at q = 3, L = 5 it is 0.987654. The more layers, the higher the
conflict probability, which is against the intuition that more layers are safer, because the
share of all-equal combinations decays as q1−L. [Measured]
The bound is not exact, since it assumes independence, but it gives an important
reading: the conflict rate rises towards one with the number of layers, so adding layers
to reduce conflicts does not work under independence. In real institutions adding layers
does often coincide with fewer conflicts, and the cause is not the number of layers but the
new adjudication power the layer carries, which turns conflicts into cross-layer ones. The
reading therefore also explains the dilution mechanism: it is not the layer that makes
a conflict disappear but the adjudicative power that reroutes it.
One remark on the
direction of the error is needed: when errors are correlated the independence assumption
usually underestimates same-layer conflicts, because correlated errors push several layers
in the same direction at once, so a design value taken from the bound should keep a
margin.
6
The Fixed Point: When Cyclic Recognition Has a
Unique Value
6.1
The system and the theorem
A court’s asset value is the number of artefacts it may enter as verified: its own verdicts,
plus the verdicts it has recognised from other courts, minus the part it has written off.
Suppose the courts are 1, . . . , n, with asset value xi and own nett contribution ci.
Write the directional structure as a nonnegative matrix Λ, with entry Λij being the
intensity of A’s recognition of B. The asset values then satisfy
xi = ci +
X
j
Λijxj,
that is
x = c + Λx.
The Λij measure the bookkeeping effect triggered by one issued unit of B’s record, so
Λij ∈[0, 1]; they come from the implemented interfaces, and writing them down is reading
the interface rather than inventing a meaning. Every coefficient being nonnegative, Λ is
a nonnegative matrix, and x is its fixed point in Book C of K.
18


<!-- page 19 -->

Theorem 6.1 (Existence and uniqueness of the fixed point). If the spectral radius ρ(Λ) <
1, then I−Λ is invertible, (I−Λ)−1 = P
k≥0 Λk holds, and the system has a unique solution
x∗= (I −Λ)−1c,
which is nonnegative when c ≥0.
Proof. Since ρ < 1 the Neumann series
P
k Λk converges, and (I −Λ)
PN
k=0 Λk = I −ΛN+1,
so letting N →∞gives (I−Λ) P
k≥0 Λk = I. Hence I−Λ is invertible and x∗= (I−Λ)−1c
is well defined. For uniqueness, any solution x satisfies x = c+Λx, that is x = (I−Λ)−1c =
x∗. For nonnegativity, c ≥0 and the coefficients Λij ≥0 make every term of the series
nonnegative, so their sum is nonnegative.
The theorem assumes nothing divergent, which matters for the practical reading: if
the spectral radius reaches one, the bookkeeping may have no value or may have many.
Two examples make the distinction concrete and belong here rather than in a later section,
because they show what the hypothesis rules out.
The first is no solution. Take ρ = 2, Λ =
 
2
0
0
0
!
, c = (1, 1). The first equation gives
x1 = 1 + 2x1, that is x1 = −1, and the second gives x2 = 1. A negative asset value is
not a negative number but an unintelligible entry, and the system has no economically
meaningful solution.
The second is infinitely many solutions with no unique value. Take ρ = 1, Λ =
 
0
1
1
0
!
,
rows summing to one, c = (0, 0). Then any (t, t) is a solution, and t is not determined
by the system. If one reads x as the asset value, this means that the value of two courts
that only recognise each other is arbitrary: any nonnegative number is an equilibrium.
The two cases show that the fixed-point theorem is not a statement about the exis-
tence of a formal solution but about its computability: whether the value is unique and
nonnegative is determined by the spectral radius, which is a property of the matrix and
can be read from the interface.
6.2
The error decays geometrically
Iteration gives a computable fixed point, and its rate is set by the spectral radius.
Lemma 6.2. Let σ = ∥Λ∥∞= maxi
P
j Λij and suppose σ < 1. Then for every k,
∥xk −x∗∥∞≤
σk
1 −σ∥x1 −x0∥∞.
Proof. The map is T(x) = c+Λx, and for any z in the space of vectors ∥T(z)−T(z′)∥∞≤
σ∥z −z′∥∞, since the i-th row sum bounds the i-th coordinate. Iterating the affine map
gives xk −x∗= Λk(x0 −x∗), whence ∥xk −x∗∥∞≤σk∥x0 −x∗∥∞. Moreover x∗−x0 =
P
t≥0(xt+1 −xt) and ∥xt+1 −xt∥∞≤σt∥x1 −x0∥∞, so ∥x0 −x∗∥∞≤∥x1 −x0∥∞/(1 −σ).
Substituting gives the bound. When Λ is nonnegative and irreducible the asymptotic
rate is the spectral radius, which is at most σ; the bound above is therefore conservative,
and it is the form used in the readings.
19


<!-- page 20 -->

In the numerical form, take ρ = 1/2 and x = c+Λx with Λ = 1
2
 
0
1
1
0
!
and c = (1, 1).
Then
(I −Λ)−1 = 4
3
 
1
1/2
1/2
1
!
,
x∗= (2, 2),
and σ = ρ = 1/2, so (I −Λ)−1 has a row sum of exactly 1/(1 −ρ) = 2. Starting from
(0, 0) the iteration reaches within 10−6 of the fixed point after 21 steps; starting from
(5, 0), after 23 steps. The error at step k = 10 is 1/512 = 0.001953, which agrees with
the bound σ10/(1 −σ) = 2/1024.
The reading: the price paid for deterministic convergence is that the number of steps
grows with the logarithm of the accuracy, and the constant in front is set by the distance
of the initial value and the spectral radius. The advantage for recognition bookkeeping
is that recognition decisions can be made before the iterate has settled: once the iterates
are closer than a band, the entries can be made without waiting for the exact value,
because the band is known and every entry recorded inside the band is provably within
the band.
6.3
A stable band
The band idea can be written as a bound.
Corollary 6.3. Let κ = ∥(I −Λ)−1∥∞and suppose the system is updated with estimates
ˆc such that ∥c −ˆc∥∞≤e. Then
∥x∗−ˆx∗∥∞≤κ e,
where ˆx∗= (I −Λ)−1ˆc is the fixed point under the estimated contribution.
Proof. x∗−ˆx∗= (I −Λ)−1(c−ˆc), so the sup norm of the difference is at most the operator
norm of (I −Λ)−1 times the sup norm of c −ˆc. The constant κ is not 1/(1 −ρ) for every
matrix: for the two-cycle family Λ = ρ
 
0
1
1
0
!
one computes (I −Λ)−1 =
1
1−ρ2
 
1
ρ
ρ
1
!
,
whose row sum is (1 + ρ)/(1 −ρ2) = 1/(1 −ρ), whereas a matrix with a zero spectral
radius and a nonzero off-diagonal entry can have a larger κ. The band is therefore quoted
with κ read from the interface, not with ρ alone.
The band is not a technical side remark but the operating form of the model. In
practice the contribution c is given by measurements rather than exactly, so the model
must quantify how an error in c is magnified into an error in x. For the two-cycle family
ρ = 1/2 gives a band of 2e and ρ = 0.9 a band of 10e: the same measurement error
is amplified five times more at ρ = 0.9 than at ρ = 0.5. The interpretation is that the
closer the network is to the critical point, the more sensitive the asset value is to the
measurement error, and a court that treats its own contribution roughly must know the
factor by which its roughness is amplified.
The corollary also fixes what a band means in a ledger: a record carries not only
a value but a width, the width being κe, and every entry written inside the band is
unconditionally valid for the recorded width. Without the width a ledger records a point
and hides its uncertainty; with the width it records a band and the uncertainty is readable.
The width costs one scalar per record, and the price of omitting it is that an entry taken
at the edge of the band looks as exact as one at its centre.
20


<!-- page 21 -->

6.4
The program of a version
The version that is not built is a program, and it must be labelled as such.
Program 6.4.
settle_v1 (not implemented). Input: the interface matrix Λ, the
contribution vector c, a tolerance ϵ and a step cap K. Output: an approximation of x∗,
together with the band κe. Method: Neumann iteration. Acceptance: ρ(Λ) < 1 and
∥xk −xk−1∥≤ϵ. If ρ(Λ) ≥1 the program refuses and reports the degenerate case rather
than returning a number.
The reason for writing a refused program is that the degenerate cases are exactly the
ones a careless implementation returns a number for. A pure iteration with no spectral
test returns something at ρ = 2: it diverges, and a running implementation that stops
at the step cap returns the last iterate, which is a number. The program above forbids
that, because divergence is a bookkeeping fact to be reported, not a numeric overflow to
be smoothed over.
6.5
Tightness and the engineering limit
The bound of Lemma 6.2 is not loose, and the reading shows where it is attained.
Measurement 6.5. For the two-cycle family at ρ = 1/2 the constant κ equals 1/(1−ρ) =
2 and the bound is attained to three decimals, the iterate being xk −x∗= Λk(x0 −x∗)
with Λ whose two entries are 1/2; at ρ = 0.9 the constant is 10, and after 80 steps
the error is 2.2 × 10−3, not the 10−9 that a naive reading of ρk alone would suggest,
because 0.980 = 2.2×10−4 is multiplied by the constant ten. The number of steps needed
for a fixed accuracy therefore grows like ln(1/ϵ)/ ln(1/ρ), and the additive constant is
ln κ/ ln(1/ρ). [Measured]
The engineering reading is sharper: if ten rounds are mandated and the error must
be below 10−3, the permissible spectral radius satisfies ρ10/(1 −ρ) ≤10−3, whose root
is ρ ≤0.4703. At ρ = 0.5 the same condition fails at ten rounds and passes at eleven,
since 0.510/0.5 = 0.001953 is just above 10−3 while 0.511/0.5 = 0.000977 is below. The
reading fixes the design target: causal closure is a condition on the spectral radius, and
its operating value is not one but roughly 0.47, because a constant sits in front of the
power.
At ρ = 1 there is neither convergence nor divergence but indeterminacy, and the
practical consequence is a rule: the spectral radius must be tested before any iteration,
and a value near one must be treated as no value at all. A number produced by an
iteration stopped at the cap, with ρ = 0.99, is a number whose error is ten-fold the naive
power, and recording it is worse than recording nothing.
Case
Spectral data
Solution
Steps / error
Bookkeeping
ρ = 1/2
rows 1/2
x∗= (2, 2)
21 / 23 steps; 1/512 at
k = 10
value unique and
nonnegative
ρ = 1
rows sum to 1, c = 0
any (t, t)
does not settle
no unique value
ρ = 2
Λ diagonal, (2, 0)
x1 = −1; none
diverges
no meaningful value
Table 6.1: The three cases of the asset equation: a unique value, no unique value, no value
Table note. The middle case has a one-dimensional solution space, so any nonnegative
t is an equilibrium; the right column states what the ledger may record, not what the
numbers are.
21


<!-- page 22 -->

6.6
Anchoring
The model is often charged with circularity: the value of A depends on B’s and B’s on A’s,
and the account is anchored nowhere. The reading says otherwise, and the phenomenon
deserves a name.
A full row-stochastic matrix has spectral radius one, because the all-ones vector is an
eigenvector with eigenvalue one. A chain of mutual recognition with every row summing
to one therefore sits exactly on the critical point, and the asset value has no unique
solution. The anchor is what breaks the cycle: if one court is anchored, its value given
exogenously, and the other courts placed on that anchor, then the 2 × 2 subsystem that
remains has spectral radius 0.6667 and its value is uniquely determined.
The anchor in bookkeeping is the own verdicts of a court, since these do not depend
on any other court. They are the contribution c; a court that recognises nobody has an
asset value of its own verdicts alone, and the model is anchored there. The circularity of
the model is therefore not a vicious circle: it is a promise of the form x depends on x,
whose value is unique precisely because every court has its own verdicts as the anchor.
Self-reference of this kind has been shown to be productive rather than vicious in the
foundations of mathematics, where a sentence may speak about itself and still have a
determinate truth value [8]; the difference is that here the anchor is an external value,
not a diagonal construction. The consequence is practical: a court that has never issued
a verdict of its own is not anchored, and its asset value inherits the indeterminacy of
the unanchored system. That is why a receiving court cannot enter a court’s records as
verified if the source court’s own verdicts are not on file: the asset is not anchored, and
an unanchored asset has no unique value.
7
The Minimal Evidence Set and the Residue
7.1
The theorem: how many samples to test the bound
Theorem 7.1. Let each collision on an artefact diverge with probability p > 0, indepen-
dently, and let x artefacts be collided. If x ≥ln(1/δ)/ ln

1/(1 −p)

, then the probability
that no divergence is discovered, and a record is entered, is at most δ.
Proof. The probability that x collisions all agree is (1 −p)x, so the requirement that it
not exceed δ is (1 −p)x ≤δ. Taking logarithms, x ln

1/(1 −p)

≥ln(1/δ), and since
ln

1/(1 −p)

> 0 for p > 0, the bound x ≥ln(1/δ)/ ln

1/(1 −p)

follows. The count is
an integer, so the bound is rounded up.
The reading: with δ = 0.05 and p = 0.1 the bound is 28.43, so 29 artefacts; at p = 0.05
it is 58.40, so 59; at p = 0.01 it is 298.07, so 299; at p = 0.001 it is 2994.23, so 2995.
Every quantity is rounded up, because x is a count.
The form of the theorem deserves attention: it is a lower bound on x that guarantees
an upper bound on the residual, so it converts a quantity that cannot be measured, the
probability of a future divergence, into a count that can be paid. It is a bound and not
an estimate: the number of artefacts that suffice depends on p, and p is not known in
practice. The theorem’s value lies in indicating the order of magnitude, not in giving a
count to use; when p is not known, one must iterate upward from a conservative p, and
the ingredient used for the upward iteration is the observed divergence rate.
22


<!-- page 23 -->

7.2
Where the bound comes from
The derivation has one step that is often skipped and that this section must supply: why
the average over the sample is monotone, and why the average improves strictly with
each observation.
Let the sample be x artefacts, Y of them divergent, the rest agreeing. The probability
that at least one is divergent is 1 −
N−x
z−x

/
N
z

in the finite population of size N, and
for x fixed this is increasing in x. The average Y/x is decreasing in x once Y is realised,
because a new observation either keeps Y or raises it by one, so the ratio falls; and it falls
strictly unless the new observation diverges. Hence the bound on the left is tight at the
last observation, and the tangent at the last observation is the count actually needed.
The conclusion drawn from the monotone average is that a single sample gives a bound
on the residual, and every added sample gives the same form of bound with a larger x and
a better value. This is not vacuous: the improvement is real, the divergence discovered
is multiplied out, and the number of artefacts visited is finite. But the improvement is
only in the bound, not in the phenomenon: the true p is what it is, and no number of
samples makes it zero. The last step of the derivation must therefore be read carefully: it
does not state that the residual can be made zero; it states that each additional sample
lowers the bound by a constant factor. The residual is still above zero, and that is what
the next proposition states.
Proposition 7.2. There is no certificate that guarantees absolute correctness of recogni-
tion for every artefact, in the sense that the residual is zero for every recognition.
Proof. Take W = {w}, one artefact, and two checkers fA(w) = 1, fB(w) = 0. They
differ, so any recognition of B by A on W is a false acceptance whatever the certificate
says; and if the record is not entered, no recognition has taken place. In either case the
certificate does not guarantee that the record entered is correct. Therefore no certificate
guarantees absolute correctness.
The proposition must be read in two parts. First, the example is a single artefact, so it
shows only that exactness is unattainable in general; it does not show that a specific class
of artefacts cannot be exactly correct, and if the class is decidable, exact correctness on
it is attainable. Second, the conclusion is about the guarantee, not about the individual
record: a record may happen to be correct, what is impossible is a guarantee for all
records. The two parts together give the operational form: correctness is not promised,
and the residual is selectable.
7.3
Not contrary, but not zero
The residue has a second face.
Suppose a sample of x artefacts is collided and no
divergence occurs, while the real divergence rate is p > 0. Is it contradictory to write the
record as verified? The following proposition says no.
Proposition 7.3. The absence of a divergence on a sample of size x is not contradictory
with the record being wrong, as long as either x is finite, or the accounting unit over which
the sample is averaged has a non-zero finite expectation.
Proof. The two premises are alternatives and must be filled in separately.
23


<!-- page 24 -->

(i) If x is finite, (1−p)x > 0 for p < 1, so the event has positive probability. A positive
probability of agreement with a wrong record is not a contradiction; contradiction would
require the probability to be zero.
(ii) If x is infinite but the accounting unit has a non-zero finite expectation, the
average over the sample differs from the mean of the unit: the sample is a finite average
of a unit with positive variance, so the sampling error is s/√x, which is positive for finite
x and tends to zero only as x grows. The gap between the average and the unit mean
is therefore positive and finite, so the average cannot be substituted for the unit value
without a residual. Everything written in the units of the average is therefore not exactly
the unit value, and the residual is not zero.
Theorem 7.1 and Proposition 7.3 are not the same statement: the theorem gives the
number of samples sufficient for a confidence, and the proposition explains why a sample
of any size leaves a gap. The two together show that an entry is not verified but verified
at a residual, and the residual is the object the ledger must carry. The debt this creates
is recorded in the fifth chapter of L, where it is called the debt of understanding; here it
suffices to fix its bookkeeping form: a record carries a residual, and the residual is the
probability that a divergence on the unsurveyed part exists.
7.4
The optimal stopping count of the check
The difference between a bound and a cost is that a bound gives a count of samples
and a cost gives a count of money: the same sample count is cheap on one artefact and
expensive on another. This section gives the stopping count.
Proposition 7.4. Let a single collision cost ct, let the artefact population be L, and let
the cost of each uncovered record be one reference unit. Then the expected total cost of
stopping after x checks is
C(x) = ctx + L(1 −p)x,
whose minimiser over the continuous relaxation is
x∗=
ln

L ln(1/(1 −p))/ct

ln

1/(1 −p)

.
Proof. Differentiate C with respect to the continuous variable x: C′(x) = ct−L ln

1/(1−
p)

(1 −p)x.
Setting C′(x) = 0 gives (1 −p)x = ct/

L ln(1/(1 −p))

, that is x =
ln

L ln(1/(1 −p))/ct

/ ln

1/(1 −p)

.
The second derivative is L ln2
1/(1 −p)

(1 −
p)x > 0, so the stationary point is a minimum, and it is unique because C′ is monotone
increasing.
In numbers, with p = 0.01, ct = 100 and L = 106, the optimum is x∗= 458.71, so
459 artefacts, and the total cost is 55,820.97. At x = 299 the total cost is 79,436.26, so
the optimum saves 23,615.28, that is 29.73%, and covers 53.5% more artefacts than the
naive count 299.
The reading needs its own accounting, because the two counts in play are different
objects and must not be confused: 299 is the count that gives confidence for one artefact
set under δ = 0.01, and 459 is the count that minimises cost over 106 artefacts with a
check price of 100. The former is a bound on x for a given δ; the latter is an optimum
24


<!-- page 25 -->

under a cost. The cost model, moreover, is written in reference units: L(1 −p)x is the
number of uncovered records, each costing the same, so the coefficient of the second term
is the unit; if the cost of a missed divergence is not the same for all records, the optimum
must be recomputed with the distribution. The proposition is exact under the constant-
unit assumption, and its value in practice is to show that the optimum exists and roughly
where it lies.
7.5
The criterion form of the optimum
The optimum above is written in logs, which is convenient for reading and inconvenient
for a handbook. The criterion form is a minimal count.
Measurement 7.5.
x∗= min{x :
L p (1 −p)x ≤ct} = 459. The rule is: take the
first x at which the expected number of uncovered records, multiplied by the divergence
rate, falls below the single check price. At p = 0.01, L = 106 and ct = 100, x = 459 is
the first such count, and the criterion and the log form agree at 459. The equivalence
of the two forms is exact in the continuous relaxation and can differ by one unit in the
integer count: the criterion gives the smallest x and the log form a point, so the count
used should be the criterion’s. [Measured]
The reading shows why the criterion form is the more usable: it is a monotone
condition on an integer, so a ledger can compute it with no calculus, and it makes the
three quantities that matter, p, L and ct, explicit. If any of the three changes, the count
changes, so the count belongs in the rule book’s parameters and not in a footnote.
7.6
What has not been examined
One last reading states what is not examined, because a number that does not say what
it does not cover is a number that will be quoted out of range.
Measurement 7.6.
The population L = 106 is not enumerated. Only the sample
counts of 459 and 299 are computed, and the uncovered remainder is 106 −459 = 999,541
artefacts. If the whole population were covered, the check cost would be 106 times the
unit price, which is 100 times the optimum; and if coverage were taken to 700 points
the cost would be 70,870. Neither 459 nor 299 is a count of surveyed artefacts; both are
counts placed in a formula whose uncovered remainder is not examined. [Measured]
7.7
How the residue is entered in the ledger
The residue of this chapter has one more consequence, and it is bookkeeping rather than
mathematical.
A record entered as verified carries a residual, which is the probability that a diver-
gence exists on the unsurveyed part. The residual is not a defect of the record but its
price, and the price is paid in exactly the way any other price is paid: by being recorded.
The form is a field of the record, the residual, a number between zero and one, and the
rule is that a record without a residual is not a verified record but an incomplete one.
The field matters when two records conflict. Two records on the same artefact with
different values are not both wrong: at most one is wrong, and the residual says how
likely each is to be the wrong one. A receiving court that has to choose between them
chooses the one with the lower residual, and the comparison is mechanical. Without the
25


<!-- page 26 -->

field, the choice has no basis and degenerates into a preference for the source with more
standing.
The residual also fixes the relation between recognition and the debt of understanding.
Recognition at a residual is not full trust but comity; full trust is the limit in which the
residual is zero, and by Proposition 7.2 that limit is attained for no class of artefacts in
general. So a ledger that records residuals is a ledger that records comity, and a ledger
that records only verified records is a ledger that has hidden its residuals. The distinction
is not terminology: the former can be audited, the latter looks exact.
8
The Boundary of This Paper
8.1
Boundaries in three layers
The boundary of this paper is in three layers: the subject matter, the quantifiers, and
the reach of the theorem.
Subject matter. This paper discusses the recognition relation among adjudicating
courts and nothing else; the attribution of adjudication power itself is in Chapter 1 of
F, and the fields of clearing are in Chapter 6 of H, and this paper states no conclusion
about either. The reason for the boundary is not modesty but the shape of the objects:
attribution is an act and recognition is a relation; a relation can be counted and an act
can only be described. Mixing them produces the slogan recognition is power, which is
true in a loose sense and unusable in bookkeeping.
Quantifiers. Every theorem here is universally quantified over court triples and scopes;
no theorem is quantified over actual institutions. This means the theorems apply to the
model and not automatically to an institution: an institution is an instance of the model
only when its scope and layer can be written down, and a court whose scope cannot be
written down falls outside the theorems, not because the theorem is wrong but because
the premise fails.
Reach. Theorems 4.2 and 6.1 fix the counts and the fixed point, and the counting
assumes uniform and independent values on each position; if the errors are correlated,
the qualitative conclusion of Lemma 4.1 survives and the counts do not. So every count
in this paper should be read in the form exactly, under the uniform independent reading,
and never as an empirical prediction.
8.2
The theorem of the boundary
The three layers can be written as one theorem if the form of the limitation is given.
Theorem 8.1. No theorem of this paper implies that a contract designed according to
the interface format of Chapter 9 will be recognised correctly in every actual court.
Proof. Recognition correctness needs the three certificates of Theorem 3.1. Clause (i)
needs the checkers to agree on the scope, and by Proposition 2.4 that is undecidable in
general, so no theorem can establish it from the interface format alone; the format shows
the interface, not the equivalence of the two checkers.
Clause (ii) needs the source’s
ledger to be correct, which is not decidable from the record format either. Clause (iii)
needs the jurisdiction of the receiving court, which is not an interface field but an act of
attribution, and acts are outside this paper. Therefore no theorem of this paper implies
universal correct recognition.
26


<!-- page 27 -->

The theorem is not a disclaimer but a placement: it states that the interface format is a
necessary and not a sufficient condition, so that no reader mistakes a well-formed contract
for a guaranteed recognition. In practice it means that a court that adopts the format has
reduced its recognition risk to the three named channels, and has not eliminated it. The
distinction is the whole point of the paper, since a format that claimed to eliminate risk
would be a false certificate, and a false certificate is exactly what the three certificates
exist to exclude.
8.3
What this version has moved forward
Program 8.1. Program: a cross-court audit protocol (not implemented). The
objects are fixed by this paper: the scope, the three certificates, the count of divergences,
the residual and the fixed point. The protocol itself is not built, and no message format
between two concrete courts is specified here. What this paper settles is what the protocol
must carry, namely a scope, three certificate flags, a residual and a layer; what it leaves
open is how the message is encoded, who initiates, and how a dispute over a residual is
resolved.
Program 8.2. Program: a recognition registry (not implemented). The registry
would hold, for each pair of courts, the scope they have collided, the count and the
observed divergence rate, the residual and the layer source version, so that the asset
equation’s coefficients can be read from the registry rather than from an unwritten
agreement.
The registry is not built; its fields are determined by Theorems 3.1 and
4.2, and its running cost is determined by Proposition 7.4.
Both programs are written as programs and not as results. The boundary of the
version is sharp: the theorems are at hand, and the running implementations are not.
Anyone who reads this paper as a report of an implemented system has read it wrongly.
9
Interfaces with the Other Papers
9.1
With F and G: recognition above power, and what a token
cannot carry
This paper sits above Chapter 1 of F. F defines the adjudication power as the right to give
a verdict; this paper takes the verdict as given and asks when a receiving court may enter
it. The order matters: attribution is an act, recognition is a relation, and the relation
presupposes that the verdict exists.
The dependency can be stated exactly. Theorem 3.1 clause (iii) needs the jurisdiction
of the receiving court, and the jurisdiction is a consequence of attribution; so the necessity
of the third certificate is a theorem of F carried into this paper. Conversely, F’s Chapter 4
inherits a constraint from this paper: an adjudicator who delegates the verdict to another
court is performing a recognition, and the three certificates apply to that delegation. The
two papers therefore constrain each other in one place each: this paper borrows the notion
of entitlement, and F borrows the constraint on delegation.
Chapter 4 of G studies the token of recognition and establishes that the accounting
among courts has conservation laws. This paper states the negative side of that relation:
27


<!-- page 28 -->

a token can carry a value, a scope and a layer, and it cannot carry the equivalence of two
checkers.
The reason is Proposition 2.4: the equivalence is undecidable in general, so no finite
token can certify it. A token that claims to certify equivalence is a false certificate, and
by Proposition 3.2 a recognition resting on it is a recognition without collision. So the
correct reading of G’s conservation laws is that they hold among tokens that carry what
a token can carry, and this paper supplies the list of what falls outside: equivalence,
entitlement and the residual.
The interface with G is thus one-way for the most part: G’s conservation laws con-
strain the accounting of tokens, and this paper’s three certificates constrain what a token
must carry to be entered. The crossing point is the collision count, which appears in G
as a token and in this paper as the count of Theorem 4.2.
9.2
With H, E, B and L: the format and the debt
Chapter 6 of H fixes the fields of clearing, and this paper’s Chapter 5 requires only
that a record carry its layer and the layer’s source version; the two are consistent if the
settlement fields include the layer, which they do. Chapter 6 of E and Chapter 8 of E
treat the interface of an application layer, and this paper’s Chapter 9 does not design
that interface, it only fixes what a recognition entry must contain to be auditable by it.
Chapter 4 of B’s residual operator supplies the form of the residual used here, and this
paper’s Proposition 7.3 supplies the reason why the residual cannot be zero. Chapter 5 of
L treats the debt of understanding, and this paper’s Chapter 7 supplies the quantitative
form of that debt, namely the count and the cost. The debt is thus given a number in
this paper and a bookkeeping home in L.
The interfaces are listed by chapter, not by theme, because the connection is a matter
of fields and not of resemblance. A reader who wants the institutional narrative should
read H; a reader who wants the residual operator should read B; a reader who wants
the debt should read L. This paper is the part that counts. The wider point is that an
interface of this kind is not a technical convenience but a constitution in miniature: what
a format forbids is as binding as what a rule forbids, and the order among institutions is
carried by the formats they can read [18, 17, 16].
10
Conclusion
10.1
What has been built
The paper has built six families of results and one framework.
The framework is the rewriting of recognition as a relation on triples (A, B, scope),
with the scope as an explicit parameter. The results are: the exact equivalence of the
three certificates (Theorem 3.1) and their mutual irreducibility (Proposition 3.2); the
chain lemma (Lemma 4.1) and the exact count of false acceptance at the endpoints (The-
orem 4.2); the transitivity criterion (Corollary 4.3) and the whole-chain form 1−q−V ; the
division of conflict into same-layer and cross-layer (Theorems 5.1 and 5.2) and the profile
count (Proposition 5.3); the existence and uniqueness of the fixed point (Theorem 6.1)
with the geometric error and the stable band (Lemma 6.2, Corollary 6.3); the sample
bound and the optimal stopping count (Theorem 7.1, Propositions 7.2, 7.3 and 7.4); and
the theorem of the boundary (Theorem 8.1).
28


<!-- page 29 -->

The most compact statement of what has been built is one sentence: recognition has
been turned from a posture between institutions into a relation with a countable residual,
so that every property that can be counted is counted and every property that cannot be
counted is named as a boundary.
10.2
What has not been built
Four things have not been built, and the reader should not mistake them for omissions.
No protocol message between two concrete courts has been specified.
Chapter 8
fixes what the message must carry and does not fix its encoding; the encoding is an
implementation question whose choice does not change any theorem of this paper.
No registry has been built. The fields are fixed, the running cost is fixed, and the
registry itself is a program, not a result.
No empirical parameter has been established. The divergence rate p appears in three
theorems and is never measured here; what the theorems say is conditional on p, and
what a user of the theorems must do is measure p themselves, in the form of the observed
divergence rate of a scope.
No economic pricing of recognition has been built. The cost coefficients c1, c2, c3 and
ct are parameters and no market price of recognition is established; that belongs to the
clearing layer, whose fields are in Chapter 6 of H.
The four omissions are the four boundaries of the version, and the theorem of the
boundary states the sharpest of them: correctness is not guaranteed by the format.
The version’s claim is accordingly a claim about structure, not about outcomes: the
structure is complete, and the outcomes are left to the courts, their checkers, and their
measurements.
The phrase inter-verdict relation, which gives the paper its title, means exactly this:
the space between two verdicts is not empty but is filled by four parameters, namely the
scope, the count of collisions, the layer and the residual. A sentence of the ordinary form,
court A recognises court B, names none of the four, and is for that reason not a statement
that a ledger can record. Naming the four turns it into one, and the turn is not a stylistic
preference: a recognition without a scope cannot be audited, a recognition without a
count cannot be falsified, a recognition without a layer cannot be settled double, and a
recognition without a residual cannot be priced.
A reader who wants to test one thing should test Corollary 4.3 against their own
scopes, because the count behind it is the cheapest falsifiable claim in the paper: with
q = 3 and one free position the proportion is two thirds, and the whole count can be
reproduced on twenty-seven triples by hand. If a chain in use turns out to be transitive
on scopes that are not covered by the intersection, the corollary is wrong and the rest
of Chapter 4 falls with it. That is the intended way to read this paper: not as a set of
conclusions to be believed, but as a set of claims small enough to be checked.
29


<!-- page 30 -->

Record of Falsification
Record 1.
Transitivity of recognition. If the claim that recognition is transitive
on any chain of collisions were false, then a chain of two collisions with at least one
free position would already produce a divergence at the endpoints. By Theorem 4.2 the
proportion of such triples is 1−q−v, at q = 3 and v = 1 equal to 0.666667; the enumeration
of 6561 triples gives 4374 divergent, the same value. The claim is therefore refuted in the
form in which it is usually stated, and survives only in the form of Corollary 4.3, which
requires C ⊆A ∩B.
Record 2. Sufficiency of two certificates. If two of the three certificates of Theo-
rem 3.1 sufficed, there would be a pair of conditions whose conjunction excludes every
false acceptance. Proposition 3.2 constructs three failure families, one for each condition
denied alone, and each produces a false acceptance or an incomplete recognition; two
conditions cannot exclude the family belonging to the third. The claim that two suffice is
therefore refuted by three explicit counterexamples, not by an argument from difficulty.
Record 3. Uniqueness of the asset value. If the asset equation always had a unique
value, the two degenerate cases of Chapter 6 would not exist. The case ρ = 1 with c = 0
has the one-parameter family (t, t) as its solutions, and the case ρ = 2 with Λ = diag(2, 0)
has none with a nonnegative entry. Uniqueness is therefore a property of the spectral
radius and not of the equation, and the claim that the equation always settles is refuted.
Record 4. The residual can be made zero. If the residual could be made zero by
a finite number of collisions, then for some finite x the probability of an undiscovered
divergence would vanish. By Theorem 7.1 the count is x ≥ln(1/δ)/ ln(1/(1 −p)), which
is finite for every δ > 0 and p > 0, and by Proposition 7.2 no certificate excludes the
single-artefact counterexample. The residual is therefore always positive, and the claim
that enough collisions make recognition exact is refuted.
30


<!-- page 31 -->

Ledger and Consistency Check
The ledger collects every result of this paper in one of three states: proved, measured,
or program. A row is proved when the statement is accompanied by a complete proof;
it is measured when the statement is a reading recomputable from a closed form or an
enumeration; it is a program when the object is specified and not built. Thirty-three
rows are listed, of which nineteen are proved, eight measured and six programs. No row
is listed in a state stronger than its evidence.
#
Item
State
Ground or reading
1
Prop. 2.4 equivalence undecidable
proved
Rice via the zero-program case
2
Thm. 3.1 three certificates
proved
sufficiency and three denials
3
Prop. 3.2 irreducibility
proved
three explicit families
4
Lemma 4.1 chain lens
proved
equality on A ∩B
5
Thm. 4.2 exact count
proved
1 −q−v, coordinates free
6
Cor. 4.3 transitivity criterion
proved
C ⊆A ∩B iff safe
7
Thm. 5.1 same-layer conflict
proved
function plus collision
8
Thm. 5.2 cross-layer coexistence
proved
predicate range
9
Prop. 5.3 profile count
proved
(q + 1)L and qL
10
Thm. 6.1 fixed point
proved
Neumann series
11
Lemma 6.2 geometric error
proved
σk/(1 −σ)
12
Cor. 6.3 stable band
proved
κe with κ read
13
Thm. 7.1 sample bound
proved
(1 −p)x ≤δ
14
Prop. 7.2 no absolute certificate
proved
one-artefact counterexample
15
Prop. 7.3 not contrary
proved
finite x; unit variance
16
Prop. 7.4 optimal stopping
proved
C′ = 0, second order
17
Thm. 8.1 boundary
proved
three clauses of 3.1
18
§6.1 the ρ = 2 case
proved
x1 = −1 by substitution
19
§6.6 anchoring contraction
proved
2 × 2 subsystem, 0.6667
20
Meas. 3.3 cost and order
measured
30; 19.62 vs 29.13
21
Meas. 4.4 triple enumeration
measured
4374/6561; 157464/177147
22
Meas. 4.5 two free positions
measured
0.998628; 0.999983
23
Meas. 5.4 profile counts
measured
64/27; 256/81; 1024/243
24
Meas. 5.5 conflict rate
measured
0.75; 0.9375; 0.888889
25
Meas. 6.5 tightness and limit
measured
κ = 2; ρ ≤0.4703
26
Meas. 7.5 criterion form
measured
min x = 459
27
Meas. 7.6 what is not examined
measured
999,541 uncovered; 70,870
28
Prog. 6.4 settle_v1
program
refuses if ρ ≥1
29
Prog. 8.1 audit protocol
program
fields fixed, encoding open
30
Prog. 8.2 recognition registry
program
fields from 3.1 and 4.2
31
Glossary freeze (Appendix A)
program
version-locked terms
32
Recomputation script (Appendix B)
program
closed forms re-run by hand
33
Measurement index (Appendix I)
program
eight readings, one rule
Table 8.1: The ledger: nineteen proved rows, eight measured, six programs
Table note. The states are exclusive; a row whose proof is incomplete would be listed as a program, and there is no such
row in this version.
Check
Criterion
Result
theorem numbers
17 numbered results, each referenced in the
text
no dangling label
table numbers
3.1, 4.1, 5.1, 6.1, 8.1, 8.2, A.1–G.1
consecutive within sections
figure numbers
3.1 and 4.1, both referenced
two figures, no orphan
citation keys
21 items in the list, every key defined
no undefined cite
constants
every reading from a closed form or
enumeration
deviation 0 to three decimals
build
eight local readings, page total, bytes
all zero, 38 pages
Table 8.2: Consistency check of the version
Table note. The build row states the local compilation: no overfull box, no underfull box beyond tolerance, no undefined
reference, no missing citation, and no repeated label.
31


<!-- page 32 -->

The six rows are not a formality, and it is worth stating what a failing row would mean.
A dangling label would mean that a theorem is stated and never used, which in this
paper is a sign that a chapter was written to satisfy a plan rather than a proof; a broken
table sequence would mean that a reader following a reference in the text lands on the
wrong grid; a missing citation key would mean that a claim attributed to the literature is
attributed to nothing; a constant that does not follow from its closed form would mean
that a reading was copied rather than computed.
The check is run in the order of the rows, and the order is deliberate: labels first, because a
broken label makes every later check unreliable, then numbers, then keys, then constants,
then the build. A row is either passed or failed, and a failed row is not repaired by hand
in the text but by regenerating the file from its sources, since a hand repair is exactly the
step that leaves two versions of the same statement in one document.
The build row is the strictest of the six, and it is local: the eight readings are taken from
the compile log of this machine, not from a service, so a reader who recompiles the sources
should obtain the same count of zero. If a recompilation produces a single overfull box
that this run did not, the difference is in the toolchain and not in the text, and the first
thing to compare is the font set, because a substituted font changes every width in the
document at once.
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
[1] H. G. Rice, Classes of recursively enumerable sets and their decision problems,
Transactions of the American Mathematical Society 74 (1953), 358–366.
[2] A. M. Turing, On computable numbers, with an application to the
Entscheidungsproblem, Proceedings of the London Mathematical Society 42 (1936),
230–265.
[3] R. S. Varga, Matrix Iterative Analysis, 2nd ed., Springer, Berlin, 2000.
[4] P. Aczel, Non-Well-Founded Sets, CSLI Lecture Notes 14, Stanford, 1988.
[5] J. J. M. M. Rutten, Universal coalgebra: a theory of systems, Theoretical Computer
Science 249 (2000), 3–80.
[6] A. Blumer, A. Ehrenfeucht, D. Haussler and M. K. Warmuth, Learnability and the
Vapnik–Chervonenkis dimension, Journal of the ACM 36 (1989), 929–965.
[7] W. Hoeffding, Probability inequalities for sums of bounded random variables, Journal of
the American Statistical Association 58 (1963), 13–30.
[8] K. Gödel, Über formal unentscheidbare Sätze der Principia Mathematica und verwandter
Systeme I, Monatshefte für Mathematik und Physik 38 (1931), 173–198.
[9] R. A. DeMillo, R. J. Lipton and A. J. Perlis, Social processes and proofs of theorems and
programs, Communications of the ACM 22 (1979), 271–280.
[10] I. Lakatos, Proofs and Refutations: The Logic of Mathematical Discovery, Cambridge
University Press, Cambridge, 1976.
[11] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Annals of Mathematics
141 (1995), 443–551.
[12] L. de Moura and N. Bjørner, Z3: an efficient SMT solver, in Tools and Algorithms for the
Construction and Analysis of Systems, Springer, 2008, 337–340.
[13] H. L. A. Hart, The Concept of Law, 2nd ed., Clarendon Press, Oxford, 1994.
[14] R. Dworkin, Law’s Empire, Harvard University Press, Cambridge MA, 1986.
[15] J. Raz, The Authority of Law: Essays on Law and Morality, Clarendon Press, Oxford,
1979.
[16] A.-M. Slaughter, A New World Order, Princeton University Press, Princeton, 2004.
[17] A. T. Guzman, How International Law Works: A Rational Choice Theory, Oxford
University Press, Oxford, 2008.
[18] L. Lessig, Code and Other Laws of Cyberspace, Basic Books, New York, 1999.
[19] T. Hales et al., A formal proof of the Kepler conjecture, Forum of Mathematics, Pi 5
(2017), e2.
33


<!-- page 34 -->

[20] A. Tarski, The semantic conception of truth and the foundations of semantics,
Philosophy and Phenomenological Research 4 (1944), 341–376.
[21] Zhou, Changzheng, & Zhou Ziqing (2026). AI Verdicts A; The Boundary of the Verdict.
Zenodo. https://doi.org/10.5281/zenodo.24991236
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict
and the Reach of Truth—the Residual Operator, Temporal Leakage and the Invariant
Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine
Proof—Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of
Understanding.” Zenodo. https://doi.org/10.5281/zenodo.24994039.
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of
Evolution—Selection Circuits, Multi-Level Granularity, and the Clearing House of a
Silicon Ecology.” Zenodo. https://doi.org/10.5281/zenodo.24994618.
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the Network in
the Post-AI Era—A Conceptual Framework Centred on Verifiable Performance.” Zenodo.
https://doi.org/10.5281/zenodo.24995394.
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Problem after
Artificial Intelligence—Verdict Coalitions, Layered Capture, and Defences inside the
Protocol.” Zenodo. https://doi.org/10.5281/zenodo.24996699.
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts G; The Arms Race of
Verification—Coevolutionary Dynamics of Solvers and Checkers.” Zenodo.
https://doi.org/10.5281/zenodo.24998520.
[28] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the
Protocol Layer after Artificial Intelligence—Verdicts, Review, and Machine Settlement.”
Zenodo. https://doi.org/10.5281/zenodo.25009591.
[29] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts I; The Application-Layer
Entrance after Artificial Intelligence—Agentic Consumption, Agentic Search, AI-Native
Games and the Personal Avatar.” Zenodo.
https://doi.org/10.5281/zenodo.25010524.
[30] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts J; The Third Ledger—The
Accounts of Authorisation and Justification.” Zenodo.
https://doi.org/10.5281/zenodo.25027343.
34


<!-- page 35 -->

Appendix A. Glossary
The glossary fixes six terms. Each entry states the term, the definition used in this paper,
and the place where the term departs from ordinary usage, because a term that departs
silently is a term that will be misread.
Term
Definition
Departure from ordinary usage
court
triple (checker, frozen rule book, monotone
ledger)
not a seat but a bookkeeping unit
checker
partial map W →{0, 1, ⊥} at a pinned version
silence is a value, not an error
scope
set S of artefacts selected from the source
ledger
the source must have a record at every
point
recognition
relation R(A, B, S), not an act
a decision without a scope is not a
value
false acceptance
entered verified while the receiver’s own
checker differs
suspension counts as divergence
residual
probability of an undiscovered divergence on
the unsurveyed part
a field of the record, not a defect
Table A.1: The six terms and their departures
Table note. The departure column is the part that must be read: a term defined in this paper and used in ordinary usage
will be understood in both ways at once if the departure is left implicit.
The glossary is frozen by version, and a term may not be redefined inside a paper of the
series without a version number. The reason is visible from the departure column: five
of the six terms mean something in ordinary usage and something narrower here, and an
unversioned redefinition lets a reader take the narrower meaning as the ordinary one.
Appendix B. Numerical Conventions and Criterion
Cards
Every number in this paper is computed by one of two rules, and the rule is named
wherever a number occurs. The first rule is a closed form: the value is given by an
expression in the parameters, and the reading is obtained by substitution. The second
rule is an enumeration: the value is obtained by counting all objects in a finite domain,
and the count is compared with the closed form when there is one. The two must agree
to three decimals; a disagreement of one in the last digit is attributed to rounding, and
a larger disagreement is an error.
The parameters used throughout are: the value domain q = 3; the artefact domains n = 3
and n = 5 for enumeration; the costs c1 = 1, c2 = 3, c3 = 1; the chain lengths 3, 5, 7, 11;
the divergence rates p ∈{0.1, 0.05, 0.01, 0.001}; the population L = 106; the check price
ct = 100. The parameters are not fitted to any data set, and no number in this paper is
an empirical estimate.
35


<!-- page 36 -->

The criterion cards are three. Card one, the cost card: C = ℓc1+Tc2+c3, sorted expected
cost E[C] = c3 +(1−p3)(ℓc1 +(1−p1)Tc2). Card two, the chain card: Pm = 1−q−V with
V = P
i vi, and the two readings V ≥log3(1/(1 −ϵ)) and V ≥log3(1/ϵ). Card three, the
evidence card: x ≥ln(1/δ)/ ln(1/(1 −p)) and x∗= min{x : Lp(1 −p)x ≤ct}. Each card
states the parameters it needs, so a reader can recompute a reading without the paper.
The conventions about rounding are two: counts are rounded up, because a count is an
integer and a fractional count is either insufficient or more than needed; probabilities are
quoted to six decimals when they come from closed forms and to six when they come from
enumerations, so that a disagreement is visible at the last digit. Ratios of percentages are
quoted to one decimal, and no percentage is quoted without the total it is a percentage
of.
The three cards can be checked against the readings of the text. For the cost card the
unsorted total is c3 + ℓc1 + Tc2 = 1 + 5 + 24 = 30; in the forward order the three terms
contribute 1, 0.7 × 5 = 3.5 and 0.7 × 0.9 × 24 = 15.12, so E[C] = 1 + 3.5 + 15.12 = 19.62
and the saving is 30 −19.62 = 10.38, which is 34.6% of 30. In the reverse order the same
three terms contribute 24, 0.9 × 5 = 4.5 and 0.9 × 0.7 × 1 = 0.63, giving 29.13 and a
saving of 2.9%. The difference between the two orders is 9.51 units on a total of 30, and
that difference is the whole reason the order is written into the rule book rather than left
to the operator.
For the chain card the enumeration is given in full at n = 3 and q = 3: there are 38 = 6561
triples (fA, fB, fC), of which 4374 satisfy both collisions and diverge on at least one free
position, and 4374/6561 = 0.666667; with v = 2 the count is 5832 and the proportion
0.888889. The closed form 1 −q−v returns the same two values to the last digit, so the
check of this appendix is passed at the two points where both routes are tractable.
For the evidence card the readings of Chapter 7 are reproduced from the two formulas
without a fit: the sample bound is ln(1/δ)/ ln(1/(1 −p)) and the optimal count is the
least x with Lp(1 −p)x ≤ct. The paper quotes 459 for the first reading at the stated
parameters and x∗for the second; the two are not interchangeable, because the first
counts samples and the second prices them.
36


<!-- page 37 -->

Appendix C. Field Table
The record format has seven fields, and each field has a type and a rule of entry. The
table below gives them.
Field
Type
Rule of entry
The clause
artefact
identifier
must denote an element of W
def. of false acceptance
value
{0, 1, ⊥}
may not be changed after entry
monotonicity
issuing court
court identifier
must be anchored on its own verdicts
§6.6
rule version
version string
frozen; a change is a new version
3.1 (ii)
layer
layer identifier
from the frozen layer set only
5.2
layer source
version string
the version that defined the layer
5.2, §5.7
residual
[0, 1]
present even when zero
§7.7
Table C.1: The seven fields of a verified record
Table note. The last column names the place in the text that forces the field; a field without such a place would be
decoration and is not in the table.
Appendix D. Counterexamples
Seven counterexamples are collected here, one for each condition that a careless reading
would think sufficient.
C1.
Agreement on the sample, divergence outside. W = {a, b}, fA = (0, 0),
fB = (0, 1), S = {a}. The collision passes and the recognition is entered; at b the two
differ and a later collision finds divergence. This shows that agreement on a scope is not
agreement on the domain.
C2.
Two collisions and a free position. A = {a, b}, B = {b, c}, C = {a, b, c},
fA = fB on A and fB = fC on B. By Lemma 4.1 the endpoints agree on b and may differ
on a and c; with q = 3 and v = 2 the proportion of divergence is 0.888889.
C3. Same layer, two verified records. w decided pass by A and fail by C on the
same layer, both entered as verified. By Theorem 5.1 at least one is a false entry; the
example shows that same-layer conflict is not a disagreement of opinion but a defect.
C4. Temporary layer. A conflict is pushed into a new layer created for that artefact.
The number of same-layer conflicts falls by one, the number of layers rises by one, and the
semantic range of the old layers is unchanged. By §5.7 the move is profitable whenever
the cost of an extension is below the cost of a conflict.
C5. Divergence at ρ = 2. Λ = diag(2, 0), c = (1, 1), x1 = −1. The iteration diverges
and a capped implementation returns a number; the example shows why a program must
refuse.
37


<!-- page 38 -->

C6. Unanchored chain. Three courts in a recognition cycle, no own verdicts, every
row summing to one. The asset value is any (t, t, t); the example shows why a source
court’s own verdicts must be on file.
C7. Residual taken as zero. A single artefact, fA(w) = 1, fB(w) = 0, and a record
entered as verified with residual zero. By Proposition 7.2 the record is wrong and the
residual is a false statement; the example shows why the residual field may not default
to zero.
Appendix E. Supplementary Material
The supplementary material of this version is two items, both of them on the public
repositories named in the Remark.
Item
Contents
Where
ledger of C, G, J
theorem numbering, cost tables, figure
sources
agent-math-ledger
falsification records
four records per paper, with the reading
that refutes
falsification-ledger
Table E.1: The two supplementary items
Table note. The items are not data sets; they are the recomputable material behind the readings, and no empirical data
is deposited because none was used.
Appendix F. Division of Labour
The division of labour in this version is stated so that a reader can see what is a result
and what is assistance.
Work
Who
Character
model, proofs, numbers
the authors
the paper’s own content
translation into English
Deepseek
a rendering of the Chinese
draft
literature review
Deepseek, checked by the authors
assistance, not evidence
TikZ figures
the authors
drawn from the readings
Table F.1: Division of labour
Table note. The second and third rows are the assistance named in the Remark; the first and fourth are the paper’s own
content, and no theorem depends on the assistance.
38


<!-- page 39 -->

Appendix G. Open Questions
Three questions are left open, and each is stated with the form an answer would take.
Question
The form of an answer
transitivity with correlated errors
a bound replacing 1 −q−v under a correlation model
cost of recognition beyond two
courts
a matrix cost model with c1, c2 as entries
dilution without freezing
a layer set whose growth is bounded by an external rule
Table G.1: The three open questions
Table note. Each answer is a bound or a model, not a definition: a definition would settle the question by fiat, which is
what the paper avoids.
The first question is open for a reason of structure rather than of effort: the closed form
1−q−v assumes that the free positions are independent coordinates, and under correlated
errors the count of triples is no longer a product, so any bound must be stated on a joint
distribution that this paper does not fix. The restart condition is a correlation model
with a stated dependence parameter and a recomputed count on the same 6561 triples,
so that the two readings can be compared at the same granularity.
The second question is open because a cost model across more than two courts is a matrix
and not a number: the entries c1 and c2 would have to be indexed by the pair of courts
that exchange the record, and no reading of this paper fixes such a matrix. Until an
interface format carries the pair index, the question can be stated but not answered, and
a single average cost would hide exactly the asymmetry that recognition between unequal
courts produces.
The third question is open because dilution without freezing needs an external anchor:
a layer set that grows at will has no fixed point to compute, and a rule that bounds its
growth must come from outside the ledger. The position of this paper is that the layer
set is frozen; the open question asks what an unfrozen set would cost, and the shape of
an answer is a bound on the semantic drift, not a number.
Appendix H. Symbols
The symbols are collected in one paragraph rather than a table, because most of them
are used once and a table would give them a weight they do not have.
W is the artefact domain, Y = {0, 1, ⊥} the verdict domain, q = |Y | = 3. fA is the
checker of court A, J(A) its jurisdiction, L its ledger. S is the scope of a recognition, A,
B, C denote scopes or courts as the context states. v is the number of free positions, V
the total difference over a chain, Pm the whole-chain proportion of false acceptance. Λ is
the interface matrix, ρ its spectral radius, σ its sup-norm row sum, κ the operator norm
of (I −Λ)−1, c the contribution vector, x the asset vector, e the measurement error. p
is the divergence rate, δ the tolerated residual, x the sample count when it appears in
Chapter 7, ct the check price, L the population when it appears in Chapter 7. The two
39


<!-- page 40 -->

uses of x and L are distinguished by chapter, and no formula mixes them.
Appendix I. The Eight Measurement Index
Program I.1. Program: the measurement index (not implemented). A running
index would hold, for each of the eight readings, the parameters, the rule of recomputa-
tion, and the value, so that a reader could re-run the reading without the paper. The
index is not built; the eight readings and their parameters are in the ledger of Chapter 8
and in Appendix B.
The eight readings are Measurements 3.3, 4.4, 4.5, 5.4, 5.5, 6.5, 7.5 and 7.6. Each names
its parameters and its rule; none is an estimate, and none depends on data.
An entry of the index would carry four fields, and the four are fixed by the definition
of a reading rather than by convenience: the identifier of the reading, the parameters
on which it depends, the rule by which it is recomputed, and the value together with
the number of digits to which it is quoted. A field left out makes the entry unverifiable,
because a value without its parameters cannot be recomputed and a rule without its
identifier cannot be located in the text.
Appendix J. Revision Record
Revision 1. The three certificates were first stated as a sufficient condition. The reading
of Proposition 3.2 showed that sufficiency was the weaker claim, and the statement was
strengthened to the biconditional of Theorem 3.1; a sufficient condition invites replace-
ment by two conditions, and a biconditional does not.
Revision 2. The chain result was first given as a proportion of 1/3 for one free position,
computed by hand for a single configuration. The enumeration of 6561 triples gave 4374,
that is 0.666667, and the closed form 1 −q−v replaced the hand count. The reading did
not change; the number did, in the third decimal.
Revision 3. The fixed-point chapter first stated the convergence bound with ρ in place
of σ and with the constant 1/(1−ρ) asserted for every matrix; the band corollary exposed
the assertion as false for matrices with a zero spectral radius and a nonzero off-diagonal
entry, and the bound was restated with σ and with κ read from the interface, which is
the one place where a first version was wrong and not merely loose.
Revision 4. The evidence chapter first quoted the sample bound without naming the
residual reading, so that the two could be taken interchangeably; they differ by a factor
of about two at ϵ = 0.05, and the reading is now named wherever the count appears.
40

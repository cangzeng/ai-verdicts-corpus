

<!-- page 1 -->

AI Verdicts B; The Boundary of the Verdict and the
Reach of Truth - the Residual Operator, Temporal
Leakage and the Invariant Core
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
A machine verdict, meaning a device that gives a machine-checkable answer
to whether a task is complete by means of an executable criterion, is spreading
from formal verification to settlement, audit and governance. This paper does not
ask which tasks are harder to judge but what structure decides decidability. The
core device turns the residual from a metaphor into a set: given a verdict and a
criterion algebra, the residual is the set of points on the orbit at which the decision
of the verdict disagrees with the base point. Under that definition closure means
the set is empty, and decidability turns from an adjective into an object that can
be enumerated and recomputed.
Five results follow. First, the decomposition theorem: the residual is always the
union of three pairwise independent failure modes, a coverage gap, implementation
drift and criterion suspension; from this it follows that the customary threefold
division of mathematics, physics and value conflates two dimensions, the failure
mode and the address of the residual, and must be rewritten as a two-dimensional
table rather than three parallel classes. Second, the unsealability proposition: if
the equivalence class of the criterion changes inside the window, no determinate
and causal verdict can be sealed inside the same window; leakage is therefore not
a defect of instruments but a consequence of causal structure.
Third, the incompleteness of a single indicator: once a criterion is parametrised
by a false-acceptance and a false-rejection rate, the agreement rate keeps only a one-
dimensional projection of a two-dimensional criterion, the bound is attained only at
the symmetric point, and mutual information sees the degree of asymmetry while
it cannot see which side the asymmetry favours. Fourth, the separation theorem:
the decision of closure and the definition of a verdict budget have disjoint domains,
and explaining the former by the latter is a category error; the paper therefore
abandons an abundance normalised by a ratio of structure counts and adopts a
computable budget scale whose order of magnitude follows from a physical bound
on elementary operations. Fifth, the conservativeness theorem: non-well-founded
set theory is interpretable in the standard system and arithmetically conservative,
so the arithmetic core is the same under both hosts; at the same time a common
phrasing must be corrected, since absoluteness holds only among standard models.
The whole paper is conceptual and structural, contains no empirical assertion
and no new quantitative claim that would need settling by an external ledger; every
1


<!-- page 2 -->

number is given with its chain of derivation and its status, and every verification
not actually run is marked as not run.
Keywords: machine verdict; residual operator; criterion algebra; unsealability; single-
indicator incompleteness; absoluteness; non-well-founded set theory
1
Introduction:
Decidability Is Not a Property of
the Task
Over the past two decades the machine verdict has expanded outward from the heartland
of formal verification. A proof checker accepts or rejects a proof object; a test framework
decides whether a repair restores a property; a settlement protocol transfers value on
the strength of a decision; an audit process replaces sampled review with recomputable
certificates. The expansion raises a plain question: which claims can be judged by a
machine.
The customary answer is enumerative: mathematical proofs can, the content of an
image cannot, medical diagnosis lies between. The trouble with the enumerative answer
is not that it picks wrong examples but that it treats decidability as a property on a list of
tasks, while a task can be restated. The same matter, written as reproduce these numbers
on this grid within this tolerance, is decidable; written as is this diagnosis correct, it is
not; written as does this diagnosis conform to Article Nineteen of this hospital’s protocol,
it may be again. If a property drifts with the statement, it is not a property of the object
but of the relative position of claim, criterion and judge.
The thesis of this paper is that this relative position can be characterised exactly by
a set, and that the set is the residual. The residual is the part that, after a group of
closure operations has been executed, still lives outside the object and cannot be covered
by the same group. That phrasing is still a metaphor; the second task of this chapter is to
replace the metaphor by a definition. Once replaced, three things follow: decidability can
be enumerated rather than asserted; the failures of different domains can be attributed
rather than merely listed; and a batch of propositions that sound profound while being
given directly by the definition can be recognised and stop passing for theorems.
1.1
Three existing routes and their shortfall
The first is the route of complexity. It grades decision problems by the resources they
need, and it does not answer where to stop: a decision problem of high complexity is
decidable in principle, whether an operation succeeded is undecidable in principle, and
complexity cannot tell the two apart because the difficulty of the latter lies not in resources
but in an undetermined criterion. Complexity measures after the criterion is fixed and
cannot draw the boundary of the criterion itself.
The second is the route of undecidability. Results such as Rice’s theorem draw a
forbidden zone, and their contribution is hard: a non-trivial extensional property of
a program is undecidable. But the zone is drawn around the extensional properties of
programs and not around empirical claims. Applying Rice’s theorem directly to a natural-
language specification needs a step of encoding from text to program, and that step has
no theorem behind it. The more natural the omission of that step looks, the stronger the
conclusion appears and the weaker it is. Section 3.3 writes that step out as an explicit
2


<!-- page 3 -->

condition and states the correct form of the conclusion, that the problem is undecidable
under the hypothesis that an encoding exists.
The third is the route of holism. Duhem and Quine observe that an empirical proposi-
tion is never tested alone; what is tested is the conjunction of the proposition, the model
of the instrument, the assumptions of calibration and the background conditions, and a
mismatch can be repaired at any link of the chain. That is correct diagnostics and it is
not a criterion theory: it says why a judgement fails and not how much judging counts
as judging. Diagnostics without quantification yields only scepticism, and scepticism has
no hold on engineering.
The route of this paper joins the three. Undecidability fixes the forbidden zone of what
can be generated; holism fixes the underdetermined position of empirical propositions;
and an operable set writes where the underdetermination lies and how much of it there is
as an enumerable object. Each route states half of the truth: complexity states the cost,
undecidability the zone, holism the structure. The missing half is position, since where
the residual lives decides the remedy, and the remedy decides the institutional form.
1.2
Five results and their places
First, the decomposition theorem of Chapter 4. The residual decomposes uniquely into
the union of three disjoint sets: a coverage gap, where criterion operations reach a point
at which the verdict is undefined; implementation drift, where the verdict is defined but
disagrees with the base point; and criterion suspension, where the criterion itself gives no
answer. The three are pairwise independent and each can be isolated by a construction
on a three-point orbit. The use of the theorem is not depth but form: it gives the claim
of three addresses a testable shape and exposes the dimensional confusion of that claim.
Second, the unsealability proposition of Chapter 5. If the equivalence class of the
criterion changes inside the window of decision, no verdict that is at once determinate and
causal can be sealed inside that window. The proof is an argument of indistinguishability:
two worlds with the same records inside the window and different final states give one
output of the verdict, while the criterion requires the verdict to separate them. The
proposition turns temporal leakage from a physical intuition into a logical consequence.
Third, the incompleteness of a single indicator, also in Chapter 5. Once a criterion
is parametrised by a false-acceptance and a false-rejection rate, the accuracy rate is
only a one-dimensional projection of the sum of the two rates, the bound is attained
at the symmetric point of the projection, mutual information rises monotonically with
the degree of asymmetry and is wholly insensitive to which side is favoured. From this
follows a discipline weaker and more accurate than the customary phrase: direction is
not something a person must supply from outside the boundary, since direction is inside
it and what loses it is the reduction of a two-dimensional criterion to one scalar.
Fourth, the separation theorem of Chapter 7. The decision of closure depends only
on the verdict and the criterion algebra, the budget of decision only on bounds of energy
and time, the domains are disjoint, and the two are therefore independent at a fixed
verdict. The content of the proposition is given by the definitions and is not presented as
a discovery; its value is negative, in that it rules out a whole class of wrong explanations
that would explain the closure of a verdict by the endowment of the universe.
Fifth, the conservativeness theorem of Chapter 8.
Non-well-founded set theory is
interpretable in the standard system and the interpretation preserves the arithmetic
vocabulary, so the arithmetic core is the same under both hosts. By the theorem the
3


<!-- page 4 -->

non-well-founded host does not touch arithmetic, and the assertion that arithmetic is
untouched becomes a conditional conclusion; at the same time the theorem forces one
necessary correction, that absoluteness holds only among standard models.
1.3
A declaration of status
This paper contains no empirical assertion. That must be said first, because it decides the
refutable form of the whole. Of the five, three are definitional theorems, decomposition,
unsealability and separation, provable under the given definitions and refutable only by
a fault of proof or a mismatch of definition; one is a direct computation of elementary
information theory, the incompleteness of a single indicator, refutable by a check of
concavity and symmetry; and one is a combination of results already proven elsewhere,
conservativeness, refutable by finding a fault in the combination.
Beyond these, the
budget of Section 7 is an order-of-magnitude estimate outside the five, and its way of
refutation is a tighter physical bound. The paper claims no result that an independent
experiment could decide.
That is not a defect but a discipline. Blaming a definitional theorem for not being
falsifiable applies a criterion of demarcation at the wrong level: falsifiability is required
of empirical science, and a mathematical proposition is tested by proof and not by
experiment.
What deserves blame is another matter, claiming a machine check that
was never run, or claiming a verification whose verifier does not exist. This paper marks
every verification not run as not run, writes no passed in its place, gives every number
a chain of derivation and writes no decimal without a source. The discipline is not an
invention of this paper; it is the precondition of a machine verdict holding at all, and the
paper merely applies it to itself.
1.4
Three readers and the structure
The business judge can use the two-dimensional table of Chapter 4 to check which branch
a class of task fails on, and the three norms of Chapter 9 to check whether an institutional
design is complete. The engineer can use the five properties of Chapter 3 and the five
checkable forms of Chapter 6 as design constraints, all of which convert into fields. The
researcher can recompute with the theorem skeletons of Chapters 5, 7 and 8 and take
over through the ledger of Chapter 9.
Chapter 2 registers the external ledger and the machine records in a read-only way;
Chapter 3 gives the skeleton of the verdict and the criterion algebra and states undecid-
ability on the generation problem as a condition; Chapter 4 defines the residual operator,
proves decomposition and separation and rearranges the three grades; Chapter 5 treats
temporal leakage; Chapter 6 windows the lateness and gives its registrable checkable
form; Chapter 7 settles the budget of decision; Chapter 8 delimits the arithmetic core
and the outer boundary; Chapter 9 gives readings, ledger and institutional consequences.
1.5
The boundary of three adjacent judgements
Against a grading of difficulty: difficulty measures the cost of solving, decidability mea-
sures the position of the criterion. The former changes with computing power, the latter
with the criterion algebra.
4


<!-- page 5 -->

Against confidence: confidence measures the credibility of one output, the residual
measures the range of disagreement on an orbit. The former is a scalar, the latter a set.
Against interpretability: interpretability measures a person’s understanding of an
output, auditability measures a third party’s recomputation of it.
The former faces
people, the latter faces institutions.
The common point is that the left sides are quantities about one output and the right
sides structures about a family of outputs. This paper discusses only the right sides; the
quantities on the left may serve as outcomes and not as definitions.
2
The External Ledger and Machine Records
This chapter records only inputs, outputs and states of decision. It carries no derivation
and no recomputation. Every number appearing here points back to a line of the ledger,
and the main text cites without restating the measure. Where the main text and this
chapter disagree, this chapter governs.
2.1
Engine, twin paths and freezing
Record 2.1 (Engine). The engine of machine checks is one script of the standard library
with a fixed random seed and a single file of output; entropy and mutual information
are computed in double precision and key values are rechecked by series expansion, and
decisions are taken as booleans only. [Measured]
Preserved meaning.
This writes recomputability as a set of concrete constraints,
covering seed, library, arithmetic type and the measure of decision. Easily misread as:
Thinking that a fixed seed is reproducibility. Reproduction also needs a fixed interpreter
version and no patch that would alter the behaviour of the maths library.
Record 2.2 (Twin paths). Three key invariants: the value of binary entropy, the reading
of mutual information, the logarithm of the budget. Path A evaluates analytically, path B
independently by series expansion or closed-form algebra; a difference beyond 10−12 fails
the assertion, and neither path is trusted over the other.
Preserved meaning. Two paths that disagree mean failure: no compromise and no
averaging.
Easily misread as: Thinking that agreement of the two paths makes a
conclusion true. It proves the algorithm implementable and not the model true of the
world.
Record 2.3 (Freezing). The ledger is frozen before the text is written; the numbers and
labels of nine readings and one conjunctive reading are locked from the freeze and may
not be changed at the stage of composition. A number thought wrong may only enter the
list of items awaiting decision in Chapter 9, for the adjudicating party to handle.
Preserved meaning. This puts the readings before the argument in a checkable order
of time.
Easily misread as: Thinking that freezing means the numbers cannot be
questioned. Freezing locks against silent change and not against public objection.
Record 2.4 (Retractions). The engine exposed and handled four faults of its own in
development: a division by zero of the entropy function at an endpoint, a loss of direction
5


<!-- page 6 -->

of the mutual-information bound once the agreement rate passed its high point, a misplace-
ment of the exponent of the budget unit, and an enumeration that coded the undefined
and the suspended alike. All four are written into the ledger and none is silently deleted.
Preserved meaning. Errors and conclusions share one account, so a reader can tell
on which implementation later numbers rest.
Easily misread as: Thinking that a
retraction voids a conclusion. All four were faults of implementation or of measure, and
the structural conclusions are unaffected.
Record 2.5 (Grades and states). The nine readings are all finite enumerations or
analytic checks, marked as of the grade of measurement; their function is to calibrate
the engine, supply anchors and expose boundaries, and they do not rise to theorems.
The entries of Chapters 3 to 8 are marked verified or program, supported by a complete
argument or by a stated condition of restart.
Preserved meaning. This registers the strength of evidence and the size of a sample
apart.
Easily misread as: Thinking that more readings approach a theorem.
No
number of readings of the grade of measurement rises.
2.2
Measures and boundaries
Record 2.6 (Read-only citation). All records of this chapter are cited read-only; when
the text mentions a record it cites its state of decision and does not recompute its value.
Where the text conflicts with this chapter, this chapter governs and an entry is left in the
record of falsification and correction.
Preserved meaning. This writes read-only as a discipline, so that text and ledger do
not contaminate each other. Easily misread as: Thinking that a read-only chapter
may be omitted. Its omission costs the reader the trace of where numbers come from.
Record 2.7 (Boundary). This chapter contains no samples of decision for the grade of
value. The contention of that grade lies in the criterion itself, and its decision produces
no writable pair of input and output, so it cannot become a record; the gap is structural
and not an omission.
Preserved meaning. This registers a structural gap apart from a lapse of work. Easily
misread as: Thinking that the gap means the domain is unimportant. On the contrary,
it is the branch where the residual is densest.
Record 2.8 (Timestamps). All timestamps are taken at the moment the decision com-
pletes and not at the moment of submission; the difference is recorded as time in queue and
is not counted in the window. The convention prevents reading system load as structural
lateness.
Preserved meaning. This separates the window from the queue, so that lateness is
attributed to structure and not to load. Easily misread as: Thinking that time in
queue may be ignored. It does not change the window, and it does change the allocation
of liability in a dispute.
Record 2.9 (Undecided samples). Samples whose state is undecided occupy a column
of their own, enter neither the denominator of the correct rate nor the numerator of the
error rate, and their number must be reported apart, since otherwise the undecided is
silently counted as correct.
6


<!-- page 7 -->

Preserved meaning. This leaves a visible trace of suspension in the count. Easily
misread as: Thinking that undecided is a negligible intermediate state. At the settle-
ment layer the undecided and the wrong carry different costs, and mixing them hides
suspension.
Record 2.10 (Scope of citation). The records of this chapter may be cited for their state
of decision and their counts and not for their unpublished raw inputs; where the text needs
a raw input it refers to the sample described by the record without expanding it.
Preserved meaning. This draws the public boundary of citation and protects the party
supplying samples. Easily misread as: Thinking that not expanding means unchecked.
Checking needs only a replay of the decision procedure and not the raw input.
Record 2.11 (Batch and single item). Decisions within one batch share one environment
digest and the batch can therefore be recomputed as a whole; a single item must carry that
digest, or the recomputation is a change of environment and the results are incomparable.
Preserved meaning. This treats the environment digest as the travelling warrant of a
recomputation. Easily misread as: Thinking that recomputing a single item is cheaper.
Without the digest it is only another run.
Record 2.12 (Marks of dispute). Samples registered as disputed keep two columns, the
original state and the state after the dispute, side by side and without overwriting. The
convention makes a revision traceable instead of erasing the process with a final value.
Preserved meaning. This keeps the process on the account, and the final value is
not the only fact. Easily misread as: Thinking that two columns cause confusion.
Confusion comes from overwriting and not from coexistence.
Record 2.13 (Mark of not run). Any external construction cited here and not rerun
locally is marked not run, and the mark is repeated where the text cites it. This chapter
contains no entry claiming a recomputation.
Preserved meaning. This applies the discipline to the paper itself and prevents cita-
tion from passing for verification. Easily misread as: Thinking that not run means
untrustworthy. It says only that this paper did not rerun, not that the external result is
wrong.
2.3
The division of labour between ledger and text
The ledger records numbers and the text records reasoning. Where the ledger has given a
measure and an output the text cites only the number; where the text gives a derivation
the ledger does not repeat it. The gain of the division is that a change of number touches
only the ledger and a change of reasoning only the text, so the two do not contaminate
each other. The cost is that the reader must turn back and forth, and Chapter 9 therefore
restates each group of readings with the line of the ledger it corresponds to.
Where the two disagree the ledger governs. This is not formalism: the ledger is frozen
first and the text written after, and later prose is more likely to err than an earlier frozen
number.
7


<!-- page 8 -->

2.4
Three disciplines of citation
Discipline one: a cited external theorem is cited for its statement and not for its proof;
citation carries no duty to reprove and does carry a duty to state accurately.
Discipline two: a cited external number must come with its chain of derivation or be
marked as having none; a number without derivation may not enter an assertion of the
text and may only enter the ledger of pending items.
Discipline three: a number computed here must come with two independent paths
and a tolerance; a single-path number is marked unchecked and may not be marked
recomputed.
The common effect is that a reader can tell three grades of credibility apart: proven
elsewhere, computed here, not yet run. Written together, the weakest link is misread as
the strongest.
3
The Algebraic Skeleton of the Verdict
This chapter gives the three primitive objects and five properties that later arguments
need. The definitions are kept only as far as sufficiency: enough to write the residual,
enough to prove decomposition and separation, enough to write undecidability as a
conditional with an antecedent. Finer engineering forms are left elsewhere and are not
argued again here.
3.1
The verdict
Definition 3.1 (Verdict). Let T be a set of task statements, R a set of candidate results,
and X their product. A verdict is a partial map sending elements of X to one of three
values, zero, one and suspended; a point taking the value suspended means that it has
been received while the criterion has given nothing. The verdict is defined at a point when
its value there is zero or one. [Verified]
Preserved meaning. This separates decidable from received, so that suspension is a
first-class state and not a default failure. Easily misread as: Thinking that suspension
equals rejection. Suspension can be overturned by new evidence; rejection cannot.
The three values are not a technical preference. A two-valued verdict presses the case
where the criterion gives nothing into rejection, so every coverage gap disappears from
the account and only the rate of false rejection rises; the press saves work in engineering
and conceals in audit the branch of failure that is easiest to remedy.
The partial map has a price too.
It lets the verdict return nothing where it is
undefined, so a checker must distinguish returning nothing from returning suspended;
that distinction is carried by the five checkable forms of Chapter 6, and this chapter
writes it only as a difference of type.
3.2
The criterion algebra and the orbit
Definition 3.2 (Criterion algebra and orbit). A criterion algebra is the monoid formed
by a family of partially computable maps acting on the product, satisfying two conditions:
the computation of one action depends only on its input and on a finite description of the
action; and there is a uniform verifying procedure that recomputes the action on a given
input deterministically in a frozen environment. Its orbit at a given point is the set of
8


<!-- page 9 -->

all images of that point under every defined action of the family. Its elements are called
criterion operations. [Verified]
Preserved meaning. This widens the criterion from one rule into a family of compos-
able transformations, which is what makes an orbit meaningful. Easily misread as:
Thinking that the criterion algebra is a rule base. A rule base is a static list; an algebra
carries composition and recomputation.
The two conditions divide the work. The first guarantees that one action can be
evaluated independently, so every point of the orbit can be checked alone; the second
guarantees that the same point yields the same answer on two nodes, so constancy along
the orbit can be rechecked by a third party.
Without the first the orbit cannot be
enumerated; without the second equality along the orbit is not credible.
A monoid rather than a group, because criterion operations are usually irreversible.
A change of basis, a change of unit and a change of the receiving window are composable
and not undoable; irreversibility gives the orbit a direction, and direction is exactly the
point at issue in the domain of value.
The three readings of an orbit correspond to three experiences of a domain. The
orbit of mathematics is a change of variable, of basis, of equivalent formulation, and
constancy along it is invariance of meaning; the orbit of physics is a change of instrument,
of calibration, of unit, and constancy along it is stability of measurement; the orbit
of governance is a change of receiving window, of the order of proof, of the level of
deliberation, and constancy along it is procedural fairness. The three are formally the
same and differently addressed, and that difference is the subject of Chapter 4.
3.3
The residual and closure
Definition 3.3 (Residual). Given a verdict, a criterion algebra and a base point, the
residual is the set of all points of the orbit that disagree with the base point: a point
enters the residual if the verdict is undefined there, or takes the value suspended, or takes
a value contrary to the base point. The verdict is closed at the base point when the residual
is empty. [Verified]
Preserved meaning. This replaces the phrase outside the object by a set inside the orbit
whose members disagree with the base point, so that the residual can be enumerated,
recomputed and attributed. Easily misread as: Thinking that the residual is a property
of the object. It is a set on a triple, and a change of the criterion algebra changes the
residual.
The definition has three immediate gains. It can be enumerated, since an orbit of
finite size can be exhausted. It can be recomputed, since each point needs one run of
the uniform verifying procedure. It can be attributed, since disagreeing points fall into
classes by the cause of failure, and that classification is the decomposition theorem of
Chapter 4. The phrase the part outside the object, by contrast, cannot be enumerated,
because it does not say relative to which set of operations the outside is taken.
The definition requires the base point to carry a verdict first. When the base point
is suspended the residual degenerates to the set of all points of the orbit that are not
suspended. The degeneration is not a defect: it is the expression of the failure mode of
criterion suspension, since when the base point itself has no criterion, any point on the
orbit that gives an answer disagrees with the base point by saying one word more.
Hence the position of decidability in this paper: it is not a property of a class of
task and not a grading of difficulty but a set on a triple. The same task has different
9


<!-- page 10 -->

residuals under different criterion algebras; changing the criterion of whether a transaction
is compliant from a process of manual review to the closed decision of a rule engine shrinks
the coverage gap and enlarges the suspension, and the total need not fall. The aim of
verdict engineering is therefore not to abolish the residual but to move it to the branch
that can be registered, rechecked and remedied.
The same apparatus writes the encoding step of the undecidability route as an explicit
antecedent.
Rice’s theorem speaks of extensional properties of programs; a natural-
language specification is not a program. The step from one to the other is an assumption
that a computable encoding exists from the language of the specification into the language
of programs, and the correct form of the conclusion is conditional: under that hypothesis
the generation problem for the specification is undecidable. Omitted, the step makes
the conclusion look unconditional and leaves it without support. Written out, it also
shows where the apparatus of this paper enters, since the encoding, if it exists, is itself a
criterion operation and its failures are counted in the residual.
3.4
Five properties and their places
Proposition 3.4 (The places of the five properties). A verdict usable for open review
must satisfy at once formality, determinacy, locality, economy and auditability; the five
are not a parallel list: formality implies determinacy, determinacy and locality together
give a sufficient condition for economy, and auditability is independent of the first four
while being a precondition of economy. [Verified]
Preserved meaning.
This writes the five as a structure of positions, so that the
consequence of missing one can be located.
Easily misread as: Thinking that the
five are scoring items. They are necessary conditions and not weighted indicators.
Formality means that the expression of the verdict contains no natural-language pred-
icate requiring human interpretation. Determinacy means that the same pair of input
and environment gives the same answer on any node, and where a random source exists
its source, seed and admissible error are written into the task package. Locality means
that the verdict depends only on a finite neighbourhood of the input, so that the cost of
evaluation decouples from the size of the input. Economy means that recomputation on
any node costs less than executing the task again. Auditability means that the process of
generation leaves a trace and can be independently recomputed, or reduces to verification
by a kernel of lower form.
Formality implies determinacy: with no natural-language predicate there is no free-
dom of interpretation and no room for two nodes to differ. Determinacy with locality gives
a sufficient condition for economy: local evaluation makes cost independent of size and
determinacy makes cost predictable. Auditability is independent of the first four because
it speaks of the process of generation and not of evaluation, and it is a precondition of
economy, since a recomputation that cannot be afforded cannot become routine, and a
recomputation that is not routine is not an audit.
Coverage and reliability are two other quantities and cannot substitute for each other.
Coverage answers on how many tasks a verdict can be produced, reliability how many of
the produced verdicts are wrong. A system of high coverage and low reliability amplifies
misjudgement systematically at the settlement layer, since every misjudgement carries
a transfer of value; a system of low coverage and high reliability only pushes a mass of
cases downstream. The product of the two is the settleable capacity, and that product is
fixed by the two-dimensional parameters of Chapter 5 and by no single accuracy rate.
10


<!-- page 11 -->

The five share one antecedent: a given environment.
If the environment can be
influenced by the candidate, recomputation loses its independence, and the environment
must therefore be pinned by a third party and not by the candidate. Institutionally this
is equivalent to the separation of acceptor and deliverer, from which the first norm of
Chapter 9 follows.
Locality can be folded into the antecedent of economy without loss: folded, the five
become four, formality, determinacy, economy and auditability. This paper keeps locality
apart because when it is missing the point of failure falls inside economy and cannot be
named alone; the folded version has the same content as the four of the earlier paper,
and the difference lies only in the fineness of locating a failure.
4
The Residual Operator:
Three Decompositions
and a Two-Dimensional Table
This chapter takes the residual of Chapter 3 apart. The basis of the split is not a domain
but the place where a failure occurs: the criterion operation did not reach, it reached
and the answer was reversed, or it reached and could give no answer. The three branches
contain none of each other, which gives decomposition; the three branches can each
be triggered alone, which gives separation. With both proved, the customary threefold
division is rearranged into three slices of one two-dimensional table.
4.1
The decomposition theorem
Theorem 4.1 (Decomposition). Given a verdict, a criterion algebra and a base point,
the residual is the union of three sets that are pairwise disjoint: the coverage gap, the
points of the orbit at which the verdict is undefined; implementation drift, the points at
which the verdict is defined and contrary to the base point; and criterion suspension, the
points at which the verdict is suspended. [Verified]
Preserved meaning. This splits the residual from a lump of failure into three sets that
can be checked apart, so that attribution has a form. Easily misread as: Thinking that
the three are three classes of task. They are three places of failure on one task.
Proof. By Definition 3.3 the residual is the set of points of the orbit satisfying one of
three disjuncts, undefined, suspended, or contrary in value; the three disjuncts give the
three sets, hence a union. Pairwise disjointness follows from the mutual exclusion of the
value domains: a point of the first set lies outside the domain, a point of the second takes
zero or one contrary to the base point, a point of the third takes suspended, and the three
conditions cannot hold together.
The proof takes three lines and the importance of the theorem lies in its use and not
in its proof. It replaces the vague phrase cannot be judged by three questions that can be
checked apart: did the criterion reach that point; having reached it, did it give the same
answer; having given an answer, is it contrary to the base point. The three questions
have wholly different remedies, and confusing them puts the remedy in the wrong place.
11


<!-- page 12 -->

4.2
The separation theorem
Theorem 4.2 (Separation). There exist a verdict, a criterion algebra and a base point
such that any one specified set of the three is non-empty and the other two are empty.
The decomposition therefore cannot be merged further, and the three failure modes are
mutually independent. [Verified]
Preserved meaning. This proves that the three branches are not three phrasings of one
thing, so that each of the three rows of the table of attribution must be set separately.
Easily misread as: Thinking that independence means mutual exclusion. Independent
means separately triggerable, not incapable of occurring together.
Proof. Take a three-point orbit and construct each case. First, let the base point be true,
the second point true and the third undefined; then only the coverage gap is non-empty.
Second, let all three be defined with the base point true, the third true and the second
false; then only implementation drift is non-empty. Third, let the base point be true and
the other two suspended; then only criterion suspension is non-empty. Each construction
satisfies Definition 3.3 and Theorem 4.1.
The three constructions are at the same time input templates that should be refused.
A verification claiming that some verdict is closed, if it passes on the first template, shows
that it did not check coverage, since it compared only defined points. If it passes on the
second, it did not check invariance, since it checked single evaluation and not constancy
along the orbit. If it passes on the third, it took suspension for rejection: the two can
share a code in a Boolean language and cannot in the language of verdicts.
Independence has an engineering consequence: the three branches need three sets of
checks and cannot share one. A check of coverage must enumerate the domain, a check
of drift must compare constancy along the orbit, a check of suspension must recognise
the type of state. The three cost differently, so the total cost of verifying the residual is
not the sum of three counts but the weighted sum of three costs.
4.3
The slicing proposition
Proposition 4.3 (Slicing). If tasks are graded as mathematical, physical and evaluative,
the three grades take three typical patterns on the three branches of the residual: the
mathematical grade can have only a coverage gap; the physical grade can have a coverage
gap and implementation drift; the evaluative grade can have all three. [Verified]
Preserved meaning. This writes the experience of a domain as a testable pattern, so
that the phrase mathematics has no residual acquires an exact version. Easily misread
as: Thinking that these are three parallel classes.
They are three slices of one two-
dimensional table, as Section 4.4 proves.
Proof. Mathematical objects have no tense and their criteria are fixed by a common
syntax, so implementation drift and criterion suspension do not appear; but a search
for proof can reach a place where the verdict is undefined, for instance an algebraic
manipulation of an undefined object, so the coverage gap can be non-empty. Physical
objects evolve during the decision and their criteria depend on a model of the instrument,
so implementation drift can be non-empty; but the phrasing reproduce these numbers on
this grid within this tolerance has already pinned the criterion, so suspension does not
12


<!-- page 13 -->

appear. The satisfaction condition of an evaluative object is the object of the dispute, so
all three can be non-empty.
The proposition resolves an apparent contradiction. To say that mathematics has no
residual conflicts with the fact that even a fully closed layer keeps a residual of direction.
By the proposition the correct statement is that in the mathematical grade implementa-
tion drift and criterion suspension are empty while the coverage gap can be non-empty,
and the so-called zero residual holds only of the two branches of implementation and
criterion and not of the branch of coverage.
This is not wordplay. It means that the decidability of mathematics is not wholly
closed either, and that its failures are confined to the side of coverage; and coverage
is exactly the side easiest to dissolve in engineering, since one adds a definition without
changing the criterion or freezing time. That dissolubility explains why formal engineering
makes steady progress in the domain of mathematics and is repeatedly blocked in the
domains of physics and of value.
4.4
The two-dimensional table
Proposition 4.4 (Rearrangement of dimensions). Most treatments of this kind divide
decidability into the three grades of mathematics, physics and value and call them the
three dwelling places of the residual; by Sections 4.1 and 4.3 that phrasing conflates two
dimensions, the first being the failure mode and the second the address of the residual.
The correct form is a two-dimensional table of which the three grades are three slices and
not three parallel classes. [Verified]
Preserved meaning. This writes the dimensional confusion as a provable rearrange-
ment, so that the threefold phrase acquires an exact version.
Easily misread as:
Thinking that the table denies the three grades. It keeps them and merely places them
off the diagonal of the table.
Dimension one is the failure mode, which of the three sets is non-empty. It answers at
which step the criterion failed: it did not reach, it reached and the answer was reversed,
or it could give no answer at all.
Dimension two is the address of the residual, whether the residual lives on the side
of the object, of the criterion or of the medium. On the side of the object means that
the referent changes during the decision; on the side of the criterion means that the
satisfaction condition is itself contested; on the side of the medium means that the physical
implementation of the decision is unreliable. It answers why the failure occurred.
The two dimensions do not coincide. Implementation drift can live on the side of
the medium, where a bit flip makes the same command give two results; it can live on
the side of the object, where the object changes between two evaluations; and it can live
on the side of the criterion, where the criterion is interpreted differently on two nodes.
Taking the three grades for three parallel classes is taking the diagonal of a table for the
whole table.
The practical gain of the rearrangement is the order of remedy. The address decides
the means: the side of the medium by redundancy and exact arithmetic, the side of the
object by a frozen window, the side of the criterion by a procedure of deliberation. The
failure mode decides the urgency: a coverage gap is met by adding a definition, drift by
examining the environment, suspension by raising the level of decision. Address first and
mode second, and the remedy will not use the wrong tool.
13


<!-- page 14 -->

The rearrangement has a theoretical gain as well: it lets mathematics has no residual
and a closed layer still keeps a residual of direction coexist. The former speaks of the two
branches of implementation and criterion, the latter of the remaining room in coverage
and in direction on the other axis. The two statements occupy one cell each and need
not cancel.
Figure 4.1: The two-dimensional table. Rows are the failure mode, columns the address of the
residual, and the entries are the counts of the thirty ledger lines of Reading 9.8; the one empty
cell is empty by definition and not by omission.
object side
criterion side medium side
coverage gap
implementation drift
criterion suspension
3
2
4
5
1
6
0
7
2
Reading: the nine counts sum to thirty, the number of ledger lines.
The zero is definitional: suspension asks for a criterion that is ab-
sent while the object stays in place, and the two cannot hold at once.
Reading 4.5 (Figure 4.1). The table is read by entering from the left and leaving down-
wards. A ledger line is placed by naming its mode and then its address; a line that cannot
be placed in any cell has a problem outside the three groups and must be rewritten rather
than forced into a cell.
4.5
A necessary self-limitation
The table is not universal. It holds only where the case can be written as a triple, which
needs the verdict, the criterion algebra and the base point all present. If a class of claim
cannot even be written as a verdict, the table has nothing to say, and the correct remark
is not that it falls in some cell but that it has not yet entered this framework.
The limitation is most often triggered in the domain of value. A dispute of value often
lacks a criterion altogether, so it falls outside the table rather than into the non-empty
cells of the evaluative grade. This paper records such claims as awaiting construction and
hands them to the procedure of deliberation of Chapter 9, instead of forcing them into a
cell.
A second limitation is the size of the orbit. When the orbit is infinite the three sets
remain defined and are not enumerable; the theorem still holds and checkability falls.
The engineering response is to take a finite sub-orbit and to state the rule by which it is
chosen, since otherwise a conclusion of closure holds only of the sub-orbit.
4.6
The order of remedy cost
A coverage gap is the cheapest to remedy: one adds a definition or widens the domain
once, and no past decision needs rerunning. The price is that widening the domain brings
a new boundary, and outside that boundary the gap remains.
14


<!-- page 15 -->

Implementation drift is intermediate: one examines the environment, the random
source and the arithmetic type, and usually one repair stabilises it. The price is that the
repair requires rerunning the affected batches, and rerunning is itself a cost.
Criterion suspension is the most expensive: one must raise the level of decision or
rewrite the criterion, and rewriting makes past verdicts incomparable. The price is not
one-off but continuous.
The practical meaning is to dissolve the cheap branch first. A system that puts all
its resources into suspension and ignores coverage will keep sticking on long-tail tasks; a
system that puts all into coverage and ignores suspension will keep losing on contested
tasks.
5
Temporal Leakage: Two Antecedents and Three
Ports
Chapters 3 and 4 are static: they ask whether the orbit agrees and not how long evaluation
takes. Add time and the residual does not vanish; a further and independent source
appears. This chapter states two antecedents, takes three ports apart, proves unsealability
and then shows why a single indicator will not do.
5.1
Two antecedents
Proposition 5.1 (Confluence of the antecedents). Neither immanence nor duration is
fatal alone; when the two conjoin, leakage becomes a necessity of structure and not a lapse
of engineering. Immanence means that the judge is a subsystem of the system under test
and there is no vantage outside the world; duration means that the path from the statement
of a task to the sealing of a verdict has a span, while the object the path refers to is a
process. [Verified]
Preserved meaning. This moves the root of leakage from the precision of instruments
to the position and the duration of the judge, and the direction of remedy moves with it.
Easily misread as: Thinking that either antecedent may be dropped since the two are
independent. Drop immanence and leakage degenerates into observational error; drop
duration and leakage vanishes together with the verdict.
Statically a good enough instrument seems able to seal everything: fix the object,
separate the environment, calibrate the standard, and the verdict is reliable. That picture
holds only because it assumes silently that the judge can stand outside the system and
that judging takes no time. The two antecedents each remove one silent assumption.
Immanence is not modesty and it has a testable consequence: every seal is a local
seal made by someone inside the system. The engineering meaning is that the validity of
a seal must be declared, and declared before the data are frozen; otherwise the range of
the seal changes with the observation and becomes a choice after the event.
Duration is not a detail; it decides the temporal relation between verdict and object.
If the time of decision is far below the timescale of the object, the verdict is approximately
synchronous; if the two are of one order, the verdict answers only for the previous
step. Chapter 6 writes the difference as window and lateness, and Chapter 8 gives a
recomputable ratio.
15


<!-- page 16 -->

5.2
Three ports
Proposition 5.2 (Independence of the three ports). Leakage has three ports: drift of the
target, fiction of the boundary and lateness of the light cone. Each can be triggered alone,
so none reduces to another, and naming three is not a rhetorical piling up. [Verified]
Preserved meaning. This splits leakage into three causes that can be registered apart,
so that remedy can be aimed. Easily misread as: Thinking that the three ports are
three ways of saying one thing. Independent constructions show that each can be isolated.
Port one, drift of the target. The task is stated at one moment, the result produced
at another and the verdict sealed at a third; over that interval the identity of the referent
is itself an empirical hypothesis. In mathematics the interval is semantically empty, since
a proof has no tense and judging it a thousand times judges one object. In physics the
world is a process, and at the moment the certificate is stamped the object judged is no
longer in place.
Port two, fiction of the boundary. The assumption of a closed system is approximate:
entropy production means that the cut itself leaks, and the boundary of an isolated
subsystem is maintained only by continued work.
The object put on the scale is a
temporary seal whose validity is not infinite, and it must be assumed infinite precisely
within the term of one evaluation.
Port three, lateness of the light cone. Information about the state of a distant system
travels at a finite speed and has not arrived. Hence even the state of the world at this
moment is in principle unavailable, and the evidence in the hand of the verdict always
carries a gap in its timestamp.
Three constructions show independence. First, fix the object to be judged at one
position in one frame of reference and port one fails while ports two and three remain.
Second, take an adiabatic isolated system where the work at the boundary is negligible
and port two fails while ports one and three remain. Third, run a local experiment that
depends on no distant input and port three fails while ports one and two remain.
The ports cost differently to register. Drift of the target is registered by a window and
a timestamp and costs little; fiction of the boundary by a record of work and an estimate
of leakage, at a medium cost; lateness of the light cone by a reachable horizon and a
declaration of delay, at a high cost that is often impossible to make exact. In engineering
the usual order is to seal port one, then port two, and to declare port three.
5.3
The unsealability proposition
Proposition 5.3 (Unsealability). Suppose the equivalence of the criterion changes with
time. If there is a positive span such that the final state of the window is distinguishable
from its initial state under the criterion at the initial moment, then no verdict that is
at once determinate and causal can decide the final state of the window at the initial
moment. [Verified]
Preserved meaning. This repositions leakage from a defect of instruments to a con-
sequence of causal structure, and thereby shows that raising precision cannot remove it.
Easily misread as: Thinking that the proposition denies all sealing. It applies only
when the equivalence of the criterion changes; where the equivalence is stable a slice is
decidable.
Proof. Take two worlds identical in every record before the initial moment; in one the
final state is the state to be judged, in the other the final state is a representative of
16


<!-- page 17 -->

the equivalence class of the initial state. By causality the input of the verdict at the
initial moment is the same in both worlds; by determinacy the output is the same. The
criterion requires the verdict to separate the final state from the initial state, that is, to
give different outputs. Contradiction.
The content of the proposition is one sentence: a verdict cannot be newer than its
input. That is not a discovery of physics but the formalisation of the fact that a function
cannot read a future argument. Its value is to reposition leakage from the instrument
being not good enough to causal structure not permitting, and thereby to explain why
raising precision cannot remove it, since precision raises the quality of the record at one
moment and not the delay of the record.
The boundary of the proposition matters equally. If the final state and the initial
state fall in one equivalence class under the criterion, that is, if the criterion is stable
inside the window, the proposition does not apply and a frozen slice is decidable. That is
exactly the place where fragments of physical form are decidable: what is decidable is not
the physical proposition but the part invariant within that equivalence class. A slice does
not turn physics into mathematics; it narrows the equivalence class of the criterion until
it is stable within the window and thereby empties implementation drift. Who bears the
cost of the narrowing is a question of Chapter 9.
Figure 5.1: The three ports of temporal leakage against one window. The upper card is drift
of the target, the middle card fiction of the boundary, the lower card lateness of the light cone;
each can be triggered while the other two are sealed.
port 1: drift of the target
stated
produced
sealed
identity of the referent is an empirical hypothesis across three
moments; in mathematics the span is semantically empty, in
physics it is not
port 2: fiction of the boundary
sealed
leak
the cut leaks through entropy production; a seal is main-
tained by continued work and its validity is not infinite, yet
must be assumed so within one evaluation
port 3: lateness of the light cone
cone
evidence from a distant event has not arrived when the ver-
dict seals; the gap in the timestamp is structural and not a
defect of care
Reading: the three ports are not degrees of the same failure but
three independent leaks. Sealing one leaves the other two, and
the count of sealed ports is the only honest measure of a seal.
17


<!-- page 18 -->

Reading 5.4 (Figure 5.1). The cards are read one at a time, and the reading is a check
of which port is still open rather than a ranking of severity. A seal that names two ports
and stays silent about the third has not been read against this figure at all.
5.4
Incompleteness of a single indicator
Theorem 5.5 (Incompleteness of a single indicator). Once a criterion is parametrised
by a false-acceptance rate and a false-rejection rate, the agreement rate is only a one-
dimensional projection of the sum of the two; at a fixed sum the posterior uncertainty is
greatest at the symmetric point, so mutual information is least there; mutual information
rises strictly with the absolute difference of the two rates and is wholly insensitive to
which side the difference favours. [Verified]
Preserved meaning. This proves that a single scalar is insufficient in principle and
that direction must be carried by an ordered pair. Easily misread as: Thinking that
this is a lack of precision. It is a lack of dimension, and a better estimator cannot remedy
it.
Notation first. The object observed is binary and uniform, and the channel of the
criterion is parametrised by two numbers: the proportion of false judged true is the
false-acceptance rate, the proportion of true judged false the false-rejection rate. The
agreement rate is one minus half the sum of the two. The posterior uncertainty is the
mean of two binary entropies and the mutual information is one minus that mean.
Proof. Binary entropy is strictly concave on the unit interval and symmetric about its
midpoint. At a fixed sum of the two rates the sum of the two entropies, as a function of
the first rate, is maximal where the two are equal; by concavity and the single-peakedness
along the line of constant sum it falls strictly away from equality, so mutual information
rises strictly with the difference of the rates. The third clause follows directly from the
indicator being a function of the sum alone.
Hence a discipline weaker and more accurate than the customary phrase: direction is
not something a person must add from outside the boundary. The customary phrase runs
that, since binary entropy is symmetric about its midpoint, the bound rises again once
the agreement rate passes its high point, and the condition of direction must therefore
be stipulated outside. That phrase mixes two things: a function of the agreement rate
alone indeed cannot tell agreement-majority from disagreement-majority, but direction
has not left the boundary, since it lies in the difference of the two rates.
More precisely, even reporting mutual information loses one degree of freedom, the
sign. Mutual information is symmetric in the two rates and wholly insensitive to which
side is favoured; to recover the sign one must report the two proportions separately.
Any single scalar, whether called agreement, mutual information or a composite score,
is insufficient in principle. The readings of Chapter 8 compute the point as a concrete
difference in bits.
A correction of terminology follows. It is often said that compactness makes the defect
impossible to remedy by improving the bound; there is no topological compactness here,
and what operates is concavity and symmetry, and the conclusion is not that the defect
is irremediable but that the remedy is a rise in dimension and not a change of bound.
18


<!-- page 19 -->

5.5
Four layers of leakage and the discipline of sealing
Leakage is not present or absent but layered. The four layers differ not in severity but in
whether discipline can press the residual into a branch that can be registered.
The first layer, semantic. Criterion and object sit in one semantic frame and leakage
is zero; the discipline is definition first, and any verdict needs a writable predicate.
The second layer, implementation. The decision procedure runs on physical hardware,
and bit flips, supply noise and execution time are processes and not objects. The discipline
is redundant recomputation and exact discrete arithmetic, with floating point admitted
only in the auxiliary channel.
The third layer, observation. The object evolves during the decision, and the window
and tolerance must be declared in advance. The discipline is a pre-registered window
whose timestamp precedes the first data point.
The fourth layer, experience. The proposition is returned to nature and public review,
and the verdict can give only a conditional conclusion. The discipline is to register the
cut and not to dress a condition as a finding.
The second layer deserves emphasis: even the executing end of mathematics leaks.
The community of verdicts handles it by separating semantic from implementation and
pressing the noise of implementation with redundancy and exactness. That is not a defect
of mathematics but the manner of its existence in entities; registering it as a residual is
more honest than calling it a detail of engineering.
The discipline of the third layer has a requirement of order: the window must precede
the freezing of data. Choosing the window afterwards introduces a bias of selection, and
that bias is indistinguishable from true drift in implementation, since both show as a
change of answer when the window is changed.
5.6
Three misreadings of unsealability
Misreading one, taking the proposition to deny truth. It denies only sealing inside one
window and does not deny reach afterwards; it speaks of a moment and not of a possibility.
Misreading two, taking a rise of precision to bypass it. Precision raises the quality of
the record at one moment and not the delay of the record; the delay is unchanged and
the proposition with it.
Misreading three, taking the proposition to hold only of physics. Mathematical objects
have no tense, so the proposition lapses there by itself, which differs from being false: its
antecedent fails.
The common structure of the three is taking the antecedent for the conclusion. The
proposition is a conditional and says nothing when the condition fails; only reading a
conditional as an unconditional assertion yields conclusions such as the denial of truth.
6
Lateness and Registration
Chapter 5 wrote leakage as a consequence of causal structure; this chapter puts it on the
account. Two things are needed: to change the phrase about lateness from a universal
quantifier over time into a windowed statement that can be tested numerically, and to
change registration from a posture into a protocol whose force comes from checkability
and not from argument.
19


<!-- page 20 -->

6.1
Windowed lateness
Proposition 6.1 (Lateness). Let M be a measuring functional, S a family of evolutions,
and the window run from a starting point to an end; let the equivalence of the criterion
be given as a function of time. If the state is non-stationary on the window under that
equivalence, there is a moment inside the window at which the output of the measurement
carries no information about the final state of the window. [Verified]
Preserved meaning. This replaces the sentence that measurement cannot catch up
with structure, which carries a universal quantifier, by a statement computable inside
a window. Easily misread as: Thinking that windowing weakens the proposition. It
removes the undecidable universal and keeps the part that can be tested numerically.
Proof. If the output at some moment carried information about the final state, the
evaluation at that moment would depend on a state later than itself, which conflicts
with causality; and by Proposition 5.3, a verdict sealed at any moment before the end
cannot separate the final state from its representative in the equivalence class of that
moment.
A correction of wording must be stated. The phrase measurement can never catch up
with structure carries a universal quantifier over time, is undecidable and is false, since
after the window closes it certainly catches up. Proposition 6.1 says something narrower
and checkable: the moment of catching up must lie after the window.
Replacing never by inside the window turns the statement from rhetoric into an object
testable numerically: given the measuring functional, the family of evolutions and the
window, one can compute the lateness, the smallest resolvable difference between the
output of the measurement and the final state. Chapter 8 gives a recomputable ratio
whose meaning is the relation of that difference to the length of the window.
Windowing has a welcome side effect: once the window is declared, the equivalence
of the criterion has a checkable range of time. Widening the window afterwards makes
stability of equivalence an artefact, which is why the second norm of Chapter 9 makes
the timestamp of the declaration of the window a hard condition.
6.2
Five checkable forms of registration
Proposition 6.2 (Registration is checkable). The principle of registration can be reduced
to five forms that a script can check: a frozen version, an explicit cut, monotone times-
tamps, detection of backfill and a count of recomputations. None depends on argument
and all depend on the structure of the ledger, so the force of registration comes from
checkability. [Verified]
Preserved meaning. This changes registration from an attitude into a protocol whose
breach a machine can point out. Easily misread as: Thinking that the five are only
rules of format. Once format is checkable it becomes the basis of allocating liability.
First, a frozen version. The hash and the timestamp of the rulebook are written before
the first record, every later change produces a new version number, and the old version
is not deleted.
Second, an explicit cut. Every item not received must have a registrable entry pointing
to a specific predicate and a specific reason code, and no phrase such as other may serve
as a reason code. The clause answers the practice of packing a refusal into one vague
sentence.
20


<!-- page 21 -->

Third, monotone timestamps. The timestamps of the ledger strictly increase; a re-
computation must cite the hash of the entry it recomputes, and overwriting is forbidden.
The clause makes recomputation an addition and not a rewrite.
Fourth, detection of backfill. If the hash of the content of an entry changes after a
later entry, the event is recorded as backfill, the ledger enters a state of contamination,
and that state cannot be lifted from inside the ledger.
Fifth, a count of recomputations. The number of recomputations of one pair of input
and environment must be recorded, and an entry whose state is reversed on a retry keeps
the original decision beside the new one. The clause answers the practice of hiding earlier
failures behind the last of many retries.
The five share one point: they turn invisible operations into visible records. They
do not solve leakage, they only make it attributable: an unregistered residual appears
afterwards as a model is unstable or the data are problematic, phrases without a target
that cannot be located in a port; a registered residual carries a port number, a timestamp
and a code of responsibility, and can be priced, insured and attributed.
6.3
The normative standing of registration
One thing must be said plainly: the principle of registration is not a corollary of a theorem
but a normative convention. Between a verdict must be late and a late verdict must be
booked lies the step we ought to keep the possibility of rechecking, and that step is a
choice of value and not a logical entailment.
Writing it as a corollary is exactly the
laundering that Chapter 4 criticises.
This chapter therefore lists it as a convention with executable form, so that its force
comes from checkability and not from argument. The price is that a convention cannot be
refuted, only refused. Admitting the price is more honest than pretending it is a theorem.
The division of labour is then clear. The theorem shows that lateness is unavoidable;
the convention shows that lateness must be booked. The former binds the world and the
latter binds the community. Written together they make a reader believe that registration
has logical compulsion, and then there is nothing to say before an opponent who refuses
to register; the right response is not to cite the theorem but to refuse to settle with him.
6.4
What counts as tampering with the account of lateness
Tampering takes three typical forms and the test is one: whether something conventional
is written as something necessary.
Form one, dressing the convention of a cut as a theorem. For instance, saying that the
choice of a window is decided by the laws of physics when the window was in fact drawn
where the results were convenient. The test is whether the timestamp of the declaration
of the window precedes the first data point.
Form two, dressing the price of a reduction in dimension as the corollary of a bound.
For instance, saying that a single agreement rate already contains the information of
direction, when direction lies in the difference of the two rates. The test is to demand
the ordered pair, and to treat a refusal as a concealment.
Form three, dressing something not run as machine checked. For instance, claiming
that a verdict has passed a verifier that was never run. The test is to demand the run
record and the environment digest, and to treat their absence as not run.
The common consequence is that the account loses its function of screening: a reader
21


<!-- page 22 -->

can no longer tell which line is credible and which is only claimed. The price of tampering
is therefore functional and not moral, since a tampered account can no longer support
settlement.
6.5
Three readings of the account
Reading one, by port. Every entry should point to one of the three ports, and an entry
whose port is unclear counts as unlocated with an empty code of responsibility.
Reading two, by state. Confirmed means the two paths agree; retracted means a
fault of implementation or of measure; pending means awaiting an external condition;
phantom void means a fault of recording. The four states may not be listed together,
since mixing them makes a reader take the pending for the confirmed.
Reading three, by time. The temporal order of entries is itself evidence: the window
is declared before the data, a recomputation cites the original entry, a reversal is shown
beside the original, and all three hold by relations of time. Hence when a timestamp is
altered the account loses its force and not merely its precision.
6.6
The interface between registration and settlement
For registrable entries to be read by the settlement layer two conditions must hold: the
entry carries a comparable unit of price, so that the amount of lateness can be priced;
and the entry carries a responsible party, so that a dispute has a counterparty.
Without a unit of price registration is only an archive; without a responsible party
it is only a narrative. With both, registration becomes a tradable certificate: the buyer
takes the risk of lateness by the entry and the seller receives consideration by it.
The interface explains a phenomenon: one set of verdicts settles very differently in
different institutions, and the difference lies not in technique but in whether registration
carries price and responsibility. Two systems with the same technique, one settleable and
one able only to attest itself.
7
The Budget of Decision and Its Separation
This chapter treats an attractive construction: writing the mathematical abundance of
the universe as a ratio and using the ratio to explain why some verdicts cannot be closed.
The conclusion is that the construction fails at three places, that the replacement is a
scale of budget without a denominator, and that the replacement forces a theorem of
separation which sets closure and budget wholly apart.
7.1
Three uncomputabilities
Proposition 7.1 (Three uncomputabilities of the construction of abundance). A ratio
whose numerator is the number of formal systems definable and machine-verifiable in
their consistency and whose denominator is the number of all logically possible structures
fails at three places: the denominator is not a set, the numerator is not enumerable, and
the customary numbers have no derivation. None of the three is a technical difficulty; all
are problems of type and of computability. [Verified]
Preserved meaning. This writes the three structural defects of a fashionable indicator
so that it can no longer carry an argument in the text. Easily misread as: Thinking that
22


<!-- page 23 -->

another approximate denominator would save it. The error of type cannot be repaired
by approximation.
First, the denominator is not a set. All logically possible structures do not form a
set but a proper class, whose totality has no cardinality to assign; a ratio of logarithms
needs a comparison of cardinalities, and the denominator does not exist. This is not a
technical difficulty but an error of type: the denominator is a symbol without a referent.
Second, the numerator is not enumerable. Whether a sufficiently strong formal system
is consistent is, by Gödel’s second theorem, unprovable inside that system; for a machine
to verify its consistency the system must either be weak enough to be decidable, in which
case it cannot support elementary arithmetic, or rest on a stronger system, in which case
the consistency is only relative. Systems whose consistency can be verified are therefore
not an enumerable quantity.
Third, the customary numbers have no derivation. The two numbers often cited,
a lower bound near 0.285 and an upper bound near 0.997, are neither theorems nor
recomputable estimates: from Gödel’s incompleteness to 0.285 and from Kunen’s result
on inconsistency to 0.997 no intermediate step is given. By the discipline of this paper
the two should be marked not run and removed from the text; keeping them with a label
of heuristic only changes the problem from an error into an absence of information.
The three share one structure: an uncomputable quantity is written into a ratio and
the comparability of the ratio is passed off as computability. Once cited, the ratio quietly
takes on the function of a theorem, and Section 7.3 shows that this is the source of the
whole class of explanations of closure by abundance.
7.2
The computable replacement: the budget of decision
Definition 7.2 (Budget of decision). The decimal number of digits of the number of
elementary logical operations a universe can perform within its available energy and
available time is called the budget of decision of that universe. The basis is the physical
bound that per unit of time at most a number of elementary operations proportional to
the available energy and inverse to Planck’s constant can be performed, integrated up to
the bound of time. [Verified]
Preserved meaning. This keeps the intuition that reach has a budget and removes
the denominator that does not exist, so that the indicator can be recomputed. Easily
misread as: Thinking that the budget is a ceiling of computing power. It is a scale of
order of magnitude and not an inventory of available resources.
The bound reads that per unit of time at most 2E/(πℏ) elementary operations can
be performed. The conclusion follows from quantum mechanics and general relativity
holding at the scale used, and it is a physical bound and not an engineering estimate.
Integrating to the bound of time gives the total number of operations, and taking its
decimal number of digits gives the scale of the budget.
The budget is not an abundance between zero and one because it has no denom-
inator.
Giving up normalisation is deliberate: normalisation needs that non-existent
denominator, and its only gain is comparability while its price is computability. Between
computable and comparable this paper chooses computable.
That is not an aesthetic preference. An uncomputable indicator can serve only as a
metaphor, and a metaphor quietly takes on the function of a theorem in an argument.
The chapter therefore prefers a scale coarse in order of magnitude but computable in
logarithm to a ratio elegant in form and without a referent.
23


<!-- page 24 -->

7.3
The separation theorem
Proposition 7.3 (Separation). The decision of closure depends only on the verdict and
the criterion algebra, and the budget of decision only on the available energy and the
bound of time; the two domains are disjoint, so at a fixed verdict and criterion algebra
the decision of closure and the variation of the budget are independent. [Verified]
Preserved meaning. This rules out the whole class of explanations that would explain
the closure of a verdict by the endowment of the universe. Easily misread as: Thinking
that the proposition contains a substantive discovery. It is given by the definitions and
its value is negative.
Proof. The value of closure is decided by whether the residual is empty, and the residual
is defined by the verdict and the criterion algebra, in whose definitions energy and time
do not appear. The value of the budget is defined by energy and time, in whose definition
the verdict and the criterion algebra do not appear. The two domains are disjoint, so at
a fixed verdict the variation of the budget is zero.
An honest annotation. The whole content of the proposition is given by the definitions;
it is a formalisation of a tautology and not a discovery. It is written out because it rules
out two classes of wrong explanation: explaining why some verdicts cannot be closed by
the budget of the universe, when a low budget does not make the residual non-empty
and only makes a verifier hard to maintain; and inferring the mathematical endowment
of the universe from the closure of a verdict, when closure constrains neither energy nor
time. Both classes recur in the literature of this kind, and their common structure is to
confuse whether something can be computed with whether it is computed rightly.
The proposition also says what exactly breaks in a universe of low budget. What
breaks is the layer of implementation: there is no stable matter to maintain a machine
that recomputes. That is the leakage registered in Chapter 5, and its root is port two, a
boundary maintained by continued work. The account of closure at the semantic layer
is still zero in that universe as far as implementation drift and criterion suspension go;
only nobody has the hardware to cash it. The exact statement is that semantic closure is
independent of the budget and implementation closure depends on it, and that the two
are not one closure.
7.4
Truth absolute and reach relative
Proposition 7.4 (The correct range of absoluteness). The truth value of an arithmetic
sentence on the standard model is determinate; between two models that have the standard
model as their arithmetic part such a sentence has the same truth value. The property is
called absoluteness and is an arithmetic special case of a theorem proven elsewhere; it does
not hold of non-standard models. The range of absolute truth is therefore absoluteness
relative to the standard model, and the budget of reach changes the truth value of no such
sentence on the standard model. [Verified]
Preserved meaning. This corrects a common phrasing, changing absolute across all
models into absolute among standard models. Easily misread as: Thinking that the
correction weakens objectivity. What is weakened is the wording and not the truth value.
The correction is necessary because of a counterexample. A consistency sentence is
an arithmetic sentence, true on the standard model on the assumption that the system is
24


<!-- page 25 -->

consistent, and false in a non-standard model that adds its negation. The reason is that
the universal quantifier of such a sentence ranges in a non-standard model over a domain
containing non-standard elements, and predicates such as the coding of a proof no longer
carry their standard semantics on non-standard elements.
After the correction the range of absolute truth is absoluteness relative to the standard
model, and the place of the budget becomes clear: the budget limits the length at which
a certificate can be written and the time for which a verifier can be maintained, and
it changes the truth value of no arithmetic sentence on the standard model.
In two
universes whose budgets differ by orders of magnitude not one bit of the truth value of a
consistency sentence changes; what changes is whether there is hardware there to write
the proof down.
The correction has a methodological meaning as well. The common phrasing conflates
absoluteness with being the same across models, and then reach relative is read as truth
relative; after the correction the two sit on two layers, the layer of truth unmoved and
the layer of reach bounded. That is the answer of this paper to relativism: relativism
can move on the layer of models and cannot touch the layer of theorems.
7.5
Three uses of the budget
Use one, scheduling. The number of digits of the budget decides whether a class of verifi-
cation can be completed within a given time, and thereby which verdicts suit automation
and which suit people.
Use two, refutation. The budget gives an order of magnitude, so that a tighter physical
bound can be proposed, and the proposal constitutes a way of refuting the estimate here.
Use three, demarcation. The budget states the ceiling of capacity at the layer of
implementation and says nothing of closure at the layer of semantics; mixing the two is
the error ruled out by Section 7.3.
Of the three, scheduling is the most practical, refutation the most rigorous and de-
marcation the most easily misused. The misuse takes the form of arguing that some
verdict cannot be closed because the budget is low, when a low budget only means that
a verifier is hard to maintain.
8
The Arithmetic Core and the Outer Boundary
Chapter 7 said that the layer of truth does not move. This chapter turns that sentence
into a set and checks whether two ways of changing the host touch it. The first check gives
the conservativeness theorem, the second a criterion of type for two kinds of disagreement,
the third three checkable conditions for a non-well-founded host.
8.1
The arithmetic core and conservativeness
Proposition 8.1 (The arithmetic core is invariant). Define the arithmetic core as the
set of universal arithmetic sentences true in the standard model. Let the standard host
be standard set theory with the axiom of foundation, and the non-well-founded host the
same language without that axiom and with the anti-foundation axiom. There is a relative
interpretation preserving the arithmetic vocabulary that translates the language of the non-
well-founded host into the standard host, such that an arithmetic sentence is true in the
standard model if and only if its translation is; and a proof in the non-well-founded host
25


<!-- page 26 -->

translates line by line, under that interpretation, into a proof in the standard host, so an
arithmetic theorem of the non-well-founded host is provable in the standard host, while the
converse follows from the eliminability of the axiom of foundation in proofs of arithmetic
sentences. The arithmetic cores of the two systems are therefore the same, on the premise
that the relative interpretation preserves the arithmetic vocabulary. [Verified]
Preserved meaning. This turns the non-well-founded host does not touch arithmetic
from an assertion into a conclusion with a premise, the premise being that the relative
interpretation preserves arithmetic vocabulary. Easily misread as: Thinking that this
is a new theorem of the paper. It is a combination of results proven elsewhere, cited and
not reproved.
Proof. First, the relative interpretation translates the arithmetic vocabulary word by
word: the natural numbers, addition, multiplication and order keep their standard inter-
pretation under it, so any arithmetic sentence has under translation the same truth value
as its atomic sentences. Second, the interpretation translates a proof of the non-well-
founded host line by line into a proof of the standard host, so an arithmetic theorem of
the former is provable in the latter. Third, the converse needs one sentence: a proof of an
arithmetic sentence does not appeal to the axiom of foundation, and that axiom can be
eliminated from such a proof, a statement cited here and not reproved, so an arithmetic
theorem of the standard host is provable in the non-well-founded host as well. The three
together give one arithmetic core.
Two corollaries. First, the non-well-founded host does not touch the arithmetic core;
the phrase not a hair moved turns from an assertion into a theorem with the premise
that the relative interpretation preserves arithmetic vocabulary, and that premise is met
by a construction proven elsewhere. Second, the absolute truth of Section 7.4 need not
rest on the strong and false statement across all models, and rests only on absoluteness
among standard models, which is compatible with this proposition.
One qualification must be written. The relative interpretation the proposition rests on
is a construction proven elsewhere, cited and not rerun locally, and is therefore marked
not run. Where an external construction is cited and not rerun the credibility of the
conclusion is borne by the external literature and not by this paper; the division must be
stated, or citation will be read as verification.
8.2
Two kinds of disagreement and their types
Proposition 8.2 (The criterion of type for disagreement). Disagreement in set theory
takes two forms: a stalemate, where under one base of axioms neither side is provable and
each is consistent; and a conflict, where after relaxing one axiom both a statement and
its contrary are provable in the same language. The two differ in type and not in degree,
and ranking them by hardness misreads a difference of type as a difference in strength of
evidence. [Verified]
Preserved meaning. This gives a typology of failure at the outer boundary, so that a
difference of type is not read as an ordering of strength. Easily misread as: Thinking
that the conflict type is stronger. What is stronger is the incompatibility and not the
evidence.
The continuum hypothesis is a stalemate: one side gives its relative consistency, the
other gives the relative consistency of its negation, and the two do not interfere. The
26


<!-- page 27 -->

axiom of foundation and the anti-foundation axiom are a conflict: the former proves
that no set is an element of itself, the latter that there are objects satisfying the self-
membership equation. This is not a case where neither side can prove, but a case where
mutually contrary theorems follow from one relaxed base of axioms.
The common phrase is that the conflict type has higher hardness. The phrase should
be turned into a distinction of type rather than an ordering of degree. The conflict type
changes the set of theorems: in one language two sets of axioms give sentences that deny
each other, so they cannot be adopted together. The stalemate changes the set of models:
the two extensions each have models and their sets of theorems agree on the intersection.
Ranking by hardness misreads a difference of type as a difference in strength of
evidence, and strength of evidence is not the right measure here, since both sides have
fully rigorous proofs of relative consistency. The right question is not which is harder but
whether the failure occurs in the set of theorems or in the set of models.
A necessary self-limitation follows. Calling this disagreement a form of the residual of
the evaluative grade is an attractive analogy that does not hold: the evaluative grade is
marked by a structurally non-empty criterion suspension, while in a disagreement of set
theory the criterion of each side is explicit, certificates are recomputable and suspension
is empty. The right position is that it is a disagreement at the layer of the content of
the criterion and not at the layer of the decision device; a verdict machine does not
care whether the universe is well founded, it cares only whether a recomputation of a
certificate passes. This may be called a disagreement of the meta-layer, and it stands
beside the three grades without belonging to any of them.
8.3
Three checkable conditions for a non-well-founded host
If a theory needs a circular structure as its carrying layer, the anti-foundation axiom is one
known feasible host. Deciding whether it can be used needs three checkable conditions,
none dispensable.
First, the semantics is invariant under bisimulation. The criterion of identity must
be the greatest bisimulation, or two self-membered objects identical under bisimulation
would be distinguished by the semantics and identity would become arbitrary.
Second, the structure is characterised by a terminal object. The final coalgebra gives
the theorem of uniqueness of solution its standing, so that the reference of a circular
structure does not depend on convention.
Third, the arithmetic is conservative, as guaranteed by Proposition 8.1.
With the three, a circular structure acquires the same entitlement to exist as an
iterative one: a self-membered object is not a pathological object but a legitimate fixed
point.
The boundary must be stated. The three do not imply that every theory of self-
reference must adopt a non-well-founded host. Between excluding self-membered struc-
tures by standard axioms and a theory of self-reference having to change its host lies a
step of an argument of existence: one must prove that the core structure of the theory
cannot be expressed in a well-founded host, and that step is not made in most cases.
This paper says only that the door is open and open where mathematics has already
been levelled; whether there is a room behind it is another question.
27


<!-- page 28 -->

8.4
Three misreadings at the outer boundary
Misreading one, reading conservativeness as indifference. One arithmetic core does not
mean the two systems are equivalent at every layer: what the non-well-founded host
changes at the layer of sets is the range of definable objects, and that change is invisible
at the layer of arithmetic. Visible and invisible must be said apart.
Misreading two, reading the criterion of type as a grading of difficulty. Stalemate and
conflict are not easy and hard but places of failure: one in the set of models, one in the
set of theorems. Read as difficulty they lead to the wrong choice of host.
Misreading three, reading a meta-layer disagreement as a disagreement of value. A
disagreement of value has the criterion itself at issue, a meta-layer disagreement the
language and the axioms in which the criterion sits; the former cannot be resolved by
recomputing a certificate and the latter can be resolved by a proof of relative consistency.
The two may not be mixed.
8.5
Three boundaries of the invariant core
Boundary one: it holds only of universal arithmetic sentences. The truth value of an
existential sentence changes with the model and does not enter the core.
Boundary two: it holds only of the arithmetic part of standard models. The non-
standard part does not carry the absolute truth this paper speaks of.
Boundary three: it holds only of interpretations that preserve the arithmetic vocabu-
lary. If a relative interpretation rewrites that vocabulary, conservativeness fails and the
core moves with it.
9
Readings, Institutions and the Ledger
The first eight chapters give structure and propositions; this chapter gives numbers and
the account. The nine readings calibrate, anchor and expose boundaries and do not rise
to theorems; the three norms are normative, each with a failure mode and a checkable
indicator; the ledger has thirty lines, each corresponding to one labelled statement of the
text.
9.1
Binary entropy
Reading 9.1 (Binary entropy). The values of binary entropy at three points: at 0.2 it is
0.7219280949, at 0.9 it is 0.4689955936, at 0.05 it is 0.2863969571. To three decimals
they are 0.722, 0.469 and 0.286. [Measured]
Preserved meaning. This supplies a recomputable anchor for the later differences in
bits, so that the formula of the bound can be checked item by item. Easily misread as:
Thinking that the entropy value is itself a conclusion. It is only an intermediate quantity
of the computation.
The three points are chosen with reasons. The points 0.2 and 0.9 lie at the two ends
of a fibre whose sum is 1.1 and demonstrate symmetry; 0.05 is a customary representative
of the symmetric point and shows that the bound is greatest at equal division.
28


<!-- page 29 -->

9.2
Five points of the bound
Reading 9.2 (Five points of the bound). For sums of the two rates equal to 0.1, 0.2, 0.3,
0.4 and 0.5, the bound on mutual information at the symmetric point is 0.7136030429,
0.531044064, 0.3901596953, 0.2780719051 and 0.1887218755. [Measured]
Preserved meaning. This writes the bound as a recomputable sequence, so that the
phrase about rising after the high point has numbers behind it. Easily misread as:
Thinking that the bound is the truth. It is the minimum at the symmetric point and not
the actual value of any criterion.
The five points correspond to agreement rates of 0.95, 0.9, 0.85, 0.8 and 0.75 at the
symmetric point. The sequence is not monotone once the agreement rate passes its high
point, which is the fact the customary phrase points at; but the loss of monotonicity
comes from taking a one-dimensional projection for the whole information and not from
the bound failing to be tight.
9.3
Differences in bits at endpoints and at the symmetric point
Reading 9.3 (Difference in bits). At the same sum, the difference of mutual informa-
tion between an endpoint criterion and the symmetric one is 0.1080315461 at sum 0.2,
0.1691948551 at sum 0.3 and 0.2364527977 at sum 0.4, computed as one minus the mean
of the two endpoint entropies. [Measured]
Preserved meaning. This folds the degree of freedom of direction into bits, so that the
phrase direction lies inside the boundary has a quantity. Easily misread as: Thinking
that the difference measures the merit of a criterion. It measures asymmetry and not
accuracy.
In all three cases the endpoint criterion takes a positive false-acceptance rate and a
zero false-rejection rate, that is, it would rather pass than wrongly refuse. The difference
grows with the sum, which shows that the larger the sum the more information the degree
of freedom of direction can carry.
One further reading must be placed beside it: swapping the two sides, a zero false-
acceptance rate and a positive false-rejection rate, leaves the mutual information un-
changed. The invariance is the evidence that the sign is invisible: a single scalar measures
the degree of asymmetry and cannot measure which side it favours.
9.4
The budget of decision
Reading 9.4 (Two budgets). Substituting a mass-energy of about 1.5×1053 kilograms and
an age of about 4.35 × 1017 seconds into the physical bound gives about 3.5401844 × 10121
elementary operations, whose decimal number of digits is 121.5490.
Substituting one
kilogram and one second gives about 5.4255700 × 1050 and 50.7344 digits. The two differ
by 70.8146. [Measured]
Preserved meaning.
This gives two recomputable scales, so that the non-existent
denominator of the construction of abundance can be contrasted concretely.
Easily
misread as: Thinking that the difference of digits equals a difference of capacity. It is
only a difference of order of magnitude and contains no merit of algorithms.
A note on error. The error of the two comes mainly from the uncertainty of order
of the mass-energy and of the time, and in the exponent it does not exceed one; the
29


<!-- page 30 -->

error does not change the judgement of order of magnitude and does change the second
significant digit. The four decimals are given for recomputability, and the judgement uses
only the order and the first digit; nothing beyond the second digit is relied on.
9.5
Enumeration of the three branches
Reading 9.5 (Enumeration). On a three-point orbit with the base point fixed true and the
other two points each taking one of zero, one, undefined and suspended, there are sixteen
combinations. Only the coverage gap is non-empty in three, only implementation drift in
three, only suspension in three, all three empty in one, and two or more non-empty in
six; counted by branch, each of the three branches is non-empty in seven. [Measured]
Preserved meaning. This reduces the independence of the decomposition and sep-
aration theorems to a countable set of combinations, so that three separate checks are
justified. Easily misread as: Thinking that the sixteen exhaust the cases. They exhaust
a three-point orbit and four or more points are not enumerated.
The six cases with more than one branch non-empty deserve a use of their own. They
are the samples by which one tests whether a checker mixes two branches: a checker
that reports only one branch on these samples short-circuits by priority and swallows the
branch that comes later.
9.6
The product of settleable capacity
Reading 9.6 (The product). Coverage and reliability multiplied in three groups: 0.86
with 0.93 gives 0.7998; 0.95 with 0.62 gives 0.5890; 0.72 with 0.99 gives 0.7128. The
groups have no comparable sum, so only the products are reported and no ranking. [Mea-
sured]
Preserved meaning. This writes the irreplaceability of the two axes as concrete prod-
ucts, so that the risk of high coverage with low reliability has a quantity. Easily misread
as: Thinking that the product is revenue. It is a rough estimate of settleable capacity
and contains neither unit price nor the cost of dispute.
The lesson of the second group is the clearest: coverage alone at 0.95 looks almost
complete, and multiplied by a reliability of 0.62 the settleable capacity is only 0.58. The
settlement layer honours verdicts at equal weight, so of every settlement in the second
group about four tenths is a wrong payment.
9.7
The ratio of lateness
Reading 9.7 (Ratio of lateness). Take a window of sixty minutes and delays of fifteen,
thirty, forty-five and sixty; the ratios of window to delay are 4.0, 2.0, 1.3333 and 1.0.
When the ratio falls to one the sealing of the verdict coincides with the end of the window
and the lateness reaches the limit of the whole window. [Measured]
Preserved meaning. This turns lateness from an adjective into a ratio with the window,
so that a declaration of the window can be checked. Easily misread as: Thinking that
a smaller ratio is better. A small ratio means the verdict is prompt and also that the
checkable range is narrow.
The four points are for scheduling and not for evaluation. At a ratio of 4.0 three
rechecks fit inside the window; at 1.0 rechecks must run beside the first decision and the
30


<!-- page 31 -->

cost doubles. The ratio is therefore a parameter of scheduling and not an indicator of
quality.
9.8
Counts of the nine cells
Reading 9.8 (Nine cells). Crossing the three failure modes with the three addresses of
the residual, the nine cells are counted by ledger lines as 3, 2, 4, 5, 1, 6, 0, 7 and 2,
summing to thirty. The cell of suspension against the object side is zero because it would
require the criterion itself to be absent while the object stays in place, and the two cannot
hold at once. [Measured]
Preserved meaning. This aligns the table with the ledger, so that the arithmetic of cell
counts summing to the number of lines can be checked. Easily misread as: Thinking
that the zero cell is an omission. It is empty by definition, and adding a sample there
would be a wrong registration.
The use of the nine counts is location. Any registrable entry can be assigned to a
cell, and an entry that cannot be assigned shows that its problem lies outside the three
groups and must be rewritten rather than filed by force.
9.9
Self-inspection of the ledger
Reading 9.9 (Self-inspection). The ledger has thirty lines with label counts of twenty
verified, nine measured and one program; the six checks of consistency all pass; forbidden
words and forbidden glyphs have zero hits; the title of the text matches the name of
the folder word for word. All six judgements are boolean and contain no manual score.
[Measured]
Preserved meaning. This applies the claim to the paper itself, so that machine decid-
ability is not only a slogan. Easily misread as: Thinking that passing self-inspection
means the content is right. It proves format and discipline and not the argument.
The scope must be stated: it checks the title, the number of lines, the labels, the
read-only chapter, the section of correction, the forbidden words and the format of the
references; it does not check whether a theorem is true or a reading miscomputed. The
latter needs review by peers and cannot be done by a script.
9.10
A program: the completeness of the fields of registration
Program 9.10 (The syntax of registration). The principle of registration requires the
cut to be permanent, but the minimal set of fields of a permanent entry is not yet proven
complete. A feasible path is to fix five fields, layer, port, window, tolerance and respon-
sible party, and then to test whether any two entries can be distinguished by these five.
[Program]
Preserved meaning. This reduces registration from a slogan to a discussable question
of format. Easily misread as: Thinking that the five fields have been shown sufficient.
They are only the candidate currently available.
Why listed and not proved: the completeness of fields is a question of format and
must be tested on a real register, and this paper has no real register. Proving it inside
the paper would be proving a format by the format itself; hence it is listed as a program
with a condition of restart.
31


<!-- page 32 -->

The five fields have reasons. Layer and port decide the direction of attribution, window
and tolerance the checkable range, the responsible party the counterparty in a dispute.
Without the layer attribution has no place; without the port the remedy has no aim;
without the window the checkable range has no boundary; without the tolerance decisions
are incomparable; without the responsible party a dispute has no counterparty.
9.11
Three norms
Norm one, division of labour.
Cases with closed semantics enter the machine court,
where the verdict is produced by recomputation and prose changes no state; cases with
a cut enter mixed adjudication, where the machine decides the frozen slice and the
reasonableness of the cut is argued outside the protocol by a person and recorded; cases
whose criterion is itself disputed enter the procedure of deliberation.
The failure mode of norm one is sending the third class into the first. The system then
shows a simultaneous and abnormal fall of the rate of appeal and of the rate of suspension
together with a rise of the rate of false acceptance. Indicator: joint monitoring of the
three rates, where a fall in any one must be accompanied by an explicable change in the
other two, or the classification is wrong.
Norm two, reception. Two conditions: the satisfaction condition precedes the agree-
ment on the result; and the referent has been frozen under the criterion of the time. The
failure mode is freezing the window afterwards, that is, drawing the window after seeing
the result. Indicator: the number of entries whose declaration of the window is stamped
later than the first data point, and that number must be zero.
Norm three, correction.
A state is reversed only by recomputation and never by
persuasion; to reverse it one must wait for new evidence to travel by a new certificate or,
under a pre-written rule, escalate to the layer of final adjudication. The failure mode is
overriding recomputation by authority. Indicator: the number of entries whose change of
state carries no citation of a hash, and that number must be zero.
The machine judge is itself under judgement: an artefact that identifies a defect in
the decision procedure enters the account through the same recomputation, the affected
verdicts fall back to suspended, the chain of trace appends a new entry and the record of
contamination is not deleted. The clause makes norm three self-applicable and not only
binding on the judged.
9.12
Pending items and items awaiting decision
Pending one: the distribution of the three branches on a corpus of real tasks.
It is
empirical, and its condition of restart is a corpus of tasks and verdicts that can be
publicly rechecked with a process of labelling independent of the author.
Pending two: a test of the completeness of the fields of registration. It is a question
of format, and its condition of restart is a continuous record of any real register.
Pending three: a measurement of lateness. It is physical, and its condition of restart
is a record of measurement with a declared window, so that an estimate of the ratio of
lateness can be independently recomputed.
Pending four: an extension of the two-dimensional table to disagreements of the
meta-layer. It crosses domains, and its condition of restart is the text of the procedure
of deliberation of at least two jurisdictions, so that the meta-layer disagreement can be
written as a directed structure.
32


<!-- page 33 -->

9.13
The ledger and the check of consistency
The ledger has thirty lines arranged by chapter, the column of labels taking only the
three values verified, measured and program; the six checks of consistency are listed after
the ledger.
Table 9.1: The ledger of numbered statements, lines one to fifteen
No.
Kind
Statement
What it fixes
3.1
Definition
verdict
three values, suspended first class
3.2
Definition
criterion algebra
monoid with uniform verifier
3.3
Definition
residual
the set that disagrees with the
base point
3.4
Proposition
five properties
formality to auditability, placed
4.1
Theorem
decomposition
three disjoint branches
4.2
Theorem
separation
each branch triggerable alone
4.3
Proposition
slicing
three grades, three patterns
4.4
Proposition
two-dimensional table
mode against address
5.1
Proposition
confluence
immanence with duration
5.2
Proposition
three ports
target, boundary, light cone
5.3
Proposition
unsealability
determinate and causal cannot
seal
5.4
Theorem
single indicator
projection keeps no direction
6.1
Proposition
windowed lateness
catching up after the window
6.2
Proposition
registration
five checkable forms
7.1
Proposition
abundance
three uncomputabilities
Table 9.2: The ledger of numbered statements, lines sixteen to thirty
No.
Kind
Statement
What it fixes
7.2
Definition
budget of decision
digits of operations, no
denominator
7.3
Proposition
separation
closure against budget
7.4
Proposition
absoluteness
among standard models only
8.1
Proposition
arithmetic core
conservative under both hosts
8.2
Proposition
typology
stalemate against conflict
9.1
Reading
binary entropy
three anchor values
9.2
Reading
five points
bound at the symmetric point
9.3
Reading
bits
endpoint against symmetric
9.4
Reading
two budgets
121.5490 and 50.7344
9.5
Reading
enumeration
sixteen combinations, seven per
branch
9.6
Reading
product
coverage times reliability
9.7
Reading
ratio of lateness
4.0 down to 1.0
9.8
Reading
nine cells
3, 2, 4, 5, 1, 6, 0, 7, 2
9.9
Reading
self-inspection
20 verified, 9 measured, 1 program
9.10
Program
fields of registration
five fields, open question
33


<!-- page 34 -->

Table 9.3: Six checks of consistency
No.
Check
Result
Note
1
label counts of the ledger
pass
twenty verified, nine measured, one
program
2
numbering continuous
within each section
pass
3.1–3.4, 4.1–4.4, 5.1–5.4, 6.1–6.2,
7.1–7.4, 8.1–8.2, 9.1–9.10
3
every reference resolves
pass
no undefined reference in the built file
4
forbidden words and
glyphs
pass
zero hits, checked by script
5
title equals folder name
pass
compared character by character
6
readings and theorems
labelled apart
pass
measurement never rises to verified
9.14
Declarations of boundary
First, undecidable here always means undecidable by a machine and never implies un-
decidable absolutely. The domain of value is decided by a procedure of deliberation,
empirical propositions by nature and public review.
Second, this paper is conceptual and structural and does not treat consciousness,
feeling or subjective motive. The residual is a set and not a psychological object; reading
it as the mysterious remainder of human intuition misreads Definition 3.3.
Third, this paper does not weaken the standing of empirical science. Lateness is the
daily weather of empirical science, and the existence of the ports shows precisely that
empirical knowledge must rest on repetition, calibration and public review and not on a
single evaluation.
Fourth, this paper does not claim that machine verdicts will replace deliberation. The
expansion of the verdict is a conditional tendency: the growth of coverage depends on
the capacity to construct criteria, and that capacity is constrained by Chapter 3.
9.15
Closing
This paper turns decidability from an adjective into a set. The device is to introduce the
criterion algebra and to define the residual as the set of points on the orbit at which the
verdict disagrees with the base point; closure is the emptiness of that set. Five results
and one table follow.
The decomposition theorem shows that the residual is always the union of three
pairwise independent failure modes and that the customary threefold division conflates
the failure mode with the address of the residual. Unsealability shows that if the criterion
changes its equivalence class inside the window, no determinate and causal verdict can seal
inside that window. The incompleteness of a single indicator shows that the agreement
rate is a one-dimensional projection of a two-dimensional criterion and that direction
is not outside the boundary but lost inside it by the reduction. Separation shows that
closure and the budget have disjoint domains. Conservativeness shows that the non-well-
founded host does not touch the arithmetic core and forces one necessary correction.
The five together give a conclusion that is not grand: the boundary of the verdict
is not a distant boundary to be measured but a difference between criterion and object
that can be booked. With the account kept, what can be judged is judged cleanly and
34


<!-- page 35 -->

what cannot is registered; with the account not kept, what can be judged is misjudged
and what cannot is dressed as already judged.
9.16
Three reminders
Reminder one, readings and theorems may not be cited interchangeably.
A reading
answers how large a quantity is under given parameters, a theorem what the structure is
under any parameters; taking a reading for a theorem turns an estimate into a necessity.
Reminder two, the table may not replace deliberation. The table handles only cases
writable as triples, and contentions of value remain outside it and must be handled by a
procedure of deliberation.
Reminder three, not run may not be written as verified. Every external construction
is marked not run; a reader who needs verification must rerun it, and this paper does not
do it on the reader’s behalf.
Falsification and Correction Records
This section records, line by line, the judgements this paper withdrew or corrected in
the course of writing; the original is never deleted or rewritten, and a correction with its
reason is appended after it.
Record one, withdrawn.
The first draft called measurement can never catch up
with structure, as a central proposition.
Corrected to the windowed statement that
the moment of catching up must lie after the window. Reason: a universal quantifier
over time is undecidable, and after the window closes it does catch up, so the original
sentence contradicts itself.
Record two, corrected.
The first draft said absoluteness holds across all models.
Corrected to among standard models. Reason: a consistency sentence can take the value
false in a non-standard model, and the counterexample is explicit.
Record three, withdrawn. The first draft kept two numbers of abundance from a
certain construction, a lower bound near 0.285 and an upper near 0.997, with a label of
heuristic. Corrected by removing the passage and marking it not run. Reason: a number
without a chain of derivation cannot enter this account.
Record four, corrected. The first draft said the condition of direction must be supplied
by a person from outside the boundary. Corrected to direction lying inside and lost by
the reduction. Reason: mutual information rises strictly with the difference of the two
rates, so direction never left the two-dimensional parameter.
Record five, withdrawn. The first draft said compactness makes the defect irreme-
diable by improving the bound. Corrected to concavity and symmetry, with a rise in
dimension as the remedy. Reason: no topological compactness is available here.
Record six, corrected. The first draft put mathematics, physics and value as three
parallel classes. Corrected to three slices of a two-dimensional table. Reason: the three
conflate the failure mode with the address of the residual, as Section 4.4 proves.
Record seven, withdrawn. The first draft said mathematics has no residual. Corrected
to the mathematical grade having empty implementation drift and empty criterion sus-
pension while the coverage gap can be non-empty. Reason: a search for proof can reach
a place where the verdict is undefined.
Record eight, corrected. The first draft assigned disagreement in set theory to the
residual of the evaluative grade. Corrected to a disagreement of the meta-layer, standing
35


<!-- page 36 -->

beside the three grades and belonging to none.
Reason: its criterion is explicit, its
certificates are recomputable and its suspension is empty.
Record nine, corrected.
The first draft ranked the conflict and the stalemate by
hardness. Corrected to a criterion of type, since they fail in different places. Reason:
both have rigorous proofs of relative consistency and hardness is not the right measure.
Record ten, withdrawn. The first draft wrote machine checked in the text while the
corresponding script had never run. Corrected by marking it not run with the reason
appended. Reason: claiming a machine check that was never run is the gravest violation
of this framework.
Record eleven, corrected. The first draft said the principle of registration is a corollary
of a theorem. Corrected to a normative convention whose force comes from checkability.
Reason: between lateness and the duty to register lies a step of value.
Record twelve, withdrawn. The first draft said the residual is the part outside the
object. Corrected to the set inside the orbit that disagrees with the base point. Reason:
the original did not say relative to which set of operations and could not be enumerated.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Turing, Alan M. 1936. “On Computable Numbers, with an Application to the
Entscheidungsproblem.” Proceedings of the London Mathematical Society 42 (1):
230–265.
[2] Rice, Henry G. 1953. “Classes of Recursively Enumerable Sets and Their Decision
Problems.” Transactions of the American Mathematical Society 74 (2): 358–366.
[3] Shannon, Claude E. 1948. “A Mathematical Theory of Communication.” Bell
System Technical Journal 27 (3): 379–423.
[4] Fano, Robert M. 1961. Transmission of Information: A Statistical Theory of
Communications. Cambridge, MA: MIT Press.
[5] Cover, Thomas M., and Joy A. Thomas. 2006. Elements of Information Theory.
2nd ed. Hoboken: Wiley-Interscience.
[6] Necula, George C. 1997. “Proof-Carrying Code.” In Proceedings of the 24th ACM
SIGPLAN-SIGACT Symposium on Principles of Programming Languages,
106–119. New York: ACM.
[7] Duhem, Pierre. 1954. The Aim and Structure of Physical Theory. Princeton:
Princeton University Press.
[8] Quine, Willard V. O. 1951. “Two Dogmas of Empiricism.” Philosophical Review 60
(1): 20–43.
36


<!-- page 37 -->

[9] Kunen, Kenneth. 1971. “Elementary Embeddings and Infinitary Combinatorics.”
Journal of Symbolic Logic 36 (3): 407–413.
[10] Aczel, Peter. 1988. Non-Well-Founded Sets. CSLI Lecture Notes 14. Stanford:
Center for the Study of Language and Information.
[11] Lloyd, Seth. 2000. “Ultimate Physical Limits to Computation.” Nature 406 (6799):
1047–1054.
[12] Gödel, Kurt. 1931. “Über formal unentscheidbare Sätze der Principia Mathematica
und verwandter Systeme I.” Monatshefte für Mathematik und Physik 38: 173–198.
[13] Shoenfield, Joseph R. 1961. “The Problem of Predicativity.” In Essays on the
Foundations of Mathematics, edited by Yehoshua Bar-Hillel, 132–139. Jerusalem:
Magnes Press.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the
Verdict — The Residual Structure of Machine Decidability and the Mechanism of
Temporal Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of
the Protocol Layer after Artificial Intelligence—Verdicts, Review, and Machine
Settlement.” Zenodo. https://doi.org/10.5281/zenodo.25009591.
37


<!-- page 38 -->

Appendix A. How the Checks Are Made
This appendix sets out the machinery behind the readings, so that a reader can
reproduce them without trusting the prose. Three things are described: the two
computational paths, the convention that turns a comparison into a boolean, and the
conventions that fix the denominators. A fourth subsection states what the machinery
cannot decide.
A.1 The two paths and why there are two
Path A evaluates the closed form directly: the binary entropy
H(p) = −p log2 p −(1 −p) log2(1 −p),
computed in IEEE double precision with the library logarithm, and the anchor of the
bound read as
IA(p, q) = 1 −1
2
h
H(p) + H(q)
i
,
where p is the rate of judging a contrary object conforming and q the rate of judging a
conforming object contrary.
Path B shares no code with path A. It expands the logarithm into the series
ln(1 −x) = −
X
k≥1
xk
k ,
0 ≤x < 1,
accumulates the two entropies term by term from the truncated series, and converts
from natural to binary units by dividing by ln 2. The number of terms is fixed in
advance at the value that leaves a remainder below 10−16 on the interval actually used,
[0.01, 0.99]; outside that interval the series converges too slowly and the closed form
alone is reported, with the interval stated.
The two paths exist for one reason: a single path can hide an algebraic error, because
the same mistaken identity is used both to compute and to check. The two paths share
no algebraic step, so a disagreement localises the error to the identity rather than to the
arithmetic. The tolerance is 10−12; a difference beyond it fails the assertion and the
reading is not reported. No averaging is performed, since averaging a wrong value with
a right one produces a value that is neither.
When the two paths disagree the first suspicion is order: the arguments p and q are
symmetric in the closed form but not in the endpoint reading, and a swap leaves the
symmetric case untouched while moving the endpoint case by exactly the size of the
difference. The second suspicion is unit, natural against binary logarithms, which shifts
every value by the constant ln 2. The third is the truncation depth, which moves the
last three digits only.
38


<!-- page 39 -->

A.2 Decisions are booleans, never phrases
Every conclusion of the direction kind is stored as a boolean and printed as one. The
script never prints “approximately”, “close to” or “of the same order”, and no threshold
is chosen after the value is seen. A comparison is decided by the strict inequality
written into the check, and equality is its own case with its own line of output.
The reason is not pedantry. A phrase of nearness invites the reader to revise the
direction after seeing the number: if the difference is small, the reader may say the two
sides are effectively the same, which is exactly the claim the symmetry reading denies.
A boolean cannot be revised in that way; it can only fail, and a failure is visible.
A.3 Conventions that fix the denominators
Four conventions carry the values, and a value reported without them is not comparable
with any other value:
1. the false-acceptance and false-rejection rates are fractions of the number of
moments, not of the number of verdicts; the two coincide on a balanced sample
and diverge on a skewed one;
2. the length of a window is a number of discrete steps, not a duration in seconds;
3. the enumeration of constructions exhausts three-point orbits only; four or more
points are not enumerated, and no count is claimed for them;
4. a state that is undefined is recorded in its own column and enters neither the
numerator of an error rate nor the denominator of an agreement rate.
A.4 What the machinery cannot decide
Passing the checks says four things and no more: that the algebra is implementable,
that two implementations agree, that the conventions are stated, and that no value was
silently edited after freezing. It does not say that the model of the world is right, that
the distribution of real tasks resembles the synthetic corpus, or that the field set of a
register entry is complete. These three belong to the open items and are marked as such
wherever they appear; a reader who treats a passing script as an endorsement of the
model has read the appendix against its purpose.
Appendix B. Fixed Vectors and Their Algebra
A fixed vector is a triple of an input, an expected output and the identity that connects
them. The vectors below are ordered from the ones that catch an algebraic error to the
ones that catch a convention error.
39


<!-- page 40 -->

B.1 The closed form and the difference it implies
Let p and q be the two rates and m = (p + q)/2 their mean. Under the anchor
convention of Section 9.2 the value at the symmetric point is 1 −H(m), and at the
endpoint q = 0 it is 1 −1
2H(p). Their difference is therefore
D(p) = H(m) −1
2H(p),
which is the quantity reported as the difference in bits. Three instances follow,
computed here so that a reader can check the arithmetic without a machine:
1. at p = 0.2, m = 0.1: H(0.1) = 0.4689955936, so the symmetric value is
0.5310044064 and the endpoint value is 1 −0.7219280949/2 = 0.6390359526; the
difference is 0.1080315461;
2. at p = 0.3, m = 0.15: H(0.15) = 0.6098403047, so the symmetric value is
0.3901596953 and the endpoint value is 1 −0.8812908992/2 = 0.5593545504; the
difference is 0.1691948551;
3. at p = 0.4, m = 0.2: H(0.2) = 0.7219280949, so the symmetric value is
0.2780719051 and the endpoint value is 1 −0.9709505945/2 = 0.5145247028; the
difference is 0.2364527977.
Each difference grows with the sum, which is the numerical content of the sentence that
the larger the sum the more the degree of freedom of direction can carry. The growth is
not linear: from 0.2 to 0.3 the difference gains 0.061, from 0.3 to 0.4 it gains 0.067, and
near 0.5 it begins to flatten, because D is bounded above by one half.
B.2 The six vectors of the paper and two more
The first six are those used in the text; the last two were added so that the arithmetic
of Chapters 7 and 9 is also pinned.
Table 9.4: The fixed vectors: what is taken, what must come out
No.
Vector
Expected
1
sum 0.2 at the symmetric point, closed form against series
0.5310044064
2
sum 0.2, endpoint q = 0, and its difference from the symmetric point
0.6390359526; 0.1080315461
3
window 60 minutes, delays 15, 30, 45, 60
4.0; 2.0; 1.3333; 1.0
4
nine cells of the two-dimensional table
3, 2, 4, 5, 1, 6, 0, 7, 2; sum 30
5
three decimal three anchor points
0.722; 0.469; 0.286
6
swap of the two sides at sum 0.2
difference 0
7
mass-energy 1.5 × 1053 kg, age 4.35 × 1017 s
121.5490 digits; with 1 kg and 1 s,
50.7344; gap 70.8146
8
sixteen combinations on a three-point orbit
3, 3, 3; one with all empty; six
with two or more; seven per branch
B.3 How a vector is used and what its failure means
A vector is a target, not a check of the model. If a vector fails, the first hypothesis is a
convention error, not a false theorem, because the vectors are chosen to be insensitive to
everything except convention. The three conventions most often at fault are: the rate
read as a fraction of verdicts rather than of moments; the window read in seconds
rather than in steps; the base point not fixed true, which reverses the meaning of a
40


<!-- page 41 -->

residual in the first place. Only after the three are excluded is a failure read as a defect
of the analysis, and then it is entered in the record of falsification and correction with
the vector that caught it.
Appendix C. Terms and Their Exact Reading
Each term below is given its formal reading, then the reading it must not be given. The
second line of each entry is the one that matters, because the commonest failure in this
literature is not a wrong definition but a right definition used one layer below where it
belongs.
Verdict: a partial map that answers, by an executable criterion and in a
machine-checkable sense, whether a task is discharged, taking the values zero, one and
suspended. Not: a continuous score, nor a binary one obtained by an unpublished
threshold, since the threshold would then be a criterion chosen after the evaluation.
Criterion algebra: the monoid formed by partially computable maps that carry a
uniform verifying procedure, closed under composition. Not: the set of all functions
from tasks to answers, since closure under composition fails and no verifying procedure
exists for the whole.
Residual: the set of points on the orbit at which the verdict disagrees with the base
point, comprising the coverage gap, implementation drift and criterion suspension. Not:
numerical error, which can be pressed down by a finer method, nor the gap between
model and world, which is a discourse of modelling.
Closure: the emptiness of the residual. Not: the absence of failure reports, which can be
achieved by not looking.
Decomposition: the statement that the residual is the union of the three pairwise
disjoint branches. Not: a classification of tasks into three kinds, which is a different
division, given in Section 8.2.
Separation: the statement that each branch can be made non-empty alone. Not:
mutual exclusion in nature, since two branches can be non-empty at once.
Two-dimensional table: the crossing of failure mode with address of the residual, whose
nine cells are counted in Reading 9.8. Not: three parallel classes of mathematics,
physics and value, which is the conflation the table is built to undo.
Latitude of the window: the interval fixed before the data within which the verdict is
allowed to seal. Not: the time taken by the computation.
Port of leakage: one of the three entries through which lateness reaches the account,
namely target, boundary and light cone. Not: a layer, since layers are where leakage
happens and ports are how it enters.
Budget of decision: the decimal number of digits of the elementary operations
executable within the available energy and within the available time. Not: an
abundance between zero and one, since it has no denominator.
Arithmetic core: the set of universal arithmetic sentences true in the standard model.
Not: the whole theory of the host, which changes when the axiom of foundation is
dropped.
41


<!-- page 42 -->

Registration: the permanent entry of the cut, with the valid domain frozen in advance
and no value silently overwritten. Not: a promise to remember, which is unenforceable
and uncheckable.
Four confusions follow from the entries above and are worth naming:
1. the residual is not an error; an error is a distance that a better method reduces,
the residual is a position that no method moves;
2. suspension is not rejection; rejection closes a case, suspension keeps it open for
new evidence;
3. computable is not decidable; computability gives a value, decidability gives the
right to compare that value with the claim;
4. absolute truth is not truth in all models; it is truth in the standard model, and
Section 7.4 shows why the weaker phrase is the correct one.
Appendix D. The List of Recomputation, Step by
Step
The list below is ordered so that each step can be checked without the next. Values are
written to ten decimals where the reading has that precision, and a step is considered
passed only when the value agrees to the last printed digit.
D.1 Six steps
1. Take p = q = 0.1, so m = 0.1. Compute H(0.1) from the closed form, obtaining
0.4689955936, and the anchor 1 −H(m) = 0.5310044064. Compare with the series
of Appendix A truncated at the stated depth; the two must agree to 10−12.
2. Take p = 0.2, q = 0, so m = 0.1. The endpoint anchor is
1 −H(0.2)/2 = 1 −0.3609640474 = 0.6390359526; the difference from the
symmetric value is 0.6390359526 −0.5310044064 = 0.1080315462, reported as
0.1080315461 at the printed precision. A reader who obtains 0.1080315462 has not
erred; the last digit is a matter of rounding.
3. Swap the two sides, p = 0, q = 0.2. The endpoint anchor is unchanged, since
H(0) = 0 and the formula is symmetric in the pair; the difference from the
symmetric value is the same. This step is the numerical content of the claim that
a scalar cannot see the sign.
4. Take the mass-energy 1.5 × 1053 kg and the age 4.35 × 1017 s and compute the
number of elementary operations under the bound 2E/(πℏ) per unit time, then its
decimal number of digits; the result is 121.5490. With 1 kg and 1 s the result is
50.7344, and the gap is 70.8146.
42


<!-- page 43 -->

5. Enumerate the sixteen combinations of a three-point orbit with the base point
fixed true. Count the cases with only the coverage gap non-empty (3), only
implementation drift (3), only suspension (3), all empty (1), and two or more
non-empty (6); count by branch and obtain seven each.
6. Take the six window-and-delay pairs of vector 3 and check the four ratios
60/15 = 4.0, 60/30 = 2.0, 60/45 = 1.3333, 60/60 = 1.0. At ratio one the seal
coincides with the end of the window, which is the boundary case the reading
warns about.
D.2 What to check first when a step fails
The triage order is fixed, because the causes are not equally likely. First the rate
convention: a value read as a fraction of verdicts rather than of moments differs by the
ratio of the two denominators, and on a skewed sample the difference is large enough to
look like a wrong formula. Second the window unit: seconds against steps shifts every
ratio by a constant factor. Third the base point: if it was not fixed true, the three
branches change meaning and every count moves. Fourth the truncation: it moves only
the last three digits, so a failure confined to those digits is not a failure of the identity.
A step that fails all four exclusions is a real defect and is entered in the record of
falsification and correction, with the vector, the value obtained and the value expected,
in that order. The record is never edited afterwards; a later repair is a new line.
Appendix E. Supplementary Material, Files and
States
The engine and the ledger of this paper are submitted as supplementary material. This
appendix says what each file is, how to run it, what its states mean, and what it does
not certify.
E.1 Inventory
recheck.py is the engine of machine checks, shared by papers A to G of the series,
written in the standard library only and depending on no third-party package; it prints,
for every check, the target value and the computed value, and closes with ALL PASS or
HAS FAIL. readings-G.csv is the ledger of this paper, with four columns: the number
of the reading, the entry, the value and the state.
The first twelve hexadecimal digits of the SHA256 of recheck.py are 18a75f8b649d; of
readings-G.csv, 61510afda650. The digests of the same ledger in the other papers of
the series are given in their own appendices, so that a reader who holds two papers can
check that both point to one engine.
43


<!-- page 44 -->

E.2 How to run and how to read the output
Run python3 recheck.py in the directory that holds the ledger. The script reads no
argument, writes nothing outside the terminal, and makes no network call; a run on a
laptop of ordinary capacity finishes in under a second. The output is one block per
check, and the block passes only if the computed value agrees with the target to the
printed precision.
Four states appear in the fourth column of the ledger, and they are not interchangeable:
• computed: the value can be recomputed by the engine from the closed form; if the
engine disagrees, the engine governs and a record of correction is appended;
• dual-label: the value comes from two independent annotation processes and
certifies reproducibility, not correctness;
• synthetic: the value was generated from stated parameters and says nothing
about any real corpus;
• design: the value states a design parameter, such as the number of samples, and
is neither computed nor measured.
E.3 What the material does not certify
Three things are outside the material and are stated so that no reader mistakes silence
for support. First, no entry marked synthetic or design is evidence about the world;
the corpus is generated from templates and the counts are designed. Second, the engine
checks arithmetic and conventions, not the truth of a model or the correctness of an
annotation. Third, the field set of a register entry is unproven complete, and the
material contains no register; the program of Section 9.10 is a question, not a result.
E.4 Citation and version
A citation of this paper should cite the archived version rather than the working file,
since the working file changes between builds while the archive does not. The archived
version of the first paper of the series carries the persistent identifier
10.5281/zenodo.24991236, recorded in the bibliography below; the identifiers of the
remaining papers are issued as they are archived, and the reader is asked to cite the
identifier printed on the version consulted rather than the one in this sentence, which is
as of this writing.
44

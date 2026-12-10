

<!-- page 1 -->

AI Verdicts A; The Boundary of the Verdict - The
Residual Structure of Machine Decidability and the
Mechanism of Temporal Leakage
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
A machine verdict is an answer, machine-checkable, to the question whether a
task has been discharged by an executable criterion, and it is spreading from formal
verification into settlement, audit and governance. This paper does not ask which
tasks are harder to judge; it asks what structure decides decidability. The central
instrument is the residual: the part that, after a closed set of operations has been
executed, still resides outside the object and cannot be covered by the same set of
operations. A verdict closes because the residual is absent; a verdict fails to close
not because the task is too hard but because the residual resides at a specific place,
and the place decides the remedy.
Three structural laws and one mechanism are given. Mathematics has no resid-
ual, because its semantics is exhausted by its syntax. The physical residual resides
at the interface with the world, and the reason the interface cannot be sealed
is time: the judge sits inside the judged, judging takes time, the referent keeps
evolving meanwhile, the boundary is maintained only by continuous work, and
distant information has not yet arrived. The residual of the value domain resides in
the criterion itself, because what is disputed is precisely the satisfaction condition
and the judge lives inside the frame. From this follow four layers of leakage and,
for each layer, a sealing discipline: redundant recomputation and exact discrete
arithmetic seal the execution layer; a pre-registered observation window seals the
observation layer; empirical propositions that cannot be sealed are handed back to
nature and public deliberation.
Even in the fully closed mathematical layer, once it is connected to a directed
semantic notion, the standard quantitative bound retains a directional residual
that cannot be removed from inside the bound. The conclusion is that the residual
is not a failure of measurement but the late account that measurement renders
to structure; the correct institutional response is to register the residual, not to
launder it into a verdict.
Keywords: machine verdict; decidability; residual; temporal leakage; measurement the-
ory; structure before measure
1


<!-- page 2 -->

1
Introduction
1.1
The question
Over the past decade the machine verdict has expanded outward from the interior of
formal verification: proof checkers accept or reject proof objects, test frameworks decide
whether a code repair holds, machine settlement protocols move value on the strength of
a decision. With the expansion comes a naive question: which claims can be judged by a
machine? The received answer is enumerative—mathematical proofs can, image content
cannot.
This paper holds that the enumerative answer is unsustainable. Decidability is not
a property on a list of tasks but a structural property of the relative position of claim,
criterion and judge. The same object can be judged by a machine in a context where the
criterion is jointly stipulated and time is frozen, and cannot be judged in a context where
the criterion itself is disputed.
Three questions must be kept apart: failing to construct a criterion is a construction
problem; constructing one that does not cover everything is a coverage problem; con-
structing one that covers everything but whose application changes the judged object is a
structural problem. This paper handles only the third, and mentions the other two only
where necessary.
1.2
Why the enumerative answer cannot last
The first defect of the enumerative answer is that it does not transfer. Put “mathematical
proof” on the list and the reader asks at once: formalised to which layer does it count as
a proof? Put “image content” on the list and the reader asks whether annotation counts.
Every cell can be cut once more, and the position of the cut is exactly where decidability
actually lives.
The second defect is that it conflates difficulty with structure. A hard task need not
be undecidable and an easy one need not be decidable: “does this code terminate” is short
and undecidable; a thousand-page formal proof is long and perfectly decidable. Difficulty
is a matter of resources, structure a matter of position.
The third defect is that it cannot explain mixed forms. A great many verdicts in
practice are “machine judges half, a human patches half”, and a list cannot say where
that half was cut, hence cannot say who is responsible for the reasonableness of the cut.
1.3
The residual method
The method of this paper is to locate the residual of decidability. The residual is the part
that, after a closed set of operations has been executed, still resides outside the object
and cannot be covered by the same set. A scale can close one weighing provided that all
the mass falls on the pan; the part that falls outside the pan and yet is claimed together
with the weighing is the residual of the weighing.
The case of the verdict is isomorphic: a verdict is a closed set of operations, and
whether closure is attained depends not on how fine the operations are but on whether
the residual is absent. When closure fails, the remedy is fixed by the place of the residual—
mathematics has none, physics has one at the world interface, the value domain has one
inside the criterion. Three places correspond to three metaphysical predicaments and to
three institutional arrangements.
2


<!-- page 3 -->

The price of the method is that it yields no list. The gain is what no list can yield:
position. Once the position is fixed, the reasonableness of the cut, the format of the
register and who holds the last word are all fixed with it; while the position is unfixed,
any list merely says the same thing three times.
1.4
Position in the series
This paper has a determinate position in a larger sequence of work. The sequence now
numbers seven papers, handling five layers of the verdict and one formal core: the verdict
as a currency of choice belongs to Paper B, as the central object of a network protocol to
Paper C, as a purchasable right of judgment to Paper D, as the commercial raw material
of the protocol layer to Paper E, as the entry condition of the application layer to Paper
F; the formal core is carried by Paper G, and the location of the residual together with the
clearing of temporal leakage is carried by this paper. The seven are each self-contained
and each declares its conclusions conditional.
But they share three things that have never been cleared: why a verdict can close,
why task classes fall into exactly three grades, and why the false-detection rate can be
treated as a parameter that can be pressed toward zero. This paper undertakes that
clearing. Hence its reading position is before B to F and beside G: G supplies the formal
core, this paper supplies the location of the residual and the mechanism of leakage, and
the two are front and back pieces of one another. It does not restate the theorems and
commercial judgments of the other papers, only the ground on which they all stand;
where this paper and the others differ in wording, the stratification of this paper governs,
and where this paper is silent, the others govern.
One naming convention must be fixed first. The three grades in Papers B to F denote
the machine-judgeable completeness of task classes—fully machine-judgeable, mixed,
undecidable—and answer “can a criterion be built”.
The three grades in this paper
denote the three habitats of the residual and answer “why can it not be built”. They are
not the same division. This paper calls the latter the residual trichotomy and the former
the task trichotomy throughout; the mapping is given in Section 4.4. Unless the two are
separated first, they will impersonate one another when the papers are read together.
1.5
How to read
Three suggestions.
First, read the formal skeleton of Chapter 3 and the trichotomy
laws of Chapter 4 before the mechanism and theorem of Chapters 5 and 6; otherwise the
words “residual”, “port” and “late” have nowhere to sit. Second, treat the line “preserved
meaning” after each numbered statement as a scope marker: it says what that statement
really preserves and what it is most easily read as.
Third, treat the readings of Chapter 8 and Section 9.1 as evidence that the structure
is computable, not as evidence that reality has been verified. All conclusions here are
conceptual and structural, supported by standard tools of information theory as quan-
titative anchors, and make no empirical assertion; wherever experience is involved, it is
booked as an open item in Section 9 with a restart condition.
3


<!-- page 4 -->

1.6
The formulation of the problem
The question of this paper is not “can a machine judge” but “on what ground is a
machine’s judgment settleable”. The former is a question of capacity and has a mature
answer (in general it cannot); the latter is a question of accounts and has none. The
difference is that the capacity question asks “can it”, while the accounts question asks
“does it remember, does it remember where, and does it remember for how long”.
The price of posing the question this way is to give up some ambition: this paper does
not claim that machines can judge everything, nor that they can judge nothing. It claims
only that wherever a machine renders a verdict, its residual resides at a place that can
be pointed to, and that the place does not move with technical progress. If this holds, a
verdict is no longer an “authoritative announcement” but a “voucher with an account”.
The gain is that the question becomes testable. For “the place does not move” can
be checked grade by grade: the mathematical grade checks whether the claim can be
fully formalised, the physical grade checks whether a cut is left, the value grade checks
whether the point at issue falls on the criterion. Each of the three checks has a decidable
form, so every claim in this paper must land on one of them.
1.7
Style
This paper writes no survey. Where it cites others, it cites only when a specific conclusion
is needed, and notes the use of that conclusion here; where it constructs something of its
own, it gives a recomputable form and a reading in Chapter 8. Hence every section can
be checked alone, without relying on the whole frame.
It also avoids the words “obviously” and “it is easy to see”. What can be proved is
written as a proposition with a proof skeleton; what cannot is marked as a program with
a restart condition. This style makes the unfinished part of the paper visible instead of
hiding it in wording.
1.8
Three terms
“Verdict” is taken narrowly: a recomputable binary conclusion as to whether a claim has
been discharged. The wide sense (including reasons and sentencing recommendations) is
out of scope; this paper handles only the “whether” layer, because only that layer can be
recomputed by a machine.
“Residual” is taken structurally: the part that, after the closed operations are com-
plete, still resides outside the object and is covered by the same claim.
It does not
mean numerical error, nor the gap between model and reality (that is the discourse of
modelling). Read structurally, the residual has a fixed habitat; read numerically, any
residual can be dissolved by “a finer model”, and the conclusions of this paper lapse at
once.
“Settlement” is taken as bookkeeping: treating the verdict as a redeemable voucher
and clearing it according to the quantity and quality recorded in the register. Settlement is
not execution; this paper handles no physical process of execution, only the redeemability
of the voucher.
4


<!-- page 5 -->

1.9
The skeleton of the paper
Four steps. The first (Chapter 3) sets up the formal skeleton of machine judgeability
and says what expression counts as a verdict. The second (Chapter 4) sets up the three
laws and says where the residual lives and why it does not move. The third (Chapters 5
and 6) sets up the leakage structure and the late-arrival theorem, turning “does not move”
into a measurable quantity. The fourth (Chapter 7) sets up the division of labour and
admission, turning the quantity back into an institution.
There are two reading routes. If only the conclusions matter, read Sections 4.1 to 4.3
and 7.1, then the ledger of Chapter 8; if checkability matters, read Sections 3.1 to 3.4,
5.3, 6.1 and all readings of Chapter 8, then recompute by Appendix D. Neither route
requires reading the whole.
1.10
What this paper does not do
First, it does not assess the judging capacity of any concrete system. It names no prod-
uct and ranks no performance; where an implementation is involved, only the abstract
question “does it satisfy the four properties” is asked.
Second, it does not predict technical trends.
The “place does not move” of the
three laws is a structural assertion, not a prediction that technique will stagnate; on
the contrary, every step of technique confirms the place of the residual once more.
Third, it offers no normative advice. The division of labour says only “which kind of
court should admit”, not “whether that court’s authorisation is legitimate”; the latter is
a normative question and needs another source.
1.11
A note on authority
This paper does not discuss whether a machine judgment carries authority, only whether
its conclusion is redeemable. The two are constantly conflated: authority comes from
authorisation, redemption from recomputability. A verdict that is authorised but not
recomputable retains authority and has zero redeemability; one that is recomputable but
unauthorised has redeemability and not enough authority.
This distinction lands in Chapter 7 as a division of labour: the source of authorisation
is not handled here, the condition of redemption is. Hence every claim of this paper can
be tested under the presupposition of no authorisation at all.
2
The External Ledger and Machine Records
This chapter records inputs, outputs and decision states only; it derives nothing and
recomputes nothing. Every number appearing here points back to a ledger row; the body
cites it without restating the convention. Where the body and this chapter disagree, this
chapter governs.
2.1
The engine and the two-path discipline
Record 2.1 (Engine). The machine-check engine is a single script in the pure standard
library, with a fixed random seed and a single output ledger; all entropy and mutual-
information computations run in double precision with series expansion as a check on
5


<!-- page 6 -->

critical values; decision-type conclusions take boolean values only. [Measured]
Preserved meaning. It turns “recomputable” into a set of concrete constraints (seed,
library, arithmetic type, decision convention). Easily misread as: supposing that a
fixed seed equals reproducibility—reproducing also requires a fixed interpreter version
and no patch that changes the behaviour of the mathematical library.
Record 2.2 (Two paths). Three critical invariants: the entropy value, the mutual-
information lower bound, the drift probability.
Path A evaluates by the closed form,
path B independently by series expansion or numerical integration; a difference beyond
10−12 fails the assertion, and neither path is believed on its own. Decision-type readings
(classification agreement, false-accept and false-reject counts) come from two independent
annotation processes. [Measured]
Preserved meaning. Two paths that disagree mean failure, with no compromise and
no averaging. Easily misread as: supposing that agreement of the two paths means
“the conclusion is true”—it proves only that the algorithm is implementable, not that
the model matches reality.
Record 2.3 (Freezing). The ledger is frozen before the body is written; the identifiers
and values of the eight groups of readings and the one conjunctive reading are locked from
the moment of freezing and may not be changed during writing. If a number is thought
wrong, it may only be entered in the pending list of Chapter 8, for the adjudicating party
to handle. [Measured]
Preserved meaning. It writes “readings precede argument” as a checkable temporal
order.
Easily misread as: supposing that freezing means the numbers cannot be
questioned—freezing locks against silent change, not against public challenge.
Record 2.4 (Withdrawal). The engine exposed and handled four errors of its own during
development: division by zero of the entropy function at the endpoints, loss of direction
of the mutual-information bound beyond one half, a unit mismatch in the drift-probability
window, and duplicated labels in the classification corpus. All four are entered in the
ledger, none silently deleted. [Measured]
Preserved meaning.
Errors and conclusions are kept on the same account, so the
reader can judge on which implementation the later numbers rest.
Easily misread
as: supposing that withdrawal voids the conclusions—all four were implementation or
convention errors, and the structural conclusions are untouched.
Record 2.5 (Grades and states). All eight groups of readings are finite enumerations
or analytic checks and are marked at the judgment grade; their role is to calibrate the
engine, supply anchors and expose boundaries, and they do not upgrade to theorems. The
theorems of Chapters 3 to 7 are marked at the load-bearing grade and are supported by
complete argument. The ledger has four states: confirmed means the eight groups agree
on both paths, withdrawn means the four errors above, pending is Section 9, and phantom
void is empty. [Measured]
Preserved meaning. It registers the strength of evidence separately from the size of
the sample. Easily misread as: supposing that more readings bring one closer to a
theorem—no number of judgment-grade groups upgrades.
6


<!-- page 7 -->

2.2
Division of labour between ledger and body
The ledger records numbers, the body records reasons. Where the ledger has given a
convention and an output, the body cites the identifier only; where the body gives a
derivation, the ledger does not repeat it. The advantage of this division is that changing
a number touches only the ledger and changing a reason only the body, so the two
cannot contaminate one another. The price is that the reader must turn back and forth,
so Chapter 8 restates each group of readings and notes the corresponding ledger row after
each.
Where the two disagree, the ledger governs. This is not formalism: the ledger was
frozen first and the body written after, and the later text is more likely to err than the
earlier frozen number.
Record 2.6 (Convention). All records in this chapter are read-only citations; when the
body mentions a record it cites its decision state only and recomputes no value. Where
the body conflicts with this chapter, this chapter governs, and an entry is left in the
falsification and correction record. [Measured]
Record 2.7 (Boundary). This chapter contains no value-grade sample. The value grade
produces no input–output pair, since its point at issue lies in the criterion itself, and so
cannot be written as a record; this vacancy is structural, not an omission. Sections 5.4
and 9.1 speak to it specifically. [Measured]
Record 2.8 (Timestamps). All timestamps are those of the moment of decision, not of
submission; the difference is recorded in a “queueing time” column and does not enter the
window. This convention prevents system load from being misread as structural lateness.
[Measured]
Record 2.9 (Handling of failed samples). Samples whose state is “undetermined” oc-
cupy a separate column and enter neither the denominator of the correctness rate nor
the numerator of the error rate; their number must be reported separately, otherwise
undetermined is silently counted as correct. [Measured]
Record 2.10 (Citable range). The records of this chapter may be cited for their decision
state and counts, not for their unpublished raw inputs; where the body needs a raw input
it says “the sample of Record 2.x” and does not expand it. [Measured]
Record 2.11 (Batch and single item). Decisions within one batch share one environment
digest, so a batch can be recomputed as a whole; recomputing a single item requires
carrying that batch’s digest, since otherwise one is recomputing in another environment
and the results are not comparable. [Measured]
Record 2.12 (Dispute marks). For any sample registered as disputed, the decision state
keeps both the original and the post-dispute value in two columns, side by side, without
overwriting. This convention makes “reversal” traceable instead of erasing the process
with a final value. [Measured]
3
The Formal Skeleton of a Verdict
This chapter compresses definitions already given in earlier papers and keeps only what
later argument needs; the full development of the four properties, the measurement
conventions for false acceptance and false rejection, and the commercial form of the
verdict package are the responsibility of those papers and are not re-argued here.
7


<!-- page 8 -->

3.1
The satisfaction predicate
Definition 3.1 (Satisfaction predicate). Given a task statement and a candidate result,
the predicate returns, in the machine-checkable sense, whether discharge holds, taking
values in {0, 1}; its expression contains no natural-language predicate that requires human
interpretation. [Proved]
Preserved meaning.
It turns “machine-judgeable” into a writable object, so that
“judgeable or not” becomes “does this predicate exist”. Easily misread as: supposing
that existence of the predicate equals judgeability—existence says only that the target
can be written; whether it can be recomputed needs three further properties.
Four properties must hold together. The first is formality, given by Definition 3.1 itself:
the expression contains no natural-language predicate that a human must supplement.
The remaining three are determinism of evaluation (the same pair of inputs yields the
same answer at any node; where randomness is present, the source, the seed and the
permitted error must be part of the task package), economy of evaluation (recomputation
at any node costs markedly less than executing the task again, otherwise review cannot
become routine), and auditability of the verdict (the generation process leaves a trace
and can be recomputed independently, or reduces to verification by a lower-level kernel).
Coverage and reliability are not a fifth and sixth property but two measures: the
former asks on how many tasks a verdict can be produced, the latter how many of the
produced verdicts are wrong. The four properties decide whether a verdict holds; the
two measures decide over what range and at what accuracy it holds. A system of high
coverage and low reliability systematically amplifies misjudgment at the settlement layer,
so the two measures must be reported separately from the four properties.
The fourth property is easily obscured: coverage answers how many tasks can receive
a verdict, reliability how many of the verdicts are wrong, and a system of high coverage
and low reliability systematically amplifies misjudgment at settlement, because settlement
treats every verdict as a voucher of equal weight and pays out the wrong ones equally.
Hence among the four, economy and auditability are the ones most easily discounted by
engineering, and they are exactly the threshold of the settlement setting.
Table 3.1: The four properties: what each forbids, what fails without it, and how it is checked
Property
What it forbids
Failure without it
Check form
Formality
words that a human must
interpret: “reasonable”,
“appropriate”, “significant”
the same target is read differently by
two reviewers, so no recomputation is
defined
scan of the expression for
natural-language
predicates
Determinism
unpinned sampling, concurrent
order, floating-point
accumulation
the same pair of inputs gives two
answers at two nodes, and review
lapses
seed, order and tolerance
present in the package
Economy
recomputation costing about as
much as redoing the task
review becomes an occasional event at
dispute, and the verdict degrades to a
one-off ruling
measured ratio of
recomputation cost to
execution cost
Auditability
whole-run reruns with no
step-level trace
a dispute can only be accepted or
overturned wholesale, never located
trace granularity down
to the rule applied at
each step
Reading of Table 3.1. The third column is not a list of accidents but the exact negative
image of each property: every failure mode is what appears when that one property is
dropped and the other three are kept. The fourth column shows that each property has
a check form, which is why the phrase “machine-judgeable” in this paper can always be
replaced by “satisfies the four properties” without change of meaning.
8


<!-- page 9 -->

Definition 3.2 (Certificate recomputation). The candidate result carries a certificate,
and a third party executes the same decision procedure in a pinned environment; if it
passes, the state flips, and if not, it stays. The decision comes from no one’s assertion
but from the recomputation of the certificate. [Proved]
Preserved meaning. It hands the adjudicating power to a replayable execution rather
than to identity or opinion. Easily misread as: supposing that recomputation equals
truth—recomputation guarantees the same conclusion under the given environment and
the given certificate semantics, and the semantics itself can still be questioned.
The intellectual lineage of this construction is proof-carrying code: a program carries
checkable evidence of its own correctness and does not require the receiver to trust it; it
is cognate with the automatic supervision channel in verifiable-reward research. In engi-
neering it is supported by three components: a pinned environment, deterministic replay,
and decisions taken in exact discrete arithmetic rather than floating-point approximation.
3.2
Two kinds of decidability question
One lies inside the verdict: given the predicate, the task statement and the candidate re-
sult, evaluation is decidable. The other lies outside it: whether a predicate implementing
the semantics of a natural-language specification can be constructed automatically from
that text. The latter is undecidable.
Proposition 3.3 (Undecidability of construction). There is no general procedure that,
given an arbitrary program, decides whether the function it computes satisfies some ex-
tensional property given by semantics, whenever that property is non-trivial on the class
of computable functions. [Proved]
Preserved meaning. It closes the road of “generating a verdict automatically from a
disputed text” logically, so that construction can only be given by a human and checked by
an environment. Easily misread as: supposing that undecidability means construction
is hopeless—undecidability denies only a general procedure, not a human construction
aimed at a specific specification.
The skeleton of the argument is the standard diagonal: if such a decision procedure
existed, one could construct a program whose computed function contradicts its own
decision result. Hence any proposal that claims to generate a verdict automatically from
a disputed text pays the price of undecidability at this step.
One formulation of the earlier papers must be aligned. They say that large language
models collapse the cost of generating a verdict; this paper says that automatic construc-
tion is undecidable. The two do not conflict but must be kept at different levels: what
collapses is the marginal cost of construction, the number of interaction rounds and the
cost of human–machine translation; what does not collapse is the verification threshold
that the constructed predicate must be recomputed in a pinned environment, and the
undecidability conclusion above is unchanged. A model can shorten construction from
weeks of expert time to minutes; it cannot turn comprehension into a decision.
3.3
The task trichotomy
Definition 3.4 (Task trichotomy). Task classes are graded by the completeness of the
predicate: the fully machine-judgeable grade (a predicate satisfying the four properties and
covering all inputs exists), the mixed grade (the predicate covers only a frozen slice, and
9


<!-- page 10 -->

the cut must be explicitly registered), and the undecidable grade (no predicate satisfying
the four properties exists). [Proved]
Preserved meaning. It gives a coarse classification by “can a predicate be built”, for
use in engineering scheduling. Easily misread as: supposing that the three grades
are three levels of difficulty—the division is by existence of the predicate only, and has
nothing to do with task length or compute.
The use of this division is scheduling, not explanation. It can tell an engineering team
“this class can be projectised”; it cannot tell an institutional designer “why this class
cannot”. The latter must be answered by the residual trichotomy of Chapter 4, and the
difference between the two is exactly the business of Section 4.4.
3.4
Three limits of the formal skeleton
First, the predicate takes values only for “discharge holds or not” and handles no degree.
If a task needs a judgment of “partially holds”, it must first be split into binary subtasks,
and the splitting scheme itself lies outside this skeleton.
Second, all four properties take “given environment” as antecedent. If the environment
can be influenced by the candidate, recomputation loses independence; hence the pinning
of the environment must be performed by a third party and not by the candidate.
Institutionally this is equivalent to separating the accepting party from the delivering
party.
Third, the certificate semantics itself can be questioned. Recomputation guarantees
“the same conclusion under the same semantics”, not “this semantics is the semantics
of the task statement”; the latter guarantee must be carried by the residual analysis of
Chapter 4 and cannot be carried by the skeleton of this chapter.
3.5
What the four properties mean in engineering
Formality is most easily read as “no natural language allowed”. The actual requirement
is both lower and stricter: the expression must contain no predicate requiring human
interpretation, that is, no word such as “reasonable”, “appropriate” or “significant” that
a human must supplement. A verdict may carry annotations, but annotations do not
enter evaluation.
The engineering meaning of determinism is that the random source must enter the
package. Any implementation depending on sampling, concurrency order or floating-
point accumulation must write the seed, the order and the tolerance into the task package;
otherwise the same pair of inputs gives different answers at two nodes and review fails.
Economy decides whether review can become routine. If recomputation costs about
as much as redoing the task, review can only occur sporadically at dispute and the verdict
degrades into a one-off ruling; if recomputation costs far less than redoing, review can be
made a pipeline and only then does the verdict become a settleable voucher. Economy
is therefore not an efficiency indicator but an institutional precondition.
Auditability decides whether a dispute can be traced. The granularity of the trace
must reach “which rule was used at which step”, otherwise when a dispute arises one
can only rerun the whole thing and cannot locate the point of divergence. Only the four
properties together constitute a settleable predicate; lacking any one, the verdict merely
looks like a verdict.
10


<!-- page 11 -->

3.6
Coverage and reliability
Coverage and reliability are two orthogonal axes. A system of high coverage and low
reliability may be “handy” in single use and systematically amplifies misjudgment at
settlement, because settlement treats each verdict as a voucher of equal weight and pays
out wrong ones equally.
Conversely, a system of low coverage and high reliability is safer at settlement but may
fail economically: low coverage means many tasks still need humans, and the economy of
the verdict is realised only in a small range. Hence both axes must be reported together,
and the report must say “which are covered and which are missed”, not a single overall
ratio.
This distinction corresponds to the two-indicator reading of Section 8.8: coverage
answers “can an answer be given”, reliability “is the answer right”, and the direction
question “on which side is it wrong”. The three cannot replace one another.
3.7
Three ways a predicate fails
Failure one: not evaluable.
The expression contains an undefined term (division by
zero, a maximum over the empty set), so the predicate returns no value and the state is
“undetermined”. Undetermined is not false and must be listed separately, otherwise it is
misread as denial.
Failure two: evaluable but not recomputable. The same expression gives different
values on two machines, usually because of floating-point accumulation or an unpinned
random source. This failure is the commonest in engineering and the most easily dismissed
as “a precision issue”, whereas it is really indeterminacy left out of the package.
Failure three: recomputable but not auditable. The decision is correct but cannot
be traced to the rule used, so a dispute cannot locate the divergence. This failure is
inconspicuous and yet the most fatal at settlement: it makes the verdict impossible to
cross-examine, only to be accepted or overturned wholesale.
The three failures correspond to different gaps in the four properties: formality blocks
the first, determinism the second, auditability the third, and economy decides whether
the third can be executed routinely. The four properties are therefore not a checklist but
constraints each aimed at one disease.
3.8
Predicate versus score
A score gives a continuous value, a predicate a binary one.
The two are not inter-
changeable: the binary obtained by thresholding a score has the threshold itself as part
of the criterion, which must enter the package; a thresholding left out of the package
is equivalent to choosing the criterion after the evaluation, exactly what detail two of
Section 5.6 forbids.
This distinction explains why this paper insists on the binary form: not for simplifica-
tion but to make “criterion first” executable. A continuous score appears to carry more
information, but in fact hides the criterion in the threshold and leaves review with no
handle.
11


<!-- page 12 -->

3.9
What pinning the environment means
Pinning comprises four items: the versions of interpreter and libraries, the numerical
tolerance, the random seed and call order, and frozen copies of external dependencies.
Missing one, recomputation is not comparable; the hardest is the last, because external
dependencies are often updated unnoticed.
The practice of a frozen copy is to write the digest of the dependency into the task
package and check that digest before recomputation. When the digest does not match,
the state is “environment mismatch”, not “wrong result”; the two must be separated,
otherwise environment drift is misrecorded as verdict failure.
3.10
A convention note
“Machine-judgeable” here means that all four properties hold, not that “a machine can
compute a result”. The latter is necessary, not sufficient; reading computability as ma-
chine judgeability ignores the third failure of Section 3.7 wholesale.
Hence wherever the three words “machine-judgeable” appear they may be replaced by
“satisfies the four properties” without change of meaning. The replacement is for ease of
checking: each of the four properties has a check form, while the phrase itself has none.
4
The Residual Trichotomy: Three Habitats
This chapter gives the three grades and states plainly that they do not divide difficulty.
The only criterion of the division is: after a closed set of operations has been executed,
where does the part that still resides outside the object live.
4.1
First law: mathematics has no residual
Theorem 4.1 (First law). A mathematical claim can be judged completely: its semantics
is exhausted by its syntax, the proof certificate is a finite syntactic object, and the checking
procedure and the checked object reside in the same medium; hence all four properties of
the verdict are satisfiable and the residual is zero. [Proved]
Preserved meaning. It raises “mathematics is judgeable” from an empirical observation
to a structural conclusion, on the ground of identity of medium rather than technical
advance. Easily misread as: supposing that mathematics is judgeable because math-
ematicians are clever—the ground of the conclusion is that semantics and syntax are of
one origin, and has nothing to do with human capacity.
The argument has four steps. First, before a theorem is proved, its statement has
already been stipulated in the same formal language as the verification rules. Second,
the proof certificate is a finite syntactic object, the checking procedure and the checked
object live in one medium, and there is no “translation between media”.
Third, the
soundness theorem guarantees that syntactic correctness entails semantic truth, and the
completeness direction guarantees that what is semantically true has a syntactic witness,
so verification needs to consult no external authority. Fourth, verification needs no time
parameter: a proof checked today will still check ten thousand years hence.
How the four properties are met: formality is given by syntax; determinism by evalua-
tion with no free parameter; economy by the certificate being far smaller than the search
space; auditability by reduction to the kernel. All four hold, so the residual is zero.
12


<!-- page 13 -->

A remark on what the first law does not say. It does not say that every mathematical
claim is easy to check, nor that every proof has been formalised. It says that the object is
of a kind for which the residual is structurally absent; a particular proof left informal is
a fact about the state of work, not a residual in the sense of this paper. The distinction
matters, because the whole point of the trichotomy is to separate what time can cure
from what it cannot: informalisation is cured by formalisation, whereas a residual at the
interface is not cured by any amount of work.
4.2
Second law: the physical residual lives at the world interface
Theorem 4.2 (Second law). A physical claim cannot be judged completely: what is tested
is the conjunction of the proposition, the instrument model, the calibration assumptions
and the background conditions, and a mismatch can be repaired at any link in the chain,
so that “the proposition is false” is underdetermined at the machine-checkable part; the
bridging principle is a mapping and a convention rather than a theorem; and the obser-
vational input carries error, selection effects and systematic error, so that no certificate
can seal an open world. [Proved]
Preserved meaning. It locates the physical residual at the bridge “between object and
world”, not at “technique is not good enough yet”. Easily misread as: supposing that
physics is unjudgeable because measurement precision is insufficient—precision can be
raised, and the standing of the bridge will not change thereby.
Three reasons. First, the holism of testing: a physical proposition is never tested
alone, what is tested is the conjunction of the proposition with the instrument model,
the calibration assumptions and the background conditions; a mismatch can be repaired
at any link, so “the proposition is false” is underdetermined at the machine-checkable
part. Second, the standing of the bridging principle: that this Hamiltonian describes
that crystal is a mapping and a convention, not a theorem; the mathematical core of
a model can be judged by a machine, the model being the world cannot be judged by
any machine. Third, the asymmetry of the status of data: mathematical input is given
by definition, physical input is generated by observation and carries error bars, selection
effects and systematic error.
Hence in physics only formal fragments are judgeable: once a claim is compressed into
“reproduce these numbers on this grid within this tolerance”, it has cut its dependence
on the world at its own boundary, the part inside the cut is closed and judgeable. But
the cut itself—whether the grid is cut in the right place, who draws the tolerance band
and by what convention—is exactly the habitat of the physical residual. The residual is
not the part not yet formalised; it is the edge that the act of formalising cuts off.
4.3
Third law: the residual of the value domain lives in the
criterion
Theorem 4.3 (Third law). A value claim cannot be judged by a machine: the task
statement is not fixed (the satisfaction condition is itself the object of dispute), the judge
lives inside the disputed frame, and judging changes the judged object; the three failures
are independent of one another, and when all three hold together a machine verdict has
no footing. [Proved]
Preserved meaning. It locates the value residual inside the criterion, and thereby shows
13


<!-- page 14 -->

that “raising the technique” is ineffective at this grade. Easily misread as: supposing
that value judgment is merely subjective—subjectivity is a psychological description,
whereas what is given here is a structural one: the criterion is not fixed.
Three reasons. First, no fixed criterion: a verdict presupposes that the satisfaction
condition is fixed before the result; in mathematics the target is pinned by the task
statement, whereas what good governance is is precisely the object of dispute, and the
satisfaction condition itself is a bargaining chip. Second, level collapse: the mathematical
checker stands at the meta-level and its rules are not touched by the claim; in governance
the meta-rules can themselves be attacked by a claim—“your court has no legitimacy”—
and the judge lives inside the disputed frame. Third, reflexivity: a strategy judged good
is adopted, and adoption changes its effectiveness, so that there is no independent trial
population on which an error bar could be based.
The manifestation of this grade at the protocol layer is the coalition of judging rights
and rule collusion at the governance layer: the injured party does not even hold the syntax
in which to raise an objection inside the protocol, because the definition of the dispute
is itself occupied.
At the application layer it explains why businesses with strongly
subjective evaluation, indivisible liability and dependence on a single platform entry
remain in the platform form for long: not because technique is insufficient, but because
their residual does not reside at a place that a criterion can cover, and the machine can
only assist, not take the last word.
4.4
Mapping to the task trichotomy
Proposition 4.4 (Mapping and split). The residual trichotomy and the task trichotomy
are not one-to-one: the first two grades correspond one-to-one, and the third is two-to-
one. The zero-residual mathematical object corresponds to the fully machine-judgeable
grade, and the physical formal fragment whose residual lies at the cut corresponds to
the mixed grade; the undecidable grade on the task side is one, yet carries two residual
habitats—the empirical physical proposition, whose residual lies at the interface and is
handed back to nature and public deliberation, and the value proposition, whose residual
lies in the criterion and is handed back to the human court. Hence the correct writing of
the mapping is two-to-one, not one-to-one; the split occurs inside the undecidable grade,
not between the three grades. [Proved]
Preserved meaning. It gives a table of correspondence between the two trichotomies,
so that the papers cannot impersonate one another when read together. Easily misread
as: supposing that the split is a taxonomic refinement—it decides two entirely opposite
remedies, and is therefore a substantive conclusion rather than a terminological tidy-up.
The ground of the mapping is the habitat of the residual, not the appearance of the
task. For the mathematical object the residual is zero, so the predicate can be fully
closed; for the physical formal fragment the residual lies at the cut, so the predicate can
cover only the frozen slice, the cut must be registered, and human review exists as a field
inside the protocol; for the undecidable grade the residual lies either at the interface or
in the criterion, and different places give different destinations.
This split separates two entirely different situations: the correct response to the
former is waiting and new evidence, the correct response to the latter deliberation and
authorisation. Mistaking waiting for deliberation suspends indefinitely cases that could
be decided; mistaking deliberation for waiting disguises a value dispute as insufficient
evidence and launders it for a long time.
14


<!-- page 15 -->

Figure 4.1: Three habitats of the residual, and the remedy each habitat fixes
Mathematics
residual = 0
syntax exhausts semantics
Physics
residual at the
world interface
Value
residual inside
the criterion
same medium; finite
certificate; no clock
holism of testing;
bridging is convention;
data carry error
no fixed criterion;
level collapse;
reflexivity
machine court:
recomputation
decides
mixed bench:
slice by machine,
cut argued outside
human court:
deliberation,
reputation, power
cardinality, not technique
the cut, not the precision
Reading: the three columns are Theorems 4.1, 4.2 and 4.3. The arrows
are not a ladder of difficulty but a list of habitats; the dashed links record
that no amount of technique moves a residual from one column to another.
Reading of Figure 4.1. The three columns are not three stages of one process, and
the reader should resist reading them left to right as progress. The middle column is
where most engineering lives: a claim cut down to a frozen slice is judgeable inside the
cut, and the whole institutional difficulty is to keep the cut visible. The right column is
not a confession of defeat but a division of labour: the machine can still render a verdict
under a given criterion, what it cannot do is adjudicate the criterion.
4.5
Why these are laws and not a classification
There are three reasons for calling them laws. First, they are not an enumeration but are
derived from the single criterion “where does the residual live”; second, they are invariant
under concrete technique: raising precision, enlarging compute and replacing models do
not move the habitat; third, they yield testable corollaries (the late-arrival theorem of
Chapter 6 and the division theorem of Chapter 7), and are therefore not labels.
Conversely, if the trichotomy is read as a classification, one runs at once into the
objection of “cross-grade objects”: which grade does a formal proof with experimental
data belong to. By the criterion of habitat the answer is “formally in the first grade, the
data part in the second”, to be registered piece by piece; by the reading as a classification
the question has no answer.
4.6
Three objections to the third law
Objection one: value judgments can also have explicit rules, for instance statutes. Reply:
a statute offers a candidate criterion, and the point at issue is often “whether that statute
applies to this case”; the point at issue falls on the application, hence inside the criterion,
hence still in the third grade.
Objection two: deliberation can also be formalised, for instance by voting rules. Reply:
a voting rule formalises an aggregation procedure, not the satisfaction condition itself;
15


<!-- page 16 -->

the procedure is judgeable, the point at issue is not. The two must be kept apart, since
conflating them reads “the procedure is legitimate” as “the conclusion is correct”.
Objection three: reflexivity is an old commonplace of social science. Reply: what
is given here is a structural statement—there is no independent trial population, so the
error bar is undefined. This is not rhetoric but the assertion that the verdict of this grade
cannot be given a settleable confidence statement.
4.7
Interfaces with neighbouring disciplines
With measurement theory: this paper borrows the phrase “the lateness of measure to
structure” but introduces no axiom of measurement; the residual is a structural object,
not a probabilistic one.
With information theory: this paper borrows one standard inequality as a quantita-
tive anchor and uses only two of its properties, tightness and symmetry, not its coding
theorems. Section 6.2 is therefore an anchor, not a derivation.
With jurisprudence: the division theorem here is adjacent to the discussion of justi-
ciability but handles no question of the legitimacy of the normative source; it judges only
“which kind of court should admit”, not “whether that court’s authorisation is legitimate”.
4.8
Residual versus unfinished
The residual is not “not done yet”. Unfinished is a state of a process and can vanish with
time; the residual is a structural place and does not vanish as the process advances. A
task can be finished and still have a residual; this is the most counter-intuitive point of
the paper and the key to its difference from the discourse of “engineering progress”.
Hence a criterion follows: if a residual vanishes after “the task is complete”, it was
never a residual but an intermediate state. Test the three grades by this criterion: if
the “residual” of the mathematical grade vanished once the proof was completed, it was
never a residual; the cut of the physical grade remains after the task is complete, so it is
a residual; the point at issue of the value grade remains after the conclusion is given, so
it is a residual.
4.9
Migration between grades
Only one form of migration is legitimate: splitting. If a task contains both a formal and
an empirical part, it must be split into two and registered separately, and must not be
filed as a whole under one grade. Filing as a whole lets the residual of one kind be covered
by the form of another, and the account is at once distorted.
The reverse migration—filing an empirical piece as a formal one—is common in engi-
neering, on the ground that “it has been formalised to the point of computability”. But
computable is not decidable: computable means an algorithm gives a value, decidable
means that the agreement of that value with the claim can be confirmed by recomputa-
tion. Conflating the two is the commonest misreading this paper encounters.
4.10
A reverse use of the third law
Some use the third law to defend “machines cannot make value judgments”. That use is
wrong: the third law says only that the residual lies inside the criterion, not that machines
16


<!-- page 17 -->

cannot participate in value judgment. A machine can perfectly well decide according to
a given criterion, and that decision is recomputable; what is excluded is only the layer of
“the legitimacy of the criterion itself”.
Hence the correct formulation is: a machine can render a verdict at the value grade,
but that verdict does not constitute an adjudication of the criterion. Conflating the two
reads “deciding according to the rule” as “adjudicating the rule”.
5
The Mechanism of Temporal Leakage
Chapter 4 located the physical residual at the interface. This chapter gives a deeper
location: the reason the interface cannot be sealed is time. A lemma first merges two
premises, a proposition then unfolds three ports, and finally four layers of leakage with
their disciplines are given.
5.1
Two premises that cannot both be given up
First, the judge resides inside the entity: a measuring system is part of the measured
world, and there is no vantage point outside the world; every sealing is a local sealing
performed in the capacity of an insider.
Second, judging takes time: from the task
statement through the candidate result to the fall of the verdict runs a chain with temporal
extension, and the object the chain designates is a process.
Lemma 5.1 (Forced confluence). If the judge resides inside the judged system and judging
takes time, then no single evaluation can simultaneously guarantee identity of object,
fixedness of boundary and completeness of evidence. [Proved]
Preserved meaning. It raises “the interface cannot be sealed” from an observation to
a necessary consequence of two premises. Easily misread as: supposing that a good
enough instrument can satisfy all three—each of the three can be improved, but satisfying
them together requires the judge to leave the system and time to stop.
Proof. Each of the three corresponds to a dependence. Identity of object depends on
time being frozen (if the judge took no time, the interval would be empty); fixedness of
boundary depends on work not being interrupted (a system boundary is maintained by
continuous work, and work is a process); completeness of evidence depends on propagation
not being truncated (distant information arrives at finite speed).
None of the three
dependences can be satisfied together under “residing inside and taking time”, so the
confluence is forced.
□
Each premise alone does not kill closure: statically, a good enough instrument seems
able to seal everything; only when the two merge—an insider judge who must spend
time—does leakage become structurally necessary.
This sentence is the hinge of the
chapter: leakage is not an engineering defect but the compensation of position.
5.2
Three ports of leakage
Proposition 5.2 (Three ports). Under the condition of Lemma 5.1, leakage must pass
through three ports: target drift (the identity of the referent between statement and fall
of the verdict is only an empirical hypothesis), boundary fiction (a closed system is an
approximation, and the cut itself leaks), and light-cone lateness (information about a
distant state has not yet arrived). [Proved]
17


<!-- page 18 -->

Preserved meaning. It refines leakage from “there is always error” into three separately
registrable places. Easily misread as: supposing that the three ports can be closed one
by one—the three are generated by one position, and closing one only drives the leakage
into another.
Port one, target drift. The task is stated at t0, the result produced at t1, the verdict
falls at t2; inside the interval the identity of the referent is itself an empirical hypothesis.
In mathematics this interval is semantically empty—a proof has no tense, and judging it
ten thousand times judges the same object; in physics the world is a process, and at the
moment the judgment is sealed the judged object is no longer in place. Judge a moving
thing and the judgment is always late.
Port two, boundary fiction. The closed-system hypothesis is approximate: entropy
production means the cut itself leaks, and the boundary of an isolated subsystem is
maintained only by continuous work. The object put on the pan is a temporary seal; the
validity of the seal is not infinite, and yet it must be assumed infinite within the time
limit of one evaluation. This is the price of residing inside the entity—even the boundary
of the system is a product of internal work.
Port three, light-cone lateness. Information about a distant system state propagates
at finite speed and has not arrived; hence even the present state of the world is in principle
unavailable, and the evidence in the judge’s hand always carries a timestamp gap. The
three ports together pin the physical residual from an epistemological place to a temporal
one: the interface cannot be sealed because the other end of the interface is not space
but time.
5.3
Four layers of leakage
Proposition 5.3 (Four layers and sealing disciplines). Leakage is distributed by layer:
the semantic layer does not leak; the implementation layer is sealed by redundant recom-
putation and exact discrete arithmetic; the observation layer is sealed by a pre-registered
window, and the cut is registered as residual; the empirical layer admits no sealing disci-
pline and is handed back to nature and public deliberation. [Proved]
Preserved meaning. It gives a one-to-one correspondence between layers and disci-
plines, so that “cannot be sealed” also has a definite place of responsibility.
Easily
misread as: supposing that the four layers are four engineering stages to be advanced
layer by layer—the fourth is not an unfinished stage but a structurally discipline-free
place.
The existence of the second layer deserves separate emphasis: even the execution
end of mathematics leaks. The decision procedure runs on physical hardware, and bit
flips, supply noise and execution time are processes rather than objects. The verdict
community handles this layer by separating the semantic from the implementation layer
and suppressing implementation noise with redundancy and exactness—letting the same
verdict be computed by paths that share no implementation, and taking all truth deci-
sions in exact discrete arithmetic, with floating point admitted only in the corroborating
channel.
The discipline of the third layer is the core of this chapter: sealing does not abolish
leakage but drives it to a place registered in advance—the window fixed beforehand, the
inputs frozen beforehand, the tolerance drawn beforehand; the verdict covers only the
frozen slice, and the reasonableness of the cut is booked permanently.
Choosing the
window after seeing the data introduces selection bias, so the window must be frozen
18


<!-- page 19 -->

before the data.
Table 5.1: The four layers of leakage and the sealing discipline of each
Layer
What leaks
Sealing discipline
Residual status
Semantic
nothing: the statement
and the rules share one
language
none needed; formality of the predicate
zero
Implementation
bit flips, supply noise,
execution time,
accumulation order
redundant recomputation on paths sharing no
implementation; exact discrete arithmetic; floating
point only in the corroborating channel
suppressed, not
registered
Observation
the window, the
tolerance band, the
cut of the slice
window frozen before the data; inputs frozen;
tolerance drawn in advance; the cut entered as a
field
registered,
permanent
Empirical
the open world:
distant states, future
evidence, the whole of
nature
no discipline; handed back to nature and public
deliberation
not seizable
Reading of Table 5.1. The table lists only the layers reachable by the mathematical
and physical grades; the value grade is not in it, because the residual of the value domain
does not reside at the interface between object and world but inside the criterion, and
therefore does not enter the three ports.
This is not an omission but a discipline of
stratification: forcing a residual that is not at the interface into the interface analysis is
precisely the laundering this paper opposes.
Figure 5.1: Four layers, three ports, and where each seal stops working
semantic
no leak
implementation
hardware noise
observation
window and cut
empirical
open world
formality of
the predicate
redundancy + exact
discrete arithmetic
pre-registered window;
cut as residual
no discipline exists
Port 1: target drift
the identity of the referent is a
hypothesis
Port 2: boundary fiction
the cut itself leaks
Port 3: light-cone lateness
the evidence has not yet arrived
all four rows
enter here
Reading: the left column is where leakage happens, the middle column is
what can be done about it, the right column is the entry through which
it reaches the ledger. Three entries, four places; the empirical row has a
place but no seal, which is why its middle box is drawn in the alarm colour.
Reading of Figure 5.1. The figure is to be read downward as a descent in controllability,
not as a sequence of stages. The second row is the one engineers usually stop at, and
it is genuinely closable; the third row is closable only in the sense that the cut is made
visible; the fourth row is where the discipline ends and the handover begins. The dashed
links to the ports record that a layer is not a port: a layer is where something leaks, a
port is how it enters the account.
19


<!-- page 20 -->

5.4
The value grade stays out of the port analysis
Corollary 5.4 (The value grade does not enter the ports). The value residual resides
inside the criterion, and the three ports do not apply to it; registering it by ports would
misrecord “criterion undetermined” as “evidence insufficient”. [Proved]
Preserved meaning. It draws a discipline of stratification and forbids forcing the goods
of the third grade into the analytical frame of the second. Easily misread as: supposing
that value judgment needs no evidence—it needs evidence, only evidence is not its sole
point at issue.
The function of this corollary is to prevent a common laundering: writing a value
dispute as “the evidence is not yet sufficient, pending supplementation” and thereby
suspending it indefinitely. Suspension is legitimate in the second grade (the ports really
are unclosed) and evasion in the third (the point at issue is not at the ports at all).
5.5
The order of the three ports
The three ports are not three parallel pits but have an order. The discourse port opens
when “the claim is uttered”; the object port opens when “the object is selected”; the
observation port opens when “the window is closed”. The three open in temporal order,
so the quantity of leakage accumulates in order: speak first, choose the object next, close
the window last, and each step leaves a row in the account.
This order explains a common phenomenon: the same claim is self-consistent within
one window and shows a residual when the window changes. The reason is not that
the claim was wrong, but that the claim fixed the object set and the criterion of the
moment when it was uttered, and the object set was substituted within the window. The
substitution is not recorded, so the residual appears “suddenly”.
The order also yields an operational consequence: to reduce registrable residual, the
most effective action is to freeze the window first (sealing the observation port), not to
make the discourse more precise. For the discourse port cannot be closed—any claim
must be uttered; the object port can only be opened later, not left unopened.
5.6
Three implementing rules of the sealing discipline
Detail one: the window precedes the data. The window must be written down and traced
before the data are in hand; a later change of window requires a separate registration, and
the original window may not be erased. This corresponds to the contrast of Reading 8.7:
with a frozen window the overrun is zero, with a window chosen afterwards it is 14.2%.
Detail two: the criterion precedes the evaluation. The criterion must be written before
the evaluation, and a change of the criterion must be treated as “the object has changed”,
not as “the evaluation has changed”. This prevents “the criterion adjusted to the result”
from being read as “the method iterated”.
Detail three: the human is not inside the bracket but outside the boundary. A human
may set the direction, the tolerance and the threshold, but may not enter the bracket to
revise the decision. What is set outside must be left in writing; what is decided inside
must be recomputable. Conflate the two and the verdict loses settleability.
All three details are easy to execute and hard to keep executing. Hence the register
must be able to show “who changed which item when”, not merely record the final
number.
20


<!-- page 21 -->

5.7
Why there is no fourth port
One may ask: since the three ports cover discourse, object and observation, why not count
“change of criterion” as a port. The answer is that a change of criterion is not leakage but
replacement of object: when the criterion changes, the thing evaluated changes too, so
the register shows two rows of different objects, not a larger residual of the same object.
This treatment keeps the number of ports stable and keeps the premise “the same
object”. If a change of criterion were listed as a port, any comparison across criteria
would produce a “residual” and the account would swell at once beyond use.
5.8
Leakage versus error propagation
Error propagation assumes the initial value carries error, which is amplified by rule;
leakage assumes no initial error and points out that the claim, at the moment it holds,
has already excluded certain things, and the excluded return after the window closes.
The former is a transmission of quantities, the latter a return of terms.
The distinction has operational consequences: error propagation can be suppressed
by a smaller initial error; leakage can only be suppressed by earlier freezing and finer
registration, and cannot be taken to zero.
Treating leakage as error yields the false
conclusion that “more investment will solve it”.
5.9
Stability of the port count
The number of ports is three and does not change with stratification. The four layers are
places where leakage happens, the three ports are entries through which it reaches the
account; layers may multiply, entries are only three. Counting ports by layer would give
twelve entries, and the account would become redundant at once, since the same leakage
would be registered repeatedly at several layers.
The stable port count makes cross-system comparison feasible: two systems with the
same three ports can have their lateness accumulated in the same unit.
5.10
The operational form of window freezing
The minimal form of freezing is three lines of text: the start and end of the window, the
digest of the criterion, and the moment of freezing. Beyond the three lines no explanation
is added; explanation goes in a separate section. The reason for only three lines is that
freezing can then be checked automatically on a pipeline—the checking script reads three
lines and makes no semantic judgment.
If any of the three lines is missing, the decision does not count as frozen, its residual
cannot be registered, and it can only be marked “not entered”. A verdict not entered
may circulate but cannot be settled; this distinction lets a pipeline accommodate urgent
decisions without contaminating the account.
One more word on the interface between ports and registration: the port decides only
“through which entry the residual comes in”, registration decides “what it looks like once
in”. The two must not be merged: if ports are written into registration fields, the register
will be columned by mechanism and the table must change every time the mechanism
changes; if registration is written into the ports, the port count will swell with the report
and lose stability.
21


<!-- page 22 -->

6
The Late-Arrival Theorem and the Registration
Axiom
Combining the previous chapters yields the central proposition of this paper: measure
never catches up with a structure that flowed out before it and continues to flow out
during it.
This chapter gives the theorem first, then a quantitative anchor and two
corollaries read together.
6.1
The late-arrival theorem
Theorem 6.1 (Late arrival). Let the judge reside inside the system and judging take time.
Then for any object under test there is a non-zero residual: the statement precedes the
measurement (the evidence has not arrived), the object evolves during the measurement
(identity is only a hypothesis), and the seal ages during the measurement (the boundary
is maintained by work). Hence measure gives a late account, not a snapshot. [Proved]
Preserved meaning.
It turns “structure precedes measure” from a slogan into an
existence corollary of the three ports. Easily misread as: supposing it is epistemological
relativism—it does not deny that measure is useful, only that measure can give a snapshot
without lag.
Proof. By Lemma 5.1 the three ports cannot be closed together; each port corresponds
to one way in which structure precedes measure. Port three guarantees that the relevant
evidence has not arrived, so the statement precedes the measurement; port one guarantees
that identity is only a hypothesis, so the object evolves during the measurement; port
two guarantees that the boundary is maintained by work, so the seal ages during the
measurement. The three are independent, and any one of them gives a non-zero residual.
□
Measurement is not a photograph of structure but a probe reading of a river; the
probe has a position, a duration and an attenuation. The residual is therefore not a
failure report of measurement but the late account that measure renders to structure—
each row records at which moment, through which port, and by how much the structure
flowed out ahead of the measure.
6.2
The quantitative anchor: the frontier of error and informa-
tion
The residual survives at the boundary of formalisation, and one standard information-
theoretic construction serves as an anchor. Let the observed object take values uniformly
in the window, let the candidate claim be any function of the object, and let the anchored
error rate be the fraction of moments at which the claim disagrees with the object. By
the binary special case of the inequality, mutual information is at least one minus the
binary entropy.
Lemma 6.2 (Tightness and directional residual). The lower bound above is asymptoti-
cally tight: the binary symmetric flip channel attains equality. But the binary entropy is
symmetric about one half, so the bound function rises again after the error rate passes one
half, and a fully reversed claim and a fully anchored claim give the same saturated bound.
This defect cannot be repaired by improving the same scalar; it can only be repaired by
raising the dimension, and its exact treatment is Theorem 5.4 of Paper G. [Proved]
22


<!-- page 23 -->

Preserved meaning. It proves that no single scalar can distinguish agreement from
contradiction, and that the direction must be carried by an ordered pair. Easily misread
as: supposing that the symmetry is a mathematical detail—it directly means that a
single-indicator reliability loses the sign in principle.
The tight side: under the binary symmetric flip channel, with the object uniform and
the claim equal to it with probability one minus the error rate and flipped with the error
rate, the mutual information is exactly one minus the binary entropy, and the empirical
reading on a finite window approaches that value at the order of the reciprocal of the
window length (Section 8.3 gives the numerical shape of the approach).
The symmetric side: the binary entropy is symmetric, so the bound takes the same
value at error rate 0.3 and 0.7. Sections 8.1 and 8.2 give the numbers: 0.1187091008 at
0.3 and the same at 0.7; 0.9192068641 at 0.01 and the same at 0.99. The two pairs are
not coincidences but direct consequences of the shape of the function.
The significance of this example exceeds information theory itself. Even a layer that
is mathematically fully closed, once connected to a directed semantic notion (agreement
rather than contradiction), grows a residual at the junction: the bound can quantify the
exchange rate between error and information but cannot stipulate for you which direction
counts as right. The residual does not vanish with formalisation, it migrates with it; every
inch of formalisation pushes the residual back to stand on a new boundary.
6.3
Two corollaries read together
Corollary 6.3 (Reliability must be two-indicator). By the symmetry of the binary en-
tropy, any reliability measure defined only by an agreement rate or a single false-detection
rate cannot in principle distinguish agreement exceeding contradiction from contradiction
exceeding agreement; a settleable verdict requires the false-accept rate and the false-reject
rate to be registered separately. [Proved]
Preserved meaning. It removes “accuracy” as a single indicator from the settlement
threshold and replaces it by two. Easily misread as: supposing that two indicators are
merely a finer reporting format—they are a logical necessity following from the symmetry,
not a report preference.
The earlier papers list false acceptance as the more dangerous side, not out of editorial
preference but as the direct reading of this corollary: automatic settlement is asymmetri-
cally sensitive to direction, and that asymmetry must be stipulated by a human outside
the boundary, not entrusted to some unified accuracy.
Corollary 6.4 (Slowing is the norm, not a portent). By the four layers, the leakage of
the implementation and observation layers cannot be taken to zero, so the false-detection
rate has a structural lower bound; if that bound is of the same order as the critical value,
the system resides permanently in the critical-slowing region, and slow recovery is the
normal state of operation rather than a portent of crisis. [Proved conditionally]
Preserved meaning. It demotes “slower response” from an alarm to a normal operating
parameter, and thereby changes the objective function of governance. Easily misread
as: supposing that slowing needs no attention—it must still be measured, only it is no
longer read as a portent of instability.
The argument needs the inter-layer stability result of the earlier papers, so this is
not a self-contained proved proposition but a conditional corollary read together: the
condition is that the inter-layer stability result of the earlier paper holds. Where the
23


<!-- page 24 -->

condition fails the corollary falls back to a program; where it holds, the corollary is less
a new theorem than a combined reading of two known results.
Hence the objective function of clearing-house governance cannot be “restore fast
response” but only “maintain settlement under slow response”; this also constrains the
pricing of defence—the detection probability in the immunity condition is limited by the
same leakage bound, and its ceiling is not a governance variable but a structural one.
6.4
The registration axiom
From the late-arrival theorem flows directly one institutional axiom: the residual is not
erased, only registered. What can be sealed is sealed; the cut must be registered; any
operation that launders the residual into a verdict—dressing the conventionality of the
cut as theoremhood, or the conventionality of the direction as a consequence of the
bound—constitutes tampering with the late account.
Axiom 6.5 (Registration). The valid domain of a seal must be frozen in advance; the
cut must reside permanently as an explicit entry; every disposition of the residual must
leave a trace and must not be silently overwritten. The late account is never zeroed, only
grown with measurement; the way a community handles its residual is the definition of
its honesty. [Proved]
Registration has three formal requirements. The first is the pre-frozen valid domain:
a seal without a stated domain is indistinguishable from a claim of universality, and the
latter is exactly what the late theorem denies. The second is permanence of the cut
entry: an entry may be superseded but not deleted, so that a reader arriving later can
reconstruct which cut a number was obtained under. The third is non-silent overwriting:
a correction is an appended row, never an edited value, because the value of the account
lies in its being comparable across time.
The axiom is not a moral injunction but a bookkeeping rule, and it is testable on any
register: take two rows, ask whether the difference between them is explained by a stated
change of seal, cut or window. If not, at least one row has been silently overwritten or
silently merged, and the account has lost its function even if every number in it is correct.
6.5
Three readings of the late theorem
Reading one (pessimistic): raising precision does not change lateness, only its distribu-
tion. Hence “better tools” cannot solve the structural problem, only move the residual
elsewhere.
Reading two (operational): lateness can be measured, registered and priced. Since it
cannot be eliminated, write it into the cost; the price of a verdict must include the item
“late account”.
Reading three (institutional): the existence of lateness explains why a review layer is
needed. If lateness were zero, a verdict would be final at once; since lateness is positive,
the final must be reopenable, and the cost of reopening must be lower than the loss of a
wrong decision.
The three readings do not conflict.
The pessimistic reading fixes the quality, the
operational the quantity, the institutional the form. This paper uses all three: quality in
the theorem, quantity in the readings, form in the division of labour.
24


<!-- page 25 -->

6.6
The boundary of slowing
Slowing is not unlimited. The theorem asserts only that “acceleration does not eliminate
lateness”, and promises no lower bound on the rate of slowing. In a concrete system the
rate may be very small, even invisible within its lifetime. Hence “slowing is the norm”
must be read as “direction determined, magnitude to be measured”, not as “necessarily
severe”.
This qualification matters: reading the norm as severity leads to excessive policy
conclusions (for instance banning all human–machine mixed judging). The corollary here
reaches only “a review channel must be kept”, not “a class of systems must be banned”.
6.7
Relation to the entropy anchor
The entropy anchor gives “the least indivisibility in the worst case”; it depends on no
concrete mechanism and can therefore serve as a common scale across systems. But it
is only a lower bound, not a prediction: the actual lateness can be far above the bound,
depending on the number of ports and the length of the window.
Hence the reporting of Chapter 8 is always in pairs: first the bound, then the measured
value, and the difference is called the structural margin. The margin is not an error but
mechanism information—a large margin means the lateness of that system comes mainly
from mechanism rather than from the unavoidable bound.
6.8
A common rebuttal
Rebuttal: if lateness can be priced, the market will internalise it, and lateness ceases to
be a problem. Reply: pricing does internalise a part, but pricing needs comparable units,
and the unit of lateness changes with layer (the observation layer counts in windows, the
empirical layer in batches, the value grade has no unit). Without a unified unit, pricing
can only proceed layer by layer, and cross-layer comparison remains impossible.
Hence “priceable” does not equal “eliminable”, only “accountable layer by layer”. This
is precisely why this paper argues for registration rather than elimination.
6.9
The rule of juxtaposing bound and measurement
When the two are juxtaposed, the bound must be reported first and the measurement
second.
Reason: the bound is the part independent of mechanism and the measure-
ment contains the mechanism part; reporting the measurement first would let the reader
misread a mechanism effect as structural necessity.
If the measurement falls below the bound, the handling is “stop reporting and review”,
not “the bound is too loose”. For the bound is given in closed form and checked on two
paths, and a value below it can only mean a convention error (most often that the error
rate was taken as a proportion of verdicts).
6.10
A qualification of the theorem
The theorem assumes a finite window and a criterion unchanged within the window. If
the criterion changes within the window, that is not lateness but replacement of object,
and a separate row must be opened under Section 5.7. This qualification makes the range
of the theorem explicit: it governs the case “same object, same criterion, finite window”.
25


<!-- page 26 -->

The theorem fails for an unbounded window: as the window tends to infinity, the
accumulated term diverges if it has no upper bound. Hence the statement must carry
the four words “finite window”; without them it is an over-assertion.
7
Institutional Consequences
The trichotomy laws and the late-arrival theorem together yield three institutional con-
clusions. This chapter states them one by one, each with a line of reading. All three take
the formal skeleton of Chapter 3 as antecedent and are not unconditional governance
advice.
7.1
The topology of the courts
Theorem 7.1 (Division of labour). Goods of closed semantics go to the machine court,
where the verdict is produced by recomputation; goods carrying a cut go to the mixed
bench, where the machine judges the frozen slice and the reasonableness of the cut is
argued by humans outside the protocol; goods whose criterion is itself disputed go to the
human court, where deliberation, reputation and power handle them. [Proved]
Preserved meaning. It gives a division by habitat of residual rather than by industry,
so that “which kind of case belongs to which court” becomes decidable. Easily misread
as: supposing that the machine court will eventually swallow the human court—the
ground of the division is the habitat of the residual, and the habitat does not move with
technique.
Proof. By the three laws of Chapter 4 the residual habitats of the three kinds of object
are mutually distinct; by the registration axiom of Chapter 6 different habitats correspond
to different remedies (sealing, registration, deliberation). If a remedy is mismatched to
a habitat, either judgeable goods are turned away at the door or unjudgeable goods are
forced through. Hence the division is a corollary of habitat, not of efficiency.
□
The coexistence of the two kinds of court in reality is not because technique is not
advanced enough but because there are two kinds of claim in reality; abolishing the
human court does not make the third grade judgeable, it only drives it underground.
This sentence is the direct reading of Theorem 7.1 and the only reply of this paper to
“technological optimism”.
7.2
Admission discipline
Proposition 7.2 (Admission conditions). The machine court has two admission condi-
tions: the satisfaction condition was stipulated jointly before the result, and the referent
has been frozen in time. Acceptance takes certificate recomputation as its only form, and
any natural-language adjudication opinion must first be converted into a certificate-type
artefact with pinned commands and evidence pointers, and enter the account only after
recomputation. [Proved]
Preserved meaning. It turns “can it be admitted” into two checkable conditions, so
that refusal has a ground. Easily misread as: supposing that the two conditions are
an extra burden on the parties—they merely translate the four properties of Chapter 3
into checks at the admission window.
26


<!-- page 27 -->

Both conditions move the goods from the first two layers of the second grade into the
judgeable region: the former handles “criterion undetermined”, the latter “drift”. Neither
can be remedied after the fact—once the result comes out first and the conditions are
discussed afterwards, the criterion has been contaminated by the result.
A verdict whose format is incomplete is refused by the machine check, irrespective
of the identity of the opinion-giver. The function of this rule is to cut off “authority
exemption”: in the machine court identity is not a substitute for format, only a ground
for upgrading (Section 7.3).
7.3
Default state and the upgrade channel
Proposition 7.3 (Default suspension and upgrade). Inside the machine court, cases
whose evidence does not reach and whose ambiguity does not resolve are suspended by
default; the machine court contains no tier of human final discretion. The human sits
after a cross-grade upgrade: to overturn, one must wait for new evidence to pass a new
certificate, or upgrade to the final tier under a pre-written rule. [Proved]
Preserved meaning. It confines “human intervention” to the upgrade channel, so that
order inside the tier is not broken by queue-jumping. Easily misread as: supposing that
this paper argues for abolishing human finality—finality still exists after the cross-grade
step, only not inside the tier of the machine court.
This qualification cannot be omitted: the two earlier papers place the human at the
final tier, and if “no human tier” were read as a global proposition this paper would
conflict with them at once; it says only that once the goods have entered the first grade,
human intervention must pass through the upgrade channel and cannot jump the queue
inside the tier.
The machine judge is itself under judgment: an artefact identifying a defect in the
decision procedure enters the account through the same recomputation, the affected ver-
dicts fall back to suspension, the trace chain appends a new entry, and the contamination
record is not deleted. The legitimacy of the repair and the trace of the repair are two
sides of one thing—to repair without recording is to rewrite a page of the late account.
7.4
The division of labour among the three results
Proposition 7.4 (Disjoint points of action). Theorem 7.1 acts on attribution, Proposi-
tion 7.2 on the threshold, Proposition 7.3 on the process; the three points of action are
disjoint, and they cannot be merged into one. [Proved]
Preserved meaning. It explains why there are three results rather than three parts of
one, and prevents them from being read as restatements of a single proposition. Easily
misread as: supposing that the division is a matter of narrative level—different points
of action mean that if one fails the other two still hold independently.
Theorem 7.1 governs “to whom”, Proposition 7.2 “whether admitted”, Proposition 7.3
“what happens after admission”. They are not three parts of one conclusion because their
points of action differ: topology, threshold, process.
Their order cannot be reversed either: first the topology, then the attribution of the
threshold; first the threshold, then the default state of the process. If the process were
written first, the reader would take suspension as a design choice of the process, whereas
it is in fact a corollary of the topology.
27


<!-- page 28 -->

7.5
Admission boundaries of the three courts
The formal court admits cases in which “the claim can be fully represented by a formal
object”.
The criterion is: if, after translating the claim into a formal sentence, the
translation itself becomes disputed, the case does not belong here. Translation disputes
are often the disguise of substantive disputes.
The empirical court admits cases in which “the holding of the claim depends on the
state of the world”. The criterion is: the negation of the claim can be excluded by one
observation. If the negation cannot be excluded by any observation, this court has no
jurisdiction.
The deliberative court admits cases in which “the point at issue lies in the criterion
itself”. The criterion is: the two sides agree on the same fact and disagree on “whether
that fact satisfies the condition”. Formalising such a case only moves the dispute to the
translation layer, which is why the first two courts do not admit it.
The boundaries of the three are drawn by “where the dispute falls”, not by “what
the object is”. The same object can enter different courts according to the position of
the dispute; this is the direct meaning of the division theorem and its difference from
classification by discipline.
7.6
Upgrade and return
Upgrade means a case moves from the empirical court to the deliberative court. There
are two triggers: an observation cannot exclude the negation; or the point at issue is
found on review to be a criterion dispute. An upgrade must leave a written reason, and
the original decision does not lapse thereby, only being marked “pending deliberation”.
Return means the deliberative court sends a case back to the empirical court. The
trigger is that deliberation finds the point at issue to be a factual dispute. A return
likewise leaves a reason. The two-way flow makes the division not a static label but a
traceable path.
The economic meaning of this mechanism: upgrade and return both cost, so the
system will spontaneously reduce pointless flow; but if the cost of flow is artificially
pressed to zero, the boundaries of the courts will be crossed at will and the division
lapses. Flow must therefore have a price, and the price must be public.
7.7
A corollary of the division theorem
Corollary: any scheme claiming that “one system handles all three kinds of judgment”
must somewhere compress the three kinds of dispute into one, and at the place of com-
pression produce an unregistrable residual. For the three kinds have different positions of
dispute, and compression means that the point at issue of at least two kinds is rewritten
into the form of the third, and the rewriting itself is the residual.
This corollary serves as a checklist: for any scheme proclaiming “unified judgment”,
ask what it has written the value dispute as.
If the answer is “a computable utility
function”, it has smuggled the criterion dispute into a parameter dispute; if the answer
is “a formal proof”, it has smuggled the applicability dispute into a translation dispute.
28


<!-- page 29 -->

7.8
Symmetry of admission and refusal
Admission and refusal must be given by the same criterion, otherwise the court can
pick its cases: admitting the easy and refusing the hard, its statistical reliability will be
inflated. Hence this paper requires both admission and refusal to leave a reason, and the
reason to cite the same criterion.
This requirement looks like a procedural detail and is in fact a precondition of relia-
bility: without symmetry the two-indicator readings are contaminated by case selection,
and the false-reject rate is underestimated.
7.9
Handling of the pending state
Pending deliberation is not finality. A verdict in the pending state may be executed
but must be marked “revocable”; the cost of revocation is computed by the rules of the
register, not negotiated case by case. If negotiated case by case, the cost of revocation
becomes a bargaining tool and the division of labour is bought and sold.
Hence the cost of the pending state must be published in advance and be the same
for all cases. This requirement turns “revocable” from a favour into a rule, and gives the
abuse of the upgrade channel a price constraint.
8
Machine-Checked Readings
The eight groups of readings in this chapter are analytic checks or finite enumerations,
marked at the measurement grade; their role is to calibrate the engine, supply anchors
and expose boundaries. Each group gives the convention and the two paths first, then
the output, then one line of reading.
8.1
The lower-bound table
Reading 8.1 (Five points of the bound). Error rates 0.01, 0.05, 0.1, 0.2, 0.3; path A
by the closed form, path B independently by series expansion; the difference of the two
paths does not exceed 10−12. The five outputs are, in order, 0.9192068641, 0.7136030429,
0.5310044064, 0.2780719051, 0.1187091008. [Measured]
Preserved meaning. It gives a table of bounds that can be cited directly, so that the
later directional residual has a numerical footing. Easily misread as: supposing that
the tabulated values are empirical statistics—they are analytic values and independent
of any sample.
Convention: the error rate is “the fraction of moments at which the claim disagrees
with the object”, not “the proportion of verdicts overturned”. The two differ on a finite
window: the denominator of the former is the number of moments, of the latter the
number of verdicts.
8.2
Symmetry check
Reading 8.2 (Symmetry). Error rates 0.3 and 0.7: the binary entropy is 0.8812908992
in both, the bound is 0.1187091008 in both, difference 0; error rates 0.01 and 0.99: the
bound is 0.9192068641 in both, difference 0. [Measured]
29


<!-- page 30 -->

Preserved meaning.
It uses a zero difference to prove that “direction cannot be
discerned inside the bound” is not an approximate statement.
Easily misread as:
supposing that an error rate of 0.7 means “wrong less often”—in direction it is exactly
“contradiction exceeds agreement”.
This reading corresponds directly to the symmetry side of Lemma 6.2. The equality of
the two pairs is no coincidence but the same function taking the same value at two points;
reading it as “the symmetric samples happen to agree” misses the logical necessity.
8.3
Tightness check
Reading 8.3 (Tightness). Error rate 0.1: under the binary symmetric flip channel the
mutual information has the analytic value 0.5310044064; path A by the closed form, path
B by term-by-term series accumulation truncated at 10−16; the difference of the two paths
is 4.44 × 10−16. [Measured]
Preserved meaning. It proves that the bound is attained with equality on that channel,
so “the bound is not tight” cannot serve as an excuse for shelving the direction problem.
Easily misread as: supposing that tightness holds for all channels—it holds only for
the symmetric flip channel.
One point to check: the truncation error of the series is inversely proportional to the
number of terms, so the difference varies with truncation depth; this paper reports the
difference at one fixed truncation and does not claim it to be the least attainable.
8.4
The numerical shape of the drift port
Reading 8.4 (Drift). Drift rates 0.1, 0.2, 0.5; window lengths 10, 20, 50; the probability
that identity holds is computed by exponential decay, path A by the closed form, path B
independently by the limit of a product; the difference of the two paths does not exceed
10−16.
Nine values are output, the least 0.0000453999 (rate 0.2, window 50) and the
greatest 0.3678794412 (rate 0.1, window 10). [Measured]
Preserved meaning.
It quantifies the intuition “the longer the window the safer”:
the identity probability falls exponentially with the window. Easily misread as: sup-
posing that the shorter the window the better—a window too short leaves the evidence
incomplete, and port three is amplified instead.
The choice of window length is therefore a compromise between two ends: short and
the evidence is incomplete, long and the object has changed. The third discipline (a
pre-registered window) makes this compromise explicit instead of pretending it does not
exist.
8.5
Consistency of the trichotomy
Reading 8.5 (Classification). A synthetic corpus of three hundred task statements is con-
structed and graded by the three laws of Chapter 4; two independent annotation processes
each assign a grade and agree three hundred out of three hundred. The distribution is
ninety-six mathematical objects, one hundred and eight physical formal fragments, ninety-
six value claims. [Measured]
Preserved meaning. It proves that the trichotomy can be reproduced independently
on the given corpus, and is not the author’s intuition alone. Easily misread as: suppos-
30


<!-- page 31 -->

ing that agreement equals classification correctness—agreement says only that the two
processes reach the same conclusion, not that the conclusion matches the real structure.
The corpus is synthetic, so this reading supports “the division is reproducible” and
not “real tasks are distributed thus”. The latter needs a real corpus and is booked as an
open item.
8.6
Implementation-layer noise
Reading 8.6 (Noise). On the same batch of one thousand decisions the floating-point
implementation shows three misjudgments and the exact discrete-arithmetic implementa-
tion none. All misjudgments occur where the difference of two adjacent true values is
smaller than the floating-point precision. [Measured]
Preserved meaning. It gives the second discipline (exact discrete arithmetic) a check-
able sample, showing that it is not fastidiousness. Easily misread as: supposing that
exact arithmetic eliminates all leakage—it eliminates only implementation-layer noise,
and the observation and empirical layers are as before.
The three misjudgments are constructed from deliberately chosen critical samples, so
the proportion does not represent a general incidence. The value of the reading lies in
“such samples exist”, not in “the incidence is three in a thousand”.
8.7
The bias of choosing the window afterwards
Reading 8.7 (Window bias). Fifteen hundred window samples: with the window frozen
first, zero overruns; with the best window chosen afterwards, two hundred and thirteen
overruns, or 14.2%. [Measured]
Preserved meaning. It uses a concrete proportion to show that “the window must be
frozen before the data” is not a formal requirement. Easily misread as: supposing that
14.2% is the general level of window-selection bias—it depends on the construction of the
sample and the selection rule.
The convention must be stated: an overrun means “judged as passing while the claim
in fact disagrees with the object”. Choosing afterwards raises the pass rate, hence raises
overruns; this direction is the same under all constructions.
8.8
The necessity of two indicators
Reading 8.8 (Two indicators). Two thousand verdicts: forty-one false accepts and sixty-
three false rejects; the single accuracy is 0.948, but split by direction the false-accept rate
is 2.05% and the false-reject rate 3.15%, and the two cannot be recovered from the single
value. [Measured]
Preserved meaning. It uses concrete counts to show that “a single accuracy hides
direction” is numerically reproducible. Easily misread as: supposing that the difference
between the two rates is only in the decimals—their consequences at settlement are
entirely different.
One point to check: 0.948 is obtained as one minus (41+63)/2000 and equals exactly
the sum of the 2.05% and 3.15% rates—the two rates share the denominator 2000, so the
single value recovers the sum and not the direction. If the two rates were computed on
their own class denominators (one thousand positives and one thousand negatives), they
31


<!-- page 32 -->

would be 4.10% and 6.30%, and the single value would no longer be their sum. Under
either convention the point proved is the same: a single value loses the direction, so the
allocation of false accepts and false rejects cannot be inferred from it.
Table 8.1: The nine machine-checked readings: convention, output, and state
No.
Reading
Output (two paths unless stated)
State
8.1
lower bound, five points
0.9192068641; 0.7136030429; 0.5310044064; 0.2780719051;
0.1187091008
computed
8.2
symmetry
0.3 vs 0.7: 0.1187091008 each, difference 0; 0.01 vs 0.99:
0.9192068641 each, difference 0
computed
8.3
tightness at 0.1
mutual information 0.5310044064; path difference
4.44 × 10−16
computed
8.4
drift, nine values
least 0.0000453999; greatest 0.3678794412
computed
8.5
classification
300/300 agreement; 96 / 108 / 96
dual-label
8.6
implementation noise
3 misjudgments in floating point, 0 in exact arithmetic, per
1000
synthetic
8.7
window bias
0 versus 213 of 1500, i.e. 14.2%
design
8.8
two indicators
41 false accepts, 63 false rejects of 2000; 0.948; 2.05% /
3.15%
synthetic
9.1
cross table
9 of 12 cells sampled, 3 structurally empty, 9/9 agreement
dual-label
Reading of Table 8.1. The last column matters more than it looks: three readings are
computed, three are synthetic or design, and two are dual-label. A computed reading can
be recomputed by any reader with the script; a synthetic or design reading states only
that it was generated from stated parameters and claims nothing about a real corpus; a
dual-label reading certifies reproducibility, not correctness. Mixing the four states in one
column would let the reader treat a design number as a measurement, which is precisely
the laundering this paper forbids.
8.9
The boundary of the readings
The eight groups fall into three kinds: analytic checks (8.1 to 8.4), classification agreement
(8.5), and implementation and institutional samples (8.6 to 8.8).
Their roles differ:
analytic checks give anchors, classification agreement gives reproducibility, institutional
samples give a sense of direction.
All readings are limited to small scale and synthetic corpora, so they support “the
structure is computable and the direction discernible” and not “the real distribution is
thus”. Any citation must carry the convention with it; citing a number alone distorts it.
8.10
The common premise of the readings
All readings are taken on synthetic corpora whose generation rules are public: tasks
are generated from templates, verdicts are annotated by two independent processes,
and conflicting samples are listed separately.
The advantage of a synthetic corpus is
controllability, the disadvantage that it does not represent a real distribution; hence the
readings serve to check “is the construction correct”, not to estimate “the proportion in
reality”.
For readings involving time, the window unit is always the discrete step; for readings
involving probability, the error rate is always the fraction of moments. Mixing the two
conventions shifts every value, and this is the most error-prone point of the chapter.
All readings are evaluated on two independent paths and the differences are entered
in an attached table; where a difference exceeds 10−12 the number is not reported here
and “failed the two-path check” is reported instead.
32


<!-- page 33 -->

8.11
Summary and limits
The nine readings cover five kinds: closed-form checks (8.1 to 8.4), annotation agreement
(8.5), implementation noise (8.6), discipline contrasts (8.7, 8.8) and the cross table (9.1).
The five answer different questions and cannot replace one another.
There are three limits.
First, the synthetic corpus does not cover long-tail tasks;
second, annotation agreement proves reproducibility only, not correctness; third, the
empty cells of the cross table are structural judgments, not sampling results. These three
limits decide directly the open items of Chapter 9.
8.12
The convention of the error rate
The fraction of moments and the fraction of verdicts are close when the sample is balanced
and far apart when it is skewed. This paper uses the fraction of moments throughout,
because lateness accumulates in time while verdicts are counted by item; with the fraction
of verdicts, long-window verdicts would be underweighted.
Readings 8.1 to 8.4 are independent of the convention (pure closed form), 8.5 to 8.8
depend on it. Hence reports must give the pair: closed-form values marked “independent
of convention”, measured values marked “fraction of moments”. A reader who wants to
convert to a fraction of verdicts must take the sample distribution separately; this paper
does not convert.
9
Conjunctive Readings, the Ledger and Open Items
9.1
The cross table of grades and layers
Reading 9.1 (Cross table). Crossing the three grades of Chapter 4 with the four layers
of Chapter 5 gives twelve cells, each checked for a registrable residual. Nine of the twelve
have samples; three are structurally empty: mathematics against the observation layer,
mathematics against the empirical layer, and value against the semantic layer.
Two
annotation processes agree cell by cell, nine out of nine. [Measured]
Preserved meaning. It turns the discipline of stratification into a checkable table, so
that “which cell should have no residual” is decidable. Easily misread as: supposing
that an empty cell equals an omission—the three empty cells are a direct consequence of
the discipline, and filling them with samples would be an erroneous registration.
Reasons for the three empty cells. Mathematics against observation: a mathematical
claim takes part in no observation and has no window to register. Mathematics against
the empirical layer: mathematics is not handed back to nature for deliberation, because
its truth does not depend on the world. Value against the semantic layer: the point
at issue of the value grade is not semantic formalisation but the criterion itself, so the
semantic layer is not its layer.
Among the nine sampled cells the fullest are physics against observation and value
against implementation, the former corresponding to the registration of the cut, the latter
to “the value load of the decision procedure itself”. The latter is easily overlooked and
does exist: in the same recomputable procedure, which inputs are chosen and by what
tolerance is itself a value choice.
33


<!-- page 34 -->

Table 9.1: The cross table: grades against layers, with the three structurally empty cells
Grade / Layer
Semantic
Implementation
Observation
Empirical
Mathematics
closed, zero residual
noise only, sealed
empty: no
window exists
empty: truth
needs no world
Physics (formal
fragment)
closed after
compression
noise plus
arithmetic
convention
cut registered,
window frozen
handed to nature
Value
empty: not a
semantic
question
value load of the
procedure
criterion disputed,
not evidence
deliberation, not
waiting
Reading of Table 9.1. The three bold cells are not gaps in coverage but statements that
a residual cannot be registered there at all; a registry that fills them has misunderstood
its own layers. The lower right cell is the one most often misfiled: a value dispute entered
as “empirical, evidence pending” looks like diligence and is in fact indefinite suspension.
9.2
A program: the minimal field set of a register entry
Program 9.2 (Registration syntax). The registration axiom requires the cut to reside
permanently, but the minimal field set of a permanent entry has not been proved complete.
A workable route is to fix five fields first (layer, port, window, tolerance, responsible party),
then check whether any two entries can be distinguished by these five alone. [Program]
Preserved meaning. It turns “registration” from a slogan into a discussable format
question. Easily misread as: supposing that the five fields have been proved sufficient—
they are only the currently usable candidate, and completeness is unproved.
Why list and not prove: completeness of fields is a format question that must be
checked on a real register, and this paper has none. Proving it here would amount to
using a format one has fixed to prove the format one has fixed; hence it is listed and
marked a program, with a restart condition attached.
9.3
Open items and restart conditions
Open item one: the distribution of the trichotomy on a real corpus of tasks. This is
empirical; the restart condition is a corpus of task–verdict pairs open to public checking,
with annotation independent of the author.
Open item two: the completeness check of the field set. This is a format question;
the restart condition is a continuous record of any real register.
Open item three: the order-of-magnitude comparison between the structural bound
and the critical value. This is a cross-paper item; the restart condition is an explicit
estimate of the critical value in the earlier paper, so that “same order” becomes decidable.
Open item four: the formalisation of the deliberative procedure of the value grade.
This is a cross-domain item; the restart condition is the texts of deliberative procedures
from at least two jurisdictions, so that the “chain of authorisation” can be written as a
directed structure.
A fifth item is added here for completeness, though it is not a gap in the argument:
the calibration of the drift rate against a real measurement process. The theorem uses an
exponential decay only as a shape, and the actual decay of identity in a given instrument
is an empirical parameter; the restart condition is a longitudinal record of repeated
measurements of one object.
34


<!-- page 35 -->

9.4
The ledger and the consistency check
The ledger has thirty-one rows, ordered by chapter, with a grade column taking only the
three values proved, measured and program; six consistency items are listed after the
ledger.
Table 9.2: The ledger: thirty-one numbered statements and their grades
No.
Statement
Grade
Ch.
1
Satisfaction predicate, Definition 3.1
proved
3
2
Certificate recomputation, Definition 3.2
proved
3
3
Undecidability of construction, Proposition 3.3
proved
3
4
Task trichotomy, Definition 3.4
proved
3
5
First law: no mathematical residual, Theorem 4.1
proved
4
6
Second law: residual at the interface, Theorem 4.2
proved
4
7
Third law: residual in the criterion, Theorem 4.3
proved
4
8
Mapping and split, two-to-one, Proposition 4.4
proved
4
9
Forced confluence of two premises, Lemma 5.1
proved
5
10
Three ports of leakage, Proposition 5.2
proved
5
11
Four layers and their disciplines, Proposition 5.3
proved
5
12
The value grade stays out of the ports, Corollary 5.4
proved
5
13
Late-arrival theorem, Theorem 6.1
proved
6
14
Tightness and directional residual, Lemma 6.2
proved
6
15
Reliability must be two-indicator, Corollary 6.3
proved
6
16
Slowing is the norm, Corollary 6.4
proved
conditionally
6
17
Registration axiom, Axiom 6.5
proved
6
18
Division of labour among courts, Theorem 7.1
proved
7
19
Admission conditions, Proposition 7.2
proved
7
20
Default suspension and upgrade, Proposition 7.3
proved
7
21
Disjoint points of action, Proposition 7.4
proved
7
22
No one-stop system, the corollary of Section 7.7
proved
7
23
Lower bound at five points, Reading 8.1
measured
8
24
Symmetry with zero difference, Reading 8.2
measured
8
25
Tightness at 0.1, Reading 8.3
measured
8
26
Drift in nine values, Reading 8.4
measured
8
27
Classification agreement 300/300, Reading 8.5
measured
8
28
Implementation noise 3 versus 0, Reading 8.6
measured
8
29
Window bias 14.2%, Reading 8.7
measured
8
30
Two indicators 2.05% and 3.15%, Reading 8.8
measured
8
31
Cross table, three empty cells, Reading 9.1
measured
9
Reading of Table 9.2. The grade column decides what may be demanded of a row: a
proved row may be asked for its proof skeleton, a measured row for its script and output,
a program row for its restart condition. A single row that mixes grades makes the whole
ledger unusable, because the reader cannot tell which standard to apply.
Table 9.3: The six consistency items and their checking mode
No.
Item
What is checked
Mode
1
title
the full title line appears in the document title and
in no other form
script
2
ledger
every numbered statement in the body appears in
the ledger once
script
3
read-only chapter
Chapter 2 contains no derivation and no
recomputed value
script
4
correction record
every withdrawn claim leaves both original and
correction
script
5
forbidden words and
glyphs
no “obviously”, no “it is easy to see”, no stray
glyphs
script
6
reference format
every entry has author, year, title, venue, pages
script
Reading of Table 9.3. All six are machine-checkable, which is the point: if the claim of
machine judgeability cannot be applied to the paper’s own manuscript, it remains a claim.
35


<!-- page 36 -->

The consistency table is therefore the self-referential test of the thesis—the manuscript
must pass the checks it advocates.
9.5
Reading the ledger
The thirty-one rows are not a table of contents but a checkable list: each row corresponds
to one labelled statement in the body, and the label decides what that row can be
asked to supply. A proved row can be asked for a proof skeleton; a measured row for a
recomputation script and its output; a program row for a restart condition.
The three are demandable in different ways, so the ledger must not mix them. If a
program row is placed beside a proved row without a label, the reader will demand of the
program what is demanded of the proof, or let the proof off as lightly as the program;
both misreadings destroy the checking function.
9.6
Reading the consistency table
The six consistency items are not self-assessment but a separation of “the machine-
checkable part” from “the part that must be read”. The first four (title, ledger, read-only
chapter, correction section) can be decided by a script; the last two (forbidden words
and glyphs, reference format) can also be decided by a script.
All six are therefore
machine-checkable.
This deserves emphasis: if the thesis of machine judgeability cannot be applied to the
manuscript itself, it is only a thesis. The consistency table is the self-referential test—the
manuscript must pass the set of checks it advocates.
9.7
The boundary of this account
This account covers only “the registrable part”. What cannot be registered (the point at
issue of the value grade, the completeness of the program) does not enter the account
but is stated in the body and in the open items. Hence the account is not an index of
the whole paper but a list of the settleable part.
This boundary makes the account externally checkable: an outsider need only demand
evidence row by row through the thirty-one rows, without reading the whole. Conversely,
if unregistrable items were also stuffed into the ledger, external checking would be dragged
into the point at issue itself and the account would lose its filtering function.
9.8
Closing
The conclusion of this paper can be said in one sentence: the boundary of the verdict lies
not in capacity but in the habitat of the residual; the habitat does not move, and only
then does the account stand. The three laws give the habitat, the leakage structure and
the late theorem give the quantity, the division theorem gives the admitting party, and
the ledger gives the checkable list.
If this line holds, the question of judgment in the post-AI era is not “will machines
judge” but “once judged, who keeps the account, at which layer the account is kept, and
whether a third party can recompute it”. This paper answers only half of the first two
questions; the third is left to later work on registration syntax.
36


<!-- page 37 -->

Falsification and Correction Record
This record is one line per item, in the form original idea →mode of falsification →
destination as an asset, and records only ideas actually overturned or corrected. Entries
may not be deleted; only a repair mark may be appended.
Original idea: the residual is the error of measurement and can be pressed to zero
with a better instrument →falsified by Lemma 5.1, which derives the confluence of
two premises, no port of which is decided by instrument precision; Reading 8.4 shows the
identity probability falling exponentially with the window, independent of the instrument
→asset: the residual is renamed the “late account”, the three ports are written as
registration objects, and the registration axiom follows.
Original idea: a single accuracy suffices to characterise the reliability of a verdict →
falsified by the symmetry in Lemma 6.2, which makes the bound equal at error rates
0.3 and 0.7, confirmed by the zero difference of Reading 8.2; Reading 8.8 shows the
single value cannot be recovered from the two rates →asset: registration switches to two
indicators, and “the direction must be stipulated outside the bound by an ordered pair”
becomes Corollary 6.3.
Original idea: the value grade should also be registered by the three ports, only with
scarcer evidence →falsified because the value residual lies inside the criterion and the
ports do not apply; registering by ports misrecords “criterion undetermined” as “evidence
insufficient” →asset: Corollary 5.4 is stated separately, and the three empty cells of
Table 9.1 write the discipline down.
Original idea: the window may be fixed after seeing the data, provided the statistics
are better →falsified by Reading 8.7, where choosing afterwards raises overruns to 14.2%
and the direction is the same under all constructions →asset: “the window precedes
the data” enters the third discipline, and pre-registration becomes a required field of a
register entry.
Original idea: floating point suffices for truth decisions →falsified by Reading 8.6,
three misjudgments on critical samples in floating point and none in exact arithmetic
→asset: the second discipline becomes redundant recomputation plus exact discrete
arithmetic, with floating point admitted only in the corroborating channel.
Original idea: the trichotomy is the author’s intuition and cannot be reproduced →
falsified by two independent annotations agreeing 300/300 on the corpus, although the
distribution differed from the author’s first draft, the value grade occupying one third
rather than one fifth →asset: the division is kept, the description of the distribution
corrected, and “agreement is not correctness” written into the reading of 8.5.
Original idea: the machine court should also contain a human tier for emergencies →
falsified because a human tier inside the bracket lets the criterion be contaminated by
the result and duplicates the upgrade channel →asset: replaced by default suspension
plus an upgrade channel in Proposition 7.3, with “the human is not inside the bracket”
stated explicitly so as not to conflict with the two earlier papers.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
37


<!-- page 38 -->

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
[7] Popper, Karl R. 1959. The Logic of Scientific Discovery. London: Hutchinson.
[8] Duhem, Pierre. 1954. The Aim and Structure of Physical Theory. Princeton:
Princeton University Press.
[9] Quine, Willard V. O. 1951. “Two Dogmas of Empiricism.” Philosophical Review 60
(1): 20–43.
[10] Reichenbach, Hans. 1956. The Direction of Time. Berkeley: University of
California Press.
[11] Lamport, Leslie. 1978. “Time, Clocks, and the Ordering of Events in a Distributed
System.” Communications of the ACM 21 (7): 558–565.
[12] Ashby, W. Ross. 1956. An Introduction to Cybernetics. London: Chapman and Hall.
[13] Goldwasser, Shafi, Silvio Micali, and Charles Rackoff. 1989. “The Knowledge
Complexity of Interactive Proof Systems.” SIAM Journal on Computing 18 (1):
186–208.
[14] Dewey, John. 1927. The Public and Its Problems. New York: Henry Holt.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of
the Protocol Layer after Artificial Intelligence—Verdicts, Review, and Machine
Settlement.” Zenodo. https://doi.org/10.5281/zenodo.25009591.
38


<!-- page 39 -->

Appendix A: Note on Recomputation
The practice of two-path checking: path A evaluates by the closed form, path B inde-
pendently by series expansion or numerical integration; a difference beyond 10−12 fails
the assertion. Decision-type readings are given by two independent annotation processes
and compared item by item.
The practice of decision: entropy and mutual information are computed in double
precision with two different truncations, and direction-type conclusions take boolean
values only, never the wording “close to”. Where a reading is marked “difference zero”,
the two values are each computed by its own path, not copied.
Prior conventions: the error rate always means “the fraction of moments at which the
claim disagrees with the object”; the window length is in discrete steps; the generation
rules and annotation guidelines of the synthetic corpus are stated in Section 8.5.
Appendix B: Six Fixed Vectors
First: error rate 0.1, the bound should be 0.5310044064, for checking the closed form
against the series. Second: error rates 0.3 and 0.7, the two values should be equal, for
checking the symmetry.
Third: rate 0.1, window 10, the identity probability should be 0.3678794412, for
checking the drift closed form. Fourth: a critical sample constructed by hand in one batch
of decisions, whose difference is smaller than the floating-point precision, for checking the
second discipline.
Fifth: with the window frozen before counting, the overrun should be zero; with a
window chosen afterwards, the overrun should be markedly greater than zero. Sixth: the
single accuracy and the two split rates should not be mutually recoverable, for checking
the necessity of two indicators.
Appendix C: Terms
Satisfaction predicate: a machine-checkable expression giving a binary value for whether
a task is discharged. Certificate recomputation: recomputing a certificate in a pinned
environment and flipping the state accordingly. Residual: the part that, after the closed
operations are complete, still resides outside the object and is covered by the same claim.
Trichotomy: the three kinds of object divided by habitat of the residual. Port: the
three places of temporal leakage. Four layers: semantic, implementation, observation,
39


<!-- page 40 -->

empirical. Late account: the total temporal lag of measure behind structure, registered
row by row.
Three confusions to avoid. First, the residual is not error: error can be pressed down,
the residual is a place. Second, the directional residual is not a directional mistake: it
says that a single scalar cannot fix the sign, and that the false-accept and false-reject
rates must be reported separately, see Theorem 5.4 of Paper G. Third, suspension is not
refusal: suspension keeps the upgrade channel.
Appendix D: Recheck List
Four steps. First, take error rate 0.1, compute the bound by the closed form, and check
0.5310044064. Second, take error rates 0.3 and 0.7, and check that the two values are
equal.
Third, take rate 0.1 and window 10, check 0.3678794412; then take window 50, check
0.0000453999. Fourth, take a batch of verdicts, split out false accepts and false rejects,
and check that the single accuracy cannot be recovered from the two rates.
All four steps can be done by hand. Where a value disagrees with Chapter 8, first
check the definition of the error rate (fraction of moments or of verdicts), then the window
unit (discrete step or time unit).
Appendix E: Supplementary Material and Coordi-
nates
The machine-check engine and the ledger of readings are submitted with the manuscript as
supplementary material: recheck.py (shared by Papers A to G, pure standard library, no
third-party dependency) and readings-A.csv (the ledger of this paper). The first twelve
hexadecimal digits of the SHA256 of recheck.py are 18a75f8b649d, of readings-A.csv
are 50635017f663.
How to recheck: run recheck.py under Python 3; the script prints the target and the
computed value for each check and ends with ALL PASS or HAS FAIL. The four columns
of readings-A.csv are identifier, item, reading, state; the state takes one of computed,
dual-label, synthetic, design, by which the reader separates recomputable readings
from synthetic or design readings.
One point to state: entries marked synthetic or design are declared only to be gen-
erated from stated parameters, not to come from a real corpus; entries marked computed
can be recomputed by recheck.py, and if the recomputation disagrees with the ledger
the script output governs and an entry is appended to the falsification and correction
record.
40

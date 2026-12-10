

<!-- page 1 -->

AI Verdicts C; The Verdict of the Machine Proof -
Three-Layer Inspection Decomposition, Two-Ledger
Certification and the Debt of Understanding
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
The artefacts of machine proof have outgrown the reading bandwidth of the
community that is supposed to check them: the formal product of a single theorem
can reach tens of millions of lines, while the capacity to inspect it has not grown at
the same rate. This paper does not ask whether a machine can prove, but a question
of account that sits one step earlier: when a proof artefact arrives, what structure
of adjudication makes the sentence “it has been proved” redeemable? The central
construction splits the inspection of an artefact into three mutually independent
layers, kernel reliability, translation fidelity and the debt of understanding, and
then encodes the three layers into two ledgers that may not be merged.
Six results follow. First, the non-existence of a single-layer verdict: no com-
putable verifier can accept, for every artefact, exactly those whose derivation is
accepted and whose statement is faithful, because deciding translation fidelity
reduces the halting problem to an equivalence test.
Second, the decomposition
theorem and the irreducibility theorem: since a single layer is impossible, adjudi-
cation can only be layered, and only by failure mode; both theorems are therefore
corollaries of the non-existence result and not a prior taste for classification. Third,
the ledger-encoding lemma: the three layers do not make three ledgers but two
ledgers and three columns, the kernel column and the alignment column carried
by the certification ledger, the understanding column by the understanding ledger;
what may be merged is a column, what may not be merged is a score, because a
column keeps the address of a failure and a score erases it.
Fourth, the divergence theorem: there are artefacts for which the certification
ledger reads positive while the understanding ledger reads blank or warning, so
any attempt to compress the two ledgers into a single consensus account mis-
books exactly that class of artefacts.
Fifth, bandwidth rigidity, the expansion
lemma and bounded compression: the debt of understanding cannot be eradicated
by a larger bandwidth, it can only be relocated onto a compression chain with
coverage certificates, at a bound of chain depth multiplied by the cost of one layer
of confirmation, and since the chain expands into a proof no uniform bound on depth
exists. Sixth, the three conditions of admission and the five rules of registration
turn the structure into an institutional interface, and the non-substitutability of the
three conditions is again derived from the non-existence of a single-layer verdict.
The paper is an analysis of concept and structure. Every number is booked
as a dated record in the external ledger of Chapter 2 and cited without restating
1


<!-- page 2 -->

its measure; every theorem is given a proof skeleton, and whatever is unfinished
is marked as a program with its restart condition; every abandoned first thought
is entered in the record of falsification and correction, one line each. The paper
judges no concrete proof and no implementation, and every claim about scale is a
conditional.
Keywords: machine proof; formal verification; inspection decomposition; translation fi-
delity; debt of understanding; two-ledger certification; verdict protocol
1
Introduction: Where the Problem Sits
1.1
The position of the problem
Within 2026 two public events turned the question of what counts as proved from a
philosophical discussion into a question of bookkeeping. The first is a long-suspended
conjecture announced as proved by machine, with a deliverable of formal code on the
order of seventeen million lines and no human-readable paper, followed by a statement
from the prize body that a long road still separates the announcement from strict human
understanding. The second is a research institute releasing several hundred machine-
assisted proofs at once, a part of them carrying formal verification, after which a public
record identified a predicate in some of the formal code that is true by definition, so that
the geometric conditions it was meant to constrain lose their force. The common structure
of the two events is this: the certificates of proof have arrived in a machine-checkable
form, while the inspection of those certificates has no corresponding institutional form.
The two events are not a verdict on any particular system; they are an interface
problem. The format of the certificate changed and the format of acceptance did not.
The old format of acceptance assumed that the inspector could read the certificate to
the end; the new certificate invalidates that assumption. The invalidation is not gradual.
When the line count jumps from thousands to tens of millions, acceptance does not
become slower, it changes its mode of failure: from reading slowly to not being able
to read at all, therefore reading the abstract instead; and when the abstract cannot be
checked, reading the reputation of whoever announced it.
The question of this paper is therefore not whether a machine can prove, but what
structure of adjudication makes the sentence “it has been proved” redeemable when a
proof artefact arrives. Redeemability is the minimal requirement: it does not ask the
adjudicator to know everything, only that when someone says “this has been proved”
there is a line in the account which a third party can inspect afterwards, and that when
something goes wrong this line can be pointed at a specific address.
Redeemability
presupposes neither that the adjudicator understands the content nor that the artefact
is true; it presupposes that the certificate can be replayed and that the address can be
named. Whatever lies beyond that presupposition is left to the understanding ledger,
booked separately.
2


<!-- page 3 -->

1.2
Two hidden premises of the consensus account
The mathematical community has long relied on a practical view of truth: a result counts
as established if and only if it has passed the inspection of those qualified and has not
been overturned since. That account works well at handicraft scale. It is not rare in
history for a famous theorem to pass through repair and reconfirmation between first
announcement and final publication, and the controversy raised by the machine-assisted
proof of the four-colour theorem was eventually digested by the community’s re-inspection
rather than left standing (Appel and Haken 1977; Gonthier 2008).
But the consensus account carries two premises that were never written into its
statutes. The first is traversal: the inspector can walk every step of the certificate. The
second is co-scale: the size of the certificate is of the same order as human bandwidth,
so that walking it is a matter of time rather than of feasibility. Machine proof breaks
the second premise and, through it, the first: once the certificate is longer than any
organisable human bandwidth, “inspection by the qualified” stops being an executable
operation, and the consensus account can only degenerate into one of two forms, a transfer
of trust to the machine output, or a second-order trust in a compressed abstract. Neither
degeneration is an inspection: the first hands the power of decision to the program, the
second hands it to the author of the abstract.
The degeneration is structural and not moral. Even if every participant is honest and
every checker perfectly reliable, as long as the certificate cannot be traversed the sentence
“the community has checked it” contains less than it literally promises. The whole of
this paper can be read as one sentence: name the missing part of that sentence and give
it an address that can be booked.
What made reconfirmation work in the age of handicraft was a triple redundancy: the
same conclusion was walked independently by several researchers, defects were exposed
in correspondence, and disputes were digested in face-to-face discussion. All three redun-
dancies presuppose that inspector and certificate are of the same order. Once machine
artefacts appear, the cost of re-walking moves to the machine side while the latter two
redundancies stay on the human side; the two sides are no longer co-scaled, and the fault
tolerance of the consensus account falls with them. The conditional failure this paper
names is precisely this loss of co-scale in the redundant structure, not a decline in the
scholarly standards of the community. Reading a structural failure as a moral failure
directs the repair towards incentives, while what actually needs repair is the certificate
and its address.
The discussion that treats proof as a social process rather than a purely formal object
has precedents. de Millo, Lipton and Perlis observed that the social process in program
verification is isomorphic to the social process in theorem proving, and criticised the
treatment of formal verification as a one-off terminal verdict (de Millo, Lipton, and Perlis
1979). Lakatos analysed conjecture, counterexample and the chain of repair, and showed
that the stability of a mathematical conclusion comes from a history of criticism and
correction rather than from a single announcement (Lakatos 1976). MacKenzie’s history
of mechanised proof recorded how checkers, risk and trust are actually distributed inside a
community (MacKenzie 2001). This paper continues that line but replaces the vocabulary
of social process with the vocabulary of the ledger: whether a social process can unfold
depends on whether the account retains an address that can be re-inspected.
3


<!-- page 4 -->

1.3
Method and the discipline of the account
The method has three steps. The first splits the inspection of a proof artefact into three
layers that can be booked separately, kernel reliability, translation fidelity and the debt
of understanding, and proves that the three are pairwise disjoint and irreducible to one
another (Chapter 3). The second encodes the three layers into two ledgers and proves that
this encoding neither permits an inflation into many ledgers nor a merger into a single
score (Chapter 4), then gives the lower and the upper bound of the debt of understanding
(Chapter 5). The third assembles the structural results into conditions of admission and
rules of registration (Chapter 6), and leaves whatever cannot be proved as a program
with a restart condition (Chapter 7).
Behind the three steps stands one prior result, the non-existence of a single-layer
verdict (Theorem 3.2). It is not an extra step but the reason the three steps must be
walked in this order: one decision cannot adjudicate kernel and translation at once, so
layering becomes the only form, and the division is forced to follow failure modes.
Four disciplines govern the text. First, every number is booked as a dated record in
the external ledger of Chapter 2, cited without restating the measure; the rule book of
the ledger is frozen before writing, no entry may be adjusted retroactively after the freeze,
and a clerical error is kept side by side as a new erratum entry. Second, every theorem is
given a proof skeleton which names the shape of the argument and the standard results
it depends on; a statement without a skeleton may not carry the label proved. Third,
whatever cannot be proved is marked as a program with an explicit restart condition,
and no program may be cited by any downstream argument. Fourth, every first thought
abandoned by this paper is entered in the record of falsification and correction at the
end, one line each, and never silently deleted; the point of that rule is not self-adornment
but the reader’s ability to see on which failures the structure grew.
Of the four, the second and the third are the ones most easily executed as rhetoric.
The test is mechanical: a statement whose proof relies on an unwritten lemma is at
most a skeleton, and a statement whose conclusion exceeds what its premises support is
at most a program. For every numbered statement this paper adds, beside the proof,
one line of preserved meaning and one line of likely misreading: the first says what the
statement really keeps, the second names the most probable direction of misreading. The
purpose of that line is to write the range of the statement next to the statement, so that
a cross-chapter citation need not re-infer it.
1.4
Three things this paper does not do
First, it judges no concrete proof and assesses no implementation. Until the respective
adjudicating procedures close, the events of Records 2.2 and 2.4 are read here only as
structural classifications; the paper announces neither that a conjecture has been proved
nor that an artefact has been falsified.
Second, it predicts no growth curve of machine proof. Every claim is a conditional
on the size of artefacts: if the size crosses the bandwidth, then so; if it does not, the
consensus account still suffices. The paper carries no empirical assertion about future
line counts.
Third, it does not handle the engineering construction of checkers. Kernel implemen-
tations, the design of formal languages and the concrete shape of compression algorithms
are independent objects of study; the paper assumes that such objects exist and imposes
requirements of account on their products. Where an algorithmic process is mentioned,
4


<!-- page 5 -->

only the structure of the key steps is given, never an implementation.
1.5
The division of labour inside the series
This is the third paper of the verdict series and sits between the formal core and the
layer of artefact acceptance. Paper A gives the residual structure of machine decidability;
Paper B gives the formal core of the residual operator, temporal leakage and the invariant
core; Paper D gives selection circuits, multi-level granularity and the clearing house;
Paper E gives a network form centred on verifiable performance; Paper F gives verdict
coalitions and layered capture; Paper H gives the verdict, review and machine settlement
of the protocol layer; Paper I gives the application-layer entrance.
The tightest relation is with Paper B: B handles the boundary of the criterion and the
reach of truth, this paper handles the structure of acceptance once an artefact arrives; the
correspondence of formal background is indicated in B, Chapter 3, and this paper cites
none of its theorems and restates none of its readings. The relation with Paper A lies in
the word residual: the residual of A is the set of deviations between verdict and criterion,
indicated in A, Chapter 4, and the translation layer of this paper is that deviation made
concrete between a formal statement and a natural-language proposition. The relation
with Paper H lies in review: review in H is a transactional act of the protocol layer,
indicated in H, Chapter 5, and the five rules of registration here are the bookkeeping
precondition of that act. The definition of verifiable performance and its three grades
belong to E, Chapter 3; this paper does not re-establish the concept.
One more word on how to read the series: the twelve papers are not twelve independent
articles but different cuts through one structure. Reading a single paper, a reader will
find many restatements of the other papers; those restatements are not literature review
but interface conventions. The correct posture is to accept the conventions first and then
read the construction of the paper; without that acceptance what one reads is repetition
rather than division of labour.
1.6
Three common misreadings
The first misreading takes this paper for a scepticism about machine proof. The paper
does not doubt machine proof; on the contrary, its whole structure starts from the premise
that the acceptance of a checker is a reliable machine event. What it doubts is acceptance:
when a thing is done by a machine while acceptance is still organised by human reading
habits, the acceptance step quietly substitutes trust in people for the reliability of the
machine event.
The second misreading takes it for a denial of consensus.
The consensus account
remains valid at small scale and will remain the main working mode of the mathematical
community for the foreseeable future. What is claimed is a conditional failure: once the
size of certificates crosses the bandwidth, the consensus account can no longer carry the
adjudicating function. That defines the domain of validity of consensus; it does not deny
it.
The third misreading takes it for a certification standard that can be implemented at
once. What is given here is a structure: three layers, two ledgers and three columns, three
certificates, five rules of registration. A structure can be adopted by an institution, but
adoption requires engineering decisions: who issues, how fees are charged, how a rejection
is appealed, where the external anchor sits.
Those decisions belong to institutional
5


<!-- page 6 -->

economics, which Chapter 7 explicitly excludes. Treating the structure as a standard
and landing it directly will expose the gap on the first contested artefact.
The three misreadings share one source: reading the account as an evaluation. An
account does not evaluate the quality of an artefact; it records who, when, with what
certificate, took responsibility for which layer. Evaluation needs a standard, an account
needs an address. The paper insists on the address because at the scale of machine proof
the address is scarcer than the standard: a standard can be negotiated afterwards, an
address once lost cannot be rebuilt.
2
The External Ledger and Machine-Checked
Records
This chapter records only inputs, outputs and states of decision. It carries no derivation
and no recomputation. Every number and date appearing here points back to a line of the
ledger, and the main text cites without restating the measure. Where the text and this
chapter disagree, this chapter governs. The rule book is frozen before writing; after the
freeze no entry may be adjusted retroactively, and a clerical error is handled by keeping
a new erratum entry side by side without overwriting the original.
Record 2.1 (Observation of a release set). On 6 October 2026 a research institute released
in public a collection of several hundred machine-assisted proofs, of which about forty per
cent of the main results carry formal verification, after which a small number of entries
were withdrawn. State of decision: publicly checkable. [Measured]
Record 2.2 (Announcement of a ten-million-line artefact). On 20 November 2026 a
mathematician announced a machine proof of a long-suspended conjecture and of its gen-
eralisation in the direction of Dirichlet L-functions, with a deliverable of about seventeen
million lines of formal code and no human-readable paper; the prize body then issued a
statement that a long road still separates the announcement from strict human under-
standing, and that it would keep watch. State of decision: publicly checkable. [Measured]
Record 2.3 (A seventy-six-thousand-line reduced version). On 25 November 2026 the
artefact above released a reduced version of about seventy-six thousand lines. The differ-
ence between the two versions is about 99.55 per cent of the original, over an interval of
five days. State of decision: publicly checkable. [Measured]
Record 2.4 (A predicate identified as true by definition). In late November 2026 a
public preprint identified a predicate in some formal geometric code as true at the level
of definition, so that the geometric conditions it was meant to constrain may have been
left unconstrained. The kernel status of that artefact had previously been passing. State
of decision: publicly checkable, dispute awaiting adjudication. [Measured]
Record 2.5 (A note on measures). Dates in this chapter are the dates of public announce-
ment; “line count” is the public measure of formal code lines and has not been recomputed
independently by this paper; the chapter contains no entry claiming a recomputation.
[Measured]
Record 2.6 (The convention of timestamps). All timestamps in the records take the
moment of public announcement as their reference; the interval between an announcement
and its formal text is booked separately and does not enter the window. [Measured]
6


<!-- page 7 -->

Preserved meaning. These six lines fix what the rest of the paper may cite and in what
unit, so that a later argument cannot quietly change the measure of its own evidence.
Easily misread as: Thinking that a dated record is a proof.
A record fixes what
was publicly announced and when; whether the announcement holds is decided by an
adjudicating procedure, not by this ledger.
On the public measures of Records 2.2 and 2.3 one may do the arithmetic of the
account: the full version about seventeen million lines, the reduced version about seventy-
six thousand lines, the ratio of full to reduced 223.68; the reduced version retains 0.45 per
cent of the original, the cut is 99.55 per cent, and the interval is five days. These readings
are bookkeeping only; they do not settle whether the reduced version constitutes a com-
pression chain with coverage certificates, which has to be decided by the confirmations
on the chain of Section 5.5.
The measure of ledger replay is written here for the record: the truth of the entries in
this chapter is decided by replaying the public record itself, not by the internal consistency
of this paper. If the public measure is corrected in a later announcement, the correction
is kept as an added erratum entry and the original is not overwritten; if a reading here
conflicts with the narrative of the compression instance in Section 5.5, this chapter governs
and the narrative side is corrected through the erratum procedure. The chapter contains
no recomputed conclusion; every line count, ratio and date appearing here is registered
from an external source and labelled measured.
3
The Three-Layer Decomposition of Inspection
The task of this chapter is to split the verb to inspect into propositions that can be
checked separately, and to show that the three pieces cannot substitute for one another.
The chapter relies on two premises: the checker is determinate, the same input giving
the same decision; and the meaning of a proposition is given by the target semantics and
does not drift with the attitude of the inspector.
3.1
The non-existence of a single-layer verdict
The vocabulary of the paper must be fixed first. By kernel reliability this paper means
the proof-checking kernel of the checker, that is the program that replays the derivation
and decides step by step whether each step is legal. That object is not the invariant core
of Paper B, which is the set of universal arithmetic sentences true in the standard model,
denoted K. This paper never uses the phrase invariant core for a proof-checking kernel;
wherever the set of true arithmetic sentences is at issue the measure of B, Chapter 8, is
cited. The difference is a difference of category: a proof-checking kernel is an executable
checking program, an invariant core is a class of arithmetic sentences. Calling a program
a kernel follows engineering idiom and carries no identity in the sense of set theory.
Definition 3.1 (Single-layer verifier). A computable program V is a single-layer veri-
fier if, for any artefact, V outputs accept exactly when the derivation of that artefact
is accepted step by step by the checker and the formal statement constrains the target
proposition under the target semantics; that is, V adjudicates kernel and translation in
one decision and does not distinguish their addresses. [Proved]
Preserved meaning.
This names the object “one decision covering two layers” so
that the question why it does not exist has a subject that can be pointed at. Easily
7


<!-- page 8 -->

misread as: Thinking that a single-layer verifier merely merges two layers into one
report. Merging a report does not change the decision; a single-layer verifier changes the
scope of the decision.
Theorem 3.2 (Non-existence of a single-layer verdict). Let the target semantics be arith-
metic, let the formal system S be sound and rich enough to express primitive recursive
functions, and let the proof relation of S be decidable. Then no single-layer verifier exists.
[Proved]
Proof skeleton.
Two entries are given; either one alone yields the conclusion.
Entry
one, proof-theoretic. Given a Turing machine M and an input x, construct an artefact
whose formal statement is the sentence of S expressing that M halts on x, and whose
target proposition is the same natural-language assertion. Kernel validity is decidable,
since replaying the derivation suffices; so if V existed, then for every such artefact the
acceptance of V would be equivalent to the sentence being a theorem of S, which by the
soundness and expressive adequacy of S is equivalent to M halting on x. V would then
decide the halting problem, contradicting its undecidability (Turing 1936; Church 1936).
Entry two, semantic. If the target proposition is replaced by the truth of the sentence
under the assigned semantics, acceptance of V would require deciding arithmetic truth;
by the undefinability of truth in the language of arithmetic and the undecidability of
the universal arithmetic level (Tarski 1956; Matiyasevich 1993), no such computable
decision exists either. Both entries share one structure: translation fidelity carries the
undecidability of the semantic level into the step of adjudication.
Preserved meaning. This proves that a single decision covering kernel and translation
is not merely harder engineering but structurally impossible; the absence of a single-layer
verdict is a theorem, not a preference. Easily misread as: Thinking that a single-
layer verifier is merely imprecise. It does not exist, and any adjudication that calls itself
single-layer has in fact substituted one criterion for another at some layer.
Both standard results used by the two entries are classical: the expressive adequacy
of formal systems and the characterisation of the provability predicate go back to Gödel’s
separation of provability from truth (Gödel 1931); the paper borrows the conclusion and
does not restate the hierarchy of completeness.
What Theorem 3.2 costs is that it upgrades the necessity of a three-layer decompo-
sition from convenient to forced. If a single-layer verdict existed, three layers would be
one optional organisation among many and this paper would be one design among many;
precisely because it does not exist, layering is the only feasible form, and the way of
dividing the layers is forced to follow failure modes, since any failure must land on an
address that can be named, or the verdict cannot be re-inspected. The next two sections
are therefore not parallel classifications but corollaries of this theorem.
3.2
Artefacts and the relation of inspection
Definition 3.3 (Proof artefact and the relation of inspection). A proof artefact is a
quadruple: the formal statement, the proposition written in a machine-parsable language;
the derivation, the formal code itself; the run summary, the description of the checker
version, the dependency list and the runtime environment; and the target proposition,
the natural-language mathematical statement that is actually claimed. An account has
inspected an artefact exactly when it has established three things: the checker, in the
configuration described by the run summary, accepted every step of the derivation; the
8


<!-- page 9 -->

Target
proposition
natural-language
assertion
Formal
statement
machine-parsable
sentence
Derivation
formal code,
step by step
Acceptance
replay by
the kernel
translation
derivation
replay
Translation
fidelity
is the statement
equivalent?
Kernel
reliability
was every
step legal?
Debt of un-
derstanding
who answers
for the chain?
One composite relation, three failure addresses: if the composite fails, exactly
one factor has failed, and each factor has its own owner and its own remedy.
Figure 3.1: The inspection relation of a proof artefact. The three factors of the composite are
carried by three distinct failure addresses, and only the composite is inspected; each factor is
inspected by a different party with a different instrument.
formal statement constrained the target proposition under the target semantics; and some
subject is able to answer for the cognitive chain from the target proposition through the
formal statement to the conclusion. [Proved]
Preserved meaning. This turns inspection from an attitude into three propositions
that can be checked separately, so that inspected has a definition and an address in the
account. Easily misread as: Thinking that the three things are three aspects of one
thing. Section 3.4 gives three families of artefacts each of which fails exactly one layer.
The fourth item of Definition 3.3, the target proposition, is a reinforcement of this
chapter against a common formulation. If an artefact records only the formal statement
and not the target proposition, translation fidelity has nothing to compare with, and
inspection degenerates into a consistency check of the formal statement with itself; a
formal statement that is self-consistent while the target proposition says something else
is exactly the shape shown by Record 2.4.
Each of the other three items has one place where it is easily omitted. The formal
statement is often folded into the derivation, so that the written form of the predicates
and their quantifier domains has no address; the run summary is often written as a loose
phrase such as some version of the prover, so that version and dependencies cannot be
reconstructed; the target proposition is often reduced to the title of a paper, so that the
alignment check lacks an object to constrain. Each omission corresponds to an address
of failure later in the paper: with the formal statement folded into the derivation, the
translation layer has no object; with the summary unreconstructable, the kernel layer is
downgraded; with the target proposition missing, the alignment layer hangs in the air.
The definition lists the three separately so that an omission shows its position at the
stage of registration rather than being traced back at the stage of dispute.
3.3
The decomposition theorem
Theorem 3.4 (Decomposition). Any inspection of a proof artefact is the conjunction of
the following three layers, and the three are complete: the kernel reliability layer, whether
the checker accepted every valid derivation and accepted no invalid one; the translation
fidelity layer, whether the formal statement is equivalent to the target proposition under
the target semantics; and the debt of understanding layer, whether there is a compression
9


<!-- page 10 -->

chain with coverage certificates such that an account of finite bandwidth can answer for
the whole cognitive chain. [Proved]
Proof skeleton. The relation established by inspection can be written as a composition of
three steps: the target proposition is mapped by a translation to the formal statement,
the formal statement is mapped by derivation to the conclusion, and every step of the
derivation is mapped by the checker to a state of acceptance.
A composite relation
holds exactly when all three factor relations hold, which is a basic property of relational
composition and needs no extra assumption. Hence a failure of the composite is a failure
of some factor: the checker accepted a step it should not have accepted, or the translation
sent the target proposition to a non-equivalent formal statement, or the first two hold
while no account can carry the responsibility from the target proposition to the conclusion.
Any failure falls on exactly one factor, so the three layers are complete; when all three hold
the composite holds, so the relation is a conjunction. Necessity is given by Theorem 3.2: a
single-layer verdict does not exist, so adjudication must be layered, and the only division
available is the division of failure modes, hence three layers.
Preserved meaning.
This splits inspection failure from a loose phrase into three
addresses each with its own remedy, so that a failure can be assigned rather than merely
felt. Easily misread as: Thinking that the three layers are three optional grades of
strictness. They are conjuncts, not knobs; loosening any layer is not lowering the standard
but cancelling the inspection of that layer.
The proof skeleton of Theorem 3.4 depends on one premise left unwritten: the trans-
lation and the derivation are relations rather than functions, so the principle that a
composite holds only if its factors hold is valid for relational composition but needs
branch-by-branch verification for multivalued maps. This paper treats the single-branch
case only; the multibranch case, in which one formal statement corresponds to several
readings of a target proposition, is left to Program 7.2.
3.4
The irreducibility theorem
Theorem 3.5 (Irreducibility). There exist three families of artefacts, each of which fails
exactly one layer while the other two pass. Hence the inspection procedure of any one
layer cannot replace the inspection procedure of another. [Proved]
Proof skeleton. Family one, kernel and alignment pass while understanding fails: take the
shape of the artefact described in Record 2.2 before the reduced version appeared, every
step accepted by the checker, the alignment of formal statement and target proposition
confirmed by audit, and no account of finite bandwidth able to traverse the whole chain;
the three readings are pass, pass, fail. Family two, kernel passes while alignment fails:
take the shape of Record 2.4, a predicate true at the level of definition, the checker
accepting every inference, acceptance itself being correct, while the formal statement
fails to constrain the target geometric condition because of the tautological predicate;
here the understanding layer has no debt to book, since there is no established content to
answer for, and its reading is blank rather than failed, while the fact that the proposition
was not correctly formalised makes the alignment layer fail. Family three, alignment
passes while kernel fails: take a checker with a known soundness defect and a derivation
it wrongly accepts, with the formal statement aligned to the target proposition and the
acceptance itself invalid; the public record of defects in checkers supplies the type of
this family rather than a single instance. The three families are non-empty and pairwise
disjoint, so the three layers are irreducible.
10


<!-- page 11 -->

Preserved meaning. This gives constructive evidence that none of the three can be
dropped, so that each condition of admission can point at a non-empty family of failures.
Easily misread as: Thinking that independence means all three can be ignored at once.
Independence means each can be triggered separately; the conjunction is guaranteed by
Theorem 3.4, and the two do not conflict.
The proof still uses three constructions, but its standing has changed under The-
orem 3.2: if two layers could compensate for each other, a single-layer verifier would
adjudicate both at once, contradicting that theorem. The role of the three families here
is therefore not to illustrate independence but to land independence on artefacts that can
be named. They must still be non-empty, because Theorem 3.2 excludes only the single
layer and does not identify the families for us.
The understanding reading of family two is blank rather than failed.
That is a
key distinction of this chapter, and the three-state definition of Chapter 4 depends on
it. Reading blank as failure would mis-book family two as failing all three layers, and
the construction of irreducibility would collapse; reading blank as pass would leave the
divergence theorem without an instance.
A discrete enumeration fixes the field. The kernel layer takes two values, pass and
fail; the alignment layer two; the understanding layer three, pass, fail and blank. The
number of combinations is 2 × 2 × 3 = 12. The three families occupy three of them:
family one is pass, pass, fail; family two is pass, fail, blank; family three is fail, pass, pass.
In the three families each layer fails once, and exactly one family records a blank in the
understanding column. The enumeration is entered in the ledger of Chapter 8 under the
corresponding line.
3.5
The checkability of the run summary
Proposition 3.6 (Checkability of the run summary). If the run summary does not
contain three recomputable items, the cryptographic hash of the checker version, the hash
of the dependency closure and the fingerprint of the runtime environment, then the record
that the checker accepted the derivation is a claim only and does not constitute a pass of
the kernel layer; the reading of that layer falls at most to pending. [Proved]
Proof skeleton. The record of acceptance is an event: a certain program, in a certain
configuration, gave a certain output on a certain input. The checkability of that event
is decided entirely by the reconstructability of the configuration; if the configuration
cannot be reconstructed, a third party cannot distinguish the program having accepted
from someone claiming that it accepted.
Checkability of the summary is therefore a
necessary condition for the credibility of the acceptance record, and without it the record
is downgraded to a claim.
Preserved meaning.
This moves the kernel layer from the machine says so to the
machine says so and can be replayed, and explicitly downgrades acceptance records that
cannot be replayed.
Easily misread as: Thinking that a hash is security.
A hash
guarantees identity, not that the version is reliable; reliability is carried by the governance
of the checker, see Section 6.4.
The version and dependency closure of mainstream proof assistants can already be
hashed and archived in engineering practice, for instance a system with versioning and
package management such as Lean 4 (de Moura and Ullrich 2021); the paper assesses no
particular system and requires only that the run summary write version, dependencies
and environment as fields that can be reconstructed.
11


<!-- page 12 -->

Proposition 3.6 is an interface result: it pulls the supply-chain question, whose version,
which dependencies, what environment, into the kernel layer instead of opening a fourth
layer. The cost is that the pass condition of the kernel layer becomes heavier; the benefit
is that the three-layer structure is not diluted by a fourth. Any arrangement that lists
the supply chain as its own layer meets the same difficulty: a supply-chain failure and a
kernel failure cannot be distinguished at the level of the artefact, because both appear as
an untrustworthy acceptance record.
3.6
The boundary of the layers and the operationalisation of
readings
Note 3.7 (The range of the layers). The completeness of Theorem 3.4 holds only for arte-
facts whose claim is carried by a formal derivation. For statistical inference, engineering
acceptance, evidence from numerical simulation and the like, the carrier of the claim is
not a derivation, the completeness of the three layers does not hold, and the layers must
be reset according to the carrier. [Proved]
Preserved meaning. This states the range of the decomposition and prevents it being
taken for a universal classification of every kind of evidence.
Easily misread as:
Thinking that the paper claims every adjudication can be reduced to three layers. It
claims that for the class of proof artefacts, and for that class only.
The boundary is not a disclaimer, it is testable: given an artefact whose claim is carried
by a derivation, the three layers apply; if the claim is carried by sampling, measurement
or engineering records, they do not, and another set of layers is needed, built in the same
shape as Theorem 3.4: find the composition of relations that the claim requires, then
split the composition into a conjunction of factors. The paper does not develop that
construction, it only notes that it can be copied.
For the layers to be used by an account they must yield an operational reading, not
only a definition. The reading is obtained by answering one two-valued or three-valued
question per layer, a question independent of the mathematical content of the artefact.
The kernel question: did the checker, under the given run summary, accept every step
of the derivation and reject every invalid inference? The mode of decision is replay, not
review; a failed replay leaves the kernel column not positive, and a successful replay with
an uncheckable summary is downgraded to pending by Proposition 3.6. The kernel layer
does not look at what the proposition says, only at whether the derivation was legally
accepted.
The translation question: does the formal statement constrain the target proposition
under the target semantics? The mode of decision is a predicate-by-predicate examination
of the definitional level, together with a check that quantifier domains and implicit
premises are written out. The difficulty is not technical but one of object: the target
proposition usually exists only as a natural-language phrase, its semantic boundary is
confirmed by a person, and the confirmation record must be entered in the alignment
column with the confirming subject named. The translation reading is not produced by
the machine alone; it is the only layer of the three that must be signed by human and
machine together.
The understanding question: is there a compression chain with coverage certificates
that lets an account of finite bandwidth answer for the whole cognitive chain? The mode
of decision is to walk the chain: does each layer carry a confirmation record, does each
transfer carry a replayable script, does the tail carry a kernel equivalence record. With
12


<!-- page 13 -->

all three the reading is positive; with a missing item it is a warning; with no content to
answer for it is blank. The understanding reading is never produced by an introspective
judgement of whether one has understood, only by the structure of the certificate.
The three questions together form an executable procedure: replay first, then confirm
predicate by predicate, then walk the chain.
The order cannot be reversed, because
the premise of each step is supplied by the conclusion of the previous one; reversing it
produces readings on the wrong layer, for instance a translation confirmation performed
while the summary is uncheckable yields an alignment conclusion that cannot be traced
to a particular version.
Each of the three questions must be accompanied by who produces it. The kernel
reading is produced by the machine, the translation reading is signed by human and
machine, the understanding reading is produced by the certificate structure and issued
by a person. Omitting the producer makes the same reading carry different weights in
different institutions: some take a translation confirmation for a machine conclusion,
others take an understanding registration for an author’s declaration. Identical readings
with different issuers are not comparable, which is the direct reason Section 6.4 requires
every certificate to have an issuing subject.
One further boundary of the completeness of Theorem 3.4 must be stated: if the
formal statement is not by itself decidable in truth value, for instance because it contains
an undefined predicate symbol with no interpretation, then the translation check has no
object and the second conjunct degenerates into not applicable. Not applicable is not
pass. This paper records not applicable as pending and requires the translation owner
to supply the interpretation of the predicate before confirming. Recording not applicable
directly as pass is the most hidden kind of inflation in an account.
The type supplied by family three deserves a note: the paper gives a type and not a
single instance, because the concrete defects of a checker belong to the governance record
of that program and not to the account of this paper. The cost of that treatment is that
the non-emptiness of family three depends on the existence of public records rather than
on a recomputation here; the benefit is that the paper does not overstep into assessing
any particular implementation. The second boundary of Section 7 has the same origin.
4
Two-Ledger Certification
Chapter 3 split inspection into three layers. This chapter handles a question of book-
keeping: do three layers correspond to three ledgers? The answer is no. Three ledgers
would double-book, since one failure would be entered once in each of two layers and the
reading would be inflated; one ledger would lose the address, since a composite failure
would leave a single total with nothing to assign the remedy to. The correct form is
two ledgers and three columns: the certification ledger carries the kernel column and the
alignment column, the understanding ledger carries the understanding column.
4.1
Two ledgers and three states
Definition 4.1 (Certification ledger and understanding ledger). The certification ledger
records readings endorsed by a machine, in two columns: the kernel column records the
acceptance record of the checker, the checkable state of the run summary and the times-
tamps of review events; the alignment column records the conclusion of the equivalence
check between formal statement and target proposition together with the coverage of that
13


<!-- page 14 -->

check.
The understanding ledger records readings of cognitive progress, taking one of
three states: positive, meaning that a compression chain with coverage certificates exists
and that each layer of the chain carries a confirmation record and a confirming subject;
blank, meaning that there is no established content to answer for; warning, meaning that
there is a statement accepted by the machine whose content is not established, or a formal
statement identified as not constraining the target proposition. The two ledgers are booked
separately, merging into a single score is forbidden, and any occasion that needs a single
reading must declare which column was discarded. [Proved]
Preserved meaning. This fixes machine acceptance and human understanding as two
assets that can diverge, and gives the understanding side a blank state, so that no debt
to book is not read as debt paid. Easily misread as: Thinking that the blank state is
a default positive. Blank means only that there is no content to answer for; it does not
mean that content has been established.
The three states are a reinforcement of this chapter against the common two-ledger
formulation. With only positive and negative, the artefact of family two, kernel passing
and alignment failing, would be booked as negative, while its actual condition is that
there is no content to answer for but the formal statement does not constrain the target
proposition; the address of the latter is the alignment column, not the understanding
column. The third state moves that address back to the column where it belongs and
prevents one failure from being booked twice.
The directions of transition between states must also be registered. Blank may turn
into warning: an artefact that previously had no content to answer for, if later identified
as carrying an accepted but unestablished statement, moves from blank to warning.
Warning may turn into a failure registered negatively, but the understanding ledger of
this paper sets no negative state of its own; the address of failure is carried by the
corresponding column of the certification ledger. The positive state cannot be entered
directly from warning; the missing coverage certificates must first be supplied and then
re-entered through a new confirmation record. Transitions take effect together with the
version freeze, and the readings before and after are kept side by side, the new state never
overwriting the old.
4.2
The ledger encoding
Definition 4.2 (Ledger encoding). A map φ is a ledger encoding if it sends the kernel
layer to the kernel column of the certification ledger, the translation layer to the alignment
column of the certification ledger and the understanding layer to the understanding column
of the understanding ledger, and satisfies three conditions: the set of values permitted in
a column corresponds one to one with the set of readings of its layer; no weight is set
between columns and no weighted sum is taken; every reading in every column carries
its source, machine recomputation, human confirmation or external ledger. φ does not
send the three layers to three ledgers, because three ledgers would book one failure twice.
[Proved]
Preserved meaning. This gives the unique legal landing place of the three layers in
two ledgers, so that layer and ledger stop being used interchangeably. Easily misread
as: Thinking that two ledgers mean two layers. The number of ledgers differs from the
number of layers: ledgers are divided by who endorses, layers by which failure.
14


<!-- page 15 -->

Lemma 4.3 (Non-mergeability). Let a score be recorded at finite resolution with 10k
possible values, and let the number of combinations of the three readings over the class of
artefacts exceed that number. Then no injective scalar encoding maps the three-column
reading to a score; any such encoding assigns one score to two artefacts whose addresses
differ. [Proved]
Proof skeleton. The number of combinations is the product of the numbers of values per
column: kernel three states, alignment three states, understanding three states, whose
product is 3 × 3 × 3 = 27. When that product exceeds the number of values a score
can take, the pigeonhole principle forces any map from combinations to scores to send
two different combinations to one score. Two different combinations are two different
addresses, so no injective map exists.
With a one-digit decimal score the number of
values is 10 and 27 exceeds it, so injection is impossible; raising the resolution to two
digits gives 100 values, which can hold 27 combinations only by count. If the score is
raised to a resolution sufficient for injection, the number of values grows exponentially
with the size of the artefact class and reporting and comparison lose operability. That is
not a technical difficulty but the capacity limit of the score as a carrier.
Preserved meaning. This proves that a single score is not a more compact report
but a carrier of insufficient capacity, turning non-mergeability from a preference into a
counting fact. Easily misread as: Thinking that the lemma only opposes weighted
sums. It opposes any finite-resolution scalar carrying a three-column address, including
rankings, star ratings and composite grades.
Lemma 4.3 rests on a checkable premise: the artefact class is large enough. For a
handful of artefacts an injection may exist by count; but an adjudicating institution faces
artefacts in batches, and the size of the class is exactly where the lemma bites. The paper
therefore claims not necessity but conditionality at small scale. The counting measure
must be stated: 27 combinations come from the product of the value counts of three
columns and do not include repetitions of one combination at different times; repetitions
over time are booked under the timestamp convention and do not enter the combination
count of this lemma.
4.3
The divergence theorem
Theorem 4.4 (Divergence of the two ledgers). There are families of artefacts for which
the two ledgers give incompatible readings: family one, both columns of the certification
ledger pass while the understanding ledger is blank; family two, the kernel column passes
and the alignment column fails while the understanding ledger warns. Hence the two
ledgers can move independently, and any compression of them into a single consensus
account mis-books these families. [Proved]
Proof skeleton.
Family one takes the shape of the artefact of Record 2.2 before the
reduced version: the checker accepts every derivation, the run summary is checkable,
the equivalence check passes, both columns of the certification ledger are positive; but
no account of finite bandwidth traverses the chain, so the understanding ledger is blank.
Family two takes the shape of Record 2.4: the kernel column records the acceptance of the
checker and is positive; the alignment column records that a tautological predicate left the
formal statement unconstraining the target proposition and is failed; the understanding
ledger warns because an unestablished statement exists. The readings of the two families
point in opposite or incompatible directions on the two ledgers; compressed into one
15


<!-- page 16 -->

account, either the blank and the warning of the understanding ledger are discarded, or
the positive reading of the certification ledger is rewritten as untested, and both rewritings
conflict with at least one record of Chapter 2.
Preserved meaning. This proves that machine acceptance and human understand-
ing can both be true while pointing in opposite directions; divergence is a structural
phenomenon of two ledgers both booked honestly. Easily misread as: Thinking that
divergence means one of the ledgers is falsified. On the contrary, divergence appears only
when both are booked strictly.
The weight of Theorem 4.4 rests on Theorem 3.2: a single-layer verdict is impossible,
so any single account must make a choice on families one and two, either treating the
understanding reading as non-existent or rewriting the kernel reading as untested; both
rewritings are bookkeeping errors. Divergence is therefore not a side effect of two ledgers
but a direct consequence of the absence of a single-layer verdict.
Corollary 4.5 (The failure boundary of the consensus account). When the size of cer-
tificates exceeds the organisable bandwidth of inspection, a single consensus account must
discard the understanding reading; after the discard the mark established carried by the
account no longer entails any cognitive content. Hence in the size range of machine proof
the consensus account fails as a tool of adjudication, and separate booking of two ledgers
is not a preference for finer reporting but the minimal form that preserves the account.
[Proved]
Preserved meaning. This upgrades the failure of the consensus account from imprecise
to structurally failed, and names size rather than honesty as the trigger. Easily misread
as: Thinking that the consensus account fails at every scale. At small scale it remains
an effective tool; failure happens only in the range where the bandwidth is crossed.
4.4
The self-limitation of the measure
Note 4.6 (The measure of two ledgers and three columns). This paper says two ledgers
and three columns throughout, never three ledgers.
Promoting a column to a ledger
makes the same failure appear twice: the alignment failure of family two appears once
in the alignment column of the certification ledger and once in the warning state of the
understanding ledger, and the reading is inflated; double booking cannot afterwards be
distinguished from two independent failures, and the ledger loses attributability. [Proved]
Preserved meaning. This locks the measure of the whole paper so that cross-chapter
citation does not double count through a drift of wording. Easily misread as: Thinking
that the dispute over the measure is a word game. The same fact booked twice and booked
once yields different failure rates on review; that is a difference of account, not of wording.
The remark also binds the rest of the text: the line count of the ledger in Chapter 8 is
counted by statement and not by ledger, and the concluding sentence of Chapter 9 must
be written as two ledgers and three columns and may not fall back to three ledgers.
4.5
A walk through one entry
How the abstract two ledgers and three columns are written on a concrete artefact is
shown by one walk.
Let an artefact carry these readings: the checker accepts every
derivation within the given clock, the version hash and the dependency hash of the run
summary are present, the environment fingerprint can be reconstructed; the alignment
16


<!-- page 17 -->

check covers every key predicate, but the definitional level of one predicate contains a
disjunct that is true by definition, so that the predicate does not constrain the target
condition; the compression chain has three layers, the first and the second carry confir-
mation records and transfer scripts, the third lacks the kernel equivalence record at its
tail.
The kernel column books two entries: the acceptance record positive, the checkability
of the summary positive. The alignment column books one negative: the coverage is
complete, but the tautological disjunct voids the constraint, so the conclusion of the check
is failed, with the number of the predicate table and the line number of the tautological
item attached. The understanding column books a warning: the chain exists but lacks
the tail equivalence, so formally it is incomplete and cannot be recorded positive; and
because an accepted but unestablished statement exists, blank is also excluded.
Read together, the three columns give an unambiguous disposition: the kernel layer
needs no rework, the alignment layer needs the translation owner to reconfirm the target
condition with respect to the tautological disjunct, and the understanding layer needs
the tail equivalence record supplied.
Compressed into a single total, the disposition
degenerates into partly passing, reinforcement recommended, and three distinct pieces of
work by three distinct owners collapse into a sentence nobody can be assigned. That is
Lemma 4.3 on a concrete artefact: the score is not inaccurate, the score cannot assign.
One entry is easily lost in the walk: the record of environment reconstruction must
carry a time point. The same version rebuilt at different times may yield different envi-
ronments, since a dependency mirror may change, and if only reconstructable is recorded
without when, a recomputer working at another time reaches a different conclusion and
misjudges the kernel column. Every reading of the kernel column must therefore carry
its time point, which has the same source as the timestamp convention of Chapter 2.
The independence of the two ledgers has one further premise that is easily overlooked:
the two ledgers must be issued by different people. If the same person issues the kernel
certificate and the understanding registration, the two ledgers remain formally separate
but are substantively merged, since the issuer’s judgement becomes a common source of
error and the divergence construction will not occur on his artefacts. This paper therefore
writes distinct issuing subjects into the operative requirement of Definition 4.1 and not
merely into the recommendation of Remark 6.5.
5
The Scale of the Debt of Understanding
Chapter 4 put the understanding column in a ledger of its own. This chapter handles
its dimension: how large the debt is, whether it can be cancelled by an expansion of
bandwidth, whether it can be cancelled by compression. Two theorems sit at the two
ends, one giving the rigidity of a lower bound, one giving the conditionality of an upper
bound, and between them a lemma of dimensional bridging that prevents the two from
being joined in a circle.
5.1
Bandwidth rigidity
Theorem 5.1 (Bandwidth rigidity). For any computable upper-bound function on band-
width there exists a true universal arithmetic sentence all of whose proofs in a given
sound system exceed that bound. Hence the debt of understanding cannot be eradicated
by a larger bandwidth; it can only be relocated. [Proved]
17


<!-- page 18 -->

Proof skeleton. Fix a sound formal system S rich enough to express arithmetic, with a
decidable proof relation and enumerable proofs. Suppose a computable g exists such that
every true universal arithmetic sentence of description length at most n has an S-proof
of length at most g(n). Take any universal arithmetic sentence φ of description length at
most n. Enumerate all S-proofs of length at most g(n) and test whether their last line is
φ: if φ is true, the assumed bound guarantees a hit; if φ is false, soundness guarantees
no proof of φ exists and the search comes up empty. Both searches are finite, since there
are finitely many proofs below the bound, so a decision procedure for the set of true
universal arithmetic sentences would follow. That set is the universal arithmetic level,
whose undecidability follows from the standard reduction of the halting problem; the
existence of a decision procedure would break that reduction, a contradiction. Hence no
such g exists.
Preserved meaning. This draws the absolute boundary of the strategy that a person
must traverse a proof in person, however bandwidth grows and however machines acceler-
ate. Easily misread as: Thinking that rigidity denies intelligibility. It denies traversal,
not understanding; Section 5.3 gives the non-traversing path.
The range of Theorem 5.1 is fixed by three premises: soundness of the system, decid-
ability of the proof relation, computability of the bound function. If any is missing the
argument fails. If the bound function were allowed to depend on an uncomputable oracle
of decision, the search would no longer be a finite process and no contradiction would
arise; if the system were unsound, the step which says that a false sentence leaves the
search empty would fail. The paper therefore claims rigidity not for every proof system
but for the class that is sound with a decidable proof relation, which happens to cover
the mainstream formal systems of the day.
Long proofs in history give a comparison: Wiles’s proof of Fermat’s last theorem was
published after two years of repair (Wiles 1995; Taylor and Wiles 1995), and the machine-
assisted proof of the Kepler conjecture consumed years of formalisation engineering (Hales
2008). These precedents show that long proofs exist on both the manual and the machine
side; what the rigidity theorem says is that on neither side does a uniform computable
bound on length exist.
Rigidity survives hardware acceleration and algorithmic improvement. Acceleration
shortens the time needed to traverse a unit string of symbols; it does not change the
existential fact that some true universal sentence has all its proofs beyond a given com-
putable bound. As long as the bound function remains computable, the new rate after
acceleration can be written as a value of that function, and the contradiction construction
stands unchanged. Rigidity denies the expectation that bandwidth will grow until every
proof can be traversed, not the speed of traversal itself; speed may keep rising, while the
feasibility boundary of traversal as a strategy of acceptance does not extrapolate with
speed.
5.2
The dimensional bridge
Lemma 5.2 (Dimensional bridge). Proof length and chain depth are two dimensions:
the former is the length of a string of symbols, the latter the number of levels of confir-
mation. No general computable conversion maps the former to the latter; were there one,
the uniform forecast of Section 5.4 would follow and would conflict with Theorem 5.1.
[Proved]
Proof skeleton. If a computable conversion h existed mapping the length of any proof to
18


<!-- page 19 -->

an upper bound on the depth of its compression chain, then multiplying h by the cost
of one layer of confirmation from Section 5.3 would give an upper bound on the debt of
understanding for every artefact; that bound would be a computable function of descrip-
tion length, so the argument of Section 5.4 would hold and conflict with Theorem 5.1.
Hence h does not exist.
Preserved meaning. This blocks the direct identification of a long proof with a large
debt, and equally blocks reading a shallow chain as a short proof. Easily misread as:
Thinking that the two dimensions are unrelated. They are related on concrete artefacts;
what does not exist is a general computable conversion.
The lemma is the structural hinge of the chapter. Without it, Sections 5.1 and 5.3
would be read as two directions of one theorem, and the reader would ask whether rigidity
saying that proofs must be long and bounded compression saying that the debt may be
small are in contradiction.
They handle different dimensions: rigidity handles string
length, boundedness handles levels of confirmation. An artefact may have an extremely
long proof and an extremely shallow chain, as Record 2.3 shows, or a short proof and a
very deep chain, as in artefacts that rewrite their dependencies layer upon layer.
5.3
Bounded compression
Theorem 5.3 (Bounded compression). Suppose an artefact carries a compression chain
with coverage certificates: each layer of the chain carries a confirmation record and a
register number, each transfer between layers carries a machine-checked script and a
checker version, and between the conclusion at the tail and the target conclusion there is
a kernel equivalence check. Then the debt of understanding is bounded by the depth of
the chain multiplied by the cost of one layer of confirmation, independently of the length
of the derivation; the cost of building the chain does not enter that bound and is booked
separately as engineering cost. [Proved]
Proof skeleton. The three replayable items of the coverage certificate, the confirmation
within a layer, the transfer script and the equivalence at the tail, guarantee that every
link can be inspected independently by a third party. The total cost of inspection is the
sum of the costs of the links, and each link’s cost depends only on the complexity of the
confirmation act, not on the length of the derivation, so the bound holds. The cost of
building the chain is another account: it is incurred before the artefact arrives, borne
by the builder, and does not enter the debt on the side of acceptance; if the building
cost were counted into the acceptance bound, the bound would swing violently with the
building strategy and lose comparability.
Preserved meaning.
This turns whether compression is possible from luck into a
checkable structural property, and states that the bound covers only the cost on the side
of acceptance. Easily misread as: Thinking that compression lowers the threshold of
truth. Compression lowers the cost of acceptance; it changes neither the truth value of
the proposition nor the decision of the kernel layer.
Theorem 5.3 has one premise left out of the bound: the equivalence check at the
tail must be decided by the kernel and not by human reading. If the tail equivalence is
confirmed by reading, the cost of that link returns to the dimension of bandwidth and
the bound fails; this is the link most easily skimped in engineering, and it is the reason
the conditions of admission in Chapter 6 require the understanding registration to carry
the kernel equivalence record at the tail.
19


<!-- page 20 -->

5.4
The expansion bound and the absence of a uniform
forecast
Lemma 5.4 (Expansion bound). Suppose every layer of the chain carries its confirmation
and every transfer its script, and suppose the wrapping within a layer is such that each
expansion multiplies the number of symbols by at most c, a system constant given by the
macro-expansion rules of the formal language. Then the chain expands into a proof of
length at most cd times the description length, where d is the depth of the chain; that
bound is computable as a function of d and the description length. [Proved]
Proof skeleton. Expand layer by layer: replacing the outermost macro by its definition
body multiplies the symbol count by at most c; repeating over d layers multiplies the
total length by at most cd and then by the initial description length. The expansion is
determinate and finite, so the result is a legal proof; its bound depends only on d, c and
the description length, all three of which are computable readings.
Preserved meaning. This reconnects the compression chain to the proof, so that chain
depth as a bookkeeping quantity does not come loose from proof length as a mathematical
quantity. Easily misread as: Thinking that the expansion bound yields a practical
algorithm. It yields an existential bound; the expansion is impractical, which is precisely
why compression exists.
Corollary 5.5 (No uniform forecast). No computable function gives, for every artefact
of description length at most n, a uniform upper bound on the depth of its coverage chain.
[Proved]
Proof skeleton. Suppose such a computable h existed. For any artefact of description
length at most n its chain depth would be at most h(n); by Lemma 5.4 its chain would
expand into a proof of length at most ch(n) times n. That expression is a computable
function of n, so every true universal arithmetic sentence would have a proof within that
length, conflicting with the rigidity of Theorem 5.1. Hence h does not exist.
Preserved meaning. This shows that the capacity to compress cannot be promised
in advance: an institution cannot issue a redeemable guarantee that every artefact can
be compressed to depth k; the conclusion follows from the rigidity theorem through the
expansion lemma and does not rely on the semi-decidable argument of enumerating candi-
date chains. Easily misread as: Thinking that compression is unreliable. Compression
is reliable on concrete artefacts; it simply cannot be forecast uniformly.
Corollary 5.5 has a direct policy consequence: an institution that budgets by an aver-
age depth of compression will meet a budget rupture on encountering an incompressible
artefact. The sound way of booking is to register the depth artefact by artefact, not to
assign a constant per class; this is consistent with the explicit cut among the five rules of
registration in Chapter 6, where every rejected entry carries a specific reason code and
not a loose one.
Table 5.1 fixes the arithmetic of the upper bound in units of the normalised cost of
one layer of confirmation c0. The bound rises linearly in depth and is independent of the
length of the derivation; as a comparison, traversal cost rises linearly in the number of
lines. Both growth exponents equal 1.00 on their own size variable, and the difference
lies in the variable: the first is a number of lines that cannot be organised, the second a
number of confirmation levels that can be counted.
20


<!-- page 21 -->

beyond bandwidth
size of the derivation (lines)
cost of acceptance
traversal cost ∝lines
unbounded beyond the wall
chain cost ∝depth
bounded everywhere
organisable human bandwidth
Figure 5.1: Rigidity and compression on one plane. Traversal cost grows with the length of
the derivation and does not converge once the bandwidth is crossed; the cost of walking a
compression chain grows only with its depth, which is why compression relocates the debt
instead of erasing it.
Chain
depth
Upper bound
(c0 units)
Traversal of
the same
artefact
What the row shows
1
1
223.68
a single confirmation already
beats traversal
2
2
223.68
depth adds a constant, not a
factor of lines
3
3
223.68
the bound stays independent
of derivation length
4
4
223.68
the same for deeper chains
5
5
223.68
linear in depth, exponent 1.00
on depth
Table 5.1: The bound of Theorem 5.3 in units of one layer of confirmation, against the traversal
cost of the artefact of Record 2.3, whose reduced version retains 0.45 per cent of the original.
The bound covers the cost on the side of acceptance only; the cost of building the chain is borne
by the builder and is not entered here.
21


<!-- page 22 -->

5.5
Two records read together
Reading 5.6 (A reading on a large-scale instance of compression). Records 2.2 and 2.3
read together give the first large-scale instance of Theorem 5.3: an artefact of the order
of ten million lines produced a reduced form two orders of magnitude smaller within five
days, the ratio of the two versions being 223.68, the reduced version retaining 0.45 per
cent of the original and cutting 99.55 per cent. By Theorem 5.3 the upper bound of its
debt of understanding moves from the length of the derivation to the depth of the chain;
by Corollary 5.5 that move cannot be guaranteed in advance for any class of artefacts.
Reporting both readings together is honest bookkeeping; reporting only one is laundering.
[Measured]
Preserved meaning. This gives a dated reading of scale as evidence that Theorem 5.3
has an instance, not as a proof of the theorem. Easily misread as: Thinking that the
reading proves the existence of a compression chain. It proves the existence of a reduced
form; whether the reduced form constitutes a chain with coverage certificates must be
decided by the confirmation records on each layer.
The reading must be cited together with its evidential status: it is evidence, not a
theorem. Any downstream argument citing Reading 5.6 must cite both that status and
the line numbers of Chapter 2; using a measurement as a theorem is the first kind of
overstepping this paper’s discipline forbids. The ledger of Chapter 8 therefore lists the
measured entries separately and does not count them together with the proved ones.
5.6
The conjunctive use of the two theorems
Rigidity and bounded compression make sense only when used together; either alone
yields a wrong conclusion. Four misuses are named here.
Misuse one, rigidity alone: the conclusion drawn is that the debt of understanding
cannot be eradicated, therefore no machine proof can be accepted. That exceeds the range
of Theorem 5.1, which denies the strategy of traversal and not the path of compression;
reading cannot be traversed as cannot be answered for turns a question of method into a
question of possibility.
Misuse two, boundedness alone: the conclusion drawn is that wherever a compression
chain exists the debt is small. That also oversteps. The bound of Theorem 5.3 presupposes
all three items of the certificate and covers only the cost on the side of acceptance; if the
cost of building the chain is so high that nobody bears it, the bound is small but there
is no chain to walk, and the debt is not reduced. The existence of a compression chain is
a condition, not a norm.
Misuse three, taking the two theorems for the two faces of one: hence the conclusion
that rigidity speaks of long proofs and boundedness of short ones, so long proofs cannot
be compressed. That confuses the dimensions. The bridging lemma of Section 5.2 has
already shown that no general computable conversion exists between them: a long proof
may have a shallow chain, as Record 2.3 shows, and a short proof a deep chain, as with
dependence rewritten layer upon layer.
Misuse four, using an average chain depth as a budget constant: this directly violates
Corollary 5.5. A computable average exists, but the proposition that every artefact can be
compressed to that average cannot be forecast; budgeting by the average is equivalent to
reserving nothing for incompressible artefacts, and the budget ruptures on meeting them.
The sound practice is to register depth artefact by artefact and keep the uncertainty inside
22


<!-- page 23 -->

the account rather than outside the budget.
The common shape of the four misuses is a single theorem carrying work that belongs
to a conjunction.
The three-layer structure and the two ledgers with three columns
require conjunction for the same reason: every single conclusion has a family of failures
it cannot cover, and the address of that family is the one part of the account that cannot
be conceded.
The independence of the bound from the length of the derivation is easily read as the
deeper the chain the better. The opposite holds: the deeper the chain, the higher the
cost of confirmation on the side of acceptance. The point of compression is to replace
an untraversable derivation with replayable transfers, not to minimise depth. The real
comparison is between two quantities, the cost of walking the chain and the cost of
traversal. The former grows linearly in depth with a small coefficient; the latter grows
with the length of the derivation and does not converge once the bandwidth is crossed.
Walking the chain is chosen because it stays bounded outside the bandwidth, not because
it is cheaper in every case.
Corollary 5.5 is often misread as compression being unreliable. The more accurate
reading is that the reliability of compression is artefact-level and not class-level. Artefact-
level reliability means that the chain of a particular artefact can be inspected link by link
with a determinate conclusion; class-level unreliability means that no computable depth
bound holds for the whole class. The two do not conflict, just as every number being
testable for primality does not conflict with the absence of a uniform formula deciding
all numbers.
One corollary of the bridging lemma deserves a line of its own: since no general
computable conversion exists, any institution that uses proof length as a proxy for debt
is using a biased proxy. Bias is not in itself an error; the error is not declaring the bias.
Once declared, the proxy remains usable, but its conclusions must be qualified by the
type of artefact and may not be compared across types.
6
The Verdict Protocol
Chapters 3 to 5 gave the structure; this chapter lands it as an institutional interface:
which certificates admission requires, which script-checkable rules registration must sat-
isfy, where people are responsible, and how a rejection leaves a trace. The aim of the
interface is not to raise strictness but to let the sentence it has been proved be re-inspected
afterwards by a third party down to a concrete certificate. This chapter is a rewritten
whole: it follows the conjunctive use of the two theorems in Chapter 5 and precedes the
boundary declarations of Chapter 7.
6.1
The three conditions of admission
Definition 6.1 (The three conditions of admission). An institution adjudicating machine
proofs admits an artefact exactly when it receives three certificates at once: the kernel
certificate, the acceptance record of the checker on the derivation, the checkable items of
the run summary, the version hash, the dependency-closure hash and the environment
fingerprint, and the kernel equivalence record at the tail of the chain; the alignment audit,
the record of the equivalence check between formal statement and target proposition, whose
coverage must include the definitional level of every key predicate; and the understanding
registration, the registration of coverage certificates, recording chain depth, the cost of
23


<!-- page 24 -->

one layer of confirmation and the identity of the confirming subject, together with the
three-state reading of the understanding column. [Proved]
Preserved meaning. This translates the structural conclusions of the three layers into
three certificates that can be sent and received, so that admission becomes an act with a
checklist rather than a judgement. Easily misread as: Thinking that three certificates
complete means the proof holds. Completeness of the three means each layer has an
owner, not that the target proposition is true.
Definition 6.1 hangs the checkable items of the run summary on the first certificate
instead of listing them as a fourth. The reason is Section 3.5: a supply-chain failure and
a kernel failure cannot be distinguished at the level of the artefact, both appearing as an
untrustworthy acceptance record, so listing them separately would make an institution
re-check the same fact in two places. The cost is a heavier first certificate; the benefit is
that the number of certificates stays in correspondence with the number of layers, and a
reader need not convert between two numbering schemes.
The address of failure corresponding to each certificate can be read directly from
the three families of Section 3.4: family one, kernel pass, alignment pass, understanding
blank, can be stopped only by the understanding registration; family two, kernel pass,
alignment fail, only by the alignment audit; family three, alignment pass, kernel fail, only
by the kernel certificate. The admission checklist can therefore be remembered by who
can stop whom rather than by number.
The interface between the admission checklist and the settlement fields of the protocol
layer is given in Paper H, Chapter 5: this paper fixes only the form of certificates on
the side of acceptance and their issuing subjects; the redemption rate, the conversion
of equipollent certificates and the clearing rules once certificates enter the review chain
belong to H and are not re-established here. The correspondence at the interface is:
the kernel certificate and the alignment audit correspond to the two columns of the
certification ledger, the understanding registration to the understanding ledger; the review
act in H takes the readings registered here as its input, and does not retroactively book
the missing items of this paper.
6.2
Independent soundness
Theorem 6.2 (Independent soundness of the three conditions). Each of the three condi-
tions of admission excludes a non-empty family of failing artefacts, and the conjunction
of any two does not exclude the family excluded by the third. Hence the three conditions
cannot compensate for one another. [Proved]
Proof skeleton. By Theorem 3.5, family one, kernel pass, alignment pass, understanding
blank, is excluded by the understanding registration while the kernel certificate and the
alignment audit let it through; family two, kernel pass, alignment fail, is excluded by
the alignment audit while the kernel certificate and the understanding registration let it
through; family three, alignment pass, kernel fail, is excluded by the kernel certificate
while the alignment audit and the understanding registration let it through. The three
families are non-empty, so each condition carries weight on its own; take any two and
there is always a family stopped by the third and passed by those two, so they cannot
compensate for one another.
Preserved meaning. This gives the evidence of minimality for the admission checklist,
so that adding a fourth certificate becomes an act requiring argument rather than habit.
24


<!-- page 25 -->

Easily misread as: Thinking that the theorem proves sufficiency. It proves that each
of the three is necessary and none can be substituted; sufficiency is given by the exactly
when of Definition 6.1 and not by this theorem.
The minimality is underwritten by Theorem 3.2: if admission could be completed
with fewer than three certificates, a single-layer verifier would exist that folds the verdict
of the missing layer into the others, contradicting that theorem. Three is therefore not a
preference about checklists but the only form left after the single layer is excluded.
The proof uses one fact not restated in this chapter: the three families were con-
structed in Section 3.4, and the understanding reading of family two is blank rather than
failed. Reading blank as failure would make family two excluded by the understanding
registration as well, weakening independence to two are enough and voiding the theorem.
The dependence crosses chapters, so the three-state distinction of Section 3.4 carries
weight here and is not a matter of wording.
6.3
The checkable form of registration
Script-checkable rules of registration have counterparts in the practice of proof engineer-
ing: formalisation projects usually require reproducible build scripts, version pinning and
dependency lists (Harrison 2009); this paper abstracts such engineering conventions into
five rules independent of any particular tool.
Proposition 6.3 (The checkable form of registration). The registration of admission
certificates reduces to five script-checkable rules: first, version freeze, the hash of the rule
book and its timestamp are written before the first entry, and no retroactive adjustment
is accepted after the freeze; second, explicit cut, every rejected entry carries a specific
reason code and no loose reason is accepted; third, monotone timestamps, a recomputed
entry cites the identifier of the entry recomputed and overwriting is forbidden; fourth,
backfill detection, an entry whose content changes after a later entry puts the ledger into
a contaminated state from which it cannot clear itself; fifth, retry counting, the number
of re-inspections of one artefact is booked, and a changed verdict displays the original
verdict side by side. [Proved]
Preserved meaning. This moves the force of registration from argument to checkability:
a violation can be pointed out by a script without dispute. Easily misread as: Thinking
that the five rules solve any technical problem of any layer. The five rules guarantee
attributability, not correctness.
Definition 6.4 (External anchor). A sequence of time points is an external anchor of
a ledger if the digest at each time point is kept by a third party outside the ledger and
can be retrieved. The scripting of backfill detection presupposes an external anchor: only
by comparing an entry’s digest with the anchor does content changing after a later entry
become a decidable event; otherwise a change cannot be distinguished from the initial
state. [Program]
Preserved meaning. This turns the fourth rule from a wish into a conditional check and
states that the condition is an external anchor rather than a stronger hash chain. Easily
misread as: Thinking that a hash chain detects backfill by itself. A self-certifying hash
chain remains self-consistent under wholesale backfill; only an external anchor breaks
that consistency.
25


<!-- page 26 -->

Definition 6.4 carries the label program, because the engineering form of an external
anchor, who keeps it, how it is retrieved, how a failed retrieval is booked, has no worked
example yet. The restart condition is: obtain one worked example of an external anchor
for any public ledger, and have that anchor actually used in at least one subsequent
dispute over backfill.
Until then the fourth rule is executed in declarative form: an
institution must publish its scheme for an external anchor, the declaration itself can be
checked, and the capacity to detect takes effect once the anchor lands.
Kernel
Alignment
Understanding
Outcome
Reason code
present
present
present
admit
none
present
present
absent
reject
understanding warning
present
absent
present
reject
alignment failure
absent
present
present
reject
kernel failure
absent
present
absent
reject
missing item: kernel
present
absent
absent
reject
missing item:
alignment
absent
absent
present
reject
missing item: kernel
absent
absent
absent
reject
missing item: all three
Table 6.1: The decision table of admission over the eight combinations of the three certificates.
One row admits and seven reject; the reason code names which layer failed rather than which
form was incomplete.
6.4
The place of people
Note 6.5 (The place of people). Each of the three layers has a human entrance, and the
entrance is not inside the layer. In the kernel layer a person answers for the governance
of the checker and the response to defects; in the translation layer a person answers for
the semantic confirmation of the target proposition and the exclusion of neighbouring
variants; in the understanding layer a person answers for the confirmation of each layer
of the chain and the issuance of coverage certificates. Decisions inside the layers are
produced by machine recomputation, and any natural-language opinion of adjudication
must first be converted into a certificate-like artefact with pinned commands and evidence
pointers and enter the account only after recomputation. [Proved]
Preserved meaning. This assigns a responsible subject to every layer while forbidding
people to jump the queue inside a layer: the role of a person is to issue certificates and
govern programs, not to pronounce. Easily misread as: Thinking that people have
withdrawn from adjudication. They have not withdrawn; they have moved from judge
inside the layer to responsible party outside it.
The policy form of the remark is writable: every certificate of the admission checklist
must have an issuing subject, and the issuing subject answers for the checkability of the
certificate. When a certificate is overturned by recomputation, responsibility returns to
the issuing subject, not to the machine. Pushing responsibility onto the machine is the
commonest evasion in bookkeeping, because a machine cannot be held to account while
a certificate can be withdrawn.
26


<!-- page 27 -->

6.5
Rejection paths and their timing
Admission has a checklist, rejection must have one too. This section gives four paths of
rejection and their timing, so that rejected is also an event that can be booked, appealed
and re-inspected rather than an attitude.
The first path, rejection for a missing item. If any of the three certificates is missing
the institution may not admit, the reason code is missing item, and the entry must state
which field of which certificate is missing. Rejection for a missing item involves counting,
not judging, so it may not be closed with a loose reason such as incomplete material.
The second path, replay failure.
If the replay of the kernel certificate returns a
rejection or a timeout, the institution records the kernel column as not positive. A replay
failure must carry the failing step number and the checker version, so that the failure can
be reproduced by a third party; a failure that cannot be reproduced is downgraded to
pending by Proposition 3.6 and may not be judged a failure outright.
The third path, alignment not covered. If the alignment audit gives a conclusion but
its coverage excludes the definitional level of some key predicate, the institution records
the alignment column as pending. Pending differs from failure: pending means the check
was insufficient, failure means the check said no.
The burden of proof on appeal is
opposite for the two.
The fourth path, chain not established.
If the three items of the understanding
registration are incomplete, or a transfer script cannot be replayed, the institution records
the understanding column as warning. On this path the institution may not substitute
the author’s declaration of readability for walking the chain, because a declaration is not
a certificate.
Two hard constraints govern the timing. First, the three certificates must be sub-
mitted within one frozen window; certificates submitted across windows are booked
separately under the timestamp convention of Chapter 2 and may not be merged into
one admission event. Second, a re-inspection must cite the original verdict: the second
admission of one artefact must display the conclusion and reason code of the first, and a
new conclusion may not overwrite the old. The second constraint is a direct application
of the third of the five rules, and its effect is to make a changed verdict a visible event
instead of a silent replacement.
When a rejected entry enters appeal, the burden of
proof is distributed by column: rejections of the kernel and alignment columns require
the institution to produce replay records and the coverage of the check, while a warning
of the understanding column requires the party claiming the chain to add the kernel
equivalence record at the tail; the burden does not shift with the reason code.
The checklist of three certificates is closed: an institution may not add a fourth by
requiring one more explanation, unless the addition can prove, by a construction shaped
like Theorem 3.5, that a family of failures exists which only it excludes. The purpose of
the constraint is not to limit institutions but to protect the readability of the checklist:
once a checklist can be extended at will, an issuer can never be sure of having submitted
everything, and admission degenerates into discretion.
The other face of Remark 6.5 is the feasibility of accountability. When a certificate is
overturned by recomputation responsibility returns to the issuing subject; for that rule
to be executable the issuing subject must be a nameable person or institution and not
a team or a project. Anonymous issuance is common in practice, and its consequence is
not that certificates become false but that they cannot be held to account, so that the
whole chain loses the capacity to redeem in a dispute.
27


<!-- page 28 -->

Theorem 6.2 has another reading worth writing for process designers: it does not
say all three are needed, it says each corresponds to a hole that nobody else can stop.
Family one is stopped only by the understanding registration, family two only by the
alignment audit, family three only by the kernel certificate; the checklist can therefore be
remembered by who can stop whom instead of by number.
7
Boundary Declarations and Unfinished Items
This chapter lists separately what the paper cannot claim. A declaration is not a dis-
claimer but a marking of range: each item names a direction the paper does not cover,
so that a reader can judge whether a citation oversteps.
7.1
Five boundaries
The first: uncheckable in this paper always means uncheckable by a given structure
of adjudication and never implies uncheckable by any future structure. The three-layer
decomposition stays open to future structures; a new layer enters the register only through
an independence construction shaped like Theorem 3.5, that is, only by exhibiting a family
of artefacts that fails exactly the new layer.
The second: the paper judges no concrete proof and no concrete checker. Until their
adjudicating procedures close, the events of Records 2.2 and 2.4 are read here only as
structural classifications; the paper announces neither that a conjecture has been proved
nor that an artefact has been falsified.
The third: the paper contains no empirical forecast. Every conclusion is a conditional
on size: if the size crosses the bandwidth the consensus account fails, if it does not it still
suffices. The paper asserts nothing about future line counts and nothing about how an
institution will act.
The fourth: the account structure does not cover the allocation of costs. Who pays for
the kernel recomputation, who for the alignment audit, who for building the compression
chain, are questions of institutional economics; the paper claims only that these costs
must be booked, not how they should be shared.
The question of sharing is left as
Program 7.3.
The fifth: the paper does not claim that two ledgers and three columns are the only
legal encoding. The encoding of Section 4.2 follows the principle that ledgers are divided
by endorsement and layers by failure; if another encoding satisfies both no double booking
and no lost address, the paper does not reject it and requires only that it pass the capacity
test of Lemma 4.3.
7.2
Unfinished items
Program 7.1 (Translatability of non-human structures). If a machine forms interme-
diate abstractions in large-scale generation that humans have not named, whether those
structures can be translated back into the constrained language of human criteria is a for-
malisable question: given a description of a machine abstraction and a criterion algebra,
decide whether a structure-preserving translation exists. The paper gives no conclusion.
The restart condition is: obtain a sample of a machine-generated intermediate abstraction
not yet named by humans, together with one worked example either of a translation back
to a criterion or of a proof of non-translatability. [Program]
28


<!-- page 29 -->

Preserved meaning. This compresses a question usually left as rhetoric, whether the
machine is thinking something humans do not understand, into a decidable problem of
existence of translation. Easily misread as: Thinking that the paper claims machine
abstractions are untranslatable. It claims only that the question can be formalised; the
conclusion is open.
Program 7.2 (The layers of multibranch translation). The proof skeleton of Theorem 3.4
is given for a single-branch map, one formal statement corresponding to one target propo-
sition. If one formal statement corresponds under the target semantics to several inequiv-
alent readings, for instance through implicit coercions or undeclared quantifier domains,
the translation layer must be verified branch by branch and the layer may split into several
sub-layers. The paper gives no structure for the split. The restart condition is: obtain an
actual artefact of multibranch translation whose branches can be recomputed separately.
[Program]
Preserved meaning. This registers the gap left at the end of Section 3.3 as an entry, so
that the reader knows where the gap lies without guessing. Easily misread as: Thinking
that multibranch cases are rare. In artefacts whose natural-language formulation is loose,
multibranch is the norm rather than the exception.
Program 7.3 (The account of cost allocation). The fourth boundary of Section 7.1
declares that the paper does not cover cost allocation. The item is left as a program: give
a rule of allocation by which the cost of issuing the three certificates can be assigned to
the beneficiary and which remains traceable when an artefact is overturned. The paper
gives no rule. The restart condition is: obtain the actual fee and recovery records of any
adjudicating institution, so that a rule of allocation can be reconciled with a real account.
[Program]
Preserved meaning. This registers the gap of institutional economics explicitly, so that
readers do not take the account structure for a complete institutional design. Easily
misread as: Thinking that costs are unimportant. Cost decides whether certificates are
actually issued; a certificate requirement that costs nothing is no requirement at all.
7.3
How the boundaries are to be used
The point of a boundary declaration is not to disclaim but to give a citation a test:
before citing a conclusion, ask whether the four premises of its chapter hold in the citing
context. If they do not, cite its weakened form rather than its literal wording.
Concretely, citing Theorem 3.4 requires that the object be a proof artefact; citing
Theorem 4.4 requires that both ledgers be booked honestly; citing Theorem 5.1 requires
a sound system with a decidable proof relation; citing Theorem 6.2 requires that the
three families exist. Each premise has an address, and with one missing the conclusion
is downgraded to a program and must be cited under that label, not used downstream
as proved.
The cost of that practice is heavier citation: every conclusion carries its premise. The
benefit is that accounts do not cross-contaminate: a downgraded conclusion will not be
taken in another paper for a universal theorem, which avoids the familiar drift in which a
conclusion is a conditional in one place and a universal claim in another. A downgraded
citation must mark the program status at its ledger address; citing it as proved without
that mark is treated as an error of account and returned by the review step.
29


<!-- page 30 -->

Programs 7.1 and 7.2 share a boundary: both set the existence of a nameable sample
as their restart condition, not the existence of an argument. The purpose of that design
is to keep conjectural entries outside the reach of argument, since an argument can be
refined endlessly without landing while a sample cannot. Any program whose restart
condition is an argument will stay in the literature as a citable ornament, and the paper
closes that door.
8
The Ledger and the Consistency Check
The ledger is arranged by chapter and its labels take only three values, proved, measured
and program. Anything in the ledger but not in the text is a defect, and anything in the
text but not in the ledger is a defect as well. The chapter contains no derivation, only
registration and checking; every row of Table 8.1 points back to a numbered statement
of the text, and every item of Table 8.2 can be checked by a script.
Of the six items in Table 8.2, the fourth and the first constrain each other: if the
measure drifted back to three ledgers, the row count of the ledger would inflate because
one layer would be split into two ledgers, and the fourth item would fail at once. Both
passing together shows that the measure and the row count are internally consistent.
The row count of Table 8.1 is counted by statement and not by ledger. That choice
is decided by Remark 4.6: there are only two ledgers, three columns, and statements are
counted by their natural numbering. Counting by ledger would count one failure twice,
the row count would be inflated, and an inflated count would hide the real gap.
Two rules of compilation must be stated, or the ledger will be read as an arbitrary
list. First, one row corresponds to one numbered statement, and a number that recurs
is recorded only at its first occurrence; a repeated citation does not open a new row, or
the count would inflate through repetition of narrative. Second, the label takes the proof
status of the statement and not its tone in the text; a sentence introduced by narrative
still counts as proved if it really has a proof skeleton, and the converse holds.
Table 8.1 has thirty-three rows, twenty-two proved, seven measured and four pro-
grams. The row count is a recomputable number: extract every numbered statement
of the text and count after removing duplicates, and thirty-three results. A reader who
counts differently can only differ in two places, either by counting a repeated citation as
a new row, or by counting a numbered record as a statement; both differences can be
located by the two rules of this chapter.
9
Conclusion
The conclusion can be said in one sentence: in the age of machine proof, proved is not a
mark but two ledgers and three columns, the kernel column and the alignment column
on the certification ledger, the understanding column on the understanding ledger; with
any column absent, redemption fails.
The decomposition theorem gives the definition of the three columns, the irreducibility
theorem the evidence that none can be dropped, the ledger-encoding lemma the reason
there are not three ledgers, the divergence theorem the reason for separate booking,
the rigidity and compression theorems the lower and the upper bound of the debt of
understanding, and the three conditions of admission with the five rules of registration
the institutional form. The interfaces among the chapters are four sides of one sentence:
30


<!-- page 31 -->

No.
Statement
Label
Address
2.1
Record: several hundred machine-assisted proofs, about forty per cent formally
verified
measured
Ch. 2
2.2
Record: a ten-million-line artefact announced, no human-readable paper
measured
Ch. 2
2.3
Record: a 76,000-line reduced version five days later, 99.55 per cent cut
measured
Ch. 2
2.4
Record: preprint identifies a tautological geometric predicate, kernel previously
passing
measured
Ch. 2
2.5
Record: note on the measures of date and line count
measured
Ch. 2
2.6
Record: timestamp convention, announcement and text booked apart
measured
Ch. 2
3.1
Definition: single-layer verifier, one decision covering kernel and translation
proved
3.1
3.2
Theorem: no single-layer verdict, two entries, halting and undefinability of truth
proved
3.1
3.3
Definition: the quadruple of a proof artefact and the three-part relation of
inspection
proved
3.2
3.4
Theorem: decomposition, inspection is a complete conjunction of three layers
proved
3.3
3.5
Theorem: irreducibility, three families each failing exactly one layer
proved
3.4
3.6
Proposition: an uncheckable run summary downgrades the acceptance record to
pending
proved
3.5
3.7
Note: completeness of the three layers holds only for derivation-borne claims
proved
3.6
4.1
Definition: two columns of the certification ledger and three states of the
understanding ledger
proved
4.1
4.2
Definition: ledger encoding, two ledgers and three columns, no weighting
between columns
proved
4.2
4.3
Lemma: non-mergeability, a finite-resolution scalar must collide two addresses
proved
4.2
4.4
Theorem: divergence, two families give incompatible readings on the two ledgers
proved
4.3
4.5
Corollary: the consensus account fails structurally where bandwidth is crossed
proved
4.3
4.6
Note: the measure is locked, two ledgers and three columns, never three ledgers
proved
4.4
5.1
Theorem: bandwidth rigidity, no uniform computable bound on the length of
proofs
proved
5.1
5.2
Lemma: dimensional bridge, proof length does not map computably to chain
depth
proved
5.2
5.3
Theorem: bounded compression, the bound is depth times the cost of one layer
proved
5.3
5.4
Lemma: expansion bound, the chain expands to cd times the description length
proved
5.4
5.5
Corollary: no uniform forecast, chain depth cannot be promised in advance
proved
5.4
5.6
Reading: two records read together, a two-order reduction within five days
measured
5.5
6.1
Definition: the three conditions of admission and the checklist of three
certificates
proved
6.1
6.2
Theorem: independent soundness, the three conditions cannot compensate
proved
6.2
6.3
Proposition: the script-checkable form of the five rules of registration
proved
6.3
6.4
Definition: external anchor, the precondition of scripting backfill detection
program
6.3
6.5
Note: people stand outside the layers, every certificate has an issuing subject
proved
6.4
7.1
Program: translatability of non-human structures, restart on a sample and a
worked example
program
7.2
7.2
Program: the layers of multibranch translation, restart on a recomputable
artefact
program
7.2
7.3
Program: allocation and recovery of the cost of three certificates, restart on
records
program
7.2
Table 8.1: The ledger of thirty-three numbered statements, 2.1 to 7.3, with label and address.
Numbers are bare; the label takes one of proved, measured and program; the address is a section
that exists. Twenty-two are proved, seven measured and four programs, thirty-three rows in
all, matching the count of labels in the text.
31


<!-- page 32 -->

Check
How it is made
Criterion of passing
Result
Uniform
terms
search the whole text for
three ledgers and single
score
every occurrence of three ledgers is in a
negating or quoting context; every single
score is in a forbidding context
pass
Complete
labels
extract the final label of
every numbered
statement
each statement carries exactly one label,
none missing, none doubled
pass
Alignment
line
inspect the first line after
every numbered
statement
each statement has one line of preserved
meaning and likely misreading
pass
Ledger
coverage
compare the count of
numbered statements
with the rows of Table 8.1
the two numbers are equal and no number
is missing
pass
Ledger
citation
extract every citation of a
record of Chapter 2
every citation finds an entry with the same
number in Chapter 2
pass
Forbidden
phrasing
search for theorem-like
statements without a
label
zero hits; every theorem, proposition,
lemma and corollary carries a label
pass
Table 8.2: The six checks of consistency. Each can be replayed by a script; the fourth and the
first constrain each other, since a fall back to three ledgers would inflate the row count.
definition, necessity, form of the account, form of the institution.
What carries the weight is not the number of these theorems but one of them: the
non-existence of a single-layer verdict. It is given by two entries, the reduction of the
halting problem and the undefinability of arithmetic truth, and thereafter the three-
layer decomposition, irreducibility, divergence and the non-substitutability of the three
conditions are not parallel classifications but four unfoldings of that one result. If it
failed, the paper would degenerate into a usable checklist; because it holds, the checklist
has a frame that cannot be conceded.
The shape of event shown by Record 2.4 will not be an isolated case. Each time such
an event is caught by the two-ledger structure, the distance between the machine has
proved it and the person has understood it is booked once, rather than smoothed over by
rhetoric. The practical meaning of that sentence is operational: caught once, the account
gains one reading with an address; smoothed over once, the account loses one traceable
failure.
The paper does not claim that machine proof is untrustworthy, nor that human
understanding is irreplaceable. It claims something smaller: when the size of certificates
crosses the bandwidth, acceptance must change from reading once to booking two ledgers;
the change has a structure, the structure can be proved, and the proof can be recomputed.
One thing the paper has not done and does not intend to do here is to give a format
for exchanging certificates across institutions. A format is engineering, a structure is
the scope of this paper; a reader who takes the three certificates for a specification will
find it missing field lengths, signature algorithms and revocation lists. What is given is
which three to receive, not how the three are encoded. The distinction looks trivial and
is the line between this paper and an engineering document: a wrong structure cannot
be repaired by engineering, a wrong format can be iterated.
The line with the application-layer entrance lies in the same place. How an admission
result is displayed on a terminal interface, and in what certificate form it reaches an
agentic consumer, belongs to Paper I; this paper guarantees only that the admission
result itself is nameable and re-inspectable on two ledgers and three columns. Reading
32


<!-- page 33 -->

the certificate structure here as a specification of a user interface oversteps the range;
the entrance design, the transfer of trust and the long-term retention needed at the
interface must be handled by the construction of I, and this paper does not promise their
redeemability on its behalf.
A last honest judgement about scale. The readings of Records 2.2 and 2.3 are the
whole empirical content of the paper, and those readings have not been recomputed
independently here. The paper therefore treats them as evidence and not as theorems;
the role of evidence is to show that the range of application of the structure has been
touched by reality, not that the structure has been tested by reality. The test of the
structure will come when an institution admits by the three certificates and publishes its
ledger, and that is the next thing this paper would really like to see.
In one sentence on the relation of the paper to its time: this is the work of writing
down the grammar of acceptance, not the work of writing down its standards. A grammar
can be adopted by any institution without agreeing with the value judgements of this
paper; a standard cannot. The paper chooses the grammar because, once the size of
certificates crosses the bandwidth, what breaks first is not the dispute over standards but
the most basic traceability, who signed for what and when.
A last note on the ethics of the account. Once published, a ledger becomes at the same
time a constraint on its issuer and a promise to its reader; the strength of the constraint
depends on whether the ledger can be recomputed by a third party, the strength of the
promise on whether the ledger is willing to keep entries unfavourable to itself. The record
of falsification and correction below is the smallest sample of the latter: not one of its
eight entries criticises another, and all falsify a first thought of this paper.
Falsification and Correction Records
This record follows the form first thought, way of falsification, where the asset went,
one line each, and registers only thoughts actually overturned or corrected. Entries may
not be deleted, only appended with a mark of repair; the destination of each must be a
numbered statement that can be found inside this paper, never discussed elsewhere.
Record one. First thought: acceptance by the checker is the proof. Falsified by: the
shape of artefact in Record 2.4, kernel passing while the target proposition is uncon-
strained. Asset: the alignment audit became a hard condition of admission, the second
certificate of Definition 6.1, and family two of Theorem 3.5 is kept permanently.
Record two. First thought: the line count of the derivation is the debt of understand-
ing. Falsified by: the two-order reduction within five days in Record 2.3, where the line
count of one artefact is out of proportion to its cost of acceptance. Asset: the debt is now
bounded by the depth of the coverage chain, Theorem 5.3, while the rigidity theorem,
Theorem 5.1, is kept to prevent mitigation being read as eradication.
Record three. First thought: certification and understanding belong to one consensus
account. Falsified by: the two divergent families of Theorem 4.4, where the two ledgers
give incompatible readings on families one and two.
Asset: separate booking of two
ledgers is written into the conditions of admission, the third certificate of Definition 6.1,
and a single score is forbidden, Definition 4.1 and Lemma 4.3.
Record four. First thought: three layers mean three ledgers, the number of ledgers
following the number of layers. Falsified by: the measure three ledgers appearing in the
conclusion, where the same failure is booked once in each of two layers and the reading
33


<!-- page 34 -->

is inflated; the shape of the error is that layers and ledgers are not isomorphic. Asset:
the ledger encoding is defined as two ledgers and three columns, Definition 4.2, non-
mergeability is given by the capacity count of Lemma 4.3, and the measure is locked by
Remark 4.6.
Record five. First thought: the understanding ledger has two states, positive and
negative, and whatever is not positive is negative.
Falsified by: family two, kernel
pass and alignment fail, whose actual state is that there is no content to answer for;
booked negative, the same failure would appear once in the alignment column and once
in the understanding column, the same shape of double booking as in record four. Asset:
the understanding ledger is given three states, Definition 4.1, with blank and warning
separated, and the reading of family two in Section 3.4 is fixed as blank.
Record six. First thought: backfill detection can be one of the five script-checkable
rules of registration. Falsified by: a self-certifying hash chain remains self-consistent after
wholesale backfill, the script cannot decide whether content changed after a later entry,
and the capacity to detect depends on a keeper outside the ledger. Asset: an external
anchor is introduced, Definition 6.4, the item is downgraded to a program with its restart
condition stated, and the fourth rule is executed in declarative form.
Record seven. First thought: the absence of a uniform forecast on the debt of under-
standing can be proved by enumerating candidate chains and checking them. Falsified by:
the existence of a candidate chain is itself undecidable, enumeration gives only a semi-
decision, and no contradiction follows; the shape of the argument had a gap. Asset: the
expansion lemma, Lemma 5.4, connects depth to proof length through cd, and the rigidity
theorem then yields the conflict; the proof of Corollary 5.5 is rewritten accordingly.
Record eight. First thought: the decomposition and irreducibility theorems are them-
selves results at the level of theorems and their proofs carry the weight. Falsified by: the
completeness of the decomposition comes from relational composition, its content lying
in the division rather than in a diagonal argument, while irreducibility rests on three
constructed families, a classificatory observation that would fail under another set of
records. Asset: Theorem 3.2, the non-existence of a single-layer verdict, is added, and
the two theorems are downgraded to its corollaries; Theorem 3.2 walks two entries, the
halting reduction and Tarski’s undefinability, and becomes the load-bearing beam of the
paper.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
Please
visit https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Appel, Kenneth, and Wolfgang Haken. 1977. “Every Planar Map Is Four Colorable. Part I:
Discharging.” Illinois Journal of Mathematics 21 (3): 429–490.
[2] Church, Alonzo. 1936. “An Unsolvable Problem of Elementary Number Theory.” American
Journal of Mathematics 58 (2): 345–363.
[3] de Millo, Richard A., Richard J. Lipton, and Alan J. Perlis. 1979. “Social Processes and Proofs of
Theorems and Programs.” Communications of the ACM 22 (5): 271–280.
34


<!-- page 35 -->

[4] de Moura, Leonardo, and Sebastian Ullrich. 2021. “The Lean 4 Theorem Prover and Programming
Language.” In Automated Deduction — CADE 28, edited by André Platzer and Geoff Sutcliffe,
625–635. Lecture Notes in Computer Science 12699. Cham: Springer.
[5] Gonthier, Georges. 2008. “Formal Proof—The Four-Color Theorem.” Notices of the American
Mathematical Society 55 (11): 1382–1393.
[6] Gödel, Kurt. 1931. “Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I.” Monatshefte für Mathematik und Physik 38: 173–198.
[7] Hales, Thomas C. 2008. “Formal Proof.” Notices of the American Mathematical Society 55 (11):
1370–1380.
[8] Harrison, John. 2009. Handbook of Practical Logic and Automated Reasoning. Cambridge:
Cambridge University Press.
[9] Lakatos, Imre. 1976. Proofs and Refutations: The Logic of Mathematical Discovery. Cambridge:
Cambridge University Press.
[10] MacKenzie, Donald. 2001. Mechanizing Proof: Computing, Risk, and Trust. Cambridge, MA: MIT
Press.
[11] Matiyasevich, Yuri V. 1993. Hilbert’s Tenth Problem. Cambridge, MA: MIT Press.
[12] Tarski, Alfred. 1956. “The Concept of Truth in Formalized Languages.” In Logic, Semantics,
Metamathematics, translated by J. H. Woodger. Oxford: Clarendon Press.
[13] Taylor, Richard, and Andrew Wiles. 1995. “Ring-Theoretic Properties of Certain Hecke Algebras.”
Annals of Mathematics 141 (3): 553–572.
[14] Turing, Alan M. 1936. “On Computable Numbers, with an Application to the
Entscheidungsproblem.” Proceedings of the London Mathematical Society 42 (1): 230–265.
[15] Wiles, Andrew. 1995. “Modular Elliptic Curves and Fermat’s Last Theorem.” Annals of
Mathematics 141 (3): 443–551.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the Verdict — The
Residual Structure of Machine Decidability and the Mechanism of Temporal Leakage.” Zenodo.
https://doi.org/10.5281/zenodo.24991236.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict and the
Reach of Truth — the Residual Operator, Temporal Leakage and the Invariant Core.” Zenodo.
https://doi.org/10.5281/zenodo.24991535.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the Protocol
Layer after Artificial Intelligence—Verdicts, Review, and Machine Settlement.” Zenodo.
https://doi.org/10.5281/zenodo.25009591.
35


<!-- page 36 -->

Appendix A. Terms and Their Measures
This appendix fixes terms only and repeats no derivation. Where the appendix and the
text disagree, Chapters 3 to 6 of the text govern; its purpose is to let a reader align the
vocabulary without walking back through every chapter.
Term
Use in this paper
Section
Common confusion
proof artefact
the quadruple of formal statement,
derivation, run summary and target
proposition
3.2
confused with formal
code
proof-checking
kernel
the program that replays the derivation
and decides step by step whether a step
is legal; the kernel of kernel reliability
here, not the invariant core of Paper B
3.1
confused with the
arithmetic core K of
Paper B
kernel reliability
layer
whether the checker accepted every valid
derivation and no invalid one
3.3
confused with the
build succeeding
translation fidelity
layer
whether the formal statement constrains
the target proposition under the target
semantics
3.3
confused with the
sentence reading well
debt of
understanding
layer
whether a compression chain with
coverage certificates lets a
finite-bandwidth account answer for the
chain
3.3
confused with
readability
certification ledger
readings endorsed by a machine, with
the kernel column and the alignment
column
4.1
confused with a total
score
understanding
ledger
readings of cognitive progress, in the
states positive, blank and warning
4.1
confused with manual
review
ledger encoding
the map from three layers to two ledgers
and three columns
4.2
confused with a
classification table
coverage
certificate
the three items: confirmation within a
layer, transfer script, equivalence at the
tail
5.3
confused with an
abstract
external anchor
a sequence of time-point digests kept by
a third party outside the ledger
6.3
confused with a hash
chain
Table A.1: The terms of the paper, the section in which each is defined, and the confusion each
most invites. The section column gives the place of definition, not every place of use.
Three rules of reading follow. First, the table fixes usage and not translations; in a
cross-language citation the Chinese usage of this paper governs, and a translator may
choose a term and append the original wording. Second, the section column gives the
place of definition and not every place of use; a reader who meets a term elsewhere takes
its meaning from the place of definition. Third, every term not listed, if it appears in
the text with a number, is treated as a numbered statement, and if without a number
as ordinary language carrying no technical sense. It must also be stressed that kernel in
36


<!-- page 37 -->

this paper means only the proof-checking kernel; wherever the invariant core of Paper B
appears, this paper does not take over its definition.
Appendix B. The Reduction behind the Rigidity
Theorem
The proof skeleton of Theorem 5.1 rests on three links; this appendix writes them out so
that each can be re-inspected.
The first link, decidability of the proof relation.
In mainstream formal systems,
deciding whether a string of symbols is a legal proof of a proposition is a primitive
recursive predicate whose decision procedure halts on every input. The link depends not
on the strength of the system but on its syntax being mechanically defined.
The second link, closure of the finite search. There are only finitely many strings
below a given bound, so enumerating every proof below that bound and testing its last
line is a finite process. The bound is given by the value of g at the description length
of the sentence, so the computability of the bound is the critical premise; if g were
uncomputable the enumeration would have no end.
The third link, the production of a contradiction. Suppose the search above yields a
decision procedure for the set of true universal arithmetic sentences. The undecidability of
the universal arithmetic level follows from the halting reduction: given a Turing machine
and an input one constructs a universal arithmetic sentence that is true exactly when the
machine does not halt; if the level were decidable the halting problem would be decidable,
contradicting its undecidability. The dependence of this link is a standard result and is
cited, not reproved.
Beyond the three links stands a premise often omitted: soundness of the system. If
the system were unsound, the step a false sentence leaves the search empty would fail, a
hit in the search would not imply the sentence is true, and no contradiction would arise.
Soundness is the condition this paper places on the range of the rigidity theorem, and it
is the direction named by the first boundary of Section 7.1.
A fourth link explains why no particular system is involved. The argument uses only
three properties of a system: mechanical decidability of syntax, enumerability of proofs,
soundness. Every formal system with these three properties satisfies the rigidity theorem;
Theorem 5.1 therefore depends on no particular checker and no particular set of axioms.
That must be said, or a reader will take it for an assessment of some system.
A fifth link fixes the scope of the bound function. The function g is defined on the
description length of a sentence, not on the number of sentences. Read as one bound
uniform for all sentences, the theorem degenerates into a stronger proposition that is in
fact false; the correct reading is a bound given sentence by sentence, that for each length
n there is a bound g(n) and g itself is computable. That distinction decides whether the
theorem holds, and it is where it is most often misquoted.
A technical detail of the three links must be supplied: the objects enumerated are
proofs and not theorems. The number of strings below a bound grows exponentially
in the bound, which makes the finite search closed in theory and infeasible in practice;
Theorem 5.1 uses only its closure and not its feasibility. Reading closure as feasibility
yields the false conclusion that the rigidity theorem gives a practical algorithm; the actual
37


<!-- page 38 -->

conclusion is the opposite, that no practical uniform bound exists.
A sixth link connects the theorem to the records. Theorem 5.1 cites no record of
Chapter 2, which marks it as a structural theorem: its truth is independent of anything
that happened in 2026. Every conclusion that cites a record is downgraded to a mea-
surement; the reader can use that rule to see at a glance whether a conclusion depends
on empirical input, since whatever depends on it carries a measured label and only what
does not may carry proved.
A seventh link, the boundary of the standard results cited. The undecidability of
the halting problem (Turing 1936; Church 1936) and of the universal arithmetic level
(Matiyasevich 1993) are used here only as cited standard results and are not restated;
the exemption from reproof covers these two and no more. Tarski’s undefinability of
truth (Tarski 1956) is cited in the same way as the premise of entry two, and its formal
statement is not developed here. A reader who wishes to pursue accountability along the
reduction can enter those works directly; the skeleton here is responsible only for marking
the two entries and the standard result each depends on.
Appendix C. The Fields of the Two Ledgers
This appendix gives the bookkeeping template, so that two ledgers and three columns
can be recomputed by a third party field by field. The fields fix semantics and not storage
format.
Column
Field
Value
Source
kernel
version hash of the checker
string of fixed length
issuing subject
kernel
dependency-closure hash
string of fixed length
issuing subject
kernel
runtime environment
fingerprint
string of fixed length
issuing subject
kernel
acceptance record
accept or reject step by
step, with step number
machine
recomputation
alignment
coverage of the definitional
level of key predicates
covered or not covered, with
predicate table number
human
confirmation
alignment
conclusion of the equivalence
check
pass, fail or pending
machine
recomputation
understanding
chain depth
integer
register number
understanding
cost of one layer of
confirmation
hours of work or hours of
compute
issuing subject
understanding
three-state reading
positive, blank or warning
human
confirmation
understanding
kernel equivalence record at
the tail
pass or fail, with kernel
pointer
machine
recomputation
Table C.1: The template of bookkeeping fields. The template fixes semantics and not the range
of values; chain depth is an integer and the cost of one layer is hours of work or of compute,
with no conversion rate supplied by the template.
One constraint governs the use of the template: it fixes semantics and not the range of
values. Chain depth is an integer, but its upper bound is decided by the artefact and not
by the template; the cost of one layer is hours of work or of compute, but no conversion
rate between them is supplied. The purpose of the template is to let the readings of the
38


<!-- page 39 -->

two ledgers be recomputed by a third party against the same set of questions, not to let
the ledgers of different institutions be added together. Addition needs a common unit of
account, which belongs to institutional economics and is not covered here.
Appendix D. The Checkable Format of Coverage
Certificates and Chain Depth
The checkability of a coverage certificate is made of three items, and with one missing the
chain does not hold. First, confirmation within a layer: every layer needs a confirmation
record, naming the confirming subject, the time of confirmation and the digest of the
input to that layer. Second, the transfer script: every transfer between layers needs a
machine-checked script, with the checker version attached, so that the transfer can be
replayed. Third, equivalence at the tail: between the conclusion at the tail and the target
conclusion there must be a kernel equivalence check, which may not be replaced by human
reading.
Chain depth is counted and not estimated: it equals the number of confirmed layers
between the target conclusion and the conclusion at the tail, accumulated layer by layer
through the register numbers. Depth does not change with the length of the content
inside a layer, and that is why the upper bound of Theorem 5.3 is independent of the
length of the derivation. If a layer internally contains a sub-chain, the sub-chain must
be registered separately and may not be compressed into the count of its parent, or the
depth is underestimated and the debt hidden.
Two shapes of failure in the checkable format must be booked separately. First, a
missing item: with any of the three missing the chain does not hold and the understanding
column records a warning. Second, a false item: with all three present but a transfer
script unreplayable, the chain holds formally and fails substantively, and that must be
found by recomputation and not by declaration. The difference between the two shapes
is whether recomputation is needed, which is exactly why the conditions of admission
require the kernel equivalence record at the tail.
An illustration of depth. Let the target conclusion be C and the conclusion at the tail
C0, with three transfers between them: C is composed from C1 and C2, C1 is rewritten
from C3, and C2 is compressed from C4. The depth is then three (from C to C1 and C2
one layer, from C1 to C3 one, from C2 to C4 one) and not four nodes. Node count and
depth differ: depth counts confirmed transfers, nodes are only their endpoints. Taking
the node count for depth overestimates the debt, missing a transfer underestimates it,
and either error destroys the comparability of the bound.
One further shape of failure must be added: a false item that nevertheless replays.
The transfer script replays, but the premise of the replay is that the version in the run
summary has been replaced by another legal version; the replay succeeds while the checks
the artefact actually passed differ from those declared. Such a failure cannot be found
by a single replay and is found by comparing version history with timestamps, so the
timestamp convention of Chapter 2 is a means of detection and not a formal requirement.
39


<!-- page 40 -->

Appendix E. Supplementary Material and Reachable
Coordinates
The recomputable pieces of this paper are submitted with the manuscript and placed in
the supplementary directory of the verdict series. The mode of inspection is to run the
recomputer in an environment carrying the Python standard library; a last line reading
ALL PASS is a pass.
File
Content
First twelve of
SHA256
recompute.py
recomputer on the standard library alone,
checking ledger counts, label distribution and
every reading
eee8b3737aa2
readings-C.csv
the reading ledger of this paper, with external
and computed readings
e3b08474f417
Table E.1: The list of supplementary material. Both items are self-contained; the recomputer
reads only the ledger listed here, depends on no online resource and on no installation of a
checker; the hashes are the first twelve digits produced on this machine.
Both items in the table are self-contained: the recomputer reads only the ledger listed
here, depends on no online resource and on no installation of a checker. A reader whose
recomputation gives a different conclusion is asked to point out the difference by line
number, and this paper will register it under the explicit cut.
The re-inspection has three steps. First, take the files of Table E.1 and verify the first
twelve digits of the digests; if the digest does not match, stop and report the mismatch
under the explicit cut. Second, run the recomputer and read its two lines of output,
the row count and the distribution of labels, against the row count of Table 8.1 and
the measure of Chapter 8. Third, if any item disagrees, point out the difference by line
number and check whether the numbered statement to which the line belongs exists in
the text; a line that exists while no statement corresponds to it is an inflation of the
ledger and must be registered.
Appendix F. The Division of Labour inside the Series
This paper and Paper B share one discipline of labels and one measure of the ledger, so
the correction records of B apply here as well; this paper and Paper A share the word
residual with different referents, and the reader must take the measure of Appendix A
and not infer from the literal word.
Table F.1 lists interfaces and not priorities. A reader who wants an order of reading
across the twelve papers is advised to follow structural dependence rather than number:
first the formal core of B, then the three layers and two ledgers here, then the residual of
A, the review of H and the power of decision of F, and last the ecology and the applications
of D, E and I. The ground of that order is the direction of citation, not importance.
40


<!-- page 41 -->

Paper
Object
Interface with this paper
A
the residual structure of
machine decidability
the residual is the translation deviation made
into a set, see A, Chapter 4
B
the residual operator, temporal
leakage and the invariant core
unsealability decides the window of the
hammer, see B, Chapter 3; the invariant core is
measured in B, Chapter 8
D
selection circuits, multi-level
granularity and the clearing
house
the clearing house is the settlement side of the
conditions of admission, see D, Chapter 3
E
the definition of verifiable
performance and its three
grades
the certificate of performance has the same
shape as the three certificates, see E, Chapter 3
F
verdict coalitions and layered
capture
the power of decision is the object governed by
the kernel column, see F, Chapter 1
H
the verdict, review and
machine settlement of the
protocol layer
review presupposes the five rules of
registration, see H, Chapter 5; the settlement
channel is in H, Chapter 6
I
the application-layer entrance
and agentic consumption
the visible form of an admission result at the
application layer, see I, Chapter 4
Table F.1: The division of labour inside the series. The table lists interfaces and not priorities;
cross-paper citation stops at the chapter and cites no theorem or reading of another paper.
Appendix G. Open Questions and Restart
Conditions
No.
Question
Restart condition
State
Program 7.1
can a machine abstraction be
translated back into a
human criterion algebra
obtain a sample and one
worked example
not started
Program 7.2
the structure of layer
splitting under multibranch
translation
obtain an artefact whose
branches recompute separately
not started
Program 7.3
allocation and recovery of
the cost of three certificates
obtain actual fee and recovery
records
not started
Definition 6.4
the engineering form of an
external anchor
obtain one worked example of
an external anchor for a public
ledger
not started
Table G.1: The ledger of open questions. None of the four has started; the state is left blank
as not started until a nameable external example appears.
The four share one property, checkability: the restart condition of each requires an
external example and not an argument. That design keeps an open question from being
settled by discussion; it can only be started by evidence.
All four in Table G.1 are not started, and that state is itself a recordable reading:
it shows that what lies at the boundary of this paper is not a dispute unresolved but
evidence not yet arrived. Writing not started as under investigation is a disguise in an
account, and this paper does not practise it; the state column is therefore left blank as
not started until a nameable external example appears.
41

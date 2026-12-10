

<!-- page 1 -->

AI Verdicts J; The Third Ledger - The Accounts of
Authorisation and Justification
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
A verdict has a machine certificate, the certificate has a recomputation, the
recomputation has a ledger; but the question why this ledger ought to be accepted
has not itself been booked. This paper decomposes the decision to accept into a
conjunction of three readings, the certification reading, the understanding reading
and the justification reading, and does not treat the conjunction as a definition: it is
derived from two independent axioms of bookkeeping, reliability (what is accepted
may be relied upon) and completeness (with all three readings in place, a refusal
needs an independent reason). Within this form the paper obtains four quantitative
results.
First, any aggregator that uses no more than two of the readings has a maximum
agreement with the conjunction of exactly seven eighths on the eight cells, a gap
of one eighth; only the three-reading conjunction reaches eight eighths, and it is
the only one that does. Second, the information carried by one falsified failure
cannot be offset by any number of successes, because a failure makes the likelihood
of the zero-defect hypothesis zero while a success can only press the likelihood ratio
down by powers of one minus epsilon; the number of successes needed to bring
the confidence to one minus delta is the logarithm of one over delta divided by
minus the logarithm of one minus epsilon, and the ratio of this number to the
single failure diverges as the defect rate goes to zero. Third, consent is bound to
the clause set that obtained it: accepting a clause set A does not entail accepting
A’ unless A’ is contained in A; hence on a strictly increasing version chain every
change of version needs a fresh explicit renewal, and silence corresponds to the
empty acceptance set and is not a renewal. Fourth, coercion changes only the cost
of refusal and not the belief, so the justification reading is invariant under coercion:
coercion neither produces nor destroys justification, it produces compliance. The
paper also proves that a court which authorises itself has a justification reading
that is a constant function, so its mutual information with verdict quality is zero
and justification cannot be bootstrapped. The appendices give the eight-cell truth
table, the recomputation list, the decision card and the list of counterexamples.
Keywords: third ledger; authorisation; justification; three readings; aggregation impossi-
bility; silence and renewal; coercion
1


<!-- page 2 -->

1
Introduction
1.1
Where the problem sits
An adjudicating institution can be internally fully consistent: the checker is pinned down,
the ledger is monotone, the registration is checkable. A consistent institution can still be
unacceptable to anyone. The reason to accept is not a product of inspection: inspection
answers whether a certificate supports a conclusion, it does not answer why I should take
your ledger seriously at all. The latter is the problem of justification.
Beyond the machine certificate of a verdict and its recomputation, this paper opens a
third ledger. The first ledger records adjudication, whose adjudication power is defined
in Chapter 1 of F; the second ledger records review and settlement, whose fields are given
in Chapter 6 of H; the third ledger records authorisation and justification and answers
on what ground one accepts. Each ledger records its own question, and across ledgers
only fields are passed, never conclusions. The criteria of verifiable performance are given
in Chapter 3 of E; this paper does not redefine performance.
Treating justification as a by-product of inspection is the most common category
confusion in bookkeeping: the two ledgers record different things, and any report that
merges them will book the wrong entry in an accident. The error has two directions.
First, a verdict with positive certification and zero justification is booked as acceptable
by the merged report, and responsibility cannot be assigned after an accident, because
the report has no column called unauthorised. Second, a verdict with zero certification
and positive justification is booked as unacceptable, and the institution therefore refuses
a conclusion it should have accepted, with a reason that cannot be stated on the ledger.
Neither error is a matter of wording; both are failures of ledger structure. As long as
certification and justification are pressed into one score, which item is missing cannot be
located, and after an accident responsibility can only be assigned between the institution
as a whole is untrustworthy and this one verdict is wrong, with the intermediate layers
flattened by the score. The approach here keeps the layers on the ledger: each reading
corresponds to one class of independently checkable defect, acceptance is decided by the
conjunction of three readings, and the gap is marked reading by reading.
The division of the three ledgers must be stated here. The first records adjudication:
who strikes the hammer at a suspension, with rules and constraints in Chapter 1 of
F. The second records review and settlement: the certificate is recomputed in a frozen
environment by the same criterion algebra, and the state flips on passage, with fields and
redemption rules in Chapter 6 of H. The third records authorisation and justification:
whether the receiver is entitled to accept, and whether the acceptance still holds in a
zero-cost counterfactual. The three answer three different questions, none can replace
another, and the error of a merged report is exactly that a single score cannot locate
responsibility when an accident arrives.
1.2
Method
The paper opens the third ledger and gives its rules of bookkeeping. The method has
four steps. The first writes the decision to accept as a conjunction of three readings and
proves that this form is derived, not defined. The second proves that one reading, or any
two, cannot reproduce the conjunction, and gives the exact maximum agreement. The
third writes the information of failure and of success as a likelihood ratio and proves that
the asymmetry is structural. The fourth writes consent as an acceptance relation over
2


<!-- page 3 -->

clause sets and proves version binding and the failure of silence.
Every step gives recomputable readings: the agreement of the eight-cell table, the
table of success counts against defect rates, the renewal counts on version chains. All
these quantities are finite and enumerable and need no empirical parameter. All readings
are produced by local scripts and entered in the recomputation record, and the numbers
in the text are the same strings as in the record.
The standard of checkability in this paper has three clauses: a reading is given
by finite enumeration or by a direct formula and does not depend on unrun empirical
sampling; a reading can be replayed by a third party on the same input; readings and
theorem statements are kept apart, and no theorem borrows a reading as proof. An
item that fails any of the three is entered as a program with its restart condition, never
written as a proved conclusion. The three clauses also bind the paper’s own ledger: every
authorisation entry in the third ledger must itself be replayable, traceable and separable.
1.3
Discipline and boundaries
Every theorem in this paper carries a complete proof; every normative claim is marked
as a consequence of a bookkeeping rule or as an assertion about the world; every item
not actually enumerated is marked as not run.
The paper does not treat the politi-
cal philosophy of justification, only its bookkeeping form; it predicts no rise or fall of
any institution’s justification; it offers neither vindication nor criticism of any coercive
structure.
The conclusions are conditional: over the defect classes covered by the three readings,
acceptance holds if and only if the three readings are complete and there is no independent
defect. Beyond those classes the paper gives no conclusion and does not pretend that a
conclusion can be carried over. Authenticity of the artefact, timeliness and conflict status
are listed as candidates for a fourth reading; their checkability is lower than that of the
three, and they are not folded into the conjunction.
The labelling rule is uniform: what is proved in full within the paper is proved;
finite readings produced by local scripts are measured; open problems, unrun items and
downgraded strong versions are program. Beyond the three families no label is invented,
and words such as conjecture or speculation are not used as home-made categories. Every
program item states its restart condition, that is what construction or what premise
would let it be upgraded; a gap without a restart condition does not enter the text as a
statement.
1.4
Position in the literature
The paper connects to four strands, and the use made of each must be stated with its
limit.
The limit of each is as follows: the strand of rules of recognition lends only the
structure in which authorisation precedes validity, not the position that the rule of
recognition is beyond question; the strand of self-reference lends only the form of the
impossibility of bootstrapping, rewritten as an information-theoretic result; the strand
of statistical decision lends only the special case of asymmetric likelihood ratios, not a
general model of decision; the strand of social choice lends only a small impossibility of
aggregation, without claiming that it implies a general theorem. Each citation states the
part borrowed and the part not accepted.
3


<!-- page 4 -->

The rule of recognition in legal theory gives the structure in which authorisation
precedes validity: the validity of a norm is conferred by a rule of recognition, and the rule
itself is not conferred by a higher norm but by acceptance in practice (Hart 1961). The
structure is borrowed; the conclusion is not. The paper does not claim that the rule of
recognition is beyond question; it claims that the justification reading of that rule must
be booked apart from the certification reading, and that the necessity of the separation
follows from a theorem (invariance) rather than from a position in jurisprudence.
The treatment of self-reference in truth theory gives the form of the impossibility
of bootstrapping: a language cannot define its own truth predicate within its own level
without producing a paradox (Gödel 1931). The form is rewritten here in information-
theoretic terms: a court that authorises itself has a justification reading that is constant,
so its mutual information with verdict quality is zero. The rewrite turns an impossibility
into a computable conclusion rather than a philosophical position.
Statistical decision gives the relation between likelihood ratios and error probabilities:
the information of the two kinds of error is asymmetric, and the ratio is set by the defect
rate (Jeffreys 1961). Theorem 5.1 is a special case of that relation, but the emphasis here
is on its qualitative consequence, that failure cannot be offset by success, rather than on
its numerical form.
Social choice gives the impossibility of aggregation: under several mild conditions no
aggregation function satisfies all of them (Arrow 1951). Theorem 4.3 is a small version of
that tradition, its condition being that any zero coordinate forces zero and its conclusion
being that no additively separable aggregator exists. The paper does not claim that this
small version implies the general theorem, only that it suffices for the bookkeeping setting
here.
Machine proof and the social process of proof form the second strand. The boundary
of computability is drawn by the Turing machine model (Turing 1936), and formal provers
write the recomputation of certificates as an executable process of inference (de Moura
and Ullrich 2021); the acceptance of a formal proof in mathematical practice depends
on social process rather than pure formal checking (de Millo, Lipton, and Perlis 1979),
and a proof is itself a sequence of conjectures, counterexamples and revisions (Lakatos
1976). The paper’s separation of certificate recomputability from verdict acceptance is
the bookkeeping form of that difference; Wiles 1995 and Hales 2008 give two instances of
long chains being formally checked, and their conclusions are not cited, only the record
form that a certificate can be replayed.
Authority and normative theory form the third strand. The ground of an authoritative
directive lies in whether its subjects ought to comply (Raz 1986); the legitimacy crisis
of modern systems comes from the gap between normative consensus and enforcement
(Habermas 1975); bureaucratic organisation replaces personal discretion with records of
rules (Weber 1978); both rules and code can serve as instruments of regulation (Lessig
2006). From these strands only the bookkeeping meaning is taken, that authorisation
must be recordable and traceable, and no judgement is made on the moral justification
of authority.
1.5
Four differences from the existing discourse of justification
The first: justification is not a continuous quantity but a conjunction.
The existing
discourse speaks of justification as a degree; here it is the conjunction of three binary
readings. The degree has an irreparable defect: it cannot answer which item is missing,
4


<!-- page 5 -->

and therefore cannot locate responsibility after an accident. The conjunction can answer,
because each cell corresponds to a concrete absence.
The second: the information of failure is structural, not a psychological bias. The
existing discourse treats the greater weight of bad news as a cognitive bias; here it is
written as a likelihood ratio: under the zero-defect hypothesis the probability of a failure
is zero, so one failure makes that hypothesis impossible, while a success can only press
the ratio down by powers of one minus epsilon and never reaches zero. This is not a bias,
it is arithmetic.
The third: consent is a set relation, not an attitude. The existing discourse speaks
of consent as approval; here it is which clause set was accepted. A set relation can be
checked: clauses are listed one by one and acceptance is recorded one by one. An attitude
cannot be checked, because it has no enumerable elements.
The fourth: the point at which coercion acts is cost, not belief. The existing discourse
speaks of coercion as making people believe; here it is raising the cost of refusal. The
latter is precise: coercion changes k in the acceptance decision, not b; and the justification
reading depends only on b. Hence the effect of coercion on justification is identically zero,
which is not a moral judgement but a conclusion about variable dependence.
Beyond these four differences the paper states what it does not judge. It evaluates
no real institution’s justification, predicts no rise or fall of authorisation structures, and
offers neither vindication nor criticism of coercion; it gives the formal rules by which
authorisation and justification are booked. Whether a rule is adopted by some institution,
and what follows from its adoption, lies outside the application of the rule and is not
answered here. Reading a formal rule as a political stance is one of the commonest errors
in reading the third ledger.
2
The Model
2.1
The three readings
For a verdict v, three binary readings are defined. They are the paper’s own objects:
the certification reading, the understanding reading and the justification reading. They
are not the same as recomputation in the terminology of the series, and the understand-
ing reading is not the invariant core of the adjudication paper. The names are used
throughout without synonyms.
The certification reading x1: whether the certificate can be recomputed. The value 1
means the certificate is recomputable under the frozen version and the conclusion agrees;
0 means it is not recomputable or the conclusion disagrees.
The understanding reading x2: whether the receiver understands the meaning of the
verdict. The value 1 means the receiver can state the state of affairs the verdict refers to
and its conditions of application; 0 means it cannot. Understanding is not reading the
words; it is being able to say under what conditions the verdict is true and under what
conditions it is false.
The justification reading x3: whether the receiver is entitled to accept. The value 1
means the subject of the verdict falls inside the receiver’s authorisation and the authori-
sation is valid; 0 means ultra vires or the authorisation has lapsed.
All three are binary, recordable, and checkable by a third party. This is the premise
of every conclusion: a reading that a third party cannot check cannot be booked, because
booking requires checkability.
The background allocation of adjudication power is in
5


<!-- page 6 -->

Chapter 1 of F; only the authorisation list and the validity period are used here, without
restating the allocation.
The three readings must be kept apart from recomputation in the terminology of the
series. Recomputation is a third party recomputing the same verdict by the same criterion
algebra in a frozen environment, and the flip of state comes from the recomputation of
the certificate; the three readings here are the readings on the side of authorisation and
acceptance and answer the questions of entitlement, understanding and reliance. The
understanding reading in particular is not the invariant core of the adjudication paper:
the core is the set of universal arithmetic sentences true in the standard model, while the
understanding reading is a binary judgement of whether the receiver can state conditions
and counterexamples. The names are close and the objects are not, and the two must
never be written as one.
2.2
The decision to accept
Definition 2.1 (Acceptance). Acceptance is the decision a ∈{0, 1} on a verdict, where
1 means the verdict is entered in the ledger of what may be acted upon and 0 means it is
not.
The paper does not define a as the conjunction of the three readings; it derives that
from two axioms.
Axiom A1 (reliability). If a = 1 then the verdict may be relied upon; being relied upon
requires that its certificate be recomputable, its meaning understood, and its acceptance
authorised. In other words a = 1 entails x1 = x2 = x3 = 1.
Axiom A2 (completeness). If all three readings are 1 and there is no independent
defect outside the three, then a refusal needs an independent reason; in the absence of
an independent reason, a = 1.
The wording of A2 needs comment. An independent defect is one that belongs to none
of the three readings, for instance a verdict whose value is recomputable on the certificate
while the artefact itself is forged. Such defects are outside the three readings in this model
and require a reading of their own; the paper does not treat them and only states that
their existence does not void A2, whose condition is the absence of independent defects.
A1 and A2 are not definitions in disguise: A1 is a semantic condition on reliance, A2 a
procedural condition on refusal, they come from different sources, and neither presupposes
that a equals the conjunction. Theorem 3.1 gives their joint consequence; this chapter
does not announce it in advance.
Each axiom can be refuted independently. A1 is refuted by a case that may be relied
upon while one of the three readings is zero; A2 is refuted by a case with all three readings
in place, no independent defect, and yet an independent reason to refuse. The paper does
not rule out either refutation in advance; the validity of the conjunction is hung on the
two axioms. A reader who rejects one should withdraw the corresponding conclusion, not
keep the conclusion while removing the premise.
2.3
Two ledgers kept apart
The certification ledger records x1 and x2; the justification ledger records x3. The two
are kept apart and are not merged into a single score. The reason is not aesthetic but
the theorem of Chapter 4: any aggregator that merges them into one score will read one
cell wrongly, and the position of the error cannot be predicted.
6


<!-- page 7 -->

The common fields of the two ledgers are the verdict identifier and the version. The
differing fields are the readings themselves: the readings of the certification ledger come
from the checker and the recomputation, the readings of the justification ledger from the
authorisation list and its validity. The difference of fields decides the difference of update
moments: the certification reading changes with the checker version, the justification
reading with the authorisation list. If the ledgers are merged, the moments are forced
into one and one side must lag.
The full shape of settlement fields is in Chapter 6 of H; only the alignment of fields
at the point of separation is cited here, without restating settlement rules. Whether a
performance claim holds is treated in Chapter 3 of E.
The fields of the two ledgers are not interchangeable.
The certification fields are
produced by the checker and the recomputation path, and their readings move with the
checker version; the justification fields are produced by the authorisation list and its
validity, and move with the list. Writing an authorisation entry into the certification
ledger, or a recomputation result into the justification ledger, breaks the pointer to the
source of the field: a downstream replay cannot tell which side produced the reading, and
an accident cannot be located as a problem of certificate or of entitlement.
2.4
Discipline of bookkeeping
The separation of the three readings is not a slogan; it requires the ledger to satisfy three
disciplines, each checkable.
Discipline one, monotonicity. The ledger only appends records, and the value of a
written record cannot be changed. This guarantees that the reading at any moment is a
function of all events before that moment, and hence can be checked.
Discipline two, traceability. Every record carries three pointers: issuer, version and
time. This guarantees that a reading can be replayed to the state that produced it; a
reading that cannot be replayed cannot be checked and therefore is not booked.
Discipline three, separability.
The records of the two ledgers share no fields and
align only on the verdict identifier and the version. This guarantees that the updates
do not overwrite each other: the certification ledger moves with the checker version, the
justification ledger with the authorisation list, the moments differ, and merging would
hide the time difference.
The three disciplines are not parallel but progressive: monotonicity is the premise of
traceability (a record that cannot be traced cannot be called monotone), and traceability
is the premise of separability (separating records that cannot be traced is only splitting
an incomplete record into two). The validity of the third therefore depends on the first
two, and the check must be made in order.
The three have one further technical consequence: they make the ledger an event
stream rather than a state snapshot. Each reading of an event stream is a function of
history, while a snapshot reading is only the present state; the former can be asked why,
the latter can only be accepted as what. Every theorem here takes the event stream as
its object, because every theorem asks why.
Snapshot ledgers are common in practice: they record only the present readings, not
the sequence of events that produced them. Such a ledger fails in the two-ledger setting:
when the moments of the two ledgers differ, the snapshot shows two present values and
cannot show which side lags or from which record the lag began. The event stream keeps
every update as an appended event, so the time difference can be traced record by record.
7


<!-- page 8 -->

The paper therefore treats the event stream as a technical consequence of the discipline,
not as a stylistic preference.
2.5
The protocol that certifies the understanding reading:
who judges x2
Section 2.1 defines the understanding reading as whether the receiver can state the
conditions of application and the counterexample conditions, but does not answer an
operational question: who judges this.
If the issuer judges, x2 degenerates into self-
certification; if nobody judges, x2 hangs in the air and the conjunction loses a leg. This
section supplies the protocol, which has three stages.
Stage one, the terminology is frozen. At issue the issuer must submit a terminology
list giving, item by item, the term, the conditions of application and the counterexample
conditions. A counterexample condition states under what input the verdict is false; it is
required, not optional, and a verdict without one has its understanding reading recorded
as zero, with literal clarity not accepted as a substitute.
Stage two, independent certification. The certifier is drawn from a register and must
satisfy two recusals: not the issuer, and not the receiver’s direct superior.
The first
prevents self-certification, the second prevents a superior endorsing a subordinate. The
certifier does one thing only: sample, compare, record; it does not explain. Explanation
is done by the issuer in the terminology list, the certifier bears no responsibility for it,
and so the certifier’s judgement carries no business discretion.
Stage three, double-blind sampling. From the T items of the terminology list, k are
drawn at random, and the receiver must do two things for each: restate the conditions
of application, and give a concrete input that satisfies the counterexample condition.
Both correct and the item passes; all drawn items passing gives x2 = 1. Drawing is
done by program and comparison is done by program (the conditions of application are
structured fields compared literally, and whether a counterexample input really falls inside
the counterexample condition is mostly decidable), and only the step asking whether the
counterexample input is a concrete input rather than an empty phrase needs a human
look. Throughout the protocol the machine draws, compares and records, and the human
makes one semantic judgement.
The error rate of the protocol can be computed. Let the receiver’s true pass rate on
one item be θ, independently across items; the probability that all k drawn items pass is
θk. If the probability of recording a pass for a receiver who does not meet the bar is to
be at most δ, then k ≥ln δ/ ln θ. With θ = 0.8 and δ = 0.05, k ≥13.43 and one takes
14 items; with θ = 0.5, k ≥4.32, five items; with θ = 0.9, k ≥28.43, twenty-nine items.
The readings say that the stricter the bar (the closer θ must be to one), the more items
must be drawn, and the growth is fast. [Measured]
There is a boundary that must be admitted. If the terminology list has only T items
and T < k, only a full check is possible and the error rate is θT, which cannot be
pressed to δ. The correct handling is not to record a pass but to record x2 = 1 with
the annotation coverage insufficient, error θT above δ. The annotation must be booked,
because it decides whether the verdict can be relied upon downstream: if the downstream
requires δ ≤0.05, this verdict’s x2 does not support reliance and should be downgraded
to registration only.
The protocol also has a cost reading: one certification costs k cu, where cu is the unit
cost of one semantic judgement. With k = 14 and cu = 1 the cost is 14; with k = 29 it is
8


<!-- page 9 -->

29. Compared with the certification reading (linear in chain length) and the justification
reading (constant), the understanding reading is the most expensive of the three, which is
why Section 3.4 orders the checks as justification, certification, understanding: the most
expensive comes last, and an earlier zero saves it.
Finally, what the protocol cannot do. It cannot judge whether the receiver really un-
derstands; it can judge only whether the receiver can give conditions and counterexamples
on the drawn items. The difference is the difference between sampling and universality
and cannot be removed by any finite protocol. The paper’s position is to book that
difference explicitly as a gap rather than to declare understanding.
Certification ledger
Justification ledger
x1 certification
certificate
recomputable
x2 understanding
conditions and
counterexamples
x3 justification
entitled to accept
a(v)
=
x1
∧x2
∧x3
derived from A1 and A2, not defined
Acceptance a = 1
entered in the ledger of
what may be acted upon
No shared score. The two ledgers share only the verdict identifier and the version.
Merging them would erase the address of a failure: after an accident one could no
longer tell a broken certificate from an entitled but misunderstood verdict.
Figure 2.1: The third ledger and its two rails: three binary readings, one derived conjunction,
and a separation that is a theorem rather than a layout choice.
3
The Derivation of the Three Readings
3.1
The theorem
Theorem 3.1 (Conjunction). Under axioms A1 and A2, for every verdict v, a(v) =
x1 ∧x2 ∧x3.
Proof. First, a = 1 entails the conjunction. Suppose a(v) = 1. By A1, v may be relied
upon, so its certificate is recomputable (x1 = 1), its meaning is understood (x2 = 1) and
its acceptance is authorised (x3 = 1). Together, a = 1 entails x1 ∧x2 ∧x3.
Conversely, the conjunction entails a = 1. Suppose x1 = x2 = x3 = 1 and there is
no independent defect. By A2 a refusal needs an independent reason; there is none, so
9


<!-- page 10 -->

a = 1. The two directions give a = x1 ∧x2 ∧x3.
The point of Theorem 3.1 is that it is not a definition.
If a were defined as the
conjunction, the incompatibility of the three readings would be a tautology, because a
conjunction is by definition not a function of any single reading. Placing the conjunction
as a theorem makes incompatibility a conclusion with content: it is the consequence of
two axioms, and each axiom can be argued against independently.
This must be stressed because it is the main technical difference from the existing
discourse of justification. The existing practice writes justification equals certification plus
understanding plus authorisation as a definition and then announces that the three cannot
replace one another. That announcement has no content, since the definition has already
stipulated that they cannot. The practice here is to argue A1 and A2 independently and
derive the conjunction from them; incompatibility is then derived and can be refuted, by
refuting A1 or A2.
The counterpart of the refutation path on the ledger is this: once the conjunction
appears on the decision sheet, if a review finds that the premise of one reading does not
hold, responsibility is traced back to the axiom and the record of that reading, not to
the conjunction itself. The conjunction is a consequence, not a premise; treating it as an
unquestionable starting point is exactly what the method avoids.
3.2
Independence of the three readings
The independence of the three readings needs a failure family for each, otherwise three
readings are only one quantity cut into three pieces.
Failure family of the certification reading: the certificate cannot be recomputed.
Construction: the conclusion of the verdict is correct, but its certificate depends on
a checker version that has been replaced. Then x1 = 0 and x2 = x3 = 1.
Failure family of the understanding reading: the receiver cannot state the conditions
of application. Construction: the verdict uses a term defined only by the issuer, and the
receiver cannot give the truth conditions of that term. Then x2 = 0 and x1 = x3 = 1.
Failure family of the justification reading: ultra vires. Construction: the subject of
the verdict falls outside the receiver’s authorisation list. Then x3 = 0 and x1 = x2 = 1.
Each family denies exactly one reading while the other two are one, so the readings do
not entail one another. This follows directly from the constructions and needs no further
theorem.
The failure families correspond one to one with the gap annotations of the deci-
sion sheet. A failed certification reading corresponds to the certification gap, a failed
understanding reading to the understanding gap, a failed justification reading to the
justification gap. In a review, locate the denied reading by its family and then check the
record inside that reading’s column; pointing at a gap across columns does not hold under
the independence of the three. This correspondence is also the design basis of fields six
and seven of Chapter 9.
3.3
An incompleteness that must be admitted
Independent defects outside the three readings exist, and this is a known gap of the
model. The typical case is artefact forgery: the certificate is recomputable, the meaning
is understood, the acceptance is authorised, and the artefact itself is forged. All three
readings are 1 and yet the verdict cannot be relied upon, so A1 is violated.
10


<!-- page 11 -->

The handling is to list artefact authenticity as a candidate for a fourth reading without
folding it into the three. The reason is that folding would make the conjunction four-place,
while the checkability of the fourth reading is far below that of the first three (authen-
ticity often needs external fact-checking, which the ledger does not supply). Folding an
uncheckable reading into the conjunction would make the whole conjunction uncheckable.
The three are therefore kept, with an explicit statement: three readings complete is a
necessary condition, not a sufficient one; the sufficient condition needs another reading
whose shape is outside this paper. [Program]
The statement fixes the scope of Theorem 3.1: it gives acceptance if and only if the
three readings are complete and there is no independent defect, not acceptance if and
only if the three readings are complete. The former is a conditional equivalence, the latter
a false one, and the former is chosen.
3.4
The order of checking the three readings
Each reading is checkable, and the order of checking affects the cost but not the conclu-
sion. The principle is: constant cost first, then linear cost, then the reading whose cost
is proportional to external checking.
The cost of checking the certification reading is proportional to the length of the
certificate: recomputing one verdict requires replaying its certificate chain, linear in the
chain length.
The cost of checking the understanding reading is proportional to the number of terms:
the receiver must give the conditions of application and the counterexample conditions
for each term, linear in the number of terms.
The cost of checking the justification reading is constant: checking the containment
of the authorisation list is one set test.
The reasonable order is therefore: justification first (constant), certification next
(linear in chain length), understanding last (linear in the number of terms, and needing
a human). The order has an additional benefit: a verdict with zero justification need not
pay for recomputation and understanding and can be refused at once. After an accident
this order saves a large amount of recomputation, because the great majority of ultra
vires verdicts are stopped at the first step.
That the order does not affect the conclusion must be stressed: the three readings
form a conjunction, and a conjunction commutes. The order affects only the cost, never
the truth value; the order is an engineering question, not a logical one, and Appendix A
gives the two orders with their costs.
The order is chosen from the cost table, not from habit. The constant-cost reading
goes first so that the most frequent class, ultra vires verdicts, is stopped at the cheapest
step; the linear-cost reading goes in the middle; the reading that needs a human goes
last. If an institution’s rate of ultra vires is very low and its rate of understanding failure
very high, the order can be adjusted to the measured rates, but the adjustment changes
only the expected cost, never the truth of the conjunction. Appendix A gives one worked
comparison of the two orders.
11


<!-- page 12 -->

3.5
The incompleteness of the three readings and the
candidates for a fourth
Section 3.3 admitted the incompleteness. This section lists the candidates and explains
why they are not folded in.
Candidate one, artefact authenticity: whether the artefact the verdict speaks about
really exists and is correctly identified. Its checking depends on external facts that the
ledger cannot supply.
Candidate two, timeliness: whether the verdict is within its validity period. This can
be computed from timestamps, but the length of the period needs a rule, and the rule
itself needs authorisation.
Candidate three, conflict status: whether the verdict conflicts with other verdicts on
the same artefact. This can be computed from the layer fields of the ledger and belongs
to the treatment of recognition among courts, whose rules across courts are in Chapter 2
of K.
What the three share is that none lies in the domain of the three readings, and all are
less checkable. Authenticity needs external checking, timeliness needs rule authorisation,
conflict status needs comparison across records. Folded in, the conjunction would go
from three places to six, the cells from eight to sixty-four, and the computation of the
gap would change with it; more importantly, the checkability of the whole conjunction
would be dragged down to the least checkable reading.
The choice is to keep three and list the candidates as readings of their own, requiring
their absence to be marked explicitly on the decision sheet. The price is an admitted
incompleteness, the gain a checkable conjunction. There is no free option: folding in gives
completeness without checkability, leaving out gives checkability without completeness.
The latter is chosen because the first requirement of a ledger is checkability.
4
Impossibility of Aggregation and Its Upper
Bound
4.1
The eight cells and the agreement
The binary combinations of three readings number two to the third, that is eight cells.
By Theorem 3.1 the truth table of acceptance on the eight cells has 1 in the cell (1, 1, 1)
and 0 in the other seven. [Measured]
x1 certification
x2 understanding
x3 justification
Acceptance a
0
0
0
0
0
0
1
0
0
1
0
0
0
1
1
0
1
0
0
0
1
0
1
0
1
1
0
0
1
1
1
1
Table 4.1: The eight-cell truth table of the three readings
12


<!-- page 13 -->

Table note.
The eight cells are listed by enumerating all 23 combinations, with no
estimated component; the acceptance value is the conjunction, 1 only at (1, 1, 1).
Definition 4.1 (Agreement of an aggregator). An aggregator g is any function from
{0, 1}3 to {0, 1}; its agreement is the number of cells on which it equals the conjunction
truth table, divided by eight.
Definition 4.2 (Reading-restricted aggregator). If g depends on only k of the three
coordinates, it is called a k-reading aggregator.
Theorem 4.3. For the conjunction of n binary readings, any (n −1)-reading aggregator
has agreement exactly 1 −2−n; any n-reading aggregator that reaches 1 must equal the
conjunction itself.
Proof. First the (n −1)-reading aggregator. Fix the coordinate not used and group the
cells by the other n −1 coordinates. Outside the all-one group, each group contains two
cells (the unused coordinate taking 0 and 1) whose truth value is 0, because the conjunc-
tion requires all coordinates to be 1. The all-one group is the only group containing a
truth value 1, and its two cells have truth values (1, 0). Hence the best choice in each
group is: outside the all-one group take 0 (always right); in the all-one group take either
0 or 1 (exactly one cell wrong). The total number of correct cells is (2n −2) + 1 = 2n −1,
and the agreement is (2n −1)/2n = 1 −2−n.
Now the n-reading aggregator. If g agrees with the conjunction on all 2n cells, it takes
1 at the all-one cell and 0 elsewhere, which is exactly the truth table of the conjunction;
a function is uniquely determined by its truth table, so g is the conjunction.
That a function is uniquely determined by its truth table admits no exception in the
binary case: given the values on all cells the function is specified, and there is no room
for two different functions to be indistinguishable on one truth table. Hence an n-reading
aggregator that agrees on all cells is the conjunction; a different notation with the same
effect is a different name for the same function, not an alternative design.
Taking n = 3 gives agreement 7/8 = 0.875000 and gap 1/8 = 0.125000. Taking n = 4
gives 15/16 = 0.937500; n = 5 gives 31/32 = 0.968750; n = 6 gives 63/64 = 0.984375.
The four readings are checked by enumerating all Boolean functions, as in Table 4.2.
[Measured]
n
Readings k
Agreement
(fraction)
Agreement
(decimal)
Gap
3
n −1 = 2
7/8
0.875000
1/8
3
n = 3
8/8
1.000000
0
4
n −1 = 3
15/16
0.937500
1/16
4
n = 4
16/16
1.000000
0
5
n −1 = 4
31/32
0.968750
1/32
5
n = 5
32/32
1.000000
0
6
n −1 = 5
63/64
0.984375
1/64
6
n = 6
64/64
1.000000
0
Table 4.2: Enumeration of the maximum agreement of restricted aggregators
13


<!-- page 14 -->

Table note. k is the number of readings the aggregator uses; for k ≤n −1 the maximum
agreement is 1 −2−n, for k = n it is 1. For n = 3, 4, 5 all functions were enumerated and
compared cell by cell; for n = 6 the grouping formula was used, and the two agree.
4.2
The structure of the gap
The gap 2−n of Theorem 4.3 has a structural explanation: it is exactly the weight of
the all-one cell. Among eight cells the all-one cell is one eighth; any aggregator missing
one reading cannot distinguish the all-one cell from the cell that lacks only that reading,
because the two agree on the coordinates used. The gap is therefore exactly the weight
of the all-one cell.
The explanation gives a practical criterion: the size of the gap equals the share of the
correctly accepted cell among all cells. The more readings, the rarer the correct cell, and
the smaller the gap; but the gap is never zero, because the correct cell is never zero. This
explains why adding a reading cannot replace any of the others: each addition halves the
gap and never removes it.
The gap here must be distinguished from the covering gap of the residual strand.
The gap here is the share of cells on which a restricted aggregator disagrees with the
conjunction truth table, a quantity of the aggregation layer; the covering gap is the set
of points on the orbit not covered by the base points, a quantity of the residual layer.
Both are called gaps, but the objects, the layers and the treatments differ, and the word
gap is used here only in the sense of agreement.
4.3
Why a weighted sum cannot work
One might propose to take a weighted sum of the three readings and accept above a
threshold. The proposal does not hold in this model, and the reason has nothing to do
with Theorem 4.3: it lies in the shape of the truth table.
Let the weights be w1, w2, w3 and the threshold τ. If τ ≤w1 + w2 (two readings
already reach the threshold), the cell (1, 1, 0) is accepted while the conjunction gives 0
there, so the aggregator is wrong on that cell. If τ > w1 + w2 and τ ≤w1 + w3, similarly
it is wrong on another cell. If τ exceeds the sum of any two readings, only all three at one
is accepted, and the aggregator is then equivalent to the conjunction; but that requires τ
strictly above every pairwise sum, which imposes a set of inequalities on the weights, and
that set has infinitely many solutions for positive weights. A weighted sum is therefore
not wrong; it is either equal to the conjunction for some weights, or wrong on at least
one cell for the rest.
The conclusion is that a weighted sum is either equivalent to the conjunction (in which
case the weights do not affect the result and the weighting is redundant) or wrong on at
least one cell. It is not an independent design but a special case or an approximation
of the conjunction. Treating it as the more flexible option mistakes a special case for a
family.
In the limit of large weights the weighted sum can approach the conjunction: as soon
as one weight dominates the other two, the threshold falls above every pairwise sum
and only all three at one passes. But the limit is not an operable weighting scheme: at
finite weights the decision on the boundary cells still depends on the relative position of
threshold and weights, and the boundary cells are exactly where the weighted schemes of
Table 5.3 err. Hence weights taken large enough to equal the conjunction cannot justify
14


<!-- page 15 -->

the weighting.
4.4
The marginal return of the gap
The gap is 2−n, so each additional reading halves it. The shape of this return deserves
separate comment, because it decides the practical question whether one more reading is
worth having.
Let the gap be g = 2−n and the cost of a misjudgement C; then the expected return of
one more reading is g C/2 (the gap halves and the misjudgement rate falls by g/2). The
cost of adding a reading is its checking cost, its record fields and its version maintenance.
The ratio of return to cost is (g C/2) divided by the cost.
With n = 3, g = 0.125 and C = 1 the return is 0.0625. If one reading costs 0.1, the
return is below the cost and the reading is not added. With n = 5, g = 0.03125, the return
is 0.0156, even less worth adding. The marginal return of the gap falls exponentially in
the number of readings, and adding readings when n is large brings almost nothing.
The reading gives a counter-intuitive conclusion: the number of readings should not be
maximised but should be such that each reading covers an independent class of defects.
Three is a reasonable number not because 3 is special but because the three classes,
certificate, meaning and authorisation, happen to be independent and each checkable. If
a fourth reading covers a class that overlaps the first three, its marginal return is zero,
because the overlapping part is already covered.
The correct criterion for adding a reading is therefore not whether another class of
defect exists but whether the class it covers is disjoint from the classes already covered. If
they intersect, the addition only halves the gap and leaves the position of the misjudge-
ment unchanged; if disjoint, the addition genuinely lowers the misjudgement.
In practice one checks in two steps: first list the defect classes covered by the three
readings, then list the class the candidate would cover; if the sets intersect, the marginal
return is only a halved gap with the same error position; if disjoint, the new reading may
lower the misjudgement. The two steps do not rely on the intuition that more readings
are more rigorous, only on the containment of the defect-class sets, and can be checked
item by item.
5
The Information of Failure Cannot Be Offset by
Success
5.1
The model and two hypotheses
Let the system have a defect rate ϵ ≥0, meaning that each verdict exposes a defect with
probability ϵ under independent inspection. The two hypotheses are as follows.
H0: ϵ = 0, the system is entirely free of defects and no verdict can be falsified.
H1: ϵ ≥ϵ0 > 0, each verdict is falsified with probability at least ϵ0.
An observation has two outcomes: success, meaning the verdict passes inspection and
is not falsified; failure, meaning the verdict is falsified.
The likelihood of one success: 1 under H0 and at most 1−ϵ0 under H1, so the likelihood
ratio of one success is at most 1 −ϵ0. The likelihood of one failure: 0 under H0 and at
least ϵ0 under H1, so the likelihood ratio of one failure is infinite (the denominator is
zero), meaning H0 is excluded.
15


<!-- page 16 -->

The two hypotheses do not depend on the size of the prior. H0 is the zero-defect
hypothesis, H1 the hypothesis that the defect rate is at least ϵ0; the prior decides only
the initial odds, not the likelihood structure of success and failure. The asymmetry proved
below holds under any positive prior: the prior can affect the level of the posterior on the
success path but cannot affect the posterior going to zero on the failure path.
5.2
The theorem: a lower bound on the number of successes
Theorem 5.1. Suppose k successes are observed with no failure. Then the likelihood
ratio of H1 to H0 is at most (1 −ϵ0)k. For this ratio to be at most δ one needs
k ≥
ln(1/δ)
−ln(1 −ϵ0).
Proof. The k successes are independent, so the likelihood ratios multiply, giving the
bound (1 −ϵ0)k. Taking logarithms, ln(1/δ) ≥k (−ln(1 −ϵ0)), gives the stated lower
bound.
Numerical readings with δ = 0.05: for ϵ0 = 0.1, k ≥28.43, rounded to 29; for
ϵ0 = 0.05, k ≥58.40, 59; for ϵ0 = 0.01, k ≥298.07, 299; for ϵ0 = 0.001, k ≥2994.23,
2995. With ϵ0 = 0.01 and δ = 0.01, k ≥458.21, 459. [Measured]
The shape of the four readings is that k is roughly proportional to 1/ϵ0. This matters:
the smaller the defect rate, the more successes are needed to prove that there is no defect.
It runs against intuition, which says a cleaner system is easier to certify; in fact the cleaner
the system, the less clean information each verdict carries, because a defect, if present, is
almost never caught.
The lower bound is conservative: it assumes each success carries the maximum re-
ducible likelihood ratio independently. If successes are correlated the required number
may deviate from the bound; the readings are given under independence and the cor-
related case is entered in Chapter 8 as a program. When the bound is used to size a
review, it should be treated as a count under sufficient conditions, not as an empirical fit
between defect rate and credibility.
Defect
rate ϵ0
Tolerance
δ
Lower bound k
Integer
k
Asymmetry R
0.1
0.05
28.43
29
—
0.05
0.05
58.40
59
—
0.01
0.05
298.07
299
298.07
0.001
0.05
2994.23
2995
2994.23
0.01
0.01
458.21
459
—
Table 5.1: Lower bounds on the number of successes and the asymmetry ratio
Table note. The lower bound k is computed directly as ln(1/δ)/(−ln(1 −ϵ0)), kept to
two decimals and rounded up; the asymmetry ratio R uses the same expression. Last
row: ϵ0 = 0.01, δ = 0.01.
16


<!-- page 17 -->

5.3
The theorem: failure cannot be offset
Theorem 5.2. Let the prior give H0 positive probability. After one failure is observed
the posterior probability of H0 is zero; and after that, no number of successes can restore
it.
Proof. The posterior is proportional to the prior multiplied by the likelihood. Under H0
the probability of a failure is zero, so the prior times zero is zero. Once the posterior is
zero, any success multiplied by zero is still zero.
Theorem 5.2 is the most important conclusion of the paper because it is qualitative:
it does not depend on the size of ϵ0, the size of the prior, or the number of successes. As
long as H0 is zero-defect, one failure excludes it and the exclusion is irreversible.
A direct corollary: subtracting the number of failures from the number of successes
to get a net score is wrong in bookkeeping. The net score implicitly assumes that success
and failure offset each other, and Theorem 5.2 shows they do not: a failure excludes a
hypothesis, a success presses down the likelihood ratio of another, and the two act on
different objects.
5.4
The divergence of the asymmetry ratio
Definition 5.3 (Asymmetry ratio). The asymmetry ratio is the number of successes
needed to reach the same confidence divided by the single failure, that is
R(ϵ0, δ) =
ln(1/δ)
−ln(1 −ϵ0).
Proposition 5.4. R diverges as ϵ0 goes to zero:
as ϵ0 →0, R is asymptotically
ln(1/δ)/ϵ0, which tends to infinity.
Proof. Since −ln(1 −ϵ0) is asymptotically ϵ0 as ϵ0 →0, R is asymptotically ln(1/δ)/ϵ0.
Proposition 5.4 gives the precise meaning of the claim that the asymmetry does
not vanish with accumulated success: the ratio is not a constant but a quantity that
varies with the defect rate, and the smaller the defect rate the stronger the asymmetry.
The idea that a few more successes will dilute the weight of one failure therefore fails
mathematically: the dilution factor is exactly inflated by the reciprocal of the defect rate,
and the net effect is a denominator that grows.
With δ = 0.05 and ϵ0 = 0.01, R = 298.07; with ϵ0 = 0.001, R = 2994.23. The ratio of
the two readings is about ten, matching the ratio of the defect rates. The shape of R is
1/ϵ0, not 1/√ϵ0 or logarithmic.
5.5
The difference from the balance of evidence
The common practice puts positive and negative evidence on one balance and takes the
net support. The practice has a definite location of error in this model: it treats excluding
a hypothesis and pressing down a likelihood ratio as the same operation.
Excluding a hypothesis is irreversible: once the probability of H0 is zero, it is zero.
Pressing down a likelihood ratio is reversible: more successes press it lower but never to
17


<!-- page 18 -->

zero. The two operations differ in irreversibility and therefore cannot be subtracted on
one balance.
The correct practice is two columns: one records the hypotheses already excluded,
the other the surviving hypotheses with their likelihood ratios. The first only grows, the
second only falls. There is no conversion between the columns. This is the deeper reason
why the three readings and the ledgers are kept apart: separation is not for clarity, it is
because merging errs mathematically.
The separation of columns and the separation of the three readings are the same
structural principle at different layers. The three readings separate certificate, under-
standing and entitlement at the layer of readings; the two columns separate exclusion and
likelihood reduction at the layer of evidence. The reason is the same at both layers: the
two operations differ in irreversibility, and merging errs arithmetically. In bookkeeping
the two principles are executed together: no single score at the layer of readings, no net
score at the layer of evidence.
5.6
A numerical evaluation of the posterior
This section gives a complete numerical evaluation so that Theorems 5.1 and 5.2 can be
checked digit by digit. Take the prior P(H0) = 0.9, P(H1) = 0.1, ϵ0 = 0.01 and δ = 0.05.
With zero observations the prior odds of H1 to H0 are 0.1/0.9 = 0.1111 and the
posterior of H0 is 0.9000. [Measured]
After ten successes the likelihood ratio is 0.9910 = 0.9044, the odds become 0.1111 ×
0.9044 = 0.1005, and the posterior of H0 is 0.1005/(1+0.1005) = 0.0913. The probability
of H0 has fallen from 0.9 to 0.0913.
After one hundred successes the likelihood ratio is 0.99100 = 0.3660, the odds become
0.1111 × 0.3660 = 0.0407, and the posterior is 0.0391. The fall is clear, and still not zero.
After two hundred and ninety-nine successes the likelihood ratio is 0.99299 = 0.0495,
just below δ = 0.05; the odds become 0.1111 × 0.0495 = 0.0055 and the posterior of H0
is 0.0055. This is the point corresponding to the bound of Theorem 5.1.
With one failure before any success, the probability of a failure under H0 is zero, so
the posterior of H0 is zero whatever the prior. If two hundred and ninety-nine successes
are then observed, the posterior of H0 remains zero, because zero multiplied by anything
is zero. This is the numerical form of Theorem 5.2.
The evaluation also answers a common question: whether the size of the prior affects
the conclusion. It does on the success path, because the odds are multiplied by the prior
ratio; it does not on the failure path, because zero multiplied by any prior is zero. The
defence that we believed in the system all along therefore works only on the success path
and not on the failure path. This should be written into the rules of bookkeeping, because
it is the clause most easily misused.
How the prior acts on the success path should also be stated: the prior odds multiply
the successive likelihood ratios, and the higher the prior the more successes are needed to
press the posterior to the same level, but the curve never reaches zero. The prior cannot
protect the zero-defect hypothesis; it can only change the speed of accumulation, and on
the failure path the prior is annihilated by a zero likelihood, so there is no bookkeeping
position in which a high prior makes a failure not count.
18


<!-- page 19 -->

Successes
k
Likelihood ratio
0.99k
Posterior odds
Posterior of H0
0
1.0000
0.1111
0.9000
10
0.9044
0.1005
0.0913
100
0.3660
0.0407
0.0391
299
0.0495
0.0055
0.0055
Table 5.2: The posterior computed by powers
Table note. Prior P(H0) = 0.9, ϵ0 = 0.01; posterior odds equal prior odds times likelihood
ratio, and the posterior of H0 is odds over one plus odds. Failure row: after one failure
the posterior of H0 is identically zero.
5.7
Confidence is not a linear function of the number of passes
The two theorems give formulas; this section computes them into a curve, because the
relation between how many times it has run and how credible it is is commonly misread.
Let the prior confidence be 0.99, that is, before any record the probability of no defect
is taken as 0.99; each pass multiplies the confidence by 0.99 (because a pass excludes one
defect class while the prior of the class is not excluded), so after k passes: 0.9910 = 0.9044;
0.99100 = 0.3660; 0.99299 = 0.0495; 0.99458 = 0.0100.
The four readings say that 458 passes are needed to press the confidence to 0.01, and
299 to press it to 0.05. This is an order of magnitude away from the intuition that a few
dozen runs suffice. The curve decays exponentially rather than falling linearly: the first
hundred passes bring the confidence from 0.99 to 0.366, and the next 199 bring it from
0.366 to 0.0495. The marginal return of more runs is therefore low early and high late,
which is against intuition and against the commonplace that more runs never hurt: early
runs change almost nothing.
One failure sets the confidence to zero, because a failure makes the likelihood of the
zero-defect hypothesis zero: P(one failure | no defect) = 0. Zero likelihood means a zero
posterior, and no number of later passes can lift it (multiplying by any positive number
leaves zero). This is the algebraic form of the irreversibility of Section 5.3: not that
failure is severe, but that failure clears the entire probability mass of the hypothesis.
Hence the number of passes that clears the bar is read off the bound k
≥
ln(1/δ)/(−ln(1 −ϵ)) itself, with the three inputs of each row stated beside it. With
ϵ = 0.01 and δ = 0.05, k ≥298.07, 299; with δ = 0.01, k ≥458.21, 459; with ϵ = 0.05,
k ≥58.40, 59. The three readings say: lowering the defect rate by an order of magnitude
(0.05 to 0.01) raises the required count fivefold (59 to 299); lowering δ by an order of
magnitude (0.05 to 0.01) raises it by a factor of 1.53. The former is the main term, the
latter the logarithmic term.
The confidence curve is most often misused in two places: first, treating a few hundred
passes as proof that the system is clean, regardless of the fact that successes only press
down the likelihood ratio and never exclude H0; second, treating the low failure rate of
a low-defect system as high credibility, regardless of the fact that the lower the defect
rate the less clean information each success carries. The exponential shape means the
marginal return of early successes is low and of late successes high; inferring from the
early low return that more runs are useless, or from the late high return that early runs
should also have been multiplied, both contradict the shape of the curve.
19


<!-- page 20 -->

successes k
likelihood ratio
1.0000
0.3660
0.0495
0.0100
0
100
299
458
one failure
likelihood 0
posterior 0
and it stays 0
no number of later
successes restores it
Figure 5.1: Success accumulates, failure excludes: the four bars are 0.99k at k = 0, 100, 299
and 458; the block on the right is the single failure, whose likelihood and posterior are zero and
stay zero.
5.8
The error positions of six overall scores
Chapter 4 showed that any aggregator using two readings falls short of eight eighths but
did not say where it errs. This section gives the error positions of six common report
scores, turning the question why a total score cannot be used into a checkable table.
The eight cells are ordered by (x1, x2, x3) and the correct verdict is the conjunction.
[Measured]
Report
Agreement
Error cells
Reason
equal average
5/8
(0, 1, 1), (1, 0, 1), (1, 1, 0)
mean 2/3 meets the
threshold, conjunction zero
certification
weighted
(2, 1, 1)
4/8
(0, 1, 1), (1, 0, 0), (1, 0, 1),
(1, 1, 0)
weighted value meets
threshold, conjunction zero
majority vote
5/8
(0, 1, 1), (1, 0, 1), (1, 1, 0)
at least two votes pass,
conjunction zero
minimum
8/8
none (it is the conjunction)
in binary the minimum
equals the conjunction
product
8/8
none (it is the conjunction)
in binary the product
equals the conjunction
full marks
8/8
none (isomorphic)
only all three at one is full
marks, isomorphic to
conjunction
Table 5.3: The agreement and error cells of six overall report scores
Table note. The error cells are determined by cell-by-cell enumeration; the minimum,
the product and full marks are equivalent to the conjunction in the binary case, with
agreement 8/8. Thresholds: equal average and certification weighting take 0.5, majority
vote takes at least two votes.
20


<!-- page 21 -->

The six readings give a conclusion that must be stated plainly: the three designs that
reach 8/8 (minimum, product, full marks) are all equivalent to the conjunction in the
binary case, so they are not alternatives but different notations of the same scheme; the
genuine alternatives (average, weighted, majority) reach only 5/8 or 4/8. The sentence
we do not use a conjunction, we use a weighted total is therefore self-deceiving in the
binary case: a weighted total either degenerates into the conjunction or fails to reach 8/8.
The table can be used directly in audit: take a decision report, read its agreement
first, and if it is below 8/8 ask which cell is wrong; if the answer cannot be given, the
report has not been checked against the eight cells. This procedure is far more effective
than arguing whether a total score is reasonable, because it lands the argument in a
countable position.
6
Version Binding of Consent
6.1
The model
Let the universe of clauses be Clauses, and let a version v correspond to a finite subset
Av ⊆Clauses. The acceptance state of a receiver is Acc ⊆Clauses, the clauses it has
actually accepted. Authorisation is defined by: auth(v) = 1 if and only if Av ⊆Acc.
Containment of sets is checkable: clauses are numbered one by one and the acceptance
state is registered one by one, and containment can be compared element by element by
program. This checkability is the reason consent is written as a set relation rather than
an attitude. If consent were an attitude the checker could only guess its strength; if
consent is a set, the checker need only test whether each clause lies in the acceptance
state. Every conclusion about version binding rests on this checkability.
Definition 6.1 (Silence). Silence corresponds to Acc = ∅.
Definition 6.2 (Renewal). A renewal is one acceptance event on a new version v′, that
is an update of Acc to a set containing Av′.
6.2
The theorem: acceptance does not entail acceptance of a
larger set
Theorem 6.3. If A′ is not contained in A, then there is an acceptance state Acc with
A ⊆Acc and A′ not contained in Acc.
Proof. By the condition there is a clause c ∈A′ with c /∈A. Take Acc = A. Then
A ⊆Acc holds, while c /∈Acc, so A′ is not contained in Acc.
The construction of Theorem 6.3 is trivial, but its consequence is not: it says that
the sentence I accepted the old version does not entail I accept the new version, unless
the clause set of the new version is a subset of the old. That condition rarely holds in
version evolution, because evolution usually adds clauses.
The premise of the theorem is that the version has been reduced to clauses. If a rule
book exists only as a whole text, containment at the clause level cannot be compared, the
clause c of the construction cannot be located by number, and the counterexample state
cannot be registered on the ledger. Hence the first practical step of version binding is not
to design a renewal process but to break the rule book into clauses that can be numbered
21


<!-- page 22 -->

and registered one by one; for an unclaused version, consent can only be recorded as
undetermined, never as accepted.
6.3
Corollaries: silence and renewal
Corollary 6.4. Silence is not a renewal: if Av is non-empty then Acc = ∅does not
satisfy Av ⊆Acc, so authorisation is zero.
Proof. The empty set contains no non-empty set.
Corollary 6.5. Let the version chain A1 to An be strictly increasing (each later clause
set contains the former). Then for every i ≥2 the authorisation of vi needs a fresh
acceptance event; hence n versions need n explicit acceptances in all, one initial and
n −1 renewals.
Proof. For i ≥2, Ai is not contained in Ai−1, and by Theorem 6.3 there is a state in
which the old acceptance holds and the new authorisation does not. The old acceptance is
therefore insufficient to authorise the new version and a fresh acceptance event is required.
Each event covers at most one version, so the total is at least n.
Corollary 6.6 (A version that only removes clauses needs no renewal). If A′ ⊆A, then
accepting A entails authorising A′, with no fresh acceptance event.
Proof. A ⊆Acc entails A′ ⊆Acc, which by the definition of authorisation gives authori-
sation.
Corollary 6.6 gives a practical exception worth stressing because it runs against the
intuition that every change of version needs consent: removing clauses needs no fresh
consent, because accepting a larger set entails accepting its subset. The exception has an
ethical reading: reducing constraints on the receiver needs no fresh consent, expanding
them does. This is not a position of the paper but an arithmetic consequence of set
containment.
6.4
Numerical readings
Table 6.1 gives the renewal counts of four clause chains. [Measured]
Chain
Versions
Clause change
Explicit
acceptances
Renewals
one
2
3 clauses to 4 (one added)
2
1
two
3
3 to 5, then to 6
3
2
three
5
two added per version (3 to
11)
5
4
four
2
5 clauses cut to 3 (no addition) 1
0
Table 6.1: The renewal counts of four clause chains
Table note. The criterion of renewal is that the new clause set is not contained in the old;
a version that only removes clauses needs no renewal. Explicit acceptances are counted
by containment, not by the number of versions: on a strictly increasing chain no version
22


<!-- page 23 -->

is contained in the old one, so every version needs a fresh acceptance and the count equals
the number of versions; on a chain that only removes clauses the acceptance of the first
version already covers the subsets of the later ones, so the count is one. The number of
renewals equals the number of versions at which containment is broken.
The four readings say that the number of renewals equals the number of versions that
add clauses, not the number of version changes. Confusing the two would count a version
that removes clauses as needing renewal and block authorisation where it is not needed.
6.5
The bookkeeping form of the right of exit
The right of exit is a special field of the justification ledger. Its rule is: if a clause prevents
the receiver from withdrawing its acceptance, the acceptance produced by that clause is
not booked in the justification ledger.
The rule must be read precisely as a bookkeeping rule and not as an assertion about
the world. It does not claim that a clause freezing exit is legally void; it claims that
acceptance obtained under that clause produces no justification record. The former is a
normative judgement, the latter a bookkeeping convention.
The reason for the rule is the definability of the counterfactual test. The definition
of the justification reading depends on a counterfactual: whether the receiver would still
accept if it could exit at zero cost. If exit is frozen, the counterfactual is undefined, because
the situation of zero-cost exit does not exist. An undefined counterfactual makes the
reading that depends on it uncomputable, and an uncomputable reading is not booked.
This is a direct consequence of a bookkeeping discipline and needs no additional normative
premise.
The handling avoids a confusion: calling a frozen exit a clause that automatically
lapses is a jump from a bookkeeping definition to a normative conclusion. The paper
does not jump; it goes only as far as the acceptance is not booked in the justification
ledger. Whether the clause is legally valid or enforceable belongs to another ledger and
is not treated here.
The field of exit is recorded on the decision sheet as one of two states: withdrawable
or frozen. An acceptance obtained in the frozen state enters the gap annotation of the
justification ledger and does not count as an actionable licence; but the same acceptance
can still be recorded truthfully in the compliance ledger as actual compliance. The two
ledgers giving different readings of one situation is exactly the form the separation of
Corollary 7.3 takes on the field of exit.
6.6
Three concrete situations
Situation one, silent renewal. An institution obtains acceptance on version v, the version
rises to v′ with no renewal notice, and it continues to issue verdicts under v′.
By
Corollary 6.4, silence corresponds to Acc = ∅, so auth(v′) = 0. Every verdict issued
under v′ has a justification reading of zero. This is not a defective authorisation but an
absent one.
Situation two, partial renewal. The institution accepts the clauses of v′ one by one
but misses one. By the reverse reading of Theorem 6.3, missing one clause means Av′ is
not contained in Acc and authorisation is zero. There is no intermediate state of mostly
accepted: the conjunction is binary, and one missing clause makes it wholly zero. This
runs against common sense and agrees with the arithmetic of the conjunction.
23


<!-- page 24 -->

Situation three, clause merging. The institution takes the union of the clause sets of
two versions and accepts it once. Authorisation then holds for both versions, because the
clause set of each is a subset of the union. This is an application of Corollary 6.6: accept-
ing a larger set entails accepting its subsets. Merged acceptance is therefore legitimate
and cheaper than accepting version by version.
The three situations give three practical corollaries. Silent renewal must be treated as
unauthorised, not as presumed consent; partial renewal must be treated as unauthorised,
not as substantial consent; clause merging can authorise several versions at once, and is
the only legitimate form of one acceptance, many authorisations.
The common checking point of the three is the source of the acceptance state Acc: it
must be generated clause by clause from the receiver’s explicit acceptance events, never
presumed by an outside body and never filled by a default rule. Every authorisation entry
on a decision sheet should trace back to the corresponding acceptance-event record; an
entry without such a record is treated as silence, with authorisation zero. This checking
point lands the set relation on a single record.
The three corollaries together say that the bookkeeping of consent is set arithmetic,
not the presumption of an attitude. Presumed consent has no counterpart in set arith-
metic, because the presumed set is not given by the receiver’s behaviour but by an outside
party, and a set given from outside cannot replace the set given by the receiver without
voiding the definition of Acc.
6.7
Renewal counts on version chains: three worked cases
The corollaries of Section 6.3 say that on a strictly increasing chain every change of
version needs a fresh explicit renewal, but give no count. This section gives three worked
cases, so that how many renewals are needed becomes a computable number.
Case one, pure addition. The old clause set is A = {c1, c2} and the new one A′ =
{c1, c2, c3}. Since A ⊆A′, accepting A does not entail accepting A′ (the new authorisation
c3 is not covered by the old acceptance), so one renewal is needed. If the chain runs from
A up to A′ and then to A′′ = {c1, c2, c3, c4}, two renewals are needed, and the second
cannot reuse the first, because A′′ adds c4 again. In general n pure additions need n
renewals.
Case two, pure removal. The old set is A = {c1, c2, c3} and the new one A′ = {c1, c2}.
Since A′ ⊆A, accepting A entails accepting A′ (the old acceptance covers all of A′), so no
renewal is needed and the new version takes effect automatically. This is often misread
as removal also needing fresh consent; the opposite holds, because removal narrows the
scope of authorisation and does not widen it, so the old consent remains valid.
Case three, replacement. The old set is A = {c1, c2} and the new one A′ = {c1, c3}.
Here A′ is not contained in A (c3 /∈A) and A is not contained in A′ (c2 /∈A′), so neither
entails the other and one renewal is needed. Replacement is the case most easily missed,
because the number of clauses looks unchanged while the content has changed.
The criterion of the three cases can be written in one line: a renewal is needed
if and only if A′ is not contained in A. This line is more accurate than whether the
version changed, because a change of version without a change of content (for instance
renumbering) needs no renewal, while a change of content without a change of version
(for instance quietly replacing one clause) must be renewed; the latter is the commonest
loophole in practice, where the version number stays put and a clause is swapped.
Hence one bookkeeping requirement: every version change must record two fields, the
24


<!-- page 25 -->

set of added clauses and the set of removed clauses, not merely the version number. The
reason is that only these two fields allow one to compute whether A′ is not contained in
A; the version number does not. Recording only the number makes a replacement look
like no change, the renewal is skipped, and a gap appears in the justification ledger.
The readings of the three cases summed: n pure additions need n renewals, pure
removal none, replacement one each time. Together, the number of renewals equals the
number of times containment is broken, not the number of version changes. The difference
matters especially with parallel versions: if two chains each break containment once, two
renewals are needed, not a count based on the total number of versions.
An example of parallel counting: two chains each break containment once and two
renewals are needed; if one chain only removes clauses and the other adds once, the
total is one renewal, with the removing chain not counted. Parallel counting decides
containment chain by chain and adds the counts, never averaging over the total number
of versions.
7
Invariance under Coercion and the Zero
Information of Bootstrapping
7.1
The model: belief and cost
Let the decision to accept be decided by two variables, a = F(b, k), where b ∈[0, 1] is the
receiver’s belief in the quality of the verdict and k ≥0 is the cost of refusal (including
the expected penalty, the price of isolation and the loss of opportunity). Take F non-
decreasing in b and non-decreasing in k (the higher the cost, the easier to accept).
The justification reading is defined as a counterfactual reading: L = F(b, 0), that is
whether the receiver would still accept if the cost of refusal were zero.
The counterfactual reading and the cost variable must be recorded apart. The justifi-
cation reading L takes its value only in the counterfactual k = 0, while the decision a takes
its value at the actual k; substituting the actual cost into the computation of L replaces
the counterfactual by the fact, the justification reading degenerates into the compliance
reading, and the necessity of keeping two ledgers disappears with it. In recording, the
fourth field takes the counterfactual value and the compliance value is recorded separately
in the compliance ledger; the two must not share a number.
Definition 7.1 (Coercion). Coercion is an operation that raises k without changing b.
7.2
The theorem: coercion does not change the justification
reading
Theorem 7.2. In the sense of Definition 7.1, coercion does not change L: for any k > 0
the justification reading under F(b, k) equals L = F(b, 0).
Proof. The definition of L contains b and zero cost only, and does not contain k. Coercion
changes k and not b, so L does not change.
The proof of Theorem 7.2 is one line, and its meaning is widely misread. It is not
the normative judgement that coercion is ineffective; it is a conclusion about variable
dependence: the justification reading depends only on b, coercion changes only k, so the
25


<!-- page 26 -->

effect of coercion on the justification reading is identically zero. To claim that coercion
can change justification one must claim that coercion changes b, that is that coercion
makes people believe the verdict is of higher quality. That claim does not hold in this
model, because the mechanism of coercion is to raise the cost of refusal, not to supply
evidence.
Evidence and cost are two different inputs. Evidence changes the belief b, cost changes
the price of refusal k; coercion, as an operation that raises only k, supplies the receiver
with no fresh evidence about the quality of the verdict. If some real pressure both instils
content and changes belief, that lies outside the definition of coercion here and outside
the boundary marked in Chapter 8, and Theorem 7.2 does not judge the justification
reading in that case.
7.3
Corollaries: the separation of compliance and justification
Corollary 7.3. There is a k with a = 1 and L = 0.
Proof. Take b with F(b, 0) = 0, that is no acceptance at zero cost.
Since F is non-
decreasing in k, take k large enough that F(b, k) = 1. Then a = 1 and L = F(b, 0) =
0.
Corollary 7.3 gives the necessity of two ledgers: the compliance ledger records a, the
justification ledger records L, and the two can take different values in one situation.
Merged into one ledger, a case with a = 1 would be booked as accepted and the fact that
L = 0 erased; an accident could not then tell which side should bear responsibility.
Corollary 7.4. Coercion neither produces nor destroys justification.
Proof. By Theorem 7.2, L is invariant under coercion, and an invariant component neither
produces nor destroys.
The symmetry of Corollary 7.4 deserves note: most discussion attends only to coercion
cannot produce justification and neglects coercion cannot destroy justification either. The
latter holds as well and matters as much: a receiver who would accept at zero cost still has
a positive justification reading after being coerced, even though its compliance is forced.
This guard prevents the opposite error, of recording forced compliance directly as zero
justification and thereby declaring invalid an authorisation that could still be salvaged.
7.4
The proposition: the zero information of self-authorisation
Proposition 7.5. If a court includes itself in its authorisation list, its justification read-
ing for its own verdicts is a constant function; hence its mutual information with verdict
quality is zero.
Proof. Let court c authorise itself. For every verdict v issued by c, the authorisation
condition Av ⊆Acc is supplied by c’s own list, and c is in its own list, so x3(v) = 1 for
every v. A constant function has zero mutual information with any variable.
The algorithmic basis of the zero can be stated separately. Let the quality variable
q take two levels with joint distribution one half each, and let x3 be identically 1. The
distribution of x3 has point mass one, so its entropy is H(x3) = 0; the conditional entropy
is H(x3 | q) = H(x3) = 0; hence the mutual information is I(x3; q) = H(x3)−H(x3 | q) =
26


<!-- page 27 -->

0. The local script computes directly: H(x3) = 0.000000 and I(x3; quality) = 0.000000.
[Measured]
Proposition 7.5 is the information-theoretic form of justification cannot be boot-
strapped. It does not say that self-authorisation is morally unacceptable; it says that
the justification reading produced by self-authorisation carries no information: it cannot
distinguish a good verdict from a bad one, and therefore contributes nothing to the
receiver’s decision.
The conclusion has a direct institutional meaning: authorisation must come from
outside. Outside means not another court but that the maker of the authorisation list
and the issuer of the verdict are not the same body. If they are the same, the justification
reading degenerates into a constant whose information is zero. This can be written as a
checkable criterion: no court’s authorisation list may contain itself, otherwise that court’s
justification ledger does not count in the total.
External authorisation has two layers: the first is that the issuer and the maker of the
list are not the same, which Proposition 7.5 covers directly; the second is that the chain
of authorisation is traceable, that is the authority of the list maker is itself on record.
The paper gives an information-theoretic conclusion only for the first layer; the second
belongs to the allocation of adjudication power and the review chain, in Chapter 1 of F and
Chapter 6 of H. Both layers together form the complete record of external authorisation.
7.5
Relation to the earlier chapters
The three conclusions of Chapter 7, invariance, separation and zero information, share
one structure with the conclusions of Chapters 3 to 6: each is a consequence of a variable
depending on certain inputs only. Invariance says L depends only on b; separation says
a and L depend on different variables; zero information says self-authorisation makes x3
independent of quality. The proofs are short, and their shortness is not a lack of content
but the effect of writing the model correctly as variable dependence: once written, the
conclusions follow directly.
This also explains why the paper insists on writing the model before the conclusions.
Written the other way, the three would appear as assertions, coercion does not produce
justification, compliance is not justification, justification cannot be bootstrapped, and
each would need a defence. Written as a model, they become direct consequences of
variable dependence and need no defence, only a check of the model.
8
Boundaries and Scope
The sufficiency and necessity of Theorem 3.1 depend on the condition of no independent
defect. Artefact forgery is the most typical independent defect, and the paper explicitly
does not treat it, only listing it as a candidate for a fourth reading. The correct reading of
Theorem 3.1 is therefore: over the defect classes covered by the three readings, acceptance
holds if and only if the three readings are complete. Beyond those classes the theorem
gives no conclusion.
The independent reason of axiom A2 is a negative condition and cannot be enumer-
ated. This means A2 can only be used in practice in the form no independent reason has
been found, never in the form no independent reason exists. The difference gives A2 a
residual: recognition can only be a decision with a residual.
27


<!-- page 28 -->

The gap 2−n of Theorem 4.3 depends on the readings being binary.
Introducing
undetermined as a third value takes the number of cells from 8 to 27 and changes the
structure of the gap; the paper gives no three-valued version of the gap, because three
values need an extra rule for when undetermined turns determinate, and that rule needs
a theorem of its own, which is not developed here. [Program]
Theorems 5.1 and 5.2 depend on the probability of a verdict being falsified being in-
dependent. If defects are correlated (a batch of verdicts sharing one error), the likelihood
ratio of k successes is not (1−ϵ0)k but a more complex joint probability; the lower bound
of Theorem 5.1 then fails, while the qualitative conclusion of Theorem 5.2 still holds,
because it uses only the fact that the probability of failure under H0 is zero and not
independence. [Program]
Theorem 6.3 depends on the clause decomposability of versions, that is a version
being represented as a finite set of clauses.
If a version is a whole text that cannot
be decomposed, the relation A′ not contained in A is undecidable (containment needs
element-level comparison) and the construction of Theorem 6.3 fails. Version binding
therefore presumes clausing: the rule book must be numbered by clause, otherwise consent
cannot bind.
The handling of a whole-text version in this model is: the state of consent is recorded
as undetermined, the clause fields are left blank, and the decision sheet issues no accep-
tance. Once the text is decomposed into numbered clauses the authorisation is recorded
by containment; before the decomposition is complete the clause fields must not be
filled with the approximate consent of the whole text. The handling agrees with the
incompleteness admitted in Section 3.3: what the model does not cover is left as an
explicit gap, never filled with a reading.
Theorem 7.2 depends on the model setting that coercion changes only k. If coercion
also changes b (for instance through repeated indoctrination making the receiver believe
the quality is higher), the theorem does not hold. The paper does not claim that coercion
never changes belief, only that under the mechanism coercion equals raising the cost of
refusal the justification reading is unchanged. The limitation is necessary, otherwise the
theorem becomes a strong assertion about human nature which the paper cannot support.
Proposition 7.5 depends on the authorisation list containing itself being what con-
stitutes self-authorisation. If authorisation is indirect (c authorises d and d authorises
c), the mutual information of cross-authorisation need not be zero, because the two lists
can constrain each other. The paper does not treat cross-authorisation, only direct self-
authorisation, because the direct form is the typical form of bootstrapping. [Program]
The six boundaries together delimit the scope: binary readings, claused versions,
independent defect rates, cost-type coercion, direct authorisation.
Beyond these five
items the paper gives no conclusion and does not pretend that a conclusion can be carried
over.
Outside the boundaries no analogy is offered: if any one of the five premises fails,
the corresponding theorem is out of scope; to carry a conclusion beyond the premises
one must first supply the model and the proof under that premise, and readings cannot
simply be transplanted.
28


<!-- page 29 -->

9
The Delivery Format of a Verdict
The conclusion that the three readings are kept apart must land in the delivery format,
otherwise separation remains a slogan. The format has seven fields, each corresponding
to one reading or one theorem, with no decorative field.
Field one, the verdict itself: artefact, value, layer, time. It corresponds to the object
of acceptance.
Field two, the certification reading: checker version, recomputation path, recompu-
tation result.
It corresponds to x1.
The path must be replayable; recording merely
recomputed is not enough.
Field three, the understanding reading: terminology list, conditions of application,
counterexample conditions. It corresponds to x2. The counterexample condition states
under what situation the verdict is false; it is the core of the understanding reading,
because only one who can state the counterexample has understood.
Field four, the justification reading: authorisation list version, authorisation entry
number, validity period, state of the right of exit. It corresponds to x3. None of the four
subfields may be missing: without the version the authorisation is not traceable, without
the entry its scope is unclear, without the period it may have lapsed, without the state
of exit the counterfactual is undefined.
The rule for a missing validity period is: the justification reading is recorded as zero,
whether or not the entry is in the list. The reason is that the authorisation may have
lapsed, and a lapsed authorisation and an ultra vires one are both failures of entitlement
in bookkeeping; the period field and the entry field are indispensable, and a general phrase
such as valid indefinitely is not allowed to replace a dated record. When the state of exit
is missing, the exit is treated as frozen, corresponding to the rule of Section 6.5.
Field five, the conjunctive result: one of the two states, accept or refuse. It corresponds
to Theorem 3.1.
Field six, the gap annotation: in case of refusal, which reading is missing and the
value of the gap (the recomputation failure rate for the certification ledger, the number
of missing entries for the justification ledger). It corresponds to the gap structure of
Theorem 4.3.
Field seven, the direction of disposal: in case of refusal, to which column the verdict
is returned (certification, understanding or justification). It corresponds to the indepen-
dence of the three readings.
The checking procedure of field seven has three steps: first determine from field six
which reading the gap falls in, then fill the direction with the return column of that
reading, and finally check that the gap reading and the return column belong to the same
reading. A decision sheet whose gap is in understanding while the return column says
certification is invalid and must be refilled.
The order of the seven fields cannot be shuffled, because it follows the order from
object to conclusion to disposal. Putting field five before field two makes the reader see
the conclusion before the grounds and treat the grounds as decoration.
The format has one prohibition that must be observed: no field of partial acceptance.
The three readings form a binary conjunction, and partial acceptance is not a state in
this model but a refusal plus a gap annotation. Introducing partial acceptance voids the
conjunction, because its truth table is not among the eight cells, requires extra cells, and
those cells have no corresponding theorem.
A second prohibition: the readings of the certification ledger and of the justification
29


<!-- page 30 -->

ledger must not be written in one column. The update moments differ (the former with
the checker version, the latter with the authorisation list), and one column would let one
update overwrite the other.
The correspondence between the seven fields and the three readings can be checked
field by field: field two corresponds to certification, field three to understanding, field
four to justification, field five to the conjunctive result, field six to the gap structure, field
seven to independence. Field one is the object and corresponds to no reading. Before
booking, check the correspondence field by field; a sheet missing a corresponding field is
returned, and one with a misaligned correspondence is corrected against the specimen of
Appendix G.
10
Conclusion
The conclusions can be compressed into five lines.
First, the decision to accept is the conjunction of three readings, and the conjunction
is derived, not defined. It follows from two independent axioms: reliability requires that
what is accepted can be relied upon, completeness requires that with the three readings
complete a refusal needs an independent reason. The derivation makes the incompatibility
of the three readings a conclusion with content rather than a tautology.
Second, any aggregator missing one reading has a maximum agreement of exactly 7/8
on the eight cells, with a gap of 1/8; only the three-reading conjunction reaches 8/8, and
it is the only one that does. The gap is the weight of the all-one cell, 2−n, so adding a
reading can only halve it and never removes it.
Third, the information of failure cannot be offset by success. Under the zero-defect
hypothesis a single failure makes its likelihood zero, and no later success can restore
it; successes only press the likelihood ratio down by powers of 1 −ϵ. The ratio of the
successes needed for the same confidence to the single failure is ln(1/δ)/(−ln(1 −ϵ)),
which diverges as the defect rate goes to zero.
Fourth, consent is bound to the clause set. Accepting A does not entail accepting A′
unless A′ is contained in A; hence on a strictly increasing chain every change of version
needs a fresh explicit renewal, silence corresponds to the empty acceptance set and is not
a renewal, and a version that only removes clauses needs none. An acceptance obtained
under a clause freezing exit is not booked in the justification ledger, a consequence of a
bookkeeping rule and not an assertion about legal validity.
Fifth, coercion changes only the cost of refusal and not the belief, so the justification
reading is invariant: coercion neither produces nor destroys justification, it produces
compliance.
A court that authorises itself has a constant justification reading whose
mutual information with verdict quality is zero, so justification cannot be bootstrapped.
The five together give a ledger structure: certification and justification are kept apart,
each recording its own reading; the conjunction is formed at the decision layer, not at the
ledger layer; the gap must be annotated and must not be hidden by partial acceptance;
failure and success occupy separate columns and are never subtracted. Each part of the
structure corresponds to a theorem, and no part is a convention.
The distinction between structure and convention must be stated. The conjunction,
the separation, the columns, the version binding, the invariance and the zero information
are all consequences of the model and the axioms and belong to refutable structural
conclusions; the naming of fields, the granularity of records and the arrangement of
30


<!-- page 31 -->

order are conventions under the structural constraint. Refuting a structural conclusion
requires refuting the corresponding axiom or premise; refuting a convention requires only
an alternative record of equal checkability. The two kinds must not be labelled alike on
the decision sheet.
10.1
Three recommendations that can be executed directly
Recommendation one: reduce versions to clauses. The rule book must be numbered by
clause and a version represented as a clause set. Without clausing, consent cannot bind,
the construction of Theorem 6.3 fails, and renewal counting has no basis. The cost of
clausing is a one-off numbering; the return is an auditable evolution of versions.
Recommendation two: record the update moments of the two ledgers separately. The
certification ledger records the checker version, the justification ledger the authorisation
list version, each with its own time. A ledger with one merged moment produces a window
at a version change in which certification has updated and authorisation has not, and
verdicts inside that window are neither acceptable nor refusable and can only be pending.
The rule for verdicts inside the window: when the two moments disagree, field four
marks that the authorisation moment lags and field five records pending, neither accepted
nor refused; once the authorisation version catches up with the checker version, the
decision is issued again by the three-reading conjunction.
Recommendation three: write the gap annotation into the decision sheet. A refusal
must carry its gap and its return column, not merely not passed.
The value of the
annotation is not explanation but checkability: a third party can check whether the
refusal holds by the gap, without guessing the reason.
What the three recommendations share is that none changes a conclusion, only the
granularity of the record. This agrees with the stance of the paper: the correctness of a
ledger is guaranteed by structure, not by the detail of its records; but the structure can
be checked only when the records are detailed enough.
31


<!-- page 32 -->

Record of Falsification and Correction
This record is written one line per item, with the original idea, the manner of falsification
and the destination of the asset; only ideas actually overturned or corrected are entered,
entries are never deleted and only repair marks may be appended.
Record one. Original idea: to accept is to be justified. Manner of falsification: Theo-
rem 7.2 and Corollary 7.3 give a combination in which acceptance is true and justification
zero, coercion changing k and not b. Destination of the asset: the third ledger is opened
and acceptance and justification are booked in separate columns.
Record two. Original idea: the three readings can be pressed into one composite score.
Manner of falsification: Theorem 4.3 gives the gap of an (n −1)-reading aggregator, and
the gap is 2−n, which cannot be removed by adding readings, only halved. Destination of
the asset: weighted sums are forbidden, the three readings are columned by coordinate,
and the gap is booked as a reading of its own.
Record three.
Original idea: silence is acquiescence and a version update needs no
renewal. Manner of falsification: Theorem 6.3 and Corollary 6.4 show that when the
authorisation set does not grow, silence makes part of the acceptance illegitimate. Desti-
nation of the asset: renewal is written as Definition 6.2 and silence as the empty-set form
of Definition 6.1.
Record four. Original idea: one failure can be redeemed by later successes. Manner
of falsification:
Theorem 5.2 gives the irreversibility of the posterior going to zero.
Destination of the asset: the asymmetry ratio is booked as a reading (Definition 5.3)
and failure counting is entered at the end of Chapter 5.
The four records share one shape: an idea that merged two things, a theorem that shows
the two cannot be merged arithmetically, and an asset that keeps them apart. None of
the four was repaired by adding a qualification; each was repaired by splitting a column,
which is why the repairs survive the next version of the model.
32


<!-- page 33 -->

Ledger and Consistency Check
Table 8.1 is the ledger of numbered statements of the whole paper.
No.
Statement
Label
Place
2.1
acceptance: the decision to enter a verdict in the ledger of what
may be acted upon
proved
2.2
3.1
acceptance if and only if the three readings are complete and no
independent defect
proved
3.1
4.1
definition of the agreement of an aggregator
proved
4.1
4.2
definition of a reading-restricted aggregator
proved
4.1
4.3
an (n −1)-reading aggregator has agreement 1 −2−n
proved
4.1
5.1
lower bound on the number of successes
proved
5.2
5.2
after one failure the posterior of H0 is identically zero
proved
5.3
5.3
definition of the asymmetry ratio
proved
5.4
5.4
the asymmetry ratio diverges as the defect rate falls
proved
5.4
6.1
silence corresponds to the empty acceptance set
proved
6.1
6.2
a renewal is an acceptance event on a new version
proved
6.1
6.3
accepting A does not entail accepting a larger A′
proved
6.2
6.4
silence does not constitute a renewal
proved
6.3
6.5
a strictly increasing chain needs a fresh explicit acceptance per
version
proved
6.3
6.6
a version that only removes clauses needs no renewal
proved
6.3
7.1
coercion is an operation that only raises the cost of refusal
proved
7.1
7.2
coercion does not change the justification reading
proved
7.2
7.3
a combination with compliance one and justification zero
proved
7.3
7.4
coercion neither produces nor destroys justification
proved
7.3
7.5
self-authorisation: constant reading, mutual information zero
proved
7.4
A.1
eight-cell truth table: one cell one, seven cells zero
measured Table 4.1
A.2
agreement enumerated for n = 3, 4, 5, 6
measured Table 4.2
A.3
four lower bounds on successes and one at δ = 0.01
measured Table 5.1
A.4
posterior computed by powers, four columns
measured Table 5.2
A.5
six overall report scores, agreement and error cells
measured Table 5.3
A.6
renewal counts of four clause chains
measured Table 6.1
A.7
sampling counts for the understanding reading (θ = 0.8/0.5/0.9)
measured 2.5
A.8
expected cost of the two checking orders
measured App. A
A.9
entropic basis of the zero information of self-authorisation
measured 7.4
E.1
fourth-reading candidates not folded in
program
3.3
E.2
three-valued version of the gap not developed
program
8
E.3
the lower bound fails under correlated defects
program
8
E.4
mutual authorisation not treated
program
8
Table 8.1: Ledger of numbered statements (33 entries)
Table note. The number of rows equals the number of labelled statements in the paper:
twenty proved, nine measured, four program, thirty-three in all; each number corresponds
to a statement in the text and each place to a section or table that exists.
33


<!-- page 34 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Arrow, Kenneth J. 1951. Social Choice and Individual Values. New York: Wiley.
[2] de Millo, Richard A., Richard J. Lipton, and Alan J. Perlis. 1979. “Social Processes and
Proofs of Theorems and Programs.” Communications of the ACM 22 (5): 271–280.
[3] de Moura, Leonardo, and Sebastian Ullrich. 2021. “The Lean 4 Theorem Prover and
Programming Language.” In Automated Deduction – CADE 28, 625–635. Lecture Notes
in Computer Science 12699. Cham: Springer.
[4] Gödel, Kurt. 1931. “Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I.” Monatshefte für Mathematik und Physik 38: 173–198.
[5] Habermas, Jürgen. 1975. Legitimation Crisis. Translated by Thomas McCarthy. Boston:
Beacon Press.
[6] Hales, Thomas C. 2008. “Formal Proof.” Notices of the American Mathematical Society
55 (11): 1370–1380.
[7] Hart, H. L. A. 1961. The Concept of Law. Oxford: Clarendon Press.
[8] Jeffreys, Harold. 1961. Theory of Probability. 3rd ed. Oxford: Clarendon Press.
[9] Lakatos, Imre. 1976. Proofs and Refutations: The Logic of Mathematical Discovery.
Cambridge: Cambridge University Press.
[10] Lessig, Lawrence. 2006. Code: Version 2.0. New York: Basic Books.
[11] Raz, Joseph. 1986. The Morality of Freedom. Oxford: Clarendon Press.
[12] Turing, Alan M. 1936. “On Computable Numbers, with an Application to the
Entscheidungsproblem.” Proceedings of the London Mathematical Society 42 (1): 230–265.
[13] Weber, Max. 1978. Economy and Society: An Outline of Interpretive Sociology. Edited by
Guenther Roth and Claus Wittich. Berkeley: University of California Press.
[14] Wiles, Andrew. 1995. “Modular Elliptic Curves and Fermat’s Last Theorem.” Annals of
Mathematics 141 (3): 443–551.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the
Verdict: The Residual Structure of Machine Decidability and the Mechanism of
Temporal Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict
and the Reach of Truth—the Residual Operator, Temporal Leakage and the Invariant
Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
34


<!-- page 35 -->

[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine
Proof—Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of
Understanding.” Zenodo. https://doi.org/10.5281/zenodo.24994039.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of
Evolution—Selection Circuits, Multi-Level Granularity, and the Clearing House of a
Silicon Ecology.” Zenodo. https://doi.org/10.5281/zenodo.24994618.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the Network in
the Post-AI Era—A Conceptual Framework Centred on Verifiable Performance.” Zenodo.
https://doi.org/10.5281/zenodo.24995394.
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Problem after
Artificial Intelligence—Verdict Coalitions, Layered Capture, and Defences inside the
Protocol.” Zenodo. https://doi.org/10.5281/zenodo.24996699.
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts G; The Arms Race of
Verification—Coevolutionary Dynamics of Solvers and Checkers.” Zenodo.
https://doi.org/10.5281/zenodo.24998520.
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the
Protocol Layer after Artificial Intelligence—Verdicts, Review, and Machine Settlement.”
Zenodo. https://doi.org/10.5281/zenodo.25009591.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts I; The Application-Layer
Entrance after Artificial Intelligence—Agentic Consumption, Agentic Search, AI-Native
Games and the Personal Avatar.” Zenodo.
https://doi.org/10.5281/zenodo.25010524.
35


<!-- page 36 -->

Appendix A. Reckoning Rules and the Cost of the
Two Checking Orders
Rule one: the eight-cell table is obtained by enumerating all combinations of the three
readings and listing them directly, with no estimated component.
Rule two: the agreement is obtained by enumerating Boolean functions and comparing
them cell by cell; there are 256 functions for n = 3 and 65536 for n = 4, while for n = 5
and n = 6 the grouping formula is used, since a full enumeration would need 232 and 264
functions. The two routes were checked against each other on the cases where both are
tractable, and they agree.
Rule three: the number of successes is computed directly from ln(1/δ)/(−ln(1 −ϵ0)),
with no approximation; readings are kept to two decimals and rounded up to an integer.
Rule four: renewal counts are decided version by version from the containment relation,
with no estimate.
Rule five: the two checking orders are costed from one set of unit costs, so that the
comparison is between orders and not between cost models.
Rounding: fractions are given to six decimals, 7/8 = 0.875000 and 1/8 = 0.125000; counts
are given to two decimals together with the integer; the asymmetry ratio is given to two
decimals. If a discrepancy appears in a recomputation, the most likely place is rule two
at the boundary between the grouping formula and full enumeration for n = 6; elsewhere
there is no room for discrepancy.
The expected cost of the two checking orders can be written out.
The cost of the
certification reading is proportional to the certificate chain length L with unit cost cr;
the cost of the understanding reading is proportional to the number of terms T with unit
cost cu (a human is involved); the cost of the justification reading is a constant ca. In the
order justification, certification, understanding, the expected cost is
ca + (1 −pa) L cr + (1 −pa)(1 −pr) T cu,
where pa is the share of verdicts with zero justification and pr the share with zero
certification; a verdict refused at an earlier step pays no later cost.
With L = 10, cr = 1, T = 5, cu = 2, ca = 0.1, pa = 0.3 and pr = 0.1, the forward
order costs 0.1 + 0.7 × 10 + 0.7 × 0.9 × 10 = 13.400. The reverse order, understanding,
certification, justification, costs 10 + 0.9 × 10 + 0.9 × 0.9 × 0.1 = 19.081. The difference
is 5.681, which is 42.40% of the forward order. [Measured]
The reading says that the cost effect of the order is large, and that its source is not the
unit cost of a step but whether a refused verdict has paid for later steps. Putting the
constant-cost step first stops the 30% of ultra vires verdicts at the cheapest step and saves
the two expensive ones. The order does not affect the truth value; it affects the cost, and
the size of the effect is computable. In process design the order should be decided by the
36


<!-- page 37 -->

cost table, not by habit.
Appendix B. Criterion Cards and Hard Limits
Criterion B1 (Theorem 3.1). If the three readings are complete and there is no inde-
pendent defect the verdict is acceptable; if any reading is zero it is refused with a gap
annotation. The check is reading by reading; a total score may not replace it.
Criterion B2 (Theorem 4.3). A single reading, or any two readings, give an agreement of
at most 1 −2−n. The check is: if the ledger uses fewer than n readings, it must disclose
the gap 2−n.
Criterion B3 (Theorem 5.2). Failures and successes are recorded in separate columns.
The check is: no subtraction is performed between the two columns. A ledger containing
a net score violates this criterion.
Criterion B4 (Theorem 6.3). The number of renewals equals the number of versions that
add clauses. The check is: compare the clause sets version by version; a version that only
adds counts, a version that only removes does not.
Criterion B5 (Theorem 7.2). The justification reading must be computed under the zero-
cost counterfactual. The check is: the inputs of the reading contain no cost of refusal
k.
Criterion B6 (Proposition 7.5). A court’s authorisation list may not contain itself. The
check is: the intersection of the list entries with the issuer is empty.
Limits B7. The following are the hard limits this paper can recompute: the agreement
of the three-reading conjunction, 8/8; the ceiling of two readings, 7/8; the gap, 1/8;
the number of successes, 299 (with ϵ0 = 0.01, δ = 0.05); the asymmetry ratio, 298.07;
renewals on a chain of five versions, 4; the mutual information of self-authorisation, 0.
The condition for updating a limit is a change of premise. If a reading takes a third value,
if a version is no longer represented as a set of clauses, if defects change from independent
to correlated, if coercion also changes belief, or if authorisation changes from direct to
mutual, then the corresponding limit must be recomputed under the new premise and
the old limit may not be carried over. The table records hard numbers under this binary
independent model, not universal constants across models.
Appendix C. List of Counterexamples
Counterexample C1 (against two readings suffice). The cell (1, 1, 0): two readings at one
and justification at zero. A two-reading aggregator returns 1 there and the conjunction
returns 0. Hence two readings are not enough.
Counterexample C2 (against the net score). Ten successes and one failure: the net score
37


<!-- page 38 -->

is nine successes, while the true state is that H0 has already been excluded. Hence the
net score is wrong.
Counterexample C3 (against silence is renewal). Av non-empty and Acc empty. Autho-
risation is zero, so silence is not a renewal.
Counterexample C4 (against every change needs consent). A′ is a subset of A. Accepting
A entails authorising A′ without a fresh event. Hence every change needs consent is false.
Counterexample C5 (against coercion produces justification). Take b with F(b, 0) = 0
and k large enough that F(b, k) = 1. Compliance is 1 and justification is 0. Hence
coercion produces compliance, not justification.
Counterexample C6 (against coercion destroys justification). If b satisfies F(b, 0) = 1
then L = 1 for every k. Hence coercion does not destroy justification.
Counterexample C7 (against self-authorisation is valid). A court that authorises itself has
a justification reading identically 1, independent of verdict quality; its mutual information
is zero and its justification ledger carries no information.
The counterexamples are used for checking, not for proving: each corresponds to a
common claim that has been refuted, and a review first looks for that claim in the ledger
and then applies the counterexample to the cell or the likelihood structure. A scheme not
covered by the list must still be checked against the eight cells and the likelihood ratio.
38


<!-- page 39 -->

Appendix D. Glossary
Term
Meaning
Place
certification
reading
binary reading: whether the certificate is
recomputable
2.1
understanding
reading
binary reading: whether the receiver can state the
conditions of application and of counterexample
2.1
justification
reading
binary reading: whether the receiver is entitled to
accept
2.1
acceptance
decision to enter a verdict in the ledger of what may
be acted upon
2.2
reliability axiom
what is accepted may be relied upon, hence all three
readings are required
2.2
completeness
axiom
with the three readings complete and no independent
defect, a refusal needs an independent reason
2.2
independent defect
a defect outside all three readings
2.2
aggregator
a function computing the acceptance value from
readings
4.1
agreement
share of cells on which an aggregator equals the
conjunction truth table
4.1
gap
complement of the agreement, equal to 2−n
4.1
defect rate
probability ϵ that a verdict exposes a defect
5.1
likelihood ratio
probability of an observation under H1 over its
probability under H0
5.1
asymmetry ratio
the ratio R of successes to one failure
5.4
clause set
the subset Av of clauses carried by a version
6.1
acceptance state
the set Acc of clauses the receiver has actually
accepted
6.1
silence
the acceptance state is empty
6.1
renewal
one acceptance event on a new version
6.1
clause removal only the new clause set is a subset of the old
6.3
right of exit
the receiver’s right to withdraw its acceptance
6.5
counterfactual
reading
the decision to accept at zero cost of refusal
7.1
coercion
an operation that only raises the cost of refusal
7.1
compliance
the actual decision to accept, a
7.3
self-authorisation
the authorisation list contains itself
7.4
mutual information the information two variables share
7.4
Table D.1: Glossary of terms with their places of definition
The glossary obeys the rule of a single meaning: a term listed here takes only the meaning
given here throughout the paper and is not renamed from chapter to chapter. Where a
daily word has a technical meaning here (gap, compliance, silence), this paper’s definition
governs; where a term is shared with the other papers of the series (verdict, criterion,
39


<!-- page 40 -->

review), the series glossary governs and this paper does not define it again.
Appendix E. Open Problems and Restart Conditions
Open problem one (artefact authenticity).
Authenticity as a candidate for a fourth
reading has not been folded into the conjunction. Restart condition: a channel of fact-
checking external to the ledger appears, and the checker of that channel is distinct from
the issuer and from the receiver; then a new reading can be opened and the number of
cells and the gap recomputed.
The restart has three steps: register the issuer and the time of the external check, verify
its independence from the issuer and the receiver, and then fold the new reading into the
conjunction and recompute the cells and the agreement. If any step fails checkability, the
reading stays a candidate and is not folded in.
Open problem two (three-valued readings). The structure of the gap after a third value,
undetermined, is introduced has not been developed. Restart condition: give the rule
for when undetermined turns determinate, prove that the rule agrees with the binary
conjunction on the determinate cells, and recompute the agreement on the 27 cells.
Open problem three (correlated defects). The lower bound of Theorem 5.1 fails when
defects are correlated.
Restart condition: build a joint probability model for verdict
defects, give the recursion of the likelihood ratio under correlation, and recompute the
number of successes needed.
Open problem four (mutual authorisation). The case of two authorisation lists constrain-
ing each other is not treated. Restart condition: compute the mutual information under
mutual constraint and decide whether the reading is still constant; if it is not, give the
condition under which mutual authorisation may be booked.
Appendix F. Division of Labour with the Series
This paper opens the third ledger beside the first (adjudication) and the second (settle-
ment). The definition and allocation of adjudication power are in Chapter 1 of F, and
this paper does not restate them; the settlement fields and the terms of discharge are in
Chapter 6 of H, and this paper refers to their alignment only where the two ledgers must
agree; the verifiability of a claim of performance is in Chapter 3 of E, and this paper does
not define performance again.
Cross-paper references are pointers at chapter level only: no theorem of another paper
is cited, nothing is proved across papers, and no reading of another paper is restated.
The accounts of recognition and conflict between courts are in Chapter 2 of K; the
arrangements for repair after a failed adjudication are in Chapter 4 of L. Every reading
in this paper is computed independently by a local script and copies no result of another
40


<!-- page 41 -->

paper.
Independent computation means that this paper copies no agreement, posterior or count
of any other paper; across papers only fields and rules are transmitted, never numbers.
Where a later paper cites a reading of this paper it must cite the inputs along with the
reading, the defect rate ϵ0, the tolerance δ and the structure of the clause chain; a number
without its inputs is not a checkable record in another paper’s ledger.
Appendix G. A Complete Specimen of a Decision
Card
This appendix gives the decision card of one verdict, arranged by the seven fields of
Chapter 9, to show the shape of the format in an actual record. The specimen contains
no real institution, only fields.
Field
Record
Reading
one
verdict itself: artefact W-0417, value 1, layer fact, time
T-2026-03-11-09
—
two
certification: checker version C-2.1, recomputation path C-2.1 to
R-3 to result 1, result consistent
1
three
understanding: glossary T-7, application condition the artefact
satisfies rule R article three and its parameter lies in [a, b],
counterexample condition if the parameter leaves [a, b] the
verdict is false
1
four
justification: list version L-5, entry article three of fact
adjudication, valid until T-2027-01-01, right of exit withdrawable
1
five
conjunctive result: accept
—
six
gap annotation: none
—
seven
direction of disposal: none
—
Table G.1: A decision card with all seven fields complete
The rule for a missing validity period: the justification reading is recorded as zero, whether
or not the entry is in the list. The reason is that the authorisation may have lapsed, and a
lapsed authorisation and an ultra vires one are both failures of entitlement in bookkeeping;
the period field and the entry field are both indispensable, and a general phrase such as
valid indefinitely may not replace a dated record. Where the state of exit is missing, the
exit is treated as frozen, under the rule of Section 6.5.
All seven fields of this card are complete and all readings are 1, so the verdict is accepted.
If the entry of field four is changed to article four of fact adjudication, the justification
reading is 0, the conjunction is 0, the verdict is refused, the gap annotation reads one
justification entry missing and the direction of disposal reads returned to the justification
column.
If the counterexample condition of field three is changed to not given, the understanding
41


<!-- page 42 -->

reading is 0, the verdict is refused, the gap annotation reads understanding lacks a
counterexample condition and the direction reads returned to the understanding column.
The practical point is that the understanding reading is not having understood but being
able to say when the verdict is false: a verdict without a counterexample condition has
an understanding reading of zero even if its wording is clear.
If the recomputation path of field two is changed to already recomputed, the certifica-
tion reading is 0, because the path cannot be replayed; the verdict is refused, the gap
annotation reads certification lacks a replayable path. The point is that the core of the
certification reading is not having computed but being able to replay.
The three variants show what the format does: it turns why not accepted into a checkable
position rather than a paragraph of explanation. An explanation can be argued; a position
cannot.
The artefact number, version numbers and times in the specimen are placeholders and
correspond to no real institution and no real verdict. The specimen demonstrates the
correspondence between fields and is not an actionable record of authorisation; the values
of a real decision card must be filled from the actual records of the certification ledger
and the justification ledger, and the specimen values may not stand in for them.
One line to keep: a decision card that cannot name the reading in which it fails is not
a card but an opinion, and the seven fields exist so that the naming is a lookup rather
than an argument. Between the accepted card and the refused card there is no partially
accepted state; there is only the same card with a gap written in a different field.
42

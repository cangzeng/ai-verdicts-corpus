

<!-- page 1 -->

AI Verdicts F; The Collusion Problem after Artificial
Intelligence - Verdict Coalitions, Layered Capture, and
Defences inside the Protocol
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
When performance adjudication moves from an in-house process to a market
service, the right to adjudicate itself becomes a purchasable commodity. This paper
argues that the move introduces a failure mode that has not been treated head on,
namely collusion. It gives a typology that distinguishes horizontal collusion within a
layer, vertical capture across layers, and rule collusion at the level of governance, and
proves an impossibility theorem showing that the three are projections of the three
vertices of one triangle: a coalition may hold at most two of member scalability,
common knowledge of loyalty, and external indistinguishability.
It then gives an equilibrium characterisation of the immunity condition: honest
adjudication is an equilibrium if and only if the product of the detection probability
and the penalty intensity is not below the side payment of a single lenient verdict;
where the condition fails, symmetric collusion is an equilibrium. The feasibility
boundary of defence is thereby characterised exactly. On that basis four defences
inside the protocol are constructed, namely canary tasks, commit-and-reveal ran-
dom assignment, two-sided staking and structural antitrust, and each is shown to
press a different vertex, so that collusion migrates continuously and leaves a trace
in migrating.
The paper further states the residual boundary of protocol defence: full-stack
vertical integration and capture at the governance layer cannot be cured inside the
protocol, and their only constraint comes from auditable disclosure of ownership and
from contestability. Two observable measures and two ex ante falsifiable predictions
are registered, all thresholds conventional and all statuses recorded as proposed
and unverified. Every conclusion takes large-scale unattended settlement among
heterogeneously attributed nodes as its conditional premise.
Keywords: agent network; collusion; impossibility triangle; Nash equilibrium; adjudica-
tion rights; settlement immunity
1


<!-- page 2 -->

1
Introduction
1.1
Four roles and one threshold
An ecosystem of performance adjudication is structurally composed of four roles: the
producer of verdicts, who translates a task goal into an executable acceptance criterion;
the performer, who produces a candidate result; the reviewer, who recomputes the verdict
independently; and the settler, who transfers value and books it according to the verdict.
When the four roles are all performed inside one party, the problem of collusion does
not arise: internal coordination is not collusion, it is quality management. Collusion is
a structural concept and is meaningful only where an interest boundary exists between
roles. That sentence is the threshold of the whole paper: it moves collusion from a moral
word to a structural word.
This is also the price of an open network. Heterogeneous attribution turns adjudica-
tion from a process into a market: verdict factories sell criterion packages to strangers,
review nodes sell recomputation to strangers, reputation services sell credit reports to
strangers. The market brings the efficiency of division of labour and, with it, a plain
question: when verdicts can be bought with money, who adjudicates the adjudicator.
1.2
Why a moral declaration does not answer it
The question cannot be answered by a moral declaration. A verdict factory can sell more
criteria by being lenient, a review node can keep a large client by letting a result through,
and a reputation service can charge a fee by raising a score. Each role’s rational behaviour
is blameless when viewed alone, and their composition may be a systemic distortion of
the whole adjudication ecology.
The peculiar danger of the distortion is that it hides itself: what collusion lowers is
precisely the dispute rate, and a low dispute rate reads as a healthy signal under the naive
reading. Hence the first consequence of collusion is not the number of wrong verdicts but
their visibility.
Blockchain practice supplies an isomorphic precedent. The right to order transac-
tions in a decentralised exchange was designed as a neutral infrastructure function, and
practice showed that it could be used systematically to extract value, with extraction
strategies escalating under competition. The ordering right and the adjudication right
are structurally isomorphic: both are control over which conclusion is registered, and in
what order.
1.3
The four steps of this paper
Step one, in Chapter 3, states the typology: horizontal collusion, vertical capture, and
rule collusion at the governance layer. Step two, in Chapter 4, proves that the three
are projections of the three vertices of one triangle: a coalition may hold at most two of
scalability, common knowledge of loyalty, and external indistinguishability.
Step three, in Chapter 5, turns whether defence is feasible from an engineering judge-
ment into an if-and-only-if: the detection probability times the penalty intensity is not
below the side payment. Step four, in Chapters 6 and 7, gives four mechanisms and a
three-tier configuration, and states two residual boundaries that cannot be cured.
2


<!-- page 3 -->

1.4
Four things this paper does not do
First, it does not refine equilibria in a dynamic game. Chapter 5 characterises a one-
period Nash structure, not multi-period bargaining; reputation effects and equilibrium
selection are beyond the scope here.
Second, it does not predict incidence. How much collusion occurs in a real ecology
depends on market size, enforcement by jurisdiction and incumbent platform strategy,
and this paper does not estimate it.
Third, it does not claim complete defence. A completeness claim would be refuted by
the theorem of Chapter 4, since the closed interior of the triangle does not exist.
Fourth, it does not assume machine intention.
Collusion here is a statistical and
structural object that leaves traces, not a psychological one.
1.5
Terms
Adjudication right means control over which conclusion is registered for a performance,
and it contains three places: making the criterion, executing the verdict, and registering
the result. The three may be separated or merged under one party, and the merger is the
full-stack integration of Chapter 8.
Side payment means the expected extra gain of a single lenient verdict, from bribery,
revenue sharing or score trading, converted into one number. The reason for conversion
is that the three are isomorphic in their incentive to the adjudicator: each buys an extra
gain with a wrong conclusion.
Immunity condition means the condition under which honesty is an equilibrium, of
the form detection probability times penalty intensity not below the side payment. It is
an inequality, not a ratio; hence it gives a boundary and not a target value.
1.6
Position among the literature
The five anchors of the paper each have a predecessor. The first is quality distortion
under asymmetric information; Akerlof’s treatment of the market for lemons gives its
prototype, since when the buyer cannot verify quality the bad drives out the good. The
difference here is that once the adjudication right is marketed, the verifier itself becomes
purchasable, and distortion migrates from the commodity layer to the adjudication layer.
The second anchor is the observation problem under principal and agent; Holmström’s
treatment makes observability the central constraint of incentive design. The inequality
of Chapter 5 is a special case: the audit rate is the price of observability, and the penalty
intensity is the severity of the response once observed.
The third anchor is the organisational economics of collusion; Tirole, and McAfee and
McMillan, treat collusion inside an organisation and bidding rings respectively. Their
common insight is that the stability of collusion depends on the information structure
among members, and this paper rewrites that judgement as a triangular constraint:
the information structure is common knowledge of loyalty, the size of membership is
scalability, and the outward face is indistinguishability.
The fourth anchor is the problem of attributability in cryptographic protocols; Blum’s
coin flipping by telephone gives a prototype, since making non-repudiation a protocol
goal requires extra structure when there is no trusted third party. Proposition 4.3 is its
counterpart in the adjudication setting: when credentials can be forwarded, attribution
cannot be completed inside the protocol.
3


<!-- page 4 -->

The fifth anchor is the practice of extraction through ordering rights on chain; the
record by Daian and others shows how a neutral function is used systematically. This
paper generalises the ordering right into the adjudication right and upgrades the use from
a description of behaviour to a structural constraint.
The position can therefore be stated clearly: this paper does not propose a new
mechanism of distortion but places existing mechanisms inside a constraint defined by
three vertices, so that which vertex defence should press becomes an answerable question.
1.7
The three separations of adjudication
The adjudication right is not a single act but is composed of three places: making the
criterion, executing the verdict, and registering the result. When the three are separated,
buying any one of them can change only part of the conclusion; when the three are
merged, one purchase changes the whole conclusion. Hence the degree of separation is
the primary structural parameter of an adjudication ecology.
The three separations also decide where the typology of Chapter 3 lands. Horizontal
collusion occurs mainly at execution, because executors are the most numerous and the
hardest to check one by one; vertical capture occurs mainly between the making and the
registering places, because those two involve capital and measure; rule collusion occurs
at the junction of the three, namely who decides who executes and by what measure the
result is registered.
The degree of separation should be measured not by an organisational chart but by
the overlap of the controllers of the three places. A simple proxy is this: the nominal
overlap between the party that publishes criteria and the party that executes, and the
capital overlap between the executing party and the registering party; separation holds
when both overlaps fall below a threshold. The paper does not give the value of the
threshold, because it depends on the size of the industry.
The use of this section is to give the mechanisms of Chapter 6 a surface to act on: the
canary acts on execution, two-sided staking on the junction of execution and performance,
antitrust on the distribution of controllers across the three. When the surface is clear,
the failure mode can be located, as in Section 6.5.
1.8
Three counterexample intuitions
Counterexample one: an ecology in which everyone is honest and the audit rate is zero.
In such an ecology honesty is not an equilibrium but a habit; once the first buyer of
verdicts appears, the habit breaks and cannot restore itself. Hence an ecology with zero
audit is not more trusting but more brittle.
Counterexample two: an ecology with a high audit rate and a penalty of zero. A
lenient verdict is detected and not punished, and detection produces only a record. The
value of a record depends on whether it enters the next allocation; if it does not, frequent
audit is only an expensive observation.
Counterexample three: an ecology with heavy penalties and the adjudication right
held by one party. The penalty is then equivalent to an internal sanction: the left hand
fines the right, and on a consolidated statement the fine cancels. This shows directly why
the full-stack integration of Section 7.2 voids the inequality: the inequality relies on the
penalty landing on a different party’s account.
The common use of the three is to draw the conditions under which the inequality
4


<!-- page 5 -->

holds: audit non-zero, penalty non-zero, and the penalty landing on an external account.
One missing, and the conclusion of Theorem 5.1 does not hold, while the ecology may
still look as if it were working normally.
1.9
Three disciplines of writing
Discipline one: assertions and readings are labelled separately. Whatever is structural
and can be proved or refuted is marked proved; whatever is a numerical reading is marked
measured; whatever theoretical work is unfinished is marked program. The three are not
mixed, and if any one is mislabelled, the label census of Chapter 8 fails.
Discipline two: every assertion is followed by two fixed lines, the preserved meaning
and the easy misreading. The first states the position of the assertion in the system, the
second the most common error of reading. Neither is rhetoric; both are interfaces against
misreading.
Discipline three: no number is written that a third party cannot recompute. A reading
that cannot be reproduced from public parameters is not written here; a reading that
is written carries its parameters and its measure.
That discipline makes the reading
table look thinner than comparable papers, but it guarantees that every number can be
checked.
The price of the three disciplines is restraint in length and expression: no word such
as significant or substantial may stand in for a number, and no word such as obvious
may stand in for a proof skeleton. The gain is that every sentence can be located at a
checkable object.
2
The External Ledger and Machine Records
This chapter registers the ex ante form, the observational measure and the decision
procedure of every empirical assertion in the paper.
The rulebook is frozen on the
registration date, and after the freeze no clause accepts retroactive adjustment.
The
chapter is read-only in later construction and review.
2.1
Three observational measures
Record 2.1 (Concentration). Concentration of adjudication services is defined as the
sum of the market shares of the top two providers of verdict and review services. It takes
values from zero to one. Decision state: measurable on the settlement records of a public
task stream, independent of any mechanism deployed by this paper. [Measured]
Record 2.2 (Clustering of pass rates). Clustering of pass rates is defined as the mul-
tiple by which the historical pass-rate distribution of one adjudicator on a class of tasks
deviates from a random benchmark, computed as the ratio of the coefficient of dispersion
to the binomial benchmark. Below zero point five times is dispersed; above three times is
clustered. [Measured]
Record 2.3 (Revision rate). The revision rate is defined as the proportion of adjudica-
tions that enter dispute and are finally revised. Decision state: measurable, and from the
same source as the two preceding items. [Measured]
5


<!-- page 6 -->

2.2
Two ex ante assertions
Record 2.4 (Assertion one). Under the frozen rules, within the observation window
the rank correlation between the top-two concentration of adjudication services and the
revision rate is positive, with an absolute value above zero point four. [Measured]
Record 2.5 (Assertion two). Within the same window, task classes whose pass-rate
clustering exceeds three times the binomial benchmark have a revision rate higher than
classes below one point five times the benchmark, and the difference exceeds five percentage
points. [Measured]
Record 2.6 (Opportunity cost). The threshold of zero point four is conventional and
not derived: a value not above zero point two would make the assertion nearly true by
construction and deprive it of discriminating power, while a value above zero point six
would make it indistinguishable from noise at a reasonable sample size. The grouping
thresholds of three point five and one point five times are likewise conventional. [Measured]
2.3
The decision procedure and zero backfill
Record 2.7 (Third-party decision). After the window closes, any third party able to
reproduce the measures holds the adjudication right; the process is independent of the
author of this paper. Registration state: proposed, unverified. [Measured]
Record 2.8 (No backfill). No entry of this chapter is backfilled, replaced or deleted after
the registration date; a typographical error is handled by adding an erratum entry that
stands beside the original, and the original is never overwritten. [Measured]
2.4
Boundary
Record 2.9 (Boundary). This chapter contains no conclusion text, only measures, asser-
tions and the decision procedure; a dispute about a measure requires checking a document,
a dispute about a conclusion requires checking Chapters 3 to 7. [Measured]
Record 2.10 (Timestamps). The window starts on the first quarter after the registration
date; its length is given in the assertion and is not adjusted during execution. [Measured]
2.5
Measure differences from neighbouring literature
Record 2.11 (Different source). The three measures here are not from the same source as
those of the paper on temporal leakage. That paper takes the difference between the time of
adjudication and the time of fact as its main object, while this paper takes concentration,
clustering and revision as its objects; the two may share task-stream data but cannot
substitute for each other. [Measured]
Record 2.12 (No incidence rate). This paper does not use the incidence of collusion as
a measure. The reason is that observing that quantity requires admitting that collusion
exists, and the admission itself changes the behaviour of the observed; structural quantities
that can be observed are used instead, at the cost of losing a direct reading of incidence.
[Measured]
6


<!-- page 7 -->

Record 2.13 (Review by third parties). The right to recheck the measures belongs to
third parties. If a third party adopts a different measure inside the window, the results
must be reported side by side; it may not replace the measure here and still claim the
same assertion. [Measured]
Record 2.14 (Relation to verifiable performance). The relation to the paper on verifiable
performance is this: that paper gives the conceptual framework of performance verifiabil-
ity, this paper gives a failure mode inside it; the interface between the two is the term
adjudication right, whose definition follows Chapter 1 of this paper. [Measured]
2.6
Window design
Record 2.15 (Length). The window is one quarter. Shorter, and the denominator of
the revision rate is too small and noise dominates the reading; longer, and ownership
and seat structures may already have changed and the stability of the measure cannot be
guaranteed. [Measured]
Record 2.16 (Start). The window does not start on the registration date but on the first
day of the first natural quarter after it. The reason is that structural adjustment provoked
by the act of registration tends to occur near the registration date, and excluding that
stretch reduces the registration effect. [Measured]
Record 2.17 (Rule changes). If the rules change inside the window, the results must
report separate readings for the period before and after; the two segments may not be
merged into one number. The reason is that a rule change may itself be the trace of rule
collusion, and merging erases the trace. [Measured]
Record 2.18 (Spacing). The gap between windows is not shorter than one quarter.
Consecutive windows put the observed into a permanently observed state, its behaviour
changes, and the readings lose comparability. [Measured]
2.7
Three observational artefacts
Artefact one: a change in task structure. If the distribution of task types changes inside
the window, the change in the revision rate may come from the type mix rather than
from collusion. The remedy is to compare within one task type, not across the total.
Artefact two: a change in the dispute threshold. Once the conditions for accepting
a dispute are relaxed, the composition of the sample entering dispute changes and the
revision rate moves with it. That artefact is easily confused with rule collusion, which is
why the rule-change record of Section 2.6 requires segmented readings.
Artefact three: sample selection.
Only adjudications that are disputed enter the
denominator of the revision rate, and dispute itself may be suppressed. The stronger
the suppression, the higher the revision rate and the more actual errors, so two opposite
biases can coexist in one reading.
The common principle for the three artefacts is to control the variable rather than to
drop the sample. Dropping shrinks the reading but also removes the dropped part from
the record, and the record itself is the basis of the review in Section 7.5.
7


<!-- page 8 -->

2.8
The interface between measures and typology
The three measures are not parallel indices; each anchors a structure. Concentration
anchors the space of horizontal collusion, because mutual non-review within a layer needs
almost no coordination once shares are high; clustering anchors the batch size of a single
point of leniency, because the deviation of one adjudicator accumulates in the distribution;
the revision rate anchors the visible part of the deviation of results, because only disputes
that are accepted enter the denominator.
The point of anchoring is to give the typology of Chapter 3 an observable entrance.
Without the three measures the typology is a set of definitions; with them, each structure
corresponds to a proxy that a third party can observe, even if the proxy is imperfect.
The price of anchoring is a gap between proxy and structure. The size of the gap
is described by the direction of bias in Section 8.6: concentration cannot see vertical
capture, clustering cannot see rule collusion, and the revision rate cannot see suppressed
disputes. The gap cannot be removed, only compressed by cross-checking.
3
The Typology of Collusion: Three Structures, One
Triangle
This chapter first states three structures and then compresses them into one triangle.
The basis of the compression is left to the theorem of Chapter 4; here only the structural
descriptions and the definitions of the three vertices are given.
3.1
Horizontal collusion
Definition 3.1 (Horizontal collusion). Several independent nodes within one layer reach
a tacit understanding: verdict factories endorse each other’s criteria, and review nodes
stop rechecking each other’s releases. The mark is the absence of a single controller, and
the glue is repeated play. [Proved]
Preserved meaning. It moves the tacit understanding of several parties within a layer
from a moral question to a structural one: what it attacks is the assumption of statistical
independence. Easily misread as: thinking that horizontal collusion requires an explicit
agreement; a tacit understanding suffices, and an explicit one leaves more traces.
The point of application of horizontal collusion is to degrade several independent
adjudications into several signatures of one adjudicating party. Once market share is
concentrated enough, that degradation needs no agreement at all, only a general refusal
to recheck each other.
3.2
Vertical capture
Definition 3.2 (Vertical capture). Nodes across layers form a concealed interest alliance:
a verdict factory holds equity in a performing node, or a review node takes a side payment
according to the release outcome. The mark is a capital tie or a long private contract,
and what it attacks is the isolation between layers. [Proved]
Preserved meaning. It points out that isolation between layers is maintained not by
a statement of duties but by the separation of ownership. Easily misread as: thinking
8


<!-- page 9 -->

that checking whether parts come from the same source is enough; a bill-of-materials
overlap detects the common origin of parts, not the common origin of ownership.
One controller can run two review services that look heterogeneous. Then double
review is only two channels of one will, and the full-stack integration of Chapter 8 is its
extreme form.
3.3
Rule collusion at the governance layer
Definition 3.3 (Rule collusion). Not colluding over a single verdict but over the rules
of adjudication: the seats of the escalation channel, the holder of final adjudication, and
the place where the standard is made are systematically allocated to interested parties.
[Proved]
Preserved meaning. It names the deepest layer: it does not earn from a particular
wrong verdict, it earns from the space of rules itself. Easily misread as: thinking that
rule collusion is only a matter of bias; what it narrows is the space of rules that settlement
can test, and the victim does not even have the syntax to raise a dispute.
Its return comes not from one wrong settlement but from the continuous narrowing
of the tested space. Hence it cannot be detected by statistics but only by an audit of the
rule changes themselves.
3.4
The three vertices
Proposition 3.4 (The three vertices). Each of the three collusions pays by giving up
one vertex: horizontal collusion gives up external indistinguishability, vertical capture
gives up scalability, and rule collusion sacrifices the institutional meaning of scalability
by monopolising the right of exit. [Proved]
Preserved meaning. It compresses three phenomena into three faces of one constraint,
so that defence need not fight the three one by one. Easily misread as: thinking that
the triangle is a classification table; it is a constraint, and any coalition can choose only
two of the three vertices.
The three vertices are defined as follows. Scalability means that any new member
can join without a renegotiation of all members. Common knowledge of loyalty means
that every member can be certain that the others will not defect in this round. External
indistinguishability means that the communication of the coalition is indistinguishable,
to an outside observer, from ordinary business communication.
The trade-offs among the three are proved by the theorem of Chapter 4. The use of
this chapter is to give the intuition of the trade-off: a tacit understanding must eventually
be identified by detection, a secret contract cannot scale indefinitely, and a rule monopoly
cannot keep a neutral appearance.
3.5
Mixed forms
The three structures rarely appear alone in reality. What is common is a mixed form: a
leading verdict factory holds capital relations with two review services (vertical), reaches
a tacit understanding of mutual non-review with three others (horizontal), and sends one
seat to the governance committee (rule). When the three coexist, a defence that presses
only one vertex leaves the other two channels open.
9


<!-- page 10 -->

The key property of the mixed form is cost sharing: the maintenance cost of a
horizontal understanding is the lowest, because it needs no explicit agreement; the cost
of vertical capture is intermediate, since it needs ownership or a long contract; the cost
of rule collusion is the highest, since it needs seats and procedural arrangements, but its
return is the most durable. Hence the usual order of evolution is horizontal, then vertical,
then rule, and not the reverse.
That order carries an early-warning meaning: when the horizontal understanding
of an ecology has been effectively suppressed and the dispute rate has not fallen, one
should first suspect that vertical capture has already been completed rather than that
the suppression failed. That judgement is not a theorem but an empirical order derived
from cost sharing, and it is marked here as an explanation rather than a conclusion.
The mixed form also explains why a single-point defence often looks ineffective: the
defence did work, but the channel it pressed is not the one currently carrying the collusion.
The migration principle of Corollary 4.4 is prepared for exactly this observation.
3.6
The price structure of the adjudication right
Once the adjudication right can be bought it has a price. The price has three parts: the
licence fee for the criterion, charged per use; the service fee for adjudication, charged per
task; and the share fee for registration and review, charged on the settled amount. The
three correspond to the three places of Section 1.7, with different fee bases.
The price structure decides which collusion pays better. A per-use licence fee makes
the criterion party want to expand usage, so its incentive coincides with lowering the
strictness of adjudication, which easily breeds horizontal understanding; a share fee
charged on amount makes the review party want to keep large clients, so its incentive
coincides with vertical capture. Rule collusion does not occur on the fee base; it occurs
on the right to set the rate.
There is thus a testable correspondence between the price structure and the typology:
when the share of per-use fees in an ecology rises, the share of horizontal collusion should
rise with it; when the share of amount-based fees rises, vertical capture should rise. That
correspondence is not a theorem but an incentive isomorphism derived from the fee base,
and it is marked as an explanation.
Another consequence of the price structure is the quantification of the side payment.
The upper bound of the side payment equals the distributable surplus of one wrong
settlement, and the distributable surplus is a part of the share fee. Hence in an ecology
billed on amount the absolute side payment is higher, the inequality of Chapter 5 is
harder to satisfy, and the unit cost of defence is higher. This accords with the tiering
principle of Chapter 7.
3.7
Isomorphism with the ordering right
The core of the ordering right is to decide in what order a result is registered; the core
of the adjudication right is to decide with what conclusion a result is registered. Both
are registration rights and both act at the same place: the entrance of the result into the
ledger.
The consequence of the isomorphism is that defensive experience transfers. Three
devices proved effective in the practice of ordering rights, namely randomisation, commit-
and-reveal, and verifiable delay, have counterparts here: random assignment, ex ante
10


<!-- page 11 -->

commitment of criteria, and forced delay of review. The mechanisms of Chapter 6 are
rewritings of those three devices in the adjudication setting.
The isomorphism also carries a warning: the most effective extraction strategy in the
practice of ordering rights is often not an attack on the protocol but an attack on the
coordination layer outside it, such as relays and bundling services. The counterpart here
is the distribution layer of criteria and the admission layer of disputes. Hence the rule
collusion of Section 7.3 is not a supplementary remark but the most vital point in the
isomorphic structure.
The two differ in observability. An ordering result is written directly into a block
and can be rechecked transaction by transaction; an adjudication result is written into
a settlement record, and rechecking requires recomputing the criterion. Hence defence
costs more for the adjudication right than for the ordering right, which is why this paper
repeatedly stresses the cost of review.
3.8
The return horizons of the three collusions
The return of horizontal collusion is immediate: every skipped recheck saves cost at once.
The return of vertical capture is intermediate: what it preserves is a client relationship,
and the return is realised over the contract cycle. The return of rule collusion is long:
what it changes is the rule space of all future adjudications.
The difference of horizons decides the time scale of defence. Collusion with an im-
mediate return can be suppressed by frequent audit, because the frequency of audit is
comparable to the frequency of the return; collusion with an intermediate return needs
structural devices, because audit cannot catch keeping a client; collusion with a long
return needs institutional devices, because no mechanism inside the protocol has a period
covering a rule change.
The difference of horizons also explains the misallocation of defensive spending. An
early ecology invests mostly in audit because horizontal collusion dominates; a mature
ecology still invests only in audit because the returns of the vertical and the rule are
outside the visible range of audit, and observers cannot see that they are happening.
This section and the mixed form of Section 3.5 are complementary: the mixed form
says the three structures can coexist, the horizons say why their order of existence and
the order of defensive investment are often opposite. Together they form a diagnostic
table, which this paper does not write as a table for fear that it be used as a quantitative
tool.
3.9
The three levels of a criterion
A criterion is not a single file but has three levels. The first is the syntactic criterion:
format, range, type, directly checkable by a machine. The second is the semantic criterion:
whether the conclusion agrees with the task goal, which the reviewer must recompute.
The third is the value criterion: how to choose among several acceptable answers, which
a person must judge or a pre-agreed preference function must decide.
The purchasability of the three levels rises in order. A syntactic criterion is almost
unbribable, because the check is public; a semantic criterion can be bought, because
recomputation requires a human choice of measure; a value criterion is the easiest to buy,
because the choice has no unique standard.
The landing point of collusion therefore has a preference: horizontal collusion acts
11


<!-- page 12 -->

mostly on the semantic level, vertical capture mostly on the value level, and rule collusion
on the division of the three levels itself, since it decides which level is judged by whom.
That explains why rule collusion is the hardest to detect statistically: what it changes is
not the answer but which level gives the answer.
The defensive counterpart is a separation of levels: the syntactic level as mechanical
as possible, the semantic level with forced independent recomputation, the value level
with a public preference function and a dispute channel. One guard at each level is more
effective than doubling the intensity at any one, because migration is blocked by the
boundaries between levels.
Table 3.1: The three structures, the vertex each gives up, and where each lands among the
levels of a criterion
Structure
Glue
Vertex given up
Criterion
level
Detection route
horizontal
repeated play, no
single controller
indistinguishability
semantic
statistical clustering
vertical
capital tie or long
private contract
scalability
value
ownership and seat
audit
rule
seats and
procedural
arrangement
institutional
scalability
the division
itself
audit of rule changes
Figure 3.1: The typology as three vertices of one triangle, and the three structures as the faces
each of them gives up
scalability
any member joins
without renegotiation
loyalty
common knowledge
of no defection
indistinguishability
coalition traffic looks
like business traffic
horizontal collusion
gives this up
vertical capture
gives this up
rule collusion
gives this up
Reading: no coalition can stand inside the tri-
angle; it must sit on an edge, and the edge it
sits on names the vertex it has already paid for.
Reading of Figure 3.1.
The triangle is not a map of three kinds of villain but a
simplex of one constraint: a coalition occupies an edge, and which edge it occupies tells
12


<!-- page 13 -->

the defender which vertex is already lost.
A note on the drawing. The three labels on the edges name the structure that gives
up the vertex opposite to its edge, so that reading the picture means reading what has
been paid, not what has been gained.
4
The Impossibility Theorem
4.1
The theorem
Theorem 4.1 (Two of three). Let a coalition run inside an open adjudication ecology,
and let an outside observer see all traces. Then no collusive arrangement can satisfy
all three of the following at once: a new member can join without a renegotiation of
all members; every member can be certain that the others will not defect in this round;
and the communication of the coalition is indistinguishable, to the outside observer, from
ordinary business communication. At most two of the three can hold. [Proved]
Preserved meaning. It turns the claim that collusion cannot be fully concealed from
an empirical judgement into a structural theorem, so that defensive design has a ground
to stand on. Easily misread as: thinking that the theorem says collusion is impossible;
it says the three cannot hold together, and any one form of collusion can still exist.
Proof skeleton. Suppose all three hold. By common knowledge of loyalty, members must
exchange verifiable credentials of loyalty, since an unverifiable certainty has no content.
Consider the context dependence of such credentials. If a credential is bound to the
original interaction context, then when a new member joins the existing credentials lapse,
all members must renegotiate, and scalability is violated. Hence the first two jointly entail
that there exist credentials which are context free and directly verifiable by a new member,
and such credentials are necessarily forwardable within the syntax.
By external indistinguishability, the appearance of such a credential is indistinguish-
able from an ordinary business message. Construct the attack: an outside observer acts
as a new member, joins the coalition by scalability, asks for a credential, and presents it
to honest nodes. An honest node cannot tell, syntactically, whether the credential comes
from a real collusive round or from the attacker’s simulation, and its best response is
either to act on the measure the credential names or to refuse the interaction. Either
response makes the behaviour pattern of the honest node indistinguishable from that of
a collusive member, so the attribution of defection is structurally delayed.
Delayed attribution voids the incentive constraint: the expected punishment of any
member depends on attribution, and attribution cannot be achieved. Hence common
knowledge of loyalty cannot be maintained in equilibrium, contradicting the supposition.
□
Lemma 4.2 (Forwardability). The conjunction of scalability and common knowledge
of loyalty entails that credentials are forwardable; and a forwardable credential, once it
coexists with indistinguishability, constitutes an entrance that an outsider can simulate.
[Proved]
Preserved meaning. It points out that the pivot of the triangle is the credential, and
that defence can apply force there. Easily misread as: thinking that a credential is a
technical detail; the credential is the only object at which the three edges meet.
13


<!-- page 14 -->

The use of the lemma is to compress the proof into one sentence: the three edges can-
not close together, because closing requires a credential, and the properties the credential
must have conflict with one another.
Proposition 4.3 (Attribution delay). Under a syntax in which credentials can be for-
warded, any member can be imitated exactly by an outside observer; hence the question
of who defected is undecidable inside the protocol. [Proved]
Preserved meaning.
It moves the failure to catch the insider from a management
difficulty to a structural fact. Easily misread as: thinking that better logging yields
attribution; a log records behaviour, not intention, and an imitator leaves the same log.
4.2
The migration principle
Corollary 4.4 (Migration). Collusion does not occupy the closed interior of the triangle;
any mechanism that keeps pressing one vertex forces collusion to migrate to the other
two, and each migration leaves a detectable trace at the new point of residence. [Proved]
Preserved meaning. It changes the aim of defence from eliminating collusion to forcing
migration, which makes defence designable and assessable. Easily misread as: thinking
that migration equals disappearance; migration is a change of form, and only a change
of form makes detection possible.
The three traces differ.
Migration to the scalability vertex exposes itself to the
detection of statistical clustering; migration to the indistinguishability vertex exposes
itself to the detection of a shift in the behavioural baseline; migration to the loyalty
vertex exposes itself to the detection of membership change and measure drift.
Hence the whole design principle of defence converges to one line: not to make col-
lusion impossible but to make it produce detectable traces at every long-term point of
residence, with the cost of detection paid by the migration itself.
4.3
Three limits of the theorem
The strength of the theorem depends on three premises, and one missing weakens it.
First, the outside observer sees all traces; if the traces are not public, the indistinguish-
ability clause loses its meaning and the theorem degenerates into the statement that a
secret coalition can have all three. Second, honest nodes act on the syntax; if they hold
intelligence outside the syntax, imitation no longer works. Third, forwardability occurs
inside the syntax; if verification requires an offline binding of identity, the scalability
clause itself is weakened.
Each of the three limits corresponds to a practical direction of defence: public traces,
fewer privileges outside the syntax, and identity binding as a cost of entry. None of them
is a decision mechanism inside the protocol; all are institutional arrangements outside it,
which is of the same origin as the residual boundary of Chapter 7.
The limits also explain why the theorem is often read as a pessimistic conclusion.
The theorem does not say that collusion cannot be defended against; it says that defence
cannot consist in making collusion non-existent, and the feasible direction is to make the
three forms produce observable traces repeatedly at different positions.
14


<!-- page 15 -->

4.4
The residence time of migration
Migration is not instantaneous.
After being forced to change form, a coalition must
rebuild member trust, redistribute the side payment and recalibrate the measure, and
that stretch is called the residence time. The longer the residence, the more migration
looks like disappearance; the shorter, the denser the traces.
Three quantities affect the residence time: the size of the coalition, since the larger
the size the slower the rebuild; the level of the side payment, since the higher the payment
the stronger and faster the motive to rebuild; and the intensity of detection, since the
stronger the detection the easier it is to catch the trial and error of the rebuild. Of the
three, only the intensity of detection is adjustable by the defender.
Hence the actual effect of defence should be measured not by how much is caught
on the spot but by how long the window between two forms is observed to be. That
is a question of observational measure, and Chapter 8 gives an operational approximate
reading, explicitly marked as a synthetic bench result.
4.5
The interface with temporal leakage
The triangular constraint describes a horizontal structure of interests; temporal leakage
describes a vertical structure of time.
The two look unrelated and in fact share one
interface: attribution delay is both a product of the triangle and a form of temporal
leakage.
Concretely, Proposition 4.3 shows that who defected is undecidable inside the protocol;
the undecidability is not merely a shortage of information, it also means that the moment
of adjudication is postponed to some future point, by which the factual state has changed.
The postponed stretch is the time difference, and its measurement can borrow from the
measurement of the residual operator.
The use of the interface is to explain a common phenomenon: when collusion is
discovered, it is usually an old account.
What is discovered is not the conclusion of
that time but the difference between that conclusion and a recomputation today, and
the difference contains both the shift caused by collusion and the change of the facts
themselves. When the two are mixed, the difference alone cannot establish collusion,
which is exactly why this paper needs structural measures (Chapter 2) rather than result
measures.
The interface also draws the boundary of the paper: this paper does not measure the
time difference, it only states that attribution delay exists; the measurement belongs to
another paper.
4.6
Detection on each edge
The scalability edge: the device is joint monitoring of membership change and measure
drift. Expansion necessarily brings a small change of measure, because a new member
must be absorbed into the existing understanding, and the change of measure is observable
in the distribution of disputed samples.
The loyalty edge: the device is the frequency of defection events and the flow of
compensation. Loyalty needs a compensation mechanism to be maintained, and once
compensation appears it leaves a trace in the flow of funds; if compensation disappears
while loyalty persists, loyalty is maintained by the cost of exit rather than by compensa-
tion, and the pricing of exit in Section 7.4 should be examined.
15


<!-- page 16 -->

The indistinguishability edge: the device is a shift in the behavioural baseline. Even
when coalition traffic is syntactically identical to business traffic, its timing and volume
deviate from the baseline; the deviation need not be decoded, only statistically identified.
The common point of the three devices is that none requires entering the coalition.
This accords with the design of measures in Chapter 2: external measurability is the
premise of every assertion here. A device that depends on an internal denunciation is not
part of the defensive system of this paper but of ex post accountability.
4.7
Three counterexample checks of the two-of-three
Check one: if all three could be held together, there should exist a coalition that scales,
stays loyal and stays concealed. To construct it, a credential must be both context free
and unusable by outsiders; context freedom lets the credential leave the original round,
while non-reusability requires it to be bound to the identity of the receiver, and binding
an identity introduces offline recognition whose cost rises with expansion. Hence holding
all three requires a type of credential that does not exist.
Check two: if scalability and loyalty could be held without concealment, there should
exist an openly visible long-lived coalition. Open industry associations and consortia do
exist, but they do not make leniency their business; once leniency is the business, open
visibility is self-incrimination. Hence such coalitions exist but do not constitute collusion.
Check three: if scalability and concealment could be held without loyalty, there should
exist large-scale anonymous coordination.
Anonymous coordination has appeared in
blockchain practice, in the short-term coordination of miners and relays, but its survival
depends on continuous external incentives and members may exit at any time without
penalty, so the loyalty clause is absent by construction. Such coordination exists but is
not stable collusion.
The common conclusion of the three checks: each edge of the triangle can coexist with
one other, and only the closing of all three is impossible. This agrees with the statement
of Theorem 4.1 and with the empirical fact that collusion still happens, since the theorem
excludes closure, not existence.
5
The Equilibrium Characterisation of the Immunity
Condition
5.1
The model
The wage an adjudicator receives for an honest verdict is denoted the wage term. The side
payment of a single lenient verdict is positive and comes from bribery by the performer,
a revenue-sharing arrangement or score trading, converted into the expected extra gain
of one lenient verdict. The audit rate takes a value in an open interval. The penalty
intensity is the staked amount confiscated once leniency is detected.
The model keeps only four quantities, because the four exactly characterise the payoff
difference of the adjudicator in a single decision: if there is no detection there is no
penalty, if there is detection the penalty is applied with intensity, the side payment is a
fixed gain, and the wage term is the same under honesty and under leniency, so it cancels.
16


<!-- page 17 -->

5.2
The theorem
Theorem 5.1 (Immunity condition). Honest adjudication is a Nash equilibrium if and
only if the product of the audit rate and the penalty intensity is not below the side payment;
when that product is below the side payment, universal leniency is a Nash equilibrium.
The boundary of defensibility is characterised exactly by the product equalling the side
payment. [Proved]
Preserved meaning. It writes the lower bound of the defence budget as an inequality,
so that whether defence is sufficient can be judged rather than argued. Easily misread
as: thinking that the condition is sufficient for collusion to disappear; it guarantees only
that honesty is an equilibrium, not that no other equilibrium exists.
Sufficiency is given by the lemma and necessity by the proposition, and only the two
together give the if-and-only-if.
Lemma 5.2 (Sufficiency). If the product is not below the side payment, then the change
in expected payoff from a unilateral deviation from honesty to leniency is not positive, so
honesty is a best response. [Proved]
Preserved meaning. It gives one half of the pricing formula of defence. Easily mis-
read as: thinking that a zero deviation gain means nobody deviates; at zero expected
gain a risk-loving adjudicator may still deviate.
Proof skeleton. The gain of deviation is the side payment and the cost is the expected
penalty, namely the product; if the difference is not positive, deviation does not pay.
□
Proposition 5.3 (Necessity). If the product is below the side payment, universal leniency
is a Nash equilibrium: a unilateral deviation to honesty loses the side payment and,
through a systematic difference from the measure of the coalition, triggers the extra cost
of the dispute procedure with positive probability, so the net gain of deviation is negative.
[Proved]
Preserved meaning.
It shows that when defence is insufficient, collusion does not
merely happen, it constitutes an equilibrium. Easily misread as: thinking that collusion
requires organisation; it requires only that everyone be in the same equilibrium.
Proof skeleton. Under symmetric leniency, the verdict of an honest adjudicator differs
systematically from the verdicts of the rest, so the dispute procedure is triggered; the
trigger cost falls on the honest one, which makes honesty a dominated strategy. □
5.3
Two corollaries
Corollary 5.4 (Endogeneity of defence). The cost of defence is not a trimmable man-
agement expense but an endogenous cost of the settlement layer: its lower bound is given
by the upper bound of the side payment, and that upper bound is the whole distributable
surplus of one wrong settlement. [Proved]
Preserved meaning. It writes the cost of defence into the price structure of settlement,
so that saving on defence equals postponing the cost to the moment of collapse. Easily
misread as: thinking that the cheaper defence is the better; the price of defence is set
by the side payment, and bargaining only leaves the risk to the future.
17


<!-- page 18 -->

The upper bound of the side payment is given by the distributable surplus, so the
cost of defence is proportional to the settled amount. That proportionality is the direct
basis of the tiered configuration of Chapter 7.
The theorem also gives the boundary of an honest declaration: the product not below
the side payment guarantees that honesty exists as an equilibrium, not that collusive
equilibria disappear. When several equilibria coexist, selection depends on history, coor-
dination and the order of entry, and this paper claims nothing beyond the existence of
the mechanisms.
5.4
The interface with the moral hazard literature
The form of Theorem 5.1 is isomorphic to the standard conclusion of moral hazard models:
when observation is incomplete, the strength of the incentive is set jointly by the precision
of observation and the severity of punishment, and raising either alone has a ceiling. The
difference is that the observation here is not of the level of effort but of the correctness
of a verdict, and the latter can be recomputed by a third party in a dispute procedure,
so the precision of observation is not a black-box parameter but a quantity that protocol
design can change.
That difference makes the immunity condition engineerable: the audit rate is set by
task assignment and the penalty intensity by the staking rules, and both can be written
inside the protocol, whereas the precision of observation is usually exogenous in the
traditional model.
The other side of the interface is a restriction: the moral hazard model allows a
continuous level of effort, while this paper allows only two choices, honesty and leniency.
The price of the dichotomy is that partial leniency is not described; the gain is that the
inequality can be solved exactly. The case of partial leniency is folded into the discussion
of the symmetric equilibrium in Section 5.3 and is not modelled separately.
5.5
Practical calibration
The first step of calibration is to estimate the upper bound of the side payment, not the
audit rate. The upper bound equals the distributable surplus of one wrong settlement,
so it can be computed from the settled amount and the sharing ratio without observing
collusive behaviour. This is where the paper runs against the usual practice of observing
first and pricing afterwards.
The second step is to set the audit rate by amount tier. The small tier takes a low
frequency because the absolute side payment is low and the expected loss small; the large
tier takes a high frequency because the loss of a single failure is high. The boundary
between tiers should not be set by managerial preference but by the condition that the
expected loss under the same intensity be equal.
The third step is to set the upper bound of the penalty intensity. The bound is decided
not by the need for deterrence but by the willingness of honest nodes to participate: if
the intensity is too high, the expected cost of an honest node exceeds its wage term,
participation falls, the supply of adjudication shrinks, and the few who remain acquire a
monopoly position.
The order of the three steps cannot be reversed. Estimating the side payment first,
then setting the frequency by tier, then the upper bound of intensity, follows because the
output of each step is the input of the next; a reversed order yields a parameter set that
18


<!-- page 19 -->

looks strict but cannot be executed.
5.6
Three common mismatches
Mismatch one: the audit rate is allocated by task volume rather than by amount. The
consequence is that large settlements are weakly protected while small ones are over-
covered, which is the tiering principle of Chapter 7 executed backwards.
Mismatch two: the penalty intensity is set at the maximum bearable rather than at the
upper bound of the side payment. The consequence is that the willingness to participate
of honest nodes is pressed below the critical point, the supply of adjudication concentrates
in a few parties, and the share ceiling of Section 6.4 fails, because concentration is driven
not by economies of scale but by defence itself.
Mismatch three: the immunity condition is treated as a one-off acceptance test. The
condition is an inequality whose two sides both move over time: the side payment moves
with the settled amount and the sharing ratio, the audit rate with the structure of tasks.
Hence the condition must be reviewed periodically, and the review period should coincide
with the window of Chapter 2.
The common point of the three is that they hold under the assumption of fixed
parameters and fail under the reality of drifting parameters. Hence the correct use of
Theorem 5.1 is not to give a parameter set that can be used for long but to give a
calibration procedure that can be executed repeatedly, as in Section 5.5.
5.7
How to estimate the side payment
The side payment cannot be asked for directly; it can only be inferred from three traces.
First, revenue sharing: if the charges of an adjudicator correlate with the pass rate of its
verdicts, the sharing ratio can be inferred from the difference in fee rates. Second, client
concentration: if the income of an adjudicator depends heavily on a few performers,
a lower bound of the side payment can be estimated from the dependence.
Third,
compensation after revision: if abnormal funds return after a revision, the return flow is
one observation point for the side payment.
The reliability of the three traces falls in order: revenue sharing is contractual and the
most reliable; client concentration is structural and needs an assumption; compensation
after revision is behavioural and needs other explanations excluded. Hence the order of
estimation should be contract first, structure second, behaviour last.
The precision of the estimate need not be high, because the inequality cares only
whether the product is sufficient. An estimate to the order of magnitude suffices, and the
remaining error is absorbed by the margin in the audit rate and the penalty intensity.
This is often misunderstood as a requirement to measure the side payment exactly before
setting defence; in fact an estimate within a factor of two already makes the judgement
of the product usable.
What must be declared is the direction of the bias: all three traces tend to understate
the side payment, because the most direct bribe leaves no trace.
Hence the actual
configuration should apply a safety factor to the estimate, and the size of the factor
is constrained by the upper bound of intensity in Section 5.5; the two pull in opposite
directions and must be considered together.
19


<!-- page 20 -->

5.8
The inequality at three settlement scales
Small, at the level of a hundred per unit: the upper bound of the side payment is a few
per cent of the distributable surplus of one settlement, a single-digit absolute value. An
audit rate of zero point zero two and a penalty intensity of five satisfy the product, as in
the second row of Reading 8.8. Hence the cost of defence at the small tier is one point
zero per thousand settled, as in Reading 8.6.
Medium, at the level of ten thousand per unit: the upper bound of the side payment
rises by two orders of magnitude and the requirement on the product rises with it. Keeping
the audit rate at zero point zero two would require an intensity of fifty, which is close to
the bearing limit of honest nodes; hence the correct move is to raise both, to zero point
zero five and twenty.
Large, at the level of a million per unit: the upper bound rises by another two
orders, and the product inside the protocol alone can no longer be satisfied, so the two-
sided staking of Section 6.3 and the extra-protocol constraint of Section 7.3 must be
introduced. The cost of defence at this tier is twenty point zero per thousand settled,
already a significant share of the distributable surplus.
The common conclusion of the three tiers is that the inequality can be satisfied at
every tier, but in different ways: the small tier by frequency, the medium by frequency
and intensity together, the large by structure and institution. Handling all three tiers in
one way necessarily fails in two of them.
The thresholds of the tiers must be converted by the normalised side payment of each
tier: zero point one for the small, one for the medium and ten for the large, so the required
products are zero point one, one and ten. Zero point zero two times five is exactly the
threshold of the small tier, zero point zero five times twenty exactly that of the medium;
the large tier needs ten times as much, so the product inside the protocol no longer suffices
and two-sided staking and extra-protocol constraints must be borrowed. The product
table of Reading 8.8 is fixed at the medium tier, with the side payment normalised to
one, so all three rows have a product of one; conversion requires only multiplying by the
normalising factor of the tier, and the table itself need not be restated.
20


<!-- page 21 -->

Figure 5.1: The immunity condition as a hyperbola in the audit-intensity plane, with the three
settlement tiers sitting on it
audit rate τ
penalty s
sτ = b
honest is
an equilibrium
leniency is an equilibrium
small tier: 0.02 × 5
medium tier: 0.05 × 20
large tier: 0.1 × 10
Reading: the curve is the boundary, and the three dots sit on it be-
cause each tier is calibrated to its own normalised side payment.
Reading of Figure 5.1. The hyperbola is not a fitted curve but the level set of a
product; moving along it changes the mix of frequency and intensity without changing
the immunity, and moving off it changes the equilibrium itself.
A note on the drawing. The three dots lie exactly on the curve because each tier is
calibrated to the product of its own normalised side payment, which is why the large tier
needs an intensity of ten at a frequency of zero point one rather than a heavier penalty
at a lower frequency.
6
Four Defences inside the Protocol
The four mechanisms are not four parallel measures but four blades, each pressing one
vertex of the triangle. Understanding how they cooperate matters more than understand-
ing any one of them: used alone, any one allows collusion to migrate to the other two
vertices and persist; used together, collusion is forced to shuttle among the three, and
every shuttle leaves a trace at a new position.
6.1
Canary tasks
Proposition 6.1 (Canary dilution). Bait tasks with a known side payment and a known
correct answer are planted in the task stream at a given proportion. If the adjudicator
answers according to the correct answer, the bait produces no distributable surplus; if
it acts on the side payment, the release of the bait is immediately identifiable.
After
dilution at the given proportion, the expected gain of a single lenient verdict falls to the
21


<!-- page 22 -->

corresponding share, and the immunity condition tightens accordingly. [Proved]
Preserved meaning. It turns an unobservable act of leniency into an observable re-
sponse, attacking the indistinguishability vertex. Easily misread as: thinking that a
higher bait proportion is always better; the higher the proportion, the more the cost of
the bait itself grows in proportion.
The mechanism attacks indistinguishability: bait and ordinary tasks are syntactically
identical, the adjudicator cannot tell them apart in advance, and any systematic bias
exposes itself on the bait. The price is that the cost of bait tasks is borne by the protocol,
so the choice of proportion is an allocation of cost.
6.2
Commit-and-reveal random assignment
Proposition 6.2 (Exponential decay of the capture probability). Adjudication tasks
are assigned at random to a fixed-size panel.
If the coalition holds a given share of
adjudicators, the probability of filling every seat of a panel at once is that share raised
to the power of the number of seats, and it decays exponentially as the number of seats
grows. [Proved]
Preserved meaning. It turns whether a whole adjudication can be captured into a
computable probability, attacking the scalability vertex. Easily misread as: thinking
that random assignment alone gives immunity; when the share is above one half, even
three seats are captured with a significant probability.
The mechanism attacks scalability: a small coalition can fill one seat but not all seats;
to control a verdict stably the coalition must be far larger than the panel, and the larger
it is the more it exposes itself.
6.3
Two-sided staking and confiscation
Proposition 6.3 (Symmetry of the stake). Both the adjudicator and the performer must
bear a staked penalty for a disputed outcome; a one-sided stake punishes only one party,
while a two-sided stake weakens the gain of a collusive release on both sides at once.
[Proved]
Preserved meaning. It moves confiscation from punishing the adjudicator to punishing
both ends of a wrong settlement, attacking the loyalty vertex.
Easily misread as:
thinking that the heavier the confiscation the better; once the confiscation exceeds the
upper bound of the side payment, honest nodes leave the market and defence fails instead.
The mechanism attacks loyalty: the core of collusion is that nobody will defect, and
a two-sided stake makes the defector lose on both sides, so common knowledge of loyalty
becomes hard to establish; at the same time the staked amount supplies the penalty term
of the immunity condition, so that the inequality of Theorem 5.1 can be calibrated in
practice.
6.4
Structural antitrust
Proposition 6.4 (Capping economies of scale). When the fixed cost of adjudication
services is significant, market share concentrates naturally in the leaders; an antitrust
constraint sets a ceiling on the share of a single party, so that the share is insufficient to
capture a fixed-seat panel stably under random assignment. [Proved]
22


<!-- page 23 -->

Preserved meaning. It shows that antitrust here is not a value claim but the precon-
dition that makes mechanism 6.2 effective. Easily misread as: thinking that a share
ceiling is a moral requirement; without the ceiling, more seats under random assignment
are only a formality.
The mechanism attacks scale: it does not change the cost of a single adjudication,
only the distribution of shares; and only after the distribution changes do the probability
conclusions of Chapter 4 acquire practical force.
6.5
Cooperation among the four and their failure modes
The four mechanisms do not carry equal weight. The canary and random assignment
belong to the observational side, cheap to change and quick to act; two-sided staking and
antitrust belong to the structural side, costly to change but durable once in place. The
order of configuration should be observation before structure: first measure the actual
magnitude of the side payment with the canary and random assignment, then set the
staking intensity and the share ceiling accordingly.
Configuration in the reverse order goes wrong. Setting the share ceiling before mea-
suring the side payment tends to yield an over-strict ceiling that squeezes out economies of
scale; setting a heavy stake before measuring the side payment tends to yield an excessive
burden that squeezes honest nodes out. Both appear as over-defence, and an observer
easily reads them as effective defence.
There are four failure modes, each worth naming. First, the bait can be identified: if
the metadata of bait tasks has a fixed signature the mechanism fails at once, and this is
the commonest way a canary dies. Second, the seats can be predicted: if the assignment
algorithm can be reverse engineered, randomness is nominal, and a commit-and-reveal
order is needed to guarantee unpredictability.
Third, the stake can be compensated
externally: if the fined party can be compensated by the coalition, confiscation fails,
which requires the penalty to be bound to membership in the coalition. Fourth, the
ceiling can be evaded formally: if the share is counted per party and the ceiling per
licence, one party can take several licences and bypass it.
The four failure modes share one structure: the form of the mechanism is executed
and its intent is not.
This is of the same origin as the indistinguishability of Chap-
ter 4: the separation of formal compliance from substantive compliance is itself a kind of
indistinguishability.
6.6
The parameter table
Each of the four mechanisms has two or three adjustable parameters, and the parameters
are not independent. The bait proportion of the canary is coupled with the immunity
condition, as in Reading 8.3; the number of seats under random assignment is coupled
with the coalition share, as in Reading 8.1; the confiscated amount of the two-sided stake
is coupled with the audit rate, as in Reading 8.8; the share ceiling is coupled with the
number of seats, as in Reading 8.7.
The direction of coupling is one way: the proportion decides the condition, the share
decides the seats, and the seats decide the ceiling. Hence the order of configuration is
proportion first, then share, then seats, and the ceiling last, and not the reverse.
A
reversed configuration yields mutually inconsistent parameters and shows up as fixing
one and breaking another.
23


<!-- page 24 -->

The value of the parameter table lies not in specific numbers but in a graph of
dependencies.
Once the graph is clear, any change of a parameter can be traced to
the readings it affects, which makes the adjustment of defence an explainable operation
rather than trial and error.
Finally the incompleteness of the table must be declared. Beyond the four mechanisms
there are weighting mechanisms, which score the historical consistency of an adjudicator,
and delaying mechanisms, which release settlement later; this paper does not discuss
them, because their analysis needs a multi-period structure and that structure is exactly
the program gap of Chapter 9.
6.7
Deployment differences at three ecological scales
A small ecology, with fewer than a hundred adjudicators: the maintenance cost of a
horizontal understanding is very low, because everybody knows everybody. The canary
is then the first choice, and the number of seats under random assignment means little,
since the share itself is already high, as in the row of Reading 8.1 at a share of zero
point eight. Hence the centre of gravity of defence in a small ecology is observation, not
structure.
A medium ecology, between one hundred and a thousand adjudicators: shares can
be dispersed and random assignment begins to work. The point is then to match seats
with shares, choosing the number of seats from the decay table of Section 8.6 rather than
always taking three; the canary proportion can meanwhile fall to one per cent, because
occasional detection suffices, as in the row of Reading 8.3 at zero point nine nine.
A large ecology, above a thousand adjudicators: shares disperse naturally, horizontal
collusion is hard to maintain, and the centre of gravity shifts to vertical capture and rule
collusion. The first two mechanisms are then close to saturation, and the marginal return
comes mainly from the extra-protocol constraints of Section 7.3 and the structural review
of Section 7.5.
The difference among the three is not one of degree but of centre of gravity. The
same set of mechanisms carries different weights at different scales, so deploying all four
is not a prudent strategy but a misallocation. That judgement is the most direct piece
of engineering advice in the paper and the easiest to overlook.
6.8
Construction details of the canary
Construction one: the answer of the bait must be unique. If a bait task has two acceptable
answers, an adjudicator acting on the side payment may still be right by accident and
the bait fails. Hence the criterion of the bait must be stricter than ordinary tasks, not
looser.
Construction two: the metadata of the bait must be distributed like ordinary tasks.
Task size, deadline and source markers must all match, otherwise the adjudicator can
identify the bait from metadata, which is failure mode one of Section 6.5.
Construction three: the placement of bait must be unpredictable. If placement follows
a fixed period, the adjudicator can be lenient outside the period; hence the moment of
placement must be fixed by commit-and-reveal, with the reveal after the placement.
Construction four: the conclusion of the bait must enter settlement. If the bait is only
recorded and not released, the best response of the adjudicator may still be to act on the
side payment without loss; only when the conclusion of the bait affects its payoff does
24


<!-- page 25 -->

the bait constrain. This is the dividing line between a canary and an audit: an audit is
observation, a canary is observation with consequences.
6.9
Two necessary conditions outside the mechanisms
Condition one: the criterion must be visible to the performing party in advance. If the
criterion is disclosed only afterwards, the performer cannot prepare the result against it,
adjudication becomes ex post discretion, and both audit and staking lose their reference.
Hence the publication of the criterion is not transparency rhetoric but the precondition
of the canary and the stake.
Condition two: the dispute channel must be enterable during an open period.
If
disputes are open only briefly after settlement, the great majority of wrong settlements
never enter review and the three measures of Chapter 2 are distorted at once. Hence the
open period must match the settlement cycle, not the rhythm of the working week.
Neither condition is among the four mechanisms, but when either fails all four fail
together, and the failure appears as an ineffective mechanism rather than a missing
condition, which is why they deserve a separate section.
Table 6.1: The four mechanisms, the vertex each presses, and the side of the cost
Mechanism
Vertex pressed
Cost side
Adjustable
Principal failure
canary tasks
indistinguishability
protocol, per
bait
bait proportion
bait identified by
metadata
random
assignment
scalability
protocol, per
draw
number of seats
assignment reverse
engineered
two-sided
staking
loyalty
both ends
confiscated
amount
stake compensated
externally
structural
antitrust
scale
market
structure
share ceiling
ceiling evaded by
licences
7
Tiered Configuration and the Residual Boundary
7.1
The tiering principle
Theorem 7.1 (Tiering). The intensity of defence should be proportional to the dis-
tributable surplus of a single settlement, not to the number of tasks: small settlements
carry a low absolute side payment and can use a low-frequency audit with a light stake,
while large settlements carry a high one and need a high-frequency audit with a heavy
stake. Tiering is not a difference of leniency but three points on one inequality. [Proved]
Preserved meaning. It changes a one-size compliance cost into a cost structure tiered
by amount, so that defence need not be a net loss in small settings. Easily misread as:
thinking that the small tier may be exempt; it is a low-intensity check, not no check.
The basis of tiering is the inequality of Theorem 5.1 and not managerial preference.
The specific values of the three points are given by the readings of Chapter 8 and compared
in one common unit, the cost of defence per thousand settled.
25


<!-- page 26 -->

Table 7.1: The three tiers: normalised side payment, required product, and unit cost of defence
Tier
Typical amount
Normalised
payment
Unit cost
What carries the
rest
small
hundred level
zero point one
one point zero
frequency alone
suffices
medium
ten thousand level
one
six point zero
frequency and
intensity together
large
million level
ten
twenty point
zero
two-sided stake and
extra-protocol
constraint
7.2
Full-stack integration
Proposition 7.2 (Collapse of the triangle). When the making of criteria, the execution
of verdicts, the review and the settlement are all done by one party, the isolation between
layers disappears and the word collusion loses its referent: there is no collusion, only an
internal process. The triangle then collapses to a point, and the inequality of Chapter 5
no longer binds. [Proved]
Preserved meaning. It points out that full-stack integration is not a more efficient
architecture but the conversion of an external constraint into a self-constraint. Easily
misread as: thinking that integration raises efficiency; what it raises is consistency, and
what it sacrifices is checkability.
This is one of the residual boundaries: every mechanism of defence inside the protocol
depends on the premise that an interest boundary exists between roles; once ownership
merges the boundary away, the mechanisms lose their surface. Hence the constraint on
full-stack integration can only come from auditable disclosure of ownership and from
contestability, never from adjudication logic inside the protocol.
7.3
Capture at the governance layer
Proposition 7.3 (The extra-protocol character of capture). Rule collusion at the gov-
ernance layer acts on the rule space of the protocol itself: the allocation of seats in the
dispute channel, the holder of final adjudication, and the place where standards are made.
Mechanisms inside the protocol are defined by the protocol, so they cannot constrain the
process that defines the protocol. [Proved]
Preserved meaning. It admits the ceiling of defence and writes down where the ceiling
is. Easily misread as: thinking that a stronger mechanism can solve it; the stronger
the mechanism, the more it becomes the object captured.
This is the second residual boundary: governance capture can only be constrained
at the institutional level outside the protocol, for instance by external enforcement of
seat rotation, a notice period for rule changes, and an access right for independent audit.
They are not mechanisms inside the protocol, so this paper states only their necessity
and does not design their form.
7.4
The pricing of the exit
Corollary 7.4 (The price of exit). The sustainability of collusion depends on the cost
of exit for members: the higher the cost, the easier common knowledge of loyalty is
26


<!-- page 27 -->

maintained; hence lowering the cost of exit is an indirect pressure on the loyalty vertex.
[Proved]
Preserved meaning.
It turns exitability from a slogan of freedom into a priceable
defensive parameter. Easily misread as: thinking that the freer the exit the better;
with zero cost of exit, long-term cooperation cannot be established and the quality of
adjudication falls instead.
The conclusion is two-sided: the cost of exit can be neither high enough to make
the coalition solid nor low enough to dissolve cooperation; it should be calibrated in the
interval where the expected gain of collusion is below the expected gain of a single act of
cooperation.
7.5
The review list for the residual boundary
The residual boundary is not a disclaimer but an object that can be reviewed. At the end
of each observation window the following should be checked item by item: first, whether
the ownership structure of adjudication services has changed, in particular whether a
common controller has appeared between the criterion and the review; second, whether
the seats of the governance layer have concentrated on interested parties within the
window; third, whether the admission conditions of the dispute channel have been altered,
and whether the proportion of accepted disputes has fallen significantly before and after;
fourth, whether the cost of exit has risen so far that members cannot in fact leave.
The common point of the four is that none requires observing collusive behaviour, only
structure. This accords with the design of measures in Chapter 2: structural quantities
are measurable and behavioural ones are not.
The point of the review is to turn cannot be cured from an excuse into a to-do: the
residual boundary cannot be removed by mechanisms inside the protocol, but it can be
continuously recorded, and the record itself constrains capture, since one of the optimal
strategies of capture is to make the record not exist.
7.6
The boundary statement
The conclusions of this paper do not cover three situations: an ecology in which the
adjudication right has not yet been marketed, one already taken back by a single party,
and one in which the verdict cannot be recomputed by a third party. In the three, the
word collusion either has no referent, or cannot be detected, or cannot be corrected.
That statement corresponds to the conditional premise of the abstract: all conclusions
take large-scale unattended settlement among heterogeneously attributed nodes as their
premise. Outside the premise, the theorems and the inequality claim nothing.
7.7
Failure samples of the three-tier configuration
Sample one: the small tier is set at zero cost.
The result is that although the side
payment is low at that tier, it costs nothing to pursue, and collusion aggregates into a
large return in the form of many small settlements, bypassing the tiering. This explains
why Section 7.1 insists on a low-intensity check rather than no check.
Sample two: the medium tier uses a flat fee.
The result is scale arbitrage inside
the tier: a large settlement is split into several medium ones, the fee is charged per
transaction, and the intensity of defence falls with the number of transactions. Hence
27


<!-- page 28 -->

the fee at the medium tier must be tied to the amount of a single settlement, not to the
count.
Sample three: the large tier raises the stake without raising the audit rate.
The
result is that the stake becomes an insurance premium: the expected loss of leniency is
unchanged, because what cannot be detected cannot be punished. This directly violates
the product structure of Theorem 5.1: both terms of the product must be in place.
The common structure of the three samples is that the boundaries of the tiers are
arbitraged across. Hence tiering is not cutting the amount into segments but sealing
the arbitrage paths; cutting is appearance, sealing is substance. That judgement shares
its origin with the triangular constraint of Chapter 4: the arbitrage path is the path of
migration.
7.8
The interface with enforcement by jurisdiction
The force of mechanisms inside the protocol finally lands outside it: confiscation needs
an enforceable property right, a stake needs a registrable claim, and a share ceiling needs
an identifiable party. All three are questions of jurisdiction, not of protocol.
The meaning of the interface is that the inequality here suffers a loss of force across
jurisdictions. The same penalty intensity is equivalent to a full loss in an enforceable
jurisdiction and to zero in an unenforceable one. Hence in cross-jurisdictional settlement
the effective intensity must be converted by the probability of enforcement, and that
probability is not given by the protocol.
That conversion explains why the cost of defence in a cross-national adjudication
ecology is markedly higher than in a single jurisdiction: not because the mechanisms are
weaker but because the effective value of the same intensity is lower. The tiering principle
of Section 7.1 then needs one more tier, cut by enforcement probability rather than by
amount.
This paper does not estimate the enforcement probability of any jurisdiction; it only
points out that the conversion exists. The estimate belongs to another kind of work, and
its results move with judicial practice, so they should not enter a structural analysis.
7.9
The frequency of review
The frequency of review cannot equal the frequency of audit.
An audit is sampled
observation; a review is exhaustive recomputation of disputed samples; the former is
probabilistic and the latter deterministic. Hence the frequency of review is set by the
dispute rate and the frequency of audit by the side payment.
The distinction is often confused in practice: review is taken for a higher-intensity
audit, and the two are merged into one budget.
The consequence is that review is
insufficient when the dispute rate rises and audit is insufficient when the side payment
rises, so both fail at once.
The correct configuration is two tracks: audit sets its frequency by the product of
Chapter 5 and review sets its capacity by the revision rate of Chapter 2; the budgets of
the two tracks are listed separately and are not fungible. The two tracks cost more than
one, but they let the two failure modes be observed separately.
The other benefit of two tracks is that they leave an interface for the structural review
of Section 7.5: structural review needs no transaction-level data, only the registration of
ownership and seats; it shares the window with the other two tracks but not the budget.
28


<!-- page 29 -->

8
Readings
The numbers of this chapter fall into two kinds: one computed directly from the probabil-
ity structures defined here, which are closed-form arithmetic readings; the other produced
by a synthetic bench, which serve only to show that the measures are operable and do
not represent a real measurement. The two kinds are separated in label and in wording,
and are never mixed.
8.1
Assignment and detection
Reading 8.1. The probability that a coalition captures a whole panel under random
assignment. Take five shares and panel sizes of three and five seats. At three seats the
five values are zero point zero zero eight, zero point zero two seven, zero point one two
five, zero point two one six and zero point five one two; at five seats they are zero point
zero zero zero three two, zero point zero zero two four three, zero point zero three one
two five, zero point zero seven seven eight and zero point three two seven six eight. Once
the share passes one half, three seats fall at once, and this reading is the direct basis for
the claim that the number of seats must grow with the share. [Measured]
Preserved meaning. It lands the exponential decay of Proposition 6.2 on a comparable
table. Easily misread as: thinking that five seats are necessarily safe; at a share of
zero point six, five seats still carry a failure rate of seven point eight per cent.
Reading 8.2. The cumulative detection probability of audit. Take four audit rates and
horizons of ten and fifty rounds. At an audit rate of zero point zero two, ten rounds give
zero point one eight two nine two seven and fifty rounds zero point six three five eight
three zero; at zero point zero five, zero point four zero one two six three and zero point
nine two three zero five five; at zero point one, zero point six five one three two two and
zero point nine nine four eight four six; at zero point two, zero point eight nine two six
two six and zero point nine nine nine nine eight six. [Measured]
Preserved meaning. It turns the qualitative judgement that low-frequency audit needs
a long horizon into a table of rounds. Easily misread as: thinking that the audit rate
can be lowered indefinitely; zero point two needs fifty rounds to approach certainty, and
zero point zero two covers less than a fifth within ten rounds.
Reading 8.3. The tightening of the immunity condition by the canary proportion. Set
the penalty intensity and the side payment both at one, so the immunity condition is that
the product of audit rate and penalty is not below the side payment, by Theorem 5.1.
After bait is planted at a given proportion, a single act of leniency must hold for both bait
and ordinary tasks, so the coverage needed for immunity falls with the bait proportion:
at one per cent the required condition is zero point nine nine; at five per cent, zero point
nine five; at ten per cent, zero point nine zero; at twenty per cent, zero point eight zero.
The four values are one minus the bait proportion and can be recomputed point by point.
[Measured]
Preserved meaning. It prices the bait proportion clearly: it is not a free observational
device. Easily misread as: thinking that a higher proportion is safer; the higher the
proportion, the harder the immunity condition, or the higher the cost of bait.
29


<!-- page 30 -->

8.2
Concentration and clustering
Reading 8.4. The rank correlation between concentration and the revision rate. The
synthetic bench takes fifty adjudication service samples, with concentration between zero
point one and zero point nine, and the revision rate generated linearly from concentration
with added noise. A single draw gives zero point eight seven eight seven zero three; twenty
repeats give the interval zero point seven nine one eight to zero point nine three one zero,
with a mean of zero point eight six six zero. [Measured]
Preserved meaning. It shows that the measure of assertion one can be executed and
that the threshold of zero point four has ample margin on the synthetic sample. Easily
misread as: thinking that this is a real observation; it is a synthetic bench reading and
cannot replace the measurement inside the window of Chapter 2.
Reading 8.5.
The difference of revision rates between two clustering groups.
The
synthetic bench gives thirty categories to each group, with means set at two point one
and one point four per cent and a noise standard deviation of zero point four. A single
draw gives zero point five four three two percentage points; twenty repeats give the
interval zero point five three five three to one point zero zero eight eight, with a mean of
zero point six nine one seven percentage points. [Measured]
Preserved meaning. It honestly reports that the synthetic bench does not reach the
registered threshold, and shows that what is low is the planted difference itself rather than
statistical power. Easily misread as: thinking that assertion two has been refuted; the
bench does not represent reality, and assertion two remains proposed.
Reading 8.6.
The unit cost of the tiered configuration.
Per thousand settled, the
small tier uses a low-frequency audit and a light stake at a cost of one point zero; the
medium tier six point zero; the large tier twenty point zero. The three correspond to three
points on the audit rate and the staked amount, all from the inequality of Theorem 5.1.
[Measured]
Preserved meaning. It turns tiering from a principle into three numbers that can be
booked. Easily misread as: thinking that one point zero at the small tier is free; it is
low intensity, not zero.
Reading 8.7. The fall in the failure rate from expanding the panel. At a share of zero
point eight, three seats give zero point five one two and five seats zero point three two
seven six eight, a fall of thirty-six point zero per cent; at a share of zero point five, zero
point one two five falls to zero point zero three one two five, a fall of seventy-five point
zero per cent. The fall grows nonlinearly as the share falls. [Measured]
Preserved meaning. It shows that the number of seats should be configured by share
rather than always set at three. Easily misread as: thinking that adding seats always
solves the problem; as the share approaches one, the marginal effect of more seats tends
to zero.
Reading 8.8. The correspondence between penalty intensity and the required audit rate.
Normalise the side payment to one. With a penalty of five the audit rate must not be
below zero point two zero; with ten, not below zero point one zero; with twenty, not below
zero point zero five. The product is unchanged, so intensity can replace frequency, but the
substitution has a ceiling: too high an intensity squeezes honest nodes out. [Measured]
Preserved meaning. It gives an operational table for converting parameters. Easily
misread as: thinking that only the intensity need be adjusted; once the intensity exceeds
the upper bound of the side payment, the willingness of honest nodes to participate falls.
Reading 8.9.
The sensitivity of the correlation threshold.
Over twenty repeats, a
30


<!-- page 31 -->

threshold of zero point four passes twenty times, zero point six passes twenty times, and
zero point eight passes nineteen times, the minimum of zero point seven nine one eight
falling in one failure. [Measured]
Preserved meaning. It shows the range in which the registered threshold can be chosen,
so that the discriminating power of assertion one can be checked. Easily misread as:
thinking that a higher threshold is better; when it is too high, a service that is genuinely
effective will be judged as failing.
Table 8.1: The nine readings of this chapter
No.
Object
Form
Label
Principal value
8.1
capture of a panel
closed form
measured
five seats at share 0.8:
0.32768
8.2
cumulative detection
closed form
measured
0.02 over ten rounds:
0.182927
8.3
canary tightening
closed form
measured
one per cent bait: 0.99
8.4
concentration and revision
bench
measured
0.878703
8.5
clustering difference
bench
measured
0.5432 percentage points
8.6
unit cost of tiers
closed form
measured
1.0 / 6.0 / 20.0
8.7
decay from more seats
closed form
measured
36.0 and 75.0 per cent
8.8
intensity against frequency
closed form
measured
five requires 0.20
8.9
threshold sensitivity
bench
measured
19 of 20 at 0.8
8.3
The bench and its reproducibility
The synthetic bench has only two parameters that need disclosure: sample size and noise
level. Readings 8.4 and 8.9 take fifty service samples with a noise standard deviation
of zero point zero one two; Reading 8.5 takes two groups of thirty categories with a
noise standard deviation of zero point zero zero four. The random seeds are consecutive
integers starting from one hundred, and there are twenty repeats, so every interval can
be reproduced by rerunning.
The nature of the bench must be stated clearly: the revision rate is generated linearly
from concentration, so the correlation in the data is planted and not emergent. Hence
the value of Reading 8.4 cannot serve as evidence that concentration causes revision; it
can only serve as a demonstration that the measure can be executed at that magnitude.
That distinction is the boundary between the assertions of Chapter 2 and the readings
of Chapter 8.
The difference in Reading 8.5 is planted by the bench at zero point seven per cent,
so the mean of twenty repeats falls at zero point six nine one seven percentage points
and even the upper end of the interval reaches only one point zero zero eight eight. It
is an order of magnitude away from the registered threshold of five percentage points,
which shows that the bench did not plant a signal strong enough rather than that the
test lacked power: had the signal really been five points, discrimination with the same
noise and sample size would hardly have failed.
The three closed-form readings, 8.1, 8.2 and 8.7, need no bench, since they are direct
algebraic consequences: the capture probability is the share raised to the number of seats,
the cumulative detection probability is the complement power of the audit rate, and the
decay is the ratio of two powers. They can be rechecked with any calculator, and their
label is still measured rather than promoted to proved, since proved denotes a structural
assertion and measured a numerical reading.
31


<!-- page 32 -->

8.4
The treatment of uncertainty
None of the readings here carries an error bar, which is a defect and must be declared.
The uncertainty of a closed-form reading is zero, because it is an algebraic result whose
value is determined once the parameters are fixed; the uncertainty of a bench reading is
given by repeated sampling, and this paper substitutes an interval for an error bar.
The reason for the substitution is that the sampling of the bench is not from a
population but from fixed parameters, so the meaning of a standard error differs from
classical statistics. The interval expresses only the range of fluctuation when the random
seed changes, not a confidence interval for a parameter.
The consequence of that treatment is that the interval of Reading 8.4, zero point seven
nine one eight to zero point nine three one zero, cannot be read as a confidence interval for
the true correlation between concentration and revision; it measures the stability of the
bench. Wherever that interval is cited, the statement of Section 8.3 that the correlation
is planted must be cited with it.
Another gap in the treatment of uncertainty is that threshold sensitivity was examined
only for Reading 8.4, in Reading 8.9, and not for the two thresholds of Reading 8.5. That
is an unfinished test, and it is registered as such; a later addition does not overwrite this
entry.
8.5
The boundary between readings and assertions
The boundary is one line: a reading answers what the quantity is under given parameters,
an assertion answers whether the quantity crosses a threshold inside a real window. The
former is arithmetic or a bench, the latter an observation. Hence however high the values
of Readings 8.4 and 8.5, they cannot replace the test of the two assertions of Chapter 2.
The use of that boundary is to prevent a common error: taking the high correlation
of a synthetic bench as evidence that an assertion already holds. The correlation of the
bench is planted, as in Section 8.3, while the correlation of the assertion must be measured
inside the window; the two values may coincide and mean entirely different things.
The other side of the boundary protects the readings: a reading does not carry the
burden of proof of an assertion. The low value of Reading 8.5 does not mean that assertion
two has been refuted; it means that the design of the bench did not plant enough signal.
Confounding the two would turn an honest methodological record into a failed study.
The conclusion is a discipline of labels: whatever value comes from algebra or a bench
is labelled measured; whatever comes from a real window is labelled measured but must
carry the window and the measure; whatever is a structural assertion is labelled proved.
The boundary among the three does not move with the size of the numbers.
8.6
Comparison of the three measures
The three measures point to different failure modes and cannot substitute for each other.
Concentration points to the feasibility of horizontal collusion: when shares are high,
mutual non-review needs almost no coordination. Clustering points to the scale of single-
point leniency: the further the historical distribution of one adjudicator deviates from the
benchmark, the larger its batches of leniency. The revision rate points to the deviation
of results: it is the closest to how much was decided wrongly, but its denominator is
truncated by the dispute threshold.
The directions of bias differ.
Concentration understates vertical capture, because
32


<!-- page 33 -->

vertical capture can be achieved through the capital relations of a few parties and needs
no expansion of share. Clustering understates rule collusion, because rule collusion shifts
all adjudicators at once and individual distributions still look normal. The revision rate
understates every suppressed dispute, because a dispute that is not admitted never enters
the denominator.
Only the three together give cross-checking: high concentration with dispersed clus-
tering and a rising revision rate points to rule collusion; high concentration with clustered
distribution and a rising revision rate points to horizontal collusion; moderate concentra-
tion with dispersed clustering and a rising revision rate points to vertical capture. The
three combinations are not theorems but the diagnostic meaning of the measures, and
they are marked as an explanation.
The use of the combinations is to give the structural review of Section 7.5 an entrance:
the measures first indicate a direction of suspicion, and the structural review then confirms
ownership and seats.
The order cannot be reversed, since checking structure before
reading the numbers leaves one with no place to start because of the complexity of
structure.
9
Program and Unfinished Places
9.1
One program
Program 9.1 (Equilibrium refinement). The refinement of equilibria in multi-period
collusion has not been completed. Chapter 5 characterises a one-period Nash structure,
while collusion in a real ecology is an intertemporal phenomenon: the accumulation of
reputation, the enforceability of retaliation, and the choice of exit and re-entry all change
the equilibrium set. The paper proves only when honesty is an equilibrium, not where the
ecology lands when honesty and leniency are both equilibria. [Program]
Preserved meaning. It writes the gap as a problem that others can take up, instead of
hiding it in a footnote. Easily misread as: thinking that this paper gives a complete
theory of collusion; it gives a one-period structure and a lower bound for defence.
9.2
Seams between the program and what is proved
The seam lies at the stake. In a one-period structure the stake is a one-off confiscation;
in a multi-period structure it is an accumulating credit; whether the latter narrows or
widens the equilibrium set is not computed here. The problem reduces to a repeated
game with a reputation state, whose refinement needs an additional selection criterion.
The second seam lies at the governance layer. Proposition 7.3 says only that the
protocol cannot cure capture, and does not give the conditions under which an extra-
protocol constraint becomes effective; what frequency of seat rotation suffices to dissolve
rule collusion is not given a number here.
9.3
The self-limitation of the paper
All conclusions take an open network as their premise: an interest boundary exists
between roles, traces are publicly visible, and disputes can be recomputed by a third
party. If the premise fails, the theorem of Chapter 4 and the inequality of Chapter 5 fail
together, and the paper degenerates into a classification description.
33


<!-- page 34 -->

That limitation is not a disclaimer but a structural condition.
It also states the
scope of the paper: the stage at which the adjudication right has been marketed and the
marketing has not yet been taken back by a single party.
9.4
Division of labour with the rest of the series
The division with the paper on the boundary of the verdict lies in the object: that paper
treats the time difference and the residue between verdict and fact, this one the interest
structure among adjudicators. The two share the term adjudication right but not their
conclusions; the residual operator of that paper cannot replace the triangular constraint
here.
The division with the paper on the protocol-layer business form lies in the scale: that
paper describes the business form of verdicts, review and machine settlement, this one
the failure modes and the lower bound of defence inside that form. Hence the immunity
condition here is a constraint term of its pricing structure, not a substitute for it.
The division with the paper on the application-layer entrance lies in the layer: that
paper treats the competition for entrances in agent consumption and agent search, this
one the adjudication and settlement that follow the entrance. The seam between the
two is the question of whether an agent can be trusted: this paper gives the structural
condition, that paper the demand-side appearance.
The point of the division is to avoid repeated claims. This paper does not claim to
explain the form of the network, nor the evolution of money; it claims only that inside
a marketed adjudication ecology collusion is constrained by two of three and defence by
one inequality. The conclusions of the other papers are outside the scope of citation here.
9.5
A closing self-limitation
What this paper finally wants to leave is not a defensive checklist but one judgeable
sentence: inside the triangular constraint collusion cannot hold all three faces, and inside
the inequality defence cannot be raised indefinitely. The use of the two sentences is to
move the argument from can it be cured to which vertex is pressed and to which tier the
spending goes.
The price of that sentence is admitting that two places cannot be cured: full-stack in-
tegration and governance capture. Admitting is not abandoning; it returns the constraint
on those two places to outside the protocol, namely ownership disclosure, seat rotation,
rule publication and independent audit. This paper does not design them, it only points
out their positions.
If the reader is to take one thing away, it should be the inequality of Chapter 5 rather
than the four mechanisms of Chapter 6. Mechanisms fail as forms change; the inequality
does not, since as long as a side payment exists, detection exists and a penalty exists, the
product relation holds.
9.6
The list of open problems
Problem one: the refinement of multi-period equilibria, as in Section 9.1. What needs
answering is where the ecology lands when honesty and leniency are both equilibria; the
candidate tools are repeated games with a reputation state and criteria of equilibrium
selection.
34


<!-- page 35 -->

Problem two: the cumulative effect of the stake.
A one-period stake is a one-off
confiscation, a multi-period stake a stock of credit; the equilibrium effect of a credit stock
has not been computed. It shares the same tools as problem one.
Problem three: the effective threshold of seat rotation. Section 7.3 says only that an
extra-protocol constraint is necessary and gives no frequency. A testable form is the ratio
of the rotation period to the duration of rule collusion, but that ratio has no usable data
at present.
Problem four: evidence on cross-jurisdictional conversion.
The conversion of Sec-
tion 7.8 has only a structural argument and no estimate of enforcement probability; that
estimate must rely on judicial statistics, which this paper does not touch.
The common point of the four is that all need data or tools from outside the paper.
Listing them is not self-deprecation but a clear entrance for whoever takes over; a paper
that does not list its gaps usually hides them in its wording.
9.7
Three predictions that can be refuted directly
Prediction one: if the canary proportion in an ecology is raised from zero to five per cent
with all other parameters unchanged, then within six months the dispute rate of that
ecology should fall while the revision rate should rise. The reason is that once leniency is
observed, the composition of disputes shifts from technical disagreement to adjudication
bias. The prediction can be refuted: if the two rates move in the same direction, the
mechanism did not take effect or the side payment was not reached.
Prediction two: if the number of seats under random assignment is raised from three
to five with the share unchanged, then the variance of the dispute rate within the same
window should fall. The reason is that expanding the panel lowers the capture probability
of a single adjudication, as in Reading 8.7, and thereby lowers the dispersion of verdicts.
The condition of refutation is that the variance stays the same or rises.
Prediction three: if the top-two concentration of an ecology falls inside the window
while the revision rate rises, then the direction of assertion one is overturned. This is a
directly decisive prediction: it depends not on any mechanism being deployed but only
on the measures of Chapter 2. Hence it is the easiest of the three to test and the easiest
to overlook.
None of the three carries a confidence interval, because none is a statistical hypothesis
but a directional judgement entailed by structure. The use of a directional judgement is
to give the observer a clear condition of if not, then wrong; without that condition any
later observation can be explained as support.
9.8
Closing
The whole labour of this paper can be compressed into three sentences: collusion holds
at most two of the triangle; honesty is an equilibrium exactly when the product suffices;
the feasible direction of defence is to force migration. Beyond the three sentences lie the
arguments, measures, readings and boundary statements, whose function is to make the
three testable, refutable, and available for refusal.
35


<!-- page 36 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Akerlof, George A. 1970. “The Market for ‘Lemons’: Quality Uncertainty and the
Market Mechanism.” Quarterly Journal of Economics 84 (3): 488–500.
[2] Blum, Manuel. 1983. “Coin Flipping by Telephone: A Protocol for Solving
Impossible Problems.” ACM SIGACT News 15 (1): 23–27.
[3] Daian, Philip, Steven Goldfeder, Tyler Kell, Yunqi Li, Xueyuan Zhao, Iddo Bentov,
Lorenz Breidenbach, and Ari Juels. 2020. “Flash Boys 2.0: Frontrunning in
Decentralized Exchanges, Miner Extractable Value, and Consensus Instability.” In
2020 IEEE Symposium on Security and Privacy, 910–927. San Francisco: IEEE.
[4] Holmström, Bengt. 1979. “Moral Hazard and Observability.” Bell Journal of
Economics 10 (1): 74–91.
[5] Kreps, David M. 1990. “Corporate Culture and Economic Theory.” In Perspectives
on Positive Political Economy, edited by James E. Alt and Kenneth A. Shepsle,
90–143. Cambridge: Cambridge University Press.
[6] McAfee, R. Preston, and John McMillan. 1992. “Bidding Rings.” American
Economic Review 82 (3): 579–599.
[7] Nakamoto, Satoshi. 2008. “Bitcoin: A Peer-to-Peer Electronic Cash System.”
Working paper.
[8] Nash, John F. 1951. “Non-Cooperative Games.” Annals of Mathematics 54 (2):
286–295.
[9] Smith, Vernon L. 1980. “The Theory of Collusion.” In Market Mechanisms and
Price Behavior, edited by David A. Aaker, 71–86. New York: Praeger.
[10] Szabo, Nick. 1997. “Formalizing and Securing Relationships on Public Networks.”
First Monday 2 (9).
[11] Tirole, Jean. 1992. “Collusion and the Theory of Organizations.” In Advances in
Economic Theory, vol. 2, edited by Jean-Jacques Laffont, 151–206. Cambridge:
Cambridge University Press.
[12] Williamson, Oliver E. 1975. Markets and Hierarchies: Analysis and Antitrust
Implications. New York: Free Press.
[13] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the
Verdict—The Residual Structure of Machine Decidability and the Mechanism of
Temporal Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
36


<!-- page 37 -->

[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the
Verdict and the Reach of Truth—the Residual Operator, Temporal Leakage and
the Invariant Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the
Machine Proof—Three-Layer Inspection Decomposition, Two-Ledger Certification
and the Debt of Understanding.” Zenodo.
https://doi.org/10.5281/zenodo.24994039.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of
Evolution—Selection Circuits, Multi-Level Granularity, and the Clearing House of
a Silicon Ecology.” Zenodo. https://doi.org/10.5281/zenodo.24994618.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the
Network in the Post-AI Era—A Conceptual Framework Centred on Verifiable
Performance.” Zenodo. https://doi.org/10.5281/zenodo.24995394.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of
the Protocol Layer after Artificial Intelligence—Verdicts, Review, and Machine
Settlement.” Zenodo. https://doi.org/10.5281/zenodo.25009591.
Appendix A: Supplementary Material and Reachable
Coordinates
The machine-checking engine and the reading ledger of this paper are submitted with
the manuscript as supplementary material: recheck.py, shared by papers A to G,
written in the standard library alone and depending on nothing third-party, and
readings-D.csv, the ledger of this paper. The first twelve characters of the SHA256 of
recheck.py are 18a75f8b649d, and of readings-D.csv 6844f7731b5d.
Twelve hexadecimal characters carry forty-eight bits, so two distinct files collide on the
prefix with probability about 2−48, roughly one in two hundred and eighty one trillion.
The prefix therefore binds a citation to one object and not to a faithful copy, since a file
can be altered after the prefix has been quoted; what it defends is the identity of the
object cited, not its integrity over time, and a reader who needs the second must
compare the full digest rather than the first twelve characters.
To recheck: run recheck.py under Python 3; the script prints the target value and the
computed value for every check and ends with ALL PASS or HAS FAIL. The four
columns of readings-D.csv are index, item, reading and status, where status takes one
of computed, dual-label, synthetic and design, so that a reader can tell a
recomputable reading from a synthetic or design one.
One point must be stated: for entries marked synthetic or design, this paper claims
only that they were generated to design parameters, not that they come from a real
corpus; entries marked computed can be recomputed by recheck.py, and if the
recomputation disagrees with the ledger the script governs and a line is appended to the
falsification and correction record.
37


<!-- page 38 -->

The four columns of the ledger are the smallest set that makes a reading checkable
without reading the prose. The first column is the index, which is the only column
quoted in the body; the second names the object of the reading in one phrase; the third
carries the reading itself, either an exact decimal or a closed-form expression; the fourth
carries the status, which decides who bears the burden of rechecking.
Table 9.1: The four columns of the reading ledger and what each of them settles
Column
Content
Admissible values
What it settles
index
the label used in the
body
chapter number and running
number
which sentence in
the body the row
supports
item
one phrase naming the
object
free text, no formula
what is being
computed
reading
the value itself
decimal to ten places, or a closed
form
what the number is
status
the provenance of the
value
computed, dual-label, synthetic,
design
who must recheck it,
and by which route
The procedure of rechecking has three steps and no fourth. First, run python3
recheck.py; the script prints one line per entry, giving the target value, the computed
value and the verdict of agreement, and ends with ALL PASS or HAS FAIL. Second,
compare the printed values with column three of the ledger; a mismatch of the tenth
decimal place is tolerated, a mismatch of the sixth is not. Third, if the run ends with
HAS FAIL, the script governs: a line is appended to the falsification and correction
record of Appendix C, the reading is marked superseded, and the body sentence that
quoted the old value is corrected in the next revision rather than silently.
Three entries are outside the reach of the script, and the appendix must say so. Entries
marked synthetic come from the bench of Section 8.6, whose seeds and noise levels are
disclosed there but whose recomputation needs the same pseudo-random generator;
entries marked design are stipulations, such as the participation ceiling of Appendix D,
and have no computation behind them at all; entries marked dual-label were
computed along two independent routes, and the script reruns the second route only, so
the agreement of the two routes is asserted rather than proven by the run.
The phrase in the title, reachable coordinates, names the three fields by which a reader
arrives at a reading from outside: the section number, which fixes the place in the
argument; the ledger index, which is quoted in the body and is the only stable handle;
and the status, which fixes who must recheck the value and how. The three are jointly
sufficient in the following sense: given a section and an index, a reader can find the row;
given the row and the status, a reader knows whether to recompute, to reproduce the
bench, or to accept a stipulation as stipulated. Drop the section and the index floats
free of the argument; drop the index and the value cannot be found in the file; drop the
status and a stipulation can be quoted as a measurement.
The three coordinates also fix what a citation of this paper must carry. A citation of a
reading must carry all three, because a reading quoted without its status is a number
without a provenance, and a number without a provenance is exactly what Chapter 8
refuses to certify. This is the reason the body quotes the index in parentheses after
every reading rather than the formula alone.
What the supplementary material does not contain is equally part of the claim: no
38


<!-- page 39 -->

service data, no dispute records and no ownership register. The three objects are named
in Chapter 2 as what a real ecology must supply, and their absence here is the
boundary between the readings of Chapter 8 and the assertions of Chapter 2.
Appendix B: The Ledger of Thirty Statements and
the Six Consistency Checks
This appendix compresses the numbered statements of the paper into one table and
gives six consistency checks. The labels in the table are aligned item by item with the
markers in the body, and a duplicate count is treated as a defect.
Table 9.2: The ledger of thirty numbered statements, arranged by chapter
No.
Statement
Where
Label
1
four roles and the threshold of the structural word
1.1
asserted
2
why a moral declaration fails
1.2
asserted
3
the four steps and their order
1.3
asserted
4
four exclusions, including no dynamic refinement
1.4
asserted
5
adjudication right, side payment, immunity condition
1.5
definition
6
five anchors and the difference from each
1.6
asserted
7
the three separations and the degree of separation
1.7
asserted
8
three counterexamples fixing the conditions
1.8
asserted
9
assertion and reading labelled separately
1.9
discipline
10
concentration as a measure
2.1
measured
11
clustering of pass rates as a measure
2.1
measured
12
revision rate as a measure
2.1
measured
13
assertion one, positive rank correlation
2.2
proposed
14
assertion two, five-point difference
2.2
proposed
15
thresholds conventional, window fixed
2.2, 2.6
recorded
16
horizontal collusion defined
3.1
proved
17
vertical capture defined
3.2
proved
18
rule collusion defined
3.3
proved
19
three vertices and what each gives up
3.4
proved
20
two of three, the impossibility theorem
4.1
proved
21
forwardability of credentials
4.1
proved
22
attribution delay
4.1
proved
23
migration and its three traces
4.2
proved
24
immunity condition, if and only if
5.2
proved
25
sufficiency of the product
5.2
proved
26
necessity, leniency as an equilibrium
5.2
proved
27
endogeneity of the cost of defence
5.3
proved
28
canary dilution and random assignment
6.1, 6.2
proved
29
two-sided staking, structural antitrust
6.3, 6.4
proved
30
tiering proportional to surplus
7.1
proved
39


<!-- page 40 -->

Table 9.3: The six consistency checks
Check
What it joins
Result
Residual risk
three structures,
three vertices
3.1–3.3 with 3.4
consistent
a mixed form may occupy two edges
sufficiency and
necessity apart
5.2 with 5.2
consistent
the if-and-only-if may degrade to if
measures against
structures
2.1 with 3.1–3.3
consistent
each proxy has a blind spot
mechanisms
against vertices
6.1–6.4 with 3.4
consistent
a mechanism may press two vertices
readings against
assertions
8.1–8.9 with 2.2
direction only
bench correlations are planted
tiers against the
inequality
7.1 with 5.2
consistent
cross-jurisdiction halves the intensity
Appendix C: The Falsification and Correction Record
Record one: treating collusion as a moral problem. Correction: collusion is a structural
concept that holds only where an interest boundary exists between roles; coordination
inside one party should be called quality management, see Chapter 1 and
Proposition 7.2.
Record two: treating the three collusions as parallel phenomena to be fought separately.
Correction: the three are vertex projections of one triangle, and fighting them separately
drives collusion to the undefended vertex, see Proposition 3.4 and Corollary 4.4.
Record three: treating defence as completable engineering. Correction: a completeness
claim is excluded directly by Theorem 4.1, and the aim of defence is to force migration
rather than to eliminate, see Corollary 4.4.
Record four: treating the immunity condition as the disappearance of collusion.
Correction: the condition guarantees that honesty exists as an equilibrium, and when
several equilibria coexist the selection is not decided by the condition, see the boundary
paragraph after Theorem 5.1.
Record five: treating concentration as a sufficient proxy for collusion. Correction:
concentration raises only the probability of horizontal collusion and covers neither
vertical capture nor rule collusion, which is why two independent assertions are
registered in Chapter 2.
Record six: treating the group difference of the synthetic bench as a test of assertion
two. Correction: the difference in Reading 8.5 is planted by the bench and does not
reach the registered threshold, so assertion two remains proposed and unverified, see the
preserved meaning of Reading 8.5.
Records are appended, never rewritten. A record that has been superseded keeps its
original wording and receives a repair mark naming the record that supersedes it, so
that the sequence of corrections remains readable in one pass. Six records stand in this
paper; the seventh, if any, must be added by a reader who finds a reading that fails the
recheck of Appendix A, and the procedure for that addition is the third step stated
40


<!-- page 41 -->

there.
Appendix D: The Arithmetic of the Immunity
Threshold
D.1 The inequality and its three symbols. Theorem 5.1 states the condition in the
form τs ≥b, where τ is the audit rate, that is the share of settlements sampled, s is the
penalty intensity measured in units of the normalised side payment, and b is the side
payment of one lenient verdict, normalised so that the medium tier carries one. The
three symbols are not independent: τ is a protocol parameter, s is bounded above by
the willingness of honest nodes to participate, and b moves with the settled amount. All
the arithmetic below fixes b at the three values of Table 7.1, namely 0.1, 1 and 10.
D.2 The three products. At the small tier the configuration of Section 5.8 is
τ = 0.02 and s = 5, so the product is 0.02 × 5 = 0.10, exactly equal to b = 0.1. At the
medium tier τ = 0.05 and s = 20, so the product is 0.05 × 20 = 1.0, exactly equal to
b = 1. At the large tier τ = 0.1 and s = 10, so the product is 0.1 × 10 = 1.0 against
b = 10. The first two rows close with zero slack; the third closes at one tenth of what is
required. The ratio 10/1.0 = 10 is the deficit factor of the large tier, and it is the single
number that decides why the two-sided staking of Section 6.3 must be introduced there
and not elsewhere.
D.3 Intensity as the subject of the inequality. Solving the inequality for the
intensity gives s ≥b/τ. At τ = 0.02 the three tiers require 0.1/0.02 = 5, 1/0.02 = 50
and 10/0.02 = 500. At τ = 0.05 they require 2, 20 and 200. At τ = 0.1 they require 1,
10 and 100. The table of Reading 8.8 is the middle column of this array read
backwards, and the dependence is exact rather than approximate: halving the audit
rate doubles the intensity required, and multiplying the payment by ten multiplies the
requirement by ten with the rate fixed.
D.4 The ceiling and the slack at each tier. The third step of Section 5.5 sets an
upper bound on s from the willingness of honest nodes to participate. Take that bound
to be smax = 25; the value is a stipulation of this appendix and not a measurement, and
a real ecology replaces it with its own participation data. Under it the slack of the small
tier is 25/5 = 5, that of the medium tier at τ = 0.05 is 25/20 = 1.25, and that of the
large tier would be 25/100 = 0.25, a shortfall by a factor of four.
The medium tier is the interesting one, because it closes only at the higher audit rate:
at τ = 0.02 it would require s = 50, which is twice the ceiling, and at τ = 0.05 it
requires 20, which is four fifths of it. Hence the sentence of Section 5.8 that the correct
move at the medium tier is to raise both parameters rather than one is an arithmetic
fact: raising the rate by a factor of 2.5 lowers the required intensity by the same factor,
from 50 to 20, and brings the configuration inside the ceiling with a margin of 0.8 of the
ceiling.
D.5 What absorbs the deficit of the large tier. Two-sided staking removes a share
θ of the side payment from the reach of a lenient verdict, so the effective payment is
b′ = b(1 −θ). To bring the large tier from b = 10 to b′ = 1, which is what the protocol
product covers, requires 1 −θ = 1/10, that is θ = 0.9 exactly. With θ = 0.9 the
configuration τ = 0.1 and s = 10 gives 0.1 × 10 = 1.0 = b′, and the row of Table 7.1
41


<!-- page 42 -->

closes. With θ = 0.8 the effective payment is 2 and the same configuration falls short by
a factor of two; with θ = 0.95 it overshoots by a factor of two, which is not free, since
the stake is paid by honest nodes as well and enters the cost column of the same table.
D.6 The cost of defence in one unit. The three unit costs of Table 7.1 are 1.0, 6.0
and 20.0 per thousand settled. Divided by the three normalised payments, the cost per
unit of payment protected is 1.0/0.1 = 10, 6.0/1 = 6 and 20.0/10 = 2. The ratio
between the first and the last is 5, and the direction of the ratio is the arithmetic
content of Theorem 7.1: protection becomes cheaper per unit of surplus as the surplus
grows, so that tiering is not a concession to small participants but a consequence of the
shape of the inequality. In percentage of the settled volume the three costs are 0.1, 0.6
and 2.0 per cent.
D.7 Cumulative detection over rounds. If the audit draws are independent, the
probability that a collusive settlement is caught at least once in n rounds is
1 −(1 −τ)n. At τ = 0.02 and n = 10 this is 1 −0.9810 = 0.1829271931, the value of
Reading 8.2; at τ = 0.05 the same ten rounds give 1 −0.9510 = 0.4012630608. The
number of rounds needed to halve the residual is ln 0.5/ ln 0.98 = 34.3096 at the lower
rate and ln 0.5/ ln 0.95 = 13.5134 at the higher, and the rounding matters:
0.9834 = 0.5032 is still above one half, so the residual first falls below one half in the
thirty-fifth round, not the thirty-fourth.
D.8 What this appendix does not do. The numbers here are tier calibrations and
one stipulation. They close the arithmetic of the inequality and they prove nothing
about any real ecology: the ceiling of Section D.4 is assumed, the removal share of
Section D.5 is a design parameter, and the unit costs come from Reading 8.6, which is
itself a closed-form calculation on stipulated parameters. The distance between this
arithmetic and an empirical claim is exactly the distance stated in Section 8.4, and a
reader who quotes a number from this appendix without that distance has misread it.
Appendix E: The Geometry of the Coalition Triangle
E.1 The three vertices as coordinates. Place the vertex of scalability at S = (0, 1),
that of loyalty at K = (−
√
3/2, −1/2) and that of indistinguishability at
I = (
√
3/2, −1/2). The triangle is equilateral, its side is
√
3 = 1.7320508076, its
circumradius is 1, its inradius is 0.5, and its area is 3
√
3/4 = 1.2990381057. The
perimeter is 3
√
3 = 5.1961524227, so the ratio of perimeter to area is exactly 4; that
ratio is a curiosity of the chosen scale and carries no claim, since any similarity
transform leaves it unchanged only because the side was fixed at
√
3 for convenience.
E.2 The naming of the edges. Each edge is named by the vertex opposite to it: the
edge KI is the edge of scalability, the edge SI the edge of loyalty, the edge SK the edge
of indistinguishability. A coalition on an edge holds two of the three properties and
gives up the third, and the label of the edge is the name of what has been paid. That is
why reading Figure 3.1 means reading what was paid rather than what was gained, and
why the three labels in the drawing sit on the edges rather than on the vertices.
E.3 How many configurations exist. The subsets of a three-element set number
eight, of which one is empty and three are single vertices. The empty set is not a
coalition, so seven configurations remain: three single vertices and three edges, and the
42


<!-- page 43 -->

singleton configurations plus the edges give the six forms that Theorem 4.1 leaves
admissible. The three vertices are excluded by the theorem itself, which is the content
of the word impossibility: the full set is the one subset that cannot be occupied.
E.4 The migration map and its period. Let a mechanism press a vertex v, meaning
that it raises the cost of holding v above the cost of holding either of the other two. The
best response of a coalition is to move to the edge opposite v, since that edge is the only
one of the two remaining edges that does not require v at all. Composing the map with
itself three times returns the coalition to the edge it started from, because the three
opposite edges are permuted cyclically. The map therefore has period three and no
fixed point, and this is the geometric statement of Corollary 4.4: defence cannot
terminate, it can only rotate.
E.5 What the picture measures and what it does not. Two counts on the picture
are worth stating and no more. The number of properties held falls from three to two
on an edge and from two to one on a single vertex, so occupancy of the triangle is a
descent from 3 to 2 to 1 with the full set excluded at the first step. The fraction of the
structure retained on an edge is two thirds, and the fraction lost is one third; the
picture’s area, perimeter, inradius and circumradius play no part in any proof and are
recorded only because a reader who measures them should find the values stated here
rather than infer different ones.
E.6 The boundary of the illustration. The triangle is a simplex of one constraint,
not a phase space. It has no trajectories, no basins and no metric, and a coalition is not
a point that moves inside it but a label attached to a subset. Hence no argument in this
paper may be carried by an area, a distance or an angle; every argument is carried by
which subset is occupied and which vertex the mechanism pressed. The drawing is
admissible because it makes the subset structure visible in one glance, and it is
inadmissible the moment a reader treats its proportions as quantities.
43

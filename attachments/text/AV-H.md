

<!-- page 1 -->

AI Verdicts H; The Business Form of the Protocol
Layer after Artificial Intelligence - Verdicts, Review,
and Machine Settlement
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
When agents move from tools inside a platform to collaboration across or-
ganisations, the commercial object shifts layer: the application layer sells time
saved and better decisions to people, while the protocol layer sells performance
adjudication, third-party review, conditional settlement and portable credit to a
network of machine collaborators. This paper gives a conditional framework for
the business form of the protocol layer, whose central object is the satisfaction
predicate: given a task and a candidate result, it decides in a machine-recheckable
way whether performance holds.
Where the predicate has formality, determinacy of evaluation, economy of eval-
uation and auditability of the verdict, five candidate businesses form around it:
verdict factories, verification as a service, settlement escrow, capability addressing
with reputation services, and verifiable reward training. The paper argues that the
five stand in an order of dependence rather than side by side: the verdict defines
the object of settlement, review makes the verdict credible, settlement deposits the
record of performance, and the record in turn supports reputation and addressing.
The paper further gives four observational indices, coverage, reliability, dispute
rate and the share of human review, to distinguish genuine growth of the protocol
layer from the expansion of the platform mode; it gives a seven-stage construction
order and five criteria of degeneration, and closes with six boundary statements
and six open problems. All conclusions are conditional, constitute no claim that a
market must appear, and constitute no investment or legal advice.
Keywords: agent network; satisfaction predicate; verifiable performance; verification as a
service; machine settlement; capability addressing; protocol-layer business
1


<!-- page 2 -->

1
Introduction
1.1
The first stage of business: selling results to people
The first stage of agent business occurs mainly at the application layer. Firms wrap
models as assistants, search, customer service, marketing, design, office automation or
game-content generators, and charge people or institutions a subscription, a usage fee or
a commission on transactions. The customer is still a person, and what is bought is still
the use value of a result.
Even where a complicated orchestration of several models runs behind the interface,
as long as task assignment, acceptance, pricing and payment are all closed inside one
operator, the structure is still a platform. The basis of a layer judgement is not technical
complexity but the position of the value object.
1.2
The second stage of business: selling conditions of collabo-
ration to a machine network
The protocol layer has a different object. It does not complete a purchase, a design or
a consultation for a person; it supplies, among agents owned by different parties, the
conditions of collaboration that all of them can use: how a task is written as a machine-
acceptable object, how a result is independently rechecked, how the recheck triggers
payment, and how past performance becomes portable credit.
If those conditions exist, the billing unit is no longer only tokens, calls or subscription
seats but extends to one machine-confirmed performance. This is the starting point of
the whole discussion: the commercial unit moves from delivered content to confirmed
responsibility.
1.3
Communication, payment and adjudication are not the
same thing
The turn deserves separate treatment because three kinds of protocol are often confused.
A protocol that connects agents to tools and data solves whether they can connect;
a protocol for discovery and task lifecycle among agents solves whether work can be
dispatched; an internet-native payment protocol solves whether value can be transferred.
All three are necessary, and none can answer a question that comes earlier: what counts
as this task being done.
This paper calls that question the entrance question of protocol-layer business. If
performance adjudication still depends on later human inspection, machine payment can
transfer fees but cannot confirm a debt; if a capability directory registers only what nodes
claim they can do, without a recheckable record of performance, addressing can generate
traffic but not credit.
Hence the main proposition: the first cornerstone of protocol-layer business is neither
smoother communication nor cheaper payment but a verifiable performance verdict. The
proposition is not a value judgement but a judgement of dependence: it states an order,
not a ranking.
2


<!-- page 3 -->

1.4
Five steps and two self-limitations
The five steps are: to separate the commercial objects of the application and protocol
layers (Chapter 3); to analyse verdict factories and the four properties of the predicate
(Chapter 4); to analyse the independence and cost constraint of verification as a service
(Chapter 5); to analyse the state machine of conditional settlement and the confusion of
layers (Chapter 6); and to analyse the feedback of reputation, addressing and verifiable
rewards (Chapter 7).
The first self-limitation is conceptual: this paper does not predict that an open
network must appear, and every structural judgement is conditional on large-scale cross-
organisational task collaboration among heterogeneously attributed nodes. The second is
quantitative: the readings fall into two kinds, closed-form arithmetic and synthetic bench
demonstrations, and neither replaces a real observation.
1.5
Terms
Predicate means a functional criterion mapping a task and a result to pass or fail, written
as the machine decision once a task and a candidate result are given. Verdict package
means the smallest commercial unit delivered by a verdict factory. Conditional settlement
means settlement that binds the transfer of value to a verdict or to the outcome of a
dispute.
Layer position means the place of a business in the chain of dependence, not its place
in an organisational chart. Degeneration means the factual state in which a business
keeps the appearance of the protocol layer while structurally falling back to the platform.
The three words are the basis of the criteria of the paper, and their meaning does not
change between Chapter 3 and Chapter 9.
1.6
The place of four existing kinds of protocol
The first kind is the connection protocol: it lets agents discover and call tools and data
sources. It solves whether an agent can reach an external object, and it is the layer of
capability extension. It does not decide whether a task is complete, because it does not
know the acceptance condition of the task.
The second kind is the collaboration protocol: it lets agents discover each other,
dispatch tasks and report status. It solves whether work can be dispatched and collected,
and it is the scheduling layer. It writes a task into a message, but the message usually
carries no executable acceptance condition.
The third kind is the payment protocol: it lets an internet request itself carry a
transfer of value. It solves whether one can pay at the request layer, and it is the syntax
layer of clearing. It makes the carrying of value as natural as the carrying of content, but
the carrying presupposes that someone has already found a debt to exist.
The fourth kind is the draft trust registry: it registers identity, reputation and ver-
ification as composable registries. It solves whether one identity and one record can be
cited across platforms, and it is the credit layer. It supplies a container for records, while
whether the records in the container are credible still depends on adjudication and review.
The common point of the four is that all lie upstream: connect, dispatch, carry,
register. Adjudication lies among them and is covered by none. That gap is not an
oversight, since adjudication must be bound to a specific task while protocols face general
settings.
Adjudication is therefore naturally a commercial object and not a protocol
3


<!-- page 4 -->

clause.
1.7
Why the layer judgement matters more than the technical
one
A technical judgement answers whether something can be built; a layer judgement an-
swers which layer what is built belongs to. The former concerns feasibility, the latter
reusability and portability. A technically more advanced system may sit lower in the
layer order: if all its nodes belong to one party, it is only a stronger platform.
The layer judgement matters because the logic of valuation changes with the layer.
A platform is priced by users, retention, conversion and take rate; protocol-layer infras-
tructure is priced by cross-organisational reuse, verdict coverage, credibility of review,
settlement records and network externalities. Dressing a platform as a protocol layer
distorts the technical structure and the commercial narrative at once.
More important still is responsibility. In the platform mode responsibility is borne by
the platform and the user need not ask about the process; in the protocol layer respon-
sibility must be written as a recheckable verdict, because the two sides of a transaction
do not share one internal ledger. Hence the layer is not a label: it decides in what form
responsibility must exist.
1.8
The interface between adjudication and time
A predicate is evaluated at one instant. If the factual state of the result keeps changing
after that instant, the validity of the verdict has a term, and outside the term there is a
time difference between verdict and fact. That difference is the subject of the paper on
the boundary of the verdict; this paper borrows only its position.
The use of the interface is to state the temporal structure of conditional settlement:
escrow must know the validity term of a verdict, otherwise it will pay on an old verdict
while the fact has changed. The term should therefore be written into the verdict package
as one of the conditions that trigger a dispute.
The interface also explains why review must record an environment statement. When
the environment changes, one predicate may give different conclusions; a review that does
not record the environment cannot be traced, and one cannot tell whether the verdict
was wrong or the fact changed. That requirement appears once in the verdict package of
Chapter 4 and once in the service definition of Chapter 5, with the same meaning.
1.9
Three common misunderstandings
Misunderstanding one: the protocol layer means decentralisation. The protocol layer
requires only heterogeneous attribution of nodes and settlement that can be triggered by
a verdict, not the absence of a centre. A central directory, central escrow and a platform
entrance may all exist; what is dangerous is that the three are merged by one party in a
way that cannot be bypassed, as in Proposition 7.3.
Misunderstanding two: a verdict is the product of a prompt. A prompt is one raw
material for generating a verdict; the core of a verdict is an executable acceptance
object and an auditable record.
Equating a verdict with a prompt makes reliability
unmeasurable.
4


<!-- page 5 -->

Misunderstanding three: machine settlement means automatic payment. Automatic
payment is only the executing link; a settlement holds only after a verdict, a trigger
condition and a dispute exit all exist. With any one missing, automatic payment is only
a faster wrong payment.
The three misunderstandings share one narrative inertia: taking technical novelty for
structural change. The criteria of this paper all land on structure precisely to block that
inertia.
1.10
Three price anchors of the adjudication layer
Anchor one: the price of one adjudication, set by the number of criterion items, the
maintenance of the environment and the audit proportion. It is the common cost base of
the verdict factory and the reviewer.
Anchor two: the price of one wrongful acceptance, set by the settled amount and the
probability of recovery. It decides whether the escrow party is willing to guarantee, and
it sets the starting point of insurance pricing.
Anchor three: the price of one dispute, set by the cost of adjudication and the time
limit. It decides whether the dispute rate is a meaningful measure: when disputes are too
expensive the rate is pushed down artificially, and not because adjudication improved.
The three anchors jointly decide the feasible scale of the protocol layer. Too low an
anchor one and the quality of verdicts cannot be maintained; too high an anchor two and
the escrow party refuses to enter; too high an anchor three and the dispute channel is
nominal. None of the three is a technical parameter; all are structural.
1.11
Readers and uses
There are three kinds of reader. The first is the business judge, who can use the four-step
list of Chapter 3 to check a layer position and the five criteria of Chapter 9 to separate
platform expansion from protocol-layer growth. The second is the engineer, who can use
the entries of Chapters 4 to 6 as design constraints, especially the four properties of the
predicate and the three isolations. The third is the researcher, who can recompute with
the measures of Chapter 2 and the readings of Chapter 8 and take over through the six
open problems of Section 9.5.
The three uses differ, but they share one discipline: conditional judgements are not
to be taken for assertions of necessity. Every conclusion here carries its condition, and
the condition is written inside the parentheses of the entry, not in a footnote.
2
The External Ledger and Machine Records
This chapter registers the ex ante form, observational measure and decision procedure of
every empirical assertion in the paper. The rulebook is frozen on the registration date
and after the freeze no clause accepts retroactive adjustment; the chapter is read-only in
later construction and review.
2.1
Four measures
Record 2.1 (Coverage). Verdict coverage, written κ, is the proportion of instances of a
task class on which a qualified predicate can be generated at a cost below manual review.
5


<!-- page 6 -->

The numerator must satisfy both the cost ceiling and the audit requirement: a description
that cannot be executed is not coverage, and a verdict with a high wrongful-acceptance
rate cannot count as full coverage. [Measured]
Record 2.2 (Reliability). Reliability is measured on two sides, wrongful acceptance and
wrongful rejection. Wrongful acceptance passes a result that does not satisfy the task;
wrongful rejection fails a result that does. For automatic settlement the former is more
dangerous, because it triggers a wrong payment directly. [Measured]
Record 2.3 (Dispute rate). The dispute rate, written δ, is the proportion of performances
that enter the dispute procedure. Too high a rate means that the predicate, the environment
or the evidence format is unstable; too low a rate is not necessarily good, since it may
mean that the entrance to dispute is too hard. [Measured]
Record 2.4 (Share of human review). The share of human review, written η, is the
proportion of performances that involve manual acceptance, manual sampling or manual
arbitration. A fall in η is not a goal in itself; only a fall with the wrongful-acceptance
rate under control shows that automated acceptance is expanding. [Measured]
2.2
Two ex ante assertions
Record 2.5 (Assertion one). Within one task class, reliability affects the feasibility of
unattended settlement before coverage does: a class of low coverage and high reliability can
close a small loop, while a class of high coverage and low reliability exposes a systematic
loss at the settlement layer. [Measured]
Record 2.6 (Assertion two). The early distribution of open protocol-layer firms concen-
trates on naturally decidable tasks: code, data engineering, formal proof and standardised
backtesting appear more often than open-ended creativity, strategic consulting and aes-
thetic services. [Measured]
Record 2.7 (Opportunity cost). None of the four measures carries a uniform threshold
across task classes. The reason is that risk, amount and legal consequence vary by class,
and a uniform threshold would produce false precision; the correct practice is to pre-
register, class by class, the predicate version, the sampling method, the cost ceiling and
the ceiling of the wrongful-acceptance rate. [Measured]
2.3
The decision procedure and zero backfill
Record 2.8 (Decision by third parties). After the window closes, any third party able to
reproduce the measures holds the right of decision, and the process is independent of the
author. Registration state: proposed, unverified. [Measured]
Record 2.9 (No backfill). The entries of this chapter are not backfilled, replaced or
deleted after the registration date; a typographical error is handled by adding an erratum
entry beside the original, without overwriting the original. [Measured]
Record 2.10 (Boundary). This chapter contains no conclusion text, only measures,
assertions and the decision procedure; a dispute about a measure requires checking a
document, a dispute about a conclusion requires checking Chapters 3 to 7. [Measured]
6


<!-- page 7 -->

2.4
Differences of measure from neighbouring papers
Record 2.11 (Coverage differs). The coverage here and the coverage of the paper on
machine decidability are not from the same source. The former uses generation of a
qualified predicate below the cost of manual review as its criterion, the latter the existence
of an executable decision procedure; the former includes cost in its threshold and the latter
does not. [Measured]
Record 2.12 (Dispute rate differs). The dispute rate here and the revision rate of the
paper on collusion are not the same quantity. The dispute rate is an entrance proportion,
the revision rate an exit proportion; the two may be multiplied to give the proportion of
performances that were revised, but neither substitutes for the other. [Measured]
Record 2.13 (No split of human review). The share of human review does not separate
manual acceptance from manual arbitration. The reason is that at the settlement layer
both appear as the need for a person to enter the process, with isomorphic effects on cost;
the cost of splitting is a more complicated measure and the gain is limited. [Measured]
Record 2.14 (Review by third parties). The right to recheck the measures belongs to
third parties. If a third party adopts different measures, the results must be reported side
by side, and it may not replace the measures here while still claiming the same assertion.
[Measured]
2.5
The window and its artefacts
Record 2.15 (Length). The window is one quarter. Shorter, and the denominator of
the dispute rate is too small and noise dominates; longer, and the predicate version may
already have changed and pass rates across versions cannot be merged. [Measured]
Record 2.16 (Artefact one). A change in task structure. If the distribution of task types
changes inside the window, a change of coverage may come from the structure of demand
rather than from the capacity of the predicate. The remedy is to compare within one type.
[Measured]
Record 2.17 (Artefact two). A change of predicate version. When the version changes,
the strictness changes and the pass rate jumps with it. The remedy is to treat the version
change as a segment boundary and never merge across it. [Measured]
Record 2.18 (Artefact three). An adjustment of the dispute entrance. Loosening or
tightening the entrance changes the composition of the denominator of the dispute rate.
The remedy is to report the entrance condition and the number of disputes together, not
the ratio alone. [Measured]
2.6
The interface between measures and tasks
Each of the four measures anchors one object.
Coverage anchors the task class and
answers how many instances of the class can enter machine acceptance.
Reliability
anchors the predicate and answers what proportion of those entering are judged correctly.
The dispute rate anchors the procedure and answers what proportion of the disagreement
between verdict and performance is formally raised. The share of human review anchors
the cost structure and answers how many links still need a person to guarantee them.
7


<!-- page 8 -->

The point of anchoring is that the four do not cover each other in diagnosis. Wherever
coverage and reliability rise together, one must first confirm whether they are based on
the same predicate version; a joint rise across versions is only two separate changes, not
a common improvement.
The price of anchoring is that the interfaces are easily blurred. How the boundary of a
task class is drawn, how the replacement of a version is segmented, and how the condition
of the dispute entrance is recorded, if these three are not fixed, all four measures will yield
incomparable readings.
2.7
The discriminating power of the two assertions
Neither assertion carries a numerical threshold, deliberately. The reason is that both
concern a distribution rather than a level: assertion one states an order of effects of
reliability on feasibility, assertion two the shape of the distribution of task classes. Giving
a threshold would replace a distributional judgement with a critical value that does not
exist.
The discriminating power comes from the refutability of the two assertions. Assertion
one is refuted if some task class achieves long-term unattended settlement with controlled
losses under high coverage and low reliability. Assertion two is refuted if the task-class
distribution of early protocol-layer firms does not differ significantly from that of naturally
decidable classes, for which Reading 8.5 gives a comparable magnitude.
Both assertions must be tested inside the window, and the test must be executed by
a third party, as in Record 2.8. This paper does not pre-set a test plan; it pre-sets only
the objects and the measures to be judged, which is the practice of registration rather
than of prejudged conclusions.
3
The Layer Boundary:
Which Value Object the
Revenue Corresponds To
The boundary between the application layer and the protocol layer lies neither in whether
a large model is used nor in whether several agents are deployed, but in the layer at which
the value object corresponding to the revenue sits.
3.1
The application layer
Definition 3.1 (Application-layer agent business). A business that delivers a perceptible
result to an end user or a firm. The user buys the result itself: a report, a piece of code, a
travel arrangement, a game storyline or a set of procurement recommendations. Revenue
comes from subscription, per-use fees, advertising, commission or enterprise software
contracts. [Verified]
Preserved meaning. This gives the first side of the layer criterion, replacing who the
customer is with what is bought. Easily misread as: Thinking that using a large model
makes a business application-layer. The criterion does not look at technology, it looks at
the value object.
8


<!-- page 9 -->

3.2
The protocol layer
Definition 3.2 (Protocol-layer agent business). A business that supplies reusable in-
frastructure of adjudication, review, settlement, addressing or credit to the collaboration
among several independently attributed nodes. The user buys not a concrete result but
the public conditions that make a transaction between strangers hold, be recheckable and
be attributable. [Verified]
Preserved meaning. This gives the second side of the criterion and anchors it in public
conditions rather than in the form of service. Easily misread as: Thinking that the
protocol layer means selling interfaces. An interface is a mode of delivery; the public
condition is the object.
The two sides together reduce to one line: the same product shell can land at dif-
ferent layers. A procurement agent that only places orders inside one platform is an
application-layer product; when it can write delivery, after-sales outcome and price terms
as a machine-acceptable message and let nodes across platforms settle on it, it begins to
touch the protocol layer.
3.3
Three conditions
Proposition 3.3 (Three conditions of protocol-layer revenue). A business becomes a
protocol-layer business of an open agent network only if it satisfies at once: heterogeneous
attribution of nodes; machine-verifiable performance; settlement triggerable by the verdict.
Missing one, the business may still be profitable, but its layer degenerates. [Verified]
Preserved meaning. This turns whether a business is protocol-layer from a narrative
question into a three-item checklist.
Easily misread as: Thinking that the three
conditions are an entry threshold. They are a layer criterion: a business that fails them
is not unqualified, it is simply not at this layer.
The three conditions degenerate in different directions. Missing heterogeneous attri-
bution yields automation inside a platform; missing machine verification yields machine
billing rather than machine performance; missing the settlement trigger yields an evalu-
ation tool rather than a protocol-layer market.
The three also differ in strength. Heterogeneous attribution is a structural condition
and is hardest to reach in the short run; machine verification is a technical condition and
can be tuned by the strictness of the predicate; the settlement trigger is a contractual
condition, the easiest to formalise and the easiest to evade, of which passing off a returned
call as completed performance is the typical evasion.
3.4
The shell may change layer
Corollary 3.4 (Shell and layer are separable). The same product shell can land at differ-
ent layers under different structural parameters; the layer therefore cannot be decided by
product name, interface form or financing narrative, only by checking the three conditions
item by item. [Verified]
Preserved meaning. This supplies a refutation procedure: any business claiming the
protocol layer can be asked for evidence on the three conditions. Easily misread as:
Thinking that the layer is a gradual spectrum. One missing condition is degeneration,
not partial membership.
9


<!-- page 10 -->

The corollary also explains why selling interfaces is not the protocol layer. The billing
object of a conventional interface is requests, traffic or calls; a request being answered does
not mean a task is performed. What is genuinely scarce for an agent network is a verdict
system that separates the arrival of a response from the completion of responsibility.
3.5
Mutual constraint among the three
The three conditions are not three independent switches; they constrain one another.
Heterogeneous attribution prevents an internal ledger from serving as the basis of a
verdict, so machine verification becomes necessary; machine verification makes the verdict
an objective object, so settlement can be triggered on it; the settlement trigger in turn
requires attribution to stay heterogeneous, otherwise verdict and settlement would be
merged by one party.
The use of this loop is diagnosis. If settlement in some ecology can already be triggered
while attribution remains concentrated, the verdict has probably degenerated into an
internal procedure; if attribution is heterogeneous while settlement cannot be triggered,
the verdict lacks an executable form and the predicate remains at the level of description.
The loop also explains why the payment-first path usually stalls in its second segment:
a payment protocol does not require heterogeneous attribution, while a verdict does. A
payment-first entrant can thus build a usable channel quickly and finds it hard to upgrade
the channel into a clearing facility, since the upgrade needs predicates, the predicates need
a verdict factory, and the factory needs a demand side willing to pay for the language of
acceptance.
One point deserves emphasis: the hardest of the three is not technology but the
willingness of the demand side to pay. Firms are used to paying for deliverables and not
for an acceptance language, and that difference of habit is the main commercial resistance
of an early verdict factory.
3.6
Three counterexamples of layer judgement
Counterexample one: a super-assistant that builds task dispatch, execution, acceptance
and settlement all inside one back office. It is technically advanced and smooth in use,
but all nodes sit in one account, one failure domain and one ledger, so it is a stronger
platform and not the protocol layer.
Counterexample two: a service that exposes a standardised evaluation interface. It
outputs a quality score, but the score is generated directly by a model, carries no review
evidence and enters no settlement condition. It is an evaluation tool, not an adjudication
layer.
Counterexample three: a gateway that treats a successful payment as a completed
task.
It moves value, issues bills and reconciles accounts, but whether the task was
performed is never evaluated. It is a billing channel, not a clearing facility.
The common structure of the three is that all cross several links in form while missing
one of the three conditions in substance. Layer judgement therefore cannot count links; it
can only check conditions item by item, which is why Corollary 3.4 supplies a refutation
procedure.
10


<!-- page 11 -->

3.7
The separation of the right to adjudicate and the right to
settle
The right to adjudicate and the right to settle may belong to one party or be separated.
When separated, the verdict must be handed to the settler in a form readable from
outside; when merged, the verdict travels only internally and the outside sees only the
bill.
The strength of the separation decides auditability. The more thorough the separation,
the easier the cross-checking of bill and verdict; the more thorough the merger, the less
remains to be checked but the total. Hence the four measures of Chapter 2 all fail at
once in a merged structure, because all presuppose that the verdict is observable from
outside.
Separation also carries a cost. Passing a verdict across parties needs a format conven-
tion and a trace, and that is the first fixed cost of the protocol layer. The standardisation
of the verdict package, which is open problem one, is essentially a reduction of that cost.
An operational criterion: can the result of one adjudication be recomputed without
touching the other party’s internal system. If yes, the separation holds; if not, the right
to adjudicate has already been merged.
3.8
Layer distribution of three forms
Form one: adjudication with review outsourced. The initiator writes the verdict, the
performer produces, an independent party rechecks. With all three conditions this belongs
to the protocol layer; if the review is housed inside the initiator, heterogeneous attribution
is damaged and the form falls back to a platform.
Form two: a closed loop of adjudication and settlement. Verdict and escrow come
from one party, review is outsourced. This form usually satisfies the three conditions,
but the risk of Proposition 7.3 rises: once verdict and settlement are merged, the right
to interpret credit is easily monopolised by that party.
Form three: a combination of directory and payment. The capability directory and the
payment channel come from one party, adjudication is outsourced to a third. This form
is the most easily mistaken for the protocol layer because it crosses layers in appearance;
but it lacks machine verification, so it is a billing channel with a yellow-pages listing.
The distribution shows that having all conditions does not mean a healthy structure.
The three conditions answer whether a business is at this layer, Proposition 7.3 answers
whether this layer is still open; only both together give a form that may be called protocol-
layer business.
3.9
The operational checklist
Four steps. Step one asks attribution: are the nodes of the transaction owned, maintained
and priced by different parties, and do they share one internal ledger. Step two asks
adjudication: is the task confirmed by an executable criterion, and can that criterion be
rechecked by a third party. Step three asks settlement: is the transfer of value triggered
by a verdict or by a dispute outcome, or by a request or a call.
Step four asks credit: can the record of performance be exported and interpreted
without the permission of a platform. The first three steps answer whether the business
is at this layer, the fourth whether the layer is still open, which is Proposition 7.3.
11


<!-- page 12 -->

The order cannot be reversed. Asking credit before attribution leaves the ownership
of the record undecidable; asking settlement before adjudication mistakes the success of
a channel for the success of a verdict, which is Proposition 6.3.
The checklist pulls the discussion of layers back from an argument of stance to a check
of facts. A business that cannot give evidence on the four steps should have its claim of
layer treated as not established rather than accepted by default.
Figure 3.1: The layer boundary. The application layer sells results to people; the protocol layer
sells the conditions under which a verdict can be produced, rechecked and settled, and the three
conditions nest inside it.
application layer
sells a result to a person
report, code, itinerary, advice
protocol layer
sells conditions to a machine network
verdict, review, settlement, credit
heterogeneous attribution
machine-verifiable
performance
settlement by the verdict
same shell
no verdict crosses this boundary
Reading: the three conditions are not an entry threshold but a layer criterion; missing one is
degeneration, not partial membership. A billing channel that answers a call has crossed no layer.
Reading 3.5 (Figure 3.1). The picture is read from left to right and then downward. The
left box and the right box are not two stages of maturity but two positions in the chain of
dependence: the same shell may sit in either, and which one it sits in is decided by the
three tags below the right box, not by the label on the shell.
4
The Verdict Factory: The First Infrastructure of
the Protocol Layer
The core product of a verdict factory is neither a prompt nor a requirements document
in the ordinary sense but an executable acceptance object. The entries of this chapter
form the starting point of the whole chain of dependence.
4.1
Predicates and four properties
Proposition 4.1 (Four properties of a usable predicate). A satisfaction predicate usable
on an open network must satisfy at once: formality, the expression can be executed by a
program and no key judgement is left to an unspecified natural-language interpretation;
determinacy of evaluation, the same task and the same result evaluate identically in the
agreed environment, and randomness must be written into the task package together with
its source and seed; economy of evaluation, the cost of rechecking is significantly below the
cost of redoing the task; auditability of the verdict, the basis of generation, the test samples,
12


<!-- page 13 -->

the version, the runtime environment and the result trace can be inspected independently.
[Verified]
Preserved meaning. This changes a good verdict from an evaluative phrase into four
properties checkable item by item, of which the third decides whether a whole review layer
can exist. Easily misread as: Thinking that the four properties are scoring dimensions.
With any one missing the predicate is unfit for open settlement, not merely worse.
The four properties depend on one another.
Formality is the precondition of au-
ditability, since an unexecutable description cannot leave an inspectable run record.
Determinacy is the precondition of economy, since an indeterminate predicate must be
evaluated repeatedly and costs rise with the number of repetitions. The four are therefore
not four parallel items but one chain whose first link is formality.
The third property matters most. If verification costs more than redoing, third-party
review can never become a routine mechanism and the industry of verification as a service
would never appear. The property is thus not a technical preference but the threshold of
commercial feasibility.
4.2
The verdict package
Definition 4.2 (Verdict package). The smallest commercial unit delivered by a verdict
factory, containing: a structured template for the task statement, the satisfaction pred-
icate, positive and negative examples, boundary examples, an environment statement,
failover conditions, dispute trigger conditions and a trace format. [Verified]
Preserved meaning. This turns selling a verdict into an itemisable deliverable, so that
pricing, audit and allocation of responsibility all have an object. Easily misread as:
Thinking that a verdict package is a piece of code. Code is one item of it; a package
without examples and failover conditions cannot be settled.
The eight items each answer one kind of failure.
Without the template the task
statement cannot be parsed; without examples the boundary of the predicate cannot
be negotiated; without boundary examples the wrongful-acceptance rate cannot be es-
timated; without the environment statement the review cannot be replayed; without
failover conditions a failure has no handling; without dispute trigger conditions a dispute
has no entrance; without the trace format an audit has no basis.
4.3
The proposition of dependence
Proposition 4.3 (The starting point of dependence). Among the five candidate busi-
nesses the verdict factory sits at the starting point of dependence: without predicates
settlement has no object; without credible predicates review has no standard; without a
mass of executed predicates reputation has no computable source of credit. [Verified]
Preserved meaning. This shows that the five businesses are not parallel opportunities
but a chain whose head is the verdict. Easily misread as: Thinking that settlement-first
is easier to scale. It scales, but what it deposits is bills, not records of performance.
A direct commercial consequence: a venture that starts from an all-in-one agent
marketplace usually stalls in its third stage, because without verdicts it cannot separate
a response from a performance and reputation can only be generated from self-description
and ratings.
13


<!-- page 14 -->

The strength of the proposition is limited to the order of dependence, not to the order
of revenue. The verdict factory need not be the most profitable link, only the earliest
that must exist; reading earliest as most profitable is the common misreading.
4.4
The boundary
Proposition 4.4 (Not every task can be disguised). Not every task can obtain a pred-
icate with the four properties. Brand strategy, aesthetic judgement, complex consulting
and open-ended creation can obtain only partial predicates, proxy indicators or mixed
predicates; a verdict factory cannot pass such tasks off as fully machine-decidable and
can at most strip out the decidable intermediate links and leave the rest explicitly to
human review. [Verified]
Preserved meaning. This draws the boundary of capacity so that coverage cannot be
inflated by narrative. Easily misread as: Thinking that a mixed predicate is an inferior
product. It is the only honest form; passing it off as fully machine-decidable is the defect.
The practical consequence is an uneven distribution of coverage. Naturally decidable
classes can reach high coverage while subjective classes stay low, as in Reading 8.5; the
distribution is not a defect of technology but a property of tasks.
Commercially the boundary decides between two paths: strip the decidable middle
layer into a standard product, or take the whole task and guarantee it by human review.
The former has low margin but is reusable across organisations, the latter high margin
but not reusable, and that is the origin of degeneration criterion four in Chapter 9.
4.5
Four ways to charge and the moat
Charge one: per verdict package, a fee for each executable acceptance object, suited
to project-based enterprise demand. Charge two: subscription platform, where a firm
keeps submitting task statements and the system generates, maintains and versions a
verdict library. Charge three: audit fee, for auditing an existing predicate on wrongful
acceptance, wrongful rejection, environment dependence and dispute trigger conditions.
Charge four: industry template licence, licensing reusable templates and test beds for
high-frequency scenes such as code repair, data cleaning, quantitative backtesting and
extraction of compliance fields.
The four have different risk structures. Per-package revenue fluctuates with project
cycles, subscription is bound by retention, audit is bound by the client’s willingness to
be audited, and licensing by homogeneous competition. A combination smooths a single
risk but demands four capacities at once, delivery, operation, audit and legal, which is
heavy for an early team.
The moat is not the size of a model but three accumulations: a library of task patterns
describing which fields a class of task must have; a library of failure examples recording
which results are easily misjudged as acceptable; and audit records stating the wrongful
acceptance and rejection of a predicate over historical tasks. Together they form the
acceptance language of the protocol layer.
What the three share is that none can be rushed. They are deposited by real tasks
and real disputes and cannot be replaced by synthetic data; this is both the moat and
the slow variable of the factory, and early growth must be slower than that of a platform
product. That is structural, not an operational failure.
14


<!-- page 15 -->

4.6
Naturally decidable tasks and their common point
The list includes: whether code passes its tests; whether data satisfy a schema; whether
a proof object is accepted by a kernel; whether a backtest reproduces on the same data
and the same rules; whether structured fields agree with the source document.
The common point is not simplicity but the existence of a low-cost rechecking channel.
The recheck can be replayed deterministically without re-understanding the semantics of
the task, and the evidence of the verdict is a run record rather than an explanatory text.
That common point is the positive instance of Proposition 5.4.
The value of the list is to select the early testing ground.
The selection should
be written as three tests: the recheck is replayable, the failure is refutable, and the
error can be priced. Only a class passing all three suits the first wave of unattended
settlement; missing one, the early stage sinks into a condition where disputes outnumber
performances.
4.7
Organisational forms of the factory
Form one: a project studio, delivering packages order by order, high margin, low reuse,
limited scale. It suits the early validation of demand-side willingness to pay and not
network effects.
Form two: a template library with customisation, with industry templates as the
body and boundary examples made to order; reuse is medium and marginal cost falls as
the library grows. This is the most likely form to reach scale.
Form three: an audit and standards body that produces no verdicts and only issues
audit conclusions on third-party predicates; revenue comes from audit and certification
fees and the moat is the continuity of audit records. It is interdependent with form two,
since a template library needs audit to prove reliability.
The key variable is not team size but which class of demand-side willingness to pay
the business rests on. Clients paying for deliverables produce form one, clients paying for
a long-term acceptance language produce form two, and settings where a regulator or a
large client demands proof of reliability produce form three.
4.8
Version governance of the package
Three decisions: when to raise a version, how to handle the old one, and how to merge
records across versions. Undecided, reliability readings expire with the change of version.
The condition of a raise should be decidable: a change of the predicate, a change of
examples or a change of environment dependence, any one of the three, raises the version.
A change of wording alone does not, since wording does not affect evaluation.
The old version is either retired or kept alongside. Retirement makes historical records
incomparable with new ones; coexistence forces the reviewer to maintain several environ-
ments and raises cost. A compromise is to coexist for a transition period whose length is
set by the dispute window.
The rule for merging is one: do not merge. Records across versions may be displayed
side by side and may not be summed with weights; averaging pass rates of different
strictness erases the difference of strictness, which is exactly what the version is meant
to record.
15


<!-- page 16 -->

4.9
The cost structure of a package
The cost has four parts: recognition of the task pattern, writing of the predicate, construc-
tion of examples, and the audit record. Their proportions vary by class: for structured
tasks recognition is cheap, writing is medium and examples are expensive; for open tasks
recognition is expensive, writing cheap because only a partial criterion can be written,
and examples medium.
The structure decides the mode of pricing.
Classes with expensive examples suit
per-package pricing since examples are the main deliverable; classes with expensive
recognition suit consulting pricing since the work is front-loaded; classes with stable
predicates and reusable examples suit subscription.
A second consequence is the rate of reuse. Examples are more reusable than predi-
cates: boundary examples of one class often carry across clients, while the predicate must
follow each client’s criteria. The body of a template library should therefore be a library
of examples, not of predicates.
This contradicts engineering intuition, which tends to reuse code. Commercially what
is reusable is examples and failure modes, and the margin advantage of code reuse is far
smaller than the scale advantage of example reuse.
5
Verification as a Service: The Market for Third-
Party Review
The predicate states what counts as complete, and verification as a service answers who
independently confirms it. The two are adjacent links in the chain: the former sets the
standard, the latter the executor.
5.1
The service defined
Definition 5.1 (Verification as a service). A service in which a node independent of both
performer and initiator recomputes the predicate on a task result in the agreed environment
and outputs inspectable evidence. Its return value may be written as a triple: the verdict,
the review evidence and the environment statement. [Verified]
Preserved meaning. This turns review from a procedural action into a commercial
service with a return value, so that it can be priced and audited. Easily misread as:
Thinking that review means running the model again. Review requires determinacy and
replayability and does not aim at generation.
5.2
The divide from inference compute
Proposition 5.2 (Review is not generation). Ordinary inference pursues a generated
answer, review pursues a confirmed answer. The former may use an expensive model
and a non-deterministic process; the latter prioritises determinacy, replayability, low
ambiguity and low cost. A review node need not be smarter than the performance node,
it need only recompute the predicate credibly. [Verified]
Preserved meaning. This shows that review is a separate category of capacity and
not a stronger model. Easily misread as: Thinking that the reviewer must be stronger
than the performer. Strength is not the criterion; replayability is.
16


<!-- page 17 -->

The divide has two practical consequences. First, the hardware and software of a
review node should favour reproducibility over throughput. Second, the price of review
should follow the cost of recomputation rather than the size of a model, otherwise the
cost structure is distorted.
The divide also explains why the review market will not be monopolised by the
strongest model vendor: monopolising generation is not monopolising recomputation,
whose threshold is control of the environment and the format of evidence, not the number
of parameters.
5.3
Three isolations
Proposition 5.3 (Three isolations of independence). The independence of review requires
model isolation, data isolation and interest isolation at once: the reviewer may not be a
copy of the performer’s model; the hidden tests may not leak before performance; the
reviewer’s pay may not systematically favour the outcome of release. Missing one, review
degenerates into a formal accompaniment. [Verified]
Preserved meaning. This splits the word third party into three checkable isolations,
so that independence can be audited.
Easily misread as: Thinking that another
company means independence. A shared model and a shared test set make two companies
equivalent to one.
The three fail differently. When model isolation fails, review and performance share
one bias and an error is judged correct; when data isolation fails, hidden tests become
public tests and the performer optimises against the test rather than the task; when
interest isolation fails, the reviewer’s revenue is tied to the rate of release and review
becomes a signature.
The three can be expressed as one composite index, as in Reading 8.7, but the value
of the index constitutes no compliance conclusion and serves only as a reference for self-
inspection. This paper asserts no statutory standard.
5.4
The cost constraint
Proposition 5.4 (Cost constraint). Verification has large-scale value only where the
cost of rechecking is significantly below the cost of redoing. If a class of task must be
fully redone to judge it, third-party review is closer to a second performer than to a low-
cost verification layer; such tasks may host competitive quoting and mutual checking of
two executions, but their cost structure differs from that of an ideal verification service.
[Verified]
Preserved meaning. This draws the feasible region of the verification market so that
the service is not taken for a universal mode. Easily misread as: Thinking that the
more thorough the review the better.
So thorough that it equals redoing means the
verification layer has disappeared.
The constraint explains the stratification of the market: code, data pipelines, formal
proof and standard backtesting fall inside the region because they have low-cost channels
of decision, while open consulting falls outside because judging requires redoing the
understanding.
The constraint also gives a pricing principle: the ceiling of the review price is the
cost of redoing minus an acceptable profit, the floor is the reviewer’s marginal cost. The
17


<!-- page 18 -->

width of the interval decides whether the layer can host several competitors; when it is
too narrow the verification market converges naturally to a few nodes.
5.5
Four forms of verification
Form one: deterministic replay. For data pipelines, code builds and backtest scripts, the
task is rerun on fixed inputs, fixed dependencies and a fixed random seed. Its cost is
decided mainly by the consistency of the environment, so the quality of the environment
statement decides the cost of review directly.
Form two:
proof checking.
For formal proofs, results of constraint solving or
certificate-type answers, an independent kernel or solver is invoked. The cost is very low
because checking usually costs far less computation than generating, and this form is the
most thorough instance of economy of evaluation.
Form three: test execution. For software repair, interface integration and data pro-
cessing, the public and hidden tests of the package are run. The cost is set by the size of
the test suite and the risk by how well the hidden tests are kept.
Form four: sampled audit. For tasks that cannot be fully machine-decided, a propor-
tion written in advance into the task package is checked by a person or an expert, and
the outcome enters the settlement condition. The cost is set by the sampling proportion
and the reliability by the sampling protocol, as in Reading 8.4.
The four forms correspond to four modes of pricing. Replay is priced by environment
coverage, checking by proof size, testing by the number of cases, sampling by audit
capacity. Mixing one mode of pricing across forms hides the cost structure and lets one
form lose money permanently without being noticed.
5.6
The revenue structure
Five items: per-review fee, enterprise service contract, continuous monitoring fee, fee for
assembling dispute evidence, and audit certificate fee. Their elasticities differ: the per-
review fee varies linearly with volume, the service contract is stable, monitoring rises with
the risk of a task class, evidence assembly rises with the dispute rate, and the certificate
fee rises with compliance demand.
Only the first is tied directly to volume. A provider whose only revenue is per-review
depends entirely on the volume of the ecology; a provider living on monitoring and
certificates withstands volume swings but depends on the regulatory environment. The
two have different risk structures and should not be valued on one framework.
An overlooked item is the assumption of liability for a failed review. If the reviewer
pays for wrongful acceptance, its revenue must include a risk premium; if it does not, there
is no financial link between the reviewer and the verdict, and independence is nominally
stronger while substantively weaker, since a review that bears no consequence has no
motive for accuracy.
5.7
Scale economies of a review node
The marginal cost of review is set mainly by the maintenance of environments rather than
by computation. Maintenance is a fixed cost, so a review node has clear scale economies:
the more task classes one node serves, the lower the unit cost of review.
Scale economies are in tension with independence. The larger the node, the wider
18


<!-- page 19 -->

its surface of contact with performers and the harder interest isolation becomes; at the
same time the surface of secrecy of hidden tests grows and the risk to data isolation rises.
Scale therefore cannot expand without limit, and there is an upper bound set by the
three isolations.
The bound means the review market will not converge naturally to one firm. This
differs from the usual path of platform evolution: a platform tends to monopoly through
scale economies, while the review layer is cut by independence into several medium-sized
nodes. That structural difference is the substantive organisational difference between the
protocol layer and the platform.
5.8
Four failure modes of review
Failure one: common-origin bias. Review and performance use the same model or the
same version, and errors are consistently judged correct. This mode is the most concealed,
since the superficial consistency of the review is high.
Failure two: environment drift. The dependencies of the review environment differ
from those at performance, and one predicate gives different conclusions. This mode is
most easily mistaken for a fault of the performer.
Failure three: missing evidence. The review states a conclusion without checkable
evidence, and a third party cannot reconstruct the process.
This mode degenerates
review into assertion.
Failure four: pay bias. The reviewer’s revenue is tied to the rate of release and the
reviewer has a motive to loosen. This mode is hardest to prove, but it appears in data
as a pass rate systematically above the benchmark.
The four correspond to the three isolations plus one evidence requirement. Writing
them as checklist items is more useful than writing them as principles: principles are
admitted and not executed, checklist items are asked for evidence.
5.9
The pricing interval
The ceiling of the review price is the cost of redoing minus an acceptable profit; the floor
is the reviewer’s marginal cost. The width of the interval decides whether the layer can
host several competitors.
When the interval is too narrow two consequences follow: reviewers merge, or re-
viewers shift to other revenue such as monitoring and certificates. The former weakens
independence, the latter lets the actual price of review be subsidised by other revenue
and hides the cost structure.
The width of the interval should therefore be an object of observation and not merely a
financial detail. A narrow interval is a structural signal that the review layer will converge
to a few nodes, and it corroborates the feasible-region judgement of Proposition 5.4.
5.10
The overlapping boundary with the verdict factory
The factory delivers a package and the reviewer recomputes the predicate. Their bound-
ary overlaps on who is responsible for the correctness of the predicate: if the predicate is
wrong, the reviewer recomputes on the wrong predicate and still gives a wrong conclusion.
There are three ways to handle the overlap: the factory is responsible for the correct-
ness of the predicate and the reviewer only for the process of evaluation; the reviewer
19


<!-- page 20 -->

is responsible for the conclusion and must refuse review on discovering a defect of the
predicate; or responsibility is shared and an auditor adjudicates. The three distribute
cost and liability differently.
This paper does not rule among them and states only one structural consequence: if
nobody is responsible for the correctness of the predicate, the wrongful-acceptance rate
will stay permanently at an invisible level, because it is masked by the correctness of the
evaluation process. That consequence is visible directly in the arithmetic of Reading 8.1.
6
Settlement Escrow and the Machine Payment
Channel
Machine payment solves how to move value, settlement escrow solves on what ground to
move it. The two are adjacent and are often confused for one layer.
6.1
The state machine
Proposition 6.1 (The minimal state set of conditional settlement). Conditional set-
tlement binds payment, refund, freezing, release of a deposit or reduction of a quota
to a verdict or to a dispute outcome.
Its minimal state set has six states: awaiting
performance, awaiting verdict, verdict passed, verdict failed, frozen for dispute, and final
settlement; there are nine permitted transitions, of which awaiting verdict branches three
ways into passed, failed and frozen. [Verified]
Preserved meaning. This turns payment on outcome into an auditable state machine,
so that every transfer of value can be traced to one verdict. Easily misread as: Thinking
that fewer states are simpler. One state less is one path of attribution less, and refund
and freezing then mask each other.
The design point is that final settlement is independent of passed and failed. The
final state is the moment value actually books, and it may come later than the verdict
or contrary to it; a machine that folds the final state into the verdict cannot express the
common case of paying first and clawing back after a dispute flips.
20


<!-- page 21 -->

Figure 6.1: The six states and nine transitions of conditional settlement. The final state is
deliberately separate from the verdict, so that paying first and clawing back later has a place
to be expressed.
awaiting
performance
awaiting
verdict
verdict
passed
verdict
failed
frozen for
dispute
final
settlement
submit
pass
fail
freeze
settle
refund
award
clawback after a passed verdict
Reading: remove the final state and the diagram has seven transi-
tions and no place for paying first and clawing back later. The state
count is the number of attribution paths the designer chose to keep.
Reading 6.2 (Figure 6.1). The diagram is read as a ledger of paths rather than a
workflow.
Each arrow is one way in which value can move and one way in which a
dispute can be traced; the dashed arrow is the path that a four-state machine cannot draw
at all, which is the whole reason the final state exists.
6.2
Payment is not performance
Proposition 6.3 (The confusion of layers). A payment receipt proves that some value
was transferred and cannot prove that a task was correctly performed. Taking a payment
protocol for a performance protocol is the confusion of layers most common in protocol-
layer business. [Verified]
Preserved meaning. This separates the objects of the two protocols, so that accepting
payment is not taken for attaining the protocol layer. Easily misread as: Thinking
that a payment channel is clearing infrastructure. A channel carries, clearing confirms a
claim.
The typical form of the confusion is taking a request being answered for a task being
done.
The former is a fact of the transport layer and the latter a conclusion of the
adjudication layer, with the evaluation of a predicate between them. Without that layer
a payment system can only bill by call, and the object of charging degenerates from
responsibility to traffic.
A second form is taking the success rate of payment for the pass rate of performance.
A high success rate of payment shows only that the channel is open and has nothing
to do with the verdict; displaying the two in one chart leads readers to believe that the
quality of performance is improving.
6.3
The order of dependence
Proposition 6.4 (The position of settlement). Settlement escrow sits after the verdict
in the order of dependence: without a verdict settlement can only charge by volume of
21


<!-- page 22 -->

calls; with a verdict but without credible review settlement amplifies a misjudgement au-
tomatically into a wrong transfer; with a stable verdict and independent review settlement
escrow becomes the clearing facility of the protocol layer. [Verified]
Preserved meaning.
This explains why the payment-first path stalls in its second
segment. Easily misread as: Thinking that settlement is an independent business. It
can be, but then it is a channel and not the protocol layer.
The order has an observable consequence: in an ecology without verdicts settlement
data can produce only billing statistics and not a distribution of performance, so fee
optimisation becomes ever finer while dispute handling becomes ever thinner.
That
consequence is degeneration criterion two of Chapter 9.
6.4
Insurancisation
Proposition 6.5 (The insurancisation boundary of escrow). If the escrow party also bears
part of the loss caused by a wrong verdict, it has in fact entered insurance or guarantee
business and must price by risk rather than by channel; its capital structure and reserve
requirements then change with it. [Verified]
Preserved meaning. This states that once the escrow party guarantees, the business
changes from a channel into underwriting, and regulation and pricing change together.
Easily misread as: Thinking that guaranteeing is a service upgrade. It is the assump-
tion of risk, and the fee structure must be recomputed with it.
The direct consequence is a move from per-transaction pricing to risk pricing. Per-
transaction pricing cannot cover classes with a high wrongful-acceptance rate, since a
single loss may far exceed the channel fee; risk pricing requires the escrow party to
estimate the rate for each class, which turns the measures of Chapter 2 into a commercial
necessity.
A second consequence is that the escrow party naturally prefers classes with low
wrongful-acceptance rates and thereby performs a screening of task classes in fact. The
screening is not a policy but a by-product of pricing, and it has a substantive effect on
the shape of the protocol layer that deserves separate observation.
6.5
The layer of regulatory constraint
Settlement escrow is more constrained by regulation than the other four businesses, not
because it is technically complicated but because it touches the movement of funds and
the confirmation of claims directly. Fund custody, pre-authorisation, refund, insurance,
stablecoin settlement and cross-border payment each touch financial, data and contractual
rules with separate compliance requirements.
A protocol design can compile a rule into an execution condition and cannot abolish
legal liability. Writing a compliance check as an item of the predicate does let a machine
execute the check, but the passing of the check constitutes no recognition by a regulator;
liability remains with the licensed party.
A feasible path starts from digital services of low risk, low amount and strong re-
versibility rather than from high-amount, heavily regulated and irreversible transactions.
The path agrees with the proposition on insurancisation: channel first, guarantee second,
underwriting last.
The regulatory constraint has one more commercial meaning: compliance cost be-
comes a fixed cost of the settlement layer, and fixed cost drives concentration.
The
22


<!-- page 23 -->

concentration of the settlement layer is therefore not a failure but a result of the cost
structure; what must be defended is the right to interpret credit of Proposition 7.3, not
the number of nodes.
6.6
Three timings of settlement
Timing one: pay first, judge after. It suits settings where the predicate evaluates within
a very short time and the result is reversible. The risk is that a wrongful acceptance is
an immediate wrong payment, and recovery depends on the dispute procedure.
Timing two: judge first, pay after. It suits settings where evaluation needs a longer
environment. The risk is that the performer finances the cost and the cost is sunk if the
verdict fails, so a deposit or staged release is needed.
Timing three: staged release. It suits long-cycle tasks, judged and released milestone
by milestone. The risk is that the division into milestones becomes the object of dispute,
so the milestone criteria must share their source with the criterion of the whole task and
may not form a separate set.
The three timings correspond to three paths through the state machine. Pay first
follows awaiting performance, passed, final; judge first follows awaiting performance,
awaiting verdict, passed, final; staged release repeats the latter in every stage.
The
choice is not a preference but a function of reversibility and the delay of evaluation.
6.7
The minimal structure of a dispute
A dispute procedure needs four things: an entrance, a time limit, an adjudicator and
execution. The entrance decides who may raise; the limit decides whether value is frozen
during the dispute; the adjudicator decides who recomputes; execution decides how the
outcome changes the state machine.
The most easily omitted of the four is the limit. Without a limit freezing can extend
indefinitely, the performer’s funds are occupied for long and the effect is a disguised
penalty; with too long a limit the dispute loses meaning, since the factual state has
already changed.
The independence required of an adjudicator is lower than that of a reviewer but
higher than that of platform support. It needs no model isolation, only the absence of a
capital link with either side, and this is often overlooked because adjudication is treated
as an internal procedure.
6.8
Three failed designs of the machine
Failed design one: folding frozen for dispute into awaiting verdict.
The difference is
whether value is occupied; once merged, the state of funds during the freeze cannot be
expressed and the performer cannot plan cash flow on it.
Failed design two: folding final settlement into verdict passed.
The merge leaves
paying first and clawing back later with no state to land on, so recovery can only be
handled as an off-book adjustment and the audit chain breaks there.
Failed design three: omitting awaiting performance. Without that state value enters
the adjudication procedure before the task begins, which makes collecting first and dis-
patching later the default structure and weakens the bargaining position of the performer.
The common consequence is one thing: the machine has one path of attribution less.
23


<!-- page 24 -->

The choice of how many states to keep should therefore follow how many attribution
paths are needed, not operational convenience.
6.9
Three counterparty risks
Risk one: the performer defaults, shown as a result failing the predicate and a refusal to
refund after the verdict fails. The defence is pre-authorisation and staged release, so that
value is not fully transferred before the verdict.
Risk two: the initiator refuses to pay, shown as delaying settlement on the ground
of a dispute after the task is done. The defence is a dispute time limit with automatic
release, so that delay costs rather than pays.
Risk three: the escrow party fails, shown as its own credit or operational risk prevent-
ing release. The defence is disclosure of its capital and sharding across several escrows,
so that one failure does not freeze all value.
The common point is that all three occur in the interval where value has moved and
responsibility has not ended. The real object of settlement design is therefore not when
to pay but whether payment can still be recovered, and the final state and the recovery
path exist for that, as in Reading 8.6.
6.10
A one-sentence criterion
To judge whether a system has the property of clearing, one question suffices: if payment
does not happen, does the verdict still happen; if the verdict fails, is payment still exe-
cuted. Both answers should be no. The first no shows that adjudication is independent
of funds, the second that funds obey the verdict, and together they are the minimal
practical test of the definition of conditional settlement.
7
Capability Addressing, Performance Reputation
and Verifiable Rewards
A node on an open network cannot answer only who I am; it must also answer what I can
complete and whether I have really completed it. This chapter joins the last three links
into one chain: the record generates credit, credit supports addressing, and addressing
and records feed back into training.
7.1
Performance reputation
Definition 7.1 (Performance reputation). Credit of a node generated from verified
records of transactions rather than from self-description, user ratings or manual labels of
a platform. Its inputs include at least the type of task, the version of the predicate, the
verdict, the review evidence, the dispute outcome, and the amount or risk grade of the
task. [Verified]
Preserved meaning. This changes credit from word of mouth into a function of records,
so that credit is computable, portable and auditable. Easily misread as: Thinking that
a rating is a reputation. A rating is one input; the predicate version and the dispute
outcome are the skeleton.
24


<!-- page 25 -->

The key of the definition is the word verified. An unverified self-description generates
a claim and not credit; weighting claims together with records gives a node skilled at
self-description a rank unrelated to its capacity to perform.
7.2
Three differences from ordinary ratings
Proposition 7.2 (Stratification, version and failure). Performance reputation differs
from an ordinary rating in three ways: it is stratified by task class, so a node good at code
repair does not automatically earn high credit for legal consulting; it records the predicate
version, so pass rates of one node under different strictness cannot be merged into one
score; and it records disputes and failures, since a system that records only successes
systematically overestimates capacity. [Verified]
Preserved meaning. This gives three record dimensions that cannot be omitted, so
that a reputation system does not degenerate into a marketing tool. Easily misread as:
Thinking that stratification is for precision. Stratification prevents the wrong spillover of
credit across classes.
Each difference answers one distortion. Without stratification capacity spills over;
without version a node arbitrages strictness by taking only loose predicates; without
failures the record suffers from survivorship bias. Combined, the score can move against
real capacity.
7.3
The governance boundary
Proposition 7.3 (The non-transferable right to interpret credit). A central index does
not by itself damage an open network, and a directory service may be centralised; what is
dangerous is that the right of addressing, the right of reputation and the right of settlement
are merged under one party in a way that cannot be bypassed. Once a node cannot carry
its records of performance away from a platform, reputation degenerates from an asset of
the network into a rent of the platform. The floor of open addressing is not the absence
of a centre but that the centre does not own a non-transferable right to interpret credit.
[Verified]
Preserved meaning. This changes decentralisation from a slogan into one concrete
condition of rights, so that the discussion of governance has something to land on. Easily
misread as: Thinking that centralisation is a violation. A centre may exist; it may not
monopolise the interpretation and the migration of credit.
The boundary answers the three conditions of Chapter 3: if heterogeneous attribution
is cancelled at the credit layer, the work of all three lower layers can be harvested by one
party. The governance boundary is therefore not an additional clause but a restatement
of the three conditions at the credit layer.
7.4
Feedback and goal substitution
Proposition 7.4 (The feedback loop and its risk). A predicate can serve settlement
and also training and evaluation: packages, examples, dispute samples and review records
can, with consent and de-identification, become training assets, forming a loop in which
the verdict makes settlement possible, settlement produces records, records become training
assets, and training widens the decidable surface. The loop holds only if reliability precedes
25


<!-- page 26 -->

scale; with a high rate of wrongful acceptance the loop freezes a wrong acceptance standard
into model behaviour. [Verified]
Preserved meaning. This shows that a second layer of revenue exists in the verdict
economy and states its precondition. Easily misread as: Thinking that the loop must
be virtuous. With a high wrongful-acceptance rate the loop amplifies in the negative
direction.
Goal substitution is the inherent risk of this link. Once a decidable indicator is used
often, a model learns to optimise the indicator rather than to complete the task; leakage
of test sets, too narrow a predicate, too few negative examples and reward on a single
indicator all induce passing the test without doing the task. A predicate can therefore
serve only as a recheckable lower bound, not as the whole meaning of a task.
High-risk training assets need hidden tests, rotating examples, adversarial examples
and sampled human review. The four are not extras but the minimal configuration that
separates verifiable reward from score chasing.
7.5
Four revenues of addressing and the routing layer
Revenue one: a fee for registration and identity certification of nodes. Revenue two: a fee
for capability retrieval. Revenue three: a fee for industry credit reports. Revenue four: a
fee for special audit before high-risk transactions.
Of the four, the third is closest to the protocol layer because it sells a function of
records; the first and second are closer to a directory service, selling exposure and retrieval;
the fourth sells a judgement and must be borne by a node able to review.
A longer-term revenue comes from the routing layer: the initiator searches not only
who can do it but who is most worth transacting with at a given price, deadline, strictness
and risk budget. The key of routing is not the ranking algorithm but whether it can take
the predicate version and the dispute record into the ranking; a routing that cannot is
only a bidding rank.
The routing layer is therefore the real battlefield of most protocol-layer firms. Pred-
icate and review decide whether settlement is possible, routing decides by whom it
happens; the former is infrastructure, the latter a right of allocation. When allocation
concentrates in a few hands, the openness of the infrastructure is gradually hollowed out.
7.6
Resistance of reputation to attack
Attack one: self-rating. A node rates itself through several identities. The defence is to
require that a rating bind to a verified transaction, so that self-rating produces no record.
Attack two: picking the predicate. A node takes only classes with loose predicates to
raise its pass rate. The defence is to record the version and normalise by it, which is the
second clause of Proposition 7.2.
Attack three: survivorship. A node reports only successful cases. The defence is to
require records generated by the settlement system rather than declared by the node,
which is the word verified in Definition 7.1.
Attack four: spillover across classes. A node uses a high score in one class to take
work in another. The defence is stratification by class, the first clause of Proposition 7.2.
What the four share is that all act on who supplies the record.
The first design
decision of a reputation system is therefore not the formula but the right to generate
26


<!-- page 27 -->

records; a formula can be adjusted, and once the right is handed to the rated, no formula
holds.
7.7
Four ranking criteria of the routing layer
Criterion one: rank by price. The easiest to implement and the easiest to game, since a
low bid can be followed by a dispute that raises the actual return.
Criterion two: rank by pass rate. It must bind to the predicate version, otherwise
nodes with loose predicates have a natural advantage, as in the second clause of Propo-
sition 7.2.
Criterion three: rank by risk-adjusted return, folding the amount, the strictness and
the history of disputes into one comparable quantity. It is complex to compute and most
useful for high-risk tasks.
Criterion four: rank by portable credit, weighting the completeness of records across
platforms and rewarding nodes that keep migratable records. This criterion bears directly
on Proposition 7.3, since it turns the ability to carry records into a ranking advantage.
The four may be stacked, but the weights themselves become the object of contest.
The governance question of the routing layer is therefore not the algorithm but who holds
the right to set the weights.
7.8
Time decay of reputation
Reputation must carry a time weight, because task classes and predicate versions both
change. A pass rate of three years ago carries almost no information about today’s task,
and discarding it entirely wastes records.
There are three forms of decay: a fixed half-life, a reset at each version change, and
adjustment by the drift rate of the class. The fixed half-life is simplest but too slow for
fast classes and too fast for stable ones; the reset is cleanest but produces gaps in the
record; the drift adjustment fits best but needs an estimate of the drift rate.
This paper recommends no particular form and states one constraint only: the decay
parameter must be registered in advance and may not be adjusted afterwards by out-
comes. Otherwise a reputation system becomes a manipulable ranking tool rather than
a function of records.
7.9
Four concrete questions of the right to interpret credit
First, who may translate a record into a score. Second, who may decide which version
of a predicate is valid. Third, who may refuse to cite external records. Fourth, who may
delete or rewrite records already settled.
The third and fourth matter most. The capacity to refuse external records decides
whether a platform can turn network credit into platform rent; the capacity to rewrite
settled records decides whether a record can still be treated as evidence.
The non-
transferability of Proposition 7.3 should therefore be read as the concreteness of these
two.
27


<!-- page 28 -->

8
Readings
The values of this chapter fall into two kinds: closed-form arithmetic, recomputable from
public parameters; and synthetic bench demonstrations, showing only that the measures
are operable and not representing a real measurement. The two are separated in labels
and in wording.
8.1
Predicate reliability
Reading 8.1 (Wrongful acceptance). Take twenty criterion items and allow at most two
failures to pass. If each defective item fails in one evaluation with a given probability, the
wrongful-acceptance rate is the left-hand cumulative of that binomial. At a probability of
0.02 it is 99.2931 per cent, at 0.05 92.4516 per cent, at 0.10 67.6927 per cent, and at
0.15 40.4896 per cent. [Measured]
Preserved meaning. This computes the relation between how many failures are toler-
ated and the wrongful-acceptance rate, so that the choice of strictness has a number to
rest on. Easily misread as: Thinking that tolerating two failures is only slightly looser.
It lifts the rate from under four points of per cent to four tenths.
Reading 8.2 (Strict threshold). Under the same setting, allowing no failure gives rates
of 66.7608, 35.8486, 12.1577 and 3.8760 per cent. As the tolerated number moves from
zero to two, the rate on the low-defect side falls from two thirds to almost one, at the
price shown in Reading 8.3. [Measured]
Preserved meaning. This shows that strictness is not a monotone gain, and that both
sides carry a cost. Easily misread as: Thinking that the stricter the better. At zero
tolerance the wrongful-rejection rate rises with it.
Reading 8.3 (Wrongful rejection). Take a qualified result whose every check fails with
probability 0.05. With two failures tolerated the rate is P(X ≥3) = 7.5484 per cent; with
one, P(X ≥2) = 26.4160 per cent; with zero tolerance, P(X ≥1) = 64.1514 per cent.
All three use twenty items, so they complement the corresponding rows of Readings 8.1
and 8.2 at the parameter 0.05, the two rates summing to one. [Measured]
Preserved meaning. This writes out the price of the tightness trade-off for the design
of a package. Easily misread as: Thinking that wrongful rejection is harmless. Where
payment follows the verdict, a wrongful rejection is a refusal to pay a qualified performer.
Reading 8.4 (Sampled detection). At a defect rate of 0.02, the probability of detection
is 9.6079 per cent with five samples, 33.2392 with twenty and 63.5830 with fifty; at 0.05
the three are 22.6219, 64.1514 and 92.3055 per cent. [Measured]
Preserved meaning. This gives a table of rounds for how much sampling suffices, so
that audit capacity can be planned. Easily misread as: Thinking that fifty samples
covers a low defect rate. Below two tenths of a defect rate a third still escapes.
8.2
Coverage and independence
Reading 8.5 (Coverage). A synthetic task pool uses the existence of a low-cost rechecking
channel as its criterion, and six classes give coverage of 0.91 for code, 0.84 for data
28


<!-- page 29 -->

engineering, 0.78 for formal proof, 0.69 for structured extraction, 0.22 for creative writing
and 0.13 for strategic consulting. The first three average 0.8433 and the last two 0.1750.
[Measured]
Preserved meaning. This gives assertion two a comparable magnitude while admitting
that the pool is a bench and not a measurement. Easily misread as: Thinking that
0.91 is a real coverage. The criterion of the bench is set, not measured.
Reading 8.6 (Size of the machine). Six states with nine permitted transitions; folding
the final state into verdict passed reduces the transitions to seven and leaves paying first
and clawing back later without an expression. [Measured]
Preserved meaning. This shows that the six states are not redundancy but the condi-
tion for recovery to have a place. Easily misread as: Thinking that fewer states save
operations. What is saved is states; what is lost is attribution.
Reading 8.7 (The independence index). With a model commonality of 0.9, a data
overlap of 0.6 and a pay bias of 0.4, taking the complements and multiplying gives 0.024.
A smaller index means worse isolation; the value serves self-inspection only and is no
compliance conclusion. [Measured]
Preserved meaning. This compresses the three isolations into one comparable number
for item-by-item self-inspection. Easily misread as: Thinking that the multiplicative
structure has a theoretical basis.
It is a composite that expresses the weakest link
conveniently.
8.3
Reputation and construction
Reading 8.8 (Consistency of stratified and global ranking). In synthetic data of forty
nodes, the global score is a weighted superposition of the within-class scores with noise;
the Kendall coefficient of the two rankings is 0.641026. An unstratified global ranking
therefore disagrees with real within-class capacity about one third of the time. [Measured]
Preserved meaning. This gives a quantified reason for the necessity of stratification.
Easily misread as: Thinking that 0.64 is high enough. For high-risk classes one third
of disagreement is unacceptable.
Reading 8.9 (Construction latency). Seven stages in strict series, counted as three, six,
nine, twelve, eighteen, six and six months, total sixty months; merging verdict with review
into one segment and settlement with records into another compresses it into the range
of forty-two to thirty months. The compression changes parallelism and not the order of
dependence. [Measured]
Preserved meaning. This shows that cannot be reversed and can be parallelised are
two different matters, the former dependence and the latter scheduling. Easily misread
as: Thinking that parallelism can skip the verdict. It saves time and not links.
8.4
Bench parameters and reproducibility
Readings 8.1 and 8.2 are left-hand cumulatives of a binomial and Reading 8.3 is the
right-hand cumulative of the same distribution, complementary under the zero-tolerance
29


<!-- page 30 -->

threshold; there are only three parameters: twenty items, the tolerated number of failures,
and the failure probability of one item.
All three are public, so any calculator may
recompute without data.
Reading 8.4 is a power of a complement, with the defect rate and the number of
samples as parameters. Reading 8.5 is a classification of a synthetic pool whose criterion is
the existence of a low-cost rechecking channel; the six values are set rather than measured
and therefore document only.
The multiplicative structure of Reading 8.7 is a convenience of expression and not a
derivation. Its use is to give self-inspection a comparable number; multiplying the three
amplifies the weakest link, which is an acceptable directional bias in a self-check.
The synthetic data of Reading 8.8 take forty nodes, with within-class capacity and
the global score a weighted superposition with noise and a fixed seed. The interpretation
of the Kendall coefficient stops at the degree of disagreement of rankings and does not
extend to the failure of the reputation mechanism.
8.5
The boundary between readings and assertions
There is one line: a reading answers how large a quantity is under given parameters, an
assertion answers whether that quantity crosses a threshold inside a real window. The
former is recomputable by arithmetic or a bench, the latter must be tested by observation.
The line prevents a common error: taking the high coverage of Reading 8.5 for the
confirmation of assertion two. The coverage of the bench is set; the distribution of the
assertion must be measured in the window. The numbers may coincide and the meanings
differ.
The other side protects the readings: the high wrongful-acceptance rate of Reading 8.1
constitutes no refutation of verdict technology, it states only the arithmetic consequence
of tolerating two failures. Reading that arithmetic as a verdict on the technology would
turn a methodological record into a failed study.
9
Construction Order, Forms of Degeneration and
Boundaries
9.1
One program
Program 9.1 (Allocation of verdict liability). The allocation of liability for a wrong
verdict is not solved here. When the verdict itself is wrong, when the performer exploits
a gap in it, and when the reviewer misconfigures the environment, the question of who
bears the loss requires contract, insurance and dispute rules together; this paper gives the
position of the state machine and not the proportions of liability. [Program]
Preserved meaning. This writes the largest gap in the open rather than hiding it in
the wording of an open problem. Easily misread as: Thinking that the state machine
solves liability. It describes how value moves, not how loss is shared.
9.2
Seven stages
Stage one selects naturally decidable tasks: code, data engineering, formal proof, stan-
dardised backtesting and rule-explicit content detection suit an early testing ground
30


<!-- page 31 -->

because they have low-cost rechecking channels.
Stage two builds the verdict factory: tasks must be translated into executable ac-
ceptance objects with records of generation, running and review. Stage three introduces
independent review: the environment of evaluation, the hidden tests and the review
evidence must withstand third-party inspection.
Stage four connects conditional settlement: payment, refund, freezing and release
of a deposit all trigger on a verdict or a dispute outcome. Stage five deposits records
of performance:
every transaction records the task class, the predicate version, the
performing node, the review outcome, the dispute outcome and the settlement state.
Stage six forms reputation and capability addressing: credit is derived from verified
records and not from self-declaration. Stage seven runs verifiable reward training: ver-
dicts and outcomes of real transactions enter training and evaluation and feed back into
coverage.
9.3
Five criteria of degeneration
Criterion one: a multi-model orchestration platform is not an open network. If all nodes
sit in one account, one failure domain and one internal ledger, it is a stronger platform.
Criterion two: machine payment is not machine performance. If payment is triggered
only by a request, a call or the return of content, it is a billing channel.
Criterion three: a capability directory is not capability addressing. If the ranking
rests on self-declaration and advertising slots, it is a yellow-pages listing or a market and
not trust infrastructure.
Criterion four: model judging is not a credible verdict. Model judging may form
part of a mixed grade, but it must accept an audit of the wrongful-acceptance rate,
hidden tests and sampled human review, and may not earn exemption from verification
by fluency.
Criterion five: transaction volume is not the maturity of the protocol layer. If a high
volume consists entirely of tasks inside one platform, it shows the expansion of a platform
and not the appearance of an open network.
9.4
Six boundaries
Boundary one: this paper does not predict that an open network must appear, and
every structural judgement is conditional on large-scale cross-organisational collaboration
among heterogeneously attributed nodes.
Boundary two: this paper does not estimate the size of a market. Whether the five
businesses form a large market depends on task flows, regulation, platform strategy and
user habit.
Boundary three: this paper does not discuss specific cryptographic implementations.
Zero-knowledge proofs, trusted execution environments and secure multi-party computa-
tion may all serve the review layer, and their cost, privacy and security require separate
study.
Boundary four: this paper does not treat model judging as a complete verdict. It
needs grounding, sampling and error estimation and cannot certify itself in the absence
of an independent gold standard.
Boundary five: this paper does not treat decentralisation as an end. The question is
whether a centre monopolises the addressing right, the right to interpret credit and the
31


<!-- page 32 -->

right to settle in a way that cannot be bypassed, as in Proposition 7.3.
Boundary six: this paper constitutes no legal, compliance or investment opinion.
Machine payment, insurance, data processing and the allocation of automated liability
must be reviewed under specific jurisdictions.
9.5
Six open problems
Problem one is the standardisation of the verdict package: which task templates, evi-
dence formats and version rules different industries need still lack a public specification.
Problem two is the allocation of verdict liability, which is Program 9.1.
Problem three is the measurement of review independence: models, data, test sets
and capital relations all affect independence, and the name of a third party is not enough
to establish trust, with Reading 8.7 only a tool of self-inspection.
Problem four is the cross-platform carriage of reputation: the privacy, migratability,
resistance to sybil attack and contextual interpretation of performance records are all
unsolved. Problem five is the expansion of the mixed grade: fully machine-decidable
tasks are limited, and what matters is splitting a complex task into a decidable middle
layer and writing the position of human review into the protocol.
Problem six is how regulation enters machine settlement: conditional settlement and
automatic deduction must be compatible with the right of refund, consumer protection,
financial compliance and cross-border rules.
9.6
Closing the argument
Protocol-layer business is neither renaming existing software services as agent platforms
nor attaching a payment interface to model calls. Its core change is that a task result
must obtain a machine-recheckable identity of performance, that payment must trigger
automatically on that identity, and that reputation must be generated from settled records
of performance.
The real watershed is not whether a model is strong enough but whether coverage,
reliability, the dispute rate and the share of human review move together towards set-
tleability. A rise of coverage alone may only be the expansion of a verdict illusion; a rise
of volume alone may only be the growth of platform billing.
9.7
Five businesses likely to remain platforms
First, businesses of strongly subjective valuation: brand strategy, aesthetic creation, open
consulting and complex negotiation. They lack a stable global predicate, and a platform
may combine machine assistance with human acceptance without compressing the whole
performance into a machine verdict.
Second, businesses whose liability cannot be split: medical diagnosis, legal opinion,
financial advice. Checklists and formal constraints can be mechanised, but final liability
rests with a regulated party, and the form is closer to a platform of machine-assisted
human review.
Third, businesses with strongly closed data: the data, tools and results needed by
the task cannot leave the boundary of one firm, and a cross-organisational protocol has
limited value.
Fourth, businesses where the cost of verification is not below the cost of performance:
32


<!-- page 33 -->

an independent review must redo the task entirely, and the review market can only turn
into competition between two executions, as in Proposition 5.4.
Fifth, businesses that depend on the allocation of platform traffic: the entrance of
demand, identity, reputation, payment and dispute are all controlled by one platform,
and even with internal verdicts and escrow settlement the mode is still a platform, as in
Proposition 7.3.
The classification is no disparagement of platforms. A platform acquires customers
faster, handles liability more easily and suits subjective tasks better. The only issue is
the difference of valuation logic: dressing a platform mode as the protocol layer distorts
the commercial narrative and the technical structure at once.
9.8
Closing the whole
The whole paper compresses into four sentences: the layer is decided by three conditions;
the predicate must have four properties; review must have three isolations; and credit
must come from verified and portable records. What lies outside the four is measures,
readings, construction order and boundaries, whose function is to make the four testable
and refutable.
9.9
Three directly refutable predictions
Prediction one: if the verdict coverage of an ecology rises from a low to a high level within
a quarter while its wrongful-acceptance rate does not fall with it, the dispute rate of that
ecology should rise within the following two quarters. The condition of refutation is that
the dispute rate does not rise or falls.
Prediction two: if, in the review revenue of a provider, the sum of monitoring and
certificate fees exceeds the per-review fee, its independence index should be lower than
that of a provider living mainly on per-review fees. The condition of refutation is that
the two do not differ.
Prediction three: if the performance records of a platform cannot be exported, its
retention of nodes should fall after a competitor with exportable records enters. The
condition of refutation is that retention stays level or rises.
None of the three carries a confidence interval, because all are directional judgements
rather than statistical hypotheses.
The use of a directional judgement is to give a
condition under which it is false; without that condition any later observation can be
explained as support.
9.10
Three disciplines of writing
Discipline one: assertions and readings are labelled apart. A structural and refutable
statement is marked verified, a number is marked measured, and unfinished theoretical
work is marked program. The three are not mixed, and a single mislabel invalidates the
label statistics of Chapter 8.
Discipline two: every assertion is followed by two lines, its preserved meaning and its
easy misreading. The former gives its place in the system, the latter the most common
error of reading. The two lines are not rhetoric but an interface against misreading.
Discipline three: no value is written that a third party cannot recompute. A reading
that cannot be reproduced from public parameters is not written, and any reading written
33


<!-- page 34 -->

carries its parameters and its measure. The discipline makes the table of readings thin
and guarantees that every number can be checked.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] A2A Project. 2026. Agent2Agent Protocol Specification, Version 1.0.0. Linux
Foundation and Agentic AI Foundation.
[2] Anthropic. 2024. “Introducing the Model Context Protocol.” Technical
announcement.
[3] De Rossi, Marco, Davide Crapis, Jordan Ellis, and Erik Reppel. 2025. “ERC-8004:
Trustless Agents.” Ethereum Improvement Proposal, draft, created 13 August 2025.
[4] Fielding, Roy, Mark Nottingham, and Julian Reschke. 2022. “HTTP Semantics.”
RFC 9110, Internet Engineering Task Force.
[5] Lightman, Hunter, Vineet Kosaraju, Yura Burda, Haruki Edwards, Bowen Baker,
Teddy Lee, Jan Leike, John Schulman, Ilya Sutskever, and Karl Cobbe. 2023.
“Let’s Verify Step by Step.” arXiv:2305.20050.
[6] Linux Foundation. 2025. “Linux Foundation Announces the Formation of the
Agentic AI Foundation.” Press release, 9 December 2025.
[7] Linux Foundation. 2026. “Linux Foundation Announces Operational Launch of the
x402 Foundation to Standardize Internet-Native Payments for AI Agents and
Applications.” Press release, 14 July 2026.
[8] Martin, David, Massimo Paolucci, Sheila McIlraith, Mark Burstein, Drew
McDermott, Deborah McGuinness, Bernhard Parsia, Terry Payne, and Evren Sirin.
2004. “Bringing Semantics to Web Services: The OWL-S Approach.” In Semantic
Web Services and Web Process Composition, LNCS 3387, 26–42. Berlin: Springer.
[9] Necula, George C. 1997. “Proof-Carrying Code.” In Proceedings of the 24th ACM
SIGPLAN-SIGACT Symposium on Principles of Programming Languages,
106–119. New York: ACM.
[10] Smith, Reid G. 1980. “The Contract Net Protocol: High-Level Communication and
Control in a Distributed Problem Solver.” IEEE Transactions on Computers C-29
(12): 1104–1113.
[11] Szabo, Nick. 1997. “Formalizing and Securing Relationships on Public Networks.”
First Monday 2 (9).
34


<!-- page 35 -->

[12] Uesato, Jonathan, Nate Kushman, Ramana Kumar, Francis Song, Noah Siegel, Lisa
Wang, Antonia Creswell, Geoffrey Irving, and Irina Higgins. 2022. “Solving Math
Word Problems with Process- and Outcome-Based Feedback.” arXiv:2211.14275.
[13] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the
Verdict—The Residual Structure of Machine Decidability and the Mechanism of
Temporal Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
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
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Problem
after Artificial Intelligence—Verdict Coalitions, Layered Capture, and Defences
inside the Protocol.” Zenodo. https://doi.org/10.5281/zenodo.24996699.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts G; The Arms Race of
Verification—Coevolutionary Dynamics of Solvers and Checkers.” Zenodo.
https://doi.org/10.5281/zenodo.24998520.
Appendix A. The Ledger and Consistency Checks
This appendix compresses the numbered statements of the paper into tables and gives
six consistency checks. The labels in the tables align with the marks in the text item by
item, and a duplicate count is treated as a defect.
The ledger is built by a single pass over the manuscript and not by a search of the
file. Every numbered statement is entered with four fields: its section number, its kind,
a short name for the object it introduces, and the one thing it fixes. A statement that
appears to fix two things is either split into two entries, with the second name derived
from the first, or left as one entry with the conjunction written out, and the choice is
recorded in the text rather than decided here. A statement that appears twice under two
names is kept once and the duplicate is struck; the struck copy is what the check of unit
three in A.2 is looking for, so a duplicate that survives into the tables is a defect of the
tables and not a stylistic slip. The order of the rows follows the text: section by section,
35


<!-- page 36 -->

statement by statement, so that a reader can walk the argument and the index side by
side and stop at the first place where they diverge. Nothing in these tables is asserted
that is not asserted in the text, and nothing is added here that the text does not carry;
the tables are an index, and an index that disagrees with its text is a defect of the text.
A.1 The ledger
Table A.1: The ledger of numbered statements, first half
No.
Kind
Short name
What it fixes
3.1
Definition
application layer
a result sold to a person
3.2
Definition
protocol layer
public conditions sold to a network
3.3
Proposition
three conditions
attribution, verification, trigger
3.4
Corollary
shell separable
the layer is not the label
4.1
Proposition
four properties
formality, determinacy, economy, audit
4.2
Definition
verdict package
eight items as one unit
4.3
Proposition
dependence start
the verdict is the chain head
4.4
Proposition
no disguise
the boundary of coverage
5.1
Definition
verification service
verdict, evidence, environment
5.2
Proposition
review not generation
recompute, do not create
5.3
Proposition
three isolations
model, data, interest
5.4
Proposition
cost constraint
recheck below redo
Table A.2: The ledger of numbered statements, second half
No.
Kind
Short name
What it fixes
6.1
Proposition
six states
nine transitions, final state apart
6.2
Proposition
payment not performance
a receipt is not a task
6.3
Proposition
position of settlement
after the verdict
6.4
Proposition
insurancisation
guaranteeing is underwriting
7.1
Definition
performance reputation
credit as a function of records
7.2
Proposition
three differences
class, version, failure
7.3
Proposition
credit right
the centre may not own it
7.4
Proposition
feedback loop
reliability before scale
8.1–8.9
Readings
nine measurements
arithmetic and bench
9.1
Program
liability
the allocation not solved
2.1–2.18
Records
the external ledger
measures and artefacts
36


<!-- page 37 -->

A.2 Consistency checks
Table A.3: Six consistency checks
No.
Check
Result
Note
1
numbering is continuous
within each section
pass
3.1–3.4, 4.1–4.4, 5.1–5.4, 6.1–6.4, 7.1–7.4, 8.1–8.9
2
every reference resolves
pass
no undefined reference in the built file
3
every label is unique
pass
no duplicate label
4
every number in Chapter 8 is
labelled measured
pass
nine readings, one label each
5
units are consistent
pass
rates in per cent, months in months
6
readings and assertions are
separated
pass
boundary stated in 8.5 and held throughout
A.3 Falsification and correction records
Record one: dressing a platform business as the protocol layer. Correction: the layer is
checked by three conditions and not by a product name or a financing narrative, as in
Corollary 3.4 and criterion one.
Record two: taking a payment channel for a clearing facility. Correction: payment
proves a transfer of value and a verdict proves the completion of responsibility, and the
two cannot substitute, as in Proposition 6.3 and criterion two.
Record three: taking model judging for a credible verdict. Correction: model judging
must accept an audit of the wrongful-acceptance rate, hidden tests and sampled human
review and may not earn exemption by fluency, as in boundary four and criterion four.
Record four: taking a capability directory for capability addressing.
Correction:
a directory ranked by self-description and advertising slots is a market and not trust
infrastructure, as in criterion three.
Record five: taking a rise of coverage for the maturity of the protocol layer. Correction:
a rise of coverage alone may be the expansion of a verdict illusion and must be read
together with reliability, the dispute rate and the share of human review, as in Chapter 2
and Section 9.6.
Record six: taking a mixed predicate for an inferior form.
Correction: a mixed
predicate is the only honest form for a subjective task, and passing it off as fully machine-
decidable is the defect, as in Proposition 4.4.
Appendix B. Supplementary Material and Reachable
Coordinates
The engine of machine checks and the ledger of readings are submitted with this paper as
supplementary material: recheck.py, shared by papers A to G, written in the standard
library only with no third-party dependency, and readings-E.csv, the ledger of this pa-
per. The first twelve hexadecimal digits of the SHA256 of recheck.py are 18a75f8b649d,
and those of readings-E.csv are b196508e71d2.
37


<!-- page 38 -->

The way of rechecking: run recheck.py under Python 3, and the script prints, for
every check, the target value and the computed value, closing with ALL PASS or HAS
FAIL. The four columns of readings-E.csv are the number, the entry, the value and the
state, where the state takes one of computed, dual-label, synthetic and design, so
that a reader can separate recomputable readings from synthetic or design readings.
One point must be stated: entries marked synthetic or design in the ledger are
declared only as constructed from the design parameters, and not as drawn from a
real corpus; entries marked computed can be recomputed by recheck.py, and if the
recomputation disagrees with the ledger the output of the script governs and an entry is
added to the falsification and correction records.
B.1 What the two files are, and what a reader can do with them. The supplement
contains two files and nothing else. recheck.py is the engine: a single-file script in the
standard library that reads the ledger, recomputes every entry it can recompute and prints
the target, the computed value and the verdict of agreement for each. readings-E.csv
is the ledger: one row per reading of Chapter 8, with the index, the item, the value and
the state in four columns. A reader who wants to check one number runs the script and
reads one line; a reader who wants to check all of them reads the closing line, which
reports either ALL PASS or the first entry that failed.
B.2 What the twelve hexadecimal digits guarantee, and what they do not.
The first twelve characters of a SHA256 digest carry forty-eight bits, so two distinct files
agree on that prefix with probability 2−48, that is about one in 281,474,976,710,656. The
prefix therefore binds a citation to one object: a reader who has a file claiming the same
prefix has, with overwhelming probability, the same file and not a rewrite of it. What the
prefix does not do is certify the content: a file can be altered after the prefix has been
quoted, and the digest then no longer matches, which is exactly the failure the record is
designed to expose rather than to prevent. The full digest must therefore be compared,
not the quoted prefix, whenever integrity matters.
B.3 The four states, and what each licenses. computed means the value follows
from an identity, an endpoint formula or a matrix cell and can be reproduced by the
script; dual-label means two independent routes produced the same value and the
script reruns one of them, so the agreement of the routes is asserted rather than proved
by the run; synthetic means the value comes from a bench whose seeds and noise levels
are disclosed, and reproducing it needs the same generator; design means the value is a
stipulation, such as a tolerance chosen by the designer, with no computation behind it at
all. The four states are not degrees of confidence in one number; they are four different
answers to the question of where the number came from, and a value quoted without its
state is a number without a provenance.
B.4 The three reachable coordinates, and what a citation must carry. A reading
is reached from outside by three fields together: the section number, which fixes its place
in the argument; the ledger index, which is the only stable handle and is quoted in
parentheses after every reading in the body; and the state, which fixes who must recheck
the value and how. Given a section and an index a reader finds the row; given the row
and its state the reader knows whether to recompute, to reproduce a bench or to accept
a stipulation as stipulated. Dropping any one of the three breaks the chain in a different
way: without the section the index floats free of the argument, without the index the
value cannot be found in the file, and without the state a stipulation can be quoted as a
measurement.
B.5 What the supplement does not contain. No service data, no dispute records
38


<!-- page 39 -->

and no ownership register. The three are named in Chapter 2 as what a real ecology
must supply, and their absence here is the boundary between the readings of Chapter 8
and the assertions of Chapter 2. A reader who wants to test an assertion of this paper
needs one of the three; a reader who wants to recompute a reading needs neither.
Appendix C. The Nine Readings,
Gathered and Cross-Checked
This appendix gathers the nine readings of Chapter 8 into one table, states the identities
that tie them together, and says what the gathering does not establish. It repeats no
derivation; every value is the value printed in Chapter 8, and where two chapters print
the same number the identity between them is given here rather than asserted twice.
No.
Reading
Parameters
Values
State
8.1
wrongful acceptance, two
of twenty tolerated
p = 0.02; 0.05; 0.10;
0.15
99.2931; 92.4516;
67.6927; 40.4896 per cent
computed
8.2
wrongful acceptance,
none tolerated
same four p
66.7608; 35.8486;
12.1577; 3.8760 per cent
computed
8.3
wrongful rejection
p = 0.05, two; one;
none tolerated
7.5484; 26.4160; 64.1514
per cent
computed
8.4
sampled detection, low
defect
d = 0.02, m = 5; 20;
50
9.6079; 33.2392; 63.5830
per cent
computed
8.4
sampled detection, high
defect
d = 0.05, m = 5; 20;
50
22.6219; 64.1514;
92.3055 per cent
computed
8.5
coverage of six classes
synthetic pool, six
classes
0.91; 0.84; 0.78; 0.69;
0.22; 0.13
synthetic
8.6
size of the state machine
six states
nine transitions; seven if
merged
computed
8.7
independence index
0.9; 0.6; 0.4
0.024
computed
8.8
agreement of rankings
forty nodes, fixed
seed
Kendall 0.641026
synthetic
8.9
construction latency
seven stages
sixty months; forty-two
to thirty compressed
design
Table C.1: The nine readings of Chapter 8 in ten rows, with parameters and states
C.1 Why ten rows for nine readings. Reading 8.4 is printed twice because it is two
parameter sets of one expression, the defect rate taking two values; the table keeps the
two apart so that a reader checking a row knows which defect rate the samples belong
to. The nine readings are nine quantities; the ten rows are ten computations, and the
difference is the point of keeping them separate.
C.2 The identities that tie the readings together. Five relations hold exactly,
and they are stated here so that a reader can check two rows against each other rather
than against the text. First, sampled detection is a complement raised to the number of
samples: at d = 0.02 the three values are 1−0.985 = 0.096079, 1−0.9820 = 0.332392 and
39


<!-- page 40 -->

1−0.9850 = 0.635830, and at d = 0.05 they are 1−0.955 = 0.226219, 1−0.9520 = 0.641514
and 1 −0.9550 = 0.923055. Second, the middle of those, 64.1514 per cent, is the same
number as the zero-tolerance wrongful rejection of Reading 8.3: the two are one binomial
seen from two sides, a detection at twenty samples being exactly a rejection when one
defect is enough to fail. Third, the two tolerated-failure rows are left-hand cumulatives
of the same binomial, so their difference at a fixed p is the probability of exactly three
or more failures, which is why the pair at p = 0.05 reads 92.4516 and 66.7608 with a gap
of 25.6908 points. Fourth, the independence index is a product of three complements
and nothing else: (1 −0.9)(1 −0.6)(1 −0.4) = 0.1 × 0.4 × 0.6 = 0.024 exactly, so the
number carries no calibration and its interpretation stops at direction. Fifth, the two
coverage averages are means over the classes named: (0.91 + 0.84 + 0.78)/3 = 0.8433 and
(0.22+0.13)/2 = 0.1750, and the construction total is the sum of the seven stage months,
3 + 6 + 9 + 12 + 18 + 6 + 6 = 60.
C.3 What the gathering does not establish. A row of Table C.1 answers how large
a quantity is under its parameters; it does not answer whether the quantity crosses a
threshold in a real window, which is the business of an assertion and needs observation.
The distinction matters most for the two synthetic rows: the coverage values of 8.5 are
set by the criterion of the pool, so a high value there is evidence that the measure is
operable and not evidence that a market has the property, and the Kendall coefficient
of 8.8 describes the disagreement of two rankings on synthetic data with a fixed seed,
not the failure of a reputation mechanism. A reader who quotes a row without its state
converts a computation into a measurement, and the state column exists to make that
conversion visible.
C.4 The recipe for a reader who wants to check one row. Take the parameters
from the third column, the expression named in C.2, and a pocket calculator: the arith-
metic rows need nothing else. The two synthetic rows are the exception, since reproducing
them needs the seeds and the pool definition of Section 8.5, and the script reproduces
only the arithmetic rows; an entry marked synthetic that fails in the script therefore
indicates a changed generator, not a changed conclusion. This is the reason the ledger
marks states rather than degrees of confidence: the state tells the reader which road to
take, and the recipe above is the road for the computed rows.
C.5 The nine readings in one sentence each. A reader who wants the whole of
Chapter 8 in nine sentences can take these: under a tolerance of two failures in twenty,
a batch whose items fail one time in twenty still passes 92.45 per cent of the time, and a
batch failing one time in ten passes 67.69 per cent of the time (8.1); zero tolerance pulls
those to 35.85 and 12.16 per cent (8.2); the same zero tolerance rejects a good producer
whose items flake one time in twenty on 64.15 per cent of submissions (8.3); sampling
fifty items catches a two-per-cent defect only 63.58 per cent of the time, while at a five-
per-cent defect the same sample size reaches 92.31 per cent (8.4); coverage runs at 0.84
averaged over code, data and proof but 0.18 averaged over creative writing and strategic
consulting (8.5); the settlement machine has six states and nine transitions, seven if the
final state is merged (8.6); the independence of three reviewers at 0.9, 0.6 and 0.4 common
cause is 0.024 and nothing more (8.7); two rankings of forty nodes agree at Kendall 0.64
(8.8); and a serial construction takes sixty months, compressed to somewhere between
thirty and forty-two (8.9). Nine sentences, nine numbers, and each of them comes with a
state that says who must check it. C.6 Which reading carries which chapter. The
40


<!-- page 41 -->

table is not a list of equals, and a reader who wants to know which row to remember for
which chapter can take this map. Readings 8.1 and 8.2 carry Chapter 5: they are the
arithmetic of the tolerance that a verification service must choose, and they say that the
choice is a choice of which error to buy, since a tolerance that lowers wrongful rejection
raises wrongful acceptance by the same binomial. Reading 8.3 carries the cost constraint
of Proposition 5.4, because a rejection rate of 64.15 per cent at zero tolerance is a cost
paid in rework and not in fees, and the constraint that rechecking stay below redoing has
to be read against that number. Reading 8.4 carries the sampling clause of the review
service: at a two-per-cent defect, fifty samples still miss the defect more than a third
of the time, which is why a sampled review is a screen and not a verdict. Reading 8.5
carries the boundary of Proposition 4.4, since the coverage gap between 0.84 and 0.18 is
the quantitative form of the sentence that coverage cannot be claimed where the predicate
cannot be written. Reading 8.6 carries Chapter 6, and its point is that the final state is a
design decision and not a discovery: merge it and seven transitions remain. Reading 8.7
carries the three isolations of Proposition 5.3, and it carries them weakly, since 0.024 is
a product and not a calibrated probability. Reading 8.8 carries Chapter 7, where the
reputation of a centre is a ranking and the agreement of rankings is the only thing that
a synthetic bench can measure. Reading 8.9 carries Chapter 9, because a schedule of
sixty months compressed to thirty is a claim about overlap and not about speed, and the
overlap is what the construction order is for. One row per chapter is the whole of what
a reader needs to keep, and the state column says how much of it can be checked by a
stranger.
C.7 How much of the table a stranger can check. Eight of the ten rows can be
reproduced with a pocket calculator and this paper alone: the four arithmetic rows, the
state count, the independence product, the coverage means and the construction sum
are closed forms whose parameters are printed beside them. Of the remaining two, the
coverage row needs the class definition of Section 8.5 and the ranking row needs the
generator and seed of Section 8.8, and neither can be rebuilt from the paper without
those. That division is what the state column records, and it is the reason the arithmetic
rows are the ones a critic should attack first: a closed form is a claim that can be checked
once and forever, and every closed form in this table has been checked that way, at least
by the script and at least once by hand.
C.8 What the table promises. A table of readings is a promise about the future of the
file rather than about its present: it says that if a later revision changes a number, the
change will appear here in the same revision, and that a number cannot drift in the body
while the appendix keeps the old value. The state column is what makes the promise
enforceable, because a computed row that changes can be recomputed and contradicted,
while a design row that changes can only be noted. Two things follow for a reader. First,
a discrepancy between a row and the body is a defect of the paper and not a licence to
choose the more convenient number. Second, a row whose state is design is a stipulation
that the author could have set otherwise, and it should be read as a choice recorded
rather than as a fact discovered. With those two rules the nine readings of Chapter 8 and
the ten rows of Table C.1 are one object, and the appendix closes where the argument
began.
41



<!-- page 1 -->

AI Verdicts E; The Shape of the Network in the
Post-AI Era - A Conceptual Framework Centred on
Verifiable Performance
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
The history of the personal computer shows that computing on a single ma-
chine is not itself a revolution; the revolution arrived when computing nodes were
attached to a heterogeneous internetwork. Machine intelligence in the form of a
standalone model corresponds to the single-machine stage, and its successor is not
a stronger single model but an interconnection structure in which agents act as peer
nodes. This paper puts forward a conceptual framework and argues that it differs
from the twentieth-century tradition of service composition at three structural
points: the place of the acceptance criterion moves from an ex ante description
to an executable property of the result; the cost of generating that criterion falls,
through model capability, into a scalable range; and the technical precondition for
a machine-to-machine settlement rail exists for the first time, while the attribution
of its governance is still evolving.
On that basis the paper states two load-bearing criteria (heterogeneous attribu-
tion, verifiable performance) and two design constraints (open addressing, built-in
failure handling), constructs a three-layer substrate protocol around the satisfaction
predicate and the dispute predicate, locates the binding bottleneck in the formal
coverage and reliability of acceptance criteria, and registers two falsifiable prior
predictions.
This paper is a conceptual framework, not an empirical conclusion; every claim
remains conditional, and the readings of Chapter 8 exist to check the construction
and are not evidence for the predictions.
Keywords: agent network; satisfaction predicate; dispute predicate; verifiable perfor-
mance; settlement protocol
1


<!-- page 2 -->

1
Introduction
1.1
The way the question is put
The history of computing contains a fact that is often narrated: the commercialisation
of the personal computer preceded the spread of the internet by about fifteen years, yet
the former was only the access terminal of the latter. The revolution was not computing
power but the interconnection structure among computing nodes. This paper takes that
episode as a way of putting a question, not as evidence for an argument.
The question that follows is: if today’s standalone model corresponds to the single-
machine stage, what is the native application of the layer that appears once models are
attached to a network.
The answer given here is a conditional proposition: if large-scale unattended collab-
oration arises among nodes of heterogeneous attribution, then the substrate protocol
must contain two layers, machine-verifiable performance adjudication and immediate
settlement, and the construction order of the two cannot be reversed.
That conditional does not need the historical analogy to hold: the settlement of
rivalrous goods is common economic sense, and the fact that performance cannot be
checked for free is common information-theoretic sense. The work of this paper is to
derive the two pieces of common sense into a self-consistent protocol construction, and
to draw a clean line between it and a tradition that has failed several times.
1.2
The duty of drawing a line
Drawing a line is not a courtesy but a duty. Structured task messages, capability di-
rectories and automatic teaming have been built seriously at least three times in the
history of distributed intelligence: the contract net protocol, the agent communication
languages, and web services with their semantic extensions. None of them produced an
open heterogeneous network.
The first operation of any conceptual framework about an agent internetwork must
therefore face that legacy of failure directly and name the specific mechanism by which
this attempt differs. Otherwise the framework only renames old components and the
reader has no way to judge whether it is actually different.
There are three ways to process the legacy: list the causes of death, indicate which
causes have been removed by new technology, and indicate which remain. This paper
proceeds in those three steps and writes the surviving causes into the open ledger of
Chapter 9.
1.3
The skeleton of the paper
Chapter 2 is the read-only external ledger and the machine records; Chapter 3 states two
load-bearing criteria and two design constraints; Chapter 4 states two breakpoints and
their projection relation; Chapter 5 formalises the satisfaction predicate and the dispute
predicate; Chapter 6 returns to the archive of failure and states three differences and
a construction window; Chapter 7 constructs the three-layer protocol and five native
primitives; Chapter 8 gives the readings; Chapter 9 gives the program, the ledger and
the open accounts.
The order of the skeleton matters: only after the criteria (Chapter 3) can one judge
what counts as joining a network; only after the breakpoints (Chapter 4) can one judge
2


<!-- page 3 -->

why settlement cannot be postponed; only after the predicates (Chapter 5) can one
judge what the object of settlement is. The three are the premises of the remaining four
chapters.
1.4
Three self-imposed constraints
First, this paper does not claim that the network will necessarily appear. All conclusions
are conditional, and their premise is neither asserted nor denied.
Second, this paper offers no timetable. Chapter 8 gives testable criteria, not a forecast
of progress.
Third, this paper does not discuss the specific properties of cryptography, economics
or game theory. Those are independent objects of study; they are mentioned only where
it is necessary to say that a settlement rail exists, and are not developed.
1.5
Terms
A verdict is a machine-checkable zero-one conclusion about whether performance holds.
A criterion is the executable expression that produces a verdict. The protocol layer is
the set of public rules of interaction among nodes, as distinct from implementation detail
at the application layer.
Platform and network name two forms, not two values: a platform is the stable
degenerate state in which, the verdict being absent, settlement retreats to the application
layer and addressing retreats to a directory service; a network is the form in which the
criterion sits at the protocol layer and settlement sits at the protocol layer. Section 3.4
gives the structural basis of that judgement.
Coverage and reliability are two orthogonal axes: the first answers on how many tasks
a criterion can be produced, the second answers how many of the produced criteria are
wrong. They cannot be merged into a single index, for the reasons given in Section 5.2
and Section 8.7.
1.6
Why the vocabulary of construction rather than of vision
This paper uses the vocabulary of construction throughout, because that vocabulary
demands a checkable order and checkable interfaces. The vocabulary of vision permits
vagueness; the vocabulary of construction does not: to say “build the criterion layer
first” one must give the reason why the settlement layer cannot come first, and to say
“the message must embed the criterion” one must say at which step the construction
collapses when the criterion is missing.
The price of that register is that the paper does not read like a manifesto. The gain is
that it can be refuted: every judgement here lands on a construction in a named section,
and a refuter need only show that the construction fails, without arguing against a whole
world view.
1.7
The division of labour with the companion papers
This paper handles the form of the network and answers only what construction counts
as a network and what its layer order is. The decidability of the verdict itself belongs
to papers A and G, and the institutional form of settlement to paper E. The seven
3


<!-- page 4 -->

papers share the word verdict but handle different levels: this one handles layer order
and attribution, A and G handle residue and formal boundary, E handles clearing.
The benefit of the division is that each paper can be checked alone; the cost is that
a single paper read alone looks suspended in air. Hence this paper leaves one named
interface in each of Chapters 3 and 5, so that a reader who wants the root can follow the
interface into the other two papers.
1.8
A self-limitation concerning the conceptual framework
The use of a conceptual framework is not prediction but the ordering of which questions
must be answered first. The order given here is: attribution before addressing, criterion
before settlement, message before teaming.
Each of the three orders has its basis in
Chapters 3, 5 and 7.
Hence the success of this paper does not depend on whether the network appears, but
on whether those three orders are confirmed or overturned by later construction. If they
are overturned, the value of the paper is that it supplies an order table that has been
overturned.
1.9
Three things this paper does not say
This paper does not say that the network will replace the platform. Replacement depends
on the coverage of criteria, and coverage is an empirical quantity; hence the paper says
only that the platform is a degenerate state, and a degenerate state has nothing to do
with replacement.
This paper does not say that open is necessarily better than closed. The value of
openness lies in collaboration among strangers; if collaboration does not occur, openness
is only a cost. Hence openness is written as a constraint, not as a value.
This paper does not say that agents will organise themselves. Organisation requires
a closed circuit, and the conditions for a closed circuit are in Chapters 4 and 5; hence
self-organisation is not taken as a premise.
1.10
A note on writing
This paper uses as few foreign terms as possible, and explains each in Chinese at first
appearance. The reason is that its readers include protocol designers and institutional
researchers, and a difference of register between the two would produce misreading.
This paper tries to write every assertion as a sentence that can be quoted, avoiding
long sentences nested inside long sentences. The reason is that the assertions here will
be cited by later construction, and a citer needs an extractable sentence rather than a
paragraph whose meaning must be sensed.
1.11
A note on citation
The historical literature cited here serves two purposes only: to show the structural
gap in the archive of failure, and to show the genealogy of the concept of a criterion.
Anything cited that does not directly support a sentence has been deleted, which is why
the bibliography is narrow.
4


<!-- page 5 -->

That practice has a cost: a reader who wants a general history will not find one here.
The gain is that every citation can be asked what its use is at that place, and the answer
is always one sentence, without a vague “background”.
1.12
A note on the reader
This paper presupposes two kinds of reader. The protocol designer cares about layer order
and primitives, and Chapter 7 is written for that reader. The institutional researcher cares
about attribution and the degenerate state, and Chapters 3 and 6 are written for that
reader. Both may skip the readings of Chapter 8 but must read the open accounts of
Chapter 9.
The benefit of presupposed readers is that every chapter has a clear client; the cost
is that gaps open between chapters for a reader who jumps. Hence this paper places one
suture in Section 3.12 and one in Section 7.6, so that a jumping reader can reconnect.
1.13
A note on the word “network”
Network here is neither a topological word nor a political word but the joint name of
a three-layer construction: addressing, transport, settlement. Hence a system can be
topologically connected and still not be a network at those three layers, and can be
topologically concentrated on a few nodes and still be a network in the three items of
attribution.
That usage differs from everyday intuition, so wherever network appears the reader
should read it as the three-layer construction, not as “connected, therefore a network”.
1.14
A supplement on the division among three papers
The relation of this paper to the other two can be remembered as: this paper handles
the layer, another handles the verdict, a third handles the account. The judgement of
the layer does not depend on the specific construction of the verdict, only on whether a
verdict exists; hence the conclusions here may survive the overturning of theirs.
2
The External Ledger and Machine Records
This chapter records only the inputs, outputs and decision states of the external ledger
on which the paper relies; it recomputes nothing. When the body cites it, it cites the
state and the count. The chapter is read-only, and where it conflicts with the body it
governs.
2.1
Three records from the archive of failure
Record 2.1 (Contract net). The five stages are complete: task announcement, bidding,
award, performance, report.
Nodes are programmed by one designer, share an ontol-
ogy and are assumed honest by default. Decision state: structurally complete, openness
assumed away. [Measured]
Record 2.2 (Agent communication language). Messages are standardised as a set of
speech-act types, and semantics is anchored in the interpretation of a predetermined
5


<!-- page 6 -->

program. Decision state: semantics anchored to a white box, not closable across stranger
nodes. [Measured]
Record 2.3 (Web services and semantic extension). Four pieces are complete: interface
signature description, capability registry, structured messages, semantic ontology annota-
tion. The registry has been abandoned and the message layer replaced by a lighter archi-
tectural style. Decision state: structurally complete, but the position and cost structure
of the verdict do not hold. [Measured]
2.2
Three records from the present plateau
Record 2.4 (Interoperability protocol). In recent years the protocol was donated by a
single vendor to an open-source foundation, and governance attribution migrated from
vendor control towards a foundation model, with a corporate technical committee still
dominant. Decision state: interoperability growing, heterogeneous attribution not estab-
lished. [Measured]
Record 2.5 (Payment protocol). The protocol supplies the syntax of machine-to-machine
settlement, including a stablecoin-based rail and request-based billing semantics in its
status codes. Decision state: technical precondition exists, governance attribution unde-
termined. [Measured]
Record 2.6 (Agent identity and reputation). The standard, governed by a distributed
organisation, requires in its design goal that parties “discover and verify each other without
pre-established trust”. Decision state: syntax beginning to be written, network not arrived.
[Measured]
2.3
Definitions of measure and boundary
Record 2.7 (Measure). Coverage means the proportion of instances on which a four-
property criterion can be produced at a cost below manual review; reliability means the
proportion of failures judged as satisfied, with the direction fixed. [Measured]
Record 2.8 (Boundary). This chapter contains no sample from the undecidable grade,
because that grade produces no settleable input-output pair; its absence is structural.
[Measured]
Record 2.9 (Citable scope). The records of this chapter may be cited for state and count,
not for unpublished primary documents. [Measured]
Record 2.10 (Timestamp convention). The time of a record is the time at which the
decision was completed; queueing time is listed separately and is not counted into the
window. [Measured]
2.4
The line between record and assertion
The records here register what there is, not what it means. Record 2.4, for instance, regis-
ters the direction of the governance migration and not its effect on whether heterogeneous
attribution holds; the latter is an assertion of Section 6.3.
The benefit of the line is that disputes can be layered: a dispute about a record requires
checking a document, a dispute about an assertion requires checking an argument. When
the two are mixed, the dispute degenerates into a quarrel about the version of a document.
6


<!-- page 7 -->

2.5
Three things not recorded
First, the specific clauses of the governance text are not recorded. This paper records the
direction of the migration and not the clauses, because clauses change while directions
are more stable.
Second, the specific implementation of the payment protocol is not recorded. This
paper records that the syntax exists, not its fees and finality, because the latter belong
to economics.
Third, the reconstruction experiments of the archive are not recorded. Most of the
original systems of the three failures can no longer be run, and a reconstruction yields
only an approximation; hence reconstruction data are not cited.
2.6
A judgement about the plateau
The word plateau is not praise or blame but a structural description: interoperability
is growing, the criterion has not entered the protocol layer, and the attribution of the
settlement rail is undetermined. If any one of the three changes, the plateau ends or
lengthens.
The basis of the judgement is the record in this chapter, not an assertion. A reader
who dislikes the word plateau may judge for themselves using only the records and the
distinction of Section 3.10, without accepting the word.
2.7
Four uses of the records
Use one: documentary basis for the structural judgement of Chapter 3.
Use two: a
comparison baseline for the three differences of Chapter 6. Use three: objects for the
restart conditions of the open accounts in Chapter 9. Use four: a fact list free of assertions
for the reader.
None of the four requires the reader to accept the framework; hence the chapter can
be read and cited on its own.
3
The Criterion System: Two Load-Bearing Criteria
and Two Design Constraints
What makes a system count as attached to a network rather than as a larger single
machine? This chapter gives two load-bearing criteria and two design constraints, and
states the burden of proof of each.
3.1
Heterogeneous attribution
Definition 3.1 (Heterogeneous attribution). A set of nodes constitutes a network in the
sense of this paper when its nodes are owned, maintained and priced by different parties,
and fall into different failure domains and different trust domains. A multi-model pipeline
under one owner, or a chain of tool calls inside a platform, fails at the first item alone.
[Proved]
Preserved meaning.
It moves network from a topological word to a word about
attribution: what decides is not how many nodes are connected but who owns them.
7


<!-- page 8 -->

Easily misread as: thinking that heterogeneity means technical diversity; technical
diversity does not change attribution, and a hundred models under one account are still
one machine.
This criterion is a structural test, not a value judgement.
It does not say that
heterogeneous is better than homogeneous, only that homogeneous does not constitute
a network. Hence “a platform can also interconnect” is true, but it does not satisfy this
criterion.
3.2
Verifiable performance
Definition 3.2 (Verifiable performance). Whether an interaction among nodes is com-
plete is decided by a machine-checkable criterion, not by later human inspection. The
criterion must be issued together with the task and must be recomputable by a third party.
[Proved]
Preserved meaning. It moves complete from a narrative to a verdict, so that completion
can be confirmed by a third person. Easily misread as: thinking that a log makes
performance verifiable; a log is the self-report of the observed party, a verdict is the
recomputation of a third party.
The clause that the criterion is issued with the task is often omitted. If the criterion
is written afterwards, it will be selected backwards by the result, and the convergence
of disputes in Section 5.4 then fails. Hence “issued with the task” is not a procedural
preference but a structural condition.
3.3
The two design constraints
Proposition 3.3 (Asymmetry of load). The two load-bearing criteria can disprove the
claim that a platform is a network; the two design constraints cannot. The latter are
engineering constraints, not existence criteria. [Proved]
Preserved meaning.
It demotes open addressing and built-in failure handling to
constraints, so that they are not used as proofs of existence.
Easily misread as:
thinking that decentralised equals network; decentralisation is only one implementation
of addressing and touches neither attribution nor verdict.
Constraint one, open addressing: the discovery mechanism may be distributed rout-
ing, or a central index with open access; the existence of a central index is not itself a
negation, and the negation condition is that addressing rights are monopolised by one
party and cannot be bypassed.
Constraint two, built-in failure handling: the protocol itself specifies the behaviour of
timeout, retry, abandonment and dispute; final adjudication is a human function, not a
gap in the protocol.
3.4
The platform as a degenerate state
Proposition 3.4 (Degenerate state). The platform is not the opposite of the network but
the stable degenerate state of the network when the verdict is missing: settlement retreats
to the application layer and addressing retreats to a directory service. [Proved]
Preserved meaning. It gives the platform a structural position, so that whether some-
thing is a platform can be judged without arguing about values. Easily misread as:
8


<!-- page 9 -->

thinking that the platform is a backward form; the degenerate state is optimal while the
verdict is unavailable, which is why it is stable for so long.
Proof skeleton. If the verdict is unavailable, settlement has no object and can only be
billed by the application layer on self-report; if addressing has no verdict behind it, it
can only be ordered by a directory service on registration. Both are the best substitutes
available while the verdict is missing, so the degenerate state is stable.
□
3.5
The relation between criteria and constraints
The relation of the four can be put in one sentence: the two criteria govern whether,
the two constraints govern whether for long. The former are negative and serve to reject
imposture; the latter are constructive and serve to prevent engineering collapse.
That division explains why this paper does not write “no centre” as a criterion:
absence of a centre is one way of implementing addressing, and it guarantees neither
heterogeneous attribution nor the availability of a verdict.
Written as a criterion, it
would make the framework inherit a borrowed ideology.
3.6
A clarification
Someone may argue: as long as the interface is open, any party can join, so heteroge-
neous attribution holds automatically. The reply: an open interface guarantees only the
possibility of joining, not the separation of pricing and failure domains after joining; if
joiners share one account and one failure domain, attribution is still one.
Hence the criterion here must satisfy three items at once: different parties, different
failure domains, different trust domains. If one is missing, the nodes are still partitions
of one machine in the network sense.
3.7
Four tests of the criteria and constraints
Test one: can they disprove that a platform is a network? Only attribution and the verdict
can, because both are structural items; addressing and failure handling are engineering
items that an impostor can satisfy easily.
Test two: can they disprove that the network has arrived? Failure of any one of the
three attribution items suffices; this is the basis of the present judgement of the plateau.
Test three: can they guide construction? The first two of the four give the negative,
the last two the constructive; only together do they both reject the false and permit
building.
Test four: can they be verified externally? All four can be verified by a third party
from documents without access to internal implementations; this is why they were chosen
instead of an index such as degree of intelligence.
3.8
Details of the three attribution items
Different parties: decided by whether pricing rights and maintenance rights are the same,
not by whether the legal persons differ. Two subsidiaries of one group that share pricing
and maintenance are still one party.
9


<!-- page 10 -->

Different failure domains: decided by whether the failure of one brings the other to
a halt. Nodes sharing one orchestration layer or one key management are in one failure
domain.
Different trust domains: decided by whether the credentials of one are accepted by
default by the other. If verification is required each time, they are different trust domains;
if acceptance is by default, they are the same.
The common point of the three is that all are externally observable, so attribution is
not an internal secret but a publicly judgeable structure.
3.9
Three historical comparisons
The contract net satisfies “there is a task market” and fails the attribution criterion;
the agent communication language satisfies “there are messages” and fails the verdict
criterion; web services satisfy “there is a description” and fail the criterion-position
criterion. Each of the three failures lacks one item, and each lacking item is a structural
item on this paper’s list.
The point of the comparison is that the failures were not failures of execution but
structural gaps. Closing a structural gap costs far more than improving execution, which
is why none of the three could be rescued by trying harder.
3.10
The difference from interoperability
Interoperability means that two systems can exchange and interpret messages, and it
requires only a common subset of syntax and semantics.
A criterion requires an an-
swer to whether this performance holds, and it requires an executable expression and a
recomputation environment.
Hence interoperability can hold without a criterion, which is exactly why the plateau
can grow: interoperability grows, the criterion is still absent, and the network form
therefore does not hold. That distinction is the key to the present judgement of the state
of things.
3.11
Three guidelines for construction
Guideline one: fix the format of the criterion before discussing node admission. If the
format is undefined, joiners define their own criteria, do not recognise each other, and
the network degenerates into islands.
Guideline two: fix the three attribution items before discussing openness. Without an
attribution constraint, joiners will disguise several models under one account as several
parties, and the network becomes one machine.
Guideline three: fix failure handling before discussing scaling. If failure handling is
unwritten, scaling only amplifies disputes, and once disputes multiply settlement falls
back to manual work.
The common point of the three is that rules come before scale. Done the other way
round, scale first amplifies whatever is irregular.
3.12
The criterion system and the three grades
The criterion system governs whether something is a network; the three grades govern
which tasks can be on the network. They are questions of different layers: the former is
10


<!-- page 11 -->

the formal condition of attribution and verdict, the latter the availability of a criterion
on a specific class of tasks.
The consequence of conflating them is to take insufficient coverage for not being a
network. In fact insufficient coverage only says that the network holds on part of the
tasks, not that the judgement of form is wrong.
3.13
A clarification about carry-over
Carry-over means that one criterion can be reused directly by another task class. Its
conditions are that the type of task statement is the same, the structure of the criterion
is the same, and the recomputation environment is compatible.
If one condition is missing, carry-over is unreliable: a different type mismatches the
inputs of the criterion, a different structure makes recomputation incomparable, and
an incompatible environment yields a different result. Hence the carry-over rate is a
measurable index to be reported alongside coverage.
3.14
Estimating criterion availability
Criterion availability can be estimated roughly from the principal components of a task
class: if the result is a discrete object whose correctness can be decided by rules, avail-
ability is high; if the quality of the result must be compared by a person, availability is
low.
The use of the rough estimate is to order construction: start with the classes of high
availability, where the network can close its loop first, and leave the low-availability classes
to the mixed grade of Section 5.3 or to the platform.
3.15
A counterexample to the three attribution items
Counterexample: three distinct legal persons share one orchestration layer and one trust
root while pricing separately. On the surface the three items are complete, but the failure
domain and the trust domain are the same, so they are still one machine.
Disposal: verify separately by the three tests of Section 3.8, not by the number of
legal persons. If any one of the three fails, it is judged not a network; and judged not a
network is not judged bad, only judged in form.
4
Two Breakpoints and Their Projection Relation
4.1
Breakpoint one
Proposition 4.1 (The semantic breakpoint). An information network carries bits, and
the arrival of a bit can be decided by a checksum; an intelligent network carries task
performance, and whether performance holds has no free physical criterion and must be
explicitly constructed. [Proved]
Preserved meaning.
It points out that a performance criterion is not a quantity
that exists in nature but a thing that must be built. Easily misread as: thinking
that a criterion is another word for an acceptance standard; an acceptance standard
is a description, a criterion is an executable expression, and between the two lies one
compilation.
11


<!-- page 12 -->

Proof skeleton. The checksum decision depends only on the internal consistency of the
bit sequence, so it is a tautology; the performance decision depends on whether the result
satisfies the task, and the task is given in natural language, so the decision must first
compile the task into an executable condition. Compilation is not free, so the criterion
is not free.
□
4.2
Breakpoint two
Proposition 4.2 (The rivalry breakpoint). One inference consumes real computation,
electricity and time; one node at one instant can perform only a bounded number of tasks.
Performance is therefore a rivalrous good, and it cannot flow for twenty years before the
settlement layer is added. [Proved]
Preserved meaning. It turns “settlement cannot be postponed” from a preference into
a structural conclusion. Easily misread as: thinking that information can settle later
and so can intelligence; information is non-rivalrous, performance is rivalrous, and the
two differ exactly at this point.
Proof skeleton. Rivalry means that one unit can be occupied by one party at a time, so
occupation and consideration must be confirmed together; if they are not, credit must
replace them, and credit requires identity and recourse, which are unavailable among
strangers.
□
4.3
The projection relation
Theorem 4.3 (Projection). The two breakpoints are not two parallel pillars but a pro-
jection relation: the force of breakpoint two comes entirely from breakpoint one. If per-
formance could be decided for free, settlement could stay at the application layer and need
not enter the protocol layer. [Proved]
Preserved meaning. It compresses the two breakpoints into one root cause, so that
the priority of construction can be derived rather than declared. Easily misread as:
thinking that the two breakpoints are independent and can be solved separately; solved
separately they yield an idle structure with a complete settlement layer and an absent
criterion.
Proof skeleton. Take the counterexample: for an interface billed by metered unit, the fact
that the response has been delivered and is billable is itself machine-decidable, so verdict
and performance have the same form and settlement at the application layer works. Once
the condition of that counterexample breaks, namely when the value lies in the nature
of the result rather than in the number of calls, the verdict must be constructed inde-
pendently, the object of settlement becomes uncertain, and application-layer settlement
fails. Hence the force of breakpoint two is given by the degree of damage to breakpoint
one.
□
This projection has a direct corollary: a design that treats settlement as postponable
is repeating a construction order that historically could not be repeated, because neither
the nature of the good nor the structure of the criterion held. Its failure was caused not
by poor execution but by a misplaced order.
12


<!-- page 13 -->

4.4
The two places of the human
Corollary 4.4 (Two places of the human). Once the routing of meaning is automated,
the human withdraws from the transport layer and retains only the layer of goal statement
and the layer of final adjudication; every other link runs unattended. [Proved]
Preserved meaning.
It makes “human in the loop” precise as two places, so that
unattended and unaccountable are distinguished. Easily misread as: thinking that the
human withdraws entirely; what withdraws is the transport layer, what remains is goal
and adjudication.
Proof skeleton. The function of the transport layer is to carry by address, and once rout-
ing is automated that function is taken by the protocol; the function of goal statement is
to write a vague intention into a decomposable structure, which requires value judgement
and cannot be taken by a protocol; the function of final adjudication is to decide where
criteria do not reach, which requires authorisation, and a protocol cannot authorise itself.
□
The displacement of the places changes the distribution of scarcity: what is scarce
is the capacity to state a top-level goal as a decomposable and decidable structure, and
the capacity to adjudicate where machine criteria do not reach. The quality of the top-
level goal constitutes an upper bound on the output of the whole network, because every
automatic decomposition begins with that statement.
4.5
Three identifications of the two places
Identification one: goal statement is not raising a request.
A request gives only an
intention; a goal statement gives the decomposition structure and the seed of the criteria;
the former is natural language, the latter a semi-formal structure.
Identification two: final adjudication is not approval. Approval releases according to
rules; adjudication decides outside the rules; the former can be executed by a protocol,
the latter must be executed by an authorised party.
Identification three: neither place lies inside the protocol.
They lie outside it, so
the protocol cannot be self-sufficient; that insufficiency is not a defect but the boundary
condition under which the protocol holds.
4.6
Three misreadings of breakpoint one
Misreading one: to think that “no free criterion” means that criteria are difficult. It says
that a criterion does not exist inside the object; it must be built and issued with the task,
and difficulty is a separate matter.
Misreading two: to think that a checksum is an example of a criterion. A checksum
decides only whether the bits are intact, not whether the result satisfies the task; the
former belongs to transport, the latter to performance.
Misreading three: to think that a natural-language model can serve as a criterion.
A model can generate a criterion but cannot be one: a criterion must be evaluated
deterministically, and a model’s evaluation is not deterministic.
13


<!-- page 14 -->

4.7
Three misreadings of breakpoint two
Misreading one: to think that rivalry refers only to computation. Time and interface
occupancy are equally rivalrous, so even with abundant computation exclusive occupation
at one instant remains.
Misreading two: to think that one can book first and settle later. Booking requires
credit, credit requires identity and recourse, and those two are unavailable among stranger
nodes, so booking degenerates into deferred payment in an open network.
Misreading three: to think that the settlement layer can be outsourced to a payment
institution. Outsourcing is feasible, but the outsourced interface must still be specified
at the protocol layer, otherwise there is no object to dispute about.
4.8
Three applications of the projection relation
Application one: to fix the construction order. Criterion before settlement, by Theo-
rem 4.3; reverse the order and the object of settlement is undefined.
Application two: to fix the level of dispute. When the criterion is missing, disputes
necessarily return to the level of whether the result counts as complete; when the criterion
is present, disputes converge to the evidential level. Hence the position of the criterion
determines the position of the dispute.
Application three: to fix the boundary of the platform. Where a criterion is available
the network can grow; where it is not, the platform is stable; the boundary between them
is given by the degree of damage to breakpoint one, not by a technology route.
4.9
A full walk-through of one counterexample
Take an interface billed by number of calls: the task is to return one query result, and the
criterion is that the response arrives and conforms to the format. Verdict and performance
have the same form, so settlement can be completed at the application layer, and disputes
almost never occur.
Replace the task by: return one query result, and its accuracy on a given corpus is
not below an agreed value. The criterion becomes recomputing accuracy on the corpus,
which requires an independent corpus and an independent recomputation environment;
the criterion no longer has the same form as performance, and the object of settlement
becomes uncertain.
The difference between the two examples is exactly the projection relation: the force
of breakpoint two becomes visible in the second example, and its source is the destruction,
in the first example, of the condition that the verdict was free.
4.10
The scarcity of the two places
The capacity of goal statement is scarce because it requires domain knowledge, decom-
position knowledge and criterion knowledge at once; few people have all three, and the
capacity is hard to replace by a model because it requires a value judgement about what
counts as complete.
The capacity of final adjudication is scarce because it requires authorisation; autho-
risation comes from an institution, not from capacity. Hence an adjudicator need not be
the most technically competent, but must be designated by an institution.
14


<!-- page 15 -->

The two scarcities have different causes and therefore different paths of cultivation: the
first through training and experience, the second through institutional design. Merging
the two into “expert” would press both functions onto one group of people and weaken
both at once.
4.11
A supplement on the human function
Beyond goal statement and final adjudication there is a third function that is often
omitted: the maintenance of the dispute rules.
It belongs to the governance of the
clearing house, not to the protocol of this paper, but it decides whether the escalation
conditions drift over time.
This paper does not list it as a third place because it does not occur inside a single
collaboration but between versions of the protocol; hence it belongs to the institutional
layer, not to the protocol layer here.
4.12
A definition of “projection”
Projection is used here in a structural sense: the direction and force of breakpoint two are
determined by the degree of damage to breakpoint one, so the former cannot be stated
independently of the latter. This differs from the geometric projection: no reduction of
dimension is involved, only dependence.
The purpose of the definition is to prevent misreading: a reader who takes projection
to mean that the two breakpoints are two sides of one breakpoint would think that only
one needs solving; in fact each has its own technical requirement, and only their force is
not independent.
4.13
A supplement on the two places
Neither place lies inside the protocol, so the protocol must leave interfaces for them in
the message: the interface of goal statement is the task statement field, the interface of
adjudication is the escalation condition and the review window. Leaving an interface is
not moving the function into the protocol; it is letting the protocol know when it must
stop.
That way of leaving interfaces has a cost: once left, an interface can be abused as a
tool of delay. Hence escalation conditions must be closed lists and their upper bounds
must be written in advance, as in Section 5.4 and Section 7.8.
Figure 4.1: The two breakpoints, the same-form counterexample, and the projection relation
between them
bit stream
arrives
checksum
verdict is free
tautology of
internal consistency
task in
natural language
compile into an
executable criterion
verdict on
the result
must be built
same form: per-call metering, where set-
tlement at the application layer works
damage to one
force of two
zero here
settlement
cannot wait
Reading: the upper row pays nothing for its verdict, the lower row must build one, and the curve
on the right starts at the origin because a free verdict removes the force of breakpoint two entirely.
15


<!-- page 16 -->

Reading of Figure 4.1.
The upper row is the information network: bits arrive, a
checksum decides, and the verdict is a tautology about internal consistency. The lower
row is the intelligent network: a task in natural language must be compiled into an
executable criterion before any verdict about its result exists, and the compilation is the
cost that the upper row does not pay.
A note on the drawing. The right panel is a qualitative curve, not a fitted one; what
it draws is that the force of breakpoint two vanishes together with the loss of breakpoint
one, which is the content of Theorem 4.3. The label “zero: app layer works” marks the
counterexample of Section 4.9, where the verdict and the performance have the same
form.
5
The Satisfaction Predicate and the Dispute Pred-
icate
5.1
The satisfaction predicate
Definition 5.1 (Satisfaction predicate). A satisfaction predicate is a binary function
taking a task statement and a candidate performance result as inputs and returning zero
or one. It must satisfy four properties: formality (the expression contains no natural-
language predicate that needs human interpretation), determinism of evaluation (the same
pair of inputs evaluates to the same answer at any node), economy of evaluation (the cost
of recomputation is far below the cost of redoing the performance), and auditability of
the verdict (the generation process leaves a trace that can be recomputed independently or
reduced to a formal kernel). [Proved]
Preserved meaning. It moves acceptance from a description to an executable function,
so that acceptance can be recomputed by a third party. Easily misread as: thinking
that the four properties are quality requirements; they are formal conditions of collabo-
ration, and collaboration collapses structurally if one is missing.
Of the four, the first three are necessary conditions of collaboration and the fourth
is a necessary condition of settlement.
The former make the verdict producible and
reviewable, the latter make it attributable and priceable. Hence the fourth is written as
a condition, not as a recommendation.
5.2
The necessity of the four properties
Theorem 5.2 (One missing, and it fails). If any one of the four properties is missing,
unattended collaboration among stranger nodes collapses into human intervention some-
where, and the place of collapse is determined by the property that is missing. [Proved]
Preserved meaning. It moves the question of why four are needed from belief to an
identifiable place of collapse. Easily misread as: thinking that a missing property costs
only efficiency; a missing property is a structural gap, and at the gap one necessarily
returns to a person.
Proof skeleton. Without formality, the expression contains predicates that need human
interpretation, so evaluation needs a human supplement and the collapse is at evaluation.
Without determinism, two nodes evaluate the same pair differently, so disputes cannot
converge and the collapse is at review. Without economy, recomputation costs about as
16


<!-- page 17 -->

much as redoing, so review does not become routine and the collapse is at the moment
a dispute arises. Without auditability, the verdict cannot be traced, so a dispute cannot
locate the disagreement and the collapse is at attribution.
□
The four places of collapse differ, so the remedies differ: the first two by rewriting
the criterion, the third by the cost structure, the fourth by the design of the trace.
Confounding the four yields the false conclusion that raising model capability suffices.
5.3
The three grades
Proposition 5.3 (Three grades). By the completeness of the criterion structure, task
classes fall into three grades: the fully machine-decidable grade (all four properties sat-
isfied), the mixed grade (the criterion covers intermediate products while the endpoint
keeps sampled human review, and that review is a field inside the protocol), and the
undecidable grade (no criterion satisfying the four properties exists, and such tasks lie
explicitly outside the network). [Proved]
Preserved meaning. It gives which tasks can be on the network a decidable trichotomy,
and gives the platform a precise position: it is the degenerate form of the network on
undecidable tasks.
Easily misread as: thinking that the three grades are levels of
difficulty; they are levels of criterion structure and have nothing to do with technical
difficulty.
The criterion of the trichotomy is not how hard the task is but whether a criterion
satisfying the four properties exists. Exists and fully satisfied is the first grade; exists
but covers only intermediate products is the second; does not exist is the third. Hence
one task can fall into different grades under different designs of the criterion.
5.4
The dispute predicate
Lemma 5.4 (Convergence of disputes). Because the satisfaction predicate is binary and
its evaluation deterministic, a dispute at the protocol layer has exactly one residual form:
an evidential dispute about the result. Differences of interpretation have been excluded
by formality, so the process of dispute is the execution of a rule, not a later negotiation.
[Proved]
Preserved meaning. It moves dispute from negotiation to the execution of pre-written
rules, so that the cost of dispute can be budgeted. Easily misread as: thinking that
convergence of disputes means their disappearance; what converges is the form, not the
number.
The dispute predicate takes the task, the criterion, the result and the claims of both
sides as inputs, and returns one of three outputs: uphold, revise, escalate. Escalation
conditions are written into the message in advance: the evidence cannot be recomputed
independently, the cost of recomputation exceeds the value of the performance, or the
non-determinism of the environment cannot be removed. Escalation is not permitted
outside the three conditions, so escalation is a rule event and not an emotional one.
Thereby the statement in Section 4.4 that final adjudication is a human function
acquires formal support: all disputes at the protocol layer converge into evidential ques-
tions, and only questions that the protocol layer cannot dissolve go up to human review.
That sentence turns the position of the human from rhetoric into structure.
17


<!-- page 18 -->

5.5
The engineering reading of the four properties
The engineering reading of formality is that the predicate can be compiled: the expression
must land in a determinate evaluator that depends on no external judgement. Hence
words such as reasonable, significant or appropriate may not appear in the expression
but only in comments.
The engineering reading of determinism is that the environment is packed with the
criterion: seed, order, tolerance and dependency digest must be issued with the criterion.
If one of the four is missing, recomputation is incomparable and the verdict degenerates
into self-report.
The engineering reading of economy is that the cost of recomputation is measurable:
take the ratio of recomputation time to performance time on a benchmark task as the
index; the lower the ratio, the more likely review becomes routine.
The engineering reading of auditability is that the disagreement can be located: the
trace must be fine enough to say which rule was used at which step; otherwise, when a
dispute arises, one can only rerun the whole and cannot name the point of disagreement.
5.6
Three paths of criterion generation
Path one: handwriting.
A person writes the expression in the task’s format.
The
advantage is control; the disadvantage is that cost rises linearly with the number of
task classes, which is exactly the historical cause of failure.
Path two: model compilation.
A model compiles a natural-language goal into a
task package with criteria, and a person only reviews. The advantage is scalability; the
disadvantage is that the reliability of the compiled output must be measured separately.
Path three: library. Criteria for common task classes are made into a library, and
a new task is written by adapting the nearest template. The advantage is reuse; the
disadvantage is that the tail is uncovered, and misuse of a template brings systematic
bias.
The three paths may be combined, but the order of combination matters: library first
to establish a baseline, then model compilation to widen coverage, handwriting only for
the critical classes that neither covers. Done in reverse, cost runs out of control.
5.7
Three operating rules of dispute
Rule one: the object of a dispute can only be the result and the evidence, never the
criterion. If the criterion is contested, the dispute becomes whether the criterion is fit for
purpose, which belongs to the level of task classes and requires a separate process, not a
single settlement.
Rule two: the burden of proof lies with the claimant. A party claiming that per-
formance holds must submit recomputable evidence; a party that cannot is treated as
undetermined, not as failed.
Rule three: the time limit of a dispute is written into the message. An overdue dispute
is executed under the original verdict, and unsettled dispute may not be used to delay
settlement; this rule prevents dispute from being used as a tool of postponement.
18


<!-- page 19 -->

5.8
Where the boundaries of the grades slide
First sliding point: the sampling rate of the mixed grade. A rate of zero degenerates into
full machine decision, a rate of one hundred per cent into full manual review; both are
written into the message and may not be set by a node.
Second sliding point: the judgement of the undecidable grade.
Judging that no
criterion satisfying the four properties exists requires an argument, not the excuse that
we did not think of one; otherwise any difficult task can be pushed into that grade and
the network shrinks itself.
5.9
Two dependencies among the four properties
Dependency one: economy affects how often auditability is exercised. Auditing itself
costs; if recomputation is very expensive, audit can only occur sporadically when a dispute
arises, and auditability in fact degenerates into checkable but rarely checked.
Dependency two: formality supports determinism. If the expression contains predi-
cates that need human interpretation, evaluation needs a human supplement and deter-
minism fails; hence formality is a premise of determinism, not a parallel item.
The two dependencies show that the four properties are not four independent condi-
tions but a directed structure: formality below, determinism in the middle, economy and
auditability above. Any change must be checked upwards.
5.10
Three disciplines of criterion writing
Discipline one: do not modify a decision with an adverb. Expressions such as basically
satisfied or roughly correct must be replaced by measurable quantities, such as an error
not exceeding an agreed value.
Discipline two: do not cite the self-report of the judged party inside the criterion. A
self-report is a declaration by the observed party, and the criterion must be independent
of the declaration.
Discipline three: do not write negotiation by the two sides into the criterion. Negoti-
ation belongs to the dispute process, not to the criterion; writing it in would deprive the
criterion of determinism.
The common direction of the three is to separate the criterion from the process:
the criterion governs whether it holds, the process governs how a dispute is handled.
Separated, each can be checked alone.
5.11
A note on sampled human review
Sampled human review is a field of the mixed grade inside the protocol, not a patch
outside it. The field contains the sampling rate, the sampling rule, the time limit of
review and the way the conclusion is written back.
If the sampling rate is not fixed, the mixed grade will degenerate in practice into full
machine decision, where sampling is omitted, or into full manual review, where sampling
becomes exhaustive. Both degenerations make the protocol meaningless.
19


<!-- page 20 -->

5.12
A note on the three grades and the human inside them
The fully machine-decidable grade contains no human post. If a human is placed inside,
the human can revise the verdict, and the determinism of the criterion is contaminated
by the result; such a need should be carried by the escalation channel, not implemented
inside the grade.
Human review in the mixed grade is endpoint review, not revision inside the grade.
Its function is to check the endpoint by sampling, and the conclusion is written back as
a field without changing the criterion.
The undecidable grade has no human. Such tasks do not enter the network, collab-
oration proceeds in the platform mode, and the human position lies inside the platform
and outside the protocol of this paper.
5.13
A note on the criterion library
The value of a criterion library lies in the carry-over rate. A high rate makes the marginal
cost of a new task class low and network expansion fast; a low rate forces a rewrite for
every class and expansion is slow.
The carry-over rate can be measured at two places: the number of times a stored
criterion is reused, and the proportion of reuse that still needs manual correction. The
former measures breadth, the latter quality, and both must be reported together.
5.14
A note on the lifetime of a criterion
A criterion has a lifetime: when the format of the task class changes, the old criterion
lapses. Hence criteria must carry a version and messages must carry a version number;
on a version mismatch the case is treated as undetermined, not as failed.
The existence of a lifetime means that the library needs a retirement mechanism: old
versions remain consultable but take no part in new settlement; they are kept so that
disputes can be traced back, not so that they can be reused.
Figure 5.1: The four properties as a directed structure, and the dispute predicate as a rule
executor with three exits
economy of
evaluation
auditability
of the verdict
determinism
of evaluation
formality
else collapse at
evaluation
else collapse at
review
task and criterion
and result and claims
uphold
revise
escalate
Reading: the left panel is a dependency order, not a checklist, and the right panel has three
exits and no fourth, because a negotiated settlement is excluded by the convergence of disputes.
Reading of Figure 5.1.
The left panel is not a checklist but a dependency order:
formality sits below because determinism is impossible without it, and economy and
20


<!-- page 21 -->

auditability sit above because they govern how often a verdict is reviewed and whether a
disagreement can be located.
A note on the drawing. The right panel deliberately has three exits and no fourth:
there is no output called negotiated settlement, because Lemma 5.4 excludes it. The
gold strip names the three escalation conditions only by count, since they are listed in
the text.
6
Three Differences and the Construction Window
Section 1.2 promised to face the legacy of failure directly. This chapter lists the three
causes of death of the three failures and indicates, for each, which has been removed by
new technology and which remains.
6.1
Difference one: the position of the verdict
Proposition 6.1 (Difference of position). A service description describes properties of the
service, an interface signature or a static semantic annotation; what this paper requires is
a property of the result of performance, namely a criterion recomputable by any third-party
node. A description, however precise, cannot replace a verdict. [Proved]
Preserved meaning. It points out that the old route spent its effort on stating things
clearly in advance, while this paper spends it on deciding afterwards. Easily misread
as: thinking that a verdict is a finer description; a verdict is not a description but an
executable expression whose output is zero or one.
Proof skeleton. The value of a description lies in matching, aligning a request with a ser-
vice. The value of a verdict lies in settling, giving an answer to whether this performance
holds. Matching does not entail settlement, so a description cannot replace a verdict.
Automatic composition in the semantic web could not close the loop in real transactions
precisely because it took matching for settlement.
□
6.2
Difference two: the cost of generation
Proposition 6.2 (Difference of cost). Each historical failure contained an implicit cost
term: writing an open goal into a structured task package with an acceptance criterion
required an expert to annotate by ontology, and the cost exceeded the benefit; model capa-
bility brings that compilation into a scalable range. [Proved]
Preserved meaning. It points out that the technical fulcrum of the window is the
cost of compilation, not that models are smarter. Easily misread as: thinking that a
collapse in cost means the network must appear; it removes one cause of death only, and
the others remain.
Proof skeleton. The cost structure of the old route was that every new task class required
one manual annotation, so cost rose linearly with the number of task classes; the cost
structure of the new route is that compilation is done by a model and a person only
reviews, so cost is approximately constant in the number of task classes. The difference
between the two is the technical fulcrum of the window.
□
21


<!-- page 22 -->

That difference must be marked conditional: the proposition says only that the cost
falls into a scalable range, not that it has fallen to zero. Hence the conclusion depends on
the empirical condition that compilation costs less than the performance is worth, and
that condition is not tested in this paper.
6.3
Difference three: the settlement rail
Proposition 6.3 (Difference of rail). The technical precondition for machine-to-machine
settlement exists for the first time: a payment protocol supplies a machine-readable settle-
ment syntax; the attribution of governance is still evolving and heterogeneous attribution
does not yet hold. [Proved]
Preserved meaning. It separates the existence of the rail from the holding of attribu-
tion, so that a technical precondition is not taken for an institutional conclusion. Easily
misread as: thinking that a payment protocol implies a network; a protocol gives syntax,
not attribution.
Proof skeleton. The technical precondition consists of two items: a payment instruction
that can be triggered by a machine, and a billing semantics that can be interpreted by
a machine. Both have appeared in recent years. Attribution consists of three items:
different parties, different failure domains, different trust domains. The three do not yet
hold together. Hence the accurate statement is that the syntax exists and the attribution
is undetermined.
□
6.4
The construction window
Theorem 6.4 (The conjunction of the window). None of the three differences is sufficient
alone; together they constitute a construction window that did not exist before: the verdict
can be constructed independently, the construction can be scaled, and settlement can be
executed. [Proved]
Preserved meaning. It writes the window as a conjunction of three, so that the failure
of any one can be located as the closing of the window. Easily misread as: thinking
that the window is a window in time; it is a window in conditions, present when they
hold and absent when they do not.
Proof skeleton. Without the difference of position, the verdict stays at the level of de-
scription, settlement has no object and the construction collapses back into a platform.
Without the difference of cost, the verdict must be annotated by hand, scalability fails,
and the network grows on a few task classes only. Without the difference of rail, settlement
must fall back to manual reconciliation and unattended operation fails. One missing, and
the window is closed.
□
6.5
The causes of death that remain
First cause: openness assumed away. It appeared as a shared ontology in the old route
and as pre-established trust in the new; both prevent stranger nodes from truly joining.
Second cause: semantics anchored to a white box. The old route anchored it in the
interpretation of a predetermined program; the new anchors it in the claim that models
22


<!-- page 23 -->

understand each other’s intentions. The latter is still an assumption, and one harder to
check than the former.
Third cause: the reliability of the criterion unproved. A rise in coverage is not a fall in
the false-detection rate, and Section 5.2 has shown that high coverage with low reliability
is more dangerous than low coverage. Hence reliability must be registered separately.
The three surviving causes constitute the open accounts of Chapter 9. This paper
does not claim that they have been solved, only that their positions have been identified.
6.6
The three lessons made concrete
Lesson one: openness cannot be assumed. The old route replaced openness by a shared
ontology, the new replaces it by pre-established trust; both leave the hardest step to an
assumption. The three attribution items are the explicit statement of that step.
Lesson two: semantic anchoring must be checkable. Anchoring in a white-box program
hands semantics to the designer; anchoring in model understanding hands semantics to
an uncheckable process. The criterion here is the substitute for that step.
Lesson three: cost must be counted on the total account. The old route counted
development cost and not annotation cost; a new route that counts inference cost and
not review cost repeats the same error.
6.7
Three fragile points of the window
Fragile point one: the cost of compilation may not stay constant in the number of task
classes. If the quality of compilation on tail classes falls, cost rises again and the window
narrows.
Fragile point two: the governance attribution of the settlement rail may stay unde-
termined for long. With syntax present and attribution absent, the network stops at the
syntax layer and cannot form stable cross-jurisdictional pricing.
Fragile point three: reliability may be hidden by coverage. Section 5.2 has shown that
high coverage with low reliability is the more dangerous case, so the window presupposes
that reliability is measurable.
6.8
The ranking of the three differences
The strongest is the difference of position: it is structural and does not disappear with
technical progress. Once the verdict has moved to the nature of the result, it will not
retreat to the level of description because models became stronger.
Next is the difference of cost: it is technical and changes with capability, so it may be
weakened or reinforced. If the quality of compilation on tail classes falls, cost rises again.
The weakest is the difference of rail: it is institutional, the syntax exists and the
attribution is undetermined, so it may lapse at any time through a change of governance.
The use of the ranking is to set priorities: the difference of position must land first, the
difference of cost must be monitored continuously, the difference of rail must be tracked.
Confounded, an institutional problem is taken for a technical one.
6.9
Three forms of the window closing
Form one: the criterion becomes unavailable. It shows as a large share of task classes
falling into the undecidable grade, with the network growing only on a narrow band.
23


<!-- page 24 -->

Form two: cost rises again. It shows as expert intervention required for every new
task class, and the speed of expansion falling back to that of the old route.
Form three: the rail lapses. It shows as settlement falling back to manual reconcilia-
tion, with unattended operation broken on the last kilometre.
Each form has an early signal: the first the share of the undecidable grade; the second
the annotation hours per task class; the third the rate of manual intervention in cross-
border settlement.
6.10
A clarification about the technical window
Some readers take this paper to say that technology is waiting for institutions.
The
opposite is meant: the paper says that institutional attribution is undetermined but the
technical precondition is sufficient, so the loop of criterion and settlement can be closed
on the existing syntax and attribution can come later.
Others read it as institutions waiting for technology. In fact technology has supplied
the syntax, and institutions can make their agreements directly on that syntax; the two
are not sequential but parallel.
Both readings treat the window as a wait. The reading here is that the window is a
condition, that the condition partly holds, so construction can begin under the part that
holds and the construction itself will push the rest.
6.11
A note on the predictions
The point of a prediction is to pin the framework to a refutable position. Both predictions
here carry a threshold and a window, so any single observation can decide whether they
hold.
Prediction one, criterion length and dispute rate: the higher the formal coverage of
criteria, the fewer the disputes, so as the number of criteria grows the dispute rate should
fall; on the synthetic sample the rank correlation between coverage and dispute rate is
not above minus zero point three, and Reading 8.4 gives minus zero point eight eight
two one three four. Prediction two, the interval of the dispute rate: the observed rate
should fall between five per cent and forty per cent, width zero point three five, both ends
conventional values, see Reading 8.8. Neither observation window names a year; both
name a starting condition: the window begins at the moment when the three differences
of Section 6.4 hold together.
If a prediction is refuted, the framework need not be scrapped wholesale, but the
judgement of the window in Chapter 6 must be rederived: what is refuted is the claim
that the window is open, not the description of what the three differences are.
6.12
A closing of the failure list
The causes of death of the three failures can be reduced to three: openness assumed,
semantics anchored uncheckably, cost not counted on the total account. This paper gives
structural substitutes for the first two (the three attribution items, the verdict) and a
conditional judgement for the third (compilation cost falls into a scalable range).
The substitutes for the first two are the contribution of the paper, the judgement
about the third is its wager. A reader who accepts only half should accept the first two,
because they are structural assertions that do not depend on a technological trend.
24


<!-- page 25 -->

6.13
A supplement on the window
That the window is a condition rather than a period decides that this paper cannot be
asked when it will arrive; the only askable question is which condition does not yet hold.
Of the three, position and cost largely hold and the rail holds only halfway: technically
yes, attribution no.
Hence what should be done now is not to wait but to turn the holding of position
and cost into checkable instruments: a criterion format, a message format, a settlement
interface. None of the three depends on attribution.
Table 6.1: The three differences, their strength, and the causes of death that remain
Difference
What it changes
Strength and
lifetime
What remains unsolved
Position of
the verdict
from ex ante description to
an executable property of
the result
strongest,
structural, does
not fade with
capability
reliability of the criterion is
still unproved
Cost of
generation
from linear manual
annotation to near-constant
model compilation
medium, technical,
may be reversed
tail classes may raise cost
again
Settlement
rail
from no syntax to
machine-triggerable
instructions and billing
semantics
weakest,
institutional, may
lapse
governance attribution and
trust domains undetermined
7
The Three-Layer Protocol and Five Native Prim-
itives
The unambiguous consensus a network must reach is this: a task is issued, performed,
and the result of the performance is judged to satisfy the task, and the judgement can
be rechecked by a third-party machine. This chapter gives the three constructions and
the five native primitives that correspond to it.
7.1
The three layers
The capability addressing layer: tasks are addressed by capability plus trust level, not
by address. The performance transport layer: it carries transaction messages, and the
message embeds the criterion, the deadline, the fallback conditions, the dispute rules and
the mode of settlement. The settlement and dispute layer: a positive verdict triggers
settlement, and a negative one executes the dispute process written in advance.
Theorem 7.1 (The order is irreversible). The dependency order of the three layers is
irreversible: without a criterion, settlement has no object; without settlement, nodes
drawn in by addressing cannot price rivalrous goods.
A reversed order must collapse
into a platform in engineering. [Proved]
Preserved meaning. It gives a construction order, making which layer comes first a
decidable question rather than a preference. Easily misread as: thinking that the three
layers are parallel modules; they are a chain of dependence, and each link is the premise
of the next.
25


<!-- page 26 -->

Proof skeleton. If settlement is built without a criterion, its object can only be the self-
report of the application layer, which is equivalent to platform billing; if addressing is built
without settlement, nodes cannot price rivalrous resources and addressing degenerates
into a directory service. Both reversals land in the degenerate state of Section 3.4. □
7.2
The five primitives
Proposition 7.2 (The layer of a primitive). Each of the five native primitives has a
definite layer: the capability page and capability retrieval in the addressing layer, the
transaction message in the transport layer, and the operating semantics of settlement and
dispute in the settlement layer. A primitive whose layer is unclear may not be called a
single-layer primitive. [Proved]
Preserved meaning. It assigns a layer to each primitive, so that which layer it belongs
to no longer rests on narration. Easily misread as: thinking that more primitives are
better; the number of primitives must match the number of layers, and any excess is a
cross-layer disguise.
Capability page: a machine-readable declaration published by a node, containing
capabilities, input and output formats, trust credentials, resource quotas and unit price.
Capability retrieval: retrieval of candidate nodes with their credentials and quotations
by a structured task statement.
Transaction message: the task package embedding
the criterion, the deadline, the fallback conditions, the dispute rules and the mode of
settlement.
7.3
Cross-layer primitives
Proposition 7.3 (The unclassifiability of cross-layer primitives). Dynamic clustering
and peer exchange are two cross-layer primitives: in the former, resource discovery falls
in the addressing layer, division of labour in the transport layer and mutual checking in
the settlement layer; in the latter, discovery falls in the addressing layer while pricing and
dispute fall in the settlement layer. Calling either of them a primitive of a single layer is
an unfaithful classification. [Proved]
Preserved meaning. It acknowledges cross-layer primitives, so that runtime combinato-
rial behaviour is not forced into one layer. Easily misread as: thinking that cross-layer
means layerless; cross-layer says it is not of one layer, not that it escapes the layers.
Dynamic clustering: a set of heterogeneous nodes teams up on demand to complete
a complex long task, dividing labour automatically, checking each other and replacing
failures. Peer exchange: nodes lend each other inference capacity, verification computa-
tion and slices of local models, taking external subtasks when idle and asking for support
when overloaded.
7.4
The inversion of the message
Corollary 7.4 (The form of the message). Today’s requests are mostly open requests
without decidability; a message at the network layer must be in decidable form, otherwise
unattended settlement is logically impossible. [Proved]
Preserved meaning. It writes the form of the message as a necessary condition of the
protocol, so that how a request is written becomes a construction act. Easily misread
26


<!-- page 27 -->

as: thinking that open requests will be forbidden; they are not forbidden, they simply
cannot enter unattended settlement.
The three grades land here as three message forms: the fully machine-decidable grade
uses the standard form; the mixed grade adds two fields, the sampled review rate and
the escalation conditions, so that endpoint review becomes an object inside the protocol;
the undecidable grade has no message form at all, and such tasks are explicitly excluded
by the protocol.
7.5
Three details of the interfaces between layers
Detail one: the digest of the criterion must travel with the message. The digest is the
fingerprint of the criterion, and without it a third party cannot confirm that it recomputes
the same criterion.
Detail two: the trigger of settlement must be bound to the judgement event, not to
time. Time-triggered settlement makes settle-before-judge the default, and false detection
follows naturally.
Detail three: the escalation of a dispute must have an upper bound on the number
of times. Unbounded escalation turns dispute into a tool of delay; the bound must be
written in advance and be the same for all task classes.
7.6
The correspondence between the three layers and the three
grades
The fully machine-decidable grade corresponds to the standard message and immediate
settlement; the mixed grade corresponds to a message with a sampling rate and escalation
conditions, and settlement is in two segments, immediate for intermediate products and
after review for the endpoint; the undecidable grade has no message, and collaboration
can exist only in the platform mode.
The correspondence says one thing: the three grades are not three protocols but three
parameter forms of the same protocol.
Hence one protocol suffices, with parameters
varying by grade.
7.7
Four disciplines of primitives and layers
Discipline one: a primitive declares one layer only, and a cross-layer one must be marked
as such. Discipline two: the layer is decided by the state it reads and writes, not by its
name.
Discipline three: a cross-layer primitive may not serve as a base component of the
protocol, because its semantics span three layers and cannot be implemented at one.
Discipline four: the number of primitives may not exceed the product of the number of
layers and the number of grades; anything beyond is narration, not component.
7.8
The four mandatory fields of the message
Mandatory field one: the criterion and its digest. Two: the deadline and the fallback
conditions on failure. Three: the dispute rules and the escalation bound. Four: the mode
of settlement and the triggering event.
27


<!-- page 28 -->

The consequences of a missing field differ: without the criterion there is no object
of settlement, without the deadline no failure handling, without the dispute rules dis-
putes return to negotiation, and without the triggering event settlement may precede the
judgement.
7.9
The minimal runnable set
The minimal runnable set consists of four pieces: a recomputable criterion format, a
message format with the four mandatory fields, a settlement interface triggered by the
judgement event, and a dispute process executed under pre-written rules. With the four
in place the fully machine-decidable grade can run.
Everything beyond the four (discovery mechanism, teaming strategy, pricing curve)
is optional. The choice of optional pieces varies with the setting, so the protocol specifies
only their interfaces and not their algorithms.
That division lets the protocol be built incrementally: run the minimal set, then
attach optional pieces one by one; done in reverse, the budget is exhausted on optional
pieces while the minimal set still does not run.
7.10
The interface with interoperability
Interoperability protocols solve the exchange of messages; the three layers here solve the
loop of settlement. The two do not conflict: interoperability can carry the addressing
and transport layers, but it supplies neither the criterion nor the settlement semantics.
Hence the correct connection is: carry the message on the interoperability protocol
and supplement the criterion and settlement with the fields specified here. Without that
step, interoperability yields a network that can talk but cannot settle, which is another
form of the degenerate state of Section 3.4.
7.11
A note on the minimal set
The minimal set contains no discovery mechanism. The reason is that discovery can
be carried by a directory service, which is an optional piece; writing discovery into the
minimal set would let availability questions stall the protocol.
Nor does it contain a pricing curve. Pricing belongs to economics; the protocol need
only specify the interface of pricing, namely when pricing occurs, in what unit, and how
it rolls back in a dispute, not the shape of the curve.
7.12
A specification of the settlement trigger
The settlement trigger is bound to the event that the judgement holds, not to time and
not to a delivery declaration. The choice among the three decides whether false detection
is amplified as a matter of course:
Bound to time: settle before judging, and false detection becomes the default. Bound
to declaration: settle on self-report, and the criterion is nominal. Bound to judgement:
settle only when the verdict holds, and false detection is compressed to the false-detection
rate of the criterion itself.
Hence the choice of the trigger object is the most critical switch in protocol design,
more important than the message format.
28


<!-- page 29 -->

Table 7.1: The three layers, the five native primitives and their layer positions
Layer
Primitive
What it carries
Why it cannot move
Addressing
capability
page
capabilities, formats,
credentials, quotas, unit
price
it is the object that
discovery reads
Addressing
capability
retrieval
candidate nodes with
credentials and quotations
it presupposes pages
and produces
candidates
Transport
transaction
message
criterion, digest, deadline,
fallback, dispute rules,
settlement mode
it is the only carrier
that the criterion can
travel with
Settlement
settlement
semantics
positive verdict triggers
payment, negative triggers
dispute
it reads the verdict,
which exists only after
the criterion
Cross-layer
dynamic
clustering
teaming, division of labour,
mutual checking,
replacement
discovery, transport
and settlement are all
touched
Cross-layer
peer exchange
lending of inference,
verification and model slices
discovery on one layer,
pricing and dispute on
another
7.13
A supplement on the layer order
The claim that the layer order is irreversible concerns the order of construction only,
not the order of calls at runtime. At runtime the three layers may call each other; in
construction they must go upwards, because the upper layer depends on the objects of
the lower.
That distinction prevents a misreading: taking irreversible order to mean that runtime
must be serial. Serial runtime would sacrifice throughput, whereas the irreversibility of
construction order is a structural fact.
7.14
A note on the naming of primitives
Primitives are named by functional words, not by metaphors.
The reason is that a
metaphor carries an implementation into the protocol: a primitive called routing suggests
distribution, one called directory suggests centralisation. A functional word names only
the function.
Hence the paper uses capability page, capability retrieval, transaction message, dy-
namic clustering and peer exchange, all of which name functions and none of which names
an implementation.
29


<!-- page 30 -->

8
Readings
The nine readings of this chapter are all obtained on synthetic data; their purpose is to
check whether the construction is self-consistent, and they constitute no evidence for the
predictions of Section 6.11. Wherever a reading involves a correlation, its generating rule
already contained the direction at the design stage, so the reading is a check and not a
discovery.
8.1
Closed-loop ratio
Reading 8.1 (Closed-loop ratio). Take coverage times one minus the false-detection
rate as the closed-loop ratio: coverage three tenths and false detection zero gives zero
point three zero; coverage five tenths and false detection zero gives zero point five zero;
coverage nine tenths with a false-detection rate of five per cent gives zero point eight five
five, together with a bad-settlement ratio of four point five per cent. [Measured]
Preserved meaning.
It gives a computable closed-loop index, so that the conflict
between high coverage and high reliability can be quantified.
Easily misread as:
thinking that a high closed-loop ratio means the network is healthy; the row with nine
tenths coverage also carries a bad-settlement ratio of four point five per cent, so health
cannot be read from the first column alone.
The use of this reading is for comparison only: it shows that the return on coverage
is linear while the cost of false detection is systemic, and the two cannot be added on one
axis.
8.2
Accumulation of false detection in the loop
Reading 8.2 (Accumulation). Take an amplification factor of zero point six and an
injection of five per cent false detection per round; the in-loop ratio rises from zero point
zero five to zero point one two four two four four over ten rounds, the first five being zero
point zero five, zero point zero eight, zero point zero nine eight, zero point one zero eight
eight and zero point one one five two eight. [Measured]
Preserved meaning. It shows that false detection in a reputation loop is not a one-off
loss but accumulates geometrically. Easily misread as: thinking that the per-round
rate is the total loss; the injected value is a flow and the in-loop value a stock, and the
two differ by the reciprocal of one minus the amplification factor.
The steady value is given by the injected value divided by one minus the amplification
factor, here zero point one two five; the ten-round reading is already close to it, which
shows that accumulation is fast.
8.3
Sample distribution across the three grades
Reading 8.3 (Distribution).
On three hundred synthetic tasks, two independent
labellings agree on the grade assignment three hundred out of three hundred; the distri-
bution is ninety-six in the fully machine-decidable grade, one hundred and eight in the
mixed grade and ninety-six in the undecidable grade. [Measured]
Preserved meaning. It gives the proportions of the three grades on a controlled sample,
so that the three message forms have corresponding quantities. Easily misread as:
thinking that the proportions can be extrapolated; the synthetic sample was generated
to a design quota, so the proportions are the design.
30


<!-- page 31 -->

Agreement is not correctness: three hundred out of three hundred proves reproducibil-
ity only, not that the classification is right; the correctness of the classification must be
checked property by property against Section 5.1.
8.4
Rank correlation between criterion length and dispute rate
Reading 8.4 (Rank correlation). On sixty task classes the rank correlation between
criterion length and dispute rate is minus zero point eight eight two one three four, an
absolute value above zero point three. [Measured]
Preserved meaning. It gives Prediction one of Section 6.11 a directional check: the
longer the criterion, the fewer the disputes, and the direction holds. Easily misread as:
thinking that the value is evidence for the prediction; the generating rule of the synthetic
data already contained the negative trend, so it proves only that the direction can be
expressed, not that it holds in reality.
Hence this reading serves one purpose only: it shows that criterion length and dispute
rate can be written into a measurable negative proposition, and that the threshold of zero
point three is not harsh in magnitude.
8.5
Recomputation cost index
Reading 8.5 (Recomputation cost). Take the ratio of the number of tokens in a
criterion to a benchmark count as the index: at length twenty it is zero point three three
three three; at sixty, one point zero; at one hundred and twenty, two point zero; at two
hundred and forty, four point zero. [Measured]
Preserved meaning. It lands economy on a measurable ratio, so that whether recom-
putation pays has a number. Easily misread as: thinking that the lower the index the
better; an index that is too low means the criterion is too simple and may have sacrificed
reliability.
The index must be reported together with the cost of performance: only when the
recomputation index divided by the performance index is below one can review become
routine; when the two are equal, review happens only during a dispute.
8.6
Three patterns of addressing concentration
Reading 8.6 (Concentration). Measure concentration by the sum of squared shares:
one party holding everything gives one; three parties at six, three and one tenths give
zero point four six; four parties at equal shares give zero point two five. [Measured]
Preserved meaning. It gives whether addressing rights are monopolised a computable
index, so that constraint one can be checked. Easily misread as: thinking that low
concentration means heterogeneous attribution holds; concentration concerns addressing
rights only, not attribution.
The index serves the checking of constraint one and not the criterion. The criterion
is the three attribution items; the index is only the quantified form of a constraint.
8.7
Three rows comparing coverage and reliability
Reading 8.7 (Three rows). With coverage seven tenths and a false-detection rate of
one per cent, the closed-loop ratio is zero point six nine three and bad settlement zero
31


<!-- page 32 -->

point zero zero seven; with coverage nine tenths and two per cent, closed loop zero point
eight eight two and bad settlement zero point zero one eight; with coverage nine tenths
and five per cent, closed loop zero point eight five five and bad settlement zero point zero
four five. [Measured]
Preserved meaning. It gives the exchange rate of how much closed loop one additional
per cent of false detection buys, so that the judgement that reliability comes first has
numbers. Easily misread as: thinking that the fall in the closed-loop ratio is the harm;
the harm is the column of bad settlement, which scales with the amount settled.
Three rows side by side show two things: first, bad settlement itself rises from zero
point zero zero seven to zero point zero four five, more than sixfold, and every step of the
rise is multiplicative; second, the closed-loop ratio moves only additively across the three
rows, from zero point six nine three through zero point eight eight two to zero point eight
five five, a largest change of zero point one eight nine and a smallest of minus zero point
zero two seven. The first and second rows change coverage and false detection together,
so the gain from coverage alone cannot be read from them; the only judgement supported
by Reading 8.7 is this: a rise in false detection pushes bad settlement up by a multiplier,
while a rise in coverage pushes the closed loop up by an addend, the two have different
dimensions and cannot be compared directly. The ordering that reliability comes first
follows from this.
8.8
The two ends and the width of the prediction interval
Reading 8.8 (Interval). The interval of Prediction two runs from five per cent to forty
per cent, width zero point three five; both ends are conventional values, not derived ones.
[Measured]
Preserved meaning. It publishes the threshold of the prediction, so that changing
one’s story afterwards becomes impossible. Easily misread as: thinking that a wide
interval makes a weak prediction; the interval is wide so that a single observation can
decide, not so that the conclusion stays vague.
The cost and the benefit of width: wide is easy to hit, but a hit is not much to
celebrate; narrow is hard to hit, but a hit is strong evidence. This paper takes the wide
interval because there is no baseline data at present, and a narrow interval would amount
to guessing a number.
8.9
The cross of the three grades with the two indices
Reading 8.9 (Cross). Crossing the three grades with the two indices of coverage and
reliability gives twelve cells: nine hold samples and three are structurally empty, since the
undecidable grade is empty on both indices because it produces no settleable pair, and
the mixed grade is measurable in reliability only on intermediate products. [Measured]
Preserved meaning. It shows that grade and index are not two independent classifi-
cations but one table with gaps after crossing. Easily misread as: thinking that the
gaps are missing data; a gap is a structural result, and filling it in would be an error.
The reason for the three empty cells: the undecidable grade has no criterion, hence no
coverage and no reliability; the endpoint review of the mixed grade produces no machine
verdict, so its reliability is defined only on intermediate products. The two blanks differ
in nature, the first a property of the grade and the second a property of the index.
32


<!-- page 33 -->

8.10
The limits of the readings
The nine readings cover four kinds: loop and accumulation (8.1, 8.2), grades and corre-
lation (8.3, 8.4), cost and concentration (8.5, 8.6), and comparison and interval (8.7 to
8.9). Each kind answers a different question and they cannot be merged into a single
score.
There are four limits: all data are synthetic; the direction of the correlation readings
is given by the design; the two ends of the interval are conventional; and the blanks of
the cross table are structural judgements. Those four limits directly determine the open
accounts of Chapter 9.
8.11
A note on synthetic data
The use of synthetic data is confined to checking: whether the definitions of the indices
are self-consistent, whether the conversions can be computed, and whether the cross
table has structural blanks. It cannot be used to estimate real proportions, because the
generating rule is set by the author.
Hence every reading here carries a sentence about its limits, whose function is to pin
the reading to the purpose of checking and to prevent it from being cited in a policy
debate.
8.12
A note on the choice of indices
This chapter sets no aggregate score. The reason is that the four kinds of reading answer
different questions, and a weighted sum would merge the closed-loop ratio and the bad-
settlement ratio into one number and thereby hide the reliability problem.
If an ordering is needed, this paper gives one only: reliability before coverage. The
basis is the three rows of Reading 8.7: bad settlement rises multiplicatively with false
detection, from zero point zero zero seven to zero point zero four five, more than sixfold,
while the closed-loop ratio moves only additively, from zero point six nine three to zero
point eight eight two; the two differ in dimension, so gains cannot be compared by size,
and reliability comes first because multiplicative amplification outranks additive gain.
8.13
Three places where the readings can be recomputed
Recomputable place one: the closed-loop ratio. Both factors of the product are given in
the definition, so anyone can recompute it.
Recomputable place two: the accumulation sequence. The amplification factor, the
injected value and the recursion are given, so the ten-round sequence can be recomputed
step by step to six decimal places.
Recomputable place three: concentration and the cost index. Both are simple ratios
and can be checked with pen and paper.
Not recomputable: the specific value of the rank correlation. It depends on the seed
and the generating rule of the synthetic sample and changes with the seed; hence the
value is reported with the note that it is design-dependent, and the reader should not
take it as independent evidence.
33


<!-- page 34 -->

8.14
A note on thresholds
Three thresholds appear in this paper: the conventional threshold of the false-detection
rate, the zero point three of the rank correlation, and the two ends of the prediction
interval. Their natures differ: the first is a convention inside the protocol, the second a
criterion of prediction, the third a registered interval.
All three must state their source: convention, criterion, registration. Confounded,
a reader takes a conventional threshold for a discovery and a registered interval for a
conclusion.
8.15
A supplement on the grade proportions
The proportions of the three grades in the synthetic sample are ninety-six, one hundred
and eight and ninety-six, generated to a design quota, which is equivalent to leaving the
question of the real distribution blank. The reason for the blank is that this paper has
no sample of a real task stream, and any proportion could only be invented.
To fill the blank, the minimal feasible observation is: take a week of task stream
from a public agent ecosystem and judge it item by item against the four properties of
Section 5.1, obtaining the actual proportions of the three grades. That observation is
listed as open account two in Section 9.3.
8.16
A note on decimal places
The numbers of this chapter are given to six decimal places and written out in words,
so that they can be checked with pen and paper and without a calculator. Where a
difference still shows as zero at six places, the text writes that the difference is zero.
Six places is a limit of writing, not of precision; the actual computation is more precise,
and a reader who needs to check may follow the path of Appendix A.
9
Program, Ledger and Open Accounts
9.1
Program: the scalable condition of criterion generation
Program 9.1 (Condition of generation). This paper assumes that the cost of compiling
an open goal into a task package with criteria has fallen into a scalable range, but the
checkable form of that assumption has not been given. A feasible path is: take one batch
of goals as a sample, compile them by hand and by model respectively, and compare the
compilation cost per goal and the false-detection rate of the criteria. [Program]
Preserved meaning. It writes the technical fulcrum of the window as a measurable
comparison rather than the sentence that models can do it. Easily misread as: thinking
that the collapse of cost has been proved; this paper only assumes it and does not measure
it.
Why it is listed and not proved: compilation cost must be measured on a real dis-
tribution of goals, and this paper has no such distribution; measured inside the paper,
the sample would be chosen by the author and the conclusion could not be extrapolated.
Hence it is listed as a program with a restart condition.
34


<!-- page 35 -->

9.2
The conjunction of the three differences
Only together do the three differences constitute the window: the verdict can be con-
structed independently (position), the construction can be scaled (cost), and settlement
can be executed (rail). One missing and the window closes, and the construction collapses
into a platform.
The point of the conjunction is to reject two simplified narratives: the first says only
that models are stronger so the network will come, ignoring position and rail; the second
says only that the payment protocol is ready so the settlement layer is feasible, ignoring
the criterion.
9.3
Open accounts and restart conditions
Open account one: a measured comparison of the cost of criterion generation.
It is
empirical, and its restart condition is the availability of dual-path compilation data on a
real distribution of goals.
Open account two: the distribution of criterion reliability. It is empirical, and its
restart condition is the availability of publicly recheckable verdict-performance pairs with
the false-detection rate split by direction.
Open account three: the conditions under which heterogeneous attribution holds. It is
institutional, and its restart condition is the availability of governance texts from at least
two jurisdictions, so that different trust domains can be written as a directed structure.
Open account four: the pricing semantics of dynamic clustering. It is a matter of
protocol, and its restart condition is a bookkeeping format at the settlement layer for the
division of labour and the mutual checking inside a team.
9.4
The ledger and the consistency check
The ledger has thirty rows, arranged by chapter; the six consistency items follow.
9.5
A one-sentence summary
The conclusion of this paper can be said in one sentence: the criteria of the network are
attribution and verdict, the layer order of the network is criterion before settlement, and
the threshold of the network is coverage and reliability.
If that line holds, the construction question of the post-AI era is not to build stronger
models but to write goals into decidable messages, criteria into recomputable expressions,
and settlement into executable processes. All three are paperwork, not model work.
9.6
The boundary of this ledger
This ledger admits registrable items only. What cannot be registered, such as the mea-
sured value of compilation cost or the institutional condition of attribution, does not
enter the ledger and is described only in the open accounts.
That boundary makes external checking feasible: an examiner need only require
evidence item by item across the thirty rows, without reading the whole paper.
35


<!-- page 36 -->

Table 9.1: The ledger of thirty statements, arranged by chapter
No.
Item
Where
Status
1
the question of the paper put as a conditional
1.1
asserted
2
three failures enumerated with stage completeness
1.2
recorded
3
skeleton and the reason for its order
1.3
asserted
4
the conditional character of all conclusions
1.4
declared
5
contract net: five stages complete, openness assumed
2.1
recorded
6
agent communication language: semantics anchored to white
box
2.1
recorded
7
web services: registry abandoned, verdict position fails
2.1
recorded
8
interoperability: governance migrating, attribution not held
2.2
recorded
9
payment protocol: syntax exists, attribution undetermined
2.2
recorded
10
definition of heterogeneous attribution, three items
3.1
proved
11
definition of verifiable performance, issued with the task
3.2
proved
12
asymmetry of load between criteria and constraints
3.3
proved
13
the platform as the degenerate state of the network
3.4
proved
14
the semantic breakpoint: no free criterion
4.1
proved
15
the rivalry breakpoint: settlement cannot be postponed
4.2
proved
16
projection: the force of two comes from one
4.3
proved
17
the satisfaction predicate and its four properties
5.1
proved
18
one property missing collapses the loop somewhere
5.2
proved
19
the three grades by completeness of the criterion
5.3
proved
20
convergence of disputes to the evidential form
5.4
proved
21
difference of position: description is not verdict
6.1
proved
22
difference of cost: compilation into a scalable range
6.2
conditional
23
difference of rail: syntax exists, attribution undetermined
6.3
proved
24
the window as a conjunction of the three differences
6.4
proved
25
the layer order is irreversible in construction
7.1
proved
26
layer positions of the five native primitives
7.2
proved
27
two cross-layer primitives and their unclassifiability
7.3
proved
28
closed loop against bad settlement on three rows
8.1, 8.7
measured
29
rank correlation of criterion length and dispute rate
8.4
measured
30
the assumption of scalable compilation cost
9.1
program
9.7
A note on the conclusion
The conclusion does not restate the paper but leaves one sentence: the contribution here
is to turn the form of the network from an adjective into a checkable construction table.
A construction table can be checked item by item; an adjective cannot.
9.8
A supplement on the program
Only one program is listed because every other item has fallen into the open accounts
rather than the program. The difference is this: a program is a formalisation this paper
admits it cannot complete, an open account is empirical data this paper admits it cannot
obtain.
That distinction tells the reader whom to ask: for formalisation, later theoretical
work; for data, later observational work. Neither can substitute for the other.
9.9
A note on the review
This paper is most easily refuted at three points: whether compilation cost stays constant
in the number of task classes, whether the three attribution items can hold together at
the governance level, and whether reliability can be measured routinely. All three are in
the open accounts, so the refutability of the paper is locatable.
36


<!-- page 37 -->

Table 9.2: The six consistency items
Item
What it joins
Result
Residual risk
criteria and
constraints
3.1–3.3 with 3.7
consistent
constraints may be read as
criteria
layer order
7.1 with 4.3 and
3.4
consistent
runtime calls may be mistaken
for construction order
grades and
message forms
5.3 with 7.4 and
7.6
consistent
the undecidable grade may be
widened by excuse
predictions
and readings
6.11 with 8.4
and 8.8
direction only
readings are design-dependent
reliability
before
coverage
8.7 with 5.2 and
8.12
consistent
the ordering is not a scalar score
settlement
trigger
7.12 with 4.3
and 5.4
consistent
a time trigger would restore
platform billing
Falsification and Correction Record
This record gives one line per item in the form original design, mode of falsification, and
where the asset went; it registers only designs that were actually overturned or corrected.
Items may not be deleted, only appended with a repair mark.
Original design: to write “no centre” as one of the criteria of the network. Mode of
falsification: decentralisation is one implementation of addressing, and it guarantees
neither the three attribution items nor the availability of a verdict; written as a cri-
terion it would make the framework inherit a borrowed ideology. Where the asset went:
demoted to design constraint one, with the negation condition stated as addressing rights
monopolised and unavoidable, see Proposition 3.3.
Original design: the platform is a backward form of the network and will disappear once
the network holds. Mode of falsification: while the verdict is unavailable, application-
layer billing and directory ordering are both optimal substitutes, so the platform is a
stable degenerate state. Where the asset went: Section 3.4 was rewritten to place the
platform as a degenerate state rather than as an opposite.
Original design: the two breakpoints are parallel pillars that can be solved separately.
Mode of falsification: an interface billed by metered unit is a counterexample, since its
settlement works precisely because verdict and performance have the same form; once
the value lies in the nature of the result, the verdict must be constructed independently.
Where the asset went: rewritten as the projection relation, Theorem 4.3, which in turn
fixes the construction order of the three layers.
Original design: an acceptance standard is a criterion, and once the standard is well
written the loop can run unattended. Mode of falsification: a standard is a description
and a criterion an executable expression; a description cannot give a zero-one answer to
whether this performance holds. Where the asset went: Section 5.1 was rewritten to state
the four properties as conditions rather than recommendations.
Original design: the higher the coverage the healthier the network. Mode of falsification:
Reading 8.7 shows that nine tenths coverage with five per cent false detection carries
37


<!-- page 38 -->

bad settlement of four point five per cent, while seven tenths coverage with one per cent
carries only zero point seven per cent. Where the asset went: rewritten as two axes,
coverage and reliability, with the ordering high coverage with low reliability is the more
dangerous written into Section 5.2.
Original design: a prediction may state a direction without a threshold or a window.
Mode of falsification: a prediction without threshold or window cannot be refuted by
a single observation and is therefore not falsifiable. Where the asset went: the rank-
correlation threshold of zero point three and the observation window were added, and
the two ends of the interval were marked as conventional, see Sections 8.4 and 8.8.
Original design: dynamic clustering can be assigned to the transport layer, since teaming
travels by message. Mode of falsification: the resource discovery of teaming falls in the
addressing layer and the mutual checking in the settlement layer; assigning it to any single
layer loses two of the three. Where the asset went: marked as a cross-layer primitive,
Proposition 7.3.
Original design: one message form suffices, and the three grades distinguish themselves
by content. Mode of falsification: without a grade field the receiver cannot tell whether
sampled review is required, and the mixed grade degenerates into full machine decision
in practice. Where the asset went: rewritten as three message forms with the grade as a
field, Section 7.4.
Original design: addressing should be as dispersed as possible and a central index is
always unacceptable. Mode of falsification: a central index with open access still satisfies
constraint one, and the negation condition is only that addressing rights are monopolised
and unavoidable; rejecting central indexes outright sacrifices availability without gaining
attribution. Where the asset went: constraint one was rewritten and the concentration
index was kept as a checking tool, Reading 8.6.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
Please
visit https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Cerf, Vinton G., and Robert E. Kahn. 1974. “A Protocol for Packet Network
Intercommunication.” IEEE Transactions on Communications 22 (5): 637–648.
[2] Smith, Reid G. 1980. “The Contract Net Protocol: High-Level Communication and Control in a
Distributed Problem Solver.” IEEE Transactions on Computers 29 (12): 1104–1113.
[3] Finin, Tim, Richard Fritzson, Don McKay, and Robin McEntire. 1994. “KQML as an Agent
Communication Language.” In Proceedings of the Third International Conference on Information
and Knowledge Management, 456–463. New York: ACM.
[4] Necula, George C. 1997. “Proof-Carrying Code.” In Proceedings of the 24th ACM
SIGPLAN-SIGACT Symposium on Principles of Programming Languages, 106–119. New York:
ACM.
[5] Martin, David, Massimo Paolucci, Sheila McIlraith, Mark Burstein, Drew McDermott, Deborah
McGuinness, Bijan Parsia, Terry Payne, Evren Sirin, Naveen Srinivasan, and Katia Sycara. 2004.
38


<!-- page 39 -->

“Bringing Semantics to Web Services: The OWL-S Approach.” In Semantic Web Services and Web
Process Composition, 26–42. Berlin: Springer.
[6] Fielding, Roy T. 2000. Architectural Styles and the Design of Network-based Software
Architectures. PhD diss., University of California, Irvine.
[7] Szabo, Nick. 1997. “Formalizing and Securing Relationships on Public Networks.” First Monday 2
(9).
[8] Uesato, Jonathan, Nate Kushman, Ramana Kumar, Francis Song, Noah Siegel, Lisa Wang,
Antonia Creswell, Geoffrey Irving, and Irina Higgins. 2022. “Solving Math Word Problems with
Process- and Outcome-Based Feedback.” arXiv:2211.14275.
[9] Lightman, Hunter, Vineet Kosaraju, Yura Burda, Harrison Edwards, Bowen Baker, Teddy Lee,
Jan Leike, John Schulman, Ilya Sutskever, and Karl Cobbe. 2023. “Let’s Verify Step by Step.”
arXiv:2305.20050.
[10] Popper, Karl R. 1959. The Logic of Scientific Discovery. London: Hutchinson.
[11] Ashby, W. Ross. 1956. An Introduction to Cybernetics. London: Chapman and Hall.
[12] Shapiro, Carl, and Hal R. Varian. 1999. Information Rules: A Strategic Guide to the Network
Economy. Boston: Harvard Business School Press.
[13] Nakamoto, Satoshi. 2008. “Bitcoin: A Peer-to-Peer Electronic Cash System.” Unpublished
manuscript, distributed via cryptography mailing list.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the Verdict—The
Residual Structure of Machine Decidability and the Mechanism of Temporal Leakage.” Zenodo.
https://doi.org/10.5281/zenodo.24991236.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict and the
Reach of Truth—the Residual Operator, Temporal Leakage and the Invariant Core.” Zenodo.
https://doi.org/10.5281/zenodo.24991535.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine
Proof—Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of
Understanding.” Zenodo. https://doi.org/10.5281/zenodo.24994039.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of Evolution—Selection
Circuits, Multi-Level Granularity, and the Clearing House of a Silicon Ecology.” Zenodo.
https://doi.org/10.5281/zenodo.24994618.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the Protocol
Layer after Artificial Intelligence—Verdicts, Review, and Machine Settlement.” Zenodo.
https://doi.org/10.5281/zenodo.25009591.
39


<!-- page 40 -->

Appendix A: Note on Rechecking
For closed-form readings the procedure is: compute the value along path one from the
definition and along path two from an equivalent form, and declare failure if the
difference exceeds ten to the minus twelve. Where the text writes that the difference is
zero, both values were obtained along the two paths separately.
For statistical readings the procedure is: generate the synthetic sample from a fixed
seed, and compute the rank correlation twice, once by the
sum-of-squared-rank-differences formula and once from the definition; the two values
must agree.
A reminder on measure: coverage and reliability may not be merged, and the
closed-loop ratio serves comparison only and never as a score.
Appendix B: Six Fixed Vectors
First: coverage three tenths and false detection zero should give a closed loop of zero
point three zero. Second: coverage nine tenths with five per cent false detection should
give a closed loop of zero point eight five five and bad settlement of zero point zero four
five.
Third: with an amplification factor of zero point six and an injection of five per cent,
the steady value should be zero point one two five, and ten rounds should approach it.
Fourth: the recomputation cost index at length twenty should be zero point three three
three three, and at two hundred and forty, four point zero.
Fifth: concentration should be one when a single party holds everything and zero point
two five when four parties share equally. Sixth: the prediction interval should run from
five per cent to forty per cent with a width of zero point three five.
Appendix C: Terms
Satisfaction predicate: an executable expression that gives a zero-one answer to whether
this performance holds. Dispute predicate: a rule executor that returns uphold, revise
or escalate on an evidential dispute.
Three grades: fully machine-decidable, mixed, undecidable. Degenerate state: the
stable form in which, the verdict being absent, settlement retreats to the application
layer and addressing retreats to a directory service.
Three confusions to avoid. First, a description is not a verdict: the former matches, the
latter settles. Second, coverage is not reliability: the former is quantity, the latter
40


<!-- page 41 -->

quality. Third, cross-layer is not layerless: cross-layer says a primitive does not belong
to a single layer.
Appendix D: Recheck List
Four steps. Step one: take coverage zero point three and false detection zero, and check
the closed loop of zero point three zero. Step two: take coverage zero point nine and
false detection zero point zero five, and check the closed loop of zero point eight five five
together with bad settlement of zero point zero four five.
Step three: take the amplification factor zero point six and the injection zero point zero
five, and check the steady value of zero point one two five. Step four: take lengths
twenty and two hundred and forty, and check the cost indices zero point three three
three three and four point zero.
All four steps can be done with pen and paper. Where a value disagrees with Chapter 8,
check the measure first, namely whether coverage is a share of instances or of amounts,
and then the direction of false detection, namely whether false rejection is included.
Appendix E: Supplementary Material and Reachable
Coordinates
The machine-checking engine and the reading ledger of this paper are submitted with
the manuscript as supplementary material: recheck.py, shared by papers A to G,
written in the standard library alone and depending on nothing third-party, and
readings-C.csv, the ledger of this paper. The first twelve characters of the SHA256 of
recheck.py are 18a75f8b649d, and of readings-C.csv ab33c71e2a14.
To recheck: run recheck.py under Python 3; the script prints the target value and the
computed value for every check and ends with ALL PASS or HAS FAIL. The four
columns of readings-C.csv are index, item, reading and status, where status takes one
of computed, dual-label, synthetic and design, so that a reader can tell a
recomputable reading from a synthetic or design one.
One point must be stated: for entries marked synthetic or design, this paper claims
only that they were generated to design parameters, not that they come from a real
corpus; entries marked computed can be recomputed by recheck.py, and if the
recomputation disagrees with the ledger the script governs and a line is appended to the
falsification and correction record.
41


<!-- page 42 -->

Appendix F: The Arithmetic of the Readings
This appendix writes out the arithmetic behind the nine readings of Chapter 8, so that
a reader can reproduce each number with pen and paper before running the script of
Appendix E. Every coefficient below is a stipulation of the model and none is a
calibrated value; what the appendix adds is the step between the stipulation and the
reported figure.
F.1 The closed-loop ratio as a product. Reading 8.1 takes the closed-loop ratio as
coverage times one minus the false-detection rate, r = c (1 −f), and the bad-settlement
ratio as b = c f. The two are complements inside the covered part: r + b = c, which is
why the pair is always reported together and why neither column alone is a health
measure. The three rows evaluate as 0.3 × 1 = 0.30; 0.5 × 1 = 0.50; and
0.9 × 0.95 = 0.855 with 0.9 × 0.05 = 0.045. The partial derivatives are ∂r/∂c = 1 −f
and ∂r/∂f = −c, so at coverage 0.9 one point of false detection costs 0.9 of closed loop
while one point of coverage buys only 0.95: the exchange rate is about nine to one, and
it is the numerical content of the ordering that reliability comes before coverage.
F.2 The accumulation sequence. Reading 8.2 iterates xn+1 = 0.6 xn + 0.05 from
x0 = 0. The solution is the geometric sum
xn = 0.05
n−1
X
k=0
0.6k = 0.05
0.4 (1 −0.6n) = 0.125 (1 −0.6n) ,
whose limit is the steady value 0.05/0.4 = 0.125. The first five terms are 0.05, 0.08,
0.098, 0.1088 and 0.11528, and the tenth is 0.125 (1 −0.0060466176) = 0.1242441728.
The residual at round ten is 0.0007558, less than one per cent of the steady value, which
is what “already close to it” means numerically: the transient is short because the
amplification factor is far below one, and the reading is a statement about that factor
and not about any network.
F.3 The recomputation cost index. Reading 8.5 takes the index as the token count
of a criterion divided by a benchmark count of sixty, that is ι = L/60. The four
reported points are 20/60 = 0.3333, 60/60 = 1.0, 120/60 = 2.0 and 240/60 = 4.0; the
index is linear in length by construction, and the only thing it asserts is that a
twelvefold longer criterion costs twelvefold more to recheck. The decision rule attached
to it compares the index with the cost of performance, and review becomes routine only
when ι/ιp < 1; at equality review happens only inside a dispute.
F.4 Concentration as a sum of squares. Reading 8.6 measures addressing
concentration by H = P
i s2
i over shares si that sum to one. A single holder gives
H = 1; three holders at 0.6, 0.3 and 0.1 give 0.36 + 0.09 + 0.01 = 0.46; four equal
holders give 4 × 0.0625 = 0.25. Two bounds are worth writing down: by Cauchy’s
inequality H ≥1/n with equality exactly at equal shares, and H ≤1 with equality
exactly at monopoly, so the index is confined to [1/n, 1] and its reciprocal 1/H, the
effective number of holders, runs from 1 to n. The index checks constraint one only: it
says whether addressing rights are monopolised, and says nothing about whether
attribution is heterogeneous.
F.5 The prediction interval. Reading 8.8 reports the two ends and the width. With
a lower end of 0.05 and an upper end of 0.40 the width is 0.40 −0.05 = 0.35 and the
centre is 0.225. The three numbers are not independent: the width is the difference of
the ends, and the centre is their arithmetic mean, so a reader who checks one of them
can derive the other two. An interval of this kind is an interval estimate of a design
42


<!-- page 43 -->

parameter and not a measurement of any corpus, and it may not be quoted as a
confidence interval, since no sampling distribution stands behind it.
F.6 The distribution over the three grades. Reading 8.3 reports 96 tasks in the
fully machine-decidable grade, 108 in the mixed grade and 96 in the undecidable grade,
on a sample of 96 + 108 + 96 = 300. The proportions are 0.32, 0.36 and 0.32; they were
fixed by the design quota before the sample was generated, so the reading measures
reproducibility of the assignment and not the prevalence of the grades anywhere. That
is why the agreement of two labellings, 300 out of 300, is reported next to the
distribution and not instead of it: agreement establishes that the rule is stable, not that
the rule is right.
F.7 What this appendix does not do. It does not calibrate. The four coefficients
used above, 0.6 for amplification, 0.05 for injection into the loop, 60 for the benchmark
count and the design quota of the sample, are all stipulations chosen so that the
arithmetic closes; a real network would replace them with measured values and would
then have to defend the measurement. The distance between a stipulation and a
measurement is exactly the space of the open accounts of Section 9.3, and no number in
this appendix should be read across that distance.
43



<!-- page 1 -->

AI Verdicts I; The Application-Layer Entrance after
Artificial Intelligence - Agentic Consumption, Agentic
Search, AI-Native Games and the Personal Avatar
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
Application-layer business after artificial intelligence is centred not on a stronger
single model but on a delegable goal. Users no longer buy only answers; they hand
part of the searching, filtering, negotiating, executing and following up to an agent.
This paper examines four application-layer businesses that have a real entrance:
agentic consumption, agentic search, AI-native games and the personal avatar.
What the four share is that the user is withdrawn from step-by-step operation
and turned towards the statement of a goal, the setting of bounds and the accep-
tance of a result; what separates them is willingness to pay, the degree to which
a result can be verified, dependence on platforms and the risk of liability. The
paper proposes a screening framework of seven variables: task frequency, paying
party, verdict on the result, execution interface, reversibility of loss, risk of platform
blockade and unit cost of inference.
On that basis the earlier feasible directions are not generalised personal life
agents but vertical procurement agents that quantify saved money or hours, answer
services whose evidence can be rechecked, and small-scale AI-native games; the
personal avatar has long-term value but is more tightly constrained by identity,
privacy and the platform entrance. The long-term ceiling of the application layer
depends on whether it can connect the front-end relation with the user to a back-
end performance that can be verified; if task, data, identity and settlement are all
closed inside one operator, it is still the platform mode.
Keywords: application-layer agent; agentic consumption; agentic search; AI-native game;
personal avatar; verifiable result; business model
1
Introduction
1.1
Two generations: from dialogue to delegation
The first generation of large-model applications was mostly dialogue. A user asked a
question, the model answered, and a person decided whether to adopt the answer. The
1


<!-- page 2 -->

second generation turns to delegation: the user states a goal, a budget, preferences and
constraints, and an agent carries out searching, planning, calling tools, producing results
and following up.
The change looks like a change of interaction and is in substance a change of the
commercial object.
A dialogue product sells information and generative capacity; a
delegation product sells the completion of a stretch of work on behalf of the user. The
former is priced by seat or token, and only the latter can conditionally be priced by task,
by result, by hours saved or by money saved.
Charging by result does not hold automatically. An agent is fit to turn from a chat
assistant into a task agent only when the user can state the goal clearly, the system
can reach an execution interface, the result can be checked, and the loss of failure can
be contained. The four conditions are the criteria used repeatedly in the chapters that
follow.
1.2
The boundary between the application layer and the pro-
tocol layer
The application layer faces people, and revenue comes from subscription, per-use fees,
transaction commission, enterprise service fees or content consumption; the protocol layer
faces collaboration among nodes, and revenue comes from verdicts, review, settlement,
addressing and credit. This paper discusses only the former, and marks for each business
how it might connect to the latter.
A mature application-layer product may appear as follows: at the front a person
sets the goal, at the back several external nodes complete subtasks, and the criterion of
acceptance decides whether settlement happens. What the user sees is the entrance, and
what the network completes is the performance. This form is the long-term direction
argued here, and it is not the necessary path of an early product.
1.3
Four entrances and one common structure
The four entrances answer four needs: choose for me, check for me, generate an experience
for me, and handle my stream of information for me.
Their common structure has three segments: goal, bounds and acceptance. The goal
is stated by a person, the bounds are drawn by authorisation, and acceptance is completed
by a verdict. With any segment missing the product falls back to a tool or to content,
and pricing by result loses its ground.
1.4
The limits of this paper
This paper does not predict that all four will succeed. They are entrances with structural
plausibility, and success depends on execution, channels, cost, regulation and platform
competition. No market-size figures are used, and active users are not taken as evidence
that a network has formed.
This paper does not argue for the rapid removal of humans from high-risk tasks, and
does not treat protocol compatibility as a moat. Supporting a standard shows only that
a system can connect, not that a user is willing to pay. This paper constitutes no legal,
compliance or investment opinion.
2


<!-- page 3 -->

1.5
Terms
Delegation means that a user hands the goal and the bounds of a stretch of work to a
system while keeping the right of acceptance. Level of authorisation means the range of
actions a system may take on its own, from advising only to committing on the user’s
behalf. Verdict means the basis on which a result is judged acceptable, which may be a
programmatic test or a standard of manual acceptance written in advance.
Saving means the difference of cost or hours against a baseline set by the user, and it
must be accountable, recheckable and writable into the terms of charging; a saving that
cannot be accounted for is a marketing phrase and is not adopted here as a criterion.
1.6
Position relative to neighbouring protocols
A connection protocol lets agents discover and call tools and data sources and solves
whether an external object can be reached; a collaboration protocol lets agents discover
each other, dispatch tasks and report status and solves whether work can be dispatched;
a payment protocol lets a request carry a transfer of value and solves whether money can
move; the draft trust registry registers identity, reputation and verification as composable
registries and solves whether records can be cited across platforms.
All four are upstream: connect, dispatch, carry, register. The application layer is
downstream: it faces people, translates a person’s goal into a task, and hands the task
to the infrastructure upstream. The application layer is therefore not a lower version of
the protocol layer but its entrance on the side of demand.
The experiments in agentic consumption of 2025 and 2026 have already demonstrated
the stratification. A chat entrance is good at understanding a need, organising preferences
and comparing candidates; merchant systems still hold inventory, price, tax, payment,
logistics and after-sales. Once entrance and performance are stratified, the value of the
application layer concentrates on understanding the need and organising candidates, not
on completing the transaction for the merchant.
The practical consequence of this position is that the moat of the application layer
lies not in the model but in the user’s goals and the records of acceptance. The former
decides who initiates a task, the latter who can deposit credit.
1.7
Three kinds of reader
The business judge can use the five-part checklist of Chapter 3 to check whether a product
has the form of delegation, and the seven variables and four degenerations of Chapter 9
to separate a real entrance from a shell.
The engineer can use the entries of Chapters 4 to 7 as design constraints, especially
the authorisation whitelist, the anchoring of the verdict and the ceiling of a single session;
all of these convert into requirements.
The researcher can recompute with the measures of Chapter 2 and the readings of
Chapter 8 and take over through the six open problems of Section 9.7. The three share
one discipline: conditional judgements are not assertions of necessity.
1.8
Three preliminary conventions
Convention one: an agent means a program that issues requests to external systems on
behalf of a user and bears the consequences, and does not include an internal assistant
3


<!-- page 4 -->

that only generates text. The difference lies in the right to execute and in the attribution
of consequences.
Convention two: an entrance means the place in an interface where a user initiates
a goal, and does not include aggregation of search results and advertising slots. The
difference lies in whether the subsequent chain of tasks is taken up.
Convention three: a verdict means a conclusion about an external object that a third
party can check, and does not include a statement of subjective preference. The difference
lies in checkability.
The three conventions exclude a set of common objects: a meeting-minutes generator
is not an agent, since it has no external execution; a price-comparison plug-in is not an
entrance, since it does not take up the chain of tasks; a recommendation ranking is not
a verdict, since it cannot be checked. What remains falls inside the range of this paper.
1.9
The boundary of three adjacent judgements
Against the entrance is traffic: traffic measures visits and an entrance measures the taking
up of goals. The former can be bought, the latter must be accumulated through verdicts.
Against an agent is automation: automation measures the replacement of labour and
an agent measures the bearing of consequences. The former raises efficiency, the latter
transfers responsibility.
Against a game is content: content measures consumption and a game measures the
budget of interaction. The cost of the former lies in production, that of the latter in
running.
The common point is that the left sides are quantities and the right sides are structural
positions. This paper discusses only the right sides; the quantities on the left may serve
as outcomes and not as definitions.
2
The External Ledger and Machine Records
This chapter registers the ex ante form, observational measure and decision procedure of
every empirical assertion in the paper. The rulebook is frozen on the registration date
and after the freeze no clause accepts retroactive adjustment; the chapter is read-only in
later construction and review.
2.1
Six measures
Record 2.1 (Saving in money and in hours). Saving in money is the difference of cost
against a baseline set by the user; saving in hours is the difference of working time against
the same baseline. Both must be accountable per task and not estimated by the month.
[Measured]
Record 2.2 (Hit rate and correct refusal). The hit rate is the proportion of delivered
answers judged to satisfy the acceptance condition; the rate of correct refusal is the
proportion of samples that ought to be refused and were refused. The two are counted
apart, because a high hit rate can be obtained by answering too much. [Measured]
Record 2.3 (Rate of lost control). The rate of lost control is the proportion of generated
content that breaks a setting, violates a rule or cannot be recovered, counted per session
or per conversation. [Measured]
4


<!-- page 5 -->

Record 2.4 (Level of authorisation). The level of authorisation is the range of actions a
system may take on its own, in four grades: advise only, may draft, may execute low-risk
actions, may represent over the long term. The grade must be stated and may not be
replaced by a degree of intelligence. [Measured]
2.2
Two ex ante assertions
Record 2.5 (Assertion one). Among the four entrances, early cash flow is more likely
to come from vertical scenes with a clear paying party and accountable savings than from
generalised personal life agents. The test compares the payback period per client and the
renewal rate of the two kinds of product. [Measured]
Record 2.6 (Assertion two). The long-term ceiling of an application-layer product de-
pends on whether it connects the front-end relation with the user to a back-end perfor-
mance that can be verified; a product that only accumulates chat logs cannot accumulate
portable assets. The test inspects whether its records contain the four items of goal, bounds
of authorisation, process of execution and outcome of acceptance. [Measured]
Record 2.7 (Opportunity cost). Neither assertion carries a uniform threshold, because
the four entrances differ too much in amount, risk grade and legal jurisdiction, and a
uniform threshold would produce false precision. [Measured]
Only two assertions are registered here. The third judgement invoked in Sections 2.4
and 2.6 rests on Reading 8.7 and is not an assertion registered in advance; it therefore
does not enter this ledger and does not occupy a record number in Chapter 2, and is
called the third judgement throughout.
2.3
The decision procedure and zero backfill
Record 2.8 (Decision by third parties). After the window closes, any third party able to
reproduce the measures holds the right of decision, and the process is independent of the
author. Registration state: proposed, unverified. [Measured]
Record 2.9 (No backfill). The entries of this chapter are not backfilled, replaced or
deleted after the registration date; a typographical error is handled by adding an erratum
entry beside the original. [Measured]
Record 2.10 (Boundary). This chapter contains no conclusion text; a dispute about
a measure requires checking a document, a dispute about a conclusion requires checking
Chapters 3 to 7 and Chapter 9. [Measured]
2.4
Antecedent evidence for the three judgements
The antecedent evidence for assertion one is the agentic shopping pilots of 2025 and 2026:
the entrance completes the understanding of the need and the organisation of candidates,
while performance is still carried by merchant systems, so the two ends divide rather than
merge. This agrees with the judgement that entrance and performance are stratified.
The antecedent evidence for assertion two is the closure of rating data: the ratings of
one product on different platforms cannot be cited across them, so credit cannot migrate;
this is precisely why the value of an entrance depends on goals and records of acceptance.
5


<!-- page 6 -->

The antecedent evidence for the third judgement is the structure of content cost: the
cost of one generation is measurable and the number of generations per session can be
capped, so gross margin can be controlled at the design stage; this agrees with the view
that the key of the game layer is cost control.
All three are antecedent observations and constitute no proof. Their use is to move
the assertions from imagined to testable and to point the tests towards the open problems
of Section 9.7.
2.5
The way the external ledger records
This chapter registers external evidence only: the public records retrievable as of the time
of writing, 8 December 2026. The way of retrieval and the order of reading do not affect
the registration, which records the fact shown by a record and not the interpretation of
this paper.
Records are filed in three kinds: product facts, meaning that a feature has shipped or
been withdrawn; regulatory facts, meaning that a rule has taken effect or been repealed;
and market facts, meaning the size or the price of a class of transaction. The three are
numbered apart and not mixed.
The use of filing is to give the assertions of the later chapters a traceable starting
point. A reader who disagrees with an assertion may check the corresponding record
first; if the record is correct and the interpretation differs, the disagreement is scholarly
and not a defect of evidence.
2.6
The refutable form of the three judgements
Assertion one is weakened if entrance and performance are observed to merge over the
long term and to be more efficient together. No such record exists at present.
Assertion two is weakened if credit can migrate across platforms without friction.
Cross-platform ratings still cannot be cited.
The third judgement is weakened if content cost does not rise with the volume of
generation. In fact one generation has an explicit unit price, so that condition does not
hold.
The point of writing the conditions of refutation is not to predict the future but to
state under which observation this paper is willing to concede. An assertion that will not
state its condition cannot be tested.
3
The Logic of Revenue and the Goal Interface
The basis of an application-layer agent business is a screening formula, not a measurement
model. This chapter gives the formula, then the five parts of the goal interface, and finally
the correspondence between the ladder of trust and the mode of charging.
3.1
The screening formula
Proposition 3.1 (The four-fold decomposition of willingness to pay). Willingness to
pay decomposes into the product of the pain of the task, the frequency of the task and the
credibility of the result, minus the friction of use and the loss of failure. The expression
6


<!-- page 7 -->

serves screening and not measurement: where any term is too low, the product should not
charge in the form of delegation. [Verified]
Preserved meaning. This turns whether a direction can be charged for from an intu-
ition into four items checkable one by one, of which the loss of failure is the most often
overlooked. Easily misread as: Thinking that the formula can compute revenue. It
discriminates a direction and produces no amount.
The use of the formula is exclusion. A task of low pain and high frequency, such as a
daily digest of news, suits free access or a very low subscription; a task of low frequency
and high pain, such as a move of house once a year, suits a high one-off price; a task of
low credibility suits no charging by result at all.
The largest value of the formula lies in its last term. The same task can differ several
times in willingness to pay between a setting where loss is reversible and one where it is
not, because a user paying for delegation is in fact buying the assurance that failure will
not be too bad.
3.2
The five parts of the goal interface
Proposition 3.2 (The five parts of the goal interface). The form of delegation holds
only when five parts are available at once: the statement of the goal, meaning what is
wanted, what is unacceptable, the budget and the deadline; the bounds of authorisation,
meaning the line between advising, executing and requiring confirmation; the execution
interface, meaning the objects that can be reached; the verdict on the result, meaning the
criterion of acceptance; and the fallback of liability, meaning withdrawal, refund, takeover
and dispute. With any one missing the product falls back to an advising tool. [Verified]
Preserved meaning.
This splits whether delegation is possible into five itemisable
parts, so that product design has a checklist. Easily misread as: Thinking that the
verdict is the part most often missing. The part most often missing is the bounds of
authorisation, which decide the attribution of liability.
Of the five, the bounds of authorisation are the easiest to blur. The blur appears as a
system will ask the user, without stating which actions must be confirmed; once an error
occurs the allocation of liability cannot be traced and the trust of the user collapses with
it.
3.3
The ladder of trust
Proposition 3.3 (The ladder of trust cannot be skipped). Authorisation proceeds through
four grades, filter, draft, execute and represent, and skipping a grade makes the user
mistake technical capacity for authorisation. Any product that skips the accumulation
loses its user at the first action of high liability. [Verified]
Preserved meaning. This writes the expansion of authorisation as an ordered process,
so that when automation is permitted has a criterion. Easily misread as: Thinking
that a higher proportion of automation is better. Automation should expand only when
the loss of failure is below the cost of trust.
The practical meaning is that the sequence of features should follow the sequence of
authorisation. Filter first, at zero risk, then draft, which can be withdrawn, then execute,
which can be reversed, and last represent, which must be disclosed. When the sequence
is disordered, the user answers being too capable with not daring to use it.
7


<!-- page 8 -->

3.4
Charging and automation
Proposition 3.4 (Charging follows the level of authorisation). Advising only corresponds
to subscription; drafting corresponds to payment per use; executing corresponds to pay-
ment per task or as a share of the saving; representing corresponds to a long-term retainer.
A mode of charging above the level, such as charging by result while only advising, lacks
a basis; a mode below the level, such as charging a subscription while executing, cannot
cover cost. [Verified]
Preserved meaning. This binds pricing to authorisation, so that the charge has a
structural basis. Easily misread as: Thinking that one may charge by result first and
add authorisation later. The order is reversed, and revenue appears before responsibility.
The consequence is that the structure of revenue changes as authorisation expands. An
early subscription is stable with a low ceiling; payment per task in the middle fluctuates
but has a high ceiling; a long-term retainer is stable and can carry credit revenue on top.
The three are not alternatives but three segments of one ladder.
3.5
Failure modes of the five parts
Failure of the goal statement: the user cannot say what is unacceptable, the system can
only guess, and a wrong guess means rework. The remedy is to template the goal and
make the budget, the deadline and the exclusions mandatory fields.
Failure of the bounds: the interface says the system will ask, without stating which
actions must be confirmed. The remedy is a whitelist of actions that require confirmation,
for instance payment, commitment, public statement and deletion.
Failure of the interface: the interface can be read but not written, so the system can
only advise. The remedy is to admit the advising form first and then, along the ladder,
add the capacity to write.
Failure of the verdict: the standard of acceptance is written in a manual rather than
in the system. The remedy is to make the verdict executable or at least checkable.
Failure of the fallback: there is no path of withdrawal when something fails and the
user can only complain. The remedy is to attach a path of reversal or compensation to
every automated action.
The order of the five is not arbitrary. The first two occur at the human interface, the
middle one at the system interface, and the last two after the event; they correspond to
the three lines of product, engineering and legal work, and with any line missing the form
of delegation is incomplete.
3.6
The place of the verdict among the five
The verdict is not one of the five but the hinge that connects the other four. The goal
statement decides what the verdict says; the bounds decide when it is evaluated; the
interface decides whether it can be evaluated automatically; the fallback decides who
bears the consequence when it fails.
The practical meaning is that however good the verdict is, it can only be evaluated by
hand if the interface is read-only, and it can only produce disputes rather than settlement
if the fallback is missing. The quality of the verdict and the quality of the other four
therefore stand in a relation of multiplication and not of addition.
8


<!-- page 9 -->

The multiplication explains a common phenomenon: a product whose verdict is ac-
curate in a demonstration is disputed after launch. The cause is usually not the verdict
but the interface and the fallback, since the verdict has been used where it cannot take
effect.
3.7
Two kinds of shell
Shell one: a chat box with buttons. The interface looks able to act, but the user must
complete the last step in an external system; the chain of delegation breaks at the point
of delivery and therefore does not hold.
Shell two: an interface that is connected but has no verdict. The system can place
an order and cannot say why this counts as success; when a dispute arises only customer
support can explain, and the absence of the verdict makes delegation unsettleable.
There is one test for both: whether, on failure, the system can give a checkable verdict
and bear the consequence. If it can, the product has entered; if not, it is a shell. The
beauty of the interface is irrelevant to this.
3.8
The cost comparison of delegation and agency
Delegation has three cost items: clarifying the goal, writing the verdict, and providing
the fallback. Agency has three others: connecting interfaces, handling exceptions, and
keeping evidence.
Of the six, writing the verdict and keeping evidence are the hardest to compress,
because they decide whether a dispute can be resolved at low cost. The other four can
be spread with scale.
The comparison explains a division in the industry: products that can bear the cost of
writing verdicts move to charging by result, and those that cannot charge a subscription
only; the ceiling of the latter is set by the subscription price and has nothing to do with
capacity.
3.9
The assembly order of the five parts
Order one: write the verdict first and the goal statement second. Once the verdict is
fixed the goal statement knows which constraints to put in the template.
Order two: fix the bounds of authorisation before connecting the execution interface.
If capacity precedes bounds, a product grows capacity first and adds limits afterwards,
which is risky.
Order three: connect the fallback of liability last. The path of fallback depends on the
shape of the first three: the verdict decides the condition of fallback, the bounds decide
its range, the interface decides its means.
What happens when the order is reversed: connecting the interface before the verdict
leaves the product for long in a state of being able to execute without being able to
explain; adding the fallback before the bounds usually produces terms that do not match
the actual risk.
3.10
The acceptance checklist
Ten items: does the goal template contain the budget, the deadline and the exclusions;
does the verdict carry a number and can it be checked; does the whitelist state which
9


<!-- page 10 -->

actions require confirmation; does the quota cover amount, number and recipients; is the
validity stated; does a window of withdrawal exist; is the bearer of fallback written down;
is evidence kept and reviewable; is disclosure made at the first contact; does revocation
cancel the credential as well as the permission.
Any missing item is exposed in a dispute. Without the first three the form of dele-
gation does not hold; without the middle four the loss is uncontrolled; without the last
three the external relation breaks first.
The checklist is for self-inspection and not for scoring. A score invites filling in the
form, an inspection exposes the gap; the advice here is to work through the gaps in order
rather than through the scores.
Figure 3.1: The five parts of the goal interface and the one ladder behind them. The verdict sits
between the goal and the fallback; the rung of authorisation decides which mode of charging is
legitimate.
1 goal statement
what is wanted, what is un-
acceptable, budget, deadline
2 bounds of authorisation
advise, execute, or must be confirmed
3 execution interface
the objects that can actually be reached
4 verdict on the result
the hinge: everything else is read through it
5 fallback of liability
withdrawal, refund, takeover, dispute
the ladder and the price
advise only →subscription
draft →per use
execute →per task or share of saving
represent →long-term retainer
same rung
Reading: the verdict is the hinge because it is where the other four meet.
A product missing bounds or fallback can still be sold, and only as a tool.
Reading 3.5 (Figure 3.1). The drawing is read downwards and then across. Each arrow
is a condition of the next part, and the horizontal arrow is the one that decides the price;
a product whose price is off the ladder is charging for a rung it has not climbed.
4
Agentic Consumption: From Recommendation to
Delegated Procurement
Agentic consumption is the easiest opportunity of the application layer to understand. A
user no longer searches page by page but hands the budget, the preferences, the setting
of use, the delivery time and the after-sales requirement to an agent; the system filters
candidates, checks prices, confirms stock, computes discounts, recommends an order and
where necessary executes the purchase and follows up.
10


<!-- page 11 -->

4.1
Three forms
Proposition 4.1 (Three forms of agentic consumption). A consumption-advice agent
only discovers, filters and explains, does not place orders, and earns from subscription,
membership or referral. A delegated-procurement agent places orders within authorisa-
tion, tracks logistics, handles returns and reviews spending, and earns from membership,
enterprise service fees or a share of the saving. An enterprise-procurement agent serves
small firms and departmental purchases, outputs an auditable record of procurement, and
has the clearest paying party and the most quantifiable saving. [Verified]
Preserved meaning. This splits agentic consumption into three depths of authorisation,
so that the business model and the boundary of liability correspond one to one. Easily
misread as: Thinking that the three are stages of evolution. They are three parallel
grades, not three necessary phases.
The distribution of risk differs. The advice agent has the lowest risk and the weakest
differentiation, since platform search and content platforms can offer something similar;
the delegated agent carries risk in authorisation and after-sales; the enterprise agent
carries risk in understanding industry process and in the length of the sales cycle.
The elasticity of revenue differs as well.
The advice agent lives on subscription,
stable with a low ceiling; the delegated agent on a share, high ceiling but requiring
an accountable baseline; the enterprise agent on contract, high unit price but long cycle.
4.2
The early landing point
Proposition 4.2 (Vertical first). Agentic consumption should not start from a general-
purpose personal assistant but from vertical scenes with clear task boundaries: enterprise
travel, office supplies, standard industrial goods, hotels and flights, renewal of software
subscriptions, and low-value high-frequency replenishment. Their common point is an
explicit budget, an explicit specification, comparable quotations and a recheckable delivery.
[Verified]
Preserved meaning. This turns which scene to choose from a judgement about a track
into a judgement about four conditions. Easily misread as: Thinking that vertical
is only about focus. Its real function is to make the verdict writable and the saving
accountable.
The reverse examples are equally clear. Gifts, fashion matching and strongly aesthetic
goods suit a recommendation entrance and do not easily form a fully automatic delegation
early, because whether something suits lacks a criterion that can be written into a verdict.
A further implicit condition of vertical choice is the availability of data. Specifications
and quotations must be readable by the system; if the key parameters appear only in
private conversations with merchants, the verdict cannot close and automation stops at
advising.
4.3
The semi-automatic loop
Proposition 4.3 (Five links of the semi-automatic loop). A minimal viable product
should make find, explain, confirm, execute and track a continuous chain: the user enters
a budget and a deadline, the system outputs three candidates each with price, delivery,
return, risk and reason, the user confirms and an order proposal is generated, and the
11


<!-- page 12 -->

order and the after-sales nodes enter a tracking panel. Unattended operation is not sought
early. [Verified]
Preserved meaning. This writes semi-automatic as five concrete links, so that an early
product has a deliverable form.
Easily misread as: Thinking that semi-automatic
means insufficient capacity. It is the second rung of the ladder of trust, deliberately so.
Of the five links, explanation is the easiest to make decorative. A useful explanation
can be used by the user to check, for instance by stating the validity of a quotation and
the basis of shipping; an explanation that cannot be used to check is only talk.
Tracking decides repurchase. The pain of procurement often lies not in placing the
order but in arrival and after-sales; an agent without tracking earns a one-off referral fee
and cannot earn a long-term service fee.
4.4
Four risks
Proposition 4.4 (Four risks of agentic consumption). Platform-interface risk: goods,
stock, payment and after-sales data depend on a single platform, whose change of policy
can cut the business. Liability risk: when a recommendation or an order is wrong the
user demands an explicit settlement. Conflict of interest: charging the user and taking
commission from the merchant at once puts the ranking in question. Truth of data: prices,
stock, tax, freight and delivery dates expire, and the confidence of the discovery stage is
carried into a wrong checkout. [Verified]
Preserved meaning. This names the four kinds of risk so that design and contract can
hedge each one. Easily misread as: Thinking that only the technical interface is at
risk. The three non-technical risks are more often fatal.
The four share one direction of hedging: reversibility. Wherever an action can be
reversed, risk is absorbed by withdrawal; wherever it cannot, risk must be carried by
contract and insurance. The boundary of automation in agentic consumption is therefore
decided in essence by the capacity to reverse.
The protocols of agentic commerce tested in 2025 and 2026 give one lesson: the
entrance of discovery and the performance of the transaction can be stratified. A chat
entrance is good at understanding the need, organising preferences and comparing can-
didates; merchant systems still hold stock, price, tax, payment, logistics and after-sales.
The more realistic position of the application layer is to build the relation with the user
where the need is understood and candidates are organised, and to return execution to
merchants or performing nodes through a standard interface.
4.5
Four practical rules of charging
Rule one: the baseline price must be set by the user and recorded. Without a baseline the
saving cannot be accounted and the clause of sharing becomes a unilateral interpretation.
Rule two: the recognition of a saving must include a condition of quality. Buying an
unacceptable good at a lower price is not a saving, so the clause of sharing must bind to
a passed acceptance.
Rule three: the rule of refund must state its trigger and its timing. An error at the
stage of recommendation and an error at the stage of execution carry different liability,
and the clauses should be written apart.
Rule four: commission must be disclosed and accounted separately from the user’s
fee. Where one transaction carries both a service fee from the user and a commission
12


<!-- page 13 -->

from the merchant, the degree of disclosure decides trust; non-disclosure yields a higher
short-term margin and a lower long-term repurchase.
The four share one point: they turn saving from a marketing word into a contractual
object that can be accounted, disputed and refunded. Without them, sharing a saving is
sharing a narrative.
4.6
Three traps in data
Trap one: expired prices. When the validity of a quotation is shorter than the procure-
ment cycle, the user sees a different price at checkout from the one at recommendation;
such an error is attributed to an unreliable agent and is in fact a problem of the time of
the data.
Trap two: inconsistent bases of freight. When prices with and without tax, or with and
without shipping, are mixed, the comparison is incomparable, and an apparent cheaper
may be a difference of basis.
Trap three: phantom stock. Showing stock and failing at checkout is the most trust-
damaging failure of an agent, and its root is usually a stale cache rather than a wrong
judgement.
The common remedy is to stamp every datum with a time and a basis label and to
show both in the table of candidates. A user accepts old data and does not accept data
of unknown origin.
4.7
Two segments of the trust staircase
Segment one: from recommendation to prefilling. The user allows the system to prefill
forms and prepare candidates while still clicking submit. The cost of error is low and can
be absorbed by cancelling.
Segment two: from prefilling to signing. The user allows the system to place orders
within a quota. The cost of error is high and needs the three of quota, whitelist and
withdrawal.
There is no third path between the two. A product that skips the first segment loses
all authorisation after the first error; a product that stays in the first segment has a
margin limited by the service fee for good.
4.8
Three reasons for vertical first
Reason one: density of verdicts. In a vertical field the standard of acceptance is narrow
and explicit and the verdict is easy to write; in a general field it is broad and vague and
the verdict is hard to write.
Reason two: availability of data.
In a vertical field stock, price and compliance
requirements have stable sources; in a general field the bases of data are confused and
the cost of handling is high.
Reason three: separability of liability. In a vertical field the consequence of an error
can be located in one link and is easy to reverse; in a general field an error crosses links
and liability is hard to attribute.
The three explain an observed phenomenon: one framework of agents works in a
vertical scene and loses control when extended to the general.
The cause is not the
capacity of the model but the simultaneous fall of verdict density and separability of
13


<!-- page 14 -->

liability.
4.9
Six links of the semi-automatic form
Link one: entry of the goal. The user gives a budget, a deadline and exclusions, and the
system completes missing fields from a template.
Link two: generation of candidates. The system screens by the verdict and gives three
to five candidates with evidence.
Link three: explanation of differences. The system states the key differences between
candidates, especially those of basis and of time.
Link four: confirmation by the user.
The user chooses, and this link cannot be
omitted, since it is the boundary of attribution.
Link five: execution and record. The system executes within authorisation and records
each step, and every action can be reviewed.
Link six: check of the outcome. The system checks the outcome against the verdict
and triggers the fallback if it fails.
4.10
Three lines of veto for agentic search
Veto one: no source. Any conclusion without a source is disqualified, however plausible.
Veto two: source and conclusion mismatched. A source that covers half of a claim
and is used to support the whole is treated as no source.
Veto three: time undisclosed.
A conclusion about price, rule or state without a
checkable time is treated as uncertain.
The three can be built as three checks at the product level; failing any one downgrades
the answer to pending and keeps it out of formal delivery. Downgrading is not failure, it
is making the uncertainty explicit.
5
Agentic Search:
From Selling Clicks to Selling
Checkable Answers
The commercial basis of traditional search is the distribution of attention: a user enters
keywords, the platform returns links, and advertisers pay for clicks.
Agentic search
changes the form of the result: the user no longer wants ten links but an answer that can
be acted on, cited and rechecked.
5.1
Four elements of a result
Proposition 5.1 (Four elements of a qualified answer). A qualified result of agentic
search contains at least four items: the conclusion, the sources of evidence, a summary
of the reasoning and the range of application; a high-risk question must additionally state
what has been verified, what is only inference and what must be referred to a professional.
[Verified]
Preserved meaning. This splits a good or bad answer into four checkable requirements
of delivery. Easily misread as: Thinking that the four are requirements of format.
Without a source the answer is already unrecheckable, which has nothing to do with
format.
14


<!-- page 15 -->

The four make correctness checkable in part. The conclusion can be compared, the
source traced, the reasoning rechecked and the range questioned; with all four present an
error can at least be located in a specific item.
The four also define the form of refusal. Where no source is found the answer should
be that no sufficient ground was found rather than a plausible-looking whole; refusal is a
legitimate output of the four-element system and not a failure.
5.2
The condition for charging by result
Proposition 5.2 (The feasible region of charging by result). Charging by result holds
only where the result can be tested. The feasible region includes retrieval of technical
documentation, queries of enterprise rules, preliminary screening of statutory provisions,
organisation of supplier material, navigation of scholarly literature, extraction of financial
data and location of code defects; their common point is that the answer returns to a
source file, a database record, a run log or an executable test. Open-ended advice on life,
complex medical judgement and questions of strong value ordering fall outside the region.
[Verified]
Preserved meaning. This gives the criterion for whether an answer can be charged for,
binding the mode of pricing to the structure of evidence. Easily misread as: Thinking
that a harder field is worth more. Difficulty does not decide chargeability, traceability
does.
The common structure of the region is that the answer can be anchored. The anchor
may be a page, a paragraph, a record number or a test result; as long as a third party
can find the same anchor under the same conditions the verdict can be written.
Tasks outside the region are not without value; their value simply cannot be settled
by a single answer and can only be settled by seat, by project or by expert time. Dressing
a task outside the region as charging by result is pricing what cannot be tested.
5.3
Four revenues
Proposition 5.3 (Four revenues of agentic search). Charging per effective answer, with
an acceptance condition set in advance and an automatic refund; a vertical subscription,
bought by domain and by month; a high-trust edition, offering citation by citation, location
of the source, review records and a report of liability; and hosting of a private knowledge
base, charged by seat, by volume of queries or by the size of the library. [Verified]
Preserved meaning.
This splits selling answers into four executable structures of
revenue, each corresponding to a different strength of evidence. Easily misread as:
Thinking that the four may be stacked freely. When stacked, one must say which item
corresponds to which layer of evidence.
The marginal costs differ. The marginal cost of charging per effective answer lies in
review; of a vertical subscription in maintaining the library; of the high-trust edition
in locating citations and sampling; of private hosting in connecting data and managing
permissions.
The high-trust edition is the product of this layer closest to the protocol layer. It sells
not answers but a chain of evidence that a third party can recheck, which is isomorphic
to the review service of the protocol layer, except that its front still faces a person.
15


<!-- page 16 -->

5.4
The advertising trap
Proposition 5.4 (The advertising trap). If a platform claims that answers are objective
while letting paying merchants influence the ranking, users will see agentic search as a
more concealed form of advertising. Short-term advertising revenue may be higher, and
the long-term basis of charging by result is destroyed. The feasible boundary: commercial
recommendation and natural answer are shown in separate layers; advertising may not be
disguised as a checkable answer; where the paying party influences the ranking this must
be disclosed at the level of the result. [Verified]
Preserved meaning. This names the most likely path of degeneration, so that a product
has a clear red line under pressure of revenue.
Easily misread as: Thinking that
disclosure makes it compliant. Disclosure solves deception and does not solve a ranking
governed by commercial logic.
The mechanism of the trap is the decoupling of evidence and ranking. The evidence
of an answer may be true while the ranking is decided by fees; once separated, the user
still sees a correct answer and the order in which it is seen has been sold. This is harder
to detect than a wrong answer.
A second risk is the cost of a wrong answer.
A low-risk answer can be refunded
automatically; a high-risk answer needs human review, a disclaimer or a professional
boundary of liability. A system cannot bear a legal liability it cannot bear merely because
its language is fluent.
5.5
The rechecking cost of four kinds of source
Source one: public documents.
The cost of rechecking is low, since any third party
can retrieve at the same path; the risk is version drift, so the time of retrieval must be
recorded.
Source two: an enterprise knowledge base. The cost is medium, since the outside
cannot gain access; the recheck must therefore be internal or sampled by an auditor.
Source three: a paid database. The cost is high, since access needs a licence; an
answer from such a source must declare at the point of charging that its evidence cannot
be publicly rechecked, and that declaration must be written into the requirements of
delivery.
Source four: run logs and test results. The cost is the lowest, since the evidence can
be replayed; such sources best suit charging by result and most easily form a verdict.
The ordering suggests a product rule: use replayable sources for the prototype first,
then introduce sources that cannot be publicly rechecked, writing the clause of liability
once when they are introduced. Reversed, the product is broken by a gap of evidence at
the first dispute.
5.6
Three grades of liability for an answer
Grade one: automatic refund. It suits low-risk, checkable questions of low unit value; the
error is absorbed by the refund without human intervention.
Grade two: signature by a human reviewer. It suits questions of medium risk and
medium unit value; the reviewer answers for the conclusion and the system for the chain
of evidence.
16


<!-- page 17 -->

Grade three: borne by a professional body. It suits questions of high risk with signifi-
cant legal or financial consequence; the system can only supply evidence and preliminary
screening, and the final opinion is issued by a licensed party.
The boundary between the grades should not be drawn by the product team by feeling
but by the reversibility of the consequence: refundable at grade one, correctable at grade
two, irreversible at grade three.
5.7
The arithmetic of pricing by result
The arithmetic has three terms: the unit price of a checkable result, the cost of review
as a proportion of the price, and the dispute rate. The price multiplied by one minus the
proportion and by one minus the rate is the bearable net revenue.
Of the three, the dispute rate is the hardest to estimate. A small sample may be tried:
take two hundred results, recheck them by hand, count the disputed ones and take the
proportion; if the ratio is below twice the standard deviation the rate is indistinguishable
from zero, as in Reading 8.9.
The practical meaning is that every ten points of dispute rate costs about a tenth of
net revenue. Investment in lowering the dispute rate should therefore precede raising the
price, which is the economic reason for the verdict coming first.
5.8
Three failures of the answer layer
Failure one: the answer is right and the evidence cannot be checked. The user cannot
verify and can only believe or not, which makes the value of the answer depend on the
brand rather than on the content.
Failure two: the evidence can be checked and the answer overreaches. The evidence
covers part of the claim while the answer states a whole; the part beyond the evidence
has no support and the dispute arises there.
Failure three: the answer and the evidence are both right and the time has passed.
A rule, a price or a state changes after delivery and the answer still speaks from the old
time; this failure is the hardest to prevent and needs disclosure of the timestamp.
The common principle is to deliver the answer, the evidence and the time as one.
Delivered apart, a defect in any part is charged to the whole reputation.
5.9
Three anchors of the price
Anchor one: the cost of substitution, being the labour cost a user would pay for an equal
answer; this is the upper anchor.
Anchor two: the cost of error, being the cost of correction the user bears if the answer
is wrong; this is the lower anchor, since the price must cover compensation.
Anchor three: the cost of rechecking, being the time a third party needs to check the
answer; this is the structural anchor, and it decides whether charging by result is feasible
at all.
Together the three give an interval: the floor not below the cost of error, the ceiling
not above the cost of substitution, and feasibility decided by the cost of rechecking. When
the interval is empty, the answer is unfit for charging by result.
17


<!-- page 18 -->

5.10
Four gates of the result layer
Gate one: checkable. The result can be reproduced by a third party along the same path,
or it does not enter.
Gate two: priceable.
The value of the result can be converted into money or an
equivalent, or it can only be charged by subscription.
Gate three: compensable. There is a clear path and ceiling of compensation when the
result is wrong, or the dispute turns into litigation.
Gate four: accumulable. The result can be recorded and used to form reputation, or
every transaction starts from zero.
The four are successive: failing the first makes the others meaningless; failing the
third turns the high price of the second into a risk. A product charging by result must
pass all four.
5.11
Three ways of binding review to generation
Binding one: same origin. The reviewer and the generator use one set of verdicts, cheap
but weakly independent; it suits low-risk results.
Binding two: different origin. The reviewer recomputes with another set of verdicts,
costly but independent; it suits results of medium and high risk.
Binding three: external anchor. The reviewer checks only the evidence and the sources
and does not recompute the conclusion; the cheapest, and it suits evidence-dense results.
The three correspond to three modes of pricing: a fixed fee for same origin, payment
per review for different origin, payment per item for the external anchor. Mismatching
price and binding is a common cause of runaway review cost.
6
AI-Native Games: From Content Generation to a
World That Keeps Running
An AI-native game is not a traditional game with generated text, images or speech
inserted into it. The real change is that characters, tasks, plot branches, the economy
and the relation with the player are generated continuously by a model and respond to the
player; what the player buys is not only content prepared in advance but an interactive
world that keeps running.
6.1
Three forms
Proposition 6.1 (Three forms of AI-native games). A model-driven character game:
characters no longer walk a fixed tree of lines but hold long records of experience, goals,
relations and changes of state, and interaction rewrites what follows. A dynamic-task
game: tasks are generated from the player’s behaviour, the state of the world and the
constraints of resources, and each task carries a decidable condition of completion, a
reward and a consequence of failure. A co-created world: the player sets the world and
its rules, and the system generates a world that runs and allows continued intervention.
[Verified]
Preserved meaning. This anchors the difference of the three forms in whether state
persists rather than in whether content is generated. Easily misread as: Thinking that
18


<!-- page 19 -->

generated lines make a game AI-native. Generation without persistence only accelerates
production.
The technical centre of gravity differs.
The character game weighs memory and
consistency; the dynamic-task game weighs verdicts and the balance of reward; the co-
created world weighs the expression of rules and permissions. Their cost structures differ
too: the first weighs storage and retrieval, the second generation and verification, the
third synchronisation of state.
Commercial maturity falls in the same order. The feasible boundary of the character
game is the clearest, since consistency within one session can be tested; that of the co-
created world is the vaguest, since players will keep asking the system to break the rules
it has set.
6.2
Four operating readings
Proposition 6.2 (Four operating readings of an AI-native game). The core indicators are
not the parameters of a model but four operating readings: the cost of one session, which
decides gross margin; retention of players, which decides whether the content attracts; the
rate of effective interaction, which measures whether the behaviour of the model moves
the state of the game; and the rate of lost control, which measures whether plots that break
the setting, violate a rule or cannot be recovered are generated. [Verified]
Preserved meaning. This turns whether a game can be operated continuously into
four measurable numbers. Easily misread as: Thinking that retention is everything.
High retention with a high cost per session turns popularity directly into loss.
The coupling of the four deserves separate note. When the rate of effective interaction
exceeds retention, the system moves the state while players do not stay; when the rate of
lost control rises with the length of a session, the compression of state is insufficient and
long sessions are more dangerous than short ones.
The use of the readings is to decide whether to scale. When any one deteriorates
beyond covering unit cost, scaling multiplies the loss, and the right action is to shrink
the scene rather than to add content.
6.3
Three risks
Proposition 6.3 (Three risks of AI-native games). Narrative drift: after long running
the setting of a character and the behaviour of the player contaminate each other, and
there is need of compression of state, rules of the world and boundaries that cannot be
violated. Compliance of content: open generation touches copyright, protection of minors,
violence and liability for user-generated content. Runaway cost: players prefer unbounded
interaction while each interaction may consume a disproportionate amount of inference.
[Verified]
Preserved meaning. This names three failure modes so that design can set a limit to
each. Easily misread as: Thinking that drift is only a change of style. The essence
of drift is that a setting is falsified, and the world loses credibility the moment a player
notices.
The three are handled differently. Drift by rules and compression, compliance by
filters and sampled human review, cost by quotas and graded experience. Only cost can
be adjusted at the product layer; the other two must be set in the content.
19


<!-- page 20 -->

The three also share a temporal feature: all grow in long sessions. The right practice
early is therefore to cap the length of a session and keep the problem of consistency within
the testable range.
6.4
The interface with the protocol layer
Proposition 6.4 (The interface value of in-game verdicts). Tasks inside a game carry
by nature a condition of completion, a reward, a dispute and a settlement. Today these
verdicts run inside the game company; if agents owned by different parties take part in
tasks, in the production of content or in competitive services, the in-game verdict may
become the prototype of settlement across nodes. [Verified]
Preserved meaning. This points out the scene in the application layer where a protocol-
layer verdict most easily grows.
Easily misread as: Thinking that a game is only
entertainment. Its structure of tasks is closer to a decidable form than most commercial
tasks.
The interface value comes from three points: the boundary of a task is clear, the result
can be judged automatically, and the consequence of failure can be borne. The three are
exactly what a protocol-layer verdict needs, which makes games the most natural testing
ground of this series.
What suits a small team early is not a large open world but a small, dense sandbox:
one fixed scene, three to five core characters, limited resources and an explicit goal, each
character with a record of experience, a schedule, relations and a traceable motive; the
player influences the course of events within a session of tens of minutes. Small in scale,
and every interaction changes what follows.
6.5
Three grades of cost control
Grade one: a quota per session. Each session has a fixed ceiling of generations, beyond
which the system falls back to template replies. The advantage is predictability of cost
and the disadvantage a break in the experience.
Grade two: compression of state. The history of a long session is compressed into
a summary and key facts, which shortens the context. The advantage is continuity of
experience and the disadvantage a fall of consistency with the rate of compression.
Grade three: graded experience. The free tier uses a small model and a short context,
the paid tier a large model and a long context. The advantage is control of margin and
the disadvantage that the difference between tiers is compared directly by players.
The three may be combined, and the order matters: quota first, compression second,
grading last. A quota is a hard boundary, compression a technical means, grading a
commercial one; grading first makes the free tier the main experience of the product and
damages its reputation.
The common indicator of the three is the ratio of the probability of lost control of
Reading 8.4 to the cost of a session. Their product gives the generations a session can
bear, and that number is the actual value of the quota.
6.6
Three anchors of narrative consistency
Anchor one: the facts of a character. Name, relations and known events must have one
unique record, and no generation may contradict it; a contradiction is judged a loss of
20


<!-- page 21 -->

control.
Anchor two: the rules of the world. Physical, temporal and resource constraints must
be written as checkable items; a generation that violates them must be filtered rather
than explained.
Anchor three: the promises of the player. An agreement between the player and a
character must be recorded and take effect later; failing to take effect damages credibility
more than a random plot.
The three together turn consistency from an aesthetic judgement into checkable items.
Once checkable, the rate of lost control can be measured, as in Reading 8.4, and cost
control has a basis.
6.7
The ceiling of the cost of a session
The ceiling has three factors: the unit price of one generation, the number of generations
a session allows, and the rate of conversion to paid. Their product is the content cost per
paying user per session.
There are three ways to press the ceiling into a bearable range: lower the unit price
by a smaller model, lower the number by a quota, raise conversion by graded experience.
Each has a price, the first two damaging the experience and the third damaging the
structure of margin.
The meaning of the ceiling is not precision but a budget of playability: the budget
multiplied by the number of sessions gives the size of the world the product can bear.
The larger the world, the smaller the budget per session or the lower the unit price.
6.8
The border between games and avatars
The border lies in the memory of a character. In a game the memory of a character
serves narrative continuity; in an avatar the memory serves continuity of tasks. Both are
memory, and the former may be invented while the latter must be true.
The difference decides two technical routes: a game maintains consistency by summary
and constraints of setting, an avatar by checkable records and the marking of sources.
The border is also the border of business models. A game charges for experience and
an avatar for results; the former tolerates vagueness and the latter does not. A product
that confuses the two usually loses trust in the avatar scene.
6.9
The division of two kinds of player
One kind wants predictability. Such players care about stable rules and a transparent
verdict and are willing to pay for certainty; they are the main users of the verdict interface.
The other kind wants no ceiling. Such players care about an extensible world and
characters that can grow and are willing to pay for scale; they are the main constraint
on cost control.
The two need different products: the former wants verdicts and state to be inspectable,
the latter wants the world and the volume of generation to grow.
One game serves
both with difficulty, which makes graded experience a necessary design rather than a
compromise.
21


<!-- page 22 -->

6.10
Three scales of the size of a world
Scale one: the number of explorable locations.
The more locations, the greater the
demand for generation and the smaller the budget per session.
Scale two: the number of interactive characters. The more characters, the higher the
cost of memory and consistency and the greater the rate of compression needed.
Scale three: the number of combinable events. The more events, the finer the verdict
must be, otherwise the probability of contradiction rises.
The three together decide the order of magnitude of content cost. A product should
fix the scale first, then the budget, and then the unit price; reversed, the budget cannot
catch up with the size of the world.
7
The Personal Avatar: From Chat Assistant to Con-
trolled Agent
The aim of a personal avatar is not to copy a personality but to represent a person within
explicit bounds in handling a stream of information: filtering messages, summarising con-
text, drafting replies, arranging meetings, tracking promises, flagging risks, and carrying
out low-intensity actions once authorised.
7.1
Four levels
Proposition 7.1 (Four levels of the avatar). A filter classifies, summarises and ranks
without speaking for the user. A drafter may draft replies and minutes, and outward
sending requires confirmation.
A controlled executor may arrange meetings, answer
template mail and follow up schedules within rules.
A long-term avatar understands
preferences, the history of relations and long-term goals and may act on a wider range on
the user’s behalf. The four raise in turn the demands on identity, authorisation, privacy
and liability. [Verified]
Preserved meaning. This splits the avatar into four deliverable capacities, so that
a product need not promise the highest level at once. Easily misread as: Thinking
that the four are a ladder of technical difficulty. They are also a ladder of liability, and
skipping a rung puts liability ahead of capacity.
The boundary between the four is not the capacity of the model but the right to send
outward. The first two change no state in the external world and the last two do; the
watershed of risk therefore lies at the third level and not the fourth.
The correspondence between level and price has been given in Proposition 3.4: advis-
ing to subscription, drafting to per use, executing to per task, representing to a retainer.
An avatar should be priced by level and not by a degree of intelligence.
7.2
The office first
Proposition 7.2 (The office scene first). Early work should not start from a public social
personality but from the office scene: mail, schedule, meetings, to-dos and the internal
knowledge base have clear boundaries and results are easier to check. One may restrict
the product to organising without sending, then open drafting with confirmation, and last
open low-risk automatic execution. [Verified]
22


<!-- page 23 -->

Preserved meaning. This gives the basis of choosing a scene for a cold start: boundaries
and checkability rather than room for imagination. Easily misread as: Thinking that
the office scene has low value. Its paying party is the firm, and both unit price and
retention are better than a social avatar.
The office first has a further hidden advantage: the internal knowledge base supplies
the ground of the verdict. Whether a reply matches the voice of the company, whether
a meeting clashes and whether a promise has been kept can all be checked in internal
systems.
The reverse scene has a clear cost. Once a public social avatar errs, the loss is an
irreversible social loss, which cannot be absorbed by refund or withdrawal, and it is
therefore unfit as an early testing ground.
7.3
Disclosure of identity
Proposition 7.3 (The principle of default disclosure). A healthy product should disclose
the agency by default, or at least let the user choose a policy of disclosure. High-risk
actions need explicit confirmation, including transfers, contractual commitments, public
statements, sending sensitive information and making value judgements on the user’s
behalf. Appearing before external contacts as the user in person destroys trust quickly.
[Verified]
Preserved meaning. This turns whether to disclose from a brand preference into a
default rule, so that the risk of identity has a minimal line of defence. Easily misread
as: Thinking that disclosure lowers the experience. Non-disclosure buys short smoothness
and a long collapse.
The form of disclosure may be graded: marking drafted by an agent, requiring a human
signature in sensitive scenes, requiring a second confirmation on actions of commitment.
The three share one point: they return liability to a traceable person.
The temptation of non-disclosure is efficiency. If an avatar answers all mail for the
user, the cost of switching collapses; once discovered by the outside, all earlier replies are
reinterpreted and the loss of trust far exceeds the gain of efficiency.
7.4
Privacy and the business model
Proposition 7.4 (The constraint of privacy on the business model). An avatar must
read a large amount of highly sensitive context, and its business model may not rest on
reselling the relation data of the user to an advertising system; otherwise the more the
user trusts the avatar, the greater the loss. A viable long-term model is the user paying
for protection of privacy rather than using for free in exchange for collection of data.
[Verified]
Preserved meaning. This turns privacy from an item of compliance into a constraint
on the business model. Easily misread as: Thinking that privacy is only a promise. It
decides the structure of revenue, and the advertising model and the avatar are structurally
incompatible.
The reason of incompatibility is opposite incentives. The advertising model needs
more context to sharpen targeting, and the avatar needs less leakage to keep trust; the
two cannot be optimised in one product at once.
Dependence on platforms is the second constraint. If an avatar lives entirely inside one
social platform, mailbox or office suite, a restriction of the interface shrinks the business
23


<!-- page 24 -->

at once; the more robust form builds a unified agency layer across mailbox, calendar,
documents and task systems, which in turn raises the demand on data security.
7.5
The minimal set of authorisation technology
The minimal set has four items: a whitelist of actions that may be executed automatically;
a ceiling of quota limited by amount, number and range of recipients; a validity after which
the authorisation expires; and revocability, so that any executed action can be withdrawn
or corrected within a window.
The combination decides the exposure to risk. The whitelist narrows the range, the
quota limits a single loss, the validity limits long-term drift and withdrawal offers a
remedy after the event. With all four, even a wrong model keeps the loss inside the quota
and reversible.
Missing one has different consequences. Without the whitelist the system may take
actions the user never imagined; without the quota a single error can cause a dispropor-
tionate loss; without validity an old authorisation is used indefinitely; without withdrawal
an error can only be handled by complaint.
The technology of authorisation must also fit the rule of disclosure. The whitelist
solves what may be done, disclosure solves whether others know it is an agent. Without
either, the external relation breaks before the internal rules.
7.6
Three layers of dependence on platforms
Layer one: dependence of interface. The avatar must call the interfaces of mail, calendar
and messaging; once a platform tightens permissions, its function is incomplete.
Layer two: dependence of identity. When the avatar logs in as the user, the platform
may revoke the authorisation at any time; after revocation the history remains and the
capacity to execute disappears.
Layer three: dependence of data. If preferences and the history of relations exist
only inside a platform, migration loses them, and the avatar cannot form a continuous
experience across platforms.
Of the three, the third is the hardest. An interface can be replaced by a protocol, an
identity by an independent account, and only the migration of the history of relations
needs the user to export.
A product should therefore offer an exportable profile of
preferences from the start.
7.7
Four red lines of the avatar
Red line one: it may not take a legal action in the user’s name. Signing, guaranteeing and
answering litigation must be confirmed by the person, and the avatar may only prepare
material.
Red line two: it may not conceal its agency. Outward communication must state
at the first contact that it is drafted by an agent, unless the other side has explicitly
accepted the absence of a mark.
Red line three: it may not reuse sensitive information across scenes. Information
obtained in the office scene may not be used in a private scene, and the reverse holds too.
Red line four: it may not keep an executable credential after the authorisation is
revoked. Revocation means invalidation, and the credential must be cancelled and not
24


<!-- page 25 -->

merely disabled.
7.8
The way an avatar is accepted
Acceptance one: the rate of completed tasks. Given a set of standard tasks, count the
proportion the avatar completes alone; below a threshold it may not launch.
Acceptance two: the rate of wrong actions. Count the occasions on which it initiates
an outward action without instruction; the cost of such an action is far above a failed
task.
Acceptance three: the rate of compliance in disclosure. Sample outward communica-
tions and count the proportion without a mark of agency; that proportion must be zero,
with no interval of tolerance.
The three share one point: they can be rechecked from outside. An avatar that cannot
be rechecked from outside can only assert its reliability and does not constitute evidence.
7.9
The relation between avatar and entrance
An avatar is an extreme form of entrance: it takes up not a single task but a class of tasks
over the long term. The difference lies in the duration of authorisation and the depth of
records, not in the technical stack.
The verdict of an entrance is single, the verdict of an avatar is cumulative. A single
verdict decides whether this transaction succeeded, a cumulative verdict whether this
agent is credible.
The core asset of an avatar product is therefore the cumulative file of verdicts and
not the model. When the file can migrate the avatar crosses platforms; when it cannot,
the avatar disappears with the platform.
8
Readings
The values of this chapter fall into two kinds: closed-form arithmetic, recomputable from
public parameters; and synthetic bench demonstrations, showing only that the measures
are operable. The two are separated in labels and in wording. No reading carries an error
bar, and every interval is given by repeated sampling.
8.1
Three examples of willingness to pay
Reading 8.1 (Three parameter sets). Substituting three sets into the four-fold decom-
position. In the first, pain 0.8, frequency 0.6, credibility 0.7, friction 0.15 and loss 0.2
give 0.336 minus 0.35, equal to −0.014. In the second, 0.9, 0.5, 0.85, 0.10 and 0.10 give
0.3825 minus 0.20, equal to 0.1825. In the third, 0.6, 0.4, 0.6, 0.05 and 0.30 give 0.144
minus 0.35, equal to −0.206. [Measured]
Preserved meaning. This shows that most tasks fail under the decomposition, which
turns choosing a direction into a computable exclusion. Easily misread as: Thinking
that a negative value means the task has no value.
It means only that charging by
delegation is unfit, while charging by seat or by project may still hold.
25


<!-- page 26 -->

Reading 8.2 (Sharing a saving). With a saving of 8 per cent of the baseline and a share
of 20 per cent, the net gain is 1.6 per cent of the baseline amount; on a settlement of ten
thousand yuan it is one hundred and sixty yuan. [Measured]
Preserved meaning. This turns sharing a saving into an accountable unit price, so
that the clause has a number to rest on. Easily misread as: Thinking that a higher
share is better. When the share is too high the client prefers to build in house and the
share loses its room for negotiation.
Reading 8.3 (Customer lifetime value). With a monthly fee of thirty yuan and a monthly
retention of 0.85, the geometric sum gives 200.0 yuan; at 0.70 it is 100.0 yuan and at
0.90 it is 300.0 yuan. [Measured]
Preserved meaning. This gives the sensitivity of value to retention, so that an early
product puts resources into retention rather than acquisition.
Easily misread as:
Thinking that the gain of retention is linear. Every five points of retention almost doubles
the value.
8.2
Readings of games and search
Reading 8.4 (Probability of lost control in one session). If one generation violates a
rule with probability 0.005, forty generations in a session give 18.1680 per cent and sixty
give 25.9739 per cent. [Measured]
Preserved meaning. This shows that longer sessions are more dangerous by arithmetic
and not by feeling, so the length of a session should be capped. Easily misread as:
Thinking that five in a thousand is low. After forty generations the chance of at least
one violation approaches two in ten.
Reading 8.5 (Interval of the hit rate). With one hundred samples and ninety hits, the
two-sided interval at ninety-five per cent is 84.12 to 95.88 per cent, a half-width of 5.88
points. [Measured]
Preserved meaning. This shows the uncertainty of ninety per cent hits in a small
sample, so that the size of an acceptance sample has a ground. Easily misread as:
Thinking that ninety is the true level. At fifty-eight samples the half-width exceeds seven
points.
Reading 8.6 (Ratio of cost between free and paying users). A free user with twenty
interactions a day and a paying user with five, at one unit price, give a ratio of 4.0.
[Measured]
Preserved meaning. This gives a computable ceiling to the free allowance, so that
margin is not eaten by heavy free users. Easily misread as: Thinking that free users
bring diffusion. The gain of diffusion must first cover the four-fold difference of cost.
Reading 8.7 (Weighted total of seven variables). Weights of 0.2 each for frequency,
paying party and verdict, 0.15 for interface, and 0.1, 0.1 and 0.05 for reversibility,
blockade and cost give four scores: answer service 0.7825, procurement agent 0.6950,
AI game 0.6575 and personal avatar 0.6400. [Measured]
Preserved meaning.
This gives a recomputable comparison across the four while
exposing the subjectivity of the weights. Easily misread as: Thinking that the total
is the priority. The weights contain strategic judgement, and another set of weights is
another ordering.
26


<!-- page 27 -->

8.3
Payback and acceptance
Reading 8.8 (Payback per client). With an annual fee of six thousand yuan, an ac-
quisition cost of three thousand and an annual service cost of one thousand, the gross
margin is five thousand and the payback about 7.2 months; with an acquisition cost of two
thousand the payback is about 4.8 months. [Measured]
Preserved meaning. This gives a threshold number for whether an early product can
pay its way. Easily misread as: Thinking that a shorter payback is always better. Too
short usually means the price is too high or the service too thin.
Reading 8.9 (Discriminating power of an acceptance sample). With two hundred sam-
ples, omission rates of five and two per cent give expected counts of ten and four, a
difference of six; the standard deviation of the difference is about 3.65 counts and the
ratio 1.64, below the customary threshold of 1.96. [Measured]
Preserved meaning. This shows that two hundred samples cannot separate five from
two per cent, and the plan of acceptance needs more samples or more time.
Easily
misread as: Thinking that sample size is only a matter of cost. It decides whether the
conclusion can hold at all.
The corollary of Reading 8.9 is at the product level: early acceptance should not aim
to prove conformity but to find clear non-conformity. The former needs a large sample,
the latter can be done on a small one at the price of missing small degradations.
8.4
Bench parameters and the boundary
Readings 8.1 to 8.3 are closed arithmetic whose parameters are all public: three products,
two deductions, a proportion of saving and of sharing, a monthly fee and a retention. Any
calculator recomputes without data.
Readings 8.4, 8.5 and 8.9 use the binomial distribution: the number of generations, the
probability of one violation, the size of the sample and the number of hits, the standard
deviation of a difference of two proportions. All three are standard forms, and where
rounding occurs it is stated in the text.
The weights of Reading 8.7 are given by hand, and their use is to expose the sensitivity
of the ordering to the weights rather than to state a true value. Another set of weights
gives another ordering, and that point is used as a control in Section 9.4.
There is one line: a reading answers how large a quantity is under given parameters,
an assertion answers whether that quantity crosses a threshold inside a real window.
The former is recomputable and the latter must be observed. Taking the high score of
Reading 8.7 for the confirmation of assertion one is taking arithmetic for evidence.
8.5
Three places of rounding
Rounding one: percentages keep four decimals. The three examples of Reading 8.1 are
written as minus one point four zero, eighteen point two five and minus twenty point six
zero, the last digit being the result of rounding.
Rounding two: probabilities keep six decimals. The two values of Reading 8.4 are
18.1680 and 25.9739 per cent, both obtained as one minus the power of 0.995.
Rounding three: amounts keep two decimals. The one hundred and sixty yuan per ten
thousand of Reading 8.2 is exact, and the three values of Reading 8.3 are whole hundreds
needing no rounding.
27


<!-- page 28 -->

The point of rounding is recheckability. A reader who recomputes with the same
parameters should obtain the same last digit; a difference means that a parameter or a
formula disagrees with the text.
9
Seven Variables, the Minimal Viable Product and
Forms of Degeneration
9.1
One program
Program 9.1 (The allocation of liability for an agent’s error). The allocation of liability
for an agent’s error is not solved here. When the user, the platform, the model vendor and
the merchant each bear part of the fault, how compensation, the burden of proof and the
boundary of exemption are drawn requires contract, insurance and consumer protection
to answer together; this paper gives only the position of the level of authorisation and not
the proportions. [Program]
Preserved meaning. This writes the largest gap in the open rather than hiding it in the
wording of an open problem. Easily misread as: Thinking that grading authorisation
solves liability. The grades define who may do what and not who pays how much.
9.2
The seven variables
Variable one: frequency of the task. A frequent task easily forms a subscription, a rare
task of high value suits payment per use or a share of the saving.
Variable two: the paying party. A firm usually pays more steadily than a person,
because saved hours enter the accounts of cost.
Variable three: the verdict on the result. The more checkable a result, the better it
suits charging by result; code, data, quotations, schedules and stock are easier to check,
aesthetics, strategy and complex advice harder.
Variable four: the execution interface.
Without an interface a product stops at
advising. Agentic consumption depends on the interfaces of goods, stock, payment and
logistics, an avatar on those of mail, calendar and messaging, a game on internal state,
where controllability is highest.
Variable five: reversibility of loss. Reversible, refundable and rerunnable tasks suit
automation early; medical, legal, financial commitments and public statements do not
suit unattended operation.
Variable six: the risk of platform blockade. The more the entrance, the identity and
the data depend on a single platform, the more fragile the business; the capacity to
connect across platforms is itself a moat.
Variable seven: the unit cost of inference. The price must cover inference, retrieval,
tool calls, storage, human review and handling of failure; the more open the task and the
longer the context, the harder the cost is to control.
By the seven, the four entrances take different shapes: agentic consumption has a clear
loop of transaction but complex interfaces and after-sales, and enterprise procurement
is better than general personal shopping; agentic search delivers light and reproducible
answers while an error erodes trust, and a vertical checkable service is better than general
question answering; an AI game has a controllable world and willing payers with heavy
pressure of design and cost, and a small scene is better than a grand open world; an
28


<!-- page 29 -->

avatar has strong stickiness with the highest risk of privacy, identity and platform, and
an office filter is better than a public social avatar.
9.3
Four minimal viable products
Product one: a vertical procurement agent, for the administration, procurement, finance
and operations of small and medium firms. The minimal function is collection of needs,
candidate suppliers, organisation of quotations, statement of risk, an order proposal and
tracking of delivery. Acceptance looks at the completeness of quotation fields, coverage of
candidates, the outcome of delivery, the accounting of the saving and the record of refunds.
Charging is a base subscription plus a share of the saving. It should not promise fully
automatic high-value procurement or contractual commitments without confirmation.
Product two: a vertical service of checkable answers, for legal assistants, policy re-
searchers, engineers and operations staff. The minimal function is question answering
over a bounded library, a source anchor for each claim, a statement of confidence, refusal
without grounds and an entrance to human review. Acceptance looks at the hit rate,
the accuracy of citations, the rate of correct refusal and renewal. Charging is by seat, by
volume of queries or by a high-trust report. It should not promise a final opinion on a
high-risk question without human review.
Product three: a small-scene AI-native game, for players of narrative and tabletop
games and for educational simulation.
The minimal function is one bounded scene,
a few characters with long-term state, decidable tasks, a local state of the world and
continuation after a session. Acceptance looks at retention, the cost of a session, the rate
of completed tasks, the rate of lost control and conversion to paid. Charging is a base
purchase plus subscription or content packs. It should not promise an unbounded world
or costless free generation.
Product four: an office avatar, for managers, sales, consultants and researchers. The
minimal function is classification of messages, arrangement of meetings, extraction of
to-dos, tracking of promises, drafting and confirmation before sending. Acceptance looks
at the omission rate, the rate of wrong sending, the rate of takeover, saved hours and
retention. Charging is by seat or by a hosted account. It should not promise to commit,
pay or speak publicly on the user’s behalf without confirmation.
The common discipline of the four is to build a semi-automatic loop with human
review first and to widen automatic execution afterwards. The proportion of automation
is not the higher the better; automation should expand only when the loss of failure is
below the cost of trust implied by the price.
9.4
Priority
If the aim is early cash flow for an ordinary person or a small team, the order is:
first, a vertical agent for enterprise procurement or travel, with a clear paying party
and quantifiable results, at the cost of a long sales cycle; second, a vertical service of
checkable answers, light in delivery and quick to iterate, at the cost that trust is lost
once quality fails; third, a small-scene AI-native game, with controllable boundaries and
direct payment by users, at the cost of a high demand on taste and on cost control;
fourth, an office avatar, sticky and valuable, at the cost of complex questions of privacy,
authorisation and identity.
This order concerns early cash flow only. If the aim is a long-term opportunity at the
29


<!-- page 30 -->

level of a platform, the strategic value of the avatar and of agentic consumption rises,
because whoever holds the entrance to the goals of users is closer to the layer that initiates
tasks in a future network.
One inconsistency must be stated: by the weighted total of Reading 8.7 the answer
service ranks first and procurement second, while the order here puts procurement first.
The difference comes from the weights: those of Reading 8.7 contain neither the sales
cycle nor the channel, and an ordering by cash flow must contain both. The two coexist
and do not override each other.
Figure 9.1: The weighted score of the four entrances under the seven variables of Reading 8.7.
The bars rank the answer service first; the cash-flow order of Section 9.4 puts procurement first
because the weights omit the sales cycle and the channel.
0.60
0.65
0.70
0.75
0.80
answer service
0.7825
procurement agent
0.6950
AI-native game
0.6575
personal avatar
0.6400
the cash-flow order crosses here
Reading: the ranking is a function of the weights. Move 0.05
of weight from cost to the paying party and the third and the
fourth exchange places; the picture is a screen, not a verdict.
Reading 9.2 (Figure 9.1). The bars are read against one axis and not against each other
in absolute terms: the differences are fractions of a point on a scale where every variable
is normalised to one. What the picture contributes is the size of the gaps, which is small
between the second and the fourth and large between the first and the fourth.
9.5
Four forms of degeneration
Degeneration one: a chat shell, wrapping the answer of a model as an industry assistant
with no execution of tasks, no verdict and no fallback. It acquires users for a while and
hardly forms a charge for delegation.
Degeneration two: advertising in disguise, claiming objective recommendation while
ranking by advertising spend. It is not agentic search but a more concealed distribution
of traffic, as in Proposition 5.4.
Degeneration three: the skin of an AI game, a traditional game with some generated
lines or assets, where characters have no persistent state, tasks are not recorded and
the world does not respond. It is not an AI-native game but the automation of content
production, as in Proposition 6.1.
Degeneration four: an uncontrolled avatar that speaks, commits, pays or speaks pub-
licly for the user without clear authorisation. Automation is high in the short term and
the risk of identity damages the whole category in the long term, as in Proposition 7.3.
30


<!-- page 31 -->

The valuation logic of the four belongs to a platform, a tool or a content product and
not to the front entrance of a network of verifiable performance. Dressing a shell as a
network-native application distorts product design and commercial expectation at once.
9.6
Six boundaries
Boundary one: this paper does not predict that all four will succeed. Boundary two: no
market-size figures are used. Boundary three: active users are not taken as evidence that
a network has formed. Boundary four: the paper does not argue for the rapid removal of
humans from high-risk tasks. Boundary five: protocol compatibility is not treated as a
moat. Boundary six: the paper constitutes no legal, compliance or investment opinion.
The six together limit the scope of what is claimed: the paper judges structural
plausibility and not the probability of success, nor the room for return.
9.7
Six open problems
First, how much of a premium a user will pay for delegation rather than for a feature.
Second, how the liability for an agent’s error is allocated among the user, the platform, the
model vendor and the merchant, which is Program 9.1. Third, how a portable preference
can be used across platforms without leaking privacy.
Fourth, how a vertical answer service establishes a gold standard for its industry.
Fifth, how an AI-native game keeps stability between open generation and narrative
control. Sixth, how an avatar discloses its identity to external contacts without losing
efficiency.
9.8
Closing the argument
The whole paper compresses into three sentences: the form of delegation needs five parts;
the four entrances differ in verdict, interface and reversibility; and the long-term ceiling of
the application layer lies in whether the front relation can be connected to the performance
at the back. What lies outside the three is measures, readings, minimal products and
boundaries, whose function is to make the three testable.
9.9
Three common misreadings
Misreading one: taking delegation for full automation. The substance of delegation is
the outsourcing of a goal and its bounds and not the transfer of liability; the user always
keeps the right of acceptance, which is exactly why delegation can be priced.
Misreading two: taking saving for cheapness. A saving is a difference against a baseline
and must contain a condition of quality; a cheaper but unacceptable purchase is a loss
and not a saving, as in rule two of Section 4.5.
Misreading three: taking the entrance for traffic. The value of an entrance lies in
holding the goals and the records of acceptance and not in the number of visits; an
entrance with traffic and no records cannot deposit portable credit, as in assertion two
of Chapter 2.
The common structure of the three is reading a structural question as a quantitative
one. Delegation is not a degree of automation, saving is not a level of price and the
entrance is not a volume of visits; all three are structural positions and the quantities are
only outcomes.
31


<!-- page 32 -->

9.10
The division of labour with papers A and E
The paper on the boundary of the verdict treats the boundary of machine decidability
and its residual structure; the paper on the protocol layer treats the verdict, the review
and the settlement of that layer; this paper treats the application-layer entrance, which
is where the verdict lands at the end of a person.
The division compresses into one line: A states to what precision a verdict can reach,
E states how a verdict is rechecked and settled, and F states how a person hands a goal
to a verdict to be taken up.
The overlap of the division is the verdict itself. The three use one set of measures
for the verdict and can therefore cite each other without conflict, which is also why the
papers of this group share the format of the ledger.
9.11
One closing sentence
The application-layer entrance is not a cleverer chat box but the place that takes up a
goal, arranges tasks and leaves a verdict behind. With the place right, a weaker model
accumulates credit; with the place wrong, a stronger model keeps no authorisation.
The whole work of this paper is to break that sentence into checkable items: two
assertions, twenty propositions, nine readings and one program. Broken up, a reader
may refute any item without having to accept the whole.
9.12
A reminder to the reader
Every reading here is an arithmetic result under given parameters and every assertion
a conditional judgement awaiting observation. The two appear in the same section and
the reader must keep them apart; where they cannot be told apart, the number decides
which class an item belongs to.
Once separated, the paper serves as a checklist: any product claiming to be an
application-layer entrance can be compared item by item, and either pass, or fail, or
await a test. The checklist supplies no answer, only the order of the questions.
9.13
Three judgements for a decision maker
Judgement one: if a product cannot give a checkable answer when asked what its ground
is, it is not an entrance but an interface. This can be verified within ten minutes.
Judgement two: if a product loses all authorisation after the first error, its ladder of
trust is broken, and scaling will multiply the loss.
Judgement three: if the gross margin of a product falls as usage rises and no design
caps it, its business model does not hold, and the larger it grows the more dangerous it
is.
None of the three needs industry knowledge, only three questions: ground, authori-
32


<!-- page 33 -->

sation, cost. Where they cannot be answered, fix the structure before discussing growth.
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
announcement, 25 November 2024.
[3] Google Cloud. 2025. “Powering AI Commerce with the New Agent Payments
Protocol.” Announcement, 16 September 2025.
[4] Mastercard. 2025. “Mastercard Unveils Agent Pay: Pioneering Agentic Payments
to Power Commerce in the Age of AI.” Announcement, 29 April 2025.
[5] OpenAI. 2025. “Buy It in ChatGPT: Instant Checkout and the Agentic Commerce
Protocol.” Product announcement, 29 September 2025.
[6] OpenAI. 2026. “Powering Product Discovery in ChatGPT.” Product
announcement, 24 March 2026.
[7] Park, Joon Sung, Joseph C. O’Brien, Carrie J. Cai, Meredith Ringel Morris, Percy
Liang, and Michael S. Bernstein. 2023. “Generative Agents: Interactive Simulacra
of Human Behavior.” In Proceedings of the 36th Annual ACM Symposium on User
Interface Software and Technology, 1–22. New York: ACM.
[8] Stripe. 2025. “Developing an Open Standard for Agentic Commerce.” Engineering
announcement, 29 September 2025.
[9] Vinyals, Oriol, Igor Babuschkin, Wojciech M. Czarnecki, Michaël Mathieu, Andrew
Dudzik, Junyoung Chung, et al. 2019. “Grandmaster Level in StarCraft II Using
Multi-Agent Reinforcement Learning.” Nature 575 (7782): 350–354.
[10] Visa. 2025. “Find and Buy with AI: Visa Unveils New Era of Commerce.”
Announcement, 30 April 2025.
[11] Wang, Guanzhi, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke
Zhu, Linxi Fan, and Anima Anandkumar. 2023. “Voyager: An Open-Ended
Embodied Agent with Large Language Models.” arXiv:2305.16291.
[12] Yao, Shunyu, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan,
and Yuan Cao. 2023. “ReAct: Synergizing Reasoning and Acting in Language
33


<!-- page 34 -->

Models.” In Proceedings of the Eleventh International Conference on Learning
Representations.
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
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of
the Protocol Layer after Artificial Intelligence—Verdicts, Review, and Machine
Settlement.” Zenodo. https://doi.org/10.5281/zenodo.25009591.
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
34


<!-- page 35 -->

names is kept once and the duplicate is struck; the struck copy is what check three of
A.2 looks for, so a duplicate that survives into the tables is a defect of the tables and
not a stylistic slip. The order of the rows follows the text: section by section, statement
by statement, so that a reader can walk the argument and the index side by side and
stop at the first place where they diverge. Nothing in these tables is asserted that is not
asserted in the text, and nothing is added here that the text does not carry; the tables
are an index, and an index that disagrees with its text is a defect of the text.
A.1 The ledger
Table A.1: The ledger of numbered statements, first half
No.
Kind
Short name
What it fixes
3.1
Proposition
four-fold formula
pain, frequency, credibility, loss
3.2
Proposition
five parts
goal, bounds, interface, verdict, fallback
3.3
Proposition
ladder of trust
four rungs, no skipping
3.4
Proposition
charging by level
price off the ladder is unfounded
4.1
Proposition
three forms
advice, delegated, enterprise
4.2
Proposition
vertical first
four conditions of scene
4.3
Proposition
semi-automatic loop
five links, unattended not sought
4.4
Proposition
four risks
platform, liability, interest, data
5.1
Proposition
four elements
conclusion, source, reasoning, range
5.2
Proposition
feasible region
the answer must be anchorable
5.3
Proposition
four revenues
per answer, subscription, high trust, hosting
5.4
Proposition
advertising trap
ranking must not be sold as evidence
Table A.2: The ledger of numbered statements, second half
No.
Kind
Short name
What it fixes
6.1
Proposition
three forms of game
state persists or it does not
6.2
Proposition
four readings
cost, retention, interaction, control
6.3
Proposition
three risks
drift, compliance, runaway cost
6.4
Proposition
in-game verdict
the natural testing ground
7.1
Proposition
four levels
filter, draft, execute, represent
7.2
Proposition
office first
boundaries and checkability
7.3
Proposition
default disclosure
agency stated, high-risk confirmed
7.4
Proposition
privacy constraint
advertising is incompatible
8.1–8.9
Readings
nine measurements
arithmetic and bench
9.1
Program
liability
the allocation not solved
2.1–2.10
Records
the external ledger
measures and artefacts
35


<!-- page 36 -->

A.2 Consistency checks
Table A.3: Six consistency checks
No.
Check
Result
Note
1
numbering continuous within
each section
pass
3.1–3.4, 4.1–4.4, 5.1–5.4, 6.1–6.4, 7.1–7.4,
8.1–8.9
2
every reference resolves
pass
no undefined reference in the built file
3
every label unique
pass
no duplicate label
4
every number in Chapter 8
marked measured
pass
nine readings, one label each
5
units consistent
pass
percentages to four or six decimals, amounts
to two
6
readings and assertions
separated
pass
boundary stated in 8.4 and held throughout
A.3 Falsification and correction records
Record one: calling a product that generates lines or assets an AI-native game. Correc-
tion: the criterion is whether state persists, and without persistence it is only accelerated
production of content, as in Proposition 6.1 and degeneration three.
Record two: treating protocol compatibility as a moat. Correction: being able to
connect to a standard shows only that a product can be used and not that a user will
pay, as in boundary five.
Record three: treating charging by result as a universal mode of pricing. Correction:
the feasible region is decided by whether the answer can be anchored, and a task outside
it can only be priced by seat or by project, as in Proposition 5.2.
Record four: treating the proportion of automation as the advance of a product.
Correction: automation is constrained by the ladder of trust, and skipping a rung puts
liability ahead of capacity, as in Proposition 3.3 and the common discipline of Section 9.3.
Record five: treating free users as an asset of diffusion without counting cost. Cor-
rection: twenty and five interactions a day give a ratio of four, and the gain of diffusion
must first cover that difference, as in Reading 8.6.
Record six: taking the total of seven variables for the priority. Correction: the total
contains neither the sales cycle nor the channel, and an ordering by cash flow must add
both, as in Reading 8.7 and Section 9.4.
Appendix B. Supplementary Material and Reachable
Coordinates
The engine of machine checks and the ledger of readings are submitted with this paper as
supplementary material: recheck.py, shared by papers A to G, written in the standard
library only with no third-party dependency, and readings-F.csv, the ledger of this pa-
per. The first twelve hexadecimal digits of the SHA256 of recheck.py are 18a75f8b649d,
and those of readings-F.csv are 3606fe356ef2.
36


<!-- page 37 -->

The way of rechecking: run recheck.py under Python 3, and the script prints, for
every check, the target value and the computed value, closing with ALL PASS or HAS
FAIL. The four columns of readings-F.csv are the number, the entry, the value and the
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
the target, the computed value and the verdict of agreement for each. readings-F.csv
is the ledger: one row per reading of Chapter 8, with the index, the item, the value and
the state in four columns. A reader who wants to check one number runs the script and
reads one line; a reader who wants to check all of them reads the closing line, which
reports either ALL PASS or the first entry that failed.
B.2 What the twelve hexadecimal digits guarantee, and what they do not.
The first twelve characters of a SHA256 digest carry forty-eight bits, so two distinct files
agree on that prefix with probability 2−48, about one in 281,474,976,710,656. The prefix
therefore binds a citation to one object: a reader who holds a file claiming the same
prefix has, with overwhelming probability, the same file and not a rewrite of it. What
the prefix does not do is certify the content: a file can be altered after the prefix has
been quoted, and the digest then no longer matches, which is the failure the record is
designed to expose rather than to prevent. The full digest must be compared, not the
quoted prefix, whenever integrity matters.
B.3 The four states, and what each licenses. computed means the value follows
from an identity, an endpoint formula or a matrix cell and can be reproduced by the
script; dual-label means two independent routes produced the same value and the
script reruns one of them, so the agreement of the routes is asserted rather than proved
by the run; synthetic means the value comes from a bench whose seeds and noise levels
are disclosed, and reproducing it needs the same generator; design means the value is a
stipulation, such as a weight chosen by the designer, with no computation behind it at
all. The four states are not degrees of confidence in one number; they are four answers
to the question of where the number came from, and a value quoted without its state is
a number without a provenance.
B.4 The three reachable coordinates, and what a citation must carry. A reading
is reached from outside by three fields together: the section number, which fixes its place
in the argument; the ledger index, which is the only stable handle and is quoted in
parentheses after every reading in the body; and the state, which fixes who must recheck
the value and how. Given a section and an index a reader finds the row; given the row
and its state the reader knows whether to recompute, to reproduce a bench or to accept
a stipulation as stipulated. Dropping any one of the three breaks the chain in a different
way: without the section the index floats free of the argument, without the index the
value cannot be found in the file, and without the state a stipulation can be quoted as
a measurement. One case matters here more than elsewhere: the weights of Reading 8.7
are a design choice, and a reader who treats the resulting ordering as measured will read
37


<!-- page 38 -->

a judgement as a fact.
B.5 What the supplement does not contain.
No transaction log, no platform
agreement and no user data. The three are what a claim about the four entrances would
need in order to be tested rather than argued: a log of delegated purchases, the terms on
which a platform admits an agent, and a record of what users actually handed over. Their
absence marks the boundary between the readings of Chapter 8, which are arithmetic and
bench, and the assertions of Chapters 3 to 7, which are conditional. A reader who wants
to falsify a reading needs only a calculator; a reader who wants to falsify an assertion
needs one of the three, and this paper does not supply them.
Appendix C. The Nine Readings,
Gathered and Cross-Checked
This appendix gathers the nine readings of Chapter 8 into one table, states the identities
that tie them together, and says what the gathering does not establish. It repeats no
derivation; every value is the value printed in Chapter 8, and where two readings are the
same expression at different parameters the identity between them is stated here rather
than asserted twice.
No.
Reading
Parameters
Values
State
8.1
value of a delegated
task, three sets
three sets of five factors,
given in C.2
−0.014; 0.1825; −0.206
computed
8.2
share of a saving
saving 8 per cent, share 20
per cent, base 10,000 yuan
1.6 per cent of base;
160 yuan
computed
8.3
lifetime value of a
subscription
30 yuan a month;
retention 0.85; 0.70; 0.90
200.0; 100.0; 300.0
yuan
computed
8.4
chance of a lost
control in one session
one violation 0.005; 40; 60
generations
18.1680; 25.9739 per
cent
computed
8.5
interval of a hit rate
100 samples, 90 hits, 95
per cent
84.12 to 95.88 per cent;
half-width 5.88
computed
8.6
ratio of cost, free to
paying
20 against 5 interactions a
day
4.0
computed
8.7
weighted total of
seven variables
weights 0.20, 0.20, 0.20,
0.15, 0.10, 0.10, 0.05
0.7825; 0.6950; 0.6575;
0.6400
design
8.8
payback per client
6,000 fee, 3,000; 2,000
acquisition, 1,000 service
7.2; 4.8 months
computed
8.9
discriminating power
of an acceptance
sample
200 samples, omission 5
and 2 per cent
counts 10 and 4;
difference 6; ratio 1.64
computed
Table C.1: The nine readings of Chapter 8 in nine rows, with parameters and states
C.1 One row per reading, and why the ninth row is the odd one. The first
eight readings are single quantities with one or three parameter sets, and the ninth is a
comparison: two expected counts, their difference and the ratio of that difference to its
standard deviation. It is kept in one row because the three numbers mean nothing apart,
38


<!-- page 39 -->

and a reader who quotes the ratio must quote the standard deviation with it. The table
has nine rows for nine readings, and no row is a summary of another.
C.2 The identities that tie the readings together. Six relations hold exactly, and
stating them lets a reader check two rows against each other rather than against the prose.
First, the value of a delegated task is a product minus a sum: 0.8 × 0.6 × 0.7 −(0.15 +
0.20) = 0.336 −0.35 = −0.014, 0.9 × 0.5 × 0.85 −(0.10 + 0.10) = 0.3825 −0.20 = 0.1825
and 0.6 × 0.4 × 0.6 −(0.05 + 0.30) = 0.144 −0.35 = −0.206.
Second, the share of
a saving is a product of two percentages: 0.08 × 0.20 = 0.016, that is 1.6 per cent,
and 1.6 per cent of ten thousand yuan is one hundred and sixty. Third, lifetime value
is a monthly fee over the churn rate: 30/(1 −0.85) = 200, 30/(1 −0.70) = 100 and
30/(1 −0.90) = 300. Fourth, the half-width of the interval is the normal quantile against
the standard error: 1.96
q
0.9 × 0.1/100 = 1.96×0.03 = 0.0588, that is 5.88 points. Fifth,
payback is acquisition cost over monthly gross margin: the margin is 6,000−1,000 = 5,000
a year, or 416.67 a month, so 3,000/416.67 = 7.2 and 2,000/416.67 = 4.8 months. Sixth,
the discriminating power of the acceptance sample is a difference of two binomial counts
over its standard deviation: the counts are 200 × 0.05 = 10 and 200 × 0.02 = 4, the
difference is 6, and the standard deviation is √200 × 0.05 × 0.95 + 200 × 0.02 × 0.98 =
√9.5 + 3.92 = 3.66, so the ratio is 6/3.66 = 1.64, below 1.96. Two more relations are
worth naming because they are easy to miss: the cost ratio of 4.0 is simply 20/5, and the
seven weights of Reading 8.7 sum to exactly 1.00, which is why a weighted total and an
unweighted mean are not the same object.
C.3 What the gathering does not establish. A row answers how large a quantity
is under its parameters; it does not answer whether the quantity crosses a threshold in a
real window, which is the business of an assertion and needs observation. The distinction
matters most for the design row: the ordering of 0.7825, 0.6950, 0.6575 and 0.6400 follows
from a set of weights chosen by hand, so the table records a judgement made comparable
and not a property measured, and the paper’s own cash-flow order puts procurement first
where the weighted total puts the answer service first. A reader who quotes the total
without its state converts a judgement into a measurement, and the state column exists
to make that conversion visible.
C.4 The recipe for a reader who wants to check one row. Take the parameters
from the third column, the expression named in C.2, and a pocket calculator: the arith-
metic rows need nothing else, and eight of the nine are of that kind. The design row is
the exception, since its weights are a stipulation and a different set reproduces a different
ordering; the script can check that the weights sum to one but cannot check that they
are the right weights. This is the reason the ledger marks states rather than degrees of
confidence: the state tells the reader which road to take, and the recipe above is the road
for the computed rows.
C.5 The nine readings in one sentence each. Under the four-fold decomposition
two of the three parameter sets give a negative value, so delegated charging is unfit for
most tasks (-0.014, 0.1825 and -0.206); a saving shared at twenty per cent is worth 1.6 per
cent of the baseline, or 160 yuan on ten thousand; a thirty-yuan subscription is worth 200
yuan at 0.85 retention, 100 at 0.70 and 300 at 0.90; forty generations at five violations
in a thousand leave an 18.1680 per cent chance of a lost control in a session, and sixty
leave 25.9739; ninety hits in a hundred samples carry a half-width of 5.88 points; a free
39


<!-- page 40 -->

user at twenty interactions a day costs four times a paying user at five; the weighted total
ranks answer service, procurement, game and avatar at 0.7825, 0.6950, 0.6575 and 0.6400;
payback is 7.2 months at three thousand of acquisition cost and 4.8 at two thousand; and
two hundred acceptance samples separate five per cent from two at a ratio of 1.64, which
is not enough. Nine sentences, nine numbers, each with a state that says who must check
it.
C.6 Which reading carries which chapter. Reading 8.1 carries Chapter 3, since
the four-fold decomposition is what turns the choice of a direction into an exclusion.
Reading 8.2 carries Section 4.4, where a share of a saving has to become an accountable
unit price.
Reading 8.3 carries the retention argument of Chapter 4: the value is a
fee over churn, so every five points of retention nearly doubles it. Reading 8.4 carries
Chapter 6, because a cap on the length of a session is an arithmetic consequence and not
a preference. Reading 8.5 carries the acceptance clause of Chapter 5: a hit rate without
its interval is a point pretending to be a level. Reading 8.6 carries the free-allowance
discussion of Chapter 4, where diffusion has to cover a four-fold cost difference before it
is worth anything. Reading 8.7 carries Chapter 9, and it carries the paper’s one openly
stated inconsistency, which is why it must be read with its weights. Reading 8.8 carries
the payback test of Section 9.4. Reading 8.9 carries the acceptance plan of Chapter 5,
and its moral is that sample size decides whether a conclusion can hold at all and not
merely what it costs. One row per chapter is what a reader needs to keep, and the state
column says how much of each can be checked by a stranger.
C.7 What the table promises. A table of readings is a promise about the future of the
file rather than about its present: it says that if a later revision changes a number, the
change will appear here in the same revision, and that a number cannot drift in the body
while the appendix keeps the old value. The state column is what makes the promise
enforceable, because a computed row that changes can be recomputed and contradicted,
while a design row that changes can only be noted. Two things follow for a reader. First,
a discrepancy between a row and the body is a defect of the paper and not a licence to
choose the more convenient number. Second, a row whose state is design is a stipulation
the author could have set otherwise, and it should be read as a choice recorded rather
than as a fact discovered. With those two rules the nine readings of Chapter 8 and the
nine rows of Table C.1 are one object, and the appendix closes where the argument began.
C.8 The bound the readings put on the screening framework. The seven variables
of Reading 8.7 screen four entrances, and two of the nine readings say how far such a
screen can be trusted. Reading 8.5 puts the half-width of a hundred samples at 5.88
points, so two scores closer than about six points cannot be separated at that size; the
gap between the second and the fourth is 5.5 points, inside that band, while the gap
between the first and the second is 8.75, outside it. Reading 8.9 shows the same limit in
another form: two hundred acceptance samples separate five per cent from two only at
a ratio of 1.64, below 1.96, so a plan that cannot afford more samples cannot claim the
difference at all. Together the two say that the framework excludes better than it ranks:
it can put the avatar below the answer service with some confidence, and it cannot put
the game above the avatar except through weights that are a judgement rather than a
measurement. That bound is why the paper states its own inconsistency between the
weighted total and the cash-flow order instead of smoothing it away, and a screen that
knows where it stops is worth more than a ranking that does not.
40

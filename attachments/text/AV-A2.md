

<!-- page 1 -->

AI Verdicts A2; Three-Valued Conjunction and the
Consistency of Verdicts under Correlated Defects
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
A conjunctive verdict rests on two assumptions that are rarely stated: that each
channel takes only true or false, and that the defects of the channels are independent
of one another. Neither assumption holds in real adjudication. This paper puts the
two directions into one computable frame and gives four groups of readings that
can be recomputed item by item.
First, when the verdict takes three values (true, false, undetermined), the
twenty-seven input cells of the strong conjunction can be classified completely:
twenty determinate cells and seven undetermined ones, the undetermined cells being
exactly those with no false and at least one undetermined, and the determinate cells
agreeing cell by cell with the two-valued conjunction; the determinate cells of the
weak conjunction collapse to eight, and the twelve cells it loses are exactly the value
of a single-channel veto.
Second, once the undetermined is written as a probability event, the rate at
which the strong conjunction still returns a verdict has a closed form: 1 −Q(1 −
qi)+Q(1−qi−ui), with q the error rate and u the undetermined rate. At q = u = 0.1
on three channels the decidable rate is 0.783 and the undetermined rate 0.217; the
two terms can be checked separately.
Third, the same-value agreement of two adjudicators under conditional indepen-
dence given the row state also has a closed form, in three branches (both true, both
false, both undetermined). At the same parameters the true agreement is 0.3825; if
the undetermined is merged into not-passed by binarisation the agreement inflates
to 0.5001, an inflation of 11.76 percentage points. This branch is the paper’s most
direct refutation of forcing the undetermined cell into a binary value.
Fourth, under correlated defects the effective sample is n/(1+(n−1)ρ), capped
by the constant 1/ρ; the probability that two channels are both correct under
Pearson correlation is 1 −q −v + qv + ρ
p
q(1 −q)v(1 −v). Together they give
a by-product: the agreement coefficient κ equals the correlation ρ when the two
defect rates are equal, and is identically zero between conditionally independent
adjudicators, so a high κ proves neither correctness nor independence, only that
the two err together.
Every quantitative assertion is accompanied by an enumeration record, a rule of
recomputation and a machine-check protocol; what was not actually run is labelled
not_run and is never written as verified.
Keywords: three-valued logic; conjunctive verdict; undetermined rate;
correlation coefficient; effective sample size; agreement coefficient; Fréchet bound
1


<!-- page 2 -->

1
Introduction
A verdict is often a conjunction of several criteria: if all are true it passes, if any is false it
fails. Such decisions are common in engineering and in institutions, and for that reason
they are often simplified by two assumptions: each channel takes only true or false, and
the defects of the channels are uncorrelated. The simplification has a price, and the price
is computed in this paper, to a degree at which every item can be recomputed.
On the three-valued side the literature is ready-made. Kleene’s strong three-valued
logic and the Łukasiewicz–Tarski three-valued propositional calculus both give the truth
table of the undetermined entering a conjunction. This paper does not prove the table
again; it lands the table on a count: three inputs, three values, twenty-seven cells,
how many determinate, how many undetermined, and how the undetermined cells are
described; then it adds the count of the weak conjunction as a control. The count is a
finite enumeration, and its value is not depth but the conversion of the sentence this cell
is not yet decided into a statement with coordinates.
On the correlated side the literature is equally ready-made. Exchangeable correlation
is called the design effect in sampling theory; Kish gives deff = 1+(m−1)ρ, and Cochran
gives the same variance inflation in the chapter on cluster sampling; Fréchet and Hoeffding
give the upper and lower bounds on the probability that two events occur together,
and the copula literature systematises them; Lehmann’s concepts of dependence and the
association inequality of Esary–Proschan–Walkup give the general condition under which
positive correlation raises the probability of a joint event. What this paper does is to
connect these tools to one object, the conjunctive verdict, and to take one further step: to
connect the cell count of the logical layer to the agreement rate of the probability layer.
That step is where this paper differs from its predecessors, and it is also where this
paper considers itself most likely to err. The logical layer answers only what the output
is given three-valued inputs; the probability layer asks how large the probability is that
two adjudicators return the same value.
Between the two layers a bridge is missing:
whether the undetermined event is correlated across the two criteria, and whether the
undetermined of two adjudicators has a common source. Without that bridge the twenty-
seven-cell classification is only a restatement of a truth table, and the agreement rate is
only another symbol. Section 4 builds the bridge, and Section 7 uses it to correct the
agreement coefficient.
Agreement measures give another reference: Cohen’s κ and Fleiss’s multi-rater form.
When the conjunctive verdict degenerates the denominator of the coefficient moves, and
if the undetermined cell is forced into a binary value the numerator and the denominator
move together.
Section 7 gives the exact form of the shift and one counter-intuitive
conclusion: symmetric binarisation raises the agreement rate but barely moves κ, so κ
cannot be used to test whether the undetermined has been handled correctly.
The paper is arranged as follows. Section 2 sets out the model and the conventions;
Section 3 gives the classification of the twenty-seven cells and the control count of the weak
conjunction; Section 4 gives the probability bridge and the closed form of the agreement;
Section 5 gives the effective sample and the cap under correlated defects; Section 6 gives
the identity of the two-channel case and the conversion between two parameterisations;
Section 7 gives the relation between κ and ρ and the shift of binarisation; Section 8
sets out the boundaries and the non-claims; Section 9 closes.
Appendix A gives the
full twenty-seven-cell table, Appendix B the recomputation list and the machine-check
protocol, Appendix C the list of counterexamples, Appendix D the table of symbols,
2


<!-- page 3 -->

Appendix E the criterion cards chapter by chapter.
The paper has one question to answer: when the value of a verdict is not binary but
three-valued, and the defects are correlated, can the agreement of two verdicts still be
computed.
It can, but in three layers. The first is the logical layer: the cell structure of the
three-valued conjunction decides which combinations give a determinate value and which
fall into the undetermined. The second is the probability layer: given the determinate
rate and the undetermined rate of each channel, the probability that the conjunction
still returns a verdict can be computed. The third is the correlation layer: when the
defects are not independent the effective sample is converted by the design effect, and
the agreement is corrected by the correlation.
Between the three layers a bridge was missing:
the logical layer gives cells, the
probability layer wants rates, and the earlier draft attached the undetermined rate to
no probability model at all, so that the sentence the agreement under three-valued
conjunction was void in mathematics. That bridge is the three theorems of Section 4,
the first giving the decidable rate, the second the three-branch decomposition of the
agreement, and the third the shift of binarisation.
Three things this paper does not do. First, it does not treat the undetermined as
an error: binarisation merges the undetermined into one side, the size of that shift is
computed in Section 4.3, and the paper does not advocate the merger. Second, it does
not treat correlation as noise: correlation has a direction and a structure, and Section 5
gives the design effect and the block model, which convert the sample differently. Third,
it does not treat κ as a measure of reliability: Section 7 proves that κ measures synchrony,
that it is zero under conditional independence while reliability is not.
These three non-doings answer three common misuses: counting the undetermined
as an error, counting the correlation as randomness, and counting κ as reliability. Every
chapter’s boundary section points back to one of the three.
2
The Setting
2.1
Verdicts and two conjunctions
The verdict alphabet is V = {0, 1, ⊥}, where ⊥reads as undetermined. A conjunctive
verdict is composed of several channels of criteria.
Strong conjunction. If any channel is 0 the whole is 0; otherwise if any channel is ⊥
the whole is ⊥; otherwise the whole is 1. In one sentence, 0 is the absorbing element,
and ⊥is an absorbing value of the undetermined kind that is nevertheless pressed down
by 0.
Weak conjunction. A result is given only when all three channels are determinate (0
or 1), and then the minimum; otherwise the whole is ⊥. The difference between the two
conjunctions lies not in the semantics of the third value but in whether a single channel
may veto, and that point is confirmed by counting at the end of Section 3.
2.2
Defects and the undetermined
The error of channel i is written Xi = 1 with marginal probability pi = P(Xi = 1). In
the two-channel case write p1 = q and p2 = v.
The undetermined is not written as an unknown truth value but as an independent
3


<!-- page 4 -->

third value: it says that the channel cannot be recomputed on that item, which is a
different class from having computed wrongly. Write ui for the probability that channel
i is undetermined, and require qi + ui ≤1: error and undetermined are exclusive, both
are failures to give the correct value, but their mechanisms differ.
Three adjudicators and three channels use one set of symbols throughout: adjudicator
A has error rates qi and undetermined rates ui, adjudicator B has vi and wi.
The
subscripts agree so that each item can be substituted one by one.
2.3
Three conventions
Convention one: this paper treats conjunction only, not disjunction and not weighting.
The twenty-seven-cell classification of disjunction is symmetric to that of conjunction
under the exchange of 0 and 1 and is not listed again; the weighted classification is not
closed, and this paper does not cover it.
Convention two: correlation always means correlation between the indicator variables,
never correlation between latent variables.
This convention decides the shape of the
formulas in Section 6: if the correlation were defined on latent variables, the probability
that two channels are both correct would have no closed form and only bounds could be
given.
Convention three: the undetermined has three institutional readings, not recomputable,
missing data, and unresolved conflict of criteria. The three are identical on the truth
table and different in the books. The counts of this paper apply to all three, but the
institutional handling differs, and Section 8 writes that down as a non-claim.
2.4
Why the logical layer before the probability layer
One may ask why, since real verdicts almost always carry the undetermined, the paper
does not start from the probability layer.
The reason is that the logical layer gives
which cells exist, and the probability layer gives how heavy each cell is. Starting from
the probability layer invites treating the undetermined as a continuous parameter to be
smoothed away, and then the structure of the seven undetermined cells is no longer visible;
yet it is precisely the shape of those seven cells (no false and at least one undetermined)
that decides how the probability layer must decompose.
The order of this paper is
therefore: count the cells first, then assign the weights, and correct the coefficient last.
2.5
The three books of the undetermined
Convention three of Section 2.3 says the three readings are identical on the truth table
and different in the books. That sentence deserves its own subsection, because it is the
seam between all the counts of this paper and all its institutional handling.
The first reading is not recomputable: a missing certificate or a retired checker version
makes the channel impossible to recompute. The handling is to supply the certificate;
if it cannot be supplied the verdict is downgraded to registered only. The cost falls on
evidence.
The second reading is missing data: the item itself lacks a field, so the channel has no
input. The handling is to supply the data; if it cannot be supplied the item is suspended.
The cost falls on collection.
The third reading is unresolved conflict: two criteria give opposite conclusions and
4


<!-- page 5 -->

both pass the three certificates. The handling is to send the matter up for adjudication;
if it cannot be adjudicated the item is settled twice. The cost falls on adjudication.
What the three share is that the channel has given neither 0 nor 1, which is why
they are identical on the truth table; what differs is who is responsible for turning the
undetermined into a 0 or a 1.
Kind
Cause
Handling
Cost
Imputable
not recomputable
certificate missing
supply or downgrade
evidence
no
missing data
input missing
supply or suspend
collection
yes, flagged
unresolved conflict
two criteria oppose
send up or settle twice
adjudication
no
Table 2.1: The three books of the undetermined and where their cost falls
The use of the table is to prevent a common confusion: writing all three kinds as
to be supplied, so that the cost of supplying data is booked to evidence, while evidence
cannot supply data at all. Once the books are mixed, responsibility cannot be located.
The counts of this paper do not distinguish the three, because the truth table is identical,
but every handling recommendation is listed by kind, which also explains why this paper
gives counts and not institutional advice: institutional advice must be split by kind, and
kind is not a mathematical object.
3
The Cell Structure of the Three-Valued
Conjunction
3.1
The classification of twenty-seven cells
Theorem 3.1 (Twenty-seven cells). The input space {0, 1, ⊥}3 of the three-channel strong
conjunction has twenty-seven cells, of which twenty take a determinate value (0 or 1) and
seven take the undetermined; and on the eight fully determinate inputs the result agrees
cell by cell with the two-valued conjunction, that is, with the minimum.
Proof. The whole is 0 if and only if some channel is 0. Such inputs number 27 −8 = 19,
because an input with no 0 lets each channel take only 1 or ⊥, which is 23 = 8 cells. The
whole is 1 if and only if all three channels are 1: one cell. The remaining 27 −19 −1 = 7
cells are undetermined. Cell by cell, the fully determinate inputs number 23 = 8, and on
them the strong conjunction equals the minimum, that is, the two-valued conjunction.
The proof has only two steps, and the second is the rest is undetermined, which
depends on the definition of the strong conjunction being 0 absorbs, and otherwise ⊥
absorbs. If the definition were changed to ⊥takes priority over 0, the count would change
completely: the cells giving ⊥would become all nineteen cells that contain ⊥. The count
is therefore not a necessity of logic but the arithmetic of a definition; this paper chooses
the strong conjunction because institutionally it corresponds to one channel clearly false,
so the other two need not be awaited, and the price of that choice is given in Section 3.3.
Corollary 3.2 (The shape of the undetermined cells). The seven undetermined cells
are exactly those in which every channel takes 1 or ⊥and at least one channel takes ⊥,
namely (1, 1, ⊥), (1, ⊥, 1), (⊥, 1, 1), (1, ⊥, ⊥), (⊥, 1, ⊥), (⊥, ⊥, 1), (⊥, ⊥, ⊥).
The seven cells can be decomposed by the number of ⊥: three cells with exactly one
⊥, three with exactly two, and one with three, making seven. That decomposition is
5


<!-- page 6 -->

used in Section 4: it spreads the undetermined out by level, so that the probability can
be checked layer by layer instead of writing seven products at once.
3.2
Why the determinate cells agree with the binary table
The last sentence of Theorem 3.1 is easily read as an aside, but it carries the tone of the
whole paper: the addition of the third value changes no old conclusion, it only marks the
cells that were previously forced into a binary value.
It can be seen this way. Take the eight fully determinate cells on their own; they
form a sub-cube of 23, on which the strong conjunction equals the minimum, which is
the two-valued conjunction. The difference between three values and two values therefore
falls entirely on the seven undetermined cells, and those seven cells do not exist in the
binary table at all: they are not judged wrong, they have no cell. Distinguishing judged
wrong from no cell matters: the former is an error of the conclusion, the latter a gap of
expressive power.
Hence a bookkeeping principle: any report that gives only a pass rate and not, at the
same time, an undetermined rate has pressed the seven cells into one side, and the reader
cannot tell which side. That principle is written as a hard requirement in the criterion
cards of Appendix E.
3.3
The control count of the weak conjunction
Proposition 3.3 (Determinate cells of the weak conjunction). Under the weak conjunc-
tion only eight of the twenty-seven cells are determinate (seven giving 0 and one giving
1) and nineteen are undetermined; the twelve undetermined cells it has in excess of the
strong conjunction are exactly those containing a 0 together with a ⊥on another channel.
Proof. The fully determinate inputs number 23 = 8, and the weak conjunction gives the
minimum on them, hence eight determinate cells; of these only the all-one cell gives 1 and
the other seven give 0, namely the seven cells that contain a 0 and are fully determinate.
The strong conjunction determines twelve cells in excess: 19 cells containing a 0 minus 7
cells containing a 0 and fully determinate.
Those twelve cells are the whole value of a single-channel veto. To list them cell by cell
it is easiest to classify by the number of 0: inputs with exactly one 0 number 3 positions
times 22 = 4 choices for the other two channels, that is twelve cells, of which the three
with both other channels 1 stay determinate (giving 0) and the nine containing ⊥fall
back to undetermined under the weak conjunction; inputs with exactly two 0 number
3 positions times 2 choices, that is six cells, of which three are determinate and three
contain ⊥; the input with three 0 is one cell and is necessarily determinate. Among the
nineteen cells containing a 0, those containing ⊥are 9+3 = 12, which agrees with 19−7.
Number of 0
Cells
Fully determinate
Containing ⊥
0
8
1
7
1
12
3
9
2
6
3
3
3
1
1
0
total
27
8
19
Table 3.1: The cells of the input space classified by the number of zeros
6


<!-- page 7 -->

This table gives the difference between the two conjunctions at once: the strong
conjunction sets all nineteen cells containing a 0 to 0, the weak conjunction sets only
seven of them to 0 and sends the other twelve back to undetermined. The difference lies
not in the semantics of the third value but in whether a single channel may veto; the
strong conjunction allows it and the weak does not.
The price is a fall in the decidable rate, and it can be computed exactly. To return a
result the weak conjunction requires all three channels determinate, so its decidable rate
is exactly Q(1−qi−ui); at the same parameters (q = u = 0.1) it is 0.512, while the strong
conjunction gives 0.783. The difference is 0.271, exactly the probability that at least one
channel errs, that is, the excess decidable rate of the strong conjunction comes entirely
from one channel erring suffices to close the case. That reading returns in Section 4.5,
where it shows that a more conservative conjunction is not always safer.
3.4
The third value and the old conclusions
Proposition 3.4 (Compatibility). If the undetermined is mapped to 0, then on the
twenty determinate cells the three-valued table agrees exactly with the binary table, and
the difference appears only on the seven undetermined cells. The effect of introducing the
third value is therefore not to re-judge old conclusions but to mark the seven cells that
were previously forced into a binary value; counting those cells as passed or as not passed
both mistake a boundary for a conclusion.
Proof. Among the twenty determinate cells, the nineteen giving 0 still give 0 after the
mapping and the one giving 1 still gives 1; the binary conjunction gives the same values on
the corresponding inputs, that is, with ⊥read as 0, because the condition some channel
is 0 is equivalent under both readings. The seven undetermined cells map to 0, and the
binary table has no definition on those cells at all, so the difference lies only there.
The use of this proposition is not mathematics but bookkeeping: it says that recording
the undetermined as not passed is a choice of mapping, not a fact. The choice may be
made, but it must be flagged, or the reader will take the result of the mapping for the
result of the verdict.
3.5
Why 0 absorbs: the transfer of responsibility
The strong conjunction lets 0 absorb everything; that design is not a logical preference
but a product of the allocation of responsibility. One channel clearly false means that the
channel has finished its adjudication and returned a negative conclusion; at that point
whether the other two are undetermined does not affect the conclusion that the whole
fails, because the negation already stands.
Conversely, if ⊥took priority over 0, that is, any undetermined makes the whole
undetermined, then the negation of one channel would be suspended by the undetermined
of another, and responsibility would move from the channel that gave the negation to the
channel that is undetermined. That is a transfer of responsibility, and its price is a fall
in the decidable rate: by the computation of Section 4.5 the difference between the two
designs is exactly 0.271 at q = u = 0.1.
The difference between 0 absorbs and ⊥absorbs is therefore not a notation but
two regimes of responsibility: the former is whoever negates is responsible, the latter
is whoever is undetermined is responsible. This paper chooses the former because the
7


<!-- page 8 -->

burden of proof of a negation is easier to discharge than that of an undetermined: the
negating side need only produce one counterexample, while the undetermined side must
say why it cannot decide, and the latter often cannot be evidenced.
That discussion also explains why the weak conjunction has a market in practice: it
puts responsibility on all must be determinate, and thereby avoids the dispute over who is
responsible when one channel negates and two are undetermined. The price is efficiency.
Each has its place, and institutionally the choice should be set channel by channel, not
globally.
c = 0
c = 1
c = ⊥
(0,0)
(0,1)
(0, ⊥)
(1,0)
(1,1)
(1, ⊥)
(⊥, 0)
(⊥, 1)
(⊥, ⊥)
0
0
0
0
0
0
0
0
0
0
0
0
0
1
⊥
0
⊥
⊥
0
0
0
0
⊥
⊥
0
⊥
⊥
Output
0: 19 cells
1: 1 cell
⊥: 7 cells
rows: (a, b);
columns: c
Figure 3.1: The twenty-seven cells of the strong conjunction, coloured by output. Red cells give
0, the single green cell gives 1, the seven purple cells give ⊥(written U in the tables); the count
19 + 1 + 7 = 27 is the whole of Theorem 3.1.
4
The Undetermined Rate and the Agreement
Rate: the Bridge from Logic to Probability
4.1
The decidable rate once the undetermined rate enters
Definition 4.1 (Three-valued defect model). Channel i has error rate qi and undeter-
mined rate ui with qi+ui ≤1; the three channels are independent in the event of giving the
correct value. The model does not assume that error and undetermined are independent:
they are exclusive, hence a correlation of −1, and that point is used in Section 5.
Theorem 4.2 (Decidable rate). Under Definition 4.1 the probability that the strong
8


<!-- page 9 -->

conjunction returns a determinate value is
1 −
Y
(1 −qi) +
Y
(1 −qi −ui),
where the first term corresponds to at least one channel erring and the second to all three
being correct, the two being exclusive.
Proof. The whole is 0 if and only if at least one channel errs, with probability 1−
Q(1−qi);
the whole is 1 if and only if all three are correct, with probability
Q(1 −qi −ui); the
whole is ⊥if and only if there is no error and at least one undetermined, with probability
Q(1 −qi) −Q(1 −qi −ui). The three are exclusive and exhaustive, so the decidable rate
is the sum of the first two.
Substituting the readings.
Take qi = ui = 0.1 identically on the three channels:
Q(1 −qi) = 0.93 = 0.729 and Q(1 −qi −ui) = 0.83 = 0.512. Hence
P(determinate) = 1 −0.729 + 0.512 = 0.783,
P(undetermined) = 0.729 −0.512 = 0.217,
P(1) = 0.512,
P(0) = 0.271.
The four numbers sum to 1.000 and each can be checked. The meaning of this group
is that even when each channel is only one tenth undetermined, the three-channel con-
junction still leaves 21.7% of the items in the undetermined cell, because no error and
at least one undetermined must hold on all three channels at once, and the probability
accumulates at the order of 1 −(1 −u)3. The undetermined rate does not add linearly,
a point that is often underestimated.
4.2
The same-value agreement of two adjudicators
Theorem 4.3 (Three-branch decomposition of the agreement). Let adjudicators A and
B judge the same item independently, their row states (correct, wrong, undetermined)
being independent given the row, and the rows independent of one another. Let channel
i of A have error rate qi and undetermined rate ui, and of B the rates vi and wi. Then
the probability that the two return the same value is the sum of three branches:
P(both 1) =
Yh
(1 −qi −ui)(1 −vi −wi)
i
,
P(both 0) =
h
1 −
Y
(1 −qi)
i
·
h
1 −
Y
(1 −vi)
i
,
P(both ⊥) =
hY
(1 −qi) −
Y
(1 −qi −ui)
i
·
hY
(1 −vi) −
Y
(1 −vi −wi)
i
.
Proof. Both 1 requires both sides correct on all three channels, and row independence
gives the product. Both 0 requires each side to have at least one error, and independence
of the two sides gives the product. Both ⊥requires each side to have no error and at least
one undetermined, whose probability is Q(1 −q) −Q(1 −q −u), and independence gives
the product. The three branches are exclusive, since the values differ, so the agreement
is their sum.
9


<!-- page 10 -->

Substituting the same parameters (q = u = v = w = 0.1):
P(both 1) = 0.512 × 0.512 = 0.262144,
P(both 0) = 0.271 × 0.271 = 0.073441,
P(both ⊥) = 0.217 × 0.217 = 0.047089,
and the agreement is 0.382674, that is 38.27%. This reading is lower than the impression
given by each adjudicator being 78.3% decidable, because each branch requires both sides
to land in the same branch at once and the probability shrinks by a square. If only the
conditional agreement, given that both are decidable, is taken, then
(0.262144 + 0.073441)/0.7832 = 0.335585/0.613089 = 0.547,
that is 54.7%. The two readings differ by 16.4 percentage points, and the difference is only
whether the denominator counts at least one side undetermined. Any reported agreement
must state its denominator, or the two numbers will be read as a contradiction.
4.3
How much binarisation inflates the agreement
Theorem 4.4 (The shift of binarisation). If the undetermined is merged into not passed,
that is mapped to 0, the agreement becomes
P ′(same) =
hY
(1 −qi −ui)
i2 +
h
1 −
Y
(1 −qi −ui)
i2
under symmetric parameters, and its difference from the original agreement is
∆= 2
h
1 −
Y
(1 −qi)
i
·
hY
(1 −qi) −
Y
(1 −qi −ui)
i
.
Proof. After binarisation each side has pass probability Q(1−q−u) and fail probability the
rest; the two sides are independent, so the same-value rate is the sum of the two squares.
The difference from the original is concentrated on one side giving 0 while the other gives
⊥, and on its symmetric branch, each equal to [1 −Q(1 −q)] · [Q(1 −q) −Q(1 −q −u)],
whose sum is ∆.
Substituting: Q(1 −q −u) = 0.512 and 1 −0.512 = 0.488, so P ′(same) = 0.5122 +
0.4882 = 0.262144 + 0.238144 = 0.500288. The difference from 0.382674 is 0.117614, that
is 11.76 percentage points.
This is the most practical reading of the paper: pressing the undetermined into not
passed makes the agreement rise by nearly twelve points out of nothing, while the two
adjudicators have done nothing more. It explains why many reports of high agreement
collapse as soon as the undetermined is introduced: the adjudication has not become
worse, the earlier high score came from mistaking a boundary for a conclusion.
4.4
What the three branches are for
The decomposition does not only sum; it locates the source of disagreement. Take two
parameter sets as a control: group A with much undetermined (q = 0.05, u = 0.15) and
group B with much error (q = 0.15, u = 0.05); both have the same total of not giving the
correct value (0.20), so their agreements are of the same order, but their compositions
are entirely different.
10


<!-- page 11 -->

Group A: same 1 = 0.5122 = 0.2621; same 0 = (1 −0.8574)2 = 0.0203; same ⊥=
(0.8574 −0.512)2 = 0.1190; total 0.4014.
Group B: same 1 = 0.5122 = 0.2621; same 0 = (1 −0.6141)2 = 0.1489; same ⊥=
(0.6141 −0.512)2 = 0.0104; total 0.4214.
The two totals differ by 0.02, but the compositions differ by a factor of seven: in
group A the same-⊥branch is 5.9 times the same-0 branch, and in group B the reverse,
the same-0 branch being 14.3 times the same-⊥branch. The former is the pattern of
each keeping its own reserve, the undetermined coming from the same missing data; the
latter is the pattern of erring together, both wrong and wrong in agreement.
The control gives a diagnostic criterion: a high or low agreement is not enough to
judge quality; one must look at the ratio of same-0 to same-⊥. A ratio far above one
is the signal of common error, a ratio far below one the signal of common reserve. This
paper writes the ratio as σ = P(same 0)/P(same ⊥) and recommends reporting it beside
the agreement, since on the agreement alone the two groups are almost indistinguishable.
4.5
Is a more conservative conjunction safer
The weak conjunction is often recommended on the ground that all three determinate
before a conclusion is more cautious. That reason is only half true: it does reduce wrong
verdicts, but it also pushes many items that could be decided into the undetermined, and
the undetermined has a cost of its own, since it must be looked at again or suspended.
Theorem 4.5 (Decidable rates of the two conjunctions). At the same parameters the
decidable rate of the strong conjunction is 1 −Q(1 −qi) + Q(1 −qi −ui) and that of the
weak conjunction is Q(1 −qi −ui); their difference is exactly the probability 1 −Q(1 −qi)
that at least one channel errs.
Proof. The weak conjunction returns a result only when all three channels are determi-
nate, so its probability is Q(1 −q −u); the strong conjunction adds the branch at least
one channel errs, so the difference is 1 −Q(1 −q).
At q = u = 0.1 the strong conjunction gives 0.783 and the weak 0.512, a difference
of 0.271. The weak conjunction therefore moves 27.1% of the items from decidable to
undetermined, and the great majority of that 27.1% are cases where one channel clearly
errs and the other two are undetermined, which under the strong conjunction are already
closed as not passed.
The price converts into workload: if every undetermined item needs one manual review
at unit cost cr, the extra cost of the weak conjunction is 0.271×N ×cr with N items. At
N = 10000 and cr = 1 the extra cost is 2710, and the caution it buys does not exist in
the one-channel-error case at all, because both conjunctions end in not passed and only
the weak one takes a longer path.
This is not to say the weak conjunction is useless. It is necessary in one situation: when
the error of one channel is itself suspect, for instance when its error rate is anomalously
high and the criterion rather than the item is suspected of being broken, suspending the
conclusion is sounder than vetoing outright. The correct use is therefore set per channel:
strong conjunction on channels of high credibility, weak on suspect ones.
11


<!-- page 12 -->

4.6
The effective sample under correlated defects
Definition 4.6 (Exchangeable correlation). The defect indicators X1, . . . , Xn of n crite-
ria are exchangeable: P(Xi = 1) = p for every i, and the pairwise correlation is ρ, that
is Cov(Xi, Xj) = ρ p(1 −p) for i̸ = j. All conclusions of this section hold only inside this
model.
Theorem 4.7 (Variance and effective sample). Under the exchangeable correlation model,
Var
X
Xi

= n

1 + (n −1)ρ

p(1 −p),
and compared with the independent case the nominal sample needed to estimate the mean
is multiplied by 1 + (n −1)ρ; equivalently the effective sample is
neff = n/

1 + (n −1)ρ

.
Proof. Var(P Xi) = P Var(Xi) + 2 P
i<j Cov(Xi, Xj) = n p(1 −p) + 2
n
2

ρp(1 −p) =
n(1 + (n −1)ρ)p(1 −p). The variance of the mean divides this by n2, giving exactly a
factor 1 + (n −1)ρ over the independent p(1 −p)/n.
The proof is one line of algebra, but its meaning deserves unpacking: the inflation
factor depends only on n and ρ, not on p. Whether the error rate of a criterion is one
per cent or fifty per cent, the penalty of correlation is the same. That p does not enter
the factor is often overlooked, and it is exactly why the reading table below can be laid
out in the two columns (n, ρ).
Reading 4.8 (Three groups). With p out of the picture, only (n, ρ) is listed:
(n, ρ) = (100, 0.01) : deff = 1 + 99 × 0.01 = 1.99, neff = 100/1.99 = 50.25;
(n, ρ) = (1000, 0.01) : deff = 1 + 999 × 0.01 = 10.99, neff = 1000/10.99 = 90.99;
(n, ρ) = (100, 0.05) : deff = 1 + 99 × 0.05 = 5.95, neff = 100/5.95 = 16.81;
(n, ρ) = (1000, 0.05) : deff = 1 + 999 × 0.05 = 50.95, neff = 1000/50.95 = 19.63.
One thing in the four lines must be said plainly: when n rises from 100 to 1000
with ρ held at 0.01, the effective sample rises only from 50.25 to 90.99, ten times the
nominal sample buying 1.81 times the effective sample. At ρ = 0.05 the effective sample
at n = 1000 is only 19.63, lower than the 50.25 of n = 100 at ρ = 0.01. This shows that
measuring more criteria and lowering the correlation between criteria are two different
roads, and the second is the steeper.
Theorem 4.9 (The cap on the effective sample). Under the exchangeable correlation
model, for 0 < ρ ≤1,
neff = n/

1 + (n −1)ρ

≤1/ρ,
and at ρ = 1 one has neff = 1. Once the positive correlation is fixed, the effective sample
is capped by the constant 1/ρ, and increasing n cannot break the line.
Proof. n ≤(1/ρ)(1 + (n −1)ρ) is equivalent to 0 ≤1 −ρ, true for ρ ≤1; at ρ = 1,
neff = n/n = 1.
12


<!-- page 13 -->

This turns the phenomenon of the previous reading into a hard conclusion: at ρ = 0.01
the cap is 100, n = 1000 gives 90.99, and n →∞only approaches 100; at ρ = 0.05 the
cap is 20, n = 1000 is already 19.63, and adding sample is nearly useless. Any design that
hopes to buy precision by measuring a few more criteria hits this ceiling first; reporting
a sample size without reporting ρ is reporting a quantity with no upper constraint.
Model
deff
neff
Cap 1/ρ
Structure
exchangeable, ρ = 0.01, n = 100
1.99
50.25
100
single block
exchangeable, ρ = 0.01,
n = 1000
10.99
90.99
100
single block
exchangeable, ρ = 0.05, n = 100
5.95
16.81
20
single block
exchangeable, ρ = 0.05,
n = 1000
50.95
19.63
20
single block
blocked, m = 10, ρin = 0.05,
ρout = 0.01, n = 100
2.35
42.55
—
ten blocks
Table 5.1: Effective sample under the exchangeable and the blocked model
4.7
Blocked correlation: a generalisation that gives bounds
only
The exchangeable model requires ρ to be the same for every pair and the marginals to
be equal.
Real criteria often cluster by source: criteria from one issuer are strongly
correlated, those from different issuers weakly. The exchangeable conclusion then does
not apply, and only a block model does.
Let the criteria fall into b blocks of m each, with within-block correlation ρin, between-
block correlation ρout, and ρin ≥ρout. Then
Var
X
X

= n p(1 −p)
h
1 + (m −1)ρin + (n −m)ρout
i
.
This is the standard form of stratified sampling.
Substituting m = 10, ρin = 0.05,
ρout = 0.01, n = 100:
deff = 1 + 9 × 0.05 + 90 × 0.01 = 1 + 0.45 + 0.90 = 2.35,
neff = 100/2.35 = 42.55.
Compared with the 16.81 of the exchangeable model at ρ = 0.05, the blocked model gives
one and a half times the effective sample. It is therefore both more accurate and cheaper
to put the correlation all inside the blocks than to cut at the worst ρ. But it is available
only when ρin ≥ρout; if the between-block correlation is actually higher, for instance
when every criterion cites the same upstream rule, the block model underestimates the
correlation and returns an effective sample that is too high, in the direction of over-
confidence.
The three rows of Table 5.1 show that the structure of the correlation matters more
than its strength: both the 42.55 of the blocked structure and the 50.25 of weak correlation
are of one order, while the flat 16.81 is three times off. A report of the effective sample
should therefore state the structure first, whether blocked and how large the blocks, and
the strength second.
4.8
How to estimate the strength: a quantity that cannot be
estimated well
So far ρ has been treated as known; in practice it must be estimated. This section gives
the estimator and one conclusion that must be admitted: when the number of criteria is
13


<!-- page 14 -->

small, ρ is estimated badly, and the direction of the badness is downwards.
Let the defect indicators xi,t of n criteria be observed on N items. The estimate of p
is ˆp = total defects /(nN), and the moment estimate of ρ is
ˆρ =
P
i<j
P
t(xi,t −ˆp)(xj,t −ˆp)
n
2

N ˆp(1 −ˆp)
.
This is the average pairwise covariance divided by the variance, the same form as the
definition of the exchangeable model. Its bias is O(1/N) and negligible for large N; its
variance is not.
Under an approximate normal assumption the standard error of ˆρ is about
SE ≈
v
u
u
t2(1 −ρ)2
n(n −1) .
At n = 10 and ρ = 0.05 this gives SE ≈
q
2 × 0.9025/90 =
√
0.02006 = 0.1416, so the
ninety-five per cent interval is about 0.05±0.28, with a negative lower limit and an upper
limit of 0.33: an estimate that ρ is about 0.05 may in fact lie anywhere from 0 to 0.33. At
n = 50 the error is 0.0271 and the interval about ±0.053; at n = 100 the error is 0.0192
and the interval about ±0.038.
The three lines show that raising the number of criteria from ten to fifty cuts the
standard error fivefold. The cost of estimating ρ therefore falls on the number of criteria,
not on the number of items: items affect only the bias, criteria decide the variance. This
is contrary to the intuition of measuring more items: more items estimate ˆp well but not
ˆρ, because ρ is a relation between criteria and needs the number of criterion pairs, which
grows as n2 while the standard error falls as n.
The institutional meaning is that a system with only five to ten criteria cannot
meaningfully report ρ = 0.05, because the interval crosses zero.
The correct form is
to report the interval and to compute neff from its upper limit, that is to price at the
worst case, which is isomorphic to the staking practice of Verdict L.
0.2621
different: 0.6173
three-valued
0.3827
0.0734
0.0471
0.2621
0.2381
different: 0.5000
binarised
0.5003
probability of the same value (width normalised to one)
both 1
both 0
both ⊥
different
Figure 4.1: The three-branch agreement and the shift produced by binarisation, at q = u = 0.1
on three channels
14


<!-- page 15 -->

5
The Identity of the Two-Channel Case
5.1
The Pearson parameterisation
Theorem 5.1 (The identity for two correct channels). Let the two channels have error
probabilities q and v, and let the Pearson correlation of the defect indicators be ρ =
Cov(X1, X2)/
q
q(1 −q)v(1 −v). Then the probability that both channels are correct is
P = 1 −q −v + qv + ρ
q
q(1 −q) v(1 −v).
Proof. P(both correct) = 1 −q −v + P(both wrong), and P(both wrong) = qv +
Cov(X1, X2) = qv + ρ
q
q(1 −q)v(1 −v). Substitution gives the result.
One property of the identity must be stressed: it is an identity, not an inequality.
Given (q, v, ρ) the value of P is fully determined, with no lower and upper bound to
choose between. At ρ = 0 it gives 1 −q −v + qv, one term qv more than the naive union
bound 1 −q −v, because both wrong is not empty, and that term is exactly the overlap
of two independent channels.
5.2
Two parameterisations
Proposition 5.2 (Equivalence of the two readings). If the correlation parameter is
redefined in the covariance reading ρ′ = Cov(X1, X2)/√qv, the same conclusion reads
P = 1 −q −v + qv + ρ′√qv,
and the conversion between the two readings is ρ′ = ρ
q
(1 −q)(1 −v). The two formulas
agree value by value and differ only in the name of the parameter.
Proof. ρ′√qv = Cov = ρ
q
q(1 −q)v(1 −v), and substitution gives the result.
The difference between the two readings is not mathematics but origin: the Pearson
ρ is bounded in [−1, 1], while the covariance ρ′ is bounded in [−ρ′
max, ρ′
max] with ρ′
max =
q
qv/((1 −q)(1 −v)), which moves with q and v. Using ρ′ one therefore cannot say the
coefficient lies between minus one and one, only that it lies in its attainable interval.
Mixing the two is the first counterexample that Appendix C says must be refused.
5.3
Two groups of readings and one wrong version
Reading 5.3. Take two parameter sets and check the two readings side by side.
First set, q = 0.1, v = 0.1, ρ = 0.5: R = √0.09 × 0.09 = 0.09 and P = 0.81 + 0.5 ×
0.09 = 0.855; ρ′ = 0.5 ×
√
0.81 = 0.450 and √qv =
√
0.01 = 0.1, so ρ′√qv = 0.045 and
P = 0.81 + 0.045 = 0.855. The two formulas agree.
Second set, q = 0.2, v = 0.1, ρ = 0.8: R = √0.16 × 0.09 = 0.12 and P = 0.72 +
0.8 × 0.12 = 0.816; ρ′ = 0.8 × √0.8 × 0.9 = 0.8 × 0.8485 = 0.6788 and ρ′√
0.02 =
0.6788 × 0.1414 = 0.0960, so P = 0.72 + 0.096 = 0.816. The two formulas agree.
The intermediate quantities of both sets deserve to be printed for checking: in the first
set √qv = 0.1 multiplied by ρ′ = 0.450 is exactly 0.045, and if √qv were mistakenly taken
as 0.1414, which is
√
0.02 of the second set, one would get 0.0636 and contradict the first
formula. Cases in which the two formulas ought to agree but do not are almost always a
15


<!-- page 16 -->

mis-taken intermediate quantity in one of them; a check should print the intermediates
item by item rather than compare only the final values.
The wrong version: if the coefficient of the correlation term is written as 2, the first set
gives 0.81 + 2 × 0.5 × 0.09 = 0.900, above the true 0.855. This is not a more conservative
lower bound but a mis-remembered coefficient, because P(both wrong) = qv + Cov carries
no factor 2. Any claim that the version with coefficient 2 is a lower bound is refuted by
the first set.
5.4
Direction: positive correlation raises agreement without
reducing error
Corollary 5.4 (Direction). ρ ≥0 raises both both-correct and both-wrong, hence raises
the probability that the two verdicts agree; if transitivity is read as two verdicts agreeing,
positive correlation makes transitivity easier to hold, not harder.
Proof. P(both correct) rises linearly in ρ; P(both wrong) = qv+ρ√· also rises; their sum
is the agreement, which therefore rises in ρ.
The corollary is easily read as positive correlation is good, and the opposite is true:
it raises both-wrong as well, so a high agreement does not mean few errors. In a system
with ρ = 0.9 the two almost always agree, and what they agree on may be being wrong
together. To distinguish the two one must report q, v and ρ together; a single agreement
rate fuses them into one number.
For ρ < 0 Theorem 5.1 is still an identity, but to use it as a lower bound one must
take the larger of it and the Fréchet bound max(0, 1 −q −v), because under negative
correlation the two channels tend to compensate and P may lie above the Fréchet bound
or below the independent value 1 −q −v + qv. This is written in the boundary chapter,
since it is the typical misuse of an identity used as a bound.
5.5
Beyond two channels: a conclusion that gives bounds only
The two-channel identity is clean; from three channels on there is no closed form, because
the joint distribution of third and higher order is needed. But there is one bound that
needs no higher-order distribution and deserves its own statement.
Theorem 5.5 (Fréchet bound for three correct channels). Let the three channels have
error probabilities q1, q2, q3. Then
1 −(q1 + q2 + q3) ≤P(all correct) ≤1 −max(q1, q2, q3).
Proof. The lower bound is only the union bound applied to the three error events:
P(at least one error) ≤
P
i qi, so P(all correct) ≥1 −P qi.
The upper bound is the
single-channel bound: P(all correct) ≤P(channel i correct) = 1 −qi for every i, and
the smallest of the three gives the bound, which is attained when one channel errs with
probability zero and the others carry the whole error.
At qi = 0.1 the lower bound is 0.7 and the upper 0.9, an interval of width 0.2. Under
independence the true value is 0.729, inside the interval and towards the lower end; under
complete positive correlation, all three erring together, the true value is 1 −0.1 = 0.9,
16


<!-- page 17 -->

exactly the upper bound. The interval therefore encloses both independence and complete
correlation, and its width 0.2 is the price of not knowing the correlation structure.
The bound cannot compute an exact value, but it can refute: if someone claims an
all-correct rate of 0.95 at qi = 0.1, then 0.95 > 0.9 exceeds the upper bound and must be
wrong. Such refutations have their entries in the machine-check protocol of Appendix B.
6
The Agreement Coefficient: the Relation between
κ and ρ
6.1
The algebraic form of κ
Definition 6.1 (Two-valued κ). Let two adjudicators have only correct and wrong. With
observed agreement po and expected agreement pe computed from the marginals indepen-
dently,
κ = po −pe
1 −pe
.
Theorem 6.2 (Closed form of κ). Under the setting of Theorem 5.1 with no undeter-
mined,
κ =
2ρ
q
q(1 −q)v(1 −v)
q + v −2qv
.
Proof. po = P(both correct)+P(both wrong) = 1−q−v+2qv+2ρ
q
q(1 −q)v(1 −v) and
pe = (1−q)(1−v)+qv. Subtraction gives po −pe = 2ρ√·, while 1−pe = q +v −2qv.
6.2
Two endpoints: κ = ρ and κ = 0
Corollary 6.3 (Equal error rates give κ = ρ). If q = v then κ = ρ: when the two error
rates are equal the agreement coefficient is the correlation itself.
Proof. The denominator q + v −2qv
=
2q −2q2
=
2q(1 −q); the numerator
2ρ
q
q(1 −q)q(1 −q) = 2ρq(1 −q); the quotient is ρ.
The corollary translates a high κ into a checkable sentence: a high κ means the two err
in step. It also refutes a common expectation, that a high κ means reliable adjudication.
Reliability requires small q and v and is independent of κ: at q = v = 0.5 and ρ = 1 one
has κ = 1 while the two adjudicators are equivalent to coin tosses.
Corollary 6.4 (Conditional independence gives zero κ). If the two adjudicators are
independent given the row state, that is with no common error source, then ρ = 0 and
κ = 0.
Proof. Conditional independence means Cov = 0, and Theorem 6.2 gives κ = 0.
The two corollaries together say that κ measures synchrony, not correctness. A report
that gives κ without q and v leaves the reader unable to tell highly reliable synchrony
from highly erroneous synchrony.
17


<!-- page 18 -->

Reading 6.5. Take three parameter sets: at q = v = 0.1 and ρ = 0.5, κ = 0.5000,
equal to ρ; at q = 0.1, v = 0.2, ρ = 0.5, the numerator is 2 × 0.5 × 0.12 = 0.120 and
the denominator 0.26, so κ = 0.4615; at q = 0.1, v = 0.2, ρ = 1.0, the numerator is
0.240 and the denominator 0.26, so κ = 0.9231. The second and third lines show that
with unequal error rates κ is below ρ, the gap coming from the denominator q + v −2qv
exceeding the coefficient of
q
q(1 −q)v(1 −v) in the numerator. A κ near one is therefore
not equivalent to a ρ near one unless q and v are close.
6.3
Binarisation pulls κ towards ρ
Theorem 6.6 (Symmetric binarisation leaves κ unchanged). Let q = v and u = w.
Binarisation merges the undetermined into not passed, raising both error rates to q + u
and v + w. Since the two remain equal, Corollary 6.3 gives κ = ρ, the same as before.
Proof. In the symmetric case q + u = v + w, so the condition of equal error rates still
holds, Corollary 6.3 applies directly, and κ equals ρ as before.
The asymmetric case is otherwise: if q̸ = v, binarisation raises the two error rates
by u and w; if u̸ = w the difference of the new rates changes and κ moves with it. The
direction is decided by the numerator and denominator of Theorem 6.2 together, usually
towards levelling the error rates, that is κ towards ρ.
Reading 6.7. Take q = 0.1, v = 0.2, ρ = 0.5, and merge the undetermined rate u = 0.1
of A into not passed, raising q to 0.2: originally κ = 0.4615 with po = 0.816; after
binarisation q′ = v′ = 0.2, κ = 0.5000 with po = 0.800. One number rises and the other
falls: κ up by 0.0385, po down by 0.016. κ rises because binarisation levels the unequal
error rates and pulls κ towards ρ; po falls because the error rates rise overall. The reading
means that binarisation does not raise everything, it pulls κ towards ρ and po towards the
value set by the error rates. Testing with κ whether the undetermined has been handled
correctly is therefore void: it is almost insensitive to the operation.
6.4
Why report κ at all
Since κ is not reliability, why report it. Because it has a property found nowhere else: it is
sensitive to the common error source and insensitive to the difficulty of each adjudication.
If the two use the same data and the same terminology, ρ is high and κ is high; if each
gathers evidence independently, ρ is low and κ is low. κ is therefore an indicator of a
common source, not of correctness.
Quantity
What it measures
What it does not
agreement po
frequency of the same value
correctness
κ
common error source (synchrony)
reliability
q, v
the error rate of each side
correlation
neff
penalty of correlation on the
sample
structure
Table 7.1: The minimal set of a report and what each quantity does not measure
The four rows together are the minimal set of a report: giving any one alone presses
out the information of the other three. This paper recommends giving all four and placing
κ beside ρ, so that the reader can tell whether a high κ is high synchrony or a high ρ.
18


<!-- page 19 -->

6.5
The multi-rater form: Fleiss’s κ and the average pairwise ρ
A single κ handles only two raters. For many raters the usual form is Fleiss’s: with m
raters scoring N items, agreement proportion pt per item and mean ¯p,
κF = (¯p −pe)/(1 −pe),
with pe computed from the marginal proportions of the raters. This section connects it
with the conclusions above.
Proposition 6.8 (Multi-rater κ and the average pairwise ρ). If the m raters have pairwise
equal error rates q and pairwise defect correlation ρ, then κF = ρ.
Proof. The pairwise agreement is ppair = P(both correct) + P(both wrong) = 1 −2q +
2q2 + 2ρq(1 −q) and pe = (1 −q)2 + q2 = 1 −2q + 2q2. Subtraction gives 2ρq(1 −q) and
the denominator 1 −pe = 2q(1 −q), whose quotient is ρ. Fleiss’s ¯p is the weighted mean
of ppair, equal to it when every pair is identically distributed, so κF = ρ.
The proposition says that a high multi-rater κ likewise means only synchrony, and
that it presses m raters into one number, losing which pair is more synchronous. At
m = 5 there are ten pairs to two raters, and κF is the mean of those ten ρ; a mean of 0.5
may come from all 0.5 or from half 0.9 and half 0.1, two situations handled completely
differently.
m
Pairs
Property of κF
2
1
equal to the ρ of that pair
3
3
mean of the three pairwise ρ
5
10
mean of ten pairwise ρ, variance shrinking as 1/
√
10
Table 7.2: Raters, pairs and what the multi-rater coefficient hides
A multi-rater report should therefore give both the average ρ and the maximum ρ,
since the latter decides the staking and the sample penalty in the worst case. Giving only
κF is giving only the average, and the reader cannot know whether one pair is almost
perfectly synchronous.
6.6
Three boundary lines for the undetermined
The first: the undetermined is not an error. Counting the undetermined into the error
rate inflates q and shifts both neff and κ; every formula of this paper requires q and u to
be listed separately.
The second: the undetermined is not a missing value. A missing value can be imputed,
the undetermined cannot: imputation would make the adjudicator’s judgment for it,
which the books do not allow. The counts of this paper treat the undetermined as an
independent value exactly in order to forbid imputation.
The third: the undetermined is not a suspension.
A suspension is a state of the
process, the undetermined is a result of the verdict; the former changes with time and
the latter does not. Recording the undetermined as suspended leads the reader to think
it will change by itself and therefore not to handle it.
The three lines make one sentence: the undetermined must have its own cell, its own
probability and its own book; it can borrow neither the book of error nor the book of
missingness.
19


<!-- page 20 -->

7
Boundaries and Non-Claims
First, the twenty-seven-cell classification is a finite enumeration, not a deep result in the
sense of a theorem. Its value is to fix the coordinates of the undetermined so that the
boundary can be cited; its proof has two steps and any reader can redo it.
Second, neff holds only inside the exchangeable model; neither blocked nor time-
varying correlation is covered. The blocked model is available only when ρin ≥ρout, and
otherwise underestimates the correlation. Wherever the formula is cited the model must
be named, and the reading table fixes the model name in its caption.
Third, Theorem 5.1 is an identity and not an inequality; it may be used directly as
a lower bound only when ρ ≥0, and for ρ < 0 it must be compared with the Fréchet
bound and the larger taken.
Fourth, the closed form of the agreement in Section 4 relies on conditional indepen-
dence given the row state. Real adjudicators often share data sources, so conditional
independence often fails; the closed form then gives what the agreement ought to be if
independent, a value for comparison and not a measurement.
Fifth, this paper does not claim a unique semantic reading of the undetermined: it
may be not recomputable, missing data, or unresolved conflict; the three are identical on
the truth table and different in the books.
Sixth, this paper does not claim parameter readings of any real authorisation table
or criterion family: all values of (q, v, ρ) and (n, ρ) are constructed examples, used to pin
down the shape of the formulas, not measurements. Any citation of these readings as the
measured agreement of some system is a misreading.
7.1
Interfaces with neighbouring verdicts
The three-valued count and the closed agreement of this paper are quantities that three
neighbouring verdicts can cite directly: the account of recognition (Verdict I), the account
of justification (Verdict K), and the account of armament (Verdict L). One interface each.
For the account of recognition: neff gives the conversion of the effective number of
checkers along a chain of recognition. If the checkers of each segment along a chain are
pairwise correlated at ρ = 0.05, then a chain of ten segments has an effective number
of checkers of only 16.81/5.95 ≈2.8, taking the readings computed at one hundred
segments, so the safety gain of multiple recognition is far smaller than the number of
segments suggests. This interface and the total difference set decides safety of Verdict I
are two writings of the same fact.
For the account of justification: the relation between κ and ρ says that the three
readings of a conjunction cannot be validated by an agreement coefficient. If the three
readings of a judgment sheet are rated by the same panel, a high κ says only that
the ratings are synchronous; to test whether the three readings are really independent
one must look at ρ and at q, v listed separately. This interface complements the three
readings are incommensurable of Verdict K: K says logically irreducible, this paper says
statistically uncheckable by κ.
For the account of armament: q and v here are the source of the single-channel
capture rate. The two-channel recomputation of Verdict L raises q1 to q(κ), and κ here
is exactly the measure of the correlation of two-channel defects; the same symbol with
the same meaning in both places can be substituted directly. This interface is the most
solid between this paper and L: the correlation κ of L can be estimated by the moment
20


<!-- page 21 -->

estimator here and priced by the threshold formula of L.
The common point of the three interfaces: this paper supplies quantities and the
neighbouring verdicts supply the criteria that use them. Whether an interface works
depends on whether the symbols are synonymous, and Verdict K’s table of symbols sets
the precedent, that one symbol with different meanings in two sections must be listed
twice; this paper follows it.
7.2
Three common misuses
Misuse one: taking the twenty cells as the denominator of the pass rate. Seven of the
twenty-seven are undetermined; removing them from the denominator inflates the pass
rate, and merging them into it depresses the rate. Both are self-consistent but must be
flagged; unflagged, the reader cannot recompute.
Misuse two: taking neff as a discount on the sample size. neff is an equivalent in-
dependent sample, not a discounted sample; it cannot be used to rescale a confidence
interval directly, because the form of the variance has changed, from p(1 −p)/neff to
p(1 −p)(1 + (n −1)ρ)/n. The two are close for small ρ and far apart for large.
Misuse three: taking κ as a quality score. A high κ may be highly reliable synchrony
or highly erroneous synchrony; to distinguish, q and v must be reported. A report that
gives κ alone is judged non-conforming under criterion card E7 of this paper.
The common form of the three is taking a conditional quantity for an unconditional
one. All the boundary statements of this paper reduce to one sentence: every number
carries its condition, and without the condition the number means nothing.
8
Conclusion
Four sentences. First, the three-valued conjunction divides the twenty-seven cells into
twenty and seven, and the seven undetermined cells have an exact shape; the weak
conjunction collapses to eight determinate cells, and the twelve it loses are exactly the
value of a single-channel veto; the determinate cells agree with the binary table cell by
cell, so the third value marks a boundary rather than re-judging.
Second, once the undetermined rate enters, the decidable rate is 1−Q(1−qi)+ Q(1−
qi −ui); with one tenth undetermined on each channel, the three-channel conjunction
leaves 21.7% in the undetermined cell, so the undetermined does not add linearly.
Third, the same-value agreement of two adjudicators decomposes into three branches,
0.3827 at the parameters used here; merging the undetermined into not passed inflates
the agreement to 0.5003, an inflation of 11.76 percentage points. That is the quantitative
form of mistaking a boundary for a conclusion.
Fourth, correlated defects fold n into n/(1 + (n −1)ρ) and cap it at 1/ρ; the two-
channel both-correct probability is an identity; κ equals ρ when the two error rates are
equal and is identically zero under conditional independence, so a high κ says only that
the errors are in step, not that the adjudication is reliable.
Record of Falsification
The paper is built so that every quantitative sentence can be falsified on its own. Three
classes of statement are separated throughout. The first class is closed-form: a formula
21


<!-- page 22 -->

is given and a value substituted, so that the reader can recompute the value with a
calculator and obtain the same digits; the decidable rate, the three branches of the
agreement, the shift of binarisation, the effective sample and κ all belong here.
The
second class is enumeration: a finite domain is listed exhaustively, the twenty-seven cells,
the eight determinate cells of the weak conjunction, the twelve cells it loses; the count is
the evidence. The third class is identity: a relation holds for every value of its parameters,
and the only way to falsify it is to exhibit a parameter set at which the two sides differ,
which Appendix C does for the wrong versions.
What is not in any of the three classes is not claimed. No reading in this paper comes
from measurement of a real criterion family, no random sampling was run, and no Monte
Carlo check is invoked as evidence. Where a statement would require a run that was not
performed, the entry carries not_run, and the absence of a run is never converted into a
claim of verification. The machine-check protocol of Appendix B lists, for each group of
readings, the input domain, the predicate, the criterion and the cost, so that a checker
can be written in a few lines and the readings of this paper refuted one by one.
22


<!-- page 23 -->

No.
Assertion
Reading
Check
Status
1
cells of the input space
27
enum
pass
2
determinate cells, strong conjunction
20
enum
pass
3
undetermined cells, strong conjunction
7
enum
pass
4
determinate cells, weak conjunction
8
enum
pass
5
cells lost by the weak conjunction
12
enum
pass
6
giving 1, strong conjunction
1 cell
enum
pass
7
giving 0, strong conjunction
19 cells
enum
pass
8
decidable rate, q = u = 0.1
0.783
closed
pass
9
undetermined rate, q = u = 0.1
0.217
closed
pass
10
probability of 1, q = u = 0.1
0.512
closed
pass
11
probability of 0, q = u = 0.1
0.271
closed
pass
12
same 1, symmetric parameters
0.262144
closed
pass
13
same 0, symmetric parameters
0.073441
closed
pass
14
same ⊥, symmetric parameters
0.047089
closed
pass
15
agreement, symmetric parameters
0.382674
closed
pass
16
conditional agreement
0.547
closed
pass
17
binarised agreement
0.500288
closed
pass
18
inflation from binarisation
0.117614
closed
pass
19
agreement, group A (q = 0.05, u = 0.15)
0.4014
closed
pass
20
agreement, group B (q = 0.15, u = 0.05)
0.4214
closed
pass
21
ratio σ in group A
5.9
closed
pass
22
ratio σ in group B
14.3
closed
pass
23
neff, (100, 0.01)
50.25
closed
pass
24
neff, (1000, 0.01)
90.99
closed
pass
25
neff, (100, 0.05)
16.81
closed
pass
26
neff, (1000, 0.05)
19.63
closed
pass
27
cap 1/ρ at ρ = 0.05
20
proof
pass
28
neff, blocked model
42.55
closed
pass
29
two correct, (0.1, 0.1, 0.5)
0.855
closed
pass
30
two correct, (0.2, 0.1, 0.8)
0.816
closed
pass
31
κ at q = v = 0.1, ρ = 0.5
0.5000
closed
pass
32
κ at q = 0.1, v = 0.2, ρ = 0.5
0.4615
closed
pass
33
κ at q = 0.1, v = 0.2, ρ = 1.0
0.9231
closed
pass
Table R.1: The ledger of readings: what is asserted, what value it takes, how it is checked, and
whether it passed
23


<!-- page 24 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Kleene, Stephen C. 1952. Introduction to Metamathematics. Amsterdam: North-Holland.
[2] Łukasiewicz, Jan, and Alfred Tarski. 1930. “Untersuchungen über den Aussagenkalkül.”
Comptes Rendus de la Société des Sciences et des Lettres de Varsovie 23: 30–50.
[3] Kish, Leslie. 1965. Survey Sampling. New York: Wiley.
[4] Cochran, William G. 1977. Sampling Techniques. 3rd ed. New York: Wiley.
[5] Fréchet, Maurice. 1951. “Sur les tableaux de corrélation dont les marges sont données.”
Annales de l’Université de Lyon, Sciences 14: 53–77.
[6] Hoeffding, Wassily. 1942. “Stochastische Korrelationsprobleme.” Skandinavisk
Aktuarietidskrift 25: 113–141.
[7] Nelsen, Roger B. 2006. An Introduction to Copulas. 2nd ed. New York: Springer.
[8] Lehmann, Erich L. 1966. “Some Concepts of Dependence.” Annals of Mathematical
Statistics 37 (5): 1137–1153.
[9] Esary, James D., Frank Proschan, and David W. Walkup. 1967. “Association of Random
Variables, with Applications.” Annals of Mathematical Statistics 38 (5): 1466–1474.
[10] Cohen, Jacob. 1960. “A Coefficient of Agreement for Nominal Scales.” Educational and
Psychological Measurement 20 (1): 37–46.
[11] Fleiss, Joseph L. 1971. “Measuring Nominal Scale Agreement among Many Raters.”
Psychological Bulletin 76 (5): 378–382.
[12] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the Verdict
- The Residual Structure of Machine Decidability and the Mechanism of Temporal
Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
[13] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict
and the Reach of Truth - the Residual Operator, Temporal Leakage and the Invariant
Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine
Proof - Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of
Understanding.” Zenodo. https://doi.org/10.5281/zenodo.24994039.
24


<!-- page 25 -->

[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of Evolution -
Selection Circuits, Multi-Level Granularity, and the Clearing House of a Silicon Ecology.”
Zenodo. https://doi.org/10.5281/zenodo.24994618.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the Network in
the Post-AI Era - A Conceptual Framework Centred on Verifiable Performance.” Zenodo.
https://doi.org/10.5281/zenodo.24995394.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Problem after
Artificial Intelligence - Verdict Coalitions, Layered Capture, and Defences inside the
Protocol.” Zenodo. https://doi.org/10.5281/zenodo.24996699.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts G; The Arms Race of
Verification - Coevolutionary Dynamics of Solvers and Checkers.” Zenodo.
https://doi.org/10.5281/zenodo.24998520.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form of the
Protocol Layer after Artificial Intelligence - Verdicts, Review, and Machine Settlement.”
Zenodo. https://doi.org/10.5281/zenodo.25009591.
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts I; The Application-Layer
Entrance after Artificial Intelligence - Agentic Consumption, Agentic Search, AI-Native
Games and the Personal Avatar.” Zenodo.
https://doi.org/10.5281/zenodo.25010524.
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts J; The Third Ledger - The
Accounts of Authorisation and Justification.” Zenodo.
https://doi.org/10.5281/zenodo.25027343.
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts K; The Inter-Verdict Relation -
Recognition, Conflict and the Fixed Point between Courts.” Zenodo.
https://doi.org/10.5281/zenodo.25027905.
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts L; The Ledger of the Great
Error - A Constitution of Repair after a Failed Adjudication.” Zenodo.
https://doi.org/10.5281/zenodo.25030285.
25


<!-- page 26 -->

Appendix A. The Full Table of Twenty-Seven Cells
The rows are the nine combinations (a, b) of the first two channels, the columns the three
values of the third channel c, and the entries the result of the strong conjunction, with
U for undetermined.
(a, b)\c
0
1
U
(0, 0)
0
0
0
(0, 1)
0
0
0
(0, U)
0
0
0
(1, 0)
0
0
0
(1, 1)
0
1
U
(1, U)
0
U
U
(U, 0)
0
0
0
(U, 1)
0
U
U
(U, U)
0
U
U
Table A.1: The strong conjunction on all twenty-seven inputs
Count: 0 in nineteen cells, 1 in one, U in seven, total twenty-seven. Under the weak
conjunction the determinate cells of the same table fall to eight (seven giving 0, one
giving 1), and the other nineteen are U: all inputs containing U, plus the twelve cells
that contain 0 and also U.
The cell-by-cell check needs care with the rows containing a 0. In those rows c may
take any value and the result is 0; the (a, b) combinations containing a 0 are (0, 0), (0, 1),
(0, U), (1, 0), (U, 0), five of them, three columns each, fifteen cells; adding the cells with
c = 0 in the four remaining rows (1, 1), (1, U), (U, 1), (U, U), four more, gives nineteen.
The value 1 occurs only at (1, 1, 1). The remaining 27−19−1 = 7 cells are U. The three
numbers sum to twenty-seven, in agreement with Theorem 3.1.
26


<!-- page 27 -->

Appendix B. The Recomputation List and the
Machine-Check Protocol
B.1 The recomputation list
The twenty-seven cells: fully enumerated, twenty determinate and seven undetermined;
disagreement with the two-valued conjunction on the eight fully determinate cells, zero
places; the weak conjunction gives eight determinate cells (seven 0, one 1), and the twelve
extra undetermined cells are those containing 0 and also U.
The decidable rate: at q = u = 0.1 on three channels, Q(1 −q) = 0.729 and Q(1 −
q −u) = 0.512, so the four values 0.783, 0.217, 0.512, 0.271 sum to 1.000.
The agreement: 0.262144 + 0.073441 + 0.047089 = 0.382674; binarised, 0.262144 +
0.238144 = 0.500288; the difference 0.117614.
The effective sample: the four lines come from the closed form, and the line (100, 0.05)
with deff = 5.95 and neff = 16.81 serves as the low-end reading of the cap theorem.
The two-channel both-correct identity: the two parameter sets agree value by value
in both readings, 0.855 for the first and 0.816 for the second; ρ′ is 0.450 and 0.6788; the
version with coefficient 2 gives 0.900 for the first set, above the true value, and is judged
not a lower bound.
κ: q = v = 0.1 with ρ = 0.5 gives 0.5000; q = 0.1, v = 0.2 with ρ = 0.5 gives 0.4615;
with ρ = 1.0 it gives 0.9231.
Environment: Python 3.13, no third-party dependency; all readings are closed-form
evaluations or complete enumerations.
B.2 The machine-check protocol
The twenty-seven cells. Input domain: all twenty-seven inputs of {0, 1, U}3. Predi-
cate: the strong conjunction has twenty determinate cells and seven undetermined, and
agrees with min on the fully determinate cells; the weak conjunction has eight determinate
cells. Criterion: equality item by item. Cost: twenty-seven evaluations. Refusal one: a
table of the weak conjunction claiming twenty determinate cells, true value eight, refused.
Refusal two: a table of the strong conjunction giving U at (0, U, U), true value 0, refused.
The decidable rate. Input domain: qi, ui ∈[0, 1] with qi + ui ≤1, three channels.
Predicate: P(determinate) = 1 −
Q(1 −q) +
Q(1 −q −u). Criterion: agreement with
enumeration to 10−6. Cost: O(23). Refusal one: at q = u = 0.1 claiming a decidable
rate of 0.729, true value 0.783, refused, since 0.729 is the probability of at least one error.
Refusal two: at q = u = 0.1 claiming an undetermined rate of 0.271, true value 0.217,
refused, since 0.271 is the probability of 0.
The agreement. Input domain: as above, both sides. Predicate: the sum of the three
branches equals 0.382674 for symmetric parameters. Criterion: agreement item by item
with each branch non-negative and the sum one. Cost: O(1). Refusal one: symmetric
parameters claiming an agreement of 0.500, true value 0.3827, refused, since 0.500 is the
binarised value. Refusal two: symmetric parameters claiming the same-⊥branch is 0.217,
27


<!-- page 28 -->

true value 0.0471, refused, since 0.217 is the single-side undetermined rate and the branch
needs a square.
The effective sample and the cap. Input domain: (n, ρ) with n ≤106 and ρ ∈(0, 1].
Predicate: neff = n/(1 + (n −1)ρ) and neff ≤1/ρ. Criterion: equality item by item and
the inequality holding. Cost: O(1). Refusal one: (1000, 0.01) claiming 500, true value
90.99, refused. Refusal two: (100, 0.05) claiming 50.25, true value 16.81, refused.
The two-channel both-correct identity. Input domain: (q, v, ρ) with q, v ∈(0, 1) and
ρ ∈[−1, 1]. Predicate: the two readings agree and equal 1−q−v+qv+ρ
q
q(1 −q)v(1 −v);
for ρ ≥0 the value is at least (1 −q)(1 −v). Criterion: the identity agrees item by item
and the inequality holds. Cost: O(1). Refusal one: (0.1, 0.1, 0.5) with ρ′ = 0.72, true
value 0.450, refused. Refusal two: the version with coefficient 2 giving 0.900 and claimed
as a lower bound, above the true 0.855, refused.
κ and ρ. Input domain: (q, v, ρ). Predicate: κ = 2ρ
q
q(1 −q)v(1 −v)/(q + v −2qv);
κ = ρ when q = v; κ = 0 when ρ = 0. Criterion: the three formulas hold together. Cost:
O(1). Refusal one: q = v = 0.1 with ρ = 0.5 claiming κ = 0.9, true value 0.5, refused.
Refusal two: q = 0.1, v = 0.2 with ρ = 0 claiming κ = 0.2, true value 0, refused, since
independent adjudicators give κ identically zero.
28


<!-- page 29 -->

Appendix C. The List of Counterexamples
C1, against a coefficient 2. At q = v = 0.1 and ρ = 0.5 the true value is 0.855, while
the version with coefficient 2 gives 0.900. Since 0.900 > 0.855 it is not a lower bound but
a miscount.
C2, against mixing the two ρ. At q = v = 0.1 with ρ′ mis-taken as 0.72, the value
is 0.81 + 0.72 × 0.1 = 0.882, which contradicts the 0.855 of the first reading. Mixing the
two readings always produces inconsistent numbers.
C3, against treating the undetermined as linear. At one tenth undetermined per
channel, a linear estimate of 0.3 for three channels overshoots; the true value is 0.217,
because the undetermined requires no error and at least one undetermined, and when all
three err together the undetermined rate is zero.
C4, against a high κ meaning reliable. At q = v = 0.5 and ρ = 1 one has κ = 1,
while the two adjudicators are equivalent to coin tosses; reliability is decided by q and v,
not by κ.
C5, against binarisation raising the agreement meaning improvement. Under
symmetric parameters the agreement rises from 0.3827 to 0.5003, while the two have done
nothing more; the rise comes from pressing the seven undetermined cells into not passed.
C6, against the cap being broken by sample. At ρ = 0.05 the cap is 20, and
(1000, 0.05) gives only 19.63; a claim that ten thousand criteria would reach 100 is stopped
by 1/ρ.
C7, against the weak conjunction being safer. At q = u = 0.1 the weak conjunction
moves 27.1% of the items into the undetermined, and most of that part is one channel
clearly erring with two undetermined, which the strong conjunction has already closed
as not passed. The safety of the weak conjunction is bought with efficiency, not with
accuracy.
C8, against multiplying three channels as if independent. At qi = 0.1 a product
0.9 × 0.9 × 0.9 = 0.729 may be claimed as the necessary value, while the Fréchet interval
is 0.70 to 0.90 and 0.729 is only one point under independence. Any point value claimed
as necessary is refuted here.
C9, against a precise estimate of ρ. At n = 10 and true ρ = 0.05 the standard error
of ˆρ is about 0.1416 and the confidence interval crosses zero; reporting ρ = 0.05 then
takes an endpoint for a point. The correct form is to report the interval and compute
neff from its upper end.
C10, against binarisation raising both κ and the agreement. At q = 0.1, v = 0.2
and ρ = 0.5, binarisation raises q to 0.2, κ from 0.4615 to 0.5000, while po falls from 0.816
to 0.800. One rises and one falls, in opposite directions, so binarisation making every
reading better does not hold.
C11, against the undetermined rate being additive. At one tenth per channel
a linear estimate of 0.3 differs from the true 0.217 by 0.083; the undetermined requires
no error and at least one undetermined, and when all three err together it is zero, so it
cannot be added.
C12, against κ as a quality score. At q = v = 0.5 and ρ = 1 one has κ = 1 while the
29


<!-- page 30 -->

two are equivalent to coin tosses; quality is decided by q and v, not by κ.
The common form of the twelve is taking a conditional point value for an unconditional
conclusion. This is the same error as the three misuses of Section 8.6 in two presentations:
numerically it shows as readings that do not add up, semantically as a condition left out.
30


<!-- page 31 -->

Appendix D. The Table of Symbols
Symbol
Meaning
Where
V
verdict alphabet {0, 1, ⊥}
2.1
q, v
error rates of A
2.2
u, w
undetermined rates of A
2.2
ρ
Pearson correlation of the defect indicators
5.1, 6.1
ρ′
correlation parameter in the covariance reading
6.2
neff
effective sample n/(1 + (n −1)ρ)
5.1
po, pe
observed and expected agreement
7.1
κ
agreement coefficient (po −pe)/(1 −pe)
7.1
σ
ratio of same 0 to same ⊥
4.4
Table D.1: Symbols used in the paper and where they first appear
31


<!-- page 32 -->

Appendix E. The Criterion Cards, Chapter by
Chapter
Criterion E1, for Theorem 3.1. A report on the three-valued conjunction must give
both the number of determinate cells and the number of undetermined cells, and the two
must sum to twenty-seven. A report giving only the determinate count is an unfinished
report.
Criterion E2, for Theorem 4.1.
A report on the decidable rate must give the
undetermined rate at the same time; the two sum to one, and the undetermined rate
is not the sum of the per-channel undetermined rates.
Criterion E3, for Theorem 4.2. A report on the agreement must state its denomina-
tor, whether at least one side undetermined is included, and give the absolute value of
each of the three branches.
Criterion E4, for Theorem 4.3. Any report that has binarised must state which side
the undetermined was merged into, and give the un-binarised value for comparison.
Criterion E5, for Theorem 5.2. A report on the sample size must give ρ and neff
together, and declare that neff ≤1/ρ.
Criterion E6, for Theorem 6.1. A report on the two-channel both-correct rate must
declare its reading, Pearson or covariance, and must not write the identity as a lower
bound.
Criterion E7, for Theorem 7.1. A report on κ must give q, v and ρ together, so that
the reader can tell whether the κ is synchrony or reliability.
32


<!-- page 33 -->

Appendix F. The Complete Table of Readings and
the Script Rule
This appendix collects the readings scattered through the text into five tables and states
the script rule of each, so that a checker need not turn back to the chapters.
Item
Strong
Weak
cells giving 0
19
7
cells giving 1
1
1
cells giving U
7
19
determinate cells
20
8
total
27
27
Table F.1: Table F1. The count of the twenty-seven cells
Rule: enumerate all twenty-seven inputs of {0, 1, U}3, the strong conjunction as 0
absorbs and otherwise U absorbs, the weak as all determinate before the minimum.
Anchors: the strong conjunction gives 1 at (1, 1, 1) and 0 at (0, U, U); the weak gives U
at (0, U, U).
Item
Value
at least one error
0.271
all three correct
0.512
decidable rate
0.783
undetermined rate
0.217
same 1
0.2621
same 0
0.0734
same U
0.0471
agreement
0.3827
binarised agreement
0.5003
inflation
0.1176
Table F.2: Table F2. The decidable rate and the agreement at q = u = 0.1 on three channels
Rule: three channels independent, both sides independent given the row; binarisation
merges U into not passed. Anchors: 0.271 + 0.512 = 0.783; 0.7832 = 0.6131 and the
conditional agreement is 0.3356/0.6131 = 0.547.
n
ρ
deff
neff
Cap 1/ρ
100
0.01
1.99
50.25
100
1000
0.01
10.99
90.99
100
100
0.05
5.95
16.81
20
1000
0.05
50.95
19.63
20
100 (blocked, m = 10)
ρin 0.05,
ρout 0.01
2.35
42.55
—
Table F.3: Table F3. The effective sample
Rule: deff = 1 + (n −1)ρ; the blocked line is 1 + (m −1)ρin + (n −m)ρout. Anchors:
1000/10.99 = 90.99; 19.63 ≤20.
33


<!-- page 34 -->

q
v
ρ
R =
p
q(1 −q)v(1 −v)
P
ρ′
0.1
0.1
0.5
0.09
0.855
0.450
0.2
0.1
0.8
0.12
0.816
0.6788
Table F.4: Table F4. The two-channel both-correct identity
Rule: P = 1 −q −v + qv + ρR and ρ′ = ρ
q
(1 −q)(1 −v). Anchors: the two readings
agree value by value; the version with coefficient 2 gives 0.900, above the true value.
q
v
ρ
κ
Note
0.1
0.1
0.5
0.5000
equal to ρ
0.1
0.2
0.5
0.4615
below ρ
0.1
0.2
1.0
0.9231
below ρ
0.1
0.2
0, after binarisation
q′ = v′ = 0.2
0.5000
towards ρ
Table F.5: Table F5. κ and ρ
Rule: κ = 2ρ
q
q(1 −q)v(1 −v)/(q + v −2qv).
Anchors: 0.120/0.260 = 0.4615;
0.240/0.260 = 0.9231.
The script rule in sum: every reading is obtained by closed-form evaluation or complete
enumeration, with no random sampling and no numerical integration. Python 3.13, no
third-party dependency; the largest enumeration is 33 = 27 and the combinations of
C(2, 2) level, all finished in milliseconds. Any reading not listed in these tables, if it
appears in the text, should be treated as a defect to be entered rather than as evidence
that may be assumed.
The collection also serves as a self-check: if a reading in the text disagrees with a
table, the table governs and the formula at that place is to be re-examined.
Such a
disagreement occurred in Section 6.3, and the cause was not a wrong formula but a mis-
taken intermediate quantity; the use of the table is exactly to fix the intermediates so
that a checker can see at a glance which step has slipped.
34


<!-- page 35 -->

Appendix G. Terms and the Three-Valued Semantics
This appendix gives the definition and the place of each term, so that the wording of the
text does not drift between chapters.
Term
Definition
Where
strong conjunction
0 absorbs, otherwise U absorbs, 1 only when all are 1
2.1
weak conjunction
the minimum only when all three are determinate, otherwise U
2.1
undetermined
the independent third value saying the channel can give neither
0 nor 1
2.2
decidable rate
the probability that the strong conjunction gives 0 or 1
4.1
agreement
the probability that two adjudicators give the same value,
denominator including the undetermined
4.2
conditional agreement
the same-value proportion given that both are decidable
4.2
binarisation
the mapping that merges the undetermined into not passed
4.3
effective sample
n/(1 + (n −1)ρ), the equivalent number of independent criteria
5.1
cap
the upper bound neff ≤1/ρ
5.3
both-correct rate
the probability that two channels are correct together
6.1
synchrony
the simultaneity of errors, measured by ρ
7.2
reliability
the probability of not erring, measured by q and v
7.2
Table G.1: Terms, their definitions and where they are fixed
The three readings of the three-valued semantics were given in Section 2.5, and only
one sentence is added here: the three readings of the undetermined are identical on the
truth table, so the twenty-seven-cell count applies to all three; but their handling costs
fall on different accounts, so institutional advice must be listed by kind. That sentence
explains why this paper gives counts and not institutional advice, and it is also the line
of division between this paper and Verdict K: K keeps the account of justification, this
paper keeps the three-valued part of the account of certification.
35


<!-- page 36 -->

Appendix H. Three Self-Checks
The first: can the twenty-seven cells be recounted. Take any three cells, for instance
(0, U, 1), (U, U, 0) and (1, U, 1), which by definition should give 0, 0 and U; if the recount
differs, the definition has been misread. This check needs no script.
The second: do the four probabilities sum to one. The four components of the decid-
able rate, giving 1, giving 0, undetermined, and the at least one error, are easy to double-
count; the correct four are 0.512, 0.271, 0.217 and their sum 1.000. If 0.783+0.271 = 1.054
appears, the at least one error and the giving 0 have been added as two branches on top
of each other.
The third: does κ leave its range. The range of κ is [−1, 1]; a value of 1.2 almost
always means the denominator 1 −pe was mis-taken, either pe was used instead of 1 −pe,
or the numerator used po + pe. This check is one glance.
The three cover the three commonest miscounts of the paper: misreading the defini-
tion, double-adding a branch, mis-taking the denominator. None needs a script, only a
recount by definition; this is why the paper writes recomputable as hand-recomputable,
since a reading that can only be checked by a script is one grade less credible to the
reader.
36


<!-- page 37 -->

Appendix I. One Page
If only one page is read, read this one.
Three-valued conjunction: twenty-seven cells, twenty determinate and seven undeter-
mined; the undetermined cells are those with no false and at least one undetermined; the
weak conjunction has eight determinate cells, and the twelve it lacks are the value of a
single-channel veto.
The undetermined entering probability: the decidable rate is 1−Q(1−q)+Q(1−q−u),
which is 0.783 at q = u = 0.1, with 0.217 undetermined.
Agreement: three branches, 0.3827 under symmetric parameters; binarisation inflates
it to 0.5003, an inflation of 11.76 percentage points.
Effective sample: n/(1 + (n −1)ρ), capped at 1/ρ; at ρ = 0.05 one thousand criteria
are worth only 19.63.
Two-channel both-correct: 1 −q −v + qv + ρ
q
q(1 −q)v(1 −v), an identity and not
a lower bound.
κ: equal to ρ when q = v and zero under conditional independence, so κ measures
synchrony and not reliability.
In one sentence: taking the undetermined for a conclusion inflates the agreement by
one tenth out of nothing; taking correlation for independence uses one thousand items as
twenty.
37


<!-- page 38 -->

Appendix J. The Notation Map and the Substitution
Taboos
The notation of this paper is spread over Sections 2, 4, 5 and 7, with similar meanings
attached to different objects. This table aligns them and gives the pairs that must not
be substituted.
Symbol
Meaning
First
Must not be
substituted by
qi
probability that channel i gives a determinate
value
4
ρ, a correlation, different
dimension
ui
probability that channel i gives the
undetermined
4
qi, exclusive, sum not
above one
Q
(1 −qi)
joint probability that all channels are
non-determinate
4.1
Q
(1 −qi −ui), which
also excludes the
undetermined
ρ
correlation of the defects of two channels
5
qi, one a probability, one
a correlation
neff
effective sample size
5.2
n, the nominal sample
κ
agreement coefficient
7
ρ, which κ contains but
does not equal
po
observed agreement
4, 7
pe, expected agreement
Table J.1: The notation map and the pairs that must not be substituted
The common point of the seven rows: every must-not pair has occurred in the same
chapter and has been explicitly separated in the text. Mixing q and ρ in a report produces
a meaningless sentence such as correlation rising raises the determinate rate; the two have
different dimensions, one a probability, one a correlation.
Two disciplines.
First, the undetermined must be listed separately. q + u ≤1 is a hard constraint,
since the same channel cannot be determinate and undetermined at once, so any writing
that merges u into q makes the sum exceed one and distorts the readings.
Second, effective must carry its model. neff = n/(1 + (n −1)ρ) is the conversion
under the exchangeable model; under another model, for instance equal within strata
and independent between them, the conversion differs and must not be mixed.
Writing
Consequence
q + u merged as q′
the sum may exceed one and the readings distort
neff without its model
the conversion cannot be recomputed
κ used as reliability
κ = 0 under conditional independence while reliability is
not zero, a misjudgement
Table J.2: The three places most easily written wrong
These three lines are where the paper is most easily written wrong in passing. The
relation between κ and ρ in Section 7 exists precisely to prevent the third.
38

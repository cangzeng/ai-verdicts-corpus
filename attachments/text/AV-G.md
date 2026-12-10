

<!-- page 1 -->

AI Verdicts G; The Arms Race of Verification -
Coevolutionary Dynamics of Solvers and Checkers
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
9 December 2026
Abstract
A verdict ecology consists of two populations: solvers, who produce artefacts
awaiting judgment, and checkers, who produce verdicts. This paper writes the re-
lation between the two as a coevolutionary game and gives five quantitative results.
First, when the machine-decidable cover has a gap, the return on specialising in that
gap satisfies a conservation identity: the solver’s gross payment minus the price of
genuinely completed work equals the gap ratio multiplied by the settlement volume
and the unit price; the difference does not move with the quality distribution of
the artefacts, only with the gap ratio. Second, the lifetime of any fixed test set
and fixed hypothesis class is finite: in the realisable case the number of settlement
records required to make the opponent’s pass rate reach one minus epsilon is of
the order of one over epsilon times the sum of d log one over epsilon and log one
over delta, where d is the VC dimension of the hypothesis class; for a conjunctive
checker class we measure the VC dimension to equal the number of variables and
give five readings of the growth function at five capacities.
Third, the feasible
interval of rotation is the half-open interval from c over b to T, and it is non-empty
if and only if c is smaller than b times T; slow rotation is learnt through, fast
rotation lets the rotation cost swallow the return until the checker exits, and each
end has a constructive counterexample. Fourth, under a payoff matrix in which
rotation, two-path recomputation and staking are all in place, full honesty is the
unique survivable Nash equilibrium, and it is strictly stable against both single
mutations. Fifth, no static configuration is immune in the long run, so immunity
can only be a process; all readings are recomputed by local scripts, and order-of-
magnitude readings are never written as point predictions. The appendices give
the payoff matrix, the growth-function readings, the decision card and the list of
counterexamples.
Keywords: arms race; solvers and checkers; sample complexity; rotation window; Nash
equilibrium; sustainable immunity; settlement channel
1


<!-- page 2 -->

1
Introduction
1.1
Where the problem sits
The theory of collusion handles the interest structure among adjudicators; this paper
handles the structure of an honest opponent.
The solver optimises artefacts so that
they pass inspection; the checker optimises inspection so that speculation is caught; the
strategies of the two are each other’s environment. Treating this pair as a static offence-
defence configuration is a common blind spot of previous verdict design: once the line
of defence is fixed it becomes an object of study for the opponent, and once that study
happens the line quietly fails while its certificate still looks impressive.
Failure has a characteristic shape. It is not a single wrong verdict but a systematic
rise in the pass rate. Every settlement of the system discloses one labelled sample to
the opponent; once the samples accumulate past a point, the opponent can construct
artefacts that pass the check stably, and the genuine completion of those artefacts may
be zero. Every indicator of the system stays normal throughout: the recomputation pass
rate rises, the dispute rate falls, the cost falls. The better the indicators, the deeper the
failure.
An arms race names a pair of mutually environmental evolutionary processes: in each
round the solver adjusts artefacts to sit closer to the current acceptance region, and the
checker adjusts the acceptance region to exclude the speculative artefacts. The feasible
set of each side is changed by the other side’s choice in the previous round, so that no
static optimum of any round remains a static optimum in the next. The cycle differs
from a single engagement: a single engagement asks whether this one problem can be
answered, an arms race asks whether this line of defence can still stand in the next round.
That is why the latter is written here as a two-population game rather than as a one-off
design of rules.
Both directions of the cycle must be admitted.
Raising the inspection standard
compresses the gap and lowers the substitution return, but at the same time raises the
audit cost and the disclosure granularity; improving the artefact narrows the distance to
the completion region, but if the effort goes into sitting close to the acceptance region
rather than into the completed work, the pass rate can rise while the completion rate
does not. Costs and leakage on both directions must be booked; it will not do to book
only the return side. Every inequality in the chapters that follow puts quantities from
both sides into one constraint and checks them against each other.
2


<!-- page 3 -->

Solver population S
produces artefacts
x ∈X, priced at v
Checker population C
produces ver-
dicts in {0, 1, ∅}
artefact, settled
and priced at v
verdict: pass,
refuse, or suspended
Settlement channel
n records per window; every settled
artefact is one labelled sample
one labelled
sample per
record
reconstructs
the region A
The gap Gap = A \ G: artefacts that pass inspection while
nothing is genuinely completed. Its share of A is p, measured
by audit sampling (Section 3.4), and the substitution return
equals exactly p n v (Theorem 3.1). The same record that pays
also teaches.
Figure 1.1:
The arms race in one frame:
artefact and verdict form the visible cycle, the
settlement channel forms the invisible one. The channel is simultaneously the revenue channel
and the leakage channel, which is why a fixed line of defence cannot remain effective.
1.2
Method
The paper gives a minimal two-population game and proves five results: the conservation
identity of substitution, the finite lifetime of ageing, the feasible window of rotation, the
unique survivable honesty equilibrium, and the procedural character of immunity. All
five are stated with explicit quantities: the gap ratio, the sample complexity, the interval
endpoints, the payoff matrix, the complexity of the hypothesis class.
No point-estimated empirical parameter is used. Wherever a learning rate is involved,
the quantity enters as an inequality or an order of magnitude, and the status of the
constant is stated (fixed or undetermined). Wherever a payoff is involved, an explicit
matrix is given so that the conclusion can be checked cell by cell.
The scope of the model must also be stated. The paper does not design a concrete
test set, does not specify a rotation algorithm, does not estimate the adaptation time of
any real ecology, and does not treat collusion among adjudicators. Collusion belongs to
another ledger; here only solvers and checkers under an honest opponent structure are
treated. Claims beyond that scope are either entered as open problems or handled by
the adjacent ledgers.
3


<!-- page 4 -->

1.3
Discipline and boundaries
Every theorem in this paper carries a complete proof; every reading carries a recom-
putable number; wherever another author’s theorem is cited, the citation is given without
restatement and the part used here is named. The paper designs no concrete test set and
no rotation algorithm, estimates no adaptation time of any real ecology, and treats no
collusion: collusion among adjudicators belongs to another ledger.
The division of labour between proof and reading is the same throughout: the theorem
layer gives existence and inequalities and does not depend on the value of any reading;
the reading layer gives the lattice points and enumerations obtained after substituting
parameters, and can be recomputed by local scripts. Neither layer serves as evidence for
the other: no theorem is held to be true because some reading came out a certain way,
and no reading is held to prove a theorem. Hence even if the parameters of a reading are
replaced, the statement and the proof stand.
1.4
Position in the literature
The paper connects to three strands.
Learning theory gives the conclusion that the sample complexity of a finite hypothesis
class is governed by its VC dimension: in the realisable case the number of samples
required to reach error ϵ with confidence 1−δ is of the order of (1/ϵ)

d ln(1/ϵ)+ln(1/δ)

(Blumer et al. 1989 [1]; Vapnik 1998 [2]; Valiant 1984 [3]). Theorem 4.1 uses this order
directly but reads it as the lifetime of a line of defence: the samples are not consumed by
a learner, they are leaked by the settlement channel. The residual side of the reading is
given in Chapter 4 of A, the side of decidability in Chapter 3 of B, the side of temporal
leakage in Chapter 5 of B; no proposition of theirs is reproved here.
Online learning gives two optimal algorithms, weighted majority and the single-
inclusion graph: the former reaches a regret bound of order square root of T ln N, the
latter an optimal constant factor (Freund and Schapire 1997 [9]). The paper uses neither
algorithm, only their lower-bound meaning: any algorithm over a finite hypothesis class
has a sample requirement commensurate with its complexity, so the claim that a line of
defence can be maintained indefinitely conflicts with the lower bound.
Evolutionary game theory gives the two-condition criterion of an evolutionarily stable
strategy: against its own kind the payoff is no lower than any mutant, and against
a mutant the payoff is strictly higher than the mutant’s payoff against itself (Axelrod
1984 [6]; Maynard Smith 1982 [7]). Theorem 6.1 uses the two conditions to decide the
stability of full honesty, and adds a survival criterion (both payoffs non-negative), because
participants in a verdict ecology can exit and the classical criterion does not model exit.
The differences from existing models are three. First, existing evolutionary games
mostly assume that participants cannot exit, so a negative payoff merely lowers fitness;
here exit is booked separately, because a checker with a negative payoff stops operating
and the ecology changes shape. Second, existing models mostly treat the environment as
a fixed distribution; here the environment is the strategy set of the other population and
evolves together with the strategies. Third, existing conclusions are mostly existence or
asymptotic; here every conclusion is held to an inequality, a matrix cell or an enumerated
reading that the reader can redo cell by cell. These three differences run through the
paper: Chapter 4 gives the lifetime bound, Chapter 5 the window inequality, Chapter 6
the cell-by-cell matrix, Chapter 7 the sustainability condition.
4


<!-- page 5 -->

1.5
Four differences from the existing discourse of offence and
defence
The first: substitution is not deception. The existing discourse calls the substitution of
an indicator cheating; here it is called constructing artefacts inside the gap. The latter
needs no cheating: the artefact satisfies the checker in form, only its genuine completion
is zero. The distinction matters because deception can be prosecuted while construction
inside the gap cannot: no rule has been broken.
The second: ageing is not negligence. The existing discourse calls the failure of a line
of defence slackness; here it is called the necessary consequence of information leakage.
Each sample disclosed by the settlement channel shortens the remaining lifetime of the
line; this has nothing to do with slackness and everything to do with the existence of the
channel.
The third: rotation is not churn. The existing discourse calls rotation a cost increase;
here it is called the necessary expenditure of survival. The rotation window has an upper
and a lower end: too fast and the cost swallows the return, too slow and the line is learnt
through; whether the window exists is decided by one inequality.
The fourth: equilibrium is not optimality. The existing discourse calls an equilibrium
the best state; here it is called a state from which no unilateral deviation improves.
Full honesty is an equilibrium, but it is not optimal: its payoff is lower than some non-
equilibrium combinations, only those combinations are not survivable, because one side’s
payoff is negative and that side exits.
2
The Model
2.1
Two populations
The solver population S produces artefacts; the checker population C produces verdicts.
The artefact domain is X; the verdict domain has three values, zero, one and suspended,
where one means pass, zero means refuse, and suspended means accepted while the
criterion has not been given. The game is priced only on the cells that take one or zero.
The acceptance region A of the checker is the set of artefacts judged to pass. The
genuine completion region G is the set of artefacts that actually complete the task. The
difference of the two is called the gap: Gap = A \ G.
The gap ratio is written p and equals the size of the gap divided by the size of A (the
ratio on A); another convention is the size of the gap divided by the size of X (the ratio
on the whole domain). The former is used here, because settlement is priced by volume
passed.
2.2
Settlement and payoff
The settlement volume is written n and means the number of artefacts passed and priced
within one window. The unit price is v. The gross payoff of the solver is n v.
The genuine completion volume is the count, within the window, of the intersection
of A and G, written m. The price of genuinely completed work is m v.
The number of artefacts passed inside the gap is n −m; their genuine completion is
zero, yet they are priced. That part of the payoff is called the substitution return.
5


<!-- page 6 -->

2.3
Configuration
A configuration is the quadruple (H, T, τ, q), where H is the hypothesis class of the checker
(the candidate set of acceptance regions), T is the test set, τ is the rotation period, and
q is the capture probability (the probability that speculation is detected under two-path
recomputation).
The complexity of a configuration is given by two parts: the VC dimension d of H, and
the cardinality |T| of T. Both are finite, and finiteness is the premise of every conclusion
in this paper.
The premise of finiteness must be stated: Theorem 7.1 excludes static immunity and
depends on d being finite and on the settlement channel persisting. If the VC dimension
of the hypothesis class is infinite, or if the test set expands without bound with each
window, the lifetime bound no longer yields a finite n∗; if the settlement channel closes,
records no longer accumulate, disclosure no longer happens, and the question of lifetime
loses its object. These two premises are hard to break in practice, but they must be listed
when a theorem is stated, lest the conclusion be read as unconditional.
2.4
One object that must be kept apart
The pass rate and the completion rate must be kept apart. The pass rate is the share
of the observed sample that falls in A; the completion rate is the share that falls in G.
When the gap is empty the two coincide; when the gap is not empty the pass rate can
be arbitrarily high while the completion rate is zero.
This distinction is the watershed between this paper and the existing discourse of
indicators. The existing discourse assumes by default that the pass rate is a proxy for
the completion rate; the proxy is valid only while the gap is empty, and once the gap is
not empty the proxy fails, and it fails in a systematic direction: the higher the pass rate,
the more tightly the artefacts are concentrated inside A, and A may consist of the gap
alone.
2.5
Notation and conventions of reading
The notation follows Sections 2.1 to 2.3: the populations S and C, the acceptance region
A, the completion region G, the gap, the gap ratio p, the settlement volume n, the unit
price v, the genuine completion volume m, the hypothesis class H, the VC dimension d,
the test set T, the rotation period τ, the capture probability q, the stake s. A quantity
carrying a star, n∗, denotes the order of the lifetime, not a point prediction.
Conventions of reading: ratios are given to four decimals with the denominator named;
counts are given as integers; endpoints and critical values keep two decimals; exponents
are read in words rather than with superscript symbols in the running text.
Every
order-of-magnitude reading is marked with its order and the status of its constant; every
point-valued reading is marked with its parameter values. When one set of numbers
appears twice, the table it matches is named and no fresh set is produced.
6


<!-- page 7 -->

3
Substitution: A Conservation Identity
3.1
The theorem
Theorem 3.1 (Conservation identity). Let n be the number of artefacts passed and priced
within one window, v the unit price, and p the gap ratio on A. Then the difference between
the solver’s gross payoff and the price of genuinely completed work equals
n v −m v = p n v,
where m is the genuine completion volume.
Proof. By the definition of the gap ratio, a share p of the passed artefacts falls inside
the gap and has zero genuine completion; the remaining share 1 −p falls inside G and is
completed in full. Hence m = (1 −p)n. Substituting gives n v −(1 −p)n v = p n v.
Theorem 3.1 is an identity, not an estimate. It does not depend on the distribution of
the artefacts, does not depend on the implementation of the checker, and depends only
on the definition of the gap ratio. This is what allows it to be checked entry by entry:
given n, v and p, the difference is uniquely determined.
Its value lies in rewriting substitution from a moral judgement into an accounting
identity: the substitution return equals the gap ratio multiplied by the settlement volume
and the unit price. To make the substitution return fall there are only three roads: lower
n (shrink the volume), lower v (lower the price), lower p (shrink the gap). All three act
linearly; none has an exponential effect.
Written in accounting language the identity has two immediate consequences. First,
the substitution return is no longer a quantity that can be pressed down by attitude:
it is determined by three recordable quantities n, v and p, and any settlement can be
recomputed to see whether the difference agrees with p n v.
Second, responsibility is
divided cleanly: the priced amount inside the gap belongs to the solver’s choice of strategy,
the gap itself belongs to the checker’s covering capacity, and the two cannot be mixed
into one remark about bad practice. An accounting identity does not judge motive, it
registers the difference, and that is exactly why a third party can check it.
There is one more reading that is easily missed: the identity is insensitive to the quality
distribution of the artefacts. Whether the passed artefacts are carefully constructed or
roughly assembled, as long as the gap ratio is p the difference is p n v. Estimating the
scale of substitution from the average quality of artefacts therefore mistakes the effect
of a distribution for the effect of a ratio; the correct order is to measure p first, then
compute the difference from the identity, and let the quality distribution enter only when
m is sampled.
3.2
The tautological construction and its limiting form
Proposition 3.2. If the gap is non-empty and the solver can construct artefacts freely
inside the gap, then there exists a strategy that drives p towards one.
Proof. Take any artefact w inside the gap and construct a variant that remains inside A
and inside the gap (variants can be taken on the relative open set of the gap within A).
Iterating the construction yields a family of artefacts all lying inside the gap, so p tends
to one.
7


<!-- page 8 -->

The tautological construction of Proposition 3.2 names an extreme form: the artefact
always passes in form and its genuine completion is zero. It is the limit of the substitution
strategy, not its normal state. The normal state is p taking some intermediate value,
because the size of the gap is set by the covering capacity of the checker, and that
capacity is never empty.
The distinction matters: taking the limiting form for the normal state yields the too-
strong conclusion that the system must collapse; taking the normal state for the limit
yields the too-weak conclusion that the gap is harmless. Both are wrong. What is right
is that the substitution return grows linearly in p, that the size of p is set by the covering
gap, and that the covering gap can be measured.
The use of the limiting form is to check the boundary: if the solver really can construct
arbitrary variants inside the gap, p can be pushed to one; in reality the size of the
gap is constrained by covering capacity and p stops at an intermediate value. Reading
Proposition 3.2 as a prediction of collapse is a misuse; ignoring it is a misuse as well. The
readings of the identity hold only for a given p, and the value of p is supplied by audit
sampling, not by the limiting form.
3.3
Numerical readings
Table 3.1 gives four sets of readings. In the four sets the difference is strictly proportional
to p, with ratios 0.10, 0.36, 0.50 and 1.00, agreeing digit by digit with p. [Measured]
Set
n
v
p
Gross payment
Price of genuine
completion
Difference
one
1000
800
0.10
800,000
720,000
80,000
two
1000
800
0.36
800,000
512,000
288,000
three
1000
800
0.50
800,000
400,000
400,000
four
1000
800
1.00
800,000
0
800,000
Table 3.1: Four readings of the conservation identity
Table note. n is the number of artefacts passed and priced in the window, v the unit
price, p the gap ratio on A. The gross payment equals n v, the price of genuine completion
equals (1 −p)n v, the difference equals p n v. The four readings are substituted term by
term from the identity, in integer arithmetic, without floating point.
The four readings say that the scale of the substitution return is decided entirely by
the gap ratio, and that its relation to volume and to price is linear in both. Given volume
and price, therefore, the only effective way to control substitution is to shrink the gap; the
other ways (lowering volume, lowering price) reduce the absolute amount by shrinking
the denominator and do not change the ratio.
The ratio column of the four readings agrees digit by digit with the gap ratio; this
is an identity, not a fit. The ratio of the difference to the gross payment equals p and
does not move with n or v; changing volume or price stretches the gross payment and the
difference by the same factor, and the ratio stays put. When checking, verify first that
the ratio equals p and then that the absolute amount agrees with the product of n and
v; the order cannot be reversed.
8


<!-- page 9 -->

3.4
Measurability of the gap
Whether the gap ratio p is measurable is the key to whether Theorem 3.1 can be used.
If p is not measurable the theorem is only an identity and cannot be used for pricing.
The measurability of p depends on an independent matter: the genuine completion
volume m must be open to audit sampling. The way to sample is to draw items from the
passed artefacts and have a human or an independent checker judge whether the task is
genuinely completed. The sample size is set by the tolerated error, and its isomorphism
with residual risk is given in Chapter 4 of K; only the form of proportional sampling is
taken here, without restating its readings.
This dependence says that the measurability of the gap and the residual risk of
recognition are the same mathematical structure. Both are the problem of estimating a
proportion by sampling; the cost of both is logarithmic in confidence and linear in the
reciprocal of the proportion. This is not a coincidence but the same combinatorial fact
appearing twice.
The convention of the sample size must be stated: draw x items from the passed
artefacts and judge whether each is genuinely completed; the error of the proportion
estimate is of the order of one over the square root of x. Taking x equal to 1000 gives an
error of order 0.0316; taking x equal to 10000 gives 0.0100. A reading of p should therefore
carry its sample size, otherwise the recomputation of the difference cannot be judged to
lie inside the error band. Sampling settles only the measurability of the proportion, not
the source of the gap: covering deficiency and definition drift are handled differently, and
Appendix D gives the criterion that separates them.
If p stays unmeasurable for long, Theorem 3.1 degrades into an identity unusable for
pricing: the difference can be written as p n v but p has no reading. That boundary
must be stated: the paper does not claim that the gap ratio is measurable under every
institution, only that once it is measurable the scale of substitution is uniquely determined
by the identity.
Measurability itself depends on the cost and the authority of audit
sampling, which is an institutional arrangement and not a part that a theorem can
replace.
4
Ageing: The Finite Lifetime of a Line of Defence
4.1
The theorem
Theorem 4.1 (Finite lifetime). Let the acceptance region of the checker be drawn from
a hypothesis class H of VC dimension d, and let the opponent observe n labelled samples
through the settlement channel. Then in the realisable case there exists a strategy that
gives the opponent a pass rate of at least 1 −ϵ on unseen artefacts, provided
n ≥C 1
ϵ

d ln 1
ϵ + ln 1
δ

,
where C is a constant independent of H and δ is the failure probability.
Remark on the statement.
This is a direct citation of the sample-complexity bound
of Blumer et al. (1989) [1], also used by de Millo et al. (1979) [11]: in the realisable
case the number of samples needed for error ϵ and confidence 1 −δ is of the order of
(1/ϵ)(d ln(1/ϵ) + ln(1/δ)). The proof is not restated; only the part used here is named:
the bound gives the existence of a hypothesis consistent with the sample once the sample is
9


<!-- page 10 -->

large enough, and does not give an algorithm. The opponent needs no algorithm, because
the opponent needs only existence: as soon as there exists a hypothesis consistent with
the observed samples and with error at most ϵ on the true distribution, the opponent can
construct artefacts according to that hypothesis.
The reading of Theorem 4.1 is lifetime: n is the number of records accumulated by
the settlement window, so the line of defence fails after n records, with n of the order of
(1/ϵ)(d ln(1/ϵ) + ln(1/δ)). Lifetime is inverse in ϵ, proportional to d, and proportional to
ln(1/δ). Each of the three dependencies can be tested separately.
Writing the opponent as a learner observing samples through the settlement channel
is the watershed between this paper and fixed-distribution models. The samples are not
consumed by the defender on purpose; they are disclosed passively by every settlement.
This means the lifetime of the line is not decided unilaterally by the strength of the
design, but jointly by the disclosure rate and the complexity of the hypothesis class. A
class that is tighter by design, if its disclosure granularity is coarser, need not live longer;
Section 4.7 writes this crossing as an effective lifetime that takes the smaller of the two.
Theorem 4.1 gives existence only: there exists a hypothesis consistent on the sample
with error at most ϵ on the true distribution. It does not specify the algorithm by which
the opponent finds that hypothesis, nor does it guarantee that the opponent finishes
in finitely many steps. The existence is used because the failure of a line of defence
requires only that an artefact able to pass exists, not that the opponent exhibit an optimal
search. Misreading existence as the opponent’s concrete algorithm is an over-reading of
the bound.
4.2
A limit that must be stated
Theorem 4.1 gives an upper bound, not a lower bound. It says that n this large is enough,
not that n smaller than this is impossible. It therefore cannot be used to assert that the
line fails at some specific round; it can only be used to assert that the line will not be
effective indefinitely.
The reason for giving only an upper bound is that a lower bound requires an extra
distributional assumption (for instance uniform or isotropic), and such assumptions have
no basis in a verdict ecology.
Giving a lower bound that depends on an unfounded
assumption would turn a checkable upper bound into an uncheckable two-sided estimate,
which the paper refuses.
The upper bound already supports the conclusion, because the claim that immunity
is not a state needs only an upper bound. As long as there is a finite n at which the line
fails, the line is not a state.
The price of giving only the upper bound is that the paper cannot assert failure at
a particular round, nor compare the lifetimes of two hypothesis classes under the same
distribution. The latter requires a distributional assumption and a lower bound, and no
such distribution can be justified in a verdict ecology. The gap is kept rather than filled
with an unfounded assumption; Chapter 8 enters it in the boundaries of scope.
4.3
The growth function measured: definition, convention and
readings
To show that d is not an abstract parameter, the paper measures the VC dimension and
the growth function of a concrete checker class (Vapnik 1998 [2]; Kearns and Vazirani 1994
10


<!-- page 11 -->

[4]; Goodfellow et al. 2015 [10]). The class is the literal conjunctive class: the acceptance
region is defined by a conjunction of positive and negative literals, for instance x1 true
and x3 false. Each variable may take a positive literal, a negative literal, or be absent,
so the class has size three to the power d, where the all-absent case corresponds to the
tautological hypothesis.
The convention for the VC dimension: enumerate all labelling patterns and check.
Table 4.1 gives the measured VC dimension.
The three readings say that the VC
dimension of the class equals the number of variables and the size of the class equals
three to the power of that number. Both quantities are exact and can be checked item
by item by enumeration. [Measured]
Number of
variables d
Class size (3d)
VC dimension
2
9
2
3
27
3
4
81
4
Table 4.1: Measured VC dimension of the conjunctive checker class
Table note. The class size is the number of hypotheses obtained by letting each variable
take positive, negative or absent; the VC dimension is the size of the largest point set the
class can shatter. The three readings were obtained by enumerating the 3d hypotheses.
The convention of the growth function must be stated first, otherwise the readings
cannot be checked. The sample points number d + 1: d unit points (the i-th unit point
has only the i-th variable true) plus one all-zero point. The growth reading is defined as
the share of realisable labellings among all labellings: g(d) = NH(d)/2d+1, where NH(d)
is the number of label patterns realisable on those d + 1 points, obtained by enumerating
the 3d hypotheses and collecting their label vectors without repetition. The definition is
homologous with the textbook growth function but normalised differently: the textbook
uses a logarithm, this section uses a proportion, because a proportion can be read directly
as how many pass-or-refuse patterns this kind of checker can express.
Table 4.2 gives the measured growth function. The five readings fall monotonically:
0.8750, 0.7500, 0.6563, 0.5938, 0.5547.
The fall means that the more variables there
are, the smaller the share of all patterns the conjunctive class can express, because the
constraint at the all-zero point makes the pattern that must be true on every variable at
once harder and harder to express. This reading does not contradict the VC dimension
equalling the number of variables: the VC dimension measures how many points the class
can shatter, the proportion measures its relative coverage on a fixed number of points.
One rises while the other falls, which is precisely the quantitative shape of a capacity
that grows while its relative expressive power shrinks. [Measured]
11


<!-- page 12 -->

d
Realisable labels NH(d)
All labels 2d+1
Ratio g(d)
2
7
8
0.8750
3
12
16
0.7500
4
21
32
0.6563
5
38
64
0.5938
6
71
128
0.5547
Table 4.2: Growth function: share of realisable labellings (d + 1 points including the all-zero
point)
Table note.
Label vectors are evaluated on d + 1 points (d unit points plus one all-
zero point) and counted without repetition; ratios keep four decimals, rounded half up.
An earlier version mixed a unit-points-only convention; the present draft uses this table
throughout, and the mixed numbers of that version do not enter the text.
Together the two readings give a practical implication: d can be measured, so lifetime
can be estimated. The way to estimate is to enumerate the VC dimension of the checker
class and substitute it into the order of Theorem 4.1. The result is an order of magnitude,
not a point value; the use of an order is to decide whether the line can be effective for
long, not at which round it will fail.
The enumeration convention can be checked item by item:
each variable of the
conjunctive class takes positive, negative or absent, so d variables give 3d hypotheses;
evaluating on d unit points plus one all-zero point and collecting the label vectors with-
out repetition gives the number of realisable labellings. The readings of Table 4.1 and
Table 4.2 both come from this enumeration; the recomputer enumerates d from 2 to 6
one by one, and the size of the label set and the ratio agree with the text. If the all-zero
point were replaced by another point set the ratio would change, but the conclusion that
the VC dimension equals the number of variables would not; the convention is fixed with
the all-zero point here so that the readings are not drawn from different sources.
4.4
Corollary: the settlement channel is the leakage channel
Corollary 4.2. Each additional settlement record shortens the remaining lifetime of the
line of defence by the reciprocal of its sample complexity.
Proof. By Theorem 4.1 the lifetime n∗is a function of the sample size; the sample
size accumulates through the settlement channel, so each additional record reduces the
remaining lifetime by a share of 1/n∗.
Corollary 4.2 ties together two things that the books keep apart: settlement is revenue
and leakage is cost, and both are produced by the same record. The tie has an insti-
tutional meaning: the settlement channel cannot be treated as a purely revenue-bearing
instrument, it is at the same time an information outlet. To reduce leakage one can only
reduce the granularity of disclosure (for instance disclose pass or refuse only, not the full
features of the artefact), or increase the rotation frequency.
The reduction of granularity has a floor: settlement must disclose enough information
for the pricing to be checkable. The granularity therefore cannot fall to zero, and leakage
cannot be eliminated. This conclusion is isomorphic with residual risk on the side of
recognition: the residual of recognition is always positive, and the rate of leakage is
always positive.
12


<!-- page 13 -->

Leakage cannot be eliminated, only slowed, and this conclusion decides that the
lifetime of a line of defence cannot be infinite. Even if the hypothesis class is tightened
over and over, the settlement channel keeps disclosing samples; as long as disclosure is not
zero, learning accumulates. Section 7.7 lists disclosure granularity among the elements
of sustainability precisely because it sets the learning rate, and the learning rate sets the
upper end T.
4.5
The lifetime formula: three bounds and one direction
The order of lifetime given by Theorem 4.1 is not an estimate; it is composed of three
bounds, and the direction must be stated, otherwise it will be read as a guarantee that
the line will be broken.
The first bound is the uniform-convergence bound. Let H have VC dimension d and
let the number of samples (settlement records) be n. The classical result gives: with
probability at least 1 −δ, any hypothesis in H consistent with the sample has true error
at most ϵ(n), of the order of (d/n) ln(n/d) + (1/n) ln(1/δ). Solving for n gives the order
of Theorem 4.1. The direction is the key: the bound says that when n is large enough
the consistent hypothesis has small error, that is, the more records, the more reliable the
line is on the sample. It does not guarantee that the line is reliable when records are few,
nor that it becomes permanently reliable past some point, because the opponent is not a
fixed distribution but chooses inputs against the line.
The second bound is the growth-function bound. Replacing the capacity of H from
the class size by the growth function GH(2n) gives n ≥(2/ϵ)(ln GH(2n) + ln(2/δ)). This
is tighter than counting by class size, because GH counts only realisable labellings, not all
hypotheses. Its practical value is that when H is a conjunctive checker class, GH grows
far more slowly with the number of variables than the class size does, so the same ϵ needs
fewer records. Section 4.3 has the readings for this.
The third bound is a no-free-lunch style lower bound (for any fixed H and fixed
distribution): there is no distribution-free rate of convergence. Its role is negative: it
says that a checker that works for everything cannot be designed, so the effectiveness of
a line must be tied to a specific H and a specific input distribution. This bound also
explains why the paper says only that the line cannot be effective indefinitely, and never
that it must fail within n∗steps, since the latter would need an assumption about the
opponent’s strategy which the paper does not supply.
Together the three bounds give an upper-bound reading: given ϵ, δ and d, there is
an n∗such that for n ≥n∗the pass rate does not exceed 1 −ϵ; conversely, for n < n∗
the pass rate carries no guarantee. Ageing means that the opponent can choose artefacts
lying outside the cover of H so that the effective n stalls below n∗; it does not mean that
the line collapses automatically at the n∗-th record. The difference matters, because the
former is procedural (it needs continuing investment) and the latter is one-off (it could
be settled once and for all).
The three bounds divide the work differently. The uniform-convergence bound gives
the relation between sample size and error and is the direct source of the lifetime order;
the growth-function bound replaces capacity by realisable labellings and gives a tighter
record count; the no-free-lunch bound is negative and says that no all-purpose checker
exists, so a line must be tied to a specific class and input distribution. Together they do
not form a two-sided estimate but a single checkable upper bound; reading any one of
them alone as a prediction of inevitable failure is a misuse of direction.
13


<!-- page 14 -->

The three readings of the lifetime order take d = 4, δ = 0.05 and the constant C equal
to one. For ϵ = 0.10, n∗= 122.06; for ϵ = 0.05, n∗= 299.57; for ϵ = 0.01, n∗= 2141.64.
[Measured] The three readings are used only as orders: the constant C is independent
of the class and its value is undetermined, n∗is not written as a point prediction, and
when ϵ is halved n∗roughly doubles while the logarithmic term grows only slowly.
4.6
Two record counts from the growth-function bound
Substituting the growth readings of Section 4.3 into the second bound, with ϵ = 0.05, δ =
0.05, and GH replaced by NH (an equivalent substitution under the same normalisation):
for d = 3, NH = 12 and the required number of records is
40

ln 12 + ln 40

= 40 (2.4849 + 3.6889) = 246.95;
for d = 6, NH = 71 and the required number is
40

ln 71 + ln 40

= 40 (4.2627 + 3.6889) = 318.06.
[Measured]
The two readings say that going from three variables to six raises the required number
of records only from 246.95 to 318.06, an increase of 28.8 per cent (the ratio of the two
recomputed numbers). This contrasts with the class size going from 27 to 729 (twenty-
seven times), and the reason is precisely that the growth function counts only realisable
labellings. The contrast is the direct basis for the paper’s insistence on estimating lifetime
by the growth function rather than by class size.
4.7
The price of lifetime: audit budget and leakage
The previous two sections gave how many records are needed; this section gives how much
money is needed. Let the audit cost of one record be ca; then the budget required to
press the pass rate down to 1 −ϵ is
B(ϵ) = ca n∗(ϵ) = ca
1
ϵ

d ln 1
ϵ + ln 1
δ

.
The inverse structure of this expression deserves attention: halving ϵ roughly doubles
the budget, because the term in 1/ϵ doubles while the logarithmic term grows only slowly.
The marginal cost of pressing the pass rate down another half is therefore more than twice
the cost of the first half. This explains why the tolerance of real institutions tends to
stop at a level that is not very strict: it is not that they do not want to be stricter, it is
that the marginal cost rises.
The relation between budget and leakage was given in Chapter 3: the settlement
channel is the leakage channel. Here it is written in quantitative form: if each record
leaks an amount ι of information to the opponent, then after n records the opponent holds
n ι of information about H. Once n ι exceeds the capacity of H (measured by ln GH),
the opponent’s hold on H suffices to construct artefacts that pass the line. The effective
lifetime is therefore decided by the smaller of two quantities:
neff = min

n∗(ϵ), ln GH
ι

.
14


<!-- page 15 -->

This expression is the paper’s answer to the question why hardening a line can shorten
its life: hardening raises n∗(ϵ), but at the same time raises the information ι leaked per
record, because the hardening itself exposes more of the structure of H. If ι grows faster
with hardening than n∗(ϵ) does, neff falls. This is not a paradox, it is the crossing of two
curves. The practical response is to lower ι (reduce disclosure granularity) rather than
to keep hardening; Appendix D gives the three grades of granularity.
Taking the smaller of the two means that lifetime is not decided by the tightest
hypothesis class alone, but by whichever is tighter of the leakage rate and the capacity of
the class. A configuration with a very tight class but very coarse disclosure is still held
back by ι; conversely, a configuration with tight disclosure but a very wide class is held
back by d. In diagnosis, locate the smaller side first, then decide whether to tighten the
class or tighten the disclosure.
5
Rotation: The Feasible Window
5.1
The two endpoints
The necessity of rotation is given by Chapter 4: a fixed line of defence fails after n∗
records accumulated. The line must therefore be replaced before n∗records accumulate.
Let the verification rate of the settlement channel be ρ (artefacts verified and priced per
unit time); then the number of records accumulated in one period τ is ρτ. Rotation must
happen before ρτ reaches n∗, that is τ < n∗/ρ.
Write T = n∗/ρ and call it the lower bound of adaptation time. This is the upper end
of the window.
Rotation is not free. Let the cost of one rotation be c and the budget rate of the
checker be b (resources available per unit time to maintain the line). Then the cost rate
of rotation is c/τ. For rotation to be sustainable the cost rate must not exceed the budget
rate, c/τ ≤b, that is τ ≥c/b.
This is the lower end of the window. Write L = c/b and call it the cost floor.
The two endpoints have different natures. The upper end T is given by n∗, and n∗
is an upper bound, so T is an upper-bound reading; the lower end L is given by two
actual quantities c and b, so it is a point value. When comparing, the direction must
be stated: comparing an upper-bound T with a point-valued L makes the judgement of
non-emptiness conservative and the judgement of emptiness optimistic. Proposition D.1
of Appendix D separates the operating cost g and gives a true lower bound tighter than
L.
5.2
The theorem: a necessary and sufficient condition for a
non-empty window
Theorem 5.1 (Rotation window). The feasible window of rotation [c/b, n∗/ρ) is non-
empty if and only if c ρ < b n∗.
Proof. The interval [L, T) is non-empty exactly when L < T, that is c/b < n∗/ρ; cross-
multiplying (all quantities positive) gives c ρ < b n∗.
The value of Theorem 5.1 is that it reduces the question whether immunity can be
maintained to a single inequality. Each side of the inequality has a clear meaning: the
15


<!-- page 16 -->

left side c ρ is the rotation cost per unit time multiplied by the verification rate, the right
side b n∗is the budget rate multiplied by the lifetime of the line. Both are measurable
quantities, so whether immunity can be maintained is a measurable question, not a matter
of judgement.
The inequality also gives a counter-intuitive conclusion: raising the verification rate ρ
narrows the window. The reason is that the higher the verification rate, the more records
accumulate per unit time, the faster the line fails, and the more frequent the rotation must
be, the higher the cost. This runs against the intuition that more verification is safer:
more verification accelerates the leakage of information, unless the rotation frequency is
raised at the same time.
5.3
The two failure families at the ends
Failure family one (slow rotation). Let τ ≥T. Then before the first rotation arrives the
accumulated records have reached n∗, and by Theorem 4.1 the opponent already holds a
strategy that brings the pass rate to 1 −ϵ. Rotation after that is too late: rotation can
replace the line of defence, it cannot withdraw artefacts already passed. Slow rotation
fails.
Failure family two (fast rotation).
Let τ < c/b.
Then the cost rate c/τ exceeds
the budget rate b, the resources of the checker are exhausted by rotation, and it cannot
maintain the operation of inspection itself. Its payoff turns negative and, by the survival
criterion of Chapter 6, the checker exits. Fast rotation fails, and the manner of failure is
not being learnt through but exhausting itself.
Placing the two families side by side is a key point of the paper: slow rotation fails
from outside (the opponent), fast rotation fails from inside (the budget). The two failures
have different visibility: slow rotation shows up in the indicators as a rising pass rate, fast
rotation as a rising cost. The former is easily misread as a gain in efficiency, the latter as
insufficient investment. Both misreadings lead to the wrong response: the misreading of
slow rotation makes the system accelerate further, the misreading of fast rotation makes
the system add investment further.
The two ends are written as two families rather than two counterexamples because
each end contains a family of parameter values. The slow family covers every configuration
with τ ≥T, the fast family every configuration with τ < c/b; the interval between the two
families is the feasible region. This division turns the scheduling question from deciding
whether rotation is possible into checking which segment τ falls in. Proposition D.1 of
Appendix D separates the operating cost g from the budget rate b and gives a true lower
bound tighter than L.
The responses to the two failures point in opposite directions. The response to slow
rotation is to shorten the period, raise the rotation frequency, or lower the disclosure
granularity to slow the learning; the response to fast rotation is to lengthen the period,
lower the cost of a single rotation, or raise the budget rate. If the two ends are confused,
the responses cancel each other: pressing on with denser rotation against fast rotation
exhausts the budget further; lengthening the period against slow rotation lets the line be
learnt through.
16


<!-- page 17 -->

τ
L = c/b
the cost floor
T = n∗/ρ
the adaptation bound
the feasible
window
ρ doubled:
T halves
fast rotation: the
budget is eaten,
the checker exits
slow rotation: the
line is already
learnt through
0
The only sustainable choice is a period inside the shaded window. The
lower end is a point value, the upper end an order of magnitude, so the win-
dow reads: any τ from c/b up to the order of n∗/ρ. Theorem 5.1 says the
window is non-empty exactly when c ρ < b n∗; when it is empty, the correct
response is to change a parameter, not to rotate harder.
Figure 5.1: One axis, two failures: below the cost floor the checker exhausts itself, beyond the
adaptation bound the opponent has already reconstructed the acceptance region. The shaded
interval is the only region where both the budget and the secret survive.
5.4
Numerical readings
Table 5.1 gives the window under four parameter sets. The four readings say: sets two
and three differ only in the budget rate (10 and 20), and the judgement flips from empty
to non-empty; sets one and four differ only in the rotation cost (100 and 300), and both
judgements hold while the window moves from [10, 50) to [30, 50).
Each endpoint is
controlled by one parameter: the lower end by c/b, the upper end by n∗/ρ. Adjusting
any parameter moves one endpoint without moving the other. [Measured]
Set
c
b
n∗
ρ
L = c/b
T = n∗/ρ
c · ρ
b · n∗
Verdict
one
100
10
500
10
10.00
50.00
1000
5000
non-empty
two
100
10
500
60
10.00
8.33
6000
5000
empty
three
100
20
500
60
5.00
8.33
6000
10000
non-empty
four
300
10
500
10
30.00
50.00
3000
5000
non-empty
Table 5.1: The rotation window under four parameter sets
Table note. L is the cost floor, T the adaptation bound; the window is non-empty exactly
when c ρ < b n∗. Endpoints keep two decimals; T is given by the upper bound n∗, so T
is an upper-bound reading.
The reading has a practical implication: when the window is empty, the correct
response is not to rotate harder but to change a parameter. Lower c (cheaper rotation),
raise b (raise the budget), increase n∗(lengthen the lifetime, for instance by tightening the
estimate of d so that the lifetime is not underestimated), lower ρ (lower the verification
rate): any of the four roads can make the window non-empty again. Of the four, lowering
ρ is the most counter-intuitive, because it means verifying less, and its effect is to lengthen
the lifetime.
17


<!-- page 18 -->

The order of diagnosis when the window is empty: first check whether L and T were
computed with the correct n∗and b, then locate whether the lower end is too high or
the upper end too narrow. A high lower end corresponds to c too large or b too low; a
narrow upper end to n∗too short or ρ too high. Confusing the two ends as insufficient
investment misjudges a sufficient budget as a shortage of resources, or a tight budget as
insufficient rotation.
5.5
The joint constraint of window and lifetime
Substituting T = n∗/ρ back into Theorem 5.1 gives
c ρ < b n∗(ϵ, δ, d).
This inequality binds three quantities together: the rotation cost, the verification rate and
the lifetime of the line. Its meaning is that sustainable immunity requires the rotation
cost multiplied by the verification rate to fall below the budget rate multiplied by the
lifetime. The left side is expenditure, the right side is resource.
The inequality is the paper’s precisification of the intuition that immunity costs
money.
The intuition says immunity must be paid for; the inequality says the rate
of payment must fall below the budget rate multiplied by the lifetime. The former is a
qualitative judgement, the latter a checkable constraint. The difference is that the latter
can be violated, and the manner of violation can be pointed out: not that the money is
insufficient, but that the money is spent too fast relative to a lifetime too short.
Both sides of the inequality are recordable. The left side c ρ is the product of rotation
cost and verification rate, the right side b n∗the product of budget rate and lifetime. A
change in any parameter changes the judgement, and when adjusting one should locate
the affected endpoint first: raising ρ narrows the upper end, raising b lowers the lower
end, lengthening n∗widens the upper end, lowering c lowers the lower end. Section 5.6
lists the four monotone directions one by one, so that scheduling does not turn a direction
the wrong way.
5.6
Monotonicity of the window: four directions that must be
written out
The window [c/b, n∗/ρ) has two endpoints, each depending on two parameters, hence
four monotone directions. One direction written wrongly and the schedule falls outside
the window, and the consequence of falling outside is not low efficiency but a failed or
abandoned line of defence. This section lists the four directions one by one.
The lower bound L = c/b rises with the cost of one rotation c (if one rotation is dearer,
one must last longer for it to pay) and falls with the budget rate b (if each verification
earns more, one can rotate more often). Raising the verification frequency therefore has
two faces: it raises b, which lowers the lower bound and makes faster rotation feasible;
but it also raises the operating cost of the checker, and if c rises faster than b the lower
bound rises instead.
The upper bound T = n∗/ρ rises with the lifetime n∗and falls with the learning rate
ρ. A rising ρ means the opponent learns through the line faster, so the usable time is
shorter. The four directions are: the partial derivative of L with respect to c is positive,
with respect to b negative; the partial derivative of T with respect to n∗is positive, with
respect to ρ negative.
18


<!-- page 19 -->

The combination of the four directions gives two counter-intuitive conclusions. First:
doubling the verification rate b halves the lower bound and widens the window, but
if it also raises ρ (because more frequent verification gives the opponent more samples
and faster learning), the upper bound falls as well, and the net effect may be a narrower
window. Second: lengthening the lifetime n∗is the only means that widens the upper end
without touching the lower end, so it is a pure gain; every other means is two-sided. This
explains why hardening the line (raising n∗) is the most popular measure institutionally:
it is the only one without a side effect, at least at the level of the window.
5.7
The optimal rotation period under a budget constraint
The window gives a feasible interval but not which point inside it to take. The choice
can be written as an optimisation.
Let the rotation cost be c/τ per unit time (the longer the period, the lower the
amortisation) and the learning loss ρτ (the longer the period, the more thoroughly the
opponent learns, the loss accumulating linearly in ρ). The total cost is J(τ) = c/τ + ρτ.
Differentiating with respect to τ and setting it to zero gives
τ ∗=
q
c/ρ.
This is the standard square-root law: the optimal period is the square root of the ratio
of cost to rate. Substituting readings: with c = 100 and ρ = 10, τ ∗=
√
10 = 3.16; with
c = 1000 and ρ = 10, τ ∗= 10.00; with c = 1000 and ρ = 1, τ ∗= 31.62. [Measured]
Comparing the three values of τ ∗with the window gives three different conclusions.
First, τ ∗= 3.16 falls outside the window [10, 50) (below the lower bound), which says the
budget is too low: rotating at the optimal period means rotating so often that the rotation
cost swallows the whole return, and the checker will choose to exit. Second, τ ∗= 10.00
falls exactly on the lower bound, which says this is the critical configuration that is just
sustainable, and any perturbation pushes it out of the window. Third, τ ∗= 31.62 falls
inside the window, which says this is the only configuration that is both economical and
sustainable.
Three criteria can be written straight into the configuration sheet: if τ ∗< L, rotation
is too frequent, cost swallows return, the checker exits; if τ ∗falls in [L, T), this is the only
sustainable interval; if τ ∗≥T, rotation is too slow and the line has already been learnt
through. A configuration must report τ ∗, L and T together and declare which segment
τ ∗falls in. Reporting τ without its relation to τ ∗, L and T is reporting no criterion at
all.
One limit must be stated: J(τ) is a linearised cost function, assuming the learning
loss is proportional to τ. In reality the loss is convex (slow at first, fast later), so τ ∗
would shift towards a shorter period. The linear form is used because it gives a closed
solution and the three readings suffice to show the qualitative difference between inside
and outside the window; with a convex form the direction of the conclusion is unchanged,
only τ ∗moves left.
This is registered among the self-limitations of Appendix G and
repeated here, lest
q
c/ρ be taken as the exact optimum.
19


<!-- page 20 -->

6
Equilibrium: The Unique Survivor
6.1
The payoff matrix
Give each population two strategies. For the solver: honest H (produce artefacts that
are genuinely completed) and substitute E (construct artefacts inside the gap). For the
checker: honest H (inspect under the frozen configuration and rotate) and lax L (relax
inspection to lower the cost).
The payoff matrix is per window, in an arbitrary common unit. The solver’s payoffs
(rows H/E, columns H/L) are: H against H gets 30, H against L gets 10, E against H
gets −4, E against L gets 60. The checker’s payoffs (rows H/L, columns H/E) are: H
against H gets 40, H against E gets −5, L against H gets 20, L against E gets −20.
The four numbers need explaining. E against H gets −4: the substitution strategy
is caught under strict inspection, the stake is forfeited, and the net payoff is negative. H
against L gets 10: under lax inspection the pass rate of an honest solver falls slightly,
because the verdict quality of lax inspection is low and rework costs rise. E against L gets
60: under lax inspection substitution is almost never caught and the settlement volume
is large. L against E gets −20: lax inspection meeting substitution, the checker bears
the accident loss.
Payer
Opponent
plays H
Opponent
plays L
Remark
Solver H
30
10
row H, columns H/L
Solver E
−4
60
row E, columns H/L
Checker H
40
−5
row H, columns H/E
Checker L
20
−20
row L, columns H/E
Table 6.1: Payoff matrix of the two-by-two game
Table note. The solver’s rows are ordered by checker H then checker L; the checker’s
rows are ordered by solver H then solver E. The four payoffs are illustrative values whose
purpose is to locate the equilibrium, not empirical measurements.
Restricting the strategy space to two strategies is the choice of a minimal model.
Honest and substitute on the solver’s side, honest and lax on the checker’s side, cover the
two main behaviours of Chapter 3 (gap construction) and Chapter 5 (rotation cost). A
finer partition of strategies (for instance substitution in batches, or relaxation in grades)
does not change the method of checking the equilibrium: one still checks unilateral devia-
tions cell by cell and applies the survival condition, only the number of cells increases. No
extra strategy is introduced beyond the minimal model, lest the readings of an illustrative
matrix be misread as the payoffs of a real ecology.
6.2
The theorem: the unique Nash equilibrium
Theorem 6.1. Under the payoff matrix above, (H, H) is the unique Nash equilibrium.
Proof. Check the four combinations one by one. (H, H): the solver deviating to E gets
−4, below 30, so it does not deviate; the checker deviating to L gets 20, below 40, so it
does not deviate. Hence an equilibrium. (E, H): the solver deviating to H gets 30, above
−4, so it deviates; not an equilibrium. (H, L): the solver deviating to E gets 60, above
10, so it deviates; not an equilibrium. (E, L): the checker deviating to H gets −5, above
20


<!-- page 21 -->

−20, so it deviates; not an equilibrium. Among the four combinations only (H, H) has
no unilateral deviation, hence it is unique.
The proof of Theorem 6.1 is a cell-by-cell check and needs no general theory (Nash
1950 [8]). This is the method choice of the paper: in a two-by-two game the general theory
(for instance the Nash theorem) guarantees existence only and does not give uniqueness;
uniqueness can only come from the cell-by-cell check. The advantage of the check is that
the reader can redo it independently.
6.3
The survival criterion and the unique survivor
A Nash equilibrium does not model exit. Participants in a verdict ecology can exit: a
checker with a negative payoff stops operating. An extra criterion is therefore needed.
Definition 6.2 (Survival). A combination is survivable if and only if the payoffs of both
sides are non-negative.
Theorem 6.3. Among the four combinations, (H, H) and (H, L) are survivable; (E, H)
and (E, L) are not. Hence the unique survivable Nash equilibrium is (H, H).
Proof. The non-negativity of the four payoff pairs: (H, H) is (30, 40), both non-negative;
(H, L) is (10, 20), both non-negative; (E, H) is (−4, −5), both negative; (E, L) is
(60, −20), the checker negative. Hence the survivors are the first two. Of the first two
only (H, H) is an equilibrium (Theorem 6.1).
Theorem 6.3 is the precisification of the phrase “the unique surviving equilibrium”.
If survival in that phrase means a non-negative payoff, the conclusion holds; if it means
long-run persistence, a dynamic analysis is needed, which the paper does not develop.
The former is chosen because it can be checked statically.
The payoff pair of (E, L), (60, −20), deserves separate comment: it is the solver’s best
combination and the checker’s worst. The asymmetry is the essence of substitution: the
return of substitution goes to the solver, the loss to the checker. In an unconstrained
game, therefore, the solver pushes the ecology towards (E, L) while the checker resists.
The means of resistance are the rotation of Chapter 5 and the staking of this chapter.
Exit makes it impossible to replace the survival criterion by the Nash equilibrium.
The Nash equilibrium asks only whether a unilateral deviation exists, not whether the
participants can bear the current payoff; a checker with a negative payoff can stop
operating, and once operation stops the matrix no longer applies. Survival is booked
separately precisely in order to bring this consequence of exit into the check: two of the
four combinations survive and two do not, and the intersection of the survival cells with
the equilibrium cells gives the unique survivable equilibrium.
The non-equilibrium combinations are not therefore unworthy of registration. (H, L)
is non-negative on both sides but not an equilibrium; it is the temporary coexistence
of lax inspection and an honest solver. (E, L) is the solver’s best but the cell where
the checker exits. Registering the two shows that the equilibrium position depends on
the payoff values: change the stake, the capture probability or the budget rate and the
equilibrium cell may move.
The uniqueness of Theorem 6.1 holds only for the given
matrix, and Chapter 8 lists this boundary separately.
21


<!-- page 22 -->

6.4
Strict stability against single mutations
The two conditions of evolutionary stability (against its own kind the payoff is no lower
than any mutant; against a mutant the payoff is strictly higher than the mutant’s against
itself) can be checked one by one on the matrix.
Condition one for solver H: H against H gets 30, E against H gets −4, and 30 is
greater than or equal to −4, strictly. Condition two for solver H: H against E gets 10,
E against E gets 60, and 10 is less than 60, so condition two does not hold.
The failure of condition two is a fact that must be admitted: when the honest strategy
meets the substitute strategy its payoff is below that of substitute against itself. This
means that once the substitute strategy holds the majority, the honest strategy cannot
invade. The two conditions of evolutionary stability are therefore valid only while the
mutant is a minority: a minority mutant meets a majority of honest players, the mutant
gets −4 and honesty gets 30, and the mutant is eliminated.
Proposition 6.4. Full honesty is strictly stable against both single mutations, the mi-
nority substitute and the minority lax.
Proof. Minority substitute: the mutant meeting a majority of honest players gets −4,
honesty against honesty gets 30, the mutant is eliminated. Minority lax (on the checker’s
side): the mutant meeting a majority of honest players gets 20, honesty against honesty
gets 40, the mutant is eliminated. Both single mutations are eliminated, hence strict
stability.
Proposition 6.4 does not contradict the failure of condition two: the former is stability
against a minority mutation, the latter the invasion capacity of a majority mutation.
The difference is exactly the minority invader the paper stresses: full honesty can resist
a minority invasion but not a majority one. The form of a majority invasion is (E, L);
there the checker’s payoff is negative and it exits, and the ecology collapses, not because
the invasion succeeded but because the payoff structure of the invaded drags it down.
The boundary between minority and majority is not an exact share of mutants but
the type of opponent a mutant meets. A minority substitute meets a majority of honest
players and gets −4; a majority substitute meets opponents that are already substitutes,
and honesty cannot invade. The strict stability of Proposition 6.4 covers only the for-
mer; the collapse threshold of the majority case is registered as open problem G.1 of
Appendix G, and the paper gives no unrun threshold reading.
6.5
Stake and capture probability
The number −4 for E against H is not arbitrary; it is decided by the stake and the capture
probability (Kearns and Valiant 1994 [12]). Let the stake be s, the capture probability
q, and the gross return of substitution ve; then the payoff of E against H is
(1 −q) ve −q s.
For this payoff to be negative one needs q s > (1 −q)ve, that is
s > ve
1 −q
q
.
With ve = 60 and q = 0.9 one needs s > 60 × 0.1111 = 6.67. With s = 10 the payoff is
0.1 × 60 −0.9 × 10 = 6 −9 = −3, of the same order as the −4 in the matrix (the matrix
takes s = 11 and gets −3.9, rounded to −4).
22


<!-- page 23 -->

The relation says that the size of the stake adjusts the payoff of E against H, while
the capture probability is supplied by two-path recomputation. Together they decide
whether substitution loses money under strict inspection. If the stake is insufficient, E
against H turns positive and (H, H) is no longer an equilibrium, so Theorem 6.1 fails.
The condition of Theorem 6.1 should therefore be stated: the stake and the capture
probability satisfy s > ve(1 −q)/q.
Four stake readings under the independence assumption: with ve = 60 and q = 0.9,
the critical value is s∗= 6.67. For s = 5 the payoff is 1.50; for s = 7 it is −0.30; for
s = 10 it is −3.00; for s = 11 it is −3.90. [Measured] The payoffs are computed directly
from (1 −q)ve −q s in integer and two-decimal arithmetic; one reading is taken on each
side of the threshold, and the payoff turns from positive to negative once the threshold
is crossed.
The condition is checkable: ve, q and s are all recordable. Writing it into an institu-
tional clause is more useful than writing that the stake should be sufficient, because the
former can be violated and the manner of violation pointed out, while the latter cannot
be checked.
The stake threshold moves with q, and q moves with the correlation κ, so the threshold
cannot be set from the q of a single record. Section 6.6 writes κ into the formula and
requires pricing at a credible upper bound of κ; this turns an imprecisely measurable
κ into a declarable field, with the responsibility for a false declaration falling on the
declarer. When the stake falls short, E against H turns from negative to positive, (H, H)
is no longer an equilibrium, and the uniqueness of Theorem 6.1 fails with it.
6.6
After the correlation correction: the condition becomes an
interval condition
The condition s > ve(1 −q)/q of Section 6.5 holds when q is taken as its value under the
independence assumption; once a correlation κ between the two recomputation paths is
admitted, the condition is no longer a point but an interval (Knight and Leveson 1986
[5]). This section states the matter because it is the paper’s direct answer to the criticism
that Theorem 6.1 holds only on an illustrative matrix.
Let the probability that a single path detects a substitute artefact be q1, and let the
correlation κ lie between zero and one, where zero means fully independent and one fully
correlated. The probability that both paths fail is (1 −q1)2 + κ q1(1 −q1), so the capture
probability is
q(κ) = 1 −(1 −q1)
h
(1 −q1) + κ q1
i
.
Substituting into the condition gives s > ve

1 −q(κ)

/q(κ).
With ve = 60 and q1 = 0.7, the capture probability and the stake threshold read as
follows as the correlation runs from zero to one. For κ = 0, q = 0.910 and the threshold
is 5.93; for κ = 0.2, q = 0.868 and the threshold 9.12; for κ = 0.3, q = 0.847 and the
threshold 10.84, a multiple of 1.83; for κ = 0.5, q = 0.805 and the threshold 14.53; for
κ = 0.7, q = 0.763 and the threshold 18.64; for κ = 1, q = 0.700 and the threshold 25.71.
[Measured]
The answer to the question whether a stake of 6 is enough therefore depends entirely
on κ. If the two paths are truly independent (κ = 0), 6 is enough; if they share a tool
chain (κ = 0.5), 6 falls short by 8.53, and (H, H) is no longer an equilibrium, because
deviating to substitution still pays.
23


<!-- page 24 -->

This conclusion changes the reading of Theorem 6.1. Previously it said that with the
three elements in place full honesty is the unique survivable equilibrium, which sounded
unconditional; now it says that with the three elements in place and the stake covering
the upper bound of correlation, full honesty is the unique survivable equilibrium. The
latter is checkable: κ can be estimated (common tool chain, common source of demand,
common checker) and the stake can be audited (whether it exceeds 14.53); comparing
the two numbers decides whether the equilibrium holds.
More generally, survival can be written as a robustness condition in κ: s exceeds the
maximum over κ in [0, κmax] of ve(1 −q(κ))/q(κ). Since the right side is increasing in κ,
the maximum is attained at κ = κmax, so the condition simplifies to
s > ve
1 −q(κmax)
q(κmax)
.
The simplification matters: it turns pricing at the worst case into pricing at a credible
upper bound, without needing to know κ exactly. The institutionally executable form is:
declare κmax, compute the stake from κmax, and if the realised κ is later found to exceed
the declared value, treat it as a false declaration with the responsibility on the declarer.
This also gives a reason against the belief that more recomputation paths are always
better. If a third path shares the tool chain of the first, its marginal capture gain is near
zero while its cost is real; if its source of demand and its tool chain are both independent, it
lowers the effective κ and the stake can fall accordingly. Adding paths and lowering stakes
are therefore not independent matters; they are coupled through κ in one inequality.
The bookkeeping requirement becomes concrete with it. Every two-path recompu-
tation record must carry three items: the single-path capture rate q1, the estimated
correlation κ, and the basis for κ (common tool chain or not, common source of demand
or not, common checker or not). Recording q without κ amounts to taking the right end
of the interval as the value, a systematic optimism. The condition of Theorem 6.1 should
be written s > ve(1 −q(κ))/q(κ), that is the stake is set at the worst case (κ at its upper
estimate) rather than under independence. A stake set this way is too large, but too
large is safe; too small makes the equilibrium fail, because substitution still profits under
strict inspection.
The complementary relation has a further difference of cost structure. The cost of
recomputation is a fixed outlay per verdict, growing linearly with volume; the cost of
the stake is capital occupation, invariant with volume. At large volume recomputation is
therefore cheaper, at small volume the stake is cheaper. The two should be proportioned
to volume rather than one being treated as a substitute for the other. The marginal order
of Section 7.6 follows this cost structure: when feasible, improve continuously first; when
infeasible, jump to feasibility first.
6.7
A concrete case of rupture
Let ve = 60, q1 = 0.7, κ = 0.5 and s = 6. By the previous section the threshold is
14.53 > 6, so the condition fails. A cell-by-cell check confirms it.
The substitution return is ve(1 −q) = 60 × 0.195 = 11.7. Each time substitution
is caught the stake s = 6 is lost, with probability q = 0.805. The expected payoff of
substitution is therefore 11.7−0.805×6−0.195×0 = 11.7−4.83 = 6.870. The expected
payoff is positive, so substitution profits over repeated play, E chooses substitution,
and (H, H) is not an equilibrium. Raising the stake to 15 gives 11.7 −0.805 × 15 =
24


<!-- page 25 -->

11.7 −12.075 = −0.375, a negative expected payoff, substitution no longer pays, and
(H, H) is restored. [Measured]
The readings of this case are small, but they show exactly the mechanism by which a
stake short by nine units flips the equilibrium. They also show the hidden risk of writing
the stake threshold as 6.67 earlier (corresponding to q = 0.9): that number holds under
independence and fails at κ = 0.5. The remedy is not to change the number but to write
κ into the formula, so that every number appears together with its assumption.
7
Immunity Is a Process
7.1
The theorem: no static immunity
Theorem 7.1. Let the configuration be static, that is the hypothesis class H and the test
set T do not change after one window, and d and |T| are finite. Then for any ϵ > 0 there
is a finite number of records n∗after which the opponent reaches a pass rate of at least
1 −ϵ. Hence a static configuration does not constitute long-run immunity.
Proof. By Theorem 4.1, as soon as the number of records reaches C(1/ϵ)(d ln(1/ϵ) +
ln(1/δ)) the opponent holds a strategy that brings the pass rate to at least 1 −ϵ. Under
a static configuration d and |T| do not change, so that record count does not change and
is finite. Records accumulate with settlement, so there is a finite moment after which the
pass rate fails.
The proof of Theorem 7.1 is three lines, yet it excludes an idea that recurs in practice:
that a line of defence can be designed well enough to last forever.
The idea fails in
two places: d is finite (any concrete hypothesis class has a finite VC dimension), and the
settlement channel persists (records necessarily accumulate). If either condition is broken
the theorem does not hold, but both are hard to break: an infinite-dimensional class is
unrealisable, and closing the settlement channel leaves the institution without revenue.
7.2
The theorem: a necessary and sufficient condition for
sustainable immunity
Theorem 7.2. Immunity is sustainable if and only if there exists τ such that c/τ ≤b
and ρτ < n∗(ϵ, δ, d), that is c ρ < b n∗.
Proof. The first inequality gives τ ≥c/b, the second τ < n∗/ρ; both hold together
exactly when the interval [c/b, n∗/ρ) is non-empty, that is c/b < n∗/ρ, equivalent to
c ρ < b n∗.
Theorem 7.2 is the merge of Theorem 5.1 and Theorem 4.1. It replaces the vague
word sustainable by an inequality, and every term of the inequality can be measured: c
is the rotation cost, ρ the verification rate, b the budget rate, and n∗is given by d, ϵ and
δ.
One property of the inequality deserves attention: it does not depend on the gap ratio
p. The reason is that the gap affects the return of substitution, not the lifetime of the
line. This independence says that shrinking the gap and lengthening the lifetime are two
different things and cannot substitute for each other. Shrinking the gap lowers the return
25


<!-- page 26 -->

of substitution but does not lengthen the line; lengthening the line lowers the success rate
of substitution but does not shrink the gap. Both are needed, and in different ways.
The independence also limits the reading of Theorem 7.2. The sustainability condition
c ρ < b n∗holding does not mean the gap has been shrunk; the size of the gap is decided
by the covering capacity of the hypothesis class. Institutionally, lengthening the lifetime
cannot replace improving the cover, nor can shrinking the gap replace rotation and
recomputation. The two kinds of work correspond to two sets of parameters, registered
separately in the ledger and never merged into one line of immunity achieved.
7.3
The corollary: the three elements of immunity
Corollary 7.3. Sustainable immunity requires three elements at once: rotation (so that
τ falls inside the window), two-path recomputation (so that q is high enough), and staking
(so that s is large enough).
Proof. Rotation is necessary by Theorem 7.2: without rotation the line necessarily fails.
Two-path recomputation and staking are necessary by the condition of Theorem 6.1: if
q and s do not satisfy s > ve(1 −q)/q then the payoff of E against H is positive and
(H, H) is not an equilibrium. Hence with any one of the three missing, immunity either
fails or is not chosen.
The division of labour among the three can be put in one sentence: rotation keeps the
line from being learnt through, two-path recomputation keeps speculation detected, stak-
ing keeps speculation unprofitable. They correspond to three different mechanisms and
cannot replace one another. The structure is the same as the authorisation condition of
Chapter 3 of J and the three readings of recognition in Chapter 2 of K: three mechanisms
each necessary, and their necessity provable by three independent failure constructions;
their readings are not restated here.
The non-substitutability of the three can be checked item by item. Without rotation
the class and the test set are fixed, and by Theorem 7.1 the opponent reaches a pass
rate of 1 −ϵ after collecting samples through the settlement channel, and the line fails.
Without recomputation the capture probability q is insufficient, substitution still has a
positive expectation under strict inspection, and the equilibrium breaks. Without staking,
a missed capture costs substitution nothing, the payoff of E against H is positive, and
(H, H) is no longer an equilibrium. The three failure constructions are independent, and
removing any one leaves the immunity condition unsatisfied.
The three elements are a conjunction of necessary conditions, not a sufficient condi-
tion. With all three in place one has only that (H, H) is an equilibrium and the window
non-empty, not that the gap stops growing, not that the substitution return is zero. The
gap is decided by the expressive power of the hypothesis class, which the three elements
do not change; to shrink the gap one needs a separate improvement of covering capacity.
Reading the three as sufficient makes one believe immunity is solid while the gap is still
large, a limit already stated in Chapter 8.
7.4
Numerical readings
Table 7.1 gives four sustainability judgements. In the four readings set two is unsustain-
able and the other three sustainable. Sets two and three differ in the budget rate, sets
two and four in the lifetime of the line. Each difference flips the judgement, which says
26


<!-- page 27 -->

both sides of the inequality are effective: raising the budget and lengthening the lifetime
are two independent roads. [Measured]
Set
c
ρ
b
n∗
c · ρ
b · n∗
Verdict
one
100
10
10
500
1000
5000
sustainable
two
100
60
10
500
6000
5000
not
sustainable
three
100
60
20
500
6000
10000
sustainable
four
100
60
10
900
6000
9000
sustainable
Table 7.1: Four sustainability judgements
Table note. The judgement is c ρ < b n∗; in set four n∗rises from 500 to 900, by way of
a lower d, a looser ϵ or a looser δ, three routes of different cost.
The n∗of set four equals 900, 1.8 times the 500 of set two; its source may be a lower
d (a more concise hypothesis class), a looser ϵ (a lower pass-rate requirement) or a looser
δ (a lower confidence requirement). All three are adjustable parameters, but their costs
differ: lowering d requires designing a more concise checker, loosening ϵ means tolerating
a higher substitution rate, loosening δ means tolerating a higher failure probability. The
costs of the three routes should be compared rather than one being chosen by default.
The four readings cover two directions of adjustment, the budget rate and the life-
time. Raising the budget and lengthening the lifetime can both turn unsustainable into
sustainable, but they act on different sides of the inequality: the budget rate b on the
right, the lifetime n∗on the right; the rotation cost c and the verification rate ρ on the
left. When adjusting, locate the affected side first, then check the size relation between
c ρ and b n∗, so that the two kinds of adjustment are not merged into one expenditure.
7.5
Joint readings of the three elements: one complete
substitution
The previous three sections gave the conditions of rotation, two-path recomputation
and staking separately; this section substitutes them into one set of parameters to see
whether the three hold together. The parameters are: gap ratio p = 0.36, settlement
volume n = 1000, unit price v = 800, lifetime n∗= 500, learning rate ρ = 10, cost of
one rotation c = 100, single verification return b = 10, single-path capture rate q1 = 0.7,
correlation κ = 0.5, substitution value ve = 60.
The gap difference first: p n v = 0.36×1000×800 = 288000. This is the upper bound
of the annual return of the substitution strategy, and the reading of how much leaks in a
year if nothing is guarded.
The rotation window: the lower bound L = c/b = 100/10 = 10, the upper bound
T = n∗/ρ = 500/10 = 50. The window [10, 50) is non-empty, and the necessary and
sufficient condition c ρ < b n∗, that is 1000 < 5000, holds. The optimal period τ ∗=
q
c/ρ =
√
10 = 3.16 falls outside the window (below the lower bound), which says that
rotating at the purely economic optimum is too frequent and cost swallows return. A
feasible choice is a τ between 10 and 50, for instance τ = 20: the rotation cost per unit
time is 5, the learning loss is counted as ρτ = 200, and the sum 205 is far below the gap
difference of 288000, so the configuration is sustainable.
The capture probability: with κ = 0.5 and q1 = 0.7, q = 1−0.3(0.3+0.5×0.7) = 1−
27


<!-- page 28 -->

0.3×0.65 = 1−0.195 = 0.805. The stake threshold: s > ve(1−q)/q = 60×0.195/0.805 =
14.53.
The three conditions together: the window is non-empty (holds), q = 0.805 (not below
the common threshold of 0.8), the stake s > 14.53 (holds if the nominal stake is 20). All
three hold, so full honesty is the unique survivable equilibrium of this configuration.
[Measured]
If κ is raised from 0.5 to 1 (the two paths share the whole tool chain), q falls to 0.70
and the stake threshold rises to 25.71. With a nominal stake of 20 the condition then fails
and the equilibrium breaks. One and the same configuration flips its conclusion because
a single parameter, the correlation, changes. This is why κ is written into the formula
rather than into a footnote.
7.6
Marginal readings: which item to fill first
The three elements holding together is only feasibility; there remains the question of which
item to fill first. Let the marginal costs of the three be: raising b (denser verification)
costs cb, lowering κ (an independent tool chain) costs cκ, raising s (more stake) costs cs
(counted as capital occupation). The marginal returns are: raising b lowers the lower
bound c/b and widens the window; lowering κ raises q and lowers the stake threshold;
raising s satisfies the threshold directly.
Of the three, the first two are continuous marginal returns, the third a discrete jump
in feasibility. This means: when the configuration is already feasible, fill the first two first
(cheap and continuously improving); when it is infeasible, fill the third first (satisfying
the condition in one step). Reversing the order wastes capital when feasible and does
useless work when infeasible.
A concrete comparison: in the configuration of this section, lowering κ from 0.5 to
0.3 raises q from 0.805 to 0.847 and lowers the stake threshold from 14.53 to 10.84,
saving 3.70 of stake (rounded half up). If an independent tool chain costs 3, it pays;
if it costs 5, it does not. Lowering the stake from 20 to 14.53 saves 5.47 at zero cost
(just changing a number), so while feasible one should change this number first and only
then consider a new tool chain. The reading is plain, but it corrects a common practice:
buying three-path recomputation first while never getting the stake right. [Measured]
7.7
The fourth item beyond the three: disclosure granularity
With all three elements in place failure is still possible, because a variable outside the
three remains: disclosure granularity. How much information the checker discloses to
the opponent at settlement decides how fast the opponent learns, and hence decides ρ.
If disclosure is only pass or refuse, the opponent learns one bit; if disclosure is the full
verdict and its evidence chain, the opponent learns the entire chain of reasoning.
Three grades of granularity leak in the same direction: full-feature disclosure gives
one complete labelled sample per record, half-feature disclosure an incomplete sample,
result-only disclosure only the label without the features. In terms of feature dimensions
the effective sample counts of the three are roughly k to k/2 to 0 (k being the number
of features needed to construct an artefact), with the pass-rate information counted
separately.
ρ and ι are roughly proportional (more information, faster learning), so disclosure
granularity decides the upper bound T = n∗/ρ directly. This explains why hardening
28


<!-- page 29 -->

a line sometimes shortens its life: hardening is often accompanied by more detailed
disclosure (to convince reviewers that the hardening works), and detailed disclosure raises
ρ, lowering T. The response is not to stop hardening but to tighten disclosure at the same
time, so that ρ does not rise with the hardening.
The item should be written into the institution as a fourth element rather than ignored
as a technical detail. Its relation to the first three is: the first three decide whether the
line can hold, the fourth decides how long it can hold. The former is feasibility, the latter
persistence. Both are necessary and neither replaces the other. The comparative readings
of two grades of disclosure have not been obtained and are registered as open problem G.2
of Appendix G; until those readings exist the paper admits only the qualitative direction
that granularity affects ρ and T, and gives no quantitative conclusion by grade.
The distinction between feasibility and persistence corresponds to the two ends of
Chapter 5. Feasibility is given by a non-empty window and a holding equilibrium, and
answers whether a configuration can stand; persistence is given by the learning rate
set by disclosure granularity, and answers how long it can stand once it stands.
A
configuration can be feasible with a short persistence, or have a long persistence while
currently infeasible; the two kinds of problem are diagnosed in different places and cannot
be solved by one expenditure.
The floor of disclosure granularity comes from pricing checks. Settlement must dis-
close enough information for a third party to check that the price corresponds to the
artefact; if granularity falls to zero the price loses its basis. Leakage therefore cannot be
eliminated, only slowed. Section 4.7 writes this floor into the relation between neff and ι:
the coarser the granularity, the smaller ι; conversely, tightening disclosure while keeping
the information needed for pricing checks is the direct means of lengthening the lifetime.
8
Boundaries and Scope
Theorem 3.1 is an identity and depends on no assumption, but it depends on the con-
vention by which the gap ratio p is defined. The ratio is taken on A here; taken on X
instead, the identity becomes n v −m v = p |A| v/|X|, with an extra factor |A|/|X|. Both
are correct and the two cannot be mixed. Mixing them makes the difference off by the
factor of the pass rate, and that factor is almost one when the pass rate is close to one,
which makes the error hard to detect.
Theorem 4.1 is an upper bound, not a lower bound. Its condition is the realisable
case, that is the true acceptance region belongs to H. If the true region does not belong
to H, the theorem gives the existence of a hypothesis with error at most ϵ, and the error
of that hypothesis relative to the true region may be larger. Relaxing the condition makes
the estimate of lifetime optimistic, so in use one should check whether the true region
belongs to H, or at least whether H contains an element close enough to the true region.
Both endpoints in Theorem 5.1 are orders of magnitude, not point values: the n∗
in T = n∗/ρ is an upper bound, so T is an upper bound; the c and b in c/b are the
institution’s actual quantities, so L is a point value. One end is a bound and the other a
point, and the direction must be watched when comparing: comparing an upper-bound
T with a point-valued L makes a non-empty judgement conservative (the true window
may be wider) and an empty judgement optimistic (the true window may be narrower).
The uniqueness of Theorem 6.1 depends on the concrete values of the four payoffs. If
the stake is insufficient, E against H turns from negative to positive and (H, H) is no
29


<!-- page 30 -->

longer an equilibrium. If the budget is ample enough that L against H pays more than H
against H, then (H, L) becomes an equilibrium. The correct statement of Theorem 6.1
is therefore conditional: unique for the given payoff matrix, and the conclusion changes
when the matrix changes.
The inequality of Theorem 7.2 depends on the order of n∗, so the sustainability
judgement is also an order-of-magnitude judgement. The use of an order judgement is to
exclude the two extremes of complete non-sustainability and necessary sustainability; it
cannot give a conclusion of exactly sustainable.
The stability of Proposition 6.4 holds only for minority mutations.
The majority
case is outside it, and the outcome of a majority mutation is not invasion but ecological
collapse; the two mechanisms differ and cannot be conflated.
The six boundaries together delimit the scope of the paper: the realisable case,
finite hypothesis classes, point-valued costs with an upper-bound lifetime, a given payoff
matrix, minority mutations. Beyond these five items the paper gives no conclusion. The
quantitative conclusion by grade of disclosure granularity belongs to the open problems;
the paper admits only the qualitative direction in which granularity affects ρ and T.
The purpose of the boundaries is to prevent readings from being used out of range.
An order of lifetime must not be written as the point at which the line fails; window
endpoints must not be treated as both a bound and a point at once; the uniqueness
of the matrix must not be cited apart from the payoff values; the stability of minority
mutations must not be extended to the majority. Claims that step outside the boundary
are unsupported here and belong to the open problems of Appendix G or to another
ledger.
9
Interfaces with the Adjacent Ledgers
The interface with Chapter 4 of K is the same structure of residual risk. On the side of
recognition, sampling gives the relation between sample size and residual risk; Section 3.4
gives the relation between sample size and the measurability of the gap ratio. The two
are isomorphic because both are the problem of estimating a proportion. The meaning of
the interface is that the residual of recognition and the residual of the gap are the same
kind of quantity and can be computed with one set of sampling formulas rather than two.
The interface with Chapter 4 of L is the time scale. The repair ledger requires that
the time needed to replace the instrument for handling the wound does not exceed the
rotation period, otherwise the restart condition can never be satisfied.
The rotation
window here gives an upper bound T on τ; the handling requirement of the repair ledger
gives a lower bound (the handling time). Taking the larger of the two lower bounds and
the smaller of the two upper bounds, if the result is empty the two ledgers conflict. The
conflict is decidable, because both bounds are measurable quantities.
The interface with Chapter 3 of J is the externalisation of authorisation.
Theo-
rem 6.1 assumes that the checker’s strategy space contains laxness and does not contain
self-authorisation.
If the checker self-authorises (its justification reading is the zero-
information reading), its behaviour is equivalent to an unconstrained solver, the payoff
matrix here fails, because the checker side no longer distinguishes honesty from laxness.
The conclusion of the interface is that the equilibrium analysis presumes the externalisa-
tion of authorisation.
The interface with Chapter 6 of H is the field shape of machine settlement. How the
30


<!-- page 31 -->

fields of review and settlement redeem a verdict as a claim of equal weight is given in
Chapter 6 of H; only the payoff matrix and the window endpoints are passed on here,
without re-establishing its redemption rules.
The common principle of the four interfaces is: pass quantities, not conclusions.
K passes the sampling formula, L the handling time, J the state of authorisation, H
the settlement fields; this paper passes the payoff matrix and the window endpoints.
Quantities can be substituted; conclusions can only be believed.
The interface chapter cites no theorem numbers or readings of the adjacent papers,
only pointing at the chapter level. The reason is that a statement and its proof must
be self-sufficient within the paper, so that a reader checking a conclusion here need not
enter another paper; the field shapes and residual structures across papers are developed
separately in the chapters of those papers. The payoff matrix and window endpoints
here do not in turn serve as parameters for the adjacent papers; when they are to be
substituted, that is registered separately.
10
Conclusion
The conclusions of the paper can be compressed into five lines.
First, the return of substitution satisfies a conservation identity: gross payment minus
the price of genuine completion equals the gap ratio multiplied by the settlement volume
and the unit price. The difference is linear in the gap ratio, and linear in volume and
price as well. Shrinking the gap is the only means that changes the ratio.
Second, the lifetime of a line of defence is finite. In the realisable case the number of
records needed to bring the opponent’s pass rate to 1−ϵ is of the order of (1/ϵ)(d ln(1/ϵ)+
ln(1/δ)). For a conjunctive checker class the paper measures the VC dimension to equal
the number of variables (the three cases d = 2, 3, 4), and gives five readings of the growth
function on d = 2 to 6 (0.8750, 0.7500, 0.6563, 0.5938, 0.5547).
Third, the feasible window of rotation is [c/b, n∗/ρ), and it is non-empty if and only
if c ρ < b n∗. Slow rotation is learnt through, fast rotation lets cost swallow the return
until the checker exits; each end has a constructive counterexample.
Fourth, under the given payoff matrix full honesty is the unique Nash equilibrium and
the unique survivable equilibrium, and it is strictly stable against both single mutations.
The condition of uniqueness is that the stake and the capture probability satisfy s >
ve(1 −q)/q, and the condition is checkable.
Fifth, no static immunity exists. Immunity can only be a process: continuous rotation,
two-path recomputation and staking all in place. The three correspond to three different
mechanisms and cannot replace one another.
The five together give one judgement: the stability of a verdict ecology is not de-
signed, it is maintained. Any practice that treats stability as a one-off achievement is
doomed in the sense of Theorem 7.1; the cost of maintenance is given by the inequality
of Theorem 7.2, which can be budgeted and checked.
Maintenance is not an attitude of continuous investment but a set of recordable fields:
rotation period, verification rate, budget rate, order of lifetime, capture rate, correlation,
stake, disclosure granularity. These fields are listed item by item in the configuration
sheet of Appendix C; if any one is missing the sustainability judgement does not hold.
The engineering meaning of stability is that these fields can be recorded, checked and
compared against the window and the equilibrium conditions in every round.
31


<!-- page 32 -->

10.1
Three recommendations that can be executed directly
Recommendation one: make the gap ratio a routine disclosure item. The gap ratio is the
only proportional parameter of the substitution return; without it the scale of substitution
cannot be priced.
The cost of disclosure is one audit sample; the return is that the
substitution return can be estimated by a third party.
Recommendation two: write the VC dimension of the checker class into the configura-
tion as the parameter of lifetime. The VC dimension can be enumerated, the enumeration
gives an integer, and substituting it into the order of Theorem 4.1 gives the order of
lifetime. Writing the strength of the line instead of its VC dimension makes the lifetime
inestimable.
Recommendation three: write both endpoints of the rotation window into the operating
manual. The upper end n∗/ρ is given by the lifetime, the lower end c/b by cost and budget.
Once both are in the manual, choosing the rotation frequency becomes a table lookup
rather than a judgement.
All three recommendations replace an uncheckable judgement by a checkable quantity.
This agrees with the overall stance of the paper: checkable quantities first, uncheckable
judgements last.
Table 8.1 is the ledger of statements for the whole paper. The ledger is ordered by
chapter, its labels take only the three values proved, measured and program, and the
number of rows equals the number of labelled statements in the paper; a row in the
ledger with no counterpart in the text is a defect.
No.
Statement
Label
Place
3.1
gross payment minus price of completion equals p n v
proved
3.1
3.2
construction pushing p to one when the gap is non-empty
proved
3.2
3.3
four readings of the conservation identity
measured
Table 3.1
4.1
lifetime of a finite class bounded by sample complexity
proved
4.1
4.2
a settlement record is also a leakage record
proved
4.4
4.3
VC dimension of the conjunctive class equals variables, three cases
measured
Table 4.1
4.4
five growth-function ratios
measured
Table 4.2
4.5
three lifetime readings in ϵ and d
measured
4.5
4.6
two record counts from the growth-function bound
measured
4.6
5.1
window non-empty iff c ρ < b n∗
proved
5.2
5.2
four window endpoints and verdicts
measured
Table 5.1
5.3
three optimal-period readings
measured
5.7
6.1
(H, H) is the unique Nash equilibrium of the matrix
proved
6.2
6.2
survival: both payoffs non-negative
proved
6.3
6.3
the unique survivable equilibrium is (H, H)
proved
6.3
6.4
full honesty strictly stable against two minority mutations
proved
6.4
6.5
stake threshold under independence, four payoffs
measured
6.5
6.6
six stake thresholds and the multiple under correlation
measured
6.6
6.7
two expected payoffs of the rupture case
measured
6.7
7.1
a static configuration is not long-run immune
proved
7.1
7.2
sustainability iff c ρ < b n∗
proved
7.2
7.3
rotation, recomputation and staking all required
proved
7.3
7.4
four sustainability judgements
measured
Table 7.1
7.5
joint substitution of the three elements
measured
7.5
7.6
marginal comparison: stake saved by lowering κ
measured
7.6
D.1
no exit iff τ > c/(b −g)
proved
App. D
E.1
the two ledgers are compatible iff th < T
proved
App. E
G.1
collapse threshold under a majority mutation
program
App. G
G.2
comparative readings of two disclosure grades
program
App. G
G.3
effect of cross-chain settlement on the window
program
App. G
Table 8.1: Ledger of numbered statements (label and place)
32


<!-- page 33 -->

Table note. Thirty rows in all: fourteen proved, thirteen measured, three program. Every
measured item has a counterpart in the recomputation record, and every program item
states its restart condition.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Blumer, Anselm, Andreas Ehrenfeucht, David Haussler, and Manfred K. Warmuth.
1989. “Learnability and the Vapnik-Chervonenkis Dimension.” Journal of the ACM
36 (4): 929–965.
[2] Vapnik, Vladimir N. 1998. Statistical Learning Theory. New York: Wiley.
[3] Valiant, Leslie G. 1984. “A Theory of the Learnable.” Communications of the ACM
27 (11): 1134–1142.
[4] Kearns, Michael J., and Umesh V. Vazirani. 1994. An Introduction to Computational
Learning Theory. Cambridge, MA: MIT Press.
[5] Knight, John C., and Nancy G. Leveson. 1986. “An Experimental Evaluation of the
Assumption of Independence in Multiversion Programming.” IEEE Transactions on
Software Engineering SE-12 (1): 96–109.
[6] Axelrod, Robert. 1984. The Evolution of Cooperation. New York: Basic Books.
[7] Maynard Smith, John. 1982. Evolution and the Theory of Games. Cambridge: Cam-
bridge University Press.
[8] Nash, John F. 1950. “Equilibrium Points in N-Person Games.” Proceedings of the
National Academy of Sciences 36 (1): 48–49.
[9] Freund, Yoav, and Robert E. Schapire. 1997. “A Decision-Theoretic Generalization
of On-Line Learning and an Application to Boosting.” Journal of Computer and
System Sciences 55 (1): 119–139.
[10] Goodfellow, Ian J., Jonathon Shlens, and Christian Szegedy. 2015. “Explaining and
Harnessing Adversarial Examples.” In Proceedings of the 3rd International Confer-
ence on Learning Representations (ICLR).
[11] de Millo, Richard A., Richard J. Lipton, and Alan J. Perlis. 1979. “Social Processes
and Proofs of Theorems and Programs.” Communications of the ACM 22 (5): 271–
280.
[12] Kearns, Michael J., and Leslie G. Valiant. 1994. “Cryptographic Limitations on
Learning Boolean Formulae and Finite Automata.” Journal of the ACM 41 (1): 67–
95.
33


<!-- page 34 -->

[13] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the
Verdict - The Residual Structure of Machine Decidability and the Mechanism of
Temporal Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the
Verdict and the Reach of Truth—the Residual Operator, Temporal Leakage and the
Invariant Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the
Machine Proof—Three-Layer Inspection Decomposition, Two-Ledger Certification
and the Debt of Understanding.” Zenodo. https://doi.org/10.5281/zenodo.
24994039.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts D; The Currency of
Evolution—Selection Circuits, Multi-Level Granularity, and the Clearing House of a
Silicon Ecology.” Zenodo. https://doi.org/10.5281/zenodo.24994618.
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts E; The Shape of the Net-
work in the Post-AI Era—A Conceptual Framework Centred on Verifiable Perfor-
mance.” Zenodo. https://doi.org/10.5281/zenodo.24995394.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts F; The Collusion Prob-
lem after Artificial Intelligence—Verdict Coalitions, Layered Capture, and Defences
inside the Protocol.” Zenodo. https://doi.org/10.5281/zenodo.24996699.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts H; The Business Form
of the Protocol Layer after Artificial Intelligence—Verdicts, Review, and Machine
Settlement.” Zenodo. https://doi.org/10.5281/zenodo.25009591.
Appendix A. Terms and Their Fixed Readings
This appendix fixes the proper names and the conventions used in the paper; it repeats
no derivation. Wherever the text and the appendix disagree, Chapters 2 to 7 of the text
govern.
Solver: the population that produces artefacts awaiting judgment, from 2.1. Checker:
the population that produces verdicts, from 2.1. Acceptance region: the set of artefacts
judged to pass, A, from 2.1.
Completion region: the set of artefacts that genuinely
complete the task, G, from 2.1. Gap: the difference of A and G, from 2.1. Gap ratio:
the share of the gap in A, p, from 2.1.
Substitution: the strategy of constructing artefacts inside the gap and passing them,
from 3.2. Substitution return: the priced amount passed inside the gap, from 3.1. Pass
rate: the share of passed artefacts in a sample, from 2.4. Completion rate: the share of
genuinely completed artefacts in a sample, from 2.4. Hypothesis class: the candidate set
of acceptance regions, H, from 2.3.
VC dimension: the size of the largest point set the class can shatter, d, from 4.1.
Growth function: the share of realisable labellings on a given point set, from 4.3. Sample
complexity: the number of samples needed for a given error and confidence, from 4.1.
34


<!-- page 35 -->

Adaptation bound: the ratio of the lifetime record count to the verification rate, T, from
5.1. Cost floor: the ratio of rotation cost to budget rate, L, from 5.1.
The conventions of terms are governed by Chapters 2 to 7; the appendix registers
names and sets up no fresh definition.
A term appearing in both the text and the
appendix carries one reading; where the two differ the text governs and the place is noted
in the ledger. Terms of the same name across papers are handled by the comparison of
Appendix F, with the reading threshold and the period written θ and τ respectively.
Rotation window: the interval of feasible rotation periods, from 5.2. Capture prob-
ability: the probability that speculation is detected under two-path recomputation, q,
from 6.5. Stake: the resource forfeited when speculation is caught, s, from 6.5. Survival:
both payoffs non-negative, from 6.3. Survivable equilibrium: a combination that is both
a Nash equilibrium and survivable, from 6.3. Single mutation: a minority of individuals
switching to another strategy, from 6.4. Static immunity: a configuration unchanged
while long-run effectiveness is claimed, from 7.1. Sustainable immunity: some τ falls
inside the window, from 7.2.
Term
Fixed reading
Fixed at
Gap
the set A \ G: passes inspection, completes nothing
2.1
Gap ratio p
share of the gap in A, not in X
2.1
Substitution
construction inside the gap; not deception
3.2
Lifetime n∗
order of records at which the pass rate reaches 1 −ϵ
4.1
Growth reading
realisable labellings over 2d+1, d + 1 points incl. zero
4.3
Cost floor L
c/b, a point value
5.1
Adaptation bound T
n∗/ρ, an upper-bound reading
5.1
Survival
both payoffs non-negative
6.3
Capture q(κ)
two-path detection with correlation κ
6.6
Stake threshold
ve(1 −q)/q, priced at κmax
6.6
Static immunity
configuration frozen, long-run claim made
7.1
Sustainable
immunity
some τ in [c/b, n∗/ρ)
7.2
Table A.1: Terms and the chapter at which each is fixed
A.1 The order in which the names are fixed. The table fixes twelve names and
fixes them in the order of the chapters: the names used in the identity at 2.1, the names
used in the lifetime at 4.1 and 4.3, the names used in the window at 5.1, the names used
in the game at 6.3 and 6.6, the names used in the immunity theorem at 7.1 and 7.2.
The order is not decoration. A name fixed early cannot be re-fixed late: if Chapter 7
needed p to denote a different object, the identity of Theorem 3.1 would no longer hold
with the substitution used throughout, and every reading of Table 3.1 would have to be
recomputed rather than re-read. A reader who meets a name used in a sense absent from
this table should register it as a defect of the text and note the place, not admit a second
reading because the appendix is silent.
A.2 Two pairs that look like synonyms and are not. Pass rate and completion
rate are measured on one sample and differ by a ratio, not by a subtraction: with p
the gap ratio of 2.1, the completion rate equals the pass rate multiplied by 1 −p, so
that p = 1 −completion/pass. Reading the two as interchangeable turns a proportional
statement into an additive one and understates the gap whenever the pass rate falls
below one. The second pair is gap and covering deficiency: the gap is a set, the covering
35


<!-- page 36 -->

deficiency is one of its two causes (Appendix D), and a measurement of the gap ratio says
nothing about which of the two causes produced it.
A.3 Units, and why the two endpoints can be compared. The quantities of the
window carry different units, and the inequality is meaningful only because the units
agree on both sides. The gap ratio p is a pure number; n is a count of records; v is money
per artefact; ρ is records per unit time; c is money; b is money per unit time; τ is time,
counted in windows. Hence c/b has the unit of time, and n∗/ρ has the unit of time as
well, records divided by records per unit time, so the two endpoints of the window are
comparable and the interval [c/b, n∗/ρ) is a genuine interval of periods. A reader who
finds a period compared with a count, or a stake compared with a rate, has found a
dimensional error rather than a tight bound.
A.4 What the star means. A quantity written with a star is an order and not a point
value: n∗carries an undetermined constant C and a logarithmic term, and it is used
to decide whether a line can be effective for long, not at which round it will fail. The
distinction has an operational form. A point value can be substituted into an inequality
and the inequality then decided; an order can only be compared with another order or
with a bound. Whenever a star quantity appears on one side of an inequality in this
paper, the other side is a point value given by two measured quantities, c and b, and
the comparison is therefore conservative in one direction and optimistic in the other, as
Chapter 5 states.
Appendix B. Numerical and Recomputing
Conventions
The numbers of the paper fall into three classes: payoff readings obtained by substituting
into the identity, lifetime orders given by sample complexity, and endpoint readings given
by the window inequality.
All three are labelled measured, because they depend on
parameter values and not on the theorems. A reader who substitutes different parameters
and obtains different readings does not refute a theorem, only questions a convention.
The mode of recomputation: payoff readings are substituted term by term from the
identity of Section 3.1; lifetime orders are substituted from the bound of Section 4.1 with
the VC dimension and the sample count; endpoint readings take the endpoints of the
inequality of Section 5.1. All three classes can be reproduced by the local recomputer;
the scripts and the reading book accompany the manuscript, and a final line of ALL
PASS is the mark of passage.
Convention one: the gap difference is computed directly as p n v in integer arithmetic
without floating point. Convention two: the VC dimension and the growth function are
checked by enumerating all labellings, the point sets having size 4, 8 and 16 for two,
three and four variables. Convention three: window endpoints are computed directly as
c/b and n∗/ρ and keep two decimals. Convention four: the stake threshold is computed
directly as ve(1 −q)/q and keeps two decimals.
Rounding: payoffs are integers; ratios keep four decimals; endpoints keep two deci-
mals; critical values keep two decimals with the direction of rounding stated. The lifetime
n∗is an order reading, its constant C independent of the class and undetermined, and it
must not be written as a point prediction.
36


<!-- page 37 -->

Recomputing consistency is governed by the recomputation record: each reading
carries a key, a value, a method and a command, and the numbers in the text are the
same strings as in the record; the log records the run output and ends with ALL PASS.
Every ratio, count, threshold, enumeration and complexity exponent appearing in the
text was produced by a local script; an item that could not be run is labelled a program,
with the reason for not running it stated, and is never described as directly verifiable or
as left to the reader.
Readings divide into two classes, point values and orders. A point value is substituted
directly from an identity, an endpoint formula or a matrix cell, and is determined once
the parameters are given; an order is given by a sample-complexity bound whose constant
is undetermined and is used only to judge long-run effectiveness. The two classes must
not be mixed: reading an order as a point value yields a false precision about the round
of failure; reading a point value as an order understates the requirement of parameter
checking. Measured items in the ledger are marked with their class, in agreement with
the conventions of this appendix.
B.1 The three classes, each with one worked reading. A payoff reading goes by
substitution into the identity: with p = 0.36, n = 1000 and v = 800 the difference reads
0.36 × 1000 × 800 = 288,000, which is set two of Table 3.1. A lifetime order goes by
substitution into the bound of Section 4.1: with d = 4, ϵ = 0.10, δ = 0.05 and C = 1
the reading is (1/0.10)(4 ln 10 + ln 20) = 10 (9.2103 + 2.9957) = 122.06, which is the first
of the three orders of Section 4.4. An endpoint reading goes by substitution into the
endpoints of Section 5.1: with c = 25 and b = 5 the cost floor reads 5.00, and with the
order 122.06 and a verification rate of four records per unit time the adaptation bound
reads 30.52, rounded half up from 30.515.
B.2 The enumeration transcript in one table. The recomputer walks d from two to
six and prints, for each d, the class size, the number of all labellings on the d+1 points and
the number of realisable labellings. Table B.1 collects the five rows; the second column is
the reading of Table 4.1, and the third and fourth columns are the readings of Table 4.2,
so the transcript is a substitution of two published tables rather than a third source of
numbers.
d
Class size 3d
All labellings 2d+1
Realisable NH(d)
2
9
8
7
3
27
16
12
4
81
32
21
5
243
64
38
6
729
128
71
Table B.1: The enumeration transcript for d = 2 to 6: class size, all labellings and realisable
labellings
B.3 The rounding ladder, and the defect it prevents. Payoffs are integers; ratios
keep four decimals; endpoints keep two; critical values keep two with the direction of
rounding stated. The ladder is not pedantry, because mixing the levels manufactures
agreement.
A ratio written 0.87 and a growth reading written 0.8750 differ by five
thousandths, and a reader comparing the two would report a discrepancy that exists only
in the writing. The rule is therefore stated as one rule: a number carries the precision of
its class and of nothing else, and the class is named beside the number.
B.4 Why the constant is not fixed. The constant C of Theorem 4.1 is independent of
37


<!-- page 38 -->

the class and is not determined by the bound; fixing it at one, as the readings of Section 4.4
do, is a convention for producing numbers and not a claim about the constant’s value.
The convention is safe because the reading is used as an order: multiplying every order
by a common factor changes no comparison between a period and an endpoint, and the
three orders 122.06, 299.57 and 2141.64 keep their ratios when C is changed. What is not
safe is to quote one of the three as the round at which a line fails, because that converts
an order into a point value and the class of the number is lost in the quotation.
Appendix C. Fields and the Description of the
Algorithm
The configuration sheet has twelve fields: gap ratio p, settlement volume n, unit price v,
lifetime n∗, learning rate ρ, cost of one rotation c, single verification return b, single-path
capture rate q1, correlation κ, stake s, substitution value ve, disclosure granularity ι. If
any one of the twelve is missing the judgement does not hold, because each appears in
some inequality.
The judgement runs in three steps. Step one, the window is non-empty: c ρ < b n∗.
Step two, the capture probability meets the bar: q(κ) = 1 −(1 −q1)
h
(1 −q1) + κq1
i
is
not below the threshold required by the configuration, usually 0.8. Step three, the stake
covers the threshold: s > ve

1 −q(κ)

/q(κ).
If all three steps pass the configuration is sustainable; if any step fails the configuration
is not sustainable, and the reason is given directly by the step that failed. This three-step
judgement is more effective than a composite assessment because its failure is locatable: a
failed window means the budget and the lifetime do not match, a failed capture means the
recomputation paths are not independent, a failed stake means the risk is underpriced.
Field conventions: the four payoff cells are real numbers; the gap ratio p lies in zero
to one; the VC dimension d is an integer; the rotation period τ is counted in windows;
the recomputation quality q lies in zero to one; the stake s is the amount pledged per
window, a real number.
The order of execution of the configuration sheet cannot be reversed: compute the
lifetime n∗first, then the upper end T from the lifetime and the verification rate, then
the lower end L from the cost and the budget, and finally choose the period inside the
interval. A reversed order leaves an endpoint without its input: without n∗there is no
T, and without T one cannot check whether τ falls inside the window. The three-step
judgement of this appendix and the three recommendations of Section 10.1 correspond
to each other; both replace a judgement by checkable fields.
If any of the twelve fields is missing the judgement stops at the missing item and no
estimate may be used to fill the gap. Without the budget rate b the lower end cannot
be computed, without κ the stake threshold cannot be computed, without disclosure
granularity persistence cannot be judged. When a configuration sheet is reviewed, check
first that the fields are complete, then run the three steps; a sheet with missing fields
does not enter the sustainability register and is registered only as awaiting completion.
38


<!-- page 39 -->

Field
Symbol
Role in the judgement
Gap ratio
p
the only proportional parameter of the substitution return
Settlement volume
n
scale of the gross payment n v
Unit price
v
price of one settled artefact
Lifetime
n∗
sets the upper end T = n∗/ρ
Learning rate
ρ
records per unit time; narrows the window as it rises
Rotation cost
c
sets the lower end L = c/b
Verification return
b
budget rate available to the line
Single-path capture
q1
first factor of q(κ)
Correlation
κ
second factor of q(κ); drives the stake
Stake
s
must exceed ve(1 −q)/q
Substitution value
ve
gross return of one undetected substitution
Disclosure granularity
ι
sets the leakage per record, hence neff
Table C.1: The twelve fields of the configuration sheet
C.1 Which field enters which inequality.
The twelve fields are not a checklist;
each enters one of the tests and the mapping can be written down. The gap ratio, the
settlement volume and the unit price enter the identity of Section 3.1 and therefore the
substitution return, but no test of sustainability. The lifetime, the learning rate, the
rotation cost and the verification return enter the window test c ρ < b n∗. The single-
path capture rate and the correlation enter the capture test q(κ) ≥0.8. The stake and
the substitution value enter the stake test s > ve(1 −q)/q. The disclosure granularity
enters the effective lifetime neff = min(n∗, ln GH/ι) of Section 4.7, and therefore enters
the window only when leakage binds. A sheet missing a field therefore fails at a known
step and not at an unknown one.
C.2 Two sheets worked through the three steps. The two sheets differ in one field,
the stake, and that single difference changes the verdict. Both take c = 25, b = 5, ρ = 4,
n∗= 122.06, q1 = 0.7, κ = 0.5 and ve = 60. Step one: c ρ = 100 against b n∗= 610.30,
and the window is [5.00, 30.52), non-empty. Step two: q(0.5) = 1−0.3 [0.3+0.35] = 0.805,
above the bar of 0.8. Step three: the threshold is 60 × 0.195/0.805 = 14.53, and Sheet I
carries s = 6 while Sheet II carries s = 15. Sheet I therefore fails at step three with
a shortfall of 8.53; Sheet II passes all three, and its expected substitution payoff reads
11.7 −0.805 × 15 = −0.375. The verdicts, and not a composite impression, are what the
register records.
Quantity
Sheet I
Sheet II
Enters at
rotation cost c
25
25
window
budget rate b
5
5
window
verification rate ρ
4
4
window
lifetime order n∗
122.06
122.06
window
cost floor c/b
5.00
5.00
lower end
adaptation bound n∗/ρ
30.52
30.52
upper end
window test
100 < 610.30
100 < 610.30
step one
capture q(κ) at κ = 0.5
0.805
0.805
step two
stake threshold ve(1 −q)/q
14.53
14.53
step three
stake s
6
15
step three
verdict
fails step three
passes all three
register
Table C.2: Two configuration sheets differing in the stake alone
39


<!-- page 40 -->

C.3 Why the steps are ordered as they are. The order follows the cost of the check
rather than the importance of the field. The window test needs four fields already on the
sheet, the capture test two more, and the stake test the last two. Putting the window
first means that a sheet which cannot be sustainable for a budget reason is rejected before
anyone computes a correlation, and putting the stake last means that the number which
most often decides the verdict is computed from a capture probability already fixed by
the earlier step. Reversing the order does not change the verdict, only the point at which
the sheet stops, and a sheet that stops early is cheaper to repair.
C.4 The failure register. A failed sheet is registered with the step at which it failed
and no other remark: a failed window means that the budget and the lifetime do not
match, and the repair lies in c, b, ρ or d; a failed capture means that the two paths are
not independent, and the repair lies in the tool chain; a failed stake means that the risk
is underpriced, and the repair lies in s or in the declared κmax. Registering the step is
what makes the failure repairable, and it is the reason this appendix refuses a composite
score: a score would average three failures into one number and lose the address of the
repair.
Appendix D. Boundaries, Counterexamples and
Disclosure Granularity
Counterexample one (denies that substitution needs deception). An artefact satisfies the
checker completely in form while its genuine completion is zero. Payment is obtained
without deception, so calling substitution deception is wrong.
Counterexample two (denies that a line can be secured once and for all). Under a
static configuration the accumulated records reach n∗and the pass rate rises to 1 −ϵ. So
the one-off view is wrong.
Counterexample three (denies that slow rotation is harmless). With τ ≥T the line
has already failed before the rotation arrives. So slow rotation fails.
Counterexample four (denies that fast rotation is harmless). With τ < c/b the cost
rate exceeds the budget rate, the checker’s payoff turns negative and it exits. So fast
rotation fails.
Counterexample five (denies that raising the verification rate is always better). Raising
ρ lowers T = n∗/ρ and narrows the window. So more verification is safer is wrong.
Counterexample six (denies that (E, L) is an equilibrium). The checker deviating gets
−5, above −20, so (E, L) is not an equilibrium although it is the solver’s best combination.
Counterexample seven (denies that a majority mutation can be resisted). When sub-
stitution holds the majority, the payoff of honesty against substitution is below that of
substitution against itself, and honesty cannot invade. So a majority mutation cannot be
resisted and the ecology collapses.
The two sources of the gap are distinguished as follows: covering deficiency means
the hypothesis class H fails to express some artefacts inside the completion region, and
the direction of treatment is to enlarge the expressive power of H; definition drift means
the task definition changes during execution so that the old completion region no longer
corresponds to the current task, and the direction of treatment is to review the task
definition and update G. The treatments are not interchangeable: enlarging H does not
40


<!-- page 41 -->

cure definition drift, and updating the definition does not cure covering deficiency. The
gap ratio p measures the size of the gap and does not distinguish its source; the source
must be registered in two classes during audit sampling.
Proposition D.1. Let the rotation cost rate be c/τ, the operating cost rate of inspection
itself g, and the budget rate b. The checker exits when its net payoff rate is negative, that
is c/τ > b −g; the necessary and sufficient condition for not exiting is τ > c/(b −g).
Proof. A non-negative net payoff rate is equivalent to c/τ ≤b−g, that is τ ≥c/(b−g).
This threshold differs from the cost floor L = c/b of Chapter 5: L ignores the operating
cost g of inspection itself, so L is too small.
The true cost floor is c/(b −g), which
exceeds L whenever g is positive.
With c = 25, b = 5 and g = 3 the true floor is
25/(5 −3) = 12.5 while L = 5. Choosing a period from L = 5, say τ = 6, gives a net
payoff rate 5 −3 −25/6 = 2 −4.167 = −2.167, negative, and the checker exits. Choosing
from L therefore leads to failure by fast rotation, while choosing from the true floor does
not.
Three grades of disclosure. Grade one, full-feature disclosure: each settlement record
discloses all features of the artefact and the verdict, and the opponent obtains one com-
plete labelled sample. Grade two, half-feature disclosure: the verdict and part of the
features are disclosed, the sample is incomplete, and the information still accumulates
with the number of records. Grade three, result-only disclosure: only pass or refuse is
disclosed, no feature, and the opponent’s sample carries the label but not the features,
though the pass rate itself still leaks.
Result-only disclosure makes leakage in the feature dimension zero, but it cannot
make leakage in the pass-rate dimension zero. The lifetime under result-only disclosure
is therefore decided by the statistics of the pass rate rather than by the VC dimension; it
is longer, but not infinite. Lowering granularity has a floor: pricing checks need enough
disclosure, so granularity cannot fall to zero and lifetime cannot be extended to infinity.
The choice among the three grades is neither coarser-is-better nor finer-is-better.
Full-feature disclosure eases review while handing a complete sample to the opponent;
result-only disclosure protects the features while leaving pricing checks without detail.
Institutional design should choose the coarsest usable granularity above what pricing
requires, not the finest disclosure below what review finds convenient. The comparative
readings of two grades have not been obtained; the quantitative conclusion is registered
as open problem G.2 of Appendix G.
No.
Claim denied
Construction
one
substitution requires deception
artefact fully acceptable in form, zero completion
two
a line can be secured once and
for all
static configuration, records reach n∗
three
slow rotation is harmless
τ ≥T: failure precedes the rotation
four
fast rotation is harmless
τ < c/b: cost rate exceeds budget, exit
five
more verification is safer
ρ up, T = n∗/ρ down, window narrower
six
(E, L) is an equilibrium
checker deviates: −5 above −20
seven
a majority mutation can be
resisted
honesty against substitution pays less than
substitution against itself
Table D.1: Seven counterexamples, each denying one claim
41


<!-- page 42 -->

D.1 Two exact identities at the two floors. Proposition D.1 separates the operating
cost g, and the separation produces two identities that can be written without any param-
eter. At the floor of Chapter 5, τ = c/b, the net payoff rate is b−g−c/τ = b−g−b = −g:
the floor is never sustainable when the operating cost is positive, and the deficit equals the
operating cost exactly. At the true floor, τ = c/(b−g), the net rate is b−g −(b−g) = 0:
the configuration is exactly at break-even and carries no margin for the variance of g.
Table D.2 gives four configurations; the last column is the deficit at the floor and equals
−g in every row.
c
b
g
Cost floor c/b
True floor c/(b −g)
Net rate at
c/b
25
5
3
5.00
12.50
−3.00
40
6
2
6.67
10.00
−2.00
10
4
3
2.50
10.00
−3.00
60
8
4
7.50
15.00
−4.00
Table D.2: Four configurations: cost floor, true floor and the deficit at the cost floor
D.2 Counterexample six in numbers. At (E, L) the checker receives −20; deviating
to H while the solver stays at E gives it −5, a gain of 15. A unilateral deviation therefore
exists and (E, L) is not an equilibrium, although it is the solver’s best cell at 60. The
cell also fails the survival criterion, since −20 is negative and the checker exits; the
combination is neither an equilibrium nor survivable, and the two failures are independent
of each other. Writing the gain beside the cell is what makes the counterexample checkable
rather than rhetorical.
D.3 The granularity scale and the effective lifetime. The effective lifetime of Sec-
tion 4.7 is the smaller of the class bound and the leakage bound, neff = min(n∗, ln GH/ι),
and the two sides can be compared numerically. With d = 4 the realisable labellings
number 21, so ln NH(4) = ln 21 = 3.0445 under the substitution already used in Sec-
tion 4.6, and with the order n∗= 122.06 of Section 4.4 the two sides read: at ι = 0.05
the leakage bound is 3.0445/0.05 = 60.89 records and the leakage side binds; at ι = 0.02
it is 152.23 and the class side binds; at ι = 0.01 it is 304.45 and the class side still binds.
The crossing lies at ι = 3.0445/122.06 = 0.0249, so a granularity coarser than that hands
the decision to the disclosure rate and a finer one hands it back to the hypothesis class.
D.4 What the three grades do to that crossing. Full-feature disclosure hands one
complete labelled sample to the opponent per record, so the leakage rate is at its ceiling
and ι is of order one sample per record; half-feature disclosure hands an incomplete
sample, whose information still accumulates with the number of records; result-only
disclosure hands no feature and leaks only through the pass rate, so ι is smallest without
being zero. The three grades therefore move the value of ι across the crossing of D.3
rather than changing the formula, and the choice among them is the choice of which side
of the comparison binds. This is the quantitative form of the sentence in the text that
granularity cannot fall to zero: at ι = 0 the leakage bound is infinite and the class bound
decides alone, which is exactly the case the settlement channel never reaches.
42


<!-- page 43 -->

Appendix E. Compatibility of Time Scales
This appendix gives the criterion of conflict between the rotation window of the paper
and the handling time of the repair ledger, because the two impose different requirements
on one quantity τ. The repair ledger requires that the instrument replacement time th
needed to handle the wound must not exceed the rotation period, otherwise the next
round begins before the handling is done and the restart condition can never be satisfied,
that is τ ≥th. The paper requires τ < T = n∗/ρ. The two together give th ≤τ < T, so
the necessary and sufficient condition of compatibility is th < T.
Proposition E.1. The requirements of the two ledgers are compatible if and only if the
handling time th is below the adaptation bound T.
Proof. The non-emptiness of the interval is exactly th < T.
With th = 20 and T = 30 the two are compatible and the window is [20, 30). With
th = 35 and T = 30 they are incompatible: handling needs 35 units of time while the line
fails after 30, so by the time handling is done the line has already been learnt through.
The incompatible case has a definite mode of treatment: shorten th (for instance by
preparing replacement instruments in advance), or lengthen T (for instance by lowering
the verification rate ρ, tightening the estimate of d, or loosening ϵ). Either can restore the
inequality, and their costs differ: shortening th requires investment in advance, lengthen-
ing T requires accepting a higher substitution rate. The criterion shows that the interface
of the two ledgers is not a remark about coordination but a computable inequality; its
two ends are given by the two ledgers, and neither can solve the problem alone.
The location of a conflict can be traced to concrete parameters. If th < T and rotation
still occurs before handling is done, the problem lies in the execution record and not in
the window; if th > T the problem lies in the time scale and one must shorten th or
lengthen T. Recording the two as one shortfall of investment misjudges an execution
defect as a resource defect. The criterion of this appendix gives only the compatibility
condition, not the allocation of responsibility; responsibility is registered in the fields of
the adjacent ledger.
th
T
Feasible interval
Reading
20
30
[20, 30)
compatible; rotation after handling
35
30
empty
the line fails before handling ends
20
20
empty
endpoints touch; any disturbance
breaks it
10
50
[10, 50)
compatible with ample slack
Table E.1: Four readings of the compatibility condition th < T
E.1 Why the interval is half-open on the right. The two ends are strict for different
reasons, and the reasons are the two failure families of Chapter 5. At τ = T the records
accumulated in one period reach n∗exactly, so the opponent’s strategy exists at the
moment of rotation and the rotation arrives one record too late; hence τ < T rather than
τ ≤T. At τ = L the cost rate equals the budget rate and the net rate is −g by the
identity of D.1, so the configuration is at a deficit rather than at break-even whenever
inspection has an operating cost; hence the honest lower end is c/(b −g) rather than c/b.
A period chosen at exactly the right end fails, and a period chosen at exactly the floor of
43


<!-- page 44 -->

Chapter 5 runs at a deficit of g by the identity of D.1, so the honest interval is not closed
at either end once the operating cost is counted.
E.2 A worked repair, and what each repair gives up. Take th = 35 and T = 30,
the incompatible case of the text. Two repairs restore the inequality and they are not
equally cheap. Shortening the handling time by six units, from 35 to 29, gives the window
[29, 30) at unchanged throughput, and the price is paid in advance, in instruments and in
preparation. Lengthening the adaptation bound requires lowering the verification rate:
with the order 122.06 a rate of 4 gives T = 30.52, and a rate of 3.3 gives T = 36.99, so
the window becomes [35, 36.99) with a width of 1.99; the price is 17.5 per cent of the
throughput, since 3.3/4 = 0.825. Table E.2 sets the three options side by side.
Repair
Change
Window
Given up
shorten handling
th from 35 to 29
[29, 30)
preparation in
advance
lengthen adaptation
ρ from 4 to 3.3, T = 36.99
[35, 36.99)
17.5 per cent of
throughput
do nothing
none
empty
the line fails at
30
Table E.2: Three responses to the incompatible case th = 35, T = 30
E.3 The interface is an inequality, and its units must agree. The criterion th < T
compares two times, and the comparison is meaningless unless both ledgers count time
in the same unit: th is the handling time of the repair ledger, T = n∗/ρ is the adaptation
bound of this paper, and if the repair ledger counts handling in rounds rather than in
time, the two sides are of different kinds and no inequality holds between them. Stating
the unit is therefore part of the criterion and not a formality, and the reconciliation of the
two ledgers begins with the question of which unit each one reports in. Once the units
agree, the criterion is computable from two numbers, and the four readings of Table E.1
are its four cases.
Appendix F. Division of Labour within the Series
The place of this paper in the series is the dynamical layer: the coevolution of solvers
and checkers. Its interfaces with the adjacent papers pass fields only, never conclusions.
Paper A treats the residual structure of machine decidability, paper B the residual
operator, the judgment budget and the invariant core; the readings of decidability and
temporal leakage on the checker’s side cite A and B and do not reprove their propositions.
Paper C treats the three-layer decomposition of artefact acceptance and two-ledger certi-
fication; the fields of the review channel here cite C. Paper D treats the selection circuit
and multi-level granularity and aligns with E and H only on the interfaces of performance
and settlement. Paper E defines verifiable performance, F adds adjudication power and
capture, H adds the review chain and machine settlement, I adds the terminal entrance;
the field shape of settlement here cites Chapter 6 of H.
Paper J records the third ledger of authorisation and justification; the equilibrium
analysis here presumes that authorisation is externalised. Paper K records recognition,
44


<!-- page 45 -->

conflict and fixed points among courts; the reading of residual recognition here cites
Chapter 4 of K. Paper L records the constitution of repair after a failed verdict; the
interface of handling time here cites Chapter 4 of L.
On the comparison of parameters: the gap ratio p here is of the same kind as the
proportion on the side of recognition but its object differs; the stake s here and the
pledge P of the repair ledger are the same physical quantity used differently, the repair
ledger using it to cover losses already incurred and this paper using it to deter substitution
not yet incurred, and one sum of money cannot cover and deter at the same time. The
period τ here and the reading threshold of the side of recognition share a name but
not a meaning; when cited across papers the reading threshold is written θ, to avoid a
pseudo-constraint such as the period having to exceed the threshold.
Transmission across papers is one-way: this paper uses the fields and structures given
by the adjacent papers and passes no conclusion back. Interfaces pass quantities, not
conclusions; quantities can be substituted, conclusions can only be believed. If an inter-
face requires the payoff matrix or the window endpoints here to be output in reverse, that
requires an explicit substitution; the readings here are never taken directly as parameters
of an adjacent paper.
F.1 The inventory of interfaces in one table. The rule of the series is that interfaces
pass quantities and not conclusions, and the rule can be inventoried paper by paper.
Table F.1 lists what this paper takes from each adjacent paper and what it returns; the
third column is the same word in every row, and the uniformity is the point.
Paper
What is taken here
Returned
A
residual structure of machine decidability; temporal
leakage on the checker’s side
nothing
B
residual operator, judgment budget, invariant core
nothing
C
three-layer decomposition of acceptance, two-ledger
certification
nothing
D
selection circuit, multi-level granularity; performance
and settlement interfaces only
nothing
E
verifiable performance
nothing
H
review chain, machine settlement, field shape of
settlement
nothing
I
terminal entrance
nothing
J
third ledger of authorisation and justification
nothing
K
recognition, conflict, fixed points; residual recognition
nothing
L
constitution of repair; handling time
nothing
Table F.1: The interfaces of this paper with the rest of the series
F.2 Four symbols that collide across the series.
The collision of symbols is a
standing risk of a series written paper by paper, and Table F.2 fixes the four cases that
occur here. The remedy in the last column is the one used in this paper: rename the
foreign symbol at the point of citation rather than silently reinterpret a familiar one.
45


<!-- page 46 -->

Symbol
Reading here
Reading elsewhere
Remedy
τ
rotation period, in windows
reading threshold on the
recognition side
write θ for the
threshold
s
stake pledged per window
pledge P of the repair ledger
name the ledger
beside the symbol
p
gap ratio on the acceptance
region
a proportion on the
recognition side
name the object of
the ratio
n∗
order of the lifetime
a lifetime read elsewhere as a
count
mark the order in the
citation
Table F.2: Four symbols whose readings differ across the series, and the remedy used here
F.3 Three moves a one-way interface forbids. The rule that nothing is passed back
has three concrete prohibitions. First, a conclusion of an adjacent paper may not enter
as a parameter here: a theorem of C about certification is not evidence that this paper’s
capture probability is above the bar, and treating it as one would import a proof into a
measurement. Second, this paper’s illustrative payoff matrix may not be exported as a
measurement elsewhere: the cells 30, 10, −4 and 60 locate an equilibrium and carry no
empirical claim, and a paper that substituted them into its own inequality would inherit
a number without a source. Third, a symbol may not be reused without renaming, since
the whole force of Table F.2 is that a shared name is not a shared meaning. What may
pass is a field: a value with its unit, its chapter of origin and its class, which is exactly
what a parameter is and exactly what a conclusion is not.
Appendix G. Open Problems and Restart Conditions
Open problem G.1: whether the ecological collapse under a majority mutation has a
computable threshold. Status: not started, not run. Restart condition: after obtaining
one measured record of many actors switching at once, enumerate the relation between
the collapse threshold and the parameters. [Program]
Open problem G.2: whether disclosure granularity constitutes a quantitative fourth
element by grade.
Status: not started, not run.
Restart condition: after obtaining
comparative readings of two disclosure grades, compare their ρ and T and then give a
conclusion by grade. [Program]
Where the readings live. The recomputation record of this paper has three parts. The
first is the reading book, which lists every measured item of Tables 3.1, 4.1, 4.2, 5.1 and
7.1 together with the stake readings of Sections 6.5 to 6.7, each with a key, a value, a
method and the command that produced it. The second is the enumeration transcript
of the conjunctive class, which walks d from two to six and prints the hypotheses, the
label vectors and the deduplicated count for each d. The third is the configuration sheet
template of Appendix C, with its twelve fields left blank and the three-step judgement
printed beside them. A reading that cannot be found in one of the three is not a reading
of this paper, and a number quoted without its key cannot be checked against the record.
Open problem G.3: whether cross-chain settlement breaks the non-emptiness of the
window. Status: not started, not run. Restart condition: after obtaining window readings
of cross-chain settlement, check the values of c ρ and b n∗in the cross-chain setting.
46


<!-- page 47 -->

[Program]
Three self-limitations. First, the game of the paper is two by two and the four payoffs
are illustrative rather than measured; their purpose is to give the structure (which combi-
nation is an equilibrium), not a number. Second, the lifetime theorem is an upper bound,
so the sustainability judgement is conservative: it excludes necessary non-sustainability
but does not exclude possible non-sustainability; needs a stronger lower bound, which
in turn needs a distributional assumption the paper does not give.
Third, the three
elements are a conjunction of necessary conditions, not a sufficient condition; with all
three in place one has only that (H, H) is an equilibrium and the window non-empty, not
that the substitution return is zero, not that the gap stops growing.
The position of the paper: it gives a checkable dynamical skeleton, not a diagnosis of
any real ecology. The value of a skeleton is that it can be falsified: if someone constructs
a static configuration that keeps the pass rate from rising over an infinitely long window,
Theorem 7.1 is refuted; if someone constructs a matrix with a zero stake in which (H, H)
is nevertheless an equilibrium, Theorem 6.1 is refuted. Falsifiability is the paper’s answer
to the requirement against pseudo-science.
The manner of falsification must be statable. A counterexample to Theorem 7.1 is
a static configuration with finite d, a fixed test set and a settlement channel that keeps
disclosing, yet a pass rate that does not rise over the long run; a counterexample to
Theorem 6.1 is a matrix with a zero stake and an insufficient capture probability in
which (H, H) still has no unilateral deviation. Both require concrete parameters and
cell readings. An open problem does not enter the proved or measured ledger before a
measured record is obtained.
What a configuration must report.
A configuration that claims immunity should
report three numbers and one declaration: the cost floor c/b, the adaptation bound
n∗/ρ, the stake s, and the declared upper bound on correlation κmax. The three numbers
place the rotation period inside or outside the window; the declaration fixes the price
of substitution. A sheet with the three numbers but without the declaration cannot be
judged, and a sheet with the declaration but without the three numbers cannot be located.
The gap ratio, the settlement volume and the unit price belong to the substitution ledger
rather than to the immunity ledger, and mixing the two produces an immunity claim
that cannot be falsified.
G.4 The three problems in one table. Table G.1 collects the three open problems
with their status, their restart condition and their marker. The marker is not decoration:
a row marked [Program] has produced no reading, and a reader who cites it as a result
has cited a plan.
No.
Question
Restart condition
Marker
G.1
computable threshold of
collapse under a majority
mutation
one measured record of many actors
switching at once; enumerate the
threshold against the parameters
[Program]
G.2
disclosure granularity as a
fourth element by grade
comparative readings of two grades;
compare their ρ and T, then conclude
by grade
[Program]
G.3
cross-chain settlement
against the non-emptiness
of the window
window readings of cross-chain
settlement; check c ρ against b n∗in that
setting
[Program]
Table G.1: The three open problems, their status and their markers
47


<!-- page 48 -->

G.5 What a refutation would look like in numbers, and why it is not yet
available. A refutation of Theorem 7.1 needs a configuration with finite d, a fixed test
set and a settlement channel that keeps disclosing, and a pass rate that stays below 1 −ϵ
over the long run; with ϵ = 0.10 and the order 122.06, the refuting record would be a
reading below 0.50 at 1,220.6 records, which is ten lifetimes and well past any reasonable
doubt about the order. A refutation of Theorem 6.1 needs a matrix with a zero stake
and a capture probability below the bar in which (H, H) nevertheless has no unilateral
deviation. Neither object exists in this paper, and their absence is the reason the two
theorems stand as theorems rather than as observations. The numbers are written here
so that the refutation would be recognisable if someone built one, and so that a claim of
refutation could be checked against a threshold rather than argued in prose.
G.6 Why the crossover of payoffs is not the collapse threshold. A reader may
compute from the matrix the share of lax checkers at which the honest solver’s payoff
equals the substitute’s, and take that share for a collapse threshold. It is not one, and
the reason is structural. The crossover is a comparison of two expected payoffs on a fixed
matrix; collapse is the exit of the checker, which happens when its payoff turns negative,
and the checker’s payoff depends on q and on s and not on the share of mutant solvers.
A share computed from the matrix therefore answers a question about preference and
not the question about survival, which is why the collapse threshold is registered as G.1
with no reading rather than answered in a footnote.
G.7 What the six appendices hand to a reader. The appendices are not apparatus;
they are six instruments, and the last one is worth naming them together. Appendix A
hands a vocabulary in which every name has one reading and one chapter of origin.
Appendix B hands a numerical convention under which a number carries the precision
of its class and no other. Appendix C hands a sheet of twelve fields and a three-step
judgement whose failure is locatable. Appendix D hands seven counterexamples, each
denying one claim, and the two exact identities that separate the cost floor from the
true floor. Appendix E hands the compatibility criterion th < T and the two repairs
that satisfy it. Appendix F hands the interface map of the series and the four colliding
symbols with their remedies. A reader who has the six has, in place of an opinion about
whether a line of defence is strong enough, a sheet that either passes three steps or names
the step at which it failed, and that is the only form of answer this paper claims to give.
The one sentence to keep. Of the five results, the one that survives every change
of parameter is the fifth: a line of defence is a process, not a state. The first four give
the price of running the process — what substitution costs per window, how many
records the line can bear, where the period must fall, which combination survives. If a
reader remembers only one line, it should be this one, because it is the line that changes
behaviour: it forbids the question whether the line is strong enough and replaces it with
the question whether the rotation, the recomputation and the stake are still in place.
48

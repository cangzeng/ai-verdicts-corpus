

<!-- page 1 -->

AI Verdicts K2; The Stability of the Ecology of
Recognition - Cost, Information, Dilution and the
Collapse Threshold
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
10 December 2026
Abstract
Recognition among verdicts is not a sentence but a chain: one verdict is cited
by another, reviewed, cited again; cost accumulates along the chain, information
is lost along it, the number of levels expands under external rules, and subjects
migrate towards the yield. This paper writes the chain as four computable objects,
gives one conclusion to each, and turns the four cannot substitute for one another
into a hard constraint, which is where this paper differs most from a survey of the
same kind.
First, the cost of a chain of recognition is decided by an interface matrix Λ, and
the total cost x satisfies x = (I −Λ)−1c if and only if the spectral radius ρ(Λ) < 1;
when the row sum σ(Λ) < 1 there is a more checkable bound ∥x∥∞≤∥c∥∞/(1−σ),
but the row-sum bound and the spectral bound can differ threefold, so both must
be reported.
Second, when two authorisation tables constrain each other the mutual infor-
mation is not a constant: independence gives 0 bit, complete mutual determi-
nation 1 bit, a mixture 0.278 bit; the default that the reading stays the same
after mutual authorisation does not hold. Along a chain there is also a decay law
I(A; C) ≤min{I(A; B), I(B; C)}, so more hands must mean less information, not
more.
Third, when the level set expands under an external rule at a rate of at most g
per step while the total stock of certificates is fixed, the dilution of a single level has
a time lower bound t ≥log(L/L0)/ log(1 + g); dilution and per-level encryption are
opposed costs, their crossing gives the optimal number of levels, and that number
obeys a cube-root law.
Fourth, a multi-subject ecology of verdicts has, under a mean-field assumption, a
collapse threshold θ∗= bn∗/(cm +bn∗), where θ is the fraction of mutating subjects
(renamed θ here so as not to collide with the spectral radius ρ): above it the cost
of mutation exceeds the yield of normal checking. The threshold rises in the yield
b and the checking capacity n∗, and falls in the mutation cost cm.
The four models are independent, each with its own boundary statement, and
this paper does not fuse them into one dynamics; Section 2 gives the table of
symbols and a worked misuse showing why fusion fails.
Keywords: chain of recognition; spectral radius; non-negative matrix; mutual information;
data-processing inequality; dilution; collapse threshold; mean-field model
1


<!-- page 2 -->

1
Introduction
A verdict must be usable before it must be credible, credible before it must be recheckable,
and a recheck is itself a verdict with its own recheck. Institutionally this chain is called
recognition; computationally it is a linear recursion. The convergence of the recursion is
not rhetoric: if every link must recompute the whole cost of the previous link, the cost
is unbounded as the chain grows, and recognition still holds in form while it is bankrupt
in the books.
The information side is the same. Two tables that recognise each other with different
strengths of constraint have different mutual information. The literature is clear here:
Gács and Körner show that common information can be far less than mutual information,
and Witsenhausen discusses the rate of dependent pairs; but in institutional vocabulary
such as mutual authorisation there is often a default, that if two tables recognise each
other their readings ought to agree. The default has no basis: the mutual information
can be anything from 0 to min(H(A), H(B)), decided by the joint distribution. A further
hand along the chain loses again, and the data-processing inequality gives that loss;
Section 4 writes it as a checkable decay law.
The scale side is the same again. In an ecology the number of recognisable levels
expands under external rules while the total stock of certificates is momentarily fixed, so
a single level is diluted; how fast the expansion and how far the dilution are computable.
But the reverse of dilution is per-level encryption, and the two are opposed costs, so there
is an optimal number of levels, given by a cube-root law.
The ecological side has collapse too: when the fraction of subjects that mutate strategy
crosses a threshold, the structure of checking yield reverses and the machinery of recog-
nition dissolves in the books. Threshold models of this kind have a standard pedigree in
sociology and network science; this paper borrows the form and not the conclusions.
The wiring between the four parts is where this paper is most easily misread. The
four parts share a set of symbols: ρ, c, n∗. Without a word of warning the reader will
naturally take the spectral radius of Section 3 for the mutation fraction of Section 6,
and the unit cost of Section 3 for the unit mutation cost of Section 6, and so fuse four
independent conclusions into a false unified theory. Section 2 blocks that with a table
of symbols and a worked misuse: the same symbol in different sections names different
objects, and substitution errs.
The paper is arranged as follows. Section 2 the setting and the symbols; Section 3
the cost matrix; Section 4 mutual information and the decay law; Section 5 dilution and
the optimal number of levels; Section 6 the collapse threshold; Section 7 the boundaries;
Section 8 the conclusion. Appendix A gives the numbers and the machine-check pro-
tocol, Appendix B the table of symbols and the substitution taboos, Appendix C the
counterexamples, Appendix D the criterion cards, Appendix E the rule of recomputation
and rounding, Appendix F the complete table of numbers.
2


<!-- page 3 -->

2
The Setting: Four Models, One Table of Symbols,
One Taboo
2.1
Model one: the cost of a chain of recognition
The pair (Λ, c): Λ is an n × n non-negative matrix, Λij the weight with which verdict
i depends on verdict j when it is rechecked (0 meaning no dependence); c is the cost
vector, ci the cost of rechecking verdict i itself.
Three conventions: Λ is non-negative with Λii = 0, since self-dependence has no
external anchor and only inflates the cost, which institutionally is no recheck at all; costs
are in one unit, with no currency conversion; the conclusions of this section concern this
linear model only, not any concrete practice of review.
2.2
Model two: the information of mutual authorisation
Two authorisation tables A and B take values in finite sets with a given joint distribution
P(A, B). The mutual information I(A; B) measures the strength of the constraint. All
numbers are constructed examples, not measurements. In the chain case a third table C
is added, with A →B →C a Markov chain, that is A and C conditionally independent
given B.
2.3
Model three: the expansion of the level set
The level set Lt is the number of recognisable levels at period t, and the expansion is g-
bounded: Lt+1 ≤(1+g)Lt; the total stock of certificates is fixed at M, so the certificates
per level at period t are mt = M/Lt. The whole premise of the bound is these two lines,
and note that a fixed total and a fixed per-level number cannot hold at once; this paper
takes the former, because dilution by definition is a fixed total with a growing number of
levels.
2.4
Model four: mean-field collapse
N subjects, a fraction θ of which mutates strategy; each subject has n∗checks per
period; the normal check yields b per check, the mutation costs cm per subject per period;
interaction is uniformly mixed, and network and spatial structure are ignored. Collapse
is defined by a cost-yield inequality, which differs from the everyday meaning of the word;
Section 6.1 states it in its first line.
The symbols must be fixed at once: the mutation cost of Section 6 is written cm and
not c, and the mutation fraction θ and not ρ, because c in Section 3 is a cost vector and
ρ in Section 3 is a spectral radius; the same name with different meanings is the source
of misreading, and this paper cuts it off at the symbol.
3


<!-- page 4 -->

Symbol
Section
Meaning
Unit
Λ
3
dependence weight matrix, non-negative, zero diagonal
dimensionless
ρ(Λ)
3
spectral radius of Λ
dimensionless
σ(Λ)
3
largest row sum of Λ
dimensionless
c
3
cost vector, cost of one recheck
hours per verdict
x
3
total cost vector
hours per verdict
I(A; B)
4
mutual information
bit
Lt
5
number of levels at period t
levels
M
5
total stock of certificates, fixed
certificates
mt
5
certificates per level, M/Lt
certificates per level
θ
6
fraction of mutating subjects
dimensionless
n∗
6
checking capacity per subject per period
checks per period
b
6
normal yield per check
yuan per check
cm
6
mutation cost per subject per period
yuan per subject per
period
Table 2.1: The table of symbols: four models, one set of names, four meanings
2.5
A taboo: forced substitution errs
Mixing the symbols of the four sections yields a formula that looks deep and is a disaster
of dimensions. Take three concrete misuses.
Misuse one: taking the spectral radius ρ(Λ) = 0.5 of Section 3, the reading of Ex-
ample 3.3, for the mutation fraction θ of Section 6, and substituting into θ > θ∗=
bn∗/(cm + bn∗). At b = 1, n∗= 10, cm = 2 the threshold is 0.833, and then 0.5 < 0.833
reads the ecology is healthy. The conclusion is meaningless: 0.5 is a spectral radius, not
a fraction of subjects; equating the two reads the rate at which cost is amplified as the
share of mutating subjects.
Misuse two: taking cm = 2 of Section 6, in yuan per subject per period, for ci of
Section 3, in hours per verdict, and substituting into x = (I −Λ)−1c. At Λ =
 
0
1/2
1/2
0
!
this gives x = (2, 2), and one then claims the recheck of each verdict costs two hours.
The number looks plausible and fuses the cost of a mutating subject with the cost of
rechecking one verdict, two quantities of different unit, different subject and different
point in time.
Misuse three: multiplying M of Section 5, in certificates, by c of Section 3, in hours
per verdict, and claiming a total cost. The product is certificates times hours per verdict,
which happens to be hours, but its meaning is as if every verdict were charged the
single-verdict cost, which Section 3 exists to deny: cost accumulates along the chain of
dependence, it is not spread evenly over the number of verdicts. The product is therefore
an estimate that ignores dependence.
The three misuses share one form: the symbol is right, the dimensions are sometimes
accidentally right, and the level of the object is wrong. This paper therefore writes do
not fuse into one dynamics as a taboo rather than a gesture of modesty.
Taboo. Any substitution across sections must first check three things, symbol, unit and
level of object; if one of the three fails, the substitution is void.
The taboo is expanded in Appendix B into a table listing which two symbols must
not be exchanged and why. It is also the line between this paper and a survey: a survey
may lay four parts side by side without a word, and this paper must speak, because each
of its four parts gives a closed form, and a closed form wrongly substituted produces a
number that looks exact and is wrong.
4


<!-- page 5 -->

2.6
The four models side by side
The four models share no dynamics but share a set of parameter names. So that the
reader does not substitute across sections, the comparison is laid out first.
Model
Object
Main
quantity
Load-bearing
Key parameters
Failure
one, cost
chain of
recognition
total cost x
3.1, 3.5, 3.7
ρ(Λ), σ(Λ)
ρ ≥1,
row-stochastic
two, information
two authorisation
tables
mutual
information I
4.2, 4.6
joint distribution,
chain length
distribution
unknown
three, dilution
level set
certificates per
level m
5.2, 5.4
g, M, cL, k
M not fixed
four, collapse
multi-subject
ecology
threshold θ∗
6.1, 6.4
b, n∗, cm
mean field fails
Table 2.2: The four models: what each computes, what decides it, and when it fails
The reading of the six columns: the third is the number the model computes, the fifth
is what decides that number, and the sixth is when the model does not hold. The third
columns of the four rows differ (cost, bits, certificates, fraction) and cannot be exchanged;
the sixth differ (convergence, sample, stock, structure) and cannot defend one another.
The table also explains a common confusion: all four models can be called stability,
but stable means convergent, preserved, undiluted and uncollapsed in the four places.
The four failure mechanisms differ, so no single index of stability may cover them.
2.7
Two levels of object: ledger and ecology
The four models fall into two levels: models one to three handle one ledger, one table,
one level set, and belong to the ledger level; model four handles a population of subjects
and belongs to the ecological level.
The difference between the levels is not size but the kind of quantity: a ledger-level
quantity is an intensity (hours, bits, certificates), an ecological-level quantity is a fraction
(θ). Intensities add, fractions do not: two ledgers together add their costs, two ecologies
together need a weighted fraction, and the weighted fraction does not add.
One immediate consequence: the ledger level can be checked verdict by verdict, the
ecological level cannot be checked subject by subject. Model four can therefore give a
threshold only, not the checkability of an individual. Taking θ∗of model four for the
standard of one subject is using a fraction as an intensity, the first misuse of Section 2.6.
Level
Object
Kind of
quantity
Typical use
ledger
one ledger, one table, one level set
intensity
rechecking a single verdict or table
ecology
a population of subjects
fraction
judging whether the whole enters the
collapse region
Table 2.3: The two levels of object and the kind of quantity at each
The can of the second and third rows is the point of this subsection: the ledger level
reaches every single item, the ecology level reaches only the aggregate. A demand that
every subject be checkable is a ledger-level task and cannot be met by an ecological
threshold.
5


<!-- page 6 -->

3
The Cost Matrix of a Chain of Recognition
3.1
The total-cost equation and convergence
Definition 3.1 (Total cost). The total cost vector x satisfies x = c+Λx, that is, the total
cost of verdict i equals its own cost plus the costs of the verdicts it depends on, weighted.
One sentence on the meaning: it is not cost addition but cost propagated along
dependence. Each row of Λ is a table of whom that verdict trusts, so the i-th line of x
is my own cost plus the cost of each verdict I trust, discounted to me by its weight. The
direction of the discount runs from the trusted to the trusting, so the longer the chain
the more times the cost at the front is counted again, and that recounting is exactly the
source of amplification.
Theorem 3.2 (Convergence and closed form). If the spectral radius ρ(Λ) < 1 then I −Λ
is invertible, x = (I −Λ)−1c = P
k≥0 Λkc, and ∥x∥≤∥c∥/(1 −ρ(Λ)); if ρ(Λ) ≥1 the
solution does not exist or the cost is unbounded.
Proof. For ρ(Λ) < 1 the Neumann series P Λk converges absolutely, I −Λ is invertible
with that series as inverse, and the bound follows from ∥Λk∥≤∥Λ∥k. For ρ ≥1 there
is an eigenvalue of modulus at least one and the series diverges; if Λ has a non-negative
eigenvector the cost diverges geometrically along it.
This is a direct application of standard matrix analysis; the contribution here is
only the translation into a checkable criterion for a chain of verdicts. The point of the
translation is that ρ(Λ) is not an abstract number but the factor by which cost is amplified
at each hand: ρ = 0.5 means doubling per hand, since 1/(1 −0.5) = 2; ρ = 0.9 means
tenfold; ρ →1 means unbounded.
3.2
The row-sum bound: an easier surrogate
Corollary 3.3 (Row-sum bound). If the row sum σ = maxi
P
j Λij < 1 then ∥x∥∞≤
∥c∥∞/(1 −σ).
Proof. In the infinity norm ∥Λx∥∞≤σ∥x∥∞, so ∥x∥∞≤∥c∥∞+σ∥x∥∞, and transposition
gives the bound.
The row sum is easier to check than the spectral radius: add each row by hand, with
no eigenvalues. But the ease is paid for in slack, and the gap can be threefold, which
must be reported or the reader will take the row-sum bound for the true bound.
Example 3.4. Take Λ =
 
0.4
0.4
0
0.4
!
. The spectral radius is ρ = 0.4, upper triangular
with the diagonal as eigenvalues, so the spectral bound gives ∥x∥≤∥c∥/(1 −0.4) =
1.667∥c∥; the row sums are 0.8 and 0.4, so σ = 0.8 and the row-sum bound gives 5∥c∥.
The two differ threefold.
6


<!-- page 7 -->

Λ
ρ(Λ)
σ(Λ)
Spectral
bound
Row-sum
bound
Ratio

0.4
0.4
0
0.4

0.4
0.8
1.667
5.000
3.00

0
0.5
0.5
0

0.5
0.5
2.000
2.000
1.00

0.9
0
0
0.9

0.9
0.9
10.00
10.00
1.00
Table 3.1: The spectral bound and the row-sum bound, and when the row sum is tight
The three rows show that the row-sum bound is tight when the row sum equals the
spectral radius (second and third rows) and loose when the row sum far exceeds it (first
row). The looseness comes from two dependence directions cancelling: verdict 0 depends
on verdict 1, and verdict 1 depends only on itself, so cost is not amplified along two routes
at once, while the row sum adds both routes.
3.3
A two-node example
Example 3.5. Take Λ =
 
0
1/2
1/2
0
!
and c = (1, 1). Then ρ(Λ) = 1/2, (I −Λ)−1 =
1
1−1/4
 
1
1/2
1/2
1
!
=
 
4/3
2/3
2/3
4/3
!
, both row sums are 2, and x = (2, 2).
Two verdicts each depend on the other by half, and each total cost is twice its own;
the 2 is the row-sum version of 1/(1 −1/2), and also the product of 1/(1 −1/4) and the
row sum 2. If the weights are raised to full, Λij = 1, then ρ = 1 and no solution exists:
full mutual recognition is, in the books, mutual non-recognition, and neither side can
produce a cost.
The last sentence deserves unpacking, since it is the most counter-intuitive of the
paper: full mutual recognition is not the strongest trust but the most expensive idling.
The equation x = c + Λx with Λ all ones becomes xi = ci + P
j xj, and substitution gives
0 = P cj, which has no solution unless all costs vanish. The institutional reading: if every
verdict must recheck the cost of all the others, no cost can be determined, because each
is waiting for the others to be determined first.
3.4
The geometric accumulation along a chain
Proposition 3.6 (Geometric accumulation). If Λ is a chain of length m with Λi,i−1 = w
and zeros elsewhere, then ρ(Λ) = 0 and xi = Pi−1
k=0 wkci−k.
Proof. Λ is strictly triangular and nilpotent, Λm = 0, so the series truncates at term m;
expanding term by term gives the formula.
The reading is direct: the cost of a chain does not depend on how long the chain is
but on the discount w at each link. At w = 0.9 the tenth link contributes 0.99 ≈0.387
and the twentieth 0.135. The danger of a long chain is not length but w near one.
Reading 3.7 (Four tail values). At single-link discounts w and k-th link contribution
wk−1, the ten-link total is (1 −w10)/(1 −w):
w = 0.5 : 1.998,
limit 2.000;
w = 0.9 : 6.513,
limit 10.00;
w = 0.99 : 9.562,
limit 100.0;
w = 0.999 : 9.956,
limit 1000.
7


<!-- page 8 -->

At w = 0.5 the chain is over by the tenth link, twice the single-link cost and no further
growth; at w = 0.99 the ten-link total is 9.562 and still approaching the hundredfold limit.
The same ten-link structure differs fivefold in cost, all of it in w. That is where the claim
longer chains are dearer is true and where it is false: length gives only the ceiling m, and
w decides the landing.
The fourth line needs a word: at w = 0.999 the ten-link total is 9.956, seemingly
close to 9.562, but the limit is 1000, so ten links are far from the ceiling. Looking at the
ten-link total is therefore unreliable in itself; one must look at whether the product of w
and length approaches 1/(1 −w).
3.5
Iteration: how many steps before stopping
In practice one does not invert but iterates xk+1 = c + Λxk, whose rate is given by the
spectral radius:
∥xk −x∗∥≤ρ(Λ)k∥x0 −x∗∥.
At Λ =
 
0
1/2
1/2
0
!
, ρ = 0.5, x0 = 0, the error decays as 0.5k: at k = 5, 0.0313; at k = 10,
0.000977; at k = 20, 9.54 × 10−7. If ρ = 0.9 the twentieth step is only 0.920 = 0.1216, far
from enough; to reach 10−6 one needs k ≥ln(10−6)/ ln(0.9) = 131.
ρ
Steps to 10−6
0.5
20
0.9
131
0.99
1375
Table 3.2: The number of iterations needed for a given precision
The table bounds how long the iteration must run: steps ≈ln ε/ ln ρ. It also shows
that the closer ρ is to one the slower the iteration, and ρ near one is exactly the case of
a chain that is almost fully mutual, so a ledger of almost full mutual recognition is not
only close to unsolvable but close to uncomputable.
3.6
Row-stochastic: a critical form
Definition 3.8 (Row-stochastic). Λ is row-stochastic if every row is non-negative and
sums to one.
Proposition 3.9. A row-stochastic and irreducible Λ has ρ(Λ) = 1, so the total-cost
equation has either no non-negative solution or no unique one; any reading of a total cost
then depends on the initial value or on the order of truncation.
Proof. A row-stochastic matrix has the all-ones right eigenvector for eigenvalue 1, so
ρ ≥1; and the spectral radius of a non-negative matrix does not exceed the largest row
sum, so ρ ≤1; hence ρ = 1. At ρ = 1 the matrix I −Λ is singular, and the equation has
no solution or many.
Example 3.10. Take Λ =
 
0
1
1
0
!
, c = (1, 1). The equation gives x1 = 1 + x2 and
x2 = 1 + x1, whose difference is 0 = 2: no solution. The same Λ with c = (1, −1) gives
x1 −x2 = 1 and x2 −x1 = −1, the same equation twice, so the solution set is a line and
is not unique.
8


<!-- page 9 -->

The institutional meaning: full mutual recognition, row-stochastic, is not the most
stable but the least computable. Any ledger that claims all our verdicts fully recognise
one another has no total cost in mathematics; if it reports a number, that number comes
from some truncation or some initial value, not from the equation.
3.7
A three-node example
Two nodes cannot show the seam between bound and truth; three can. Take
Λ =



0
0.3
0.2
0.2
0
0.4
0.1
0.1
0


,
c = (1, 2, 1).
The row sums are 0.5, 0.6, 0.2, so σ(Λ) = 0.6; the eigenvalues are 0.4 and a complex pair
of modulus 0.4, so ρ(Λ) = 0.4. Solving,
x = (2.2222, 3.0556, 1.5278),
∥x −c −Λx∥∞= 6.7 × 10−16.
The two bounds: the spectral bound gives ∥x∥∞≤∥c∥∞/(1 −0.4) = 3.333, the row-
sum bound ∥c∥∞/(1 −0.6) = 5.000. The true largest component, 3.0556, lies between
them, 8.3% below the spectral bound and 38.9% below the row-sum bound. That is the
concrete form of both bounds must be reported: one is tight at 3.333, one is twice as
loose at 5.000, and the truth is in between.
The condition number cond(I −Λ) = 2.244 says the equation is insensitive to pertur-
bation of c: a one per cent change in c moves x by at most 2.2 per cent. Starting from
zero, seventeen iterations reach 10−6, close to the theoretical twenty for ρ = 0.4.
Together: when σ and ρ separate, 0.6 and 0.4, which bound is reported is not a matter
of format but of quantity, since the loose bound is fifty per cent above the tight one for
the same ledger. That is why one bound alone is not allowed.
3.8
The interface between cost and yield
The collapse threshold of Section 6 uses the yield per check b and the mutation cost per
subject cm. The cost x here is the rechecking hours per certificate, and the two must be
matched through a conversion.
Let the cost of one verdict per period be xi, the checks per period n∗, and the yield
per check b; then the relative price of checking is
r = max
i
xi/(bn∗).
For r < 1 checking pays, for r > 1 it does not. With the example of Section 3.8, b = 1,
n∗= 10: r = 3.0556/10 = 0.3056, so the cost is about three tenths of the yield and
checking still pays. If the checks fall to two, r = 1.528 and checking no longer pays. Note
that does not pay here is not collapse: the former is the economics of a single verdict,
the latter the fraction threshold of the whole ecology.
n∗
r
Judgement
10
0.306
pays
5
0.611
pays, with little margin
2
1.528
does not pay
1
3.056
clearly does not pay
Table 3.3: The relative price of checking against the checking capacity
9


<!-- page 10 -->

The table joins the ledger level to the ecological level: x decides whether one verdict
should be checked, θ∗whether the whole ecology collapses. Both use b and n∗, one per
verdict and one per subject, at different levels, and x must not be taken for cm.
3.9
The dependence matrix is itself estimated
So far Λ has been given. Real ledgers have it filled by people, with errors, and the errors
enter the bound directly.
Let the true ρ(Λ) = 0.4, as in Section 3.8, and let the estimate ˆρ carry a deviation of
±0.05. The bound 1/(1 −ˆρ) moves: at ˆρ = 0.35 the bound 2/(1 −0.35) = 3.077 is 7.7%
below the true 3.333 and too tight; at 0.40 it is 3.333 and correct; at 0.45 it is 3.636, 9.1%
above and conservative. Low estimates make the bound too tight and are dangerous,
high estimates make it conservative and safe but distorted.
More dangerous is the convergence verdict: if the true ρ = 1.02, divergent, and the es-
timate is 0.98, the report says convergent while the iteration diverges; and symmetrically
for 0.98 estimated as 1.02.
True ρ
Estimate
Report
Actual
0.98
0.98
convergent
convergent
1.02
0.98
convergent
divergent, wrong
0.98
1.02
divergent
convergent, wrong
1.02
1.02
divergent
divergent
Table 3.4: The convergence verdict under an estimate, and the two ways it errs
Two of the four rows are wrong, in opposite directions. The convergence verdict must
therefore not report a single ˆρ but an interval [ˆρ−ε, ˆρ+ε], and when the interval straddles
one it must say undetermined. This requirement is isomorphic to the three-valuing of
Verdict A2: not convergent or divergent, but convergent, divergent or undetermined.
On the condition number: at Section 3.8 it is 2.244; if ρ rises from 0.4 to 0.9 the
condition number rises to the order of 1/(1 −0.9) = 10, and a one per cent error in c
becomes ten per cent in x. That amplification is the true sensitivity of the ledger level
and must be reported, or the credibility of the number 3.06 cannot be judged.
3.10
Why the cost model cannot replace the information
model
One may say that since the cost model has already priced dependence, the information
model is superfluous. Two numbers block that road.
Counterexample one, high cost and low information: Λ =
 
0
0.5
0.5
0
!
, c = (1, 1), total
cost 2, mutual recognition doubling the cost; but if the joint distribution is independent,
four cells at 1/4, the mutual information is 0. Cost doubled and information zero hold
at once.
Counterexample two, low cost and high information: Λ =
 
0
0.1
0.1
0
!
, c = (1, 1), total
cost about 1.111, only 11% higher; but if the two tables are perfectly correlated, half on
the diagonal, the mutual information is 1 bit, at the ceiling. Cost up eleven per cent and
information full hold at once.
10


<!-- page 11 -->

Case
Total cost
Mutual
information
Note
high cost, low information
2.000
0
dear recognition, no relation
low cost, high information
1.111
1.000
cheap recognition, full determination
Table 3.5: Cost and information are independent quantities
Cost and information are independent: neither a high value of one implies a high
value of the other, nor a low implies a low. Their only common point is that both rise
with dependence, but at entirely different rates and ceilings: cost diverges as 1/(1 −ρ),
information is capped by min(H).
One institutional consequence: raising the price cannot approach the information
ceiling, since cost rises without bound while information has a hard cap. We spent a
great deal on mutual recognition therefore does not imply our informational constraint
is strong; the former may be said, the latter must come from the joint distribution.
Quantity
Ceiling
Trend with
dependence
Unbounded
cost
none, diverges as ρ →1
as 1/(1 −ρ)
yes
mutual
information
min(H(A), H(B))
approaches the ceiling
no
Table 3.6: One quantity has a hard ceiling and the other has none
3.11
Three topologies
A chain is not the only shape. Three common topologies give very different costs, one
example each.
Linear chain of n points with weight w: cost accumulates as 1/(1−w), and at n points
is P
j wjc = c(1−wn)/(1−w). At c = 1, w = 0.5, n = 5: x = 1×(1−0.03125)/(1−0.5) =
1.9375.
Ring of n points, each depending on the previous with weight w: the symmetric
solution is x = c/(1 −w), and at c = 1, w = 0.5: x = 2.000. The gap is 0.0625, the ring
3.2% dearer than the chain of the same weight, because the ring has no starting point
and every verdict carries a full turn.
Star with one centre and k leaves: the leaves do not depend on the centre, their rows
are zero, and the centre depends on the leaves with weights wi, so ρ(Λ) = 0, the matrix
is nilpotent, and
xcentre = ccentre +
X
i
wici,
xleaf = cleaf.
At ccentre = 10, five leaves each ci = 1, wi = 0.2: xcentre = 10 + 5 × 0.2 × 1 = 11.000. The
star is dear at the centre and cheap at the leaves, and its total cost does not involve ρ at
all, since the matrix is nilpotent; unlike the chain and the ring, whose cost is governed
by ρ, the star is governed by the absolute cost of the centre.
Topology
Parameters
Total cost
Governed by
linear chain, n = 5
w = 0.5, c = 1
1.9375
ρ = 0.5
ring, n = 5
w = 0.5, c = 1
2.000
ρ = 0.5
star
ccentre = 10, five leaves w = 0.2
11.000
absolute cost of the centre
Table 3.7: Three topologies and what governs their cost
11


<!-- page 12 -->

At equal weights the chain is cheapest, the ring slightly dearer, and the star an order
dearer. Topology is therefore not a matter of drawing: it decides whether cost is governed
by ρ or by the absolute magnitude at one point. That shows up directly in the criterion
r of Section 3.9: for the star the centre has r = 11/(1 × 10) = 1.1 > 1 and checking does
not pay, while for the chain r = 0.194, far below one.
1
2
3
4
5
6
7
8
9
10
2
4
6
8
10
limit 1/(1 −w) = 2
limit 10
w = 0.5
w = 0.9
w = 0.99
w = 0.999
Figure 3.1: The cumulative cost of a chain of ten links at four discounts, with the two limits in
dashed lines. The same ten links cost between 1.998 and 9.950, and the limits between 2 and
1000: the discount w, not the length, decides the landing (Reading 3.5).
4
Mutual Information under Mutual Authorisation
4.1
The value of mutual information and its condition
Definition 4.1 (Mutual authorisation). Two authorisation tables A and B take values
in finite sets with a given joint distribution P(A, B). They are said to constrain each
other if, given one, the feasible set of the other is a proper subset of its full range. The
mutual information I(A; B) measures the strength of that constraint.
Theorem 4.2 (Value and condition). Always 0 ≤I(A; B) ≤min(H(A), H(B)). The left
equality holds if and only if A and B are independent; the right if and only if, given one,
the other is almost surely determined, that is H(A | B) = 0 or H(B | A) = 0 for finite
sets.
Proof. Non-negativity and the upper bound are standard; the equality conditions read
off I = H(A) −H(A | B): I = 0 is H(A | B) = H(A), independence, and I = H(A) is
H(A | B) = 0.
The theorem is useful not for computing but for blocking. It separates the institutional
word mutual recognition from the quantity large mutual information: mutual recognition
says only that a constraint exists, not how strong it is; the strength is decided by the joint
distribution and can take any value from zero to the ceiling. The sentence we recognise
each other, so our readings should agree has no mathematical counterpart.
12


<!-- page 13 -->

4.2
Three readings
Proposition 4.3 (The reading is not a constant). Three binary constructed instances
give mutual information 0, 1 and 0.278 bit.
Instance one, independent: four cells at 0.25, marginals 0.5, I = 0. Instance two, fully
determined: two diagonal cells at 0.5, the rest zero, I = 1. Instance three, mixed: four
cells 0.4, 0.4, 0.1, 0.1, marginals 0.5.
The third line can be summed term by term: I = P p log2(p/(pApB)) with pApB = 0.25
in all four cells, so
I = 2 × 0.4 log2(0.4/0.25) + 2 × 0.1 log2(0.1/0.25)
= 0.8 × 0.6781 + 0.2 × (−1.3219) = 0.5425 −0.2644 = 0.2781.
The three differ only in the shape of the joint distribution, not in whether they recognise
each other: all three may be called mutual authorisation, and the reading runs from 0
to 1. To assert a constant reading on the ground of mutual authorisation is to take a
property of a distribution for a property of an institution.
4.3
The price of the constraint: a compression lower bound
Corollary 4.4 (The price of mutual constraint). If the two tables constrain each other
then H(A) ≥I(A; B), so the compression rate of storing one table and rebuilding the
other by rule cannot be below I/H(A).
Proof. I = H(A) −H(A | B) with H(A | B) ≥0 gives I ≤H(A); rebuilding needs at
least I of extra information, so the lower bound on the compression rate is I/H(A).
This is the real storage price of mutual authorisation: the stronger the constraint, the
less worthwhile independent compression. Instance three has I/H(A) = 0.2781, meaning
that not storing B costs at least 27.8% extra information to rebuild it; instance two gives
100%, nothing can be saved.
Instance
I
H(A)
I/H(A)
Savable
independent
0
1
0
100%
fully determined
1
1
1
0%
mixed
0.278
1
0.278
72.2%
Table 4.1: The compression lower bound implied by mutual constraint
4.4
The same identity on three-valued tables
Reading 4.5. Widen the range to three values: a table with 1/3 on each diagonal cell
gives I = log2 3 ≈1.585 bit, exactly the ceiling H(A) = log2 3; a table with 0.3 on each
diagonal and 0.1/6 on the other six cells gives I ≈1.016 bit; nine uniform cells give
I = 0.
The first line checks out: diagonal 1/3 means B = A, so I = H(A) = log2 3 ≈1.585,
the ceiling. The second line is summed the same way: the three cells at 0.3 contribute
3 × 0.3 log2(0.3/0.1111) = 0.9 × 1.4328 = 1.2895; the six cells at 0.0167 contribute 6 ×
0.0167 log2(0.0167/0.1111) = 0.1 × (−2.737) = −0.2737; the total is 1.0158 ≈1.016.
13


<!-- page 14 -->

The arithmetic trap deserves a word, since it is the commonest error on this page:
taking diagonal 0.3 for marginal 0.3 makes the row sum 0.3 + 6 × 0.0167 = 0.4, not
one. The correct construction fixes the row sum first and then shares it out, which gives
marginals 1/3 and H(A) = log2 3. Whenever a mutual-information reading contradicts
its ceiling, an unnormalised marginal is almost always the cause; counterexample C2 of
Appendix C carries the entry.
4.5
The decay law along a chain
Theorem 4.6 (Data-processing inequality). If A →B →C is a Markov chain, that is
A and C are conditionally independent given B, then
I(A; C) ≤min{I(A; B), I(B; C)}.
Proof. This is the direct form of the data-processing inequality: along a Markov chain
the mutual information does not increase, so I(A; C) ≤I(A; B) and I(A; C) ≤I(B; C)
hold together, and the smaller is the bound.
The institutional meaning is strong: retelling cannot raise the amount of information,
only preserve or lose it.
Reconfirming once, passing it on once, copying it once are
all non-increasing in information; what they can do is reduce loss, for instance reduce
mis-copying, and what they cannot do is raise the ceiling.
Reading 4.7. Let each hand preserve a fraction α, that is I(A; B) = αH(A) and
I(B; C) = αH(B) with H(B) = I(A; B), B fully decided by A: one hand 0.8H(A),
two hands ≤0.64H(A), three ≤0.512H(A), five ≤0.328H(A).
The four lines are geometric decay at α = 0.8: after five hands at most thirty-two per
cent of the original survives. If a verdict must pass five retellings before reaching its final
user, the user holds at most 32.8% of the original, however faithful each hand.
This reading and the cost reading of Section 3 are two sides of one fact: cost is
amplified along the chain as 1/(1 −w), information decays as αk. Both say the chain is
a structure with a price, not a neutral channel. That is also why this paper keeps chain
and ecology apart: quantities on a chain are multiplicative, quantities on an ecology are
additive, the threshold of Section 6, and the two structures cannot be exchanged.
4.6
The estimation error of the readings
All readings above are computed from a known joint distribution. If the distribution
must be estimated from a sample the reading is biased, and the bias points upward: with
finite samples the estimated mutual information always exceeds the true one.
Proposition 4.8 (The order of the bias). For a joint table of size |A| × |B| estimated
from n samples, the first-order bias is about
bias ≈(|A||B| −1)/(2n ln 2).
The reasoning follows the Miller–Madow correction: the bias is proportional to the
number of degrees of freedom and inversely to the sample size, with a coefficient fixed by
the base of the logarithm. Only the order is cited here, not a rigorous derivation.
14


<!-- page 15 -->

Reading 4.9. Binary 2 × 2 table: at n = 10 the bias is 3/(2 × 10 × 0.6931) = 0.2164; at
n = 100, 0.0216; at n = 1000, 0.0022. Three-valued 3 × 3 table: 0.5771, 0.0577, 0.0058
at the same sample sizes.
More cells and fewer samples give a larger bias. Taking the 0.278 of Section 4.3, at
n = 100 the estimate is about 0.300, 7.8% high, and at n = 10 about 0.494, 78% high,
which has lost its meaning, since the gap to the fully determined 1.0 is half eaten by
noise.
A report of mutual information must therefore give n as well. A bare 0.278 can come
from a million samples or from ten, and is unrecomputable.
Table
n
Bias
Estimate against truth 0.278
2 × 2
10
0.2164
about 0.494
2 × 2
100
0.0216
about 0.300
2 × 2
1000
0.0022
about 0.280
3 × 3
100
0.0577
no counterpart, different table
Table 4.2: The bias of the estimated mutual information
The fourth row is marked no counterpart to prevent misreading: the bias of a 3 × 3
table cannot be carried over to the true value of a 2×2 table, different dimension meaning
different degrees of freedom.
4.7
A negative corollary
Putting the decay law of Section 4.5 beside the bias of Section 4.6 gives a negative
conclusion.
Proposition 4.10 (More checking does not raise the reading). If checking is retelling
along a chain, adding hands can only lower the reading (Theorem 4.6); if checking
is repeated sampling of the same distribution, adding samples can only lower the bias
(Proposition 4.8), and never raises the truth.
So check a few more times to raise the reading fails in both senses: it either reduces
loss along a chain or reduces bias in repeated sampling, and neither changes the truth.
The truth is decided by the joint distribution alone.
The use of the corollary is to block a common argument that takes our five checks
for evidence of a higher reading. What five checks achieve is a fifth of the bias, not five
times the truth.
4.8
Pairwise zero does not mean independent
All readings so far are pairwise: I(A; B) involves two variables only. With three or more,
that quantity is not enough.
Proposition 4.11 (The XOR construction). Let X and Y be independent identically
distributed binary variables, half each, and let Z = X ⊕Y . Then all three pairwise mutual
informations vanish, I(X; Y ) = I(X; Z) = I(Y ; Z) = 0, while the joint distribution is not
uniform: of the eight cells only four are non-zero, each 1/4, so H(X, Y, Z) = log2 4 = 2
bit, one bit less than the sum of three bits.
15


<!-- page 16 -->

Proof. Every pair has a four-cell marginal at 1/4, the same as independence, so the
pairwise mutual informations vanish. The joint has four non-zero cells at 1/4 because Z
is fully decided by X and Y , Z = X ⊕Y , so given (X, Y ) there is no freedom in Z and
H = H(X, Y ) = 2 bit.
The total correlation is
TC = H(X) + H(Y ) + H(Z) −H(X, Y, Z) = 1 + 1 + 1 −2 = 1 bit,
so pairwise zero with one bit of overall dependence is possible. That bit is hidden in the
third order: given Z,
I(X; Y | Z) = H(X | Z) + H(Y | Z) −H(X, Y | Z) = 0.5 + 0.5 −0 = 1 bit.
Quantity
Reading
Meaning
I(X; Y )
0
no pairwise dependence
I(X; Z), I(Y ; Z)
0, 0
no pairwise dependence
TC
1 bit
overall dependence
I(X; Y | Z)
1 bit
dependence appears given the third variable
Table 4.3: The XOR construction: pairwise zero, total one bit
The table is the paper’s most direct warning about the word mutual authorisation:
two tables being independent, pairwise zero, does not mean the whole they sit in has no
structure. If three tables form an XOR relation, no pair shows dependence and only the
three together do.
The contrast with the cost model of Section 3 is instructive: cost dependence is edge
by edge, one entry of Λ per edge, while information dependence can be point by point,
one probability per cell. Edge-wise dependence adds; point-wise dependence need not
decompose into edges, and XOR is the counterexample. So the road of representing all
dependence by a graph does not run through the information layer.
5
Dilution under the Expansion of the Level Set
5.1
The model and dilution
The definition must first block a contradiction: a fixed number per level and a fixed total
cannot hold at once. If the levels Lt grow while m stays fixed, the total M = mLt grows;
if the total is fixed, mt = M/Lt must fall. Dilution is the latter, so this paper fixes the
total.
Definition 5.1 (Dilution). At period t the number of levels is Lt and the total stock M
is fixed, so the certificates per level are mt = M/Lt; the dilution factor is Lt/L0 and the
fall of a single level is 1 −L0/Lt.
Proposition 5.2 (A time lower bound for dilution). Under g-bounded expansion, Lt+1 ≤
(1 + g)Lt, growing from L0 to L takes at least
t ≥log(L/L0)/ log(1 + g)
periods, and at period t a single level holds mt = M/Lt.
16


<!-- page 17 -->

Proof. Multiplying period by period gives Lt ≤L0(1+g)t; solving Lt ≥L gives t. Dilution
spreads over the same factor.
Reading 5.3. At L0 = 10, g = 0.1, L = 100, M = 1000: tmin = log 10/ log 1.1 = 24.16,
so 25 periods; 1.124 = 9.8497, short of ten, 1.125 = 10.8347, past it; at the end of period
24, L = 98.5 and m = 10.15; at the end of period 25, L = 108.3 and m = 9.23.
From ten levels to a hundred at ten per cent a year takes twenty-five periods, and
a single level is diluted from a hundred certificates to about 9.2, less than a tenth per
level. That less than a tenth is the whole of dilution: ten times the levels, a tenth of the
evidence per level, and the total unchanged.
The arithmetic checks: L0 = 10, M = 1000, so m0 = 100; at L = 100, m = 10; at
L = 108.3, m = 9.23, all by M/L.
5.2
The reverse of dilution: the cost of per-level encryption
Dilution is not the only choice. The other road is to encrypt as the levels expand, raising
M so that mt does not fall. Encryption has a cost, and the cost grows linearly in the
number of levels,
C1(L) = cL · L,
with cL the fixed overhead of one level, a header, an index and an audit each. If one does
not encrypt and lets dilution run, the certificates per level fall and the risk of missing a
check rises; let the management cost of one level grow with the square of the certificates
it holds, since indexing, deduplication and cross-checking grow quadratically,
C2(L) = k · (M/L)2.
The total price is their sum,
J(L) = cLL + k(M/L)2.
5.3
The optimal number of levels: a cube-root law
Theorem 5.4 (Optimal number of levels). J(L) has a unique minimum on L > 0 at
L∗= (2kM 2/cL)1/3,
and J(L∗) = cLL∗+ kM 2/L∗2.
Proof. Differentiating, J′(L) = cL −2kM 2L−3, whose zero gives L3 = 2kM 2/cL. The
second derivative 6kM 2L−4 > 0, so it is a minimum; the derivative is monotone, so it is
unique.
Reading 5.5. At cL = 1, k = 1, M = 1000: L∗= (2 × 106)1/3 = 125.99, so 126;
J(126) = 126 + 63.0 = 189.0; J(100) = 100 + 100 = 200; J(160) = 160 + 39.1 = 199.1.
The optimum sits near 126 levels at a price of about 189; moving to 100 or 160 raises
the price to 199 or 200, about 5.5% more. The gap is small, so the optimum is a flat
bottom: between 100 and 160 the price is much the same. That matters institutionally:
there is no need to chase 126, only to avoid the extremes, 50 levels at J = 50+400 = 450
or 300 at J = 300 + 11 = 311.
17


<!-- page 18 -->

L
J(L)
Against the optimum
50
450.0
+138%
100
200.0
+5.8%
126
189.0
optimum
160
199.1
+5.3%
300
311.0
+64.6%
Table 5.1: The flat bottom and the steep ends of the cost curve
The table draws both the flat bottom and the steep ends: flat in the middle, steep at
both. Institutionally the tolerance of the number of levels is wide, but a move to either
end raises the price cubically, as 1/L2 at the left and as L at the right.
5.4
The relation to the expansion rate
J(L) says how many levels there ought to be, Proposition 5.2 how long reaching L takes.
The joint is g: a small g takes long to reach L∗and dilutes all the way; a large g reaches
it quickly but dilutes fast, and the certificates per level may fall below usable during the
transition.
Let the lowest certificates per level in the transition be mmin = M/(L0(1 + g)), at the
end of the first period, and require it not below a usable threshold mreq; then
g ≤M/(L0mreq) −1.
At M = 1000, L0 = 10, mreq = 50 this gives g ≤1.0, that is 100%, very loose, so an
unusable transition does not occur at reasonable parameters. But at mreq = 90 it gives
g ≤0.111, that is 11.1%, close to the g = 0.1 of Section 5.2, and then ten per cent a year
sits exactly on the bound and any acceleration takes the first period below 90.
The reading bounds the expansion rate as well as the time: the time lower bound says
at least how long, the rate bound says at most how fast.
5.5
The cumulative reading of dilution
Dilution is not one event but accumulates period by period.
At L0 = 10, g = 0.1,
M = 1000:
t
Lt
mt = M/Lt
Against 100
0
10.00
100.00
100%
5
16.11
62.09
62.1%
10
25.94
38.55
38.6%
15
41.77
23.94
23.9%
20
67.27
14.86
14.9%
25
108.35
9.23
9.2%
Table 5.2: Cumulative dilution at ten per cent a year
Two readings. The half-life reading: m halves to 50 at about t = 7, since 1.17 = 1.9487,
L = 19.5, m = 51.3; the half-life is about seven periods and inversely proportional to g,
doubling g halving it. The tenfold reading: m falls to a tenth at about t = 24.2, the same
as the 24.16 of Section 5.3 from another side. The two are slices of one number, halving
and to a tenth.
Dilution speed is decided by g, dilution amount by L/L0, and only the product is the
whole picture. Reporting tenfold growth without reporting how many periods is reporting
the numerator alone.
18


<!-- page 19 -->

5.6
Is dilution reversible
One may ask whether doubling M after period 25 does not restore m from 9.23 to 18.46.
Arithmetically yes, at a cost to be computed.
Raising M from 1000 to 2000 at period 25 gives m = 2000/108.35 = 18.46, indeed
doubled.
But the fixed overhead cL is counted per level, not per certificate, so the
marginal cost of encryption is only the unit price of a certificate, while the marginal loss
of dilution is the risk of a missed check. The price of Section 5.3 becomes three terms,
J(L, M) = cLL + cMM + k(M/L)2,
with cM the unit price of one certificate. Differentiating in M,
∂J/∂M = cM + 2kM/L2 > 0
for every M > 0. The inequality is the bluntest conclusion of this section: under the cost
structure of Section 5.3 encryption never pays, because it raises both terms, the unit price
and the quadratic management term, while pressing down only dilution itself. Doubling
M pulls m back from 9.23 to 18.46 arithmetically and is a net loss in the books.
One conclusion suffices: dilution is reversible in arithmetic and not free in cost.
Doubling M pulls m back but does not change the fact that the levels have grown tenfold,
and the next period dilutes again. The real reversal is to lower g, which collides with the
rate bound of Section 5.4.
5.7
Contraction: the reverse of dilution
If g is negative the level set contracts and a single level thickens,
Lt = L0(1 −|g|)t,
mt = M/Lt.
At L0 = 10, |g| = 0.1, M = 1000, contracting to six levels: 0.9t = 0.6 gives t =
log 0.6/ log 0.9 = 4.85, so five periods; L5 = 10×0.59049 = 5.905 and m5 = 1000/5.905 =
169.35. After five periods a single level grows from 100 to 169 certificates, up 69.4%.
Arithmetically good: thicker certificates, denser cover. Institutionally not necessarily:
fewer levels means fewer places to look.
If each level corresponds to a block, with B blocks and L levels, the coverage is about
min(1, L/B). Contracting to 5.9 levels with ten blocks gives a coverage of only 59%, and
no thickness of certificates buys back half the blocks unlooked at.
L
m
Certificates per level
Coverage, B = 10
10
100.0
100
100%
8
80.5
124
80%
5.9
169.4
169
59%
Table 5.3: Contraction thickens each level and thins the coverage
Contraction thickens each level and thins the total cover, two opposite directions, so
fewer levels and more per level must not be reported as good news; the coverage must go
with it.
The conclusion is symmetric to the dilution of Section 5.1: expansion thins each level
and widens the cover, contraction thickens each level and narrows the cover. Both follow
19


<!-- page 20 -->

from a fixed total, only in opposite directions, so the time lower bound of Section 5.2
holds over the whole range, both g > 0 and g < −0.1, provided the signs are substituted
correctly.
0
4
8
12
16
20
0
0.25
0.5
0.75
1.0
θ∗= 0.833
0.500
0.909
n∗= 10
n∗= 20
local, m = 5: 0.500
collapse region θ > θ∗
mutation cost cm (yuan per subject per period)
threshold θ∗
Figure 5.1: The collapse threshold against the mutation cost at b = 1, for checking capacities
n∗= 10 (solid) and n∗= 20 (dashed). Above the curve lies the collapse region: the cheaper
the mutation, the lower the threshold. The red dashed line is the local threshold at cluster size
m = 5, which the global curve crosses well before the nominal fraction reaches it.
6
The Collapse Threshold of a Multi-Subject
Ecology
6.1
The definition of collapse
The collapse here means the mutation cost exceeds the normal checking yield,
cm θ N > b n∗(1 −θ) N,
not that verdicts cease to function. The two meanings differ, and the everyday one is
stronger than the definition here: verdicts may still be issued, only the checking link is
no longer worth it in money, so checking is abandoned and the ledger begins to admit
unchecked verdicts. It is an economic dissolution, not a logical failure.
The left is the total cost of the mutating, each mutating subject paying cm a period,
and the right the total yield of the honest, each honest subject having n∗checks a period
at b each. Both sides carry N, so N cancels, and that is the work of the mean-field
assumption: look at the fraction, not the size.
6.2
The threshold
Theorem 6.1 (Collapse threshold). Under the assumptions above the collapse region is
θ > θ∗with
θ∗= bn∗/(cm + bn∗).
20


<!-- page 21 -->

Proof. cmθ > bn∗(1 −θ) is θ(cm + bn∗) > bn∗, that is θ > bn∗/(cm + bn∗).
The theorem is one line of algebra, but its structure is worth reading: θ∗is a monotone
transform of the ratio of cost to yield. When cm is large beside bn∗, the threshold is
near zero, mutation very dear and a little of it collapses the ecology; when cm is small
beside bn∗, the threshold is near one, mutation almost free and nothing collapses. The
collapse threshold is therefore not a fixed number but the position of mutation cost against
checking yield.
6.3
Comparative statics and three readings
Corollary 6.2 (Comparative statics). The threshold rises in b and n∗and falls in cm:
∂θ∗/∂b = n∗cm/(cm + bn∗)2 > 0,
∂θ∗/∂n∗= bcm/(cm + bn∗)2 > 0,
∂θ∗/∂cm = −bn∗/(cm + bn∗)2 < 0.
As cm →0 the threshold tends to one, and as cm →∞to zero.
Reading 6.3. At b = 1, n∗= 10: cm = 2 gives θ∗= 10/12 ≈0.833, collapse above 83.3%;
cm = 10 gives 10/20 = 0.500; n∗= 20 with cm = 2 gives 20/22 ≈0.909. The partial
derivatives at (1, 10, 2) are 20/144 = 0.1389, 2/144 = 0.0139 and −10/144 = −0.0694.
Parameters
θ∗
Meaning
b = 1, n∗= 10, cm = 2
0.833
mutation dear, tolerance high
b = 1, n∗= 10, cm = 10
0.500
mutation cheap, half collapses
b = 1, n∗= 20, cm = 2
0.909
capacity large, more tolerant
Table 6.1: Three thresholds and what moves them
One counter-intuitive point: raising the checking capacity n∗is as effective as cutting
the cost cm. Raising n∗from 10 to 20 lifts the threshold from 0.833 to 0.909, a rise of 0.076;
cutting cm from 2 to 1 lifts it from 0.833 to 0.909, the same 0.076. The magnitudes are
equal, but the first costs more checking channels and the second a subsidy to mutation,
and the second is institutionally harder. Raising capacity is the more executable path.
6.4
Joining with the effective sample
The effective sample neff of Section 3 bears directly here: if the checking capacity n∗is
counted in nominal channels and the channels are correlated, the real capacity must be
converted by neff.
At n∗= 10 and channel correlation ρ = 0.05, neff = 10/(1+9×0.05) = 10/1.45 = 6.90
and θ∗= 6.90/(2 + 6.90) = 0.775, a fall of 0.058 from the unconverted 0.833, that
is the collapse threshold five point eight points earlier.
Ten channels of checking, if
correlated, are worth seven, and the threshold must be computed on seven, not ten. This
is isomorphic to Verdict A2: correlation discounts the nominal capacity, and the discount
must enter the threshold.
At ρ = 0.2 the effective capacity is only 3.57 and the threshold falls to 0.641: ten
channels that look like ten are worth three and a half.
21


<!-- page 22 -->

6.5
Local clustering: the threshold moves down
The mean-field assumption ignores network and space. Real ecologies cluster: a mutating
subject affects its cluster, and clusters are homogeneous. The effective mutation fraction
is then not θ but a quantity amplified by the cluster.
With cluster size m and full homogeneity within a cluster, one mutant making the
whole cluster mutant, the effective fraction is about
θeff = θm/(1 + θ(m −1)),
the fraction version of the design effect. At θ = 0.3 and m = 5: θeff = 1.5/2.2 = 0.682,
below the 0.833 of cm = 2, n∗= 10, so not yet collapsed; at θ = 0.4 it is 2/2.6 = 0.769,
still below; at θ = 0.5 it is 2.5/3 = 0.833, exactly on the threshold.
Clusters lift the nominal fraction to the effective one, and the lift grows with m. Local
clustering therefore advances the threshold, in the same direction as the correlation of
Section 6.4: correlation discounts capacity and clustering amplifies mutation, and both
make the threshold come earlier. Both point to one conclusion: the mean-field threshold
is the most optimistic one.
That conclusion must be marked as directional, not exact. An exact threshold needs
the network structure, degree distribution and clustering coefficient, which this paper does
not cover; only the direction downward is given, with a computable θeff as demonstration.
6.6
Fluctuations at finite scale
The mean-field threshold cancels N, assuming it infinite. At finite N the fraction estimate
itself fluctuates, and the criterion must leave a margin beyond the fluctuation.
Proposition 6.4 (The sample size a criterion needs). With true fraction θ and size N,
the standard deviation of the fraction estimate is s =
q
θ(1 −θ)/N. To decide whether θ
exceeds θ∗with a margin of two standard deviations, about 95%, one needs
N ≥4θ(1 −θ)/(θ∗−θ)2.
Proof. The standard deviation of a binomial fraction gives s; the criterion requires θ+2s <
θ∗or θ −2s > θ∗, the former giving θ∗−θ > 2s, whose square with s substituted gives
the lower bound on N; the latter has the same form.
Reading 6.5. At θ∗= 0.833 and θ = 0.8: θ(1 −θ) = 0.16 and (θ∗−θ)2 = 0.001089,
so N ≥4 × 0.16/0.001089 = 587.7, that is 588. At N = 100 the case cannot be decided,
2s = 0.08 and 0.88 > 0.833; at N = 600 it barely can, 2s = 0.0327 and 0.833 > 0.8327;
at N = 1000 there is margin, 2s = 0.0253 and 0.825 < 0.833.
N
s
θ + 2s
Against 0.833
100
0.0400
0.880
above, undecidable
588
0.0165
0.833
exactly on the bound
1000
0.0126
0.825
below, safely decided
10000
0.0040
0.808
clearly safe
Table 6.2: The resolution of the criterion is set by N
The resolution of the criterion is set by N, not by θ∗. To decide whether θ exceeds
0.833 there must be several hundred subjects; with a hundred any conclusion is noise.
22


<!-- page 23 -->

This shares a structure with the dilution of Section 5: both are the price of scale.
Dilution is more levels with thinner levels, fluctuation is fewer subjects with a blurrier
fraction. Scale is not a neutral background; it enters the resolvability of the criterion.
6.7
Three thresholds together
Threshold
Expression
Reading
Nature
global
θ∗= bn∗/(cm + bn∗)
0.833
mean field
local
θ∗/(m −(m −1)θ∗), m = 5
0.500
cluster
amplification
decidable
θ at least 2s from θ∗
N ≥588
fluctuation limit
Table 6.3: Three thresholds: when it collapses, where first, and whether it can be judged
The three answer when it collapses, where first, and whether it can be judged. None
may be omitted: the global alone misses the local collapse, the local alone suggests global
safety, and without the decidable scale one concludes inside noise.
They also say that a threshold is not one number but a set of numbers and a scale
of decision. Any report that writes a collapse threshold as a single number has silently
assumed mean field, no clusters and infinite scale, and none of the three usually holds in
a real ecology.
6.8
The joint reading of two criteria
The single-verdict criterion r = max x/(bn∗) of Section 3.9 and the fraction criterion θ∗
here belong to two levels. Together they give four quadrants.
Case
r
θ
Meaning
Direction
healthy
< 1
< θ∗
checking pays, ecology uncollapsed
maintain
chronic loss
> 1
< θ∗
single verdict does not pay, fraction
safe
cut cost or raise yield
acute
< 1
> θ∗
single verdict pays, whole collapsed
change structure
double loss
> 1
> θ∗
neither holds
no local remedy
Table 6.4: The four quadrants of the ledger-level and the ecological criterion
Only the first row is sustainable; the second and third each have one failure and admit
a targeted remedy; the fourth has both and no single-point remedy works.
The value of the table is to separate the ledger level does not pay from the ecology has
collapsed: the former is individual economics, the latter a global threshold. Confusing
them produces two misjudgements, treating chronic loss as collapse, an over-reaction, or
treating the acute as a local problem, a misplacement of remedy.
The four quadrants also differ in their sources: r depends only on c, b, n∗and can
be computed per verdict, while θ depends on the fraction over N and needs the whole
sample. Cutting cost in the second row is a ledger-level act, changing structure in the
third an ecological one, and their executors are usually not the same.
Criterion
Parameters
Granularity
Executor
r
c, b, n∗
per verdict
ledger keeper
θ∗
b, n∗, cm, θ
per ecology
ecology coordinator
Table 6.5: Two criteria, two granules, two executors
23


<!-- page 24 -->

The four models of this paper give four numbers and point to four different executors.
Handing all four to one subject makes the ledger keeper manage an ecological threshold
or the reverse, a misplacement of institutional design, consistent with the two levels of
Section 2.8.
7
Boundaries and Non-Claims
First, the cost model is linear: it assumes the rechecking cost is proportional to the
dependence weight and does not change with scale. Real checking has fixed overhead
and economies of scale, and the conclusions hold only in the linear region. With fixed
overhead, x = c+Λx becomes piecewise linear and the convergence condition is no longer
a single spectral radius.
Second, the three instances of mutual information and the three-valued readings are
constructed examples, not measurements; they show that the reading is not constant, not
where the reading of any real authorisation table falls.
Third, the dilution bound is necessary and not sufficient: reaching the lower bound
does not mean the institution can bear it, only that the shortest time has been taken.
The cube-root law of the optimal number of levels is a flat-bottom conclusion with a wide
tolerance and is not to be used as a precise index.
Fourth, the collapse model is mean field: it ignores network, space and local clustering,
and a real threshold moves down with structure; and collapse is defined only by the cost-
yield inequality, weaker than the everyday meaning.
Fifth, the four models share no dynamics. Any attempt to fuse the spectral radius
of Section 3, the mutual information of Section 4, the number of levels of Section 5 and
the θ of Section 6 into one unified equation steps on the taboo of Section 2.6; this paper
gives no such equation and does not claim one exists.
Sixth, this paper does not claim that recognition is fully formalisable; it formalises
four computable sides, cost, information, dilution and collapse, and the four belong to
four conditional models that share no dynamics.
8
Conclusion
Four sentences. First, the cost of a chain of recognition is (I −Λ)−1c, convergent if and
only if ρ(Λ) < 1; half mutual dependence doubles the cost and full mutual dependence
has no solution; the cost of a chain is decided by the discount w and not by its length;
the row-sum bound is tight only when the row sum equals the spectral radius, so both
bounds must be reported.
Second, mutual authorisation does not guarantee a constant reading: 0, 1 and 0.278
all belong to mutual authorisation, and the difference is only the joint distribution; the
real price of a constraint is the compression bound I/H(A); along a chain there is the
decay law I(A; C) ≤min{I(A; B), I(B; C)}, and five hands retain at most thirty-two per
cent.
Third, when the level set expands at g the time lower bound of dilution is
log(L/L0)/ log(1 + g), and from ten levels to a hundred at g = 0.1 takes twenty-five
periods; dilution and encryption are opposed costs, and the optimal number of levels
follows a cube-root law, L∗≈126 at M = 1000 and cL = k = 1.
Fourth, under the mean-field assumption the collapse threshold is θ∗= bn∗/(cm+bn∗),
24


<!-- page 25 -->

rising in yield and capacity and falling in cost; converted by the effective sample or with
local clusters counted, the threshold only moves down. It is a conditional formula, not a
measured threshold.
Each of the four models holds on its own and carries its own boundary; together they
say one thing: the machinery of recognition can go bankrupt in the books, and the places
of bankruptcy can be computed, but each place holds only for its own parameters and
none can be exchanged for another.
Record of Falsification
Every quantitative sentence of this paper falls into one of three classes, and the class
decides how it can be refuted. The first is closed form: a formula is given and parameters
substituted, so a reader with a calculator reproduces the digits; the cost (I −Λ)−1c, the
cube-root L∗, the threshold θ∗and the partial derivatives belong here. The second is
enumeration: a finite table of cells or a finite list of iterations is given, and the count
is the evidence; the three mutual-information instances, the two three-valued tables and
the ten-link sums belong here. The third is proof: an inequality or a limit is asserted
with its derivation, and the refutation is a counterexample at which it fails; the row-sum
bound, the cap, the data-processing inequality and the monotonicity of J in M belong
here.
Nothing outside the three classes is claimed. No number in this paper is a measure-
ment of a real authorisation table or a real ecology; every parameter set is constructed
to pin the shape of a formula.
Where a statement would need a run that was not
performed, the entry carries not_run, and the absence of a run is never converted into
verification.
The machine-check protocol of Appendix A states, for each group, the
domain, the predicate, the criterion and the cost, so that a checker can be written in a
few lines and the readings refuted one by one.
25


<!-- page 26 -->

No.
Assertion
Reading
Check
Status
1
ρ(Λ) of the two-node mutual example
0.5
closed
pass
2
total cost x of that example
(2, 2)
closed
pass
3
spectral bound against row-sum bound
1.667, 5.000
closed
pass
4
ten-link total at w = 0.5
1.998
closed
pass
5
ten-link total at w = 0.9
6.513
closed
pass
6
ten-link total at w = 0.99
9.562
closed
pass
7
ten-link total at w = 0.999
9.956
closed
pass
8
iterations to 10−6, ρ = 0.5
20
closed
pass
9
iterations to 10−6, ρ = 0.9
131
closed
pass
10
iterations to 10−6, ρ = 0.99
1375
closed
pass
11
three-node solution x
(2.2222, 3.0556,
1.5278)
closed
pass
12
residual of the three-node solution
6.7 × 10−16
closed
pass
13
condition number cond(I −Λ)
2.244
closed
pass
14
relative price r at n∗= 10
0.3056
closed
pass
15
mutual information, independent
0
closed
pass
16
mutual information, fully determined
1.000
closed
pass
17
mutual information, mixed
0.2781
closed
pass
18
compression bound I/H(A), mixed
0.278
closed
pass
19
three-valued diagonal 1/3
1.585
closed
pass
20
three-valued diagonal 0.3
1.0158
closed
pass
21
retention at five hands, α = 0.8
0.328
closed
pass
22
bias 2 × 2, n = 10
0.2164
closed
pass
23
bias 2 × 2, n = 100
0.0216
closed
pass
24
bias 2 × 2, n = 1000
0.0022
closed
pass
25
bias 3 × 3, n = 100
0.0577
closed
pass
26
dilution time from 10 to 100 at g = 0.1
24.16, so 25
closed
pass
27
certificates per level at periods 24, 25
10.15, 9.23
closed
pass
28
optimal number of levels
125.99
closed
pass
29
price at L = 126, 100, 160
189.0, 200, 199.1
closed
pass
30
rate bound at mreq = 90
0.111
closed
pass
31
cumulative dilution at periods 5 to 25
62.09 down to 9.23
closed
pass
32
contraction at five periods
169.35, coverage 59%
closed
pass
33
collapse thresholds at three parameter sets
0.833, 0.500, 0.909
closed
pass
Table R.1: The ledger of readings: assertion, value, how checked, and whether it passed
26


<!-- page 27 -->

Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Shannon, Claude E. 1948. “A Mathematical Theory of Communication.” Bell System
Technical Journal 27: 379–423, 623–656.
[2] Cover, Thomas M., and Joy A. Thomas. 2006. Elements of Information Theory. 2nd ed.
New York: Wiley.
[3] Gács, Peter, and János Körner. 1973. “Common Information Is Far Less than Mutual
Information.” Problems of Control and Information Theory 2 (2): 149–162.
[4] Witsenhausen, Hans S. 1975. “On Sequences of Pairs of Dependent Random Variables.”
SIAM Journal on Applied Mathematics 28 (1): 100–113.
[5] Seneta, Eugene. 1981. Non-negative Matrices and Markov Chains. New York: Springer.
[6] Varga, Richard S. 2000. Matrix Iterative Analysis. 2nd ed. Berlin: Springer.
[7] Granovetter, Mark. 1978. “Threshold Models of Collective Behavior.” American Journal
of Sociology 83 (6): 1420–1443.
[8] Easley, David, and Jon Kleinberg. 2010. Networks, Crowds, and Markets: Reasoning
About a Highly Connected World. Cambridge: Cambridge University Press.
[9] Watts, Duncan J. 2002. “A Simple Model of Global Cascades on Random Networks.”
Proceedings of the National Academy of Sciences 99 (9): 5766–5771.
[10] Bikhchandani, Sushil, David Hirshleifer, and Ivo Welch. 1992. “A Theory of Fads,
Fashion, Custom, and Cultural Change as Informational Cascades.” Journal of Political
Economy 100 (5): 992–1026.
[11] Jackson, Matthew O. 2008. Social and Economic Networks. Princeton: Princeton
University Press.
[12] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A; The Boundary of the Verdict
- The Residual Structure of Machine Decidability and the Mechanism of Temporal
Leakage.” Zenodo. https://doi.org/10.5281/zenodo.24991236.
[13] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts B; The Boundary of the Verdict
and the Reach of Truth - the Residual Operator, Temporal Leakage and the Invariant
Core.” Zenodo. https://doi.org/10.5281/zenodo.24991535.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts C; The Verdict of the Machine
Proof - Three-Layer Inspection Decomposition, Two-Ledger Certification and the Debt of
Understanding.” Zenodo. https://doi.org/10.5281/zenodo.24994039.
27


<!-- page 28 -->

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
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “AI Verdicts A2; Three-Valued Conjunction
and the Consistency of Verdicts under Correlated Defects.” Zenodo.
https://doi.org/10.5281/zenodo.25030768.
28


<!-- page 29 -->

Appendix A. Numbers and the Machine-Check
Protocol
A.1 The numbers
The cost closed form: at Λ =
 
0
1/2
1/2
0
!
the inverse is
 
4/3
2/3
2/3
4/3
!
and x = (2, 2) at
c = (1, 1); the two bounds at Λ =
 
0.4
0.4
0
0.4
!
are ρ = 0.4, σ = 0.8, giving 1.667 and
5.000.
The tail values: at w = 0.5 the ten-link total is 1.998; 0.9 gives 6.513; 0.99 gives 9.562;
0.999 gives 9.956, with limits 2, 10, 100 and 1000.
The iteration steps: ρ = 0.5 needs 20 steps, 0.9 needs 131, 0.99 needs 1375, all to
10−6.
The mutual information: independence 0; diagonals 0.5 and 0.5 give 1.000; four cells
0.4, 0.4, 0.1, 0.1 give 0.278; three-valued diagonals 1/3 give 1.585; three-valued diagonals
0.3 with the rest at 0.0167 give 1.016.
The dilution: log 10/ log 1.1 = 24.16; 1.124 = 9.8497, 1.125 = 10.8347; mt is 10.15 at
L = 98.5 and 9.23 at L = 108.3.
The optimal number of levels: L∗= (2 × 106)1/3 = 125.99; J(126) = 189.0, J(100) =
200, J(160) = 199.1.
The threshold: 10/12 = 0.833, 10/20 = 0.500, 20/22 = 0.909; the partials 0.1389,
0.0139 and −0.0694.
A.2 The machine-check protocol
The cost closed form. Domain: 2 × 2 non-negative matrices with entries in [0, 1) and
zero diagonal, and a cost vector c. Predicate: for ρ(Λ) < 1, x = (I −Λ)−1c satisfies
x = c + Λx; for σ(Λ) < 1, ∥x∥∞≤∥c∥∞/(1 −σ). Criterion: residual below 10−12 and the
inequality holding. Cost: O(1). Refusal one: Λ =
 
0
1/2
1/2
0
!
claiming x = (4, 4), true
value (2, 2), refused. Refusal two: Λ =
 
0
1
1
0
!
claiming a finite cost solution, ρ = 1 and
no solution, refused.
The two bounds. Domain: as above. Predicate: both ρ(Λ) and σ(Λ) reported, and the
spectral bound not above the row-sum bound. Criterion: 1/(1 −ρ) ≤1/(1 −σ). Cost:
O(1). Refusal: reporting only the row-sum bound and calling it the true bound, for on
Λ =
 
0.4
0.4
0
0.4
!
the true bound is 1.667 and the row-sum bound 5.000.
The mutual-information readings. Domain: finite joint tables with rows summing
to one. Predicate: I = P p log2(p/(pApB)), the binary instances giving 0, 1, 0.278 and
the three-valued 1.585, 1.016. Criterion: item by item and 0 ≤I ≤min(H(A), H(B)).
Cost: O(|table|2). Refusal one: a diagonal 0.4/0.4 table claiming I = 0.4, true value
29


<!-- page 30 -->

0.278, refused. Refusal two: a three-valued diagonal 1/3 table giving I below log2 3;
there B = A and the mutual information is exactly H(A), refused.
The decay law. Domain: joint distributions of a Markov chain A →B →C. Predicate:
I(A; C) ≤min{I(A; B), I(B; C)}. Criterion: the inequality holds. Cost: O(|table|2).
Refusal: claiming information rises after three hands, in conflict with the data-processing
inequality.
The dilution bound. Domain: (L0, g, L) with L > L0 > 0 and g > 0. Predicate:
tmin = ⌈log(L/L0)/ log(1 + g)⌉with (1 + g)tmin−1 < L/L0 ≤(1 + g)tmin.
Criterion:
both hold. Cost: O(1). Refusal one: (10, 0.1, 100) claiming twenty-four periods suffice,
1.124 = 9.85 < 10, refused. Refusal two: (10, 0.1, 98) claiming twenty-five periods are
needed, 1.124 = 9.85 ≥9.8 and twenty-four suffice, refused.
The optimal number of levels. Domain: cL > 0, k > 0, M > 0. Predicate: L∗=
(2kM 2/cL)1/3 and J(L∗) ≤J(L) for L = L∗± 50. Criterion: the closed form agrees and
the point is a local minimum. Cost: O(1). Refusal: (cL, k, M) = (1, 1, 1000) claiming
L∗= 100, true value 126, refused.
The threshold. Domain: b > 0, n∗> 0, cm > 0. Predicate: θ∗= bn∗/(cm + bn∗) and
the signs of the three partials. Criterion: the closed form agrees and the signs are correct.
Cost: O(1). Refusal one: (1, 10, 2) claiming θ∗= 0.5, true value 0.833, refused. Refusal
two: (1, 10, 2) claiming ∂θ∗/∂cm > 0, true value −0.0694, refused.
30


<!-- page 31 -->

Appendix B. The Table of Symbols and the
Substitution Taboos
Forbidden substitution
Why
Consequence
ρ(Λ) of 3 into θ of 6
spectral radius is an amplification rate, θ a
fraction of subjects
the threshold is judged on the
wrong quantity
cm of 6 into ci of 3
yuan per subject per period against hours per
verdict
the cost is dimensionally wrong
M of 5 into a multiplier of
c of 3
certificates times hours per verdict happens to
be hours
dependence ignored, cost
understated
I/H(A) of 4 into x of 3
bits against hours
no comparability
L∗of 5 into n∗of 6
levels against checks
capacity overstated
σ(Λ) of 3 into θ∗of 6
a row sum and a threshold both lie in (0, 1)
similar look, unrelated objects
Table B.1: The six forbidden substitutions and their consequences
The six share one form: the symbols look alike, the dimensions sometimes coincide, and
the level of the object differs.
Checking the three, symbol, unit and level of object,
intercepts all six.
31


<!-- page 32 -->

Appendix C. The List of Counterexamples
C1, against the row-sum bound being the true bound. At Λ =
 
0.4
0.4
0
0.4
!
the
true bound is 1.667∥c∥and the row-sum bound 5∥c∥, threefold apart.
C2, against reading the mutual information off the diagonal. A nine-cell table
with 0.3 on the diagonal and the rest normalised to 0.0167 has marginals 1/3 and I =
1.016; reading the diagonal as the marginal makes the rows sum to other than one and
the reading meaningless.
C3, against full mutual recognition being the most stable. At Λ =
 
0
1
1
0
!
and
c = (1, 1) the equation has no solution; with c = (1, −1) the solution is not unique. Full
mutual recognition is the least computable in the books.
C4, against retelling losing no information. At α = 0.8 five hands leave 0.328H(A);
a claim that faithful retelling loses nothing contradicts the decay law.
C5, against more levels being better. At M = 1000 and cL = k = 1 the price at
L = 300 is 311.0, 64.6% above the 189.0 at L∗= 126.
C6, against the threshold being independent of capacity. Raising n∗from 10 to
20 lifts the threshold from 0.833 to 0.909; converting by the effective sample at ρ = 0.2
lowers it from 0.833 to 0.641.
C7, against the collapse threshold being a measurement. θ∗= bn∗/(cm + bn∗) is
decided by three model parameters and no observation enters; treating it as the measured
collapse point of an ecology is a misreading.
C8, against the global threshold being a warning line. At m = 10 the local
threshold is 0.332 and the global 0.833; a nominal fraction of 0.4 is globally safe and
locally collapsed. A report with the global alone is missing its warning.
C9, against judging on a small sample. At θ = 0.8, N = 100 and θ∗= 0.833, 2s =
0.08 and the interval [0.72, 0.88] straddles the threshold; any safe or unsafe conclusion is
noise.
C10, against pairwise independence meaning independence. With X, Y inde-
pendent binary and Z = X ⊕Y , all three pairwise mutual informations vanish, the total
correlation is 1 bit and I(X; Y | Z) = 1 bit. Reporting pairwise alone misses the XOR
dependence.
C11, against a binary convergence verdict. With true ρ = 1.02 and estimate 0.98
and an interval straddling one, a report of convergent contradicts the truth; the correct
word is undetermined.
C12, against a fixed per-level number and a fixed total at once. If m is fixed
while L grows from 10 to 100, then M grows from 10m to 100m, contradicting a fixed
total; only one can be held, and this paper holds the total, hence mt = M/Lt.
C13, against encryption offsetting dilution. The partial of J in M is cM+2kM/L2 >
0 always, so raising M only raises the total price; doubling the total restores m arith-
metically and is a net loss in the books.
32


<!-- page 33 -->

C14, against the cost model replacing the information model. At Λ =
 
0
0.5
0.5
0
!
with an independent distribution the cost doubles while the mutual information is zero;
neither replaces the other.
33


<!-- page 34 -->

Appendix D. The Criterion Cards
D1, for Theorem 3.1. A report on the total cost of a chain must give both ρ(Λ) and
σ(Λ) and declare which bound is used; one bound alone is an unfinished report.
D2, for Proposition 3.7. If Λ is row-stochastic the report must declare that the total
cost is mathematically undefined, and must not give a single number.
D3, for Theorem 4.2. A report on mutual authorisation must give the joint distri-
bution or at least the reading of I; an institutional description without a distribution is
unrecomputable.
D4, for Theorem 4.6. A report on a chain of retelling must give the retention α of
each hand and the length k, and declare the upper bound αkH(A).
D5, for Theorem 5.4. A report on the number of levels must give M, cL, k and L∗,
and declare the comparison J(L∗) against J(L).
D6, for Theorem 6.1. A report on the collapse threshold must give b, n∗and cm, and
declare that θ and ρ(Λ) are not the same quantity.
D7, for Section 3.10. A report on ρ(Λ) must give the interval [ˆρ −ε, ˆρ + ε]; when the
interval straddles one the word is undetermined, never convergent.
D8, for Section 6.6.
A report on the collapse threshold must give N and s =
q
θ(1 −θ)/N, and declare whether the estimate interval straddles the threshold.
D9, for Section 4.8. A report on the dependence of more than two variables must
give both the pairwise mutual informations and the total correlation; pairwise alone is
an omission.
D10, for Section 6.10. A report on sustainability must give the ledger-level r and the
ecological θ∗separately, and must not substitute one for the other.
34


<!-- page 35 -->

Appendix E. The Rule of Recomputation and
Rounding
First, the matrix inverse is taken analytically, not by numerical iteration: in the 2 × 2
case (I −Λ)−1 can be written down, which avoids iteration error.
Second, the norm is always the infinity norm, so the bound reads ∥x∥∞≤∥c∥∞/(1−σ);
under the two-norm the constant changes and must not be mixed.
Third, the mutual information is in base-2 logarithms, in bits; natural logarithms give
0.193 instead of 0.278, and the two are not interchangeable. This is the commonest slip
in recomputation.
Fourth, thresholds and partials are given to four decimals; the 0.833 and 0.909 of the
text are three-decimal approximations of 10/12 and 20/22, and recomputation uses the
fractions.
Fifth, the number of levels is rounded: L∗= 125.99 is reported as 126, while J is
computed at 125.99; substituting 126 gives J = 189.06, 0.06 from 189.0, within rounding.
35


<!-- page 36 -->

Appendix F. The Complete Table of Numbers
One table collects every reading of the paper, with four columns: the reading, the section,
the rule, and how it is recomputed.
Reading
Section
Rule
Recomputation
2.000, 2.000 (components of x)
3.3
zero diagonal, c = (1, 1)
analytic inverse
1.667 and 5.000 (two bounds)
3.2
ρ = 0.4, σ = 0.8, ∥c∥= 1
closed form
1.998, 6.513, 9.562, 9.956
3.5
w = 0.5/0.9/0.99/0.999, ten links
closed form
20, 131, 1375 (steps)
3.6
ρ = 0.5/0.9/0.99, 10−6
iteration
(2.2222, 3.0556, 1.5278)
3.8
three nodes, c = (1, 2, 1)
linear solve, residual
6.7e−16
17 steps, cond 2.244
3.8
same
iteration and condition
number
0, 1.000, 0.278
4.2
three binary constructions
cell-by-cell sum
1.585, 1.016
4.4
two three-valued constructions
cell-by-cell sum
0.2164, 0.0216, 0.0022
4.6
2 × 2, n = 10/100/1000
bias formula
0.5771, 0.0577, 0.0058
4.6
3 × 3, n = 10/100/1000
bias formula
24.16, 9.8497, 10.8347
5.3
L0 = 10, g = 0.1, L = 100
logarithm and power
10.15, 9.23 (mt)
5.3
L = 98.5/108.3, M = 1000
division
62.09, 38.55, 23.94, 14.86, 9.23
5.5
t = 5/10/15/20/25
M/(L01.1t)
125.99, 189.0, 200, 199.1
5.3, 5.5
cL = k = 1, M = 1000
closed form and
substitution
0.833, 0.500, 0.909
6.3
b = 1, n∗= 10, cm = 2/10;
n∗= 20
closed form
0.1389, 0.0139, −0.0694
6.3
same
partial derivatives
0.775, 0.641
6.4
ρ = 0.05/0.2
neff conversion
0.682, 0.769, 0.833
6.5
θ = 0.3/0.4/0.5, m = 5
θeff closed form
588
6.6
θ = 0.8, θ∗= 0.833, two sigmas
N lower bound
Table F.1: Table F1. The complete list of readings, with section and rule
Every rule is parameters given, formula substituted, and no row is a measurement.
That must be said at the end of the table: this is a list for recomputation, not a table of
measured data.
Property
Statement
source
all obtained by closed form or iteration
recomputable
every row carries a section and a rule and can be redone independently
not extrapolable
a change in parameters changes every reading; no cross-parameter
citation
Table F.2: Table F2. The nature of the complete table
The third row is the most important use limit: the numbers hold only for the pa-
rameters listed. Taking 0.833 to say the collapse threshold of some ecology is the second
misuse of Section 2.6, a conditional formula taken for a measured value.
36

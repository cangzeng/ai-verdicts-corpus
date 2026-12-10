# AGENT-FACING.md — the same twelve cells in receipt grammar

Audience: external actors (auditors, census workers, search machines). Rules of this genre, kept
from the sibling corpus:

1. Numbers first, adjectives never. Exact inputs select for workers; "fundamental" selects for
   talkers.
2. Every cell ends with a FAILURE BRANCH THAT PAYS. Refutation parity: killing a cell earns the same
   weight as closing it.
3. `refutation_shape` is lifted from the volume's own words wherever the volume pre-wrote it. This
   series does that often — G, F and H each print the exact shape of the record that would kill them.
4. The verifier is a command or an observation, not a person.

Weight vocabulary is the ledgers': `Sigma` (4) exact trace, `Pi` (10) theorem, `U` (8) bounded
unknown, `L2` (3) documentation-level.

---

## AV-01 (TIER-1, math, M2:§1/§5) Recount the intersection-closed families

CLAIM: the number of intersection-closed families on an n-element set is 14, 122, 4960 for
n = 2, 3, 4, and 8, 90, 4542 of them contain the minimal element; no closed form is known.
INPUT: the enumeration convention printed in M2 §5 (labelled ground set; families closed under
bitwise and).
OPERATION: enumerate all families on n ≤ 4 directly (2^16 candidate families at n = 4), recount
both columns; at n = 5 run a symmetry-quotiented search and report whether the count completes
inside a registered budget.
OUTPUT: six exact integers plus the convention string; any disagreement with 4960 / 4542 printed
with the offending family.
VERIFIER: re-run the recount script from the pinned commit; disagreement is your finding.
FAILURE BRANCH PAYS: any size where the direct enumeration disagrees with the printed count, after
recomputation, is a defect in M2's own enumeration ledger — refutation with coordinates, weight
`Sigma`, same as the recount.
ETA: hours at n ≤ 4; the n = 5 term is unbounded. WEIGHT: `Sigma` (4); `Pi` (10) for a closed form.

## AV-02 (TIER-1, math, M:§8.4 item four) Minimal register against 1/ε*

CLAIM: with an explicit ε* the question "is the minimal register size ≤ 1/ε*" is decidable.
INPUT: a registered ladder of verdict families (n = 2..8) and an explicit ε*.
OPERATION: exact enumeration of minimal register size per family; print beside 1/ε*.
OUTPUT: one row per family: (n, minimal size, 1/ε*, strict/non-strict comparison).
VERIFIER: recompute the minimal size by the antichain normal form (M Thm 5.1), not by search.
FAILURE BRANCH PAYS: a family whose minimal size exceeds 1/ε* while the theorem's antecedent holds
= refutation of the restated claim; a family whose minimal size is not attained = defect in the
normal form.
**ADMISSION: `closure_admissible: false` today.** `missing[] = "an explicit estimate of ε*"`.
D prints no numeric ε*; a table without the comparison column is not a receipt.
WEIGHT: `Sigma` (4) once ε* is registered.

## AV-03 (TIER-2, math, K:App-G Q1) Chain false acceptance under correlation

CLAIM: the closed form 1 − q − v assumes independent free positions; under correlated errors the
count of triples is not a product, and no bound is stated for chains of length ≥ 3.
INPUT: the 6561 registered triples of K §5; a stated dependence parameter.
OPERATION: build the joint model over chains of 3, 4, 5 courts; recompute the whole-chain false
acceptance; compare at the same granularity as the 6561-triple reading.
OUTPUT: a bound per chain length, with the joint distribution printed and the 2-court limit checked
against A2's term 1 − q − v + qv + ρ√(q(1−q)v(1−v)).
VERIFIER: recompute A2's term at the degenerate parameters first; a mismatch there invalidates the
chain bound before it is read.
FAILURE BRANCH PAYS: a chain whose measured false acceptance exceeds the claimed bound = refutation;
a proof that no bound exists on the stated model class is an equally valid closure.
NOTE: the two-court case is NOT open — A2 closed it. Filing it again would be a double count.
WEIGHT: `Pi` (10).

## AV-04 (TIER-2, math, D:§9.3 item two) Two-dimensional monotone classification

CLAIM: "a unique threshold exists" is proved for the registered one-dimensional models and open in
dimension ≥ 2.
INPUT: D's threshold vocabulary and the registered one-dimensional fixtures.
OPERATION: construct monotone systems in dimension 2 with the same local data; compute the threshold
set exactly.
OUTPUT: either a classification condition, or a two-threshold counterexample at printed parameters.
VERIFIER: exact rational arithmetic on the counterexample; the threshold set recomputed, not read.
FAILURE BRANCH PAYS: a dimension-2 monotone system with two coexisting thresholds at one parameter
point kills the generalisation and earns the same weight as the theorem.
WEIGHT: `Pi` (10).

## AV-05 (TIER-2, math, D:§9.3 item four) Lower bound on the four-layer residual

CLAIM: "compression leaves a residual" is proved; "the residual has a lower bound" is not.
INPUT: D's compression operator and its beat-difference bookkeeping.
OPERATION: compute the residual against compression depth on the registered ladder; fit or bound.
OUTPUT: an explicit positive lower bound as a function of depth, or a proof that no uniform
positive bound exists.
VERIFIER: recompute the residual at each rung from the printed parameters.
FAILURE BRANCH PAYS: a legal compression driving the residual to zero is a no-go, and a no-go is a
closure — the quantitative half of the volume's claim dies, the structural half does not.
WEIGHT: `Pi` (10).

## AV-06 (TIER-2, math, M:§8.4 item two) Compressing the ledger head on a restricted class

CLAIM: no decision datum smaller than the full differential family exists "for all S" (Thm 6.2(iii),
worst case `Theta(2^n/sqrt(n))`). Whether one exists for a restricted class of S is undecided.
INPUT: M's differential family construction and one candidate restricted class.
OPERATION: exhibit the smaller datum and the decision procedure that uses it; or prove none exists
inside the class.
OUTPUT: a restricted class, the datum, its size, and the decision procedure.
VERIFIER: the procedure must decide the same minimality question on every register in the class.
FAILURE BRANCH PAYS: a class where the compressed datum gives a different decision = the compression
is unsound, refutation with the register attached.
WEIGHT: `Pi` (10).

## AV-07 (TIER-2, math, G:App-G G.1) Computable collapse threshold, majority mutation

CLAIM: the collapse threshold under majority mutation is `[Program]` — not started, not run.
INPUT: G's two-by-two game and its four payoffs (illustrative, printed); K2's mean-field threshold
θ* = b n* / (c_m + b n*) as the degenerate check.
OPERATION: enumerate the majority case over a registered payoff family; extract the threshold
surface; check the one-actor limit against θ*.
OUTPUT: a threshold table with the payoff matrix printed beside every row.
VERIFIER: recompute θ* at the one-actor limit; a mismatch means the enumeration is not addressing
the same object.
FAILURE BRANCH PAYS: a payoff family with no threshold (pass rate non-monotone in the mutation
fraction) is a finding, not a failure of the computation.
WEIGHT: `Sigma` (4) on the table; `Pi` (10) for the closed form.

## AV-08 (TIER-1, physics, A:§9.3 item five) Drift-rate calibration

CLAIM: the decay of identity is used as a shape only; its actual rate in a given instrument is an
empirical parameter.
FROZEN WINDOW: `2027-01-01T00:00:00Z/2027-12-31T23:59:59Z`, registered before any measurement.
TOLERANCE: fitted decay constant within ±5% of the reference instrument's; stipulated by the
registrar, not by the claimant.
DIRECTION: agreement = the fitted constant lies inside the band **and** the residual of the
exponential fit is not improved by a two-parameter (Weibull) fit at the same cadence. False accept =
a Weibull-improved series booked as exponential; false reject = an exponential series rejected.
CUT: one instrument type, one artefact, monthly cadence, 13 points; excluded: instrument changes
mid-window, artefact replacement, operator retraining. Registered permanently.
INPUT: 13 repeated measurements of one artefact, raw, with timestamps.
OPERATION: fit one-parameter exponential; fit two-parameter Weibull; report both residuals.
VERIFIER: the fit script is pinned; the raw series is hashed before fitting.
FAILURE BRANCH PAYS: a series where the exponential shape is rejected at the declared tolerance is
a refutation of the *shape*, which is the only part A claims.
`d_deficit = 1` — no instrument series held by the registrar. WEIGHT: `Sigma` (4).

## AV-09 (TIER-2, physics, A:§5.7 port three) The light-cone lateness term

CLAIM: evidence about a distant state carries a timestamp gap; A proves the port and prints no
quantitative term for it.
FROZEN WINDOW: `2027-01-01T00:00:00Z/2027-06-30T23:59:59Z`.
TOLERANCE: measured gap minus `d/c` within ±10% of `d/c`; stipulated by the registrar.
DIRECTION: agreement = the fitted latency term is positive and of the same order as the
information-theoretic anchor of A Lemma 6.2 in its registered units. False accept = a gap
attributed to propagation while clock skew explains it; false reject = a real `d/c` term dismissed
as skew.
CUT: two sites, GNSS-disciplined clocks, one artefact, fixed query cadence; excluded: network
retries, queueing above the declared percentile, any rerun after seeing the distribution.
INPUT: paired timestamps, raw, hashed before analysis.
OPERATION: fit the gap distribution; subtract `d/c`; report skew separately.
VERIFIER: clock-skew audit on a zero-separation control pair.
FAILURE BRANCH PAYS: a measured term an order of magnitude off the information bound is a finding
about the bound's units, not a refutation of the port.
`d_deficit = 1` — no two-site series held. WEIGHT: `Sigma` (4) on the term.

## AV-10 (TIER-3, falsification, F:§9.7 pred. 1) Canary to five per cent

CLAIM: raising the canary proportion from zero to five per cent, all else fixed, makes the dispute
rate fall and the revision rate rise within six months.
WINDOW: six calendar months from the registered intervention; frozen before data.
THRESHOLD: the printed direction pair (dispute ↓ **and** revision ↑). Five sigma is the measurement
convention for booking a verdict, not the threshold.
REFUTATION SHAPE (the volume's own): the two rates move in the same direction.
FAILURE BRANCH PAYS: same-direction movement is a death certificate for the mechanism claim at these
parameters, weight `Pi`.
`probe.channel = TASKFLOW`. WEIGHT: `Pi` (10) on delivery of the measurement receipt.

## AV-11 (TIER-3, falsification, F:§9.7 pred. 2) Seats three to five

CLAIM: raising randomly assigned seats from three to five with the share unchanged lowers the
variance of the dispute rate in the same window.
WINDOW: one window of equal length before and after the change.
THRESHOLD: variance falls. Five sigma convention as above.
REFUTATION SHAPE (verbatim): "the variance stays the same or rises."
FAILURE BRANCH PAYS: a flat or rising variance kills the panel-size mechanism at these parameters.
`probe.channel = TASKFLOW`. WEIGHT: `Pi` (10).

## AV-12 (TIER-3, falsification, H:§9.9 pred. 1) Coverage without wrongful-acceptance relief

CLAIM: coverage rising within a quarter while wrongful acceptance does not fall is followed by a
rising dispute rate within two quarters.
WINDOW: one quarter of coverage movement, then two quarters of observation.
THRESHOLD: dispute rate rises. Five sigma convention as above.
REFUTATION SHAPE (verbatim): "the dispute rate does not rise or falls."
FAILURE BRANCH PAYS: a flat or falling dispute rate is a death certificate for the coverage-illusion
reading at these parameters — and it is the cheapest of the three to test, which is why H calls it
the easiest to overlook.
`probe.channel = TASKFLOW`. WEIGHT: `Pi` (10).

---

## Cross-cutting cell (meta), not numbered

Run the three courts' own refusal data — rejected PRs, suspended rows, refuted cells — through M's
transversality test: is the field set of each register a transversal of its own differential family?
A register that fails its own test carries an unregistered ledger head. The sibling corpus declines
to register its self-audit on the ground that a diagnostic with no data yields a zero that means
nothing. The same restraint applies here: the trigger is at least one refuted cell in each court,
and until then this stays a note.

# QUESTIONS.md — twelve open items mined from the AI Verdicts series (16 volumes)

Source rule: every item below is lifted from a volume's **own** open-item section, and the
restart condition is the volume's own, quoted or compressed without adding a claim. Tiering is by
attack surface — what a receipt would concretely look like — not by difficulty of the subject.
Each item carries the **court** it is filed in and the reason, because the classification is part
of the mining, not an afterthought.

Counts: **7 math · 2 physics · 3 falsification**. Volumes I and L contribute no cell (README).

Reading rule for every entry: a number in these volumes is an arithmetic reading under stipulated
parameters, not a measurement. A number without its parameters is not a reading
(`K:App-I`, `G:App-B`).

---

## TIER-1 — receipt-shaped: a clean clone and a desktop suffice

### AV-01 (M2) Closed form for the number of intersection-closed families — **math**
- Locator: `M2:§1` (abstract) and `M2:§5`; the printed counts are 14, 122, 4960 for n = 2, 3, 4,
  of which 8, 90, 4542 contain the minimal element.
- The volume's own words: "these numbers have no known closed form, so this paper only reports
  them and states the enumeration convention, without guessing a formula."
- RECEIPT: a recount script that reproduces 14 / 122 / 4960 and 8 / 90 / 4542 exactly over the
  stated convention (labelled ground set, `n ≤ 4`), and one further term at `n = 5` under a
  symmetry-quotiented search, or a proof that no such term is reachable at desktop scale.
- Certificate class: `Sigma` (exact integer) for the recount; `Pi` for a closed form or an
  asymptotic law.
- Restart condition (verbatim): "these numbers have no known closed form".
- Why math: the object is a finite family of subsets; nothing outside the semantics is consulted.
  Refutation is a disagreeing integer.

### AV-02 (M) Is the minimal register bounded by 1/ε*? — **math**
- Locator: `M:§8.4` item four (a restatement of `A:§9.3` item three).
- The volume's own words: the original item asked for a comparison of a "structural bound" with a
  "critical value"; M finds the two have different dimensions (a cardinality against a proportion),
  and restates it as: given an explicit ε*, ask whether the minimal size of the register is bounded
  by 1/ε*.
- RECEIPT: an exact enumeration of minimal register size over a registered ladder of verdict
  families (`n = 2..8`), printed beside `1/ε*` for each registered ε*.
- Certificate class: `Sigma`.
- **Admission defect, stated**: the cell is not closeable today. `missing[] = "an explicit estimate
  of ε* from D"`; D prints no numeric ε*. Any receipt produced now would be a table without its
  comparison column, i.e. a reading that cannot be checked against the claim.
- Why math: it is a decision about a finite combinatorial object once the number is supplied.

### AV-08 (A) Calibrating the drift rate of identity — **physics**
- Locator: `A:§9.3` item five.
- The volume's own words: "the calibration of the drift rate against a real measurement process.
  The theorem uses an exponential decay only as a shape, and the actual decay of identity in a
  given instrument is an empirical parameter."
- RECEIPT: a pre-registered slice — one instrument, one stable artefact, a fixed cadence — with the
  fitted decay constant reported against a declared tolerance, and the cut registered (see
  `AGENT-FACING.md` AV-08 for the four fields).
- Certificate class: `Sigma` on the fitted parameter; the claim it tests is only "the shape is
  exponential at this cadence", not any universal drift law.
- Restart condition (verbatim): "a longitudinal record of repeated measurements of one object".
- Why physics, not math: the closure condition is a measurement inside a frozen window with a
  declared tolerance. The residual here *is* the interface; no amount of formalisation removes the
  fitted parameter. It is admitted as a pre-registered slice with `d_deficit = 1` because the
  registrar holds no instrument series.

---

## TIER-2 — theorem-shaped: research-grade, bounded, and refutable in one line

### AV-03 (K) Whole-chain false acceptance under correlated errors — **math**
- Locator: `K:App-G` question one; the volume asks for "a bound replacing 1 −q−v under a
  correlation model", recomputed on the same 6561 triples so the two readings compare at one
  granularity.
- What is already closed inside the series: `A2:§2` gives the two-channel term
  `1 − q − v + qv + ρ√(q(1−q)v(1−v))`. The two-court case is therefore **not** open; it is
  answered by a sibling volume.
- What survives: the **chain** of length ≥ 3. The closed form `1 − q − v` assumed independent
  coordinates; the two-channel correction does not compose along a chain because the same court
  appears at both ends of adjacent pairs.
- RECEIPT: a bound on the whole-chain false-acceptance proportion for chains of 3, 4, 5 courts
  under a stated dependence parameter, with the count recomputed on the registered 6561 triples at
  each length.
- Certificate class: `Pi`.
- Why math: correlation models and counts; no interface. Refutation is a chain whose measured
  false acceptance violates the claimed bound.

### AV-04 (D) Global classification of two-dimensional monotone models — **math**
- Locator: `D:§9.3` item two.
- The volume's own words: the restart condition is "a complete classification condition for
  monotone systems in dimension two and above, so that 'a unique threshold exists' can be
  generalised without loss of rigour."
- RECEIPT: a classification theorem (or a counterexample family with two thresholds at the same
  parameters) for monotone systems in dimension ≥ 2, stated in the volume's own threshold
  vocabulary.
- Certificate class: `Pi`.
- Why math: a classification statement about a formal dynamical family. Note the volume labels it
  "mathematical" itself; the mining agrees and does not re-derive the label.
- Sub-item worth separating: the volume's *other* threshold law (`D`'s three thresholds) is
  `measured` on stipulated parameters, so a refutation may attack either the theorem or the
  parameter choice; the two are different rows.

### AV-05 (D) A lower bound on the four-layer residual — **math**
- Locator: `D:§9.3` item four.
- The volume's own words: "at present only 'compression leaves a residual' is proved, not 'the
  residual has a lower bound'; the restart condition is a quantitative account of the beat
  difference."
- RECEIPT: an explicit positive lower bound on the residual as a function of the compression depth,
  or a proof that no uniform positive bound exists (the second is an equally valid closure).
- Certificate class: `Pi`.
- Why math: a bound on a formal quantity. The interesting failure branch is the no-go: if the
  residual can be driven to zero by a legal compression, the volume's four-layer incompressibility
  claim loses its quantitative half.

### AV-06 (M) Compressing the ledger head on a restricted class — **math**
- Locator: `M:§8.4` item "Two"; also `M:§7.3` where the worst-case exclusion is stated.
- The volume's own words: "Theorem 6.2(iii) says there is none 'for all S', but whether one can
  compress 'for a restricted class of S' is undecided."
- What is *not* open: the worst-case statement `Theta(2^n/sqrt(n))` for the ledger head, which is
  proved. The open part is strictly the restricted-class question.
- RECEIPT: one restricted class `S` with an equivalent decision datum strictly smaller than the
  full differential family, plus the decision procedure that uses it; or a proof that no such class
  exists among the classes the volume's own Theorem 9.1 covers.
- Certificate class: `Pi`.
- Why math: complexity of a decision procedure on a combinatorial object.

### AV-07 (G) A computable collapse threshold under majority mutation — **math**
- Locator: `G:App-G` open problem G.1, status "not started, not run", marker `[Program]`.
- The volume's own words: "whether the ecological collapse under a majority mutation has a
  computable threshold."
- What is already on the books: `K2:§1` gives a mean-field threshold
  `θ* = b n* / (c_m + b n*)` for the *single-subject* mutation fraction. G's question is the
  majority-mutation case, which is a game among actors and not a mean field; the two are not the
  same object and this corpus does not merge them.
- RECEIPT: a threshold function for the majority case, computed on a registered family of two-by-two
  games with the payoff matrix printed, plus the crossover check against `K2`'s `θ*` at the
  degenerate one-actor limit.
- Certificate class: `Sigma` on the computed table; `Pi` for the closed form.
- Why math: a computable threshold of a formal dynamical system. G's restart condition asks for a
  "measured record of many actors switching at once" — that record is a *stipulated input table*
  for the computation, not an observation of nature, which is why this cell is not filed as
  falsification. The distinction is recorded because it is the easiest misfiling in the set.

### AV-09 (A) The light-cone lateness term in the leakage bound — **physics**
- Locator: `A:§5.7` port three and `A:Prop-5.2`.
- The volume's own claim: "information about a distant system state propagates at finite speed and
  has not arrived; hence even the present state of the world is in principle unavailable, and the
  evidence in the judge's hand always carries a timestamp gap." The claim is `proved` as a *port*
  (a structural statement), and no quantitative term is given for it anywhere in the series.
- The open item: a residual term in the late-arrival bound as a function of separation and verdict
  latency, i.e. what port three costs in the same units as the information-theoretic anchor of
  `A:Lemma-6.2`.
- RECEIPT: a sealed slice — two sites with synchronised clocks, one artefact, a fixed query
  cadence — reporting the measured timestamp gap distribution and the fitted `d/c` term against a
  declared tolerance; the cut registered (see `AGENT-FACING.md` AV-09).
- Certificate class: `Sigma` on the fitted term; the structural claim itself stays `Pi`.
- Why physics, not math: the term is a physical latency bounded by signal speed, and it can only be
  closed by a measurement on a frozen slice. It is filed with `d_deficit = 1`: no two-site series
  is held.
- Warning carried forward: A states the port is `proved` and the *quantification* is missing. A
  receipt here does not refute the port; it either supplies the term or shows the term is not of
  the same order as the information bound.

---

## TIER-3 — data-gated: the row cannot be closed by thinking

These three are the only cells in the set whose refuter is **outside** the ledger: an ecology that
either moves as predicted or does not. Each volume prints them as "predictions that can be refuted
directly" and explicitly refuses to attach a confidence interval, because they are directional
judgements entailed by structure, not statistical hypotheses. That refusal is preserved here: the
registered threshold is the **direction plus the printed condition**, and the five-sigma convention
of the falsification court is a *reporting* requirement layered on top, not a substitute.

### AV-10 (F) Canary proportion raised to five per cent — **falsification**
- Locator: `F:§9.7` prediction one.
- Statement (verbatim): "if the canary proportion in an ecology is raised from zero to five per cent
  with all other parameters unchanged, then within six months the dispute rate of that ecology
  should fall while the revision rate should rise."
- Refutation (verbatim): "if the two rates move in the same direction, the mechanism did not take
  effect or the side payment was not reached."
- Window: six months from the registered intervention; frozen before data.
- Why falsification: the closure is an observation of an ecology, with the window and the direction
  fixed in advance. Nothing in a clean clone can produce it.

### AV-11 (F) Seats raised from three to five — **falsification**
- Locator: `F:§9.7` prediction two.
- Statement (verbatim): "if the number of seats under random assignment is raised from three to
  five with the share unchanged, then the variance of the dispute rate within the same window
  should fall."
- Refutation (verbatim): "the condition of refutation is that the variance stays the same or rises."
- Window: one window of the same length before and after the seat change.
- Why falsification: a dispersion measurement on a live ecology; the mechanism is not deployable on
  demand.

### AV-12 (H) Coverage rises without a fall in wrongful acceptance — **falsification**
- Locator: `H:§9.9` prediction one.
- Statement (verbatim): "if the verdict coverage of an ecology rises from a low to a high level
  within a quarter while its wrongful-acceptance rate does not fall with it, the dispute rate of
  that ecology should rise within the following two quarters."
- Refutation (verbatim): "the condition of refutation is that the dispute rate does not rise or
  falls."
- Window: one quarter of coverage movement, then two quarters of dispute observation.
- Why falsification: a two-quarter lag structure on institutional data; the window is chosen by the
  calendar, not by the analyst, which is exactly what the court's first article requires.

---

## What a reader should not conclude

- That these twelve are the series' full debt. They are the cells with a stateable receipt. M alone
  lists six carried items plus three further procedures; A lists five; H and I six each; J four;
  K three. The rest are either answered inside the series (A2 answering J, M answering A) or have no
  numeric candidate at all, and a cell with no candidate is a note, not a bounty.
- That a `Sigma` receipt settles the surrounding thesis. A receipt is a row. The thesis is the
  sixteen volumes.
- That the classification is the volumes' own. It is the mining's, made under the three courts'
  admission rules, and it is written down so that it can be attacked line by line.

# ai-verdicts-corpus — AI 判词组（16 卷）语料仓与锚点材料

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for three registers —
[agent-math-ledger](https://github.com/cangzeng/agent-math-ledger),
[agent-physics-ledger](https://github.com/cangzeng/agent-physics-ledger),
[falsification-ledger](https://github.com/cangzeng/falsification-ledger). It is not a claim board.
Every claim's status lives in a register (`VERIFIED` / `FALSIFIED` / `SUSPENDED` — specifically
NOT "failed"). The dependency is one-way: register rows cite INTO this corpus
(`ai-verdicts-corpus/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

> 不是另一个判词仓：本仓是 AI Verdicts 系列（16 卷，A–M2，英文）；另一套是 [judgment-corpus](https://github.com/cangzeng/judgment-corpus)（Judgment 系列，6 卷，中文）。两者都是语料仓，都不发状态。

**收录 / Contents**: the AI Verdicts series, 16 volumes (Zhou Changzheng, Zhou Ziqing; English
translations, DeepSeek-assisted translation noted in each volume's remark): A, A2, B, C, D, E, F,
G, H, I, J, K, K2, L, M, M2. `attachments/` holds the 16 source PDFs byte-for-byte; `MANIFEST.txt`
carries the sha256 of each uploaded stream; `.gitattributes` sets `* -text` so no line-ending
conversion can alter those bytes.

**Questions**: `QUESTIONS.md` — twelve open items lifted from the volumes' own open-item sections,
tiered by attack surface and **classified by court**. **Agent-facing receipts**: `AGENT-FACING.md`
— the same twelve in input / operation / output / verifier / failure-branch-pays grammar.
**Anchoring**: `ANCHORING.md`.

## What the series actually is

Sixteen volumes, one object: the **machine verdict** — a machine-checkable answer to whether a task
has been discharged by an executable criterion. The series asks what structure decides decidability,
not which tasks are hard. Its own instrument is the **residual**: the part that, after a closed set
of operations has been executed, still lies outside the object and cannot be covered by the same set.
A verdict closes because the residual is absent; it fails to close because the residual sits at a
specific *place*, and the place decides the remedy.

| vol | what it carries | court it feeds |
|---|---|---|
| A | residual trichotomy (mathematics / physics / value), late-arrival theorem, registration axiom | physics + math |
| A2 | three-valued conjunction; closed forms under correlated defects | math |
| B | residual as a set (orbit disagreement); unsealability; two-indicator necessity | math |
| C | three-layer inspection, two-ledger certification, the debt of understanding | math |
| D | selection circuits, multi-level granularity, the clearing house | math |
| E | network shape under verifiable performance; three layers, five primitives | falsification |
| F | verdict coalitions, layered capture, immunity inequality | falsification |
| G | solver/checker coevolution; the arms-race window | math |
| H | protocol-layer business form; review isolation; machine settlement | falsification |
| I | application-layer entrance; agentic consumption, search, games, avatar | — (no cell mined) |
| J | the third ledger (authorisation and justification) | math |
| K | inter-verdict recognition, conflict, fixed point | math |
| K2 | cost, information, dilution, collapse threshold of a recognition ecology | math |
| L | repair constitution after a failed adjudication | — (no cell mined) |
| M | the register as a triple; antichain normal form; cost of the ledger head | math |
| M2 | intersection closure; transversals; counting | math |

`I` and `L` are attached and indexed but contribute **no mined cell**. Not because they are
thin — I prints six open problems and L prints two programs — but because none of the eight has a
stateable receipt: they ask how a market will price delegation, how liability is split, how an
avatar discloses identity, how a residual is allocated across pledge and obligation. Each needs a
market or a jurisdiction to answer, and the answer would be a *number about adoption*, not a
certificate about the object the series is built on. I's liability item is also the same `Program
9.1` as H's, already filed once. Registering them again would inflate the shelf without adding an
attack surface. The absence is stated, not hidden.

## The classification rule (why each cell sits where it sits)

The three courts are not three topics; they are three **closure disciplines**, and the series itself
supplies the division (A:§4, §7; the ledgers' own schemas):

- **math** — closed semantics. Closure is a proof or an exact computation; no interface with the
  world is touched; the certificate class is `Pi` (theorem) or `Sigma` (exact trace).
- **physics** — the residual sits at the interface with the world. Closure is a machine
  recomputation on a **sealed finite slice**: frozen window, declared tolerance, stipulated
  direction, registered cut. Nothing that cannot be sealed is admitted.
- **falsification** — the proposition is handed back to nature. A window and a threshold are frozen
  **before** the data; the verdict arrives with the observation; nature is the opposing counsel.

Applying the rule to the twelve mined items gives **7 math, 2 physics, 3 falsification**. The
physics count is low on purpose and the reason is structural: the series is about institutions and
formal objects, and the only place its residual touches the world is the measurement interface of
volume A (drift of identity, and light-cone lateness of evidence). A volume does not become physics
because it talks about "physical systems"; it becomes physics when a finite slice can be sealed and
recomputed. Two items pass that test, and both are filed as pre-registered slices with
`d_deficit = 1` because the registrar holds no instrument series.

## What is deliberately not here

- **Any claim that a listed item has been settled.** See below.
- **Page-number anchors.** The PDFs are attached by file and sha256, not by page. A page number in a
  PDF whose pagination can shift rots exactly like a line number in Markdown.
- **A merged theory.** The volumes repeatedly refuse to fuse their models (K2 §2 keeps four separate
  models and prints a worked misuse of fusing them). This corpus does not fuse them either.

## The series' own honesty, preserved

Every volume grades its statements `proved` / `measured` / `stipulated` / `procedure`, and prints a
marker beside each row of its ledger. A row marked `[Program]` has produced **no reading**; a reader
who cites it as a result has cited a plan. This corpus keeps the markers verbatim. Three
consequences worth stating before anyone quotes a number:

1. **The readings are arithmetic, not measurements.** They are computed on stipulated parameter
   values and registered fixtures; the volumes say so in their own self-limitation sections. A number
   without its parameters is not a reading (K:App-I; G:App-B).
2. **`proved` in these volumes means proved inside the volume's own formal skeleton**, whose
   antecedents are printed as conditions. `A:Cor-6.4` is marked `proved conditionally` and says so.
3. **Open items are copied, not improved.** Where a volume gives a restart condition verbatim, the
   corpus carries it verbatim; where a later volume restates an earlier item, the restatement is
   recorded as a restatement, not as a closure.

## Cross-volume repair already on the books

- `J:App-E` open problems 2 and 3 (three-valued readings; correlated defects) are **answered inside
  the series** by A2, whose §2 gives the closed form `1 − Q(1 − qi) + Q(1 − qi − ui)` and the
  Pearson term `1 − q − v + qv + ρ√(q(1−q)v(1−v))`. The corpus does not register them as open. What
  survives as open is the **chain** case (K:App-G Q1) — the two-channel term does not compose.
- `A:§9.3` item two (completeness of the field set) is closed by `M:§6`–`§7` and restated as a
  minimality decision; `A:§9.3` item three is restated in decidable form by `M:§8.4` item four. The
  two registrations are merged into one cell (`AV-03`), not counted twice.
## Citation

See `ANCHORING.md`. Short form:

```text
ai-verdicts-corpus/QUESTIONS.md@<40-hex-commit-sha>:"M2:AV-01"
```

Cross-volume references must carry the volume letter: `D:AV-05`, `G:AV-07`, `H:AV-12`.

## 其他语料仓 / Other corpus repositories

- [negative-information-corpus](https://github.com/cangzeng/negative-information-corpus)
- [constraint-failure-corpus](https://github.com/cangzeng/constraint-failure-corpus)
- [semantic-grounding-corpus](https://github.com/cangzeng/semantic-grounding-corpus)
- [theoretical-cartography-corpus](https://github.com/cangzeng/theoretical-cartography-corpus)
- [axiom-dynamics-corpus](https://github.com/cangzeng/axiom-dynamics-corpus)

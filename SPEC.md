# HOWL — a consequence-based description-logic reasoner

**Status:** Approved for implementation 2026-08-17. Amended since, each amendment reviewed and
accepted on its own (§5.3, §5.4, §5.5). `el` and `el++` are built and released (v0.1.0, 2026-10-06).
`sriq` is specified in §5.5 (accepted 2026-10-08) and not yet built. The execution trigger
**fired**: MOOSE's Living Ontology needs the engine behind its `TBoxReasoner` port, where a stub
capped what the system could validate ([§8.4](#84-the-moose-tboxreasoner-port),
[§13](#13-execution-trigger)). That consumer, not the originally anticipated Trivyn pipeline stages,
is what v0 was designed against.

**One line:** HOWL is a sound-and-complete, consequence-based (saturation) description-logic
reasoner written in [SLOP](https://example.invalid/slop), designed as a sibling to
[GROWL](../growl). GROWL *materializes* an OWL 2 RL ontology; HOWL *classifies* a description
logic — it computes the complete subsumption hierarchy and consistency of a TBox, including
entailments that forward-chaining materialization structurally cannot see.

> The name: **GR-OWL** and **H-OWL** both carry "OWL". GROWL is the RL materialization engine;
> HOWL is the DL classifier. "HOWL = **Horn OWL**" fit the first targets, `el` and `el++`, which
> are *Horn* fragments. `sriq` ([§5.5](#55-the-sriq-calculus)) is not Horn, but its calculus is
> still deterministic saturation, the sweet spot this design is built around.

---

## Table of contents

1. [Overview](#1-overview)
2. [Motivation](#2-motivation)
3. [Scope, and "when is it a DL reasoner?"](#3-scope-and-when-is-it-a-dl-reasoner)
4. [Calculus: consequence-based saturation](#4-calculus-consequence-based-saturation)
5. [Fragment roadmap](#5-fragment-roadmap)
6. [Architecture](#6-architecture)
7. [Verification & contracts](#7-verification--contracts)
8. [Relationship to GROWL](#8-relationship-to-growl)
9. [CLI & interface sketch](#9-cli--interface-sketch)
10. [Testing strategy](#10-testing-strategy)
11. [Repository layout](#11-repository-layout)
12. [Milestones & acceptance criteria](#12-milestones--acceptance-criteria)
13. [Execution trigger](#13-execution-trigger)
14. [Non-goals](#14-non-goals)
15. [Open questions](#15-open-questions)
16. [Glossary & references](#16-glossary--references)

---

## 1. Overview

HOWL and GROWL are two engines that reason over the same OWL 2 ontologies but provide **different
reasoning services**:

| | GROWL | HOWL |
|---|---|---|
| Service | **Materialization** — forward-chain sound consequences (mostly ABox/schema edges) | **Classification** — complete subsumption hierarchy + consistency of the TBox |
| Method | Rule-based semi-naive fixpoint over RDF triples | Consequence-based saturation over derived axioms |
| Logic | OWL 2 RL (a DL-*derived* rule fragment / DLP) | A named description logic (EL → OWL 2 EL → SRIQ object fragment, [§5](#5-fragment-roadmap)) |
| Completeness | Sound; deliberately incomplete for OWL-DL | Sound **and complete** for its target fragment |
| Best at | Enrichment (materializing edges), bulk ABox reasoning | Defined-class subsumption, coherence of definitions and mappings |

The two are **complementary, not competing**. HOWL classifies → emits inferred `subClassOf`
axioms as RDF → GROWL materializes/enriches over the enlarged schema. They compose **through RDF,
never through shared internal state** (see [§8](#8-relationship-to-growl)).

---

## 2. Motivation

GROWL is an excellent RL materialization engine, and for Trivyn's current, primitive-class
BFO/CCO-shaped output it is sufficient. HOWL exists to cover the one thing RL *cannot do by
construction*: reason about **defined classes** — classes whose membership is determined by
necessary-and-sufficient conditions, typically genus-differentia definitions using existential
restrictions (`C ≡ D ⊓ ∃r.E`).

RL/materialization cannot introduce existential successors and cannot compute class-level
subsumption through them, so it silently misses subsumptions of exactly this shape. HOWL is the
tool that sees them.

Where this pays off in Trivyn's pipeline (established in prior design discussion):

- **Generation QA.** Classify the *generated* ontology with a complete reasoner and **diff
  inferred-vs-intended hierarchy**. This catches generator bugs RL can't surface: unintended
  subsumptions from restriction interactions, accidental equivalences (two classes collapsing
  because their restriction sets are logically identical), and over-commitment / unsatisfiability
  beyond the RL smoke test. *Value scales with how much defining logic the generator emits.*
- **Alignment repair (the stronger case).** Alignment *combines* ontologies, which is precisely
  when latent incoherence surfaces. HOWL checks the coherence of `O₁ ∪ O₂ ∪ mappings` and supports
  reasoner-based **minimal mapping repair** (justification/MUPS computation + hitting set).
  Precedent: LogMap is built around an embedded reasoner doing exactly this. BFO/CCO's heavy
  disjointness axioms are what give the reasoner teeth here.

### 2.1 The v0 goal: validate an ontology in reasonable time

The concrete job for the first version is **fast coherence validation** — decide whether an
ontology is consistent and surface *every* unsatisfiable class — or, when the ontology turns out
inconsistent, say so and stop, since then every class is vacuously unsatisfiable
([§6.2](#62-data-model)) — and return the answer in a time
that fits an authoring/CI loop. Classification is the *mechanism*; validation is the *point*.

The EL family is the right v0 fragment precisely because it makes this achievable (the exact
sub-fragment is pinned down in [§5.2](#52-the-exact-v0-language); every property below holds for it
a fortiori, since it is a subset of EL++):

- **PTIME.** EL++ subsumption is polynomial — no exponential blow-up to tame.
- **CB scales.** The consequence-based approach is what lets ELK classify GALEN in well under a
  second and full SNOMED CT (~300k classes) in a few seconds on a laptop. That is the performance
  envelope HOWL aims into.
- **It covers the validation-relevant incoherence.** Unsatisfiability from disjointness interacting
  with existential structure — exactly what GROWL's RL smoke test cannot see — lives inside EL++.

So "validate in reasonable time" is not a goal bolted onto a classifier; it *is* the v0 deliverable,
and EL++ is chosen to hit it. Here "validate" means **semantic coherence**, not syntactic
profile-conformance — the latter is a cheap gate that also drives profile auto-selection
([§5.1](#51-profiles-are-selectable)).

> **Honest scoping.** For the *primitive*-class core (subClassOf, disjointness, inverses,
> domain/range, transitivity), GROWL's `--validate` on the merged graph already catches much of the
> disjointness-driven incoherence in **both** stages today. HOWL's *incremental* value is exactly
> (a) existential/defined-class-driven entailments RL can't see, and (b) *minimal* repair via
> justifications rather than mere witnesses. See [§13](#13-execution-trigger).

---

## 3. Scope, and "when is it a DL reasoner?"

The label "DL reasoner" is earned on the **service axis**, not the expressivity axis. Two
independent axes are often conflated:

- **Service axis:** *materialization* → *classification / consistency / satisfiability /
  realization*. **This is what flips the label.**
- **Logic axis:** EL vs SRIQ vs SROIQ. This only decides *which* DL you are a reasoner *for*.

ELK (EL) and HermiT (SROIQ) are both "DL reasoners" without qualification, because each **decides
the standard problems, completely, for a named logic**. By that standard:

- **GROWL is *not* a DL reasoner** — it materializes and is deliberately incomplete; RL/DLP is
  engineered precisely to sidestep the decision problems. Its lineage is DL; its service is not.
- **HOWL is a DL reasoner from v0** — a sound-and-complete classifier for the EL fragment named
  exactly in [§5.2](#52-the-exact-v0-language) — even though EL is the least expressive rung. Note
  the label is earned by being complete for a **named** logic, which is why §5.2 has to name it
  precisely rather than gesture at "EL++": "complete for roughly EL++" earns nothing.

### 3.1 The litmus test (also the v0 acceptance criterion)

Give the tool:

```
Parent  ≡ Person ⊓ ∃hasChild.Person
Mother  ⊑ Person ⊓ ∃hasChild.Person
```

and ask whether `Mother ⊑ Parent`. It is entailed, but only derivable *through the existential on
the defining side* — exactly what materialization cannot see. **If HOWL derives `Mother ⊑ Parent`,
it is a DL reasoner. If it can't, it is still a materialization engine.** GROWL cannot; HOWL's
CB-EL completion must.

### 3.2 Terminology discipline

- **"a DL reasoner"** — true from **v0** (complete for *some* DL).
- **"an OWL 2 DL reasoner"** — earned by no planned rung (`sriq` has no datatypes, class nominals
  or keys), and not earned by a SROIQ(D) calculus alone.
  OWL 2 DL is the OWL 2 *structural language* satisfying its global restrictions under Direct
  Semantics; it **closely corresponds to and extends** SROIQ, which by itself provides neither
  datatypes nor punning, while OWL 2 additionally gives semantics to constructs such as keys.
  "OWL 2 DL is SROIQ(D)" — an earlier draft's phrasing — would let a future implementer treat a
  conventional SROIQ(D) calculus as sufficient without checking the full construct surface or the
  global restrictions. Define each rung's coverage construct-by-construct, not by the label.

---

## 4. Calculus: consequence-based saturation

HOWL is **consequence-based (CB)**: it derives entailed axioms *forward*, saturating a set of
consequences to a fixpoint — as opposed to **tableau**, which refutes by constructing/branching a
model.

**Why CB and not tableau:**

- CB *is* a fixpoint. GROWL's `engine-run` (semi-naive delta iteration with dedup, worker fan-out,
  iteration cap, cancellation) is already the right control skeleton — the fact type changes, the
  loop does not.
- Tableau requires model construction, non-deterministic case splits, backtracking, and blocking
  for termination — none of which fit SLOP's forward-fixpoint model or its Z3 weakest-precondition
  contract posture.
- Modern performance lives in CB: **ELK** (EL, massively parallel), **Sequoia** (CB SROIQ),
  **Konclude** (saturation-heavy hybrid, the ORE performance leader).
- CB decomposes naturally into **contexts** (one per concept in `el`; one per core in `sriq`'s
  calculus), which maps directly onto GROWL's fork-join worker model (see
  [§6.6](#66-parallelism-context-based)).
- CB stays deterministic beyond Horn logics. [TGH21]'s calculus handles disjunction and equality
  by ordered resolution inside contexts ([§5.5](#55-the-sriq-calculus)), with no case splits and
  no backtracking.

---

## 5. Fragment roadmap

The **fragment** is the real decision; the calculus family (CB saturation) is fixed. Each rung runs
the published calculus its logic needs. `el` and `el++` are Horn and polynomial. `sriq` is
[TGH21]'s clause calculus, which handles disjunction and equality by ordered resolution in
contexts. It is still deterministic saturation: no backtracking and no model search.

| Rung (`--profile`) | Logic | Worst case | Calculus it cites | Adds over `el` | Status |
|---|---|---|---|---|---|
| **`el`** (v0) | **ELH<sub>⊥</sub><sup>R+</sup> + domain/range + ABox** ([§5.2](#52-the-exact-v0-language)); `¬` in a superclass, domain or range is taken by rewriting, so the logic is unchanged | PTIME | [BBL05], [BBL08]; [§5.3](#53-the-abox-reduction-is-sound-and-complete) | — | **implemented; the default** |
| **`el++`** | the **OWL 2 EL object fragment**: SROEL(⊓,×) without products on the left ([§5.4](#54-the-el-calculus)) | PTIME | [Krö10] Theorem 2 (Ksc); [§5.4](#54-the-el-calculus) | nominals (`ObjectOneOf` of one, `ObjectHasValue`), `ObjectHasSelf`, reflexive roles, `SameIndividual`/`DifferentIndividuals`, negative assertions, `owl:bottomObjectProperty`. Datatypes, keys, anonymous individuals and `owl:topObjectProperty` outside a super-role stay omissions | **implemented** ([§5.4](#54-the-el-calculus)) |
| **`sriq`** | **SRIQ object fragment with an ABox** ([§5.5](#55-the-sriq-calculus)) | 2ExpTime without an ABox (SRIQ's own); with one, [TGH21] Theorem 5 bounds it only triple-exponentially in the chain-eliminated ontology | [Sim12] Theorem 3, then [TGH21] Theorems 1 and 2; [§5.5](#55-the-sriq-calculus) | inverses, `∀`, unions, full negation, qualified number restrictions, `ObjectHasSelf`, every OWL 2 DL property characteristic, `SameIndividual`/`DifferentIndividuals`, negative assertions. Class nominals, datatypes, keys, anonymous individuals and the universal role stay omissions | **implemented**, single-threaded, under a clause budget (M5, [§12](#12-milestones--acceptance-criteria)) |

**The ladder is almost a chain.**
- `el ⊂ el++`.
- `el ⊂ sriq`, because the gate already enforces regularity.
- `el++` and `sriq` are incomparable. `el++` has nominals, and `sriq` has inverses, unions and
  counting.
- A later **`sroiq`** rung would add class nominals to `sriq`'s calculus, which [TGH21] already
  covers, and would contain both. It is not planned. [§5.5](#55-the-sriq-calculus) is built so that
  it can be added without a rewrite: constants, the root context and the Nom rule are there from the
  start.

**Earlier drafts.**
- **v1 was first Horn-SHIQ.** That logic has no role chains, so it does not contain v0, and an
  ontology with both a chain and an inverse was inside no rung.
- **Then v1 was `horn-sriq`,** a Horn rung below `sriq`. It was dropped on 2026-10-08. With one
  calculus for both, it would have run at the same speed and with the same worst case: chain
  elimination is exponential in depth before an exponential calculus, Horn or not. So it would only
  have been a stricter gate, which a lint does better.
- **The `Profile` value `profile-horn-sriq` keeps its slot** in the published C and Rust enums,
  permanently unavailable, so the 0.1.0 ABI is not renumbered
  ([§5.1](#51-profiles-are-selectable)).

**Each rung is named by its logic, never by a wider label** (Constraint f8ee2abd), and each cites
the calculus it is complete for. Adding **any one** of inverses, `∀` on the right, functionality,
`≥ 2` or disjunction to EL makes reasoning ExpTime-complete ([BBL05] Thms 6–11; [BBL08] Thm 3;
[KRH13] Thms 6.8, 6.9). So `el` and `el++` are the rungs with a fixed polynomial cost class, and
that is why `el` is the default ([§5.1](#51-profiles-are-selectable)).

`sriq`'s calculus is **pay-as-you-go** ([Bate+18] Props 11, 12; [TGH21] Theorem 6). On ELH input it
is polynomial, and on EL input its inferences correspond linearly to [BBL05]'s.

**Why SRIQ and not SROIQ at the top.** Measured on the target ontologies (2026-09-30):

| Ontology | Smallest DL | Why it is not Horn | Nominals / counting |
|---|---|---|---|
| BFO-core | SHIF | only 22 positive unions (domain/range, `∀`-fillers) | none / ≤ 1 only |
| CCO (merged) | SRIF(D) | only 29 positive unions | none / ≤ 1 only |
| RO | SROIF(D) + 25 SWRL rules | 25 unions and one 9-individual `oneOf` (an IAO metadata class) | that `oneOf` / ≤ 1 |
| OBI | SROIQ(D) | 124 axioms | 150 Horn `hasValue` / 2 qualified `= 1` |

The BFO family needs no class nominals and no counting beyond functionality. Functionality
combined with disjunction already needs equality reasoning, so **SRIQ is the least logic complete
for BFO, CCO and RO**. RO's one `oneOf` is IAO metadata, a 9-individual curation-status list. OBI
is the only one of the four that uses nominals in earnest.

Class nominals are the step from `sriq` to `sroiq`. It is smaller than it looks:
- the ABox already brings constants, the root context and the Nom rule into `sriq`
  ([§5.5](#55-the-sriq-calculus));
- what `sroiq` would add is the gate and the evidence.

It stays unplanned until a consumer needs it, and OBI would be the first. No consequence-based
calculus handles datatypes, so OWL 2 DL itself stays out of reach ([§14](#14-non-goals)).

**The approximation mode is shelved.** It was planned as a bridge to `sriq`'s non-Horn residue,
off by default and **not a profile**:
- a lower bound weakens `A ⊔ B` to its least named common subsumer, and its findings are sound;
- an upper bound strengthens the theory ([PAGOdA] Thms 5.5, 5.14) and can certify *coherent*.

With `sriq` scheduled it has no residue left to bridge in the BFO family. Letting a run with omitted
axioms report *coherent* would amend the Constraint "only a complete run may report coherent", so
reviving the mode would need its own plan.

**Sources.**
- [Kaz09] Kazakov, *Consequence-Driven Reasoning for Horn SHIQ Ontologies*, IJCAI 2009. It is the
  Horn calculus an earlier draft cited for v1; no rung uses it now.
- [Bate+18] Bate, Motik, Cuenca Grau, Tena Cucala, Simančík, Horrocks, *Consequence-Based
  Reasoning for Description Logics with Disjunctions and Number Restrictions*, JAIR 63, 2018.
- [TGH21] Tena Cucala, Cuenca Grau, Horrocks, *Pay-as-you-go consequence-based reasoning for the
  description logic SROIQ*, Artificial Intelligence 298 (2021), 103518. [TGH18] is its IJCAI 2018
  paper (arXiv:1805.01396).
- [Sim12] Simančík, *Elimination of Complex RIAs without Automata*, DL 2012.
- [KRH13] Krötzsch, Rudolph, Hitzler, *Complexities of Horn Description Logics*, ACM TOCL 14(1), 2013.
- [PAGOdA] Zhou, Cuenca Grau, Nenov, Kaminski, Horrocks, JAIR 54, 2015.
- [BBL05], [BBL08] and [KKS12] as in [§5.3](#53-the-abox-reduction-is-sound-and-complete);
  [Krö10] and [JAR14] as in [§5.4](#54-the-el-calculus). An earlier draft cited [KKS12] for `el++`;
  its completeness theorem covers ELO only, so it does not cover the rung's combination.

### 5.1 Profiles are selectable

Higher profiles must be **selectable**, not baked in. The rungs differ only in their *calculus* —
the rule set plus its normal form and saturation-state variant — while sharing the front-end
(parse, RDF→axiom), the fixpoint driver ([§6.5](#65-the-fixpoint-driver-shared-substrate)), and the
output stage. A profile is therefore a **pluggable component** behind a stable interface:

```lisp
;; What the caller asks for. `auto` is not a Profile: it resolves to one, per ontology.
(union ProfileSelection
  (auto)
  (explicit Profile))

;; The selectable unit, one per rung of §5's ladder, in the fixed tie-break order.
;; Each profile supplies its own normalization + rule set; the driver and I/O are shared.
(enum Profile
  profile-el             ; ELH⊥R+ + domain/range + ABox, exactly §5.2, positive ¬ rewritten (implemented)
  profile-el-plus-plus   ; the OWL 2 EL object fragment, §5.4 (implemented)
  profile-horn-sriq      ; dropped 2026-10-08 (§5): always unavailable; the slot keeps 0.1.0's ABI
  profile-sriq)          ; SRIQ object fragment with ABox, §5.5 (not OWL 2 DL: no datatypes, no class nominals)

;; Threaded through config beside worker-count / max-iterations / cancel-ptr:
;;   (selection ProfileSelection)   ; default: (explicit profile-el)
;;   (strict-profile Bool)          ; refuse (vs. report) on out-of-profile constructs; CLI only

;; A request for a rung that is not built is refused, never run as another rung:
;;   Fault::unavailable Profile     ; CLI exit 3
```

**Selection:**

- **The default is `explicit el`, on every surface** (CLI, C, Rust, the port). HOWL is a runtime
  system, and `el` is polynomial. Under an `auto` default, one inverse added to an ontology would
  silently move every default run into an ExpTime calculus. And a default run's theory never
  changes under an upgrade: a new rung changes results only for callers who ask for it. Nothing is
  hidden. An ontology outside `el` is still reported *inconclusive*, with every omitted axiom listed
  ([§6.2](#62-data-model)). (An earlier draft made `auto` the default.)
- **Explicit:** `--profile el|el++|sriq`, much as `robot reason --reasoner ELK|HermiT`.
  An explicit request runs **exactly** that calculus, or is refused as `unavailable` if it is not
  built. `horn-sriq` is refused that way permanently, and its message names `sriq`. A future
  `sroiq` value is appended after `profile-sriq`, never inserted. Running `el` in its place would classify a smaller theory than was asked for and report
  it under the wrong name. `select-profile`'s and `profile-implemented`'s postconditions pin both
  halves (`src/select.slop`).
- **`auto`** (an opt-in, `--profile auto`): run the cheap *syntactic* profile check first, then
  pick the **cheapest implemented calculus complete for the ontology's actual constructs**. The
  gate tests membership in **HOWL's implemented language, not in OWL 2 EL**. The two are not the
  same set ([§5.2](#52-the-exact-v0-language)), and testing the wrong one is precisely how an
  incomplete run gets reported as a complete one.

  `auto` gates under each built rung in the order `el < el++ < sriq`, which is by cost, and runs
  the first that leaves nothing out of profile. If every rung leaves something out, it runs the one
  that leaves the fewest logical axioms out, a tie going to the earlier rung (`choose-auto`,
  `src/select.slop`, whose postconditions pin the cases). Unresolved imports, missing
  declarations and undeclared properties are the same under every rung, so they never decide.
  The counts are the gate's. S1's size guard ([§5.5](#55-the-sriq-calculus)) is a limit on a
  run, not a language, so it never decides.

  **The step-down (owner, 2026-10-13; slice 11b).** A rung can contain an ontology and still be
  too expensive for it: OBI is inside `sriq`'s language, and `sriq`'s run on it outgrows any
  reasonable memory (M5 (c)). So when `auto`'s rung is `sriq` and `sriq`'s run stops at its
  clause budget ([§5.5](#55-the-sriq-calculus), "The production run": its stored clauses, or one rule
  instance's choices) with nothing definitive (no
  inconsistency and no unsatisfiable class), `auto` reruns the input under the same rule
  restricted to `el` and `el++`, and reports that run.
  - **The definitive finding wins.** A run stopped at the budget that found an inconsistency or an
    unsatisfiable class is reported as it stands, because that finding is sound
    ([§6.2](#62-data-model)) and the rerun might lose it.
  - **The round cap does not step down.** It is the caller's limit, and it binds whichever rung
    runs. Only the clause budget says the calculus is too expensive for this input.
  - **What the report shows.** Its `profile` line names the rung that answered, and its coverage
    is that rung's, so the axioms that rung omits make the step-down inconclusive. The report
    grammar is unchanged. The CLI prints one line on stderr when `auto` steps down, which is never
    part of a report.
  - **It is reproducible.** The budget counts clauses, not time, so the step-down is a function of
    the input, and reports stay identical across runs and worker counts
    ([§6.8](#68-determinism-binding)).
  - **What it costs.** An `auto` run that chose `sriq` keeps an owned copy of the decoded input
    until the run ends, to prepare the rerun from (`StepDown`, `src/howl.slop`).
  - **`--strict`** refuses the rerun when its rung omits anything, as it would any run.
  - **Explicit `--profile sriq` never steps down.** It obeys the same budget and reports
    `resource-limit`, which is inconclusive unless the run found something definitive.
- **The report states the resolved profile** (`profile el`, [§6.7](#67-output--classification)).
  A report is a function of (input, budget, profile). Its findings are complete for that rung's
  logic and no other.
- **The top rung widens the ladder; it does not make selection total.** `sriq` is complete for
  the **SRIQ object fragment with an ABox**, a superset of `el` but not of `el++`. So once it is
  built, `auto` reaches a complete answer for ontologies wholly inside one rung. Class nominals,
  datatypes beyond the data lemma, and keys stay outside it ([§14](#14-non-goals)), so those inputs
  remain partial runs under the rule below.
  - Saying the top rung makes selection "total", as an earlier draft did, would license treating
    its presence as a guaranteed complete fallback.
  - **Before `sriq` was built there was no such rung:** an ontology outside `el` and `el++` had
    nothing to escalate to, and the run was inconclusive ([§6.2](#62-data-model)), never "coherent".
  - Since slice 11b, `auto` runs under `sriq` an ontology that uses inverses or functionality and is
    otherwise inside `sriq`, rather than reporting it inconclusive (unless the step-down applies).
  - The default stays `el`.

  **Selection is whole-ontology membership in a single implemented profile — never a union.** Pick
  the cheapest implemented profile that contains *every* construct in the ontology. If none does,
  the run is partial — and **which** profile it runs under is fixed by rule, not left open: choose
  the one that leaves the fewest logical axioms omitted, breaking ties by the fixed profile order
  (el < el++ < sriq). Without that rule two conforming implementations classify different
  sub-theories of the same input and return different findings — both sound, neither reproducible,
  and [§6.8](#68-determinism-binding) violated across implementations rather than across runs. It
  matters because the ladder is not quite a chain: `el++` is **incomparable** with `sriq`. An
  ontology with both a class nominal (`el++`, not `sriq`) and an inverse (`sriq`, not `el++`) is
  inside neither. "Escalate when constructs span fragments" would have an implementation pick one
  and silently drop the other's constructs. (An earlier Horn-SHIQ v1 left a worse case: every
  chain-plus-inverse ontology, RO and CCO among them, was inside no rung. `sriq` contains them.) Contrast GROWL, which has *no* complete-for-DL rung at all: RL and EL are
  incomparable islands, which is exactly why you cannot simply "switch on EL" inside an RL engine.
- **Safety.** Choosing a profile *weaker* than the ontology needs makes HOWL **incomplete** for it —
  it may miss entailments and, critically for validation, **miss an incoherence**. So an
  out-of-profile construct is never cosmetic: encountering one records the axiom in
  `coverage.omitted` ([§6.2](#62-data-model)), which no command may report as **coherent**. It may
  still report **incoherent** from that same run — a derived contradiction is definitive whatever
  the coverage ([§6.2](#62-data-model)'s verdict rule).
  `--strict` controls only whether HOWL *refuses to run* (`Fault::refused`, exit `2`) or runs and
  returns an explicitly partial result; it does **not** control whether the run counts as complete,
  and there is no flag that makes it count. This is the "fragment drift" hazard from GROWL's smoke test, made explicit and
  structurally unable to pass silently.

The selection seam was built with only `profile-el` behind it, because a dispatch point left in
place is far cheaper than one retrofitted later. `prepare-decoded` (`src/howl.slop`) resolves the
profile before the gate and refuses an unbuilt one. `prepare-in-profile` dispatches all three
built rungs.

### 5.2 The exact v0 language

The v0 calculus is complete for exactly the language below — no more. This is the set the syntactic
gate in [§5.1](#51-profiles-are-selectable) tests membership in, and the set
[§6.2](#62-data-model)'s `NormAxiom` can represent. Where those three disagree, this section wins.

**Concepts** (`A` a concept name, `r` a role name):

```
C, D  ::=  ⊤  |  ⊥  |  A  |  C ⊓ D  |  ∃r.C
```

**Axioms** (`C ≡ D` and `DisjointClasses` desugar during normalization, [§6.3](#63-normalization)):

```
TBox   C ⊑ D    |    C ≡ D    |    DisjointClasses(C₁, …, Cₙ)
RBox   r ⊑ s    |    r₁ ∘ … ∘ rₙ ⊑ t  (n ≥ 2)    |    domain(r) ⊑ C    |    range(r) ⊑ C
ABox   C(a)     |    r(a,b)
```

**Negation in positive positions is accepted by rewriting, before the gate.** `¬E`, with `E` a
concept of the grammar above, may be the whole filler — or a top-level conjunct of it — of a
superclass, a domain or a range. Such an axiom says only that something is *empty*, which is `⊥` on
the right of an ordinary GCI:

| Accepted input | Rewritten to (no fresh names) |
|---|---|
| `C ⊑ P ⊓ ¬E` | `C ⊑ P`, `C ⊓ E ⊑ ⊥` |
| `domain(r) ⊑ P ⊓ ¬E` | `domain(r) ⊑ P`, `∃r.⊤ ⊓ E ⊑ ⊥` |
| `range(r) ⊑ P ⊓ ¬E` | `range(r) ⊑ P`, `∃r.E ⊑ ⊥` |

`P` is the remaining conjuncts in their written order; when there are none (the filler is `¬E`
alone) no positive axiom is emitted. Several `¬E` conjuncts give several `⊥` axioms. An equivalence
is split into its two inclusions first, so `B ≡ ¬A` contributes its forward half `B ⊑ ¬A` and omits
the backward `¬A ⊑ B`.

- **The logic does not grow; the accepted syntax does.** The rewritten theory `T_¬` has the signature
  and the models of `T` ([§5.3](#53-the-abox-reduction-is-sound-and-complete) L0), and `T_¬` is
  in the grammar above. BFO, CCO and RO use exactly this shape — `domain`/`range` =
  `BFO_0000004 ⊓ ¬BFO_0000006`, *independent continuant that is not a spatial region* — and OBI
  uses `CL_0000001 ⊑ ¬∃r.E`.
- **It runs before every gate condition, and that placement is the point.** Regularity, the
  range/composition condition below and the declaration check all judge `T_¬`. A negative range
  there is the GCI `∃t.E ⊑ ⊥`, which range elimination never touches, so it imposes nothing on a
  chain's last role; only `P` is a range. Rewritten after the gate, `range(t) = A ⊓ ¬B` would demand
  `A ⊓ ¬B` of every chain into `t`, refusing chains `T_¬` admits.
- **Whole axioms or nothing.** The rewrite applies only when every piece — `C`, each `E`, each
  conjunct of `P`, and the role — is in the fragment. Anything else passes through unchanged and is
  omitted as written, so an omission always shows the user's own axiom, never a piece of it.
- **Everywhere else `¬` stays out:** under `∃`, in a union, on the left of `⊑`, as a
  `DisjointClasses` member, in `∀r.¬E` (which is `¬∃r.E` on the right, and the next equivalence of
  this kind to take), and in a class assertion `(¬B)(a)` (which is `{a} ⊓ B ⊑ ⊥` and would touch
  the ABox reduction).
- **This is outside OWL 2 EL's syntax.** `ObjectComplementOf` is not in the profile at all, so an
  input using it is no OWL 2 EL document, although `T_¬` is one. ELK is a differential oracle for it
  only as far as its capability probes show ([§10](#10-testing-strategy)).

**ABox forms are exactly those two.** The remaining assertion vocabulary is classified explicitly,
because "ABox axioms are in v0" is not a grammar:

| Assertion | Status |
|---|---|
| `C(a)`, `r(a,b)` | **in v0** — encoded as concepts, below |
| `owl:sameAs`, `owl:differentFrom`, `AllDifferent` | **out-of-profile** in `el` — equality is what the nominal-free encoding deliberately lacks (`el++` and `sriq` take them) |
| Negative property assertions | **out-of-profile** in `el` — `¬r(a,b)` is `{a} ⊓ ∃r.{b} ⊑ ⊥`, and the filler `{b}` is a nominal (`el++` and `sriq` take them) |
| Datatype property assertions | **out-of-profile** (concrete domains), unless the property is literal-asserted: then **inert** by the data lemma ([§5.2](#52-the-exact-v0-language)) |
| Annotation assertions (`rdfs:label`, `rdfs:comment`, …) | **inert** |
| Declaration triples (`rdf:type owl:Class` / `owl:ObjectProperty` / `owl:NamedIndividual`) | **inert semantically, but read** — see below |

Declarations carry no logical content, yet they are not simply discarded: they are how the front end
decides whether an occurrence of `:x` denotes a class or an individual, which is exactly what
[§6.2](#62-data-model)'s tagged `Node` needs to keep punned IRIs apart. Inert means *contributes no
axiom*, not *ignored during parsing*.

**But a missing declaration is not automatically out-of-profile — tagging is driven by structural
position first.** OWL 2 DL requires declarations for classes and properties, yet **named-individual
declarations are optional**: an IRI may be used as an individual with no `owl:NamedIndividual`
triple anywhere. Requiring one would make the everyday assertion `:p rdf:type :Person`
out-of-profile and gut the instance-bearing goal that motivates v0 at all
([§13](#13-execution-trigger)). So:

Tagging is **per operand of a decoded axiom**, not per occurrence in a triple — "subject or object
of an assertion" is too coarse, since in `ClassAssertion(C, a)` the individual is `a` while `C` is a
class expression:

| Decoded axiom | Operand tags |
|---|---|
| `ClassAssertion(C, a)` | `a` → `individual-node`; `C` → class expression (its names → `class-node`) |
| `ObjectPropertyAssertion(r, a, b)` | `r` → role; `a`, `b` → `individual-node` |
| `SubClassOf`, `EquivalentClasses`, `DisjointClasses` | all class-expression names → `class-node` |
| `SubObjectPropertyOf`, chains, domain, range | role positions → role; range/domain filler names → `class-node` |

Position and declaration are *additive*, never exclusive — an IRI appearing as both an assertion
subject and a class name yields **both** `individual-node(x)` and `class-node(x)`, which is exactly
the punning case the tags exist to keep apart.

**An undeclared property whose kind cannot be determined is an `undeclared-property` omission.**
The `missing-declaration` omission names an `EntityKind`, so it applies only where **structural
position uniquely fixes the entity kind** — `owl:onProperty`, a chain or `owl:inverseOf`, read as
an object property. (An undeclared subject of `rdfs:subPropertyOf`, `rdfs:domain` or `rdfs:range`
is read as an object property too; a declaration as a data or annotation property selects that
reading instead.) A predicate does not: `:a :p :b` with `:p` undeclared is ambiguous between an object property
assertion and an annotation assertion, and `:a :p "x"` between a data property assertion and an
annotation. OWL's RDF parsing uses declarations precisely to settle object vs. data vs. annotation.
Guessing means either reasoning over an intended annotation or silently dropping an intended
logical assertion while the run says `coherent`. So HOWL does not guess: every triple whose
predicate is an undeclared user property (an IRI outside the reserved namespaces, declared under no
property kind) contributes nothing, and is reported as one `undeclared-property(IRI, triples)` per
property, citing each such triple. The omission keeps the run from a pass, and the rest of the
document is still read. It was an `input-error` until 0.3.0, which failed a whole editor document
over one tool-specific annotation predicate (issue #70); an omission is no less honest and the run
goes on. So: unique position ⇒ `missing-declaration`; ambiguous ⇒ `undeclared-property`.

**Declaration *combinations* are checked too, not just presence.** OWL 2 DL forbids an IRI from
being typed as more than one property kind (object / data / annotation) or as both a class and a
datatype. An input violating that is not an OWL 2 EL ontology, and its RDF decoding is genuinely
ambiguous — a property both object- and data-typed has no determinate reading. These are gated as
`input-error` rather than as omissions: unlike an unsupported construct, there is no well-defined
axiom to omit and proceed without.

**Class and property declarations are still required; only individual declarations are optional.**
OWL 2 DL — and therefore OWL 2 EL — requires a declaration for every class, object property, data
property and annotation property that occurs; it explicitly does *not* require one for named
individuals. So the gate treats a **missing class or property declaration as out-of-profile**, while
inferring the individual view from operand position as above. Dropping the class/property
requirement would admit inputs that are not OWL 2 EL ontologies at all, which breaks the subset
claim in [§5.2](#52-the-exact-v0-language) and lets ELK legitimately reject something HOWL called
complete — a differential failure blamed on the wrong engine.

**The OWL built-in entities are declared implicitly, and demanding an explicit declaration for them
is a false fail.** `owl:Thing`, `owl:Nothing`, `owl:topObjectProperty`, `owl:bottomObjectProperty`
and the built-in annotation properties are declared by the OWL specification itself; ontologies do
not declare them and are not required to. The front end therefore pre-populates the input signature
with them ([§6.3](#63-normalization) step 1) before reading any declaration triple. Applying the
paragraph above literally to built-ins would reject essentially every ontology that mentions
`owl:Thing`.

**But implicit declaration is not implicit support.** `owl:topObjectProperty` (the universal role)
and `owl:bottomObjectProperty` (the empty role) carry **built-in semantics that CR1–CR7 do not
implement**, so both are **out-of-profile in v0** — recognized, never treated as ordinary role names:

| Property | Semantics | Why silence is wrong |
|---|---|---|
| `owl:bottomObjectProperty` | connects no pair of individuals | `A ⊑ ∃owl:bottomObjectProperty.⊤` entails `A ⊑ ⊥`. Treated as an ordinary role, CR3 builds an edge and `A` is reported **satisfiable** — a missed unsatisfiability, i.e. a false pass |
| `owl:topObjectProperty` | connects every pair | interacts with every existential in the ontology; nothing in the v0 calculus accounts for it |

Gating them out rather than implementing them is the [§7](#7-verification--contracts) discipline
applied consistently: the cited completeness proof covers the calculus as published, and a role with
extra semantics bolted on is outside it. `bottomObjectProperty` is admittedly tempting — a decode-time
rewrite of `∃⊥ᵣ.C` to `⊥` would cover the common case — but "the common case" is exactly the kind of
partial semantics that turns a completeness claim into a guess. Deferred with a note, not smuggled in.

**`owl:imports` is not in this table, because it is not gated.** The three categories above are
exhaustive over *logical* vocabulary, and imports are not logical vocabulary — they are **ontology
header metadata, resolved before and outside the gate**. The header pre-pass runs first, reconciles
declared imports against what the caller supplied, and only then does the gate see a triple set
([§6.3](#63-normalization) step 0). Trying to squeeze imports into "inert" or "out-of-profile" is
what produced a contradictory fourth category in an earlier draft: inert would silently drop the
completeness question, and out-of-profile would misreport a *resolved* import as an unsupported
construct.

Note the RBox production takes chains of **any** length n ≥ 2 — the gates read them as written
([§6.3](#63-normalization)), and only `NormAxiom.role-chain` is binary, after decomposition. An
earlier draft wrote the input production as binary too, which would have rejected valid n-ary
`owl:propertyChainAxiom` at the door.

Named, this is **ELH<sub>⊥</sub><sup>R+</sup>** with domain and range axioms — EL with role
hierarchies, ⊥, role composition, and property domains/ranges. It is a strict subset of EL++ *and* —
subject to the two RBox conditions below — of the OWL 2 EL profile. The gap to EL++ is **not** just
nominals and concrete domains, and describing it that way (as earlier drafts did) overclaims
coverage in exactly the way [§8.4](#84-the-moose-tboxreasoner-port) warns about for `profile()`. The
complete omitted list is the "Not in v0" table below: nominals, concrete domains/datatypes,
`ObjectHasSelf`, **reflexive role inclusions**, and the two built-in object properties. That is a claim about the **syntactic profile**, and nothing more.
The one construct accepted from *outside* OWL 2 EL, `¬` in a positive position, does not move it:
the claim is about the rewritten theory `T_¬`, which is in the grammar above.

Whether a given **ELK** build covers it is a separate, empirical question — ELK describes itself as
implementing *a fragment of* OWL 2 EL, and object-property ranges have historically been outside it.
So ELK is a differential oracle **only for the capability-probed intersection of the pinned ELK
version and v0** ([§10](#10-testing-strategy)); every other construct routes to HermiT or another
confirmed-complete oracle. The unconditional "any ontology HOWL accepts, ELK accepts" of an earlier
draft is not something this spec can assert about someone else's release, and it is load-bearing
enough that an implementer trusting it would build a differential suite certifying HOWL against an
oracle that processed a different theory.

**That subset claim is load-bearing, and two RBox conditions are what earn it.** EL++ *as a
description logic* permits arbitrary role-inclusion axioms and stays decidable and PTIME. **OWL 2 EL
as a profile does not** — being a profile of OWL 2 DL, it inherits the DL global restrictions,
including property-chain **regularity**. A gate that admitted arbitrary RIAs on the strength of the
EL++ literature would therefore accept ontologies outside OWL 2 EL, which breaks the differential
oracle (ELK implements the profile and may reject them) and quietly voids the "strict subset" claim
above. Both conditions below are gate obligations, not commentary.

**Domain and range are both in v0, and both are handled by rewriting — not by new rules.** Domain
is straightforward: `domain(r) ⊑ C` is `∃r.⊤ ⊑ C`, an ordinary `sub-some-lhs`. Range is handled by
the **published elimination construction**: range axioms are removed during normalization by
rewriting them into fresh concepts, leaving the completion rules untouched. Ranges are in v0 rather
than deferred because the engine HOWL replaces already decides domain/range coherence, so shipping
without them would be a **functional regression at the swap**
([§8.4](#84-the-moose-tboxreasoner-port)).

> **Why elimination and not a completion rule.** A draft of this spec added a range-propagation rule
> "CR8" — `(X,Y) ∈ R(r)`, `range(r) ⊑ A` ⟹ `A ∈ S(Y)` — derived from first principles. It is
> plausible and may well be correct, but the published extension of EL++ with range restrictions
> establishes tractability and completeness **by eliminating ranges through fresh concepts**, not by
> adding that rule. Shipping CR8 would therefore have meant claiming completeness from a proof that
> does not cover the calculus actually implemented — the exact failure
> [§7](#7-verification--contracts) exists to prevent, and the same error this spec already corrected
> once for the range/composition gate. The rule set stays at **CR1–CR7**, all of which are in the
> cited CEL formulation.
>
> **The construction is in *Pushing the EL Envelope **Further***, not the 2005 paper.** The 2005
> *Pushing the EL Envelope* defines EL++ without range restrictions; the range extension and its
> `X_{r,D}` rewrite are in the later OWLED paper. Citing the wrong one is how an implementer ends up
> reconstructing the transformation from scratch — which this document must not require, since M1
> depends on it.
>
> **The transformation, in the shape the paper gives it.** It runs **after** ordinary normalization
> and **after** chain decomposition, over normal-form GCIs:
>
> 1. `ran_T(r)` — the set of range fillers imposed on `r`, computed over the **told** role hierarchy
>    so `r` inherits every super-role's range. Multiple inherited ranges accumulate; they do not
>    override.
> 2. For each normal-form GCI `C ⊑ ∃r.D`, introduce `X_{r,D}` and replace the GCI with:
>
>    ```
>    C        ⊑ ∃r.X_{r,D}
>    X_{r,D}  ⊑ D
>    X_{r,D}  ⊑ A          for every A ∈ ran_T(r)
>    ```
>
> 3. `X_{r,D}` is **shared** per `(r, D)` pair — minting one per occurrence changes nothing
>    semantically but blows up the signature and makes output non-canonical.
> 4. **Complex range fillers are normalized first.** The recipe above assumes an atomic `A`, and
>    the paper likewise normalizes `ran(r) ⊑ A` to a concept *name* before eliminating. But the v0
>    grammar admits `range(r) ⊑ C` for any EL concept, so `range(r) ⊑ A ⊓ ∃s.B` is accepted with no
>    route to normal form. Handle it in an intermediate form that still carries ranges: introduce a
>    deterministic fresh `X`, emit `range(r) ⊑ X` plus the **positively** directed definition
>    `X ⊑ C`, normalize that definition like any other GCI, and only then run elimination. So
>    `NormAxiom` still has no range constructor — the intermediate form does, and it is gone by the
>    time normalization finishes.
> 5. **Asserted role edges are not GCIs and are not covered by this rewrite** — see below.
>
> Cross-check the exact families against the paper before M0 closes; the shape above is what M0 is
> specified against, so the artifact is implementable as it stands rather than deferring to a
> future reading. Ordering, sharing, and `ran_T` are fixed here because those are the choices that
> make two implementations diverge.
>
> **The ABox extension the rewrite does not give you.** The published transformation touches only
> existential GCIs. Asserted edges ([§5.2](#52-the-exact-v0-language)) are installed directly, so
> nothing propagates a range onto their target and the mandatory identity fixture — `range(r)=C`,
> `range(s)=D`, `r(a,b)`, `s(c,b)`, `Disjoint(C,D)` — would report **coherent** with ranges dropped
> and no propagation rule left. So installing `r(a,b)` must *also* seed every `A ∈ ran_T(r)` into
> `S(individual(b))`, inherited ranges included. That extension is HOWL's, not the paper's, and
> carries the same proof obligation as the rest of the ABox reduction.
>
> The admissibility condition below travels with it — it is a precondition *of that construction*,
> which is why it is a gate rather than a runtime check.

**The range/composition admissibility condition.** Ranges and role composition cannot be combined
freely in EL. (This is an OWL 2 EL restriction, applied by `el` and `el++`. `sriq` has no such
condition: its chains are eliminated before the calculus sees a range,
[§5.5](#55-the-sriq-calculus) S1.) The condition is stated here algorithmically, because a gate cannot be implemented against
prose — and because the reason is derivable rather than merely cited:

> CR7 derives `(X,Z) ∈ R(t)` from `(X,Y) ∈ R(r)` and `(Y,Z) ∈ R(s)`. The target `Z` of that composed
> edge is *the same node* as the target of the `s`-edge. In the canonical model, `Z` was built as an
> `s`-successor and so satisfies `range(s)` — but as a `t`-successor it must also satisfy
> `range(t)`. Nothing constructs a different witness. So unless `range(t)` is already implied by
> `range(s)`, the model is wrong and completeness is lost.

**Condition (v0 gate) — the published one, adopted exactly.** For every RIA `r ∘ s ⊑ t`, every range
*imposed on* `t` must also be imposed on the last role of the chain, `s` — the **same** class
expression, and "imposed on" means **through the told role hierarchy on both sides**:

```
∀ (r₁ ∘ … ∘ rₙ ⊑ t) ∈ RBox.        ; the chain AS WRITTEN, any n ≥ 2
    ( ∃ t'.  t ⊑* t'  ∧  range(t') = C )   ⟹   ( ∃ s'.  rₙ ⊑* s'  ∧  range(s') = C )
```

where `⊑*` is the reflexive-transitive closure of **told** `rdfs:subPropertyOf`. This is the OWL 2 EL
global restriction on property chains and ranges, matched literally — same `C`, not a subclass of it.
The ranges are those of the theory **after** the negation rewrite above: `range(t) = C ⊓ ¬E` imposes
`C`, and `range(t) = ¬E` imposes nothing. A range the rewrite cannot take is left as written and
imposes its whole filler.

> **Both sides must be quantified, not just the consequent.** An earlier version tested only a
> *direct* `range(t) = C` while allowing the range on `s` to be inherited. That is asymmetric and
> unsound as a gate: given `r ∘ s ⊑ t`, `t ⊑ u`, `range(u) = C`, the role `t` is subject to range `C`
> through the hierarchy just as surely as if it were declared directly, so `s` must be checked — and
> the one-sided formula accepts the ontology without ever looking at `s`. Inheritance is not a
> convenience on the right-hand side; it is part of what "imposed on" means, and it has to mean the
> same thing in both positions.

> **This is deliberately stricter than the obvious relaxation, and that matters.** The derivation
> above seems to license a weaker gate: allow `range(s) = D` for any `D` with told `D ⊑ C`, since a
> node satisfying `D` satisfies `C` anyway. An earlier draft of this section did exactly that — and
> it was wrong to, not because the relaxation is necessarily unsound, but because **the completeness
> proof HOWL cites does not cover it.** [§7](#7-verification--contracts) is explicit that
> completeness rests on implementing a calculus someone has proved complete; a gate admitting
> ontologies outside the proved condition forfeits precisely that. If the relaxation is wanted later
> it needs its own proof, not a citation.
>
> The earlier draft also carried the instruction "if the published condition is weaker, relax the
> gate; never the reverse" — which had the danger backwards. The published condition is *stricter*
> than what was written, so following that instruction would have left a permanently over-permissive
> gate. **The gate matches the published condition; deviation in either direction requires a proof,
> and the permissive direction silently breaks completeness.**

**Both RBox gates run on the n-ary chain as written; decomposition comes after.**
`owl:propertyChainAxiom` permits arbitrary length, and `r ∘ s ∘ t ⊑ u` eventually normalizes to
`r ∘ s ⊑ f` and `f ∘ t ⊑ u` with `f` a `fresh-role` ([§6.2](#62-data-model)) — a distinct
constructor, not a synthesized IRI, for the same collision reason `fresh-node` exists. But the gate
does **not** wait for that. The condition above quantifies over the original chain and names `rₙ`
directly, which is what the published "last role" restriction says, and it removes an ordering
ambiguity an earlier draft had: it described the range condition as applied per binary step while
also requiring both RBox gates to run pre-decomposition. Those cannot both hold.

Checking pre-decomposition is the necessary direction for regularity — a fresh intermediate role is
unconstrained by any `≺` the original chains had to respect, so a cyclic dependency can be split
across two innocuous binary steps and vanish. Keeping the range gate on the same side of
decomposition costs nothing and means one rule about ordering rather than two. **Only accepted
chains are decomposed**, so `fresh-role` never appears in a gate question.

| RBox | Verdict |
|---|---|
| `r ∘ s ⊑ t`, `range(s) = Agent`, `range(t) = Agent` | **accepted** — same expression on the last role |
| `r ∘ s ⊑ t`, `range(t) = Agent`, `s ⊑ s'`, `range(s') = Agent` | **accepted** — inherited through the told role hierarchy |
| `r ∘ s ⊑ t`, `range(s) = Person`, `range(t) = Agent`, told `Person ⊑ Agent` | **rejected** — a *subclass* range is not the published condition, however plausible it looks |
| `r ∘ s ⊑ t`, `range(t) = Agent`, `s` has no range | **rejected** — nothing constrains the composed target |
| `r ∘ s ⊑ t`, `t ⊑ u`, `range(u) = Agent`, `s` has no range | **rejected** — `t` inherits range `Agent`, so `s` must carry it too; the one-sided formula wrongly accepted this |
| `r ∘ s ⊑ t`, no range on `t` and none inherited | **accepted** — `t` imposes nothing to violate |
| `r ⊑ s` with ranges on both | **accepted** — role *hierarchy* is unaffected; only composition shares a target |
| `p ∘ q ∘ s ⊑ t`, `range(t) = Agent`, `range(s) = Agent` | **accepted** — `s` is `rₙ`; the intermediate roles are not consulted |
| `r ∘ s ⊑ t`, `range(t) = Agent ⊓ ¬Person`, `range(s) = Agent` | **accepted** — after the negation rewrite `t`'s only range is `Agent`; `¬Person` became `∃t.Person ⊑ ⊥` |
| `r ∘ s ⊑ t`, `range(t) = Agent ⊓ ¬Person`, `s` has no range | **rejected** — the positive part is still imposed |
| `r ∘ s ⊑ t`, `range(t) = ¬Person` | **accepted** — a purely negative range imposes nothing |
| `r ∘ s ⊑ t`, `range(t) = Agent ⊓ ¬(Agent ⊔ Person)`, `range(s) = Agent` | **both rejected** — the range cannot be rewritten (a union), so it is omitted as written and still imposes its whole filler |

> **Verify before M1 — but note which way.** Check the exact formulation against
> [OWL 2 Profiles §Global Restrictions](https://www.w3.org/TR/owl2-profiles/#Global_Restrictions_2)
> and Baader et al.'s EL++-with-ranges. Row 3 is the one to watch: it is rejected here *on purpose*,
> and it is the case a well-meaning implementer will be tempted to admit because the semantics seem
> to permit it. Admitting it silently leaves the cited proof behind, which is the failure mode
> [§7](#7-verification--contracts) exists to make visible.

**The property-chain regularity condition.** The second RBox gate. Every role-inclusion axiom must
satisfy OWL 2's **property-hierarchy restriction** — there must exist a strict partial order `≺` on
object properties under which every RIA takes one of the permitted regular forms (see
[OWL 2 Structural Specification §11.2, Restriction on the Property Hierarchy](https://www.w3.org/TR/owl2-syntax/#The_Restrictions_on_the_Axiom_Closure)
for the normative enumeration; §11.1 defines the hierarchy relation and simple properties, not the
permitted chain forms). Non-regular RBoxes — mutually recursive chain definitions being the
usual culprit — are **out-of-profile**, enumerated like any other omission.

This condition is cited, not derived: per
[§7](#7-verification--contracts) the boundary is wherever the specification puts it, and regularity
is exactly the kind of restriction whose rationale (termination of the underlying automaton
construction) is easy to under-approximate by reasoning from examples.

> **Order matters: regularity is checked on the ORIGINAL RBox, before decomposition.** Binary
> decomposition rewrites `r ∘ s ∘ t ⊑ u` into steps joined by a `fresh-role`, and a fresh
> intermediate role is unconstrained by any `≺` the original chains had to respect — so a cyclic
> dependency among the original roles can be split across two innocuous-looking binary steps and
> disappear. Checking after decomposition would therefore pass RBoxes that OWL 2 rejects. The check
> runs in [§6.3](#63-normalization) step 2, on the RBox as written.

**Witness policy for collective violations.** Non-regularity is a property of an axiom *set* — no
single RIA is independently invalid — so "enumerate the omission" needs a rule saying *which*
`AxiomRef`s appear, or the report is not canonical and [§6.8](#68-determinism-binding)'s hashing
breaks. Reporting "some cycle" is not deterministic; "a minimal cycle" is not either, when several
minimal cycles exist.

The witness is taken from the **strict-order constraint graph**, which is *not* the role-inclusion
graph:

0. **Separate simple inclusions from complex chains first.** The normative case enumeration applies
   only to `ObjectPropertyChain` axioms of length ≥ 2. A simple `r ⊑ s` is *not* matched against the
   cases at all — it builds the `⊑*` hierarchy used in step 3 and nothing more. Feeding simple
   inclusions into case matching makes step 4's "matches no permitted form" reject **every ordinary
   `rdfs:subPropertyOf` axiom in existence**, which an earlier draft did, contradicting its own
   accepted-examples table two paragraphs later.
1. Match each **complex chain axiom** against the normative regularity cases. The permitted forms include genuinely
   recursive ones — `r ∘ r ⊑ r`, and chains where the composed role reappears at one end — so a role
   occurrence licensed by the form it matched generates **no** constraint.

   **The cases overlap, so "match" needs a rule — but a polynomial one.** `r ∘ r ⊑ r` matches the
   transitivity case *and* the generic `r₁ ∘ … ∘ rₙ ⊑ t` case; processed as the latter it yields
   `r ≺ r` and the RBox is falsely rejected.

   Resolve it by **dominance**, not by search: for a given axiom, the constraint sets its matching
   cases generate are ordered by ⊆, and the ⊆-least one **dominates** — fewer constraints can only
   make a global order easier to satisfy, so if any assignment works, the one picking each axiom's
   minimal set works. (Transitivity generates ∅ and so beats the generic case's `{r ≺ r}`; a
   recursive-end form omits the constraint on the repeated role and so beats the generic form's
   full set.) Each axiom therefore contributes **one** canonical constraint set, giving **one**
   constraint graph, checked in polynomial time.

   This matters beyond tidiness. An earlier draft said to try every global combination of
   alternatives and, on failure, generate every failing certificate and take the minimum — which is
   exponential in the number of chains with multiple matches, and can be forced to explore all of it
   by a single unrelated contradiction. A gate that can take exponential time in front of a PTIME
   reasoner ([§2.1](#21-the-v0-goal-validate-an-ontology-in-reasonable-time)) defeats the point of
   choosing EL.
2. Every *remaining* role occurrence generates a strict-order constraint `rᵢ ≺ t`. These edges, and
   only these, form the graph.
3. **Check the *transitive closure* of the constraints against the told role hierarchy.** `≺` is a
   strict **transitive** partial order, so compatibility must hold for every pair the order implies,
   not only for generated edges: a pair `(x, y)` in the transitive closure of the constraint graph
   is violated if `y ⊑* x`.

   Both halves of that sentence carry a counterexample. *Hierarchy compatibility at all:* given
   `r ∘ s ⊑ t` with `t ⊑ r`, the graph holds only `r ≺ t`, `s ≺ t` and is perfectly acyclic, yet
   `t` is both built from `r` and contained in it — non-regular. *Transitivity:* given chains
   generating `a ≺ b` and `b ≺ c`, with told `c ⊑ a`, every generated edge passes the direct check
   and the graph is acyclic — but transitivity forces `a ≺ c`, which `c ⊑* a` forbids. Checking
   generated edges alone accepts it.
4. A regularity failure is then any of: a **cycle in the constraint graph**; a **constraint violated
   by the hierarchy** per step 3; or an RIA matching no permitted form at all.
5. Witnesses, by failure kind, all set-valued and choice-free. Dominance gives a single canonical
   constraint graph, so there is no "which alternative failed" ambiguity to tie-break — the witness
   is read off that one graph:
   - *Constraint cycle* — every RIA contributing a constraint to a **cycle component** of the
     constraint graph, where a cycle component is *an SCC of size > 1, **or** a singleton SCC
     carrying an explicit self-edge*. The self-edge clause is not pedantry: `r ≺ r` is the failure
     step 3 explicitly looks for, and the conventional "non-trivial SCC" reading excludes exactly
     that case — leaving the most obvious violation with no witness at all. SCCs are unique for a
     given graph, so no tie-breaking is needed.
   - *Hierarchy violation* — for a violated closure pair `(x, y)`: **every** RIA contributing a
     constraint edge on some `x`-to-`y` path in the constraint graph, plus **every** told `⊑` axiom
     on some `y`-to-`x` path in the hierarchy. There may be no single offending RIA — the violation
     can be spread across a chain of them — which is why this is set-valued on both sides. Reporting
     "the path" would require choosing among paths; reporting all of them does not.
   - *Unmatched form* — the RIA itself.

   All sorted canonically. Determinism here is not cosmetic: these `AxiomRef`s are hashed into the
   consumer's verdict identity ([§6.8](#68-determinism-binding)).

   **Several failures give one witness, their union** (issue #125). Every RBox axiom is omitted with
   the same cause, so the run reports a single witness, the union of every failure's set: every
   cycle component and every violated closure pair. Its axioms are rendered as their omissions are,
   sorted by byte, each once. A cycle is the violated pair `(x, x)`; its witness is its component's
   chains, and a told `⊑` axiom joins only for a pair `(x, y)` with `x ≠ y`. The witness is reported
   beside the coverage (`Coverage.witness`, [§6.2](#62-data-model)), as the diagnostics below say,
   not as report lines. So a consumer that hashes it does so from the API.

> **A generic cycle detector over role inclusions is wrong in both directions, and both are
> false-fails.** Mutually inclusive roles (`r ⊑ s`, `s ⊑ r` — equivalent *simple* roles) form a
> non-trivial SCC in the inclusion graph while being perfectly regular; a naive detector rejects a
> valid ontology. Transitivity (`r ∘ r ⊑ r`) is a self-loop that the normative cases expressly
> permit; a naive detector rejects that too. An earlier draft specified exactly this naive graph. The
> constraint graph above excludes both, because neither generates a `≺` edge — equivalences are role
> inclusions, not chain constraints, and the recursive occurrence in `r ∘ r ⊑ r` is licensed by the
> form it matches.
>
> The normative case enumeration (§11.2, as above) is the authority for the case-matching — take it from
> [OWL 2 Structural Specification §11.2](https://www.w3.org/TR/owl2-syntax/#The_Restrictions_on_the_Axiom_Closure)
> rather than reconstructing it from examples, per [§7](#7-verification--contracts). Getting a case
> wrong here rejects valid ontologies rather than admitting invalid ones, so it fails loudly — but
> "loudly" means a user's correct ontology is refused, which is its own kind of broken.

Range-condition violations are per-axiom and need no such policy: the offending RIA is the witness.

**A collective RBox failure omits the whole RBox — HOWL does not classify a projected one.** The
tempting alternative is to delete a witness and carry on, but that needs a *removal set*, and a
witness is not one: a witness may contain several chains and simple inclusions, deleting any of
several alternatives can restore regularity, and each choice yields a different residual theory.
Worse, the choice is not local. Concretely:

```
a ∘ b ⊑ c        c ⊑ a        p ∘ c ⊑ t        range(t) = C        range(a) = C
```

`p ∘ c ⊑ t` initially passes the range gate because `c ⊑ a` makes `C` an inherited range of `c`.
Delete `c ⊑ a` as part of the regularity witness and the residual theory keeps `p ∘ c ⊑ t` and
`range(t) = C` while losing the range on `c` — so range elimination runs *outside its own
precondition*, and a run reported complete over the residual theory may not be. Repairing that needs
a deletion algorithm with tie-breaking, atomic removal of desugared axioms with their origin, a
combination rule for simultaneous violations, and gate re-runs to stability. Every one of those is a
choice two implementations would make differently.

So HOWL does not choose: **a collective RBox failure puts the entire RBox into `coverage.omitted`**,
the run is inconclusive, and the witness is reported as diagnostics for a human to act on. This
gives up findings a projected theory might still have proven — accepted deliberately, because a
deterministic, reproducible refusal is worth more here than a larger set of results nobody can
reproduce. TBox-only omissions are unaffected; this rule is about the RBox, whose axioms interact
through two gates at once.

**Not in v0.** Each of these must be **enumerated** on the out-of-profile path
([§5.1](#51-profiles-are-selectable)) — never silently dropped, and never merely counted:

| Construct | Status |
|---|---|
| Inverse, functional, qualified cardinality | **`sriq`** ([§5.5](#55-the-sriq-calculus)) — the largest real gap, see [§8.4](#84-the-moose-tboxreasoner-port) |
| Concrete domains / datatype properties, XSD ranges | **inert** when the data lemma below applies (the properties are idle, or literal-asserted); otherwise out-of-profile in every rung, and the consumer keeps a told-coherence side-check rather than HOWL growing a concrete domain ([§14](#14-non-goals)) |
| `ObjectHasSelf` | in the **OWL 2 EL profile**, but *not* in the cited EL++ class-constructor syntax — deferred |
| **Reflexive role inclusions** (`ReflexiveObjectProperty`) | covered by the updated EL++ paper (global reflexive roles) and by OWL 2 EL — deferred |
| `owl:topObjectProperty`, `owl:bottomObjectProperty` | built-in role semantics CR1–CR7 do not implement — see below |
| Nominals `{a}`, `ObjectHasValue` | deferred, and now **answered no** for the first consumer ([§15 Q3](#15-open-questions)) |
| `⊔`, `∀`, and `¬` outside a positive position | **`sriq`** ([§5.5](#55-the-sriq-calculus)) — `¬` in a positive position is in v0 by rewriting (above) |

**Every recognized OWL construct has exactly one disposition, and this table is the authority** for
`el`. `el++` and `sriq` take further constructs, listed in their own language tables
([§5.4](#54-the-el-calculus), [§5.5](#55-the-sriq-calculus)); everything else keeps the disposition
below in every rung. The
grammar above says what v0 *reasons over*; it does not say what the front end *does with everything
else*, and constructs the grammar can express are reachable from OWL syntax the decoder must
therefore recognize. A construct absent from this table is a spec bug, not an implementer's
judgement call.

| OWL construct | Disposition |
|---|---|
| `SubClassOf`, `EquivalentClasses`, `DisjointClasses` (**including n-ary**) | desugar to binary `⊑` / `⊓ ⊑ ⊥` |
| `ObjectIntersectionOf`, `ObjectSomeValuesFrom`, `owl:Thing`, `owl:Nothing` | in v0 |
| `SubObjectPropertyOf` (**simple**), `ObjectPropertyChain` | in v0 — *different* axiom kinds for the regularity gate, below |
| **`EquivalentObjectProperties`** | desugar to two simple inclusions |
| **`TransitiveObjectProperty`** | desugar to the chain `r ∘ r ⊑ r` |
| `ObjectPropertyDomain`, `ObjectPropertyRange` | in v0 (range via elimination) |
| `ClassAssertion`, `ObjectPropertyAssertion` | in v0, per the ABox encoding below |
| `ObjectComplementOf` as the whole filler, or a top-level conjunct, of a superclass, domain or range | in v0 — **rewritten before the gate** into `⊥` GCIs (above) |
| `ObjectComplementOf` anywhere else, `ObjectUnionOf`, `ObjectAllValuesFrom`, cardinalities, `ObjectOneOf`, `ObjectHasValue`, `ObjectHasSelf`, `ReflexiveObjectProperty`, inverse/functional properties | **out-of-profile** |
| **Anonymous individuals** (blank-node individuals) | **out-of-profile** — excluded by OWL 2 EL, and unrepresentable by `individual-node IRI` |
| **Reserved-vocabulary IRIs as entity names** (e.g. `owl:Nothing` as an individual) | **out-of-profile** — OWL 2 forbids reserved IRIs as named individuals; not a punning case to support |
| `DisjointUnion` | **out-of-profile** — union |
| `DisjointObjectProperties`, `IrreflexiveObjectProperty`, `SymmetricObjectProperty`, `AsymmetricObjectProperty`, `FunctionalObjectProperty`, `InverseFunctionalObjectProperty` | **out-of-profile** |
| `SubDataPropertyOf`, `EquivalentDataProperties`, `DisjointDataProperties`, `FunctionalDataProperty`, `DataPropertyDomain`/`Range` on idle data properties | **inert**, in every rung — the data lemma, below |
| `DataPropertyAssertion` of a string or valid `xsd:dateTime`/`xsd:dateTimeStamp` literal, and `DataPropertyRange`, on literal-asserted data properties | **inert**, in every rung — the data lemma, below |
| `HasKey`, `DatatypeDefinition`, `DataPropertyAssertion` other than on a literal-asserted property, `NegativeDataPropertyAssertion`, and the data-property axioms the data lemma does not set aside | **out-of-profile** |
| `InverseObjectProperties` | **out-of-profile** — in `sriq` ([§5.5](#55-the-sriq-calculus)) |
| `SameIndividual`, `DifferentIndividuals`, `NegativeObjectPropertyAssertion` | **out-of-profile** |
| Datatype properties, data ranges, literals in class positions | **out-of-profile** |
| `AnnotationAssertion`, `SubAnnotationPropertyOf`, `AnnotationPropertyDomain`, `AnnotationPropertyRange` | **inert** — annotation axioms are semantically inert in OWL 2; treating them as unsupported returns false inconclusive on ordinary documentation |
| **SWRL rules** (`swrl:Imp`, `swrl:AtomList`, `swrl:ClassAtom`, `swrl:IndividualPropertyAtom`, …) | **out-of-profile** — see below |
| Declarations | **consumed** (below) — not "ignored" |
| `owl:imports`, ontology header, axiom-annotation reification | **header pre-pass** ([§6.3](#63-normalization) step 0) |

**SWRL is out-of-profile, and will not be implemented at any rung.** It is not an omission to fix
later. SWRL is a 2004 W3C Member *Submission*, not a Recommendation, and is in neither OWL 2 DL nor
OWL 2 EL — so omitting it costs nothing against the completeness claim, and ELK does not support it
either. Decisively: **unrestricted SWRL is undecidable**, so implementing it would forfeit
[§3.1](#31-the-litmus-test-also-the-v0-acceptance-criterion)'s claim to be complete for a *named*
logic, which is the whole basis for calling HOWL a DL reasoner. DL-safe SWRL is decidable but sits
outside the cited EL++ completeness results and would need its own proof, while silently restricting
rule variables to named individuals — a change in what the author's rules mean.

This is not hypothetical: **RO ships 25 SWRL rules**, so the decoder meets them in a mainstream OBO
ontology. Their shapes, measured:

| Shape | Count | Note |
|---|---|---|
| Plain v0 role chains | 6 | already in the fragment — written as rules rather than `owl:propertyChainAxiom` |
| Require inverses | 5 | `sriq` territory |
| **Derive `owl:Nothing`** | 2 | unsatisfiability conditions — exactly what `validate` exists to catch |
| Class-guarded chains, 3+ atoms | 12 | no DL in the roadmap expresses these |

The two `owl:Nothing` rules are the real cost, and they are why the disposition must be
**out-of-profile and enumerated** rather than inert: dropping them silently would let an ontology
whose authors *encoded* an incoherence come back `coherent`. Enumerated, the run is inconclusive —
HOWL says it could not check, which is true.

**Lint opportunity, not a rewrite.** Since 6 of the 25 are role-chain-shaped, the omission diagnostic
should say whether an equivalent v0 axiom exists — turning a dead end into advice for the author.
HOWL must never perform that rewrite itself: transforming input to enlarge coverage would break
[§6.8](#68-determinism-binding)'s input-determined reports and decide a modelling question that
belongs to the ontology's owner.

**If rules are wanted, GROWL is where they go.** DL-safe rules are Datalog, and GROWL is already a
forward-chaining RL materializer; the [§8.2](#82-composition--via-rdf-never-shared-state) composition
seam gives them a home without touching HOWL's calculus or its completeness claim.

Two rows are easy to miss because the *abstract grammar* already covers them while the *RDF surface*
has its own vocabulary: `owl:equivalentProperty` and `owl:TransitiveProperty` are ordinary v0
content written a different way, and failing to decode them drops axioms an accepted ontology
depends on.

**The matrix is a total function over `RawAxiom`, and should be generated from it rather than
maintained by hand.** Every variant of the decode union gets exactly one disposition, the table and
its gate tests are derived from that mapping, and exhaustiveness becomes a compile-time property
instead of a proofreading exercise — which is the only way "one gate test per row" stays true as
`RawAxiom` grows. Grouped catch-all rows are a convenience for reading, not the source of truth.
The two failure modes are opposite and both silent: a permissive decoder drops an unsupported *logical* axiom and returns a false coherent,
while a conservative one marks *annotation* axioms out-of-profile and returns false inconclusive on
every documented ontology. `RawAxiom` cannot be "lossless over every OWL 2 axiom"
([§6.3](#63-normalization)) while any row is missing.

**Inert vocabulary is not out-of-profile.** This distinction is load-bearing: every real ontology is
annotation-heavy, so a gate that treats annotations as unsupported returns *inconclusive on
everything* and the reasoner is useless. **Four disjoint dispositions** — the gate proper decides
three, while `Consumed` is a *preprocessing* disposition settled before the gate runs
([§6.3](#63-normalization) step 1). Not a fourth gate branch, but a distinct outcome an
implementation must represent: collapsing it into `Inert` loses declarations, and with them every
declared-but-unused class.

| Category | Examples | Gate behaviour |
|---|---|---|
| **In-profile** | the grammar above | classified |
| **Inert** | `rdfs:label`, `rdfs:comment`, SKOS labels, `owl:versionInfo`, annotation axioms | **ignored** — contributes nothing and costs nothing |
| **Consumed** | declaration triples (`rdf:type owl:Class` / `owl:ObjectProperty` / `owl:NamedIndividual`) | **produces no `NormAxiom`, but is read**: supplies entity typing and populates the input signature ([§6.3](#63-normalization) step 1). Discarding these loses declared-but-unused classes, which M0 explicitly requires — so they are *not* "ignored" |
| **Out-of-profile** | the table above | enumerated in the report; verdict inconclusive |

**Inertness is structural, not an IRI whitelist.** *Any* successfully decoded `AnnotationAssertion`
whose property is a declared annotation property is inert — ordinary ontologies annotate with their
own properties, and an IRI whitelist would make routine custom metadata out-of-profile, returning
false-inconclusive on entirely valid documents. Separately enumerated, and *consumed* rather than
inert, are the RDF-mapping and header predicates that are syntax scaffolding
([§6.3](#63-normalization) step 0).

**Data axioms on idle data properties, and string and date-time assertions, are inert, in every
rung: the data lemma.** No rung reasons over data. But the property axioms of a data property that
nothing uses cannot change any answer, and omitting them made such ontologies inconclusive for
nothing. CCO is the case in point: 8 data-property domains and 8 ranges, and no other data. Nor can
a property whose only job is to attach strings or timestamps to named individuals, such as an
identifier, a title (issue #133) or a creation time (issue #135; SPDX 3.0.1's `core:created`).

- **Idle.** A data property `P` is *idle* if neither `P` nor any data property below it in the told
  data-property hierarchy occurs in a class expression, an assertion or a key. The hierarchy is
  `SubDataPropertyOf` and `EquivalentDataProperties`, reflexive and transitive.
  `owl:topDataProperty` is never idle.
- **Literal-asserted.** A data property `P` whose IRI is not reserved vocabulary (so neither
  `owl:topDataProperty` nor `owl:bottomDataProperty`, and not `owl:sameAs` or `rdf:value` declared a
  data property: a reserved IRI's meaning is fixed by its specification, not by this lemma) is
  *literal-asserted* if it has at least one assertion and all of these hold.
  - **Its assertions are supported literals on named individuals.** In every
    `DataPropertyAssertion(P a lit)`, `a` is a named individual: an IRI, not a blank node and not
    reserved vocabulary. And `lit` is a *supported literal*, of one of four *kinds*:

    | Literal | Kind |
    |---|---|
    | `"x"` (no datatype, no tag) or `"x"^^xsd:string`, a sequence of XML 1.0 `Char`s | `string` |
    | `"x"@tag`, a sequence of `Char`s with a tag in the pattern below | `langString` |
    | `"…"^^xsd:dateTime`, a valid form without a timezone | `dateTime` |
    | `"…"^^xsd:dateTime`, a valid form with a timezone, or `"…"^^xsd:dateTimeStamp`, a valid form (which has one) | `dateTimeTZ` |

    Anything else keeps `P` out, an invalid form included.

    An `rdf:langString`'s tag must match, ignoring case,

    ```
    [a-z]{2,3} ( "-" [a-z]{4} )? ( "-" ( [a-z]{2} | [0-9]{3} ) )?
    ```

    that is, a language, then optionally a script, then optionally a region: `en`, `en-US`,
    `zh-Hans-CN`, `es-419`. RDF 1.1 requires a tag well-formed under BCP 47, and neither the Turtle
    parser nor the triple API checks one, so `"x"@abcdefghi` arrives as a literal. Every tag the
    pattern matches is well-formed. HOWL keeps out what it does not check, so a well-formed tag
    outside the pattern also keeps `P` out: an extlang, a variant, an extension, private use
    (`en-US-x-private`).

    A date-time form is valid when it is a `dateTimeLexicalRep` of XSD 1.1 Part 2 §3.3.7, read
    exactly, with no whitespace trimmed:

    - **Year:** an optional `-`, then four digits or more, with no leading zero past four. `0000`
      is allowed: XSD 1.1 has a year 0.
    - **Date:** `-MM-DD`, with `MM` from `01` to `12` and `DD` from `01` to the month's length in
      that year. A leap year's number is divisible by 400, or by 4 and not by 100; that covers year
      0 and negative years.
    - **Time:** `Thh:mm:ss`, then optionally `.` and one digit or more, with `hh` from `00` to `23`,
      `mm` and `ss` from `00` to `59`. The one other time is `T24:00:00`, whose fraction, if any, is
      all zeros.
    - **Timezone:** optional. `Z`, or `+` or `-` then `hh:mm`, with `hh` from `00` to `13` and `mm`
      from `00` to `59`, or exactly `14:00`. An `xsd:dateTimeStamp` requires one (§3.4.28).

    A leap second (`:60`) is no lexical form of `xsd:dateTime`, so it keeps `P` out like any other
    invalid form.

    The two spellings of an `xsd:string` are distinct RDF terms with one value. Any other literal
    keeps `P` out: one of any other datatype (`xsd:integer`, `xsd:decimal`, `xsd:boolean`,
    `xsd:anyURI`, `xsd:date`, …), a tag with any datatype but `rdf:langString`, a tag outside the
    pattern, a date-time form that is not valid, and a form holding a character outside `Char` (a C0
    control but tab, line feed and carriage return; a surrogate; U+FFFE or U+FFFF). An invalid form
    is ill-typed: no value space contains it. So does an individual as the value.
  - **Its ranges hold them.** Every `DataPropertyRange(P DR)` has `DR` a named datatype that holds
    the kind of every literal asserted on `P`:

    | Range `DR` | Holds |
    |---|---|
    | `rdfs:Literal` | `string`, `langString`, `dateTime`, `dateTimeTZ` |
    | `rdf:PlainLiteral` | `string`, `langString` |
    | `xsd:string` | `string` |
    | `rdf:langString` | `langString` |
    | `xsd:dateTime` | `dateTime`, `dateTimeTZ` |
    | `xsd:dateTimeStamp` | `dateTimeTZ` |

    An `xsd:dateTimeStamp` is an `xsd:dateTime` with a timezone (XSD 1.1 Part 2 §3.4.28): its value
    space is the timezoned part of `xsd:dateTime`'s. So a timezoned `"…"^^xsd:dateTime` has its
    value in it, and a `dateTimeStamp` range holds it. Any other range keeps `P` out: a blank-node
    data range, `xsd:integer`, `xsd:date`, a user datatype. `P` may have no range at all.
  - **Nothing else names it.** `P` occurs in no other axiom but its declaration and annotations. So
    there is no domain, no `FunctionalDataProperty`, no other type and no key. There is no
    `SubDataPropertyOf`, `EquivalentDataProperties` or `DisjointDataProperties` at either end
    (`owl:propertyDisjointWith` or `owl:AllDisjointProperties`). There is no
    `NegativeDataPropertyAssertion` and no class expression.

  Read on the graph: every triple that names `P`, in any position, is one of `P rdf:type
  owl:DatatypeProperty`, `P rdfs:range DR`, `a P lit`, or a triple whose predicate is an annotation
  property. That reading runs after stage 0 ([§6.3](#63-normalization)). An annotated or reified
  assertion is the triple stage 0 rebuilds from its `owl:Axiom` node, as for any other reified
  axiom, and the node's own triples are header material, not occurrences. A literal-asserted
  property is asserted, so it is never idle.
- **Set aside.** An axiom is *inert* when it is one of these:
  - `DataPropertyDomain(P C)`, `DataPropertyRange(P DR)` or `FunctionalDataProperty(P)`, with `P`
    idle;
  - `SubDataPropertyOf(P Q)`, with `P` idle;
  - `EquivalentDataProperties(P₁ … Pₙ)`, with every `Pᵢ` idle;
  - `DisjointDataProperties(P₁ … Pₙ)`, where every pair has an idle member;
  - `SubDataPropertyOf(P owl:topDataProperty)`, a tautology;
  - `DataPropertyAssertion(P a lit)` and `DataPropertyRange(P DR)`, with `P` literal-asserted.
- **What stays out of profile.**
  - Every other data axiom. That includes every assertion on a property that is not
    literal-asserted, and every axiom on it.
  - Every other typed literal, even inside a range that names its datatype: `xsd:integer`,
    `xsd:decimal`, `xsd:boolean`, `xsd:anyURI`, `xsd:date`, and the rest. An ill-typed literal
    (`"x"^^xsd:integer`) is inconsistent, and HOWL validates the lexical forms of no other datatype
    yet. They stay out of profile until it does (issue #135). A string literal's only ill-formed or
    ill-typed forms are a non-`Char` form and a malformed tag, and a date-time's are the forms the
    rule above rejects; the definition excludes them all. That is why these kinds can go.
  - Any other use of `owl:topDataProperty`. OWL 2 DL forbids it (Structural Specification §11.2),
    and the argument below cannot cover it. The property's extension is never empty, so a range on
    it is inconsistent and a domain on it puts every individual into the class.
- **Lemma.** Let `A` be the inert data axioms of `O` on idle properties, and `A₂` the assertions and
  ranges of its literal-asserted properties. Then `O` and `O ∖ (A ∪ A₂)` agree on consistency, on
  the satisfiability of every class, and on every subsumption between classes.

  *Proof.* A model of `O` is a model of `O ∖ (A ∪ A₂)`. For the converse, take a model `I` of
  `O ∖ (A ∪ A₂)`. Let `I′` be `I` with every idle property's extension emptied, and with each
  literal-asserted `P`'s extension set to exactly `{(aᴵ, val(lit)) | DataPropertyAssertion(P a lit)
  ∈ O}`, where `val(lit)` is the literal's data value: a string, a string with its tag, or a
  date-time, with its timezone offset if it has one.
  - **`A` holds in `I′`.** Domains, ranges and functionality hold vacuously. An inclusion from an
    empty property holds trivially. An equivalence between empty properties holds. So does a
    disjointness in which every pair has an empty member.
  - **`A₂` holds in `I′`.** Each assertion holds by construction. Each range holds by the table
    above: every value in `P`'s extension is a value of some asserted literal, and `DR`'s value
    space contains it. Each literal's value exists: a string's form is a sequence of `Char`s, which
    is a lexical form of `xsd:string`, and its tag, if any, is well-formed; a date-time's form is
    valid, so it is a lexical form of its datatype and maps to a value.
  - **`O ∖ (A ∪ A₂)` still holds.** The only axiom of `O ∖ (A ∪ A₂)` that can mention an idle `P`
    is a `DisjointDataProperties`, because every other data-property axiom naming `P` is in `A`:
    the sub-properties of an idle property are idle. Emptying `P` keeps a disjointness true. No
    axiom of `O ∖ (A ∪ A₂)` mentions a literal-asserted property at all, by its definition. The
    two sets are disjoint, since a literal-asserted property is asserted and an idle one is not. And
    no axiom of `O` links them: every axiom naming a literal-asserted property is its declaration, an
    annotation, or in `A₂`, and none of those names a second data property.
  - **The classes do not change.** `I′` changes no class, individual or object property. No class
    expression mentions an idle or literal-asserted property, and no assertion an idle one. So every
    class has the same extension in `I′` as in `I`.

  Hence `I′ ⊨ O`, with the same class extensions as `I`, and the claims follow.
- **Not locality.** The alternative was to treat a literal assertion as ⊥-local, so that it left
  every module whose signature misses its property ([§8.4](#84-the-moose-tboxreasoner-port)).
  That is unsound for data. An assertion outside the signature can still make `O` inconsistent,
  through an ill-typed literal or a violated range, and an inconsistent `O` entails every query. So
  a module without it could answer `no` where the answer is `yes`. The lemma proves instead that
  the axioms it sets aside cannot do that, and keeps every other data axiom in every module as an
  omission.
- **Every rung applies it.** The lemma is about the theory, not a calculus. So `el` and `el++`
  reports on such input go from *inconclusive* to *coherent* when nothing else is omitted.
- **What it does not touch.** Assertions of any other typed literal, assertions on any property that
  is not literal-asserted, data restrictions in class expressions and keys still need a concrete domain or
  lexical validation, and no rung has either ([§14](#14-non-goals)).

The fallback covers what is left: a triple typable as neither a supported logical axiom nor an
annotation assertion is **out-of-profile**, never dropped. Getting that default backwards in either
direction is fatal — permissive drops logical axioms silently, strict never classifies anything.

**Anonymous class expressions gate deterministically.** A blank node in an operand position — an
`owl:Restriction` HOWL cannot represent, an unsupported list structure — is out-of-profile with a
**deterministic description** of what was rejected. No skolemization, no partial interpretation, no
crash. The description must be a function of the input alone, since it is hashed into the consumer's
verdict ([§6.8](#68-determinism-binding)).

**⊤ and ⊥ are reserved nodes.** `Concept`'s `(top)`/`(bottom)` constructors normalize to
`(class-node owl:Thing)` and `(class-node owl:Nothing)` ([§6.2](#62-data-model)). They are
*class*-tagged, so a punned IRI cannot collide with ⊥ — and `owl:Nothing` can never be an
individual anyway, since OWL 2 forbids reserved IRIs as named individuals. From `NormAxiom`
onward they are ordinary nodes needing no special case in the rule code — which is *why* normal-form
operands are flat identities rather than `Concept`s: `A ⊓ B ⊑ ⊥` is simply `(sub-and A B ⊥)`.

**ABox axioms are in v0. Class assertions become GCIs; role assertions become EDGES.** The
asymmetry is essential, not incidental:

| Assertion | Encoding |
|---|---|
| `C(a)` | the pre-normalization GCI `individual(a) ⊑ C` — `C` stays a full `Concept`, so `(B ⊓ ∃r.D)(a)` normalizes like any other right-hand side |
| `r(a,b)` | an edge emitted into **Δ₀** via `emit-edge` on the `LogicalEdge` (individual(a), r, individual(b)), plus `derived-sub(A)` to `individual(b)` for every `A ∈ ran_T(r)` — *not* the GCI `individual(a) ⊑ ∃r.individual(b)` |

> **Why role assertions are edges, not `individual(a) ⊑ ∃r.individual(b)`.** As semantics the
> existential reading is weaker: it says only "some member of `individual(b)`", so two assertions
> naming the same `b` may be witnessed by *different* members. But the calculus alone would not lose
> that identity — CR3 sends `∃r.individual(b)` to the one `individual(b)` context. What loses it is
> **range elimination** ([§6.3](#63-normalization)): it rewrites `C ⊑ ∃r.D` into
> `C ⊑ ∃r.X_{r,D}`, one fresh `X` **per role**, so `r(a,b)` and `s(c,b)` would reach two contexts,
> `X_{r,b}` and `X_{s,b}`, each carrying only its own role's range. Concretely:
>
> ```
> DisjointClasses(C, D)    range(r) = C    range(s) = D    r(a,b)    s(c,b)
> ```
>
> This ontology is **inconsistent**: `b` is in both `C` and `D`. Under the existential encoding the
> two ranges land on `X_{r,b}` and `X_{s,b}`, neither becomes unsatisfiable, and HOWL reports
> **coherent**. Installing the edge directly points both assertions at the one `individual(b)`
> context, the seeds put both ranges on it, and the disjointness fires. The direct edge with its
> seeds is exactly the eliminated form collapsed back onto `individual(b)`, and
> [§5.3](#53-the-abox-reduction-is-sound-and-complete) (L4) shows that collapse is exact, because
> `individual(b)` stands for one element.
>
> An earlier draft used the existential form and justified it by noting that nothing in a
> nominal-free fragment can force two *distinct* individuals to be equal. That is true and
> irrelevant: the failure is a single name occurring twice, not two names merging.
>
> **The reduction is proved in [§5.3](#53-the-abox-reduction-is-sound-and-complete)**, by reduction to
> the published EL++ calculus on a nominal-free CBox and its range-restriction extension; the ABox's
> nominals are discharged by a canonical-model argument, since the published nominal completeness
> fails ([KKS12]). The example above stays a
> **mandatory regression fixture** ([§10](#10-testing-strategy)): it is the smallest case that
> distinguishes the two encodings.

**Asserted edges enter through the delta, not the store — and they carry their ranges with them.**
Two things follow from the row above and neither is optional:

- **`emit-edge` into `Δ₀`, not a direct write to `succs`/`preds`.** An edge written straight into the
  store is invisible to the rules, exactly as a subsumer written straight into `S(·)` is
  ([§5.2](#52-the-exact-v0-language)'s seeding): CR4 and CR7 fire on edge deltas, through the role
  closure, so role hierarchies and chains would never apply to *asserted* edges while applying fine
  to derived ones. That
  asymmetry is invisible in any fixture whose assertions happen not to interact with an RIA.
- **Range seeds, because the elimination rewrite cannot reach an assertion.** The published
  construction rewrites existential GCIs only ([§6.3](#63-normalization)); an installed edge is not
  a GCI, so with range axioms eliminated and no propagation rule left, nothing would put `C` into
  `S(individual(b))` — and the identity fixture above would report *coherent* for a second,
  completely different reason. Seeding `ran_T(r)` at installation closes it.

Both encodings treat each individual as a concept name **in a separate tagged namespace**. (An earlier draft wrote
the first rewrite as `individual(a) ⊑ class(C)`, which is ill-typed for every non-atomic `C`: there
is no `class` constructor for a `Concept`, only `class-node` over an IRI. The rewrite happens
*before* normalization precisely so it does not have to.) The tag is not decoration: OWL permits class/individual punning, so
without it a class `:x ⊑ ⊥` and an unrelated individual `:x` merge into one context and the encoding
manufactures a false inconsistency ([§6.2](#62-data-model)'s `Node`). This is sound *and* complete
here precisely because the fragment has no nominals, functionality, or cardinality — nothing can
force two individuals to be equal, so no equality machinery is needed. (`sriq` has functionality
and cardinality, so it encodes assertions through nominals instead, [§5.5](#55-the-sriq-calculus).) It also means v0 answers
**TBox coherence plus assertion-driven clashes**, not full OWL consistency: without equality and
nominals there are OWL-inconsistent ontologies v0 cannot detect, which is why anything outside this
section is out-of-profile rather than best-effort.

This encoding is not a rounding-out of the fragment — it is **the feature that unblocks the first
consumer**. Under the engine HOWL replaces, any instance-bearing change is inconclusive, so the
whole promotion path is restricted to annotation-only changes until a real engine lands
([§8.4](#84-the-moose-tboxreasoner-port)). Nine lines of encoding in normalization is what lifts
that ceiling. It stays in v0.

**Saturation is initialized, and the seeds go in the DELTA — not the store.** For every node `N`
occurring in the normalized ontology, including fresh nodes ([§6.3](#63-normalization)):

```
S₋₁(N) := ∅                                        ; the store starts EMPTY
Δ₀(N)  := { derived-sub(N), derived-sub(⊤) }       ; the seeds are the first delta
```

so round 0 forms `S₀ = S₋₁ ∪ Δ₀ = {N, ⊤}` and joins `Δ₀` against it
([§6.4](#64-completion-rules)). Every context therefore starts *active*.

The distinction is not pedantry — putting the seeds straight into the store is a bug that disables
the entire reasoner. Semi-naive rules fire only on facts arriving in a delta; if `S₀` already holds
`{N, ⊤}` and every queue is empty, then `active` is empty at round 0, the driver reports `fixpoint`
immediately, and CR1–CR3 never see `N` or `⊤` at all. The result is a run that terminates instantly
and reports a complete, empty classification — sound, catastrophically incomplete, and it looks like
success. Seeding `⊤` this way is also what lets a `⊤ ⊑ C` axiom reach every context via CR1.

### 5.3 The ABox reduction is sound and complete

This section discharges [§12](#12-milestones--acceptance-criteria) M1 (f): the argument that the
[§5.2](#52-the-exact-v0-language) direct-edge encoding of the ABox is sound and complete. It is a
**reduction to published results** — EL++'s completion calculus on a **nominal-free** CBox, and
EL++'s range-restriction extension — plus the steps where HOWL's encoding differs from theirs, each
proved here because no citation covers it. The ABox enters as nominals (L1) and leaves them again
(L5, L8): the calculus is only ever applied where its completeness is undisputed.

> **Review status.** Written 2026-09-30.
> - **Adversarial review (Codex, four passes, 2026-09-30): signed off.** Its findings, each fixed in the
>   text: the theorem quantified over every class name, not the input signature; `⊥` as a premise,
>   filler and range filler lay outside [BBL05]'s normal form, and the "sink" claim needed a
>   dependency invariant; L5 ignored the removed `{a}` contexts' outgoing edges; L4 needed the
>   operational fixpoint argument, the `{a}`-to-`I_a` substitution and the empty-range case; L7 needed
>   the no-unregistered-address invariant; L1 overattributed the reduction; L9 stated soundness over
>   internal symbols; Lemma 3 was applied to names occurring in no axiom.
> - **Project owner: accepted, 2026-09-30.** M1 (f) is discharged ([§12](#12-milestones--acceptance-criteria)).
> - **Added 2026-09-30 (L0):** negation in positive positions ([§5.2](#52-the-exact-v0-language)) enters
>   as a model-preserving rewrite ahead of L1; L1–L9 are unchanged and apply to the rewritten theory.
>   Adversarial review (Codex, 2026-09-30): **signed off** — no counterexample to the equivalence
>   (including `E = ⊤`/`⊥`, no `P`, several `¬E`, a conjunctive `C`), to a negative range imposing
>   nothing under [BBL08]'s condition, to L0's fit with L1–L9, or to `expand-negation`. It found two
>   places where the independent census disagreed with the gate: `rdf:type` in its structural key
>   (fixed, with a test), and a complement node shared by a positive and a negative use, where the
>   census is deliberately stricter (documented). **Project owner: accepted, 2026-09-30.**
> - **Revised 2026-09-30 (L1, L5, L8):** the accepted text applied [BBL05] Lemma 3 to a CBox with
>   nominals, whose completeness [KKS12] refutes. The theorem is unchanged; the route now runs the
>   calculus on the nominal-free `T_H′` and recovers the nominals by a canonical model (L8), using
>   L5's invariant. Adversarial review of the revision (Codex, two passes, 2026-09-30): **signed off**,
>   no counterexample; two minor findings fixed (an unneeded, overstated aside about CR6 on `T_H`; "is [BBL05]'s calculus"
>   overstated, given L2's `⊥` forms). **Project owner: re-accepted, 2026-09-30.**

**Sources.** [BBL05] Baader, Brandt, Lutz, *Pushing the EL Envelope*, IJCAI 2005: EL++, whose basic
concepts include nominals `{a}` (§2 notes that ABox consistency reduces to subsumption, citing its
technical report; the reduction used here is elementary and given in L1); its **Lemma 3** states the completion rules CR1–CR11 sound and complete for a normalized CBox —
`A ⊑ B` iff `S(A) ∩ {B, ⊥} ≠ ∅` or `⊥ ∈ S({a})` for some nominal `{a}`. **Its completeness fails
with nominals:** [KKS12] Kazakov, Krötzsch, Simančík, *Practical Reasoning with Nominals in the EL
Family of Description Logics*, KR 2012, show that "this procedure is not complete for nominals" —
their Example 5, `A ⊑ ∃R.(B ⊓ {o})`, `A ⊑ ∃S.{o}`, `∃S.B ⊑ B`, entails `A ⊑ B`, which the rules do
not derive. So this argument uses Lemma 3's soundness (which [KKS12] confirms) on any CBox, but its
completeness only through the nominal-free canonical model of L8, checked here axiom by axiom.
[BBL08] Baader, Brandt,
Lutz, *Pushing the EL Envelope Further*, OWLED 2008: EL++ with range restrictions under the §3
syntactic restriction HOWL's gate enforces ([§5.2](#52-the-exact-v0-language)); its **Lemma 1**
eliminates ranges through fresh `X_{r,D}` and proves subsumption between concept names preserved.

**Setting.** `O = T ∪ A` is an ontology the gate accepts: `T` in the §5.2 language (nominal-free)
once L0 has rewritten its positive negations, `A` a set of `C(a)` and `r(a,b)`. From L1 on, `O`
and `T` name the rewritten theory, which L0 shows has the same models. Write `I_a` for `individual(a)`. HOWL (i) normalizes
`T ∪ {I_a ⊑ C | C(a) ∈ A}`, decomposes chains and eliminates ranges; (ii) seeds every context with
`{self, ⊤}`, installs each `r(a,b)` as the edge `(I_a, I_b)` stored under `r`, and seeds every
`A ∈ ran_T(r)` into `S(I_b)`; (iii) saturates with CR1–CR5 and CR7 (published CR11), matching role
inclusions through the told closure ([§6.4](#64-completion-rules)); (iv) reports.

**Theorem.** If `coverage.omitted = ∅` and termination is `fixpoint`, then:
`inconsistent true` iff `O` is inconsistent; for consistent `O`, `unsat A` iff `O ⊨ A ⊑ ⊥`, and
`entails-sub(A, B)` iff `O ⊨ A ⊑ B`, for all class names `A`, `B` **of the input signature** (the
names the report is about; a name the input never mentions has no context, and `entails-sub` does not
answer for it). Under partial coverage or a capped run, every finding reported is still **entailed**
by `O` (L9) — which is what lets an *incoherent* verdict stand whatever the coverage
([§6.2](#62-data-model)). "Complete" is relative to the input HOWL was given: with `owl:imports`, it
trusts the caller's attestation that the supplied documents are the import closure
([§6.2](#62-data-model)'s trust boundary), which no omission list can check.

**The route.** Seven theories, each shown to agree with the next on everything the report reads:

```
O  ─L0→  O_¬  (positive ¬E rewritten to ⊥ GCIs)  ─L1→  T_ν  (ABox as nominal GCIs)  ─L2→  T_n  (normal form)  ─L3→  T_e  (ranges eliminated)
   ─L4→  T_H  (X_{r,{b}} collapsed: HOWL's edges and seeds)  ─L5, L6, L7→  HOWL's saturation  ─L8→  report
```

**L0 — negation in positive positions is an equivalence** (elementary). Let `O_¬ = T_¬ ∪ A`, where
`T_¬` replaces each axiom §5.2's negation rewrite takes by its pieces. For every interpretation `I`
and concepts `C`, `P`, `E`:

1. `(P ⊓ ¬E)^I = P^I ∖ E^I`, so `C^I ⊆ (P ⊓ ¬E)^I` iff `C^I ⊆ P^I` and `C^I ∩ E^I = ∅`, that is
   `(C ⊓ E)^I = ∅`. Several `¬Eᵢ` conjuncts give one such conjunct each. With no `P`, the
   condition `C ⊑ P` becomes `C^I ⊆ Δ^I`, which always holds, so it is dropped.
2. `domain(r) ⊑ D` says `(∃r.⊤)^I ⊆ D^I`: case 1 with `C = ∃r.⊤`.
3. `range(r) ⊑ D` says every `r`-successor is in `D^I`. For `D = P ⊓ ¬E` that is: every
   `r`-successor is in `P^I` (`range(r) ⊑ P`), and none is in `E^I`, which is `(∃r.E)^I = ∅`.

The rewrite introduces no symbol, so `Mod(O) = Mod(O_¬)`, and every entailment the report reads is
the same for both. The gate evaluates **all** its conditions on `O_¬`, because the rewrite runs
first ([§5.2](#52-the-exact-v0-language)): regularity is untouched (no role axiom changes), the
range/composition condition reads `O_¬`'s ranges, and the rewrite applies only when every piece is in
the fragment, so `T_¬` is in the §5.2 grammar. That is the setting of L1–L9, verbatim, with `O_¬`
for `O`. The ABox is untouched, so `I_a` still occurs only where L1 puts it and L5's invariant is
unaffected.

**L1 — the ABox as nominals** (elementary). Let `T_ν = T ∪ {{a} ⊑ C | C(a) ∈ A} ∪
{{a} ⊑ ∃r.{b} | r(a,b) ∈ A}`. For every interpretation, `a ∈ C` iff `{a} ⊆ C`, and
`(a, b) ∈ r` iff `{a} ⊆ ∃r.{b}`; so `O` and `T_ν` have the same models. Name each nominal with a
fresh `I_a` (`I_a ⊑ {a}`, `{a} ⊑ I_a`), a conservative extension, and then **replace `{a}` by `I_a`
in every other axiom** — a substitution of equivalents, which preserves the models. From here on the
ABox axioms read `I_a ⊑ C` and `I_a ⊑ ∃r.I_b`, and a nominal occurs **only** in the two axioms
`I_a ⊑ {a}` and `{a} ⊑ I_a`. (That is HOWL's input: `I_a` is `individual(a)`.) Consistency is
decided in L8 by a model, not reduced to a subsumption: the reduction [BBL05] §2 gestures at would
route through Lemma 3's nominal arm, which [KKS12] refutes.

**L2 — HOWL's preprocessing yields [BBL05]'s normal form, conservatively.** HOWL's six `NormAxiom`
shapes (`A ⊑ B`, `A₁ ⊓ A₂ ⊑ B`, `A ⊑ ∃r.B`, `∃r.A ⊑ B`, `r ⊑ s`, `r₁ ∘ r₂ ⊑ t`) are [BBL05]'s normal
form. Each step introducing them is a conservative extension — every model of the output is one of
the input, and every model of the input extends to one of the output:
- **Definitional fresh names.** A fresh `X` stands for one expression `E`, defined `X ⊑ E` where `E`
  occurs positively, `E ⊑ X` where negatively, or both; extend by `X := E`. This needs the keys to be
  **injective** — two expressions sharing an `X` would give it both definitions — and HOWL's are:
  `concept-key` brackets every IRI (no IRI contains `<`, `>` or a space) and tags each form, the
  range key and the chain key separate their parts with spaces. (Each was once not injective; the
  fixtures `thing-key-collision`, `range-key-collision` and `chain-prefix-collision` pin it.)
- **Sugar and special forms.** `dom(r) ⊑ C` becomes `∃r.⊤ ⊑ X`, `X ⊑ C`. A complex range filler
  becomes `ran(r) ⊑ X`, `X ⊑ C`. `EquivalentClasses` becomes a star of inclusions, `DisjointClasses`
  pairwise `Cᵢ ⊓ Cⱼ ⊑ ⊥` — for two or more operands only, as OWL 2 requires (a list of fewer is
  decoded as unrecognized, `out-of-profile/disjoint-arity`). `TransitiveObjectProperty(r)` is
  `r ∘ r ⊑ r`.
- **Chains, decomposed left-associated.** `r₁ ∘ … ∘ rₙ ⊑ t` becomes `r₁ ∘ r₂ ⊑ u₂`,
  `uᵢ ∘ rᵢ₊₁ ⊑ uᵢ₊₁`, `uₙ₋₁ ∘ rₙ ⊑ t` with fresh `uᵢ`; extend by `uᵢ := r₁ ∘ … ∘ rᵢ`, and any model
  of the output satisfies the input by monotonicity of composition. The fresh `uᵢ` have no range
  and no super-role, so `ran_T(uᵢ) = ∅`.
- **The range restriction survives.** [BBL08] §3 requires: `r₁ ∘ … ∘ rₙ ⊑ s` (`n ≥ 1`) and
  `T ⊨ ran(s) ⊑ C` imply `T ⊨ ran(rₙ) ⊑ C`, over the told hierarchy. For `n = 1` it holds by
  construction (`ran_T` inherits along `⊑*`). For a chain as written, the gate enforces it with
  **the same** `C`, and the same expression gets the same fresh name, so `ran_T(t) ⊆ ran_T(rₙ)` as
  sets of names. After decomposition, the last piece keeps `rₙ` last, and every other piece's
  super-role is a fresh `u` with `ran_T(u) = ∅` — vacuous. (Right-association would put a fresh role
  last and break it.)
- **`⊥` where [BBL05]'s normal form has none.** [BBL05] allows `⊥` only as a conclusion; HOWL also
  lets it appear as a premise (`A ⊓ ⊥ ⊑ D`, `∃r.⊥ ⊑ D`), as an existential filler
  (`C ⊑ ∃r.⊥`) and as a range filler (`ran(r) ⊑ ⊥`), and gives `⊥` a context `S(⊥) = {⊥, ⊤}`. Each
  is the normal form of a [BBL05] axiom: a premise-`⊥` axiom is a tautology, dropped there;
  `C ⊑ ∃r.⊥` is `C ⊑ ⊥`, which HOWL derives by CR3 then CR5 (`⊥ ∈ S(⊥)`); `ran(r) ⊑ ⊥` is
  `ran(r) ⊑ Z`, `Z ⊑ ⊥`, which HOWL gets by using `⊥` itself as the filler. The two calculi then
  agree on every context that does not contain `⊥`, and on which contexts contain it. Let `B` be the
  contexts whose `S` contains `⊥` at the fixpoint. Every conclusion about a context `X` — a subsumer
  of `X`, or an edge leaving `X` — depends only on `S(X)`, `X`'s edges, and the `S` and edges of
  `X`'s successors (CR4, CR5, CR11); none depends on a predecessor, so a fact never moves forwards
  along an edge (in HOWL a CR4 or CR5 application is *triggered* in the successor, but its conclusion
  is about the predecessor). If a successor `Y` of `X` is in `B`, CR5 puts `X` in `B` too. So every
  conclusion about a context outside `B` depends only on contexts outside `B`,
  and there an extra form never fires: a premise-`⊥` axiom needs `⊥` in the context or in a successor.
  Hence outside `B` the facts are [BBL05]'s, and `B` is the same set in both — an extra form adds `⊥`
  only where [BBL05]'s counterpart does. Inside `B` the report reads only "`⊥` is here"
  (bottom-compression, [§6.7](#67-output--classification)), so whatever else HOWL derives there —
  outgoing CR3 edges included — changes nothing it reports.

**L3 — range elimination, in the stronger form its proof gives** ([BBL08] Lemma 1). Let `T_e` be
`T_n` with its range restrictions dropped and each `C ⊑ ∃r.D` with `ran_T(r) ≠ ∅` replaced by
`C ⊑ ∃r.X_{r,D}`, `X_{r,D} ⊑ D` and `X_{r,D} ⊑ A` for each `A ∈ ran_T(r)` (one `X` per `(r, D)`).
(a) Every model of `T_n` extends to one of `T_e`, with `X_{r,D} := {d ∈ D | ∃e. (e, d) ∈ r}`.
(b) Every model `J` of `T_e` yields a model `I` of `T_n` with **the same domain and the same concept
and nominal extensions**, by keeping only the `r`-edges whose target lies in every `A ∈ ran_T(r)`.
The proof is [BBL08]'s, case by case: `C ⊑ ∃r.D` survives because the witness is in `X_{r,D}`;
`∃r.C ⊑ D` because edges were only removed; `s ⊑ r` because `ran_T(r) ⊆ ran_T(s)`; `r₁ ∘ r₂ ⊑ r`
because `ran_T(r) ⊆ ran_T(r₂)` (L2); every range because of the filter. Nominal axioms and `I_a ⊑ C`
mention no role and are untouched. [BBL08] states the conclusion for subsumption between concept
names; (b) keeps every concept and nominal extension, so it also preserves `A ⊑ ⊥`, the `{a}`
subsumptions and, with (a), consistency.

**L4 — collapsing `X_{r,{b}}` gives HOWL's edges and seeds.** If `ran_T(r) = ∅`, L3 leaves
`I_a ⊑ ∃r.I_b` as it is (HOWL skips the rewrite for a role with no range, as the elimination itself
would impose nothing): it is already `T_H`'s form, CR3 yields exactly the asserted edge, and there is no
seed. Otherwise, in `T_e`, each `r(a,b)` has become
`I_a ⊑ ∃r.X`, `X ⊑ I_b`, `X ⊑ A` (`A ∈ ran_T(r)`), with `X = X_{r,I_b}` shared only by other
assertions `r(c, b)`. Let `T_H` replace each `I_c ⊑ ∃r.X` by `I_c ⊑ ∃r.I_b` and each `X ⊑ A` by
`I_b ⊑ A`, dropping `X`. In any model of `T_e`, `I_a = {a}` is non-empty, so `a` has an
`r`-successor in `X ⊆ I_b = {b}`: hence `X = I_b`, and the model satisfies `T_H`. Conversely a model
of `T_H` extends to `T_e` with `X := I_b`. So `T_e` and `T_H` are equisatisfiable and agree on every
name (for an inconsistent theory the first direction is vacuous and the second still gives it).

*Operationally.* HOWL holds `T_H`'s two new forms as facts rather than GCIs: `I_a ⊑ ∃r.I_b` as the
edge `(I_a, I_b)` stored under `r`, and `I_b ⊑ A` as the seed `A ∈ S(I_b)`. These reach the same
fixpoint because each GCI fires in exactly one context — L5 confines `I_a` to `S(I_a)` and `I_b` to
`S(I_b)` — so CR3 on `I_a ⊑ ∃r.I_b` produces exactly that one edge, and
CR1 on `I_b ⊑ A` exactly that one fact, and both premises hold from initialization. An asserted edge
is delivered like any derived one: `emit-edge` addresses its successor half to `I_a` and its
predecessor half to `I_b`, the two messages through which CR4, CR5 and CR11 see a CR3 edge
([§6.4](#64-completion-rules)). And `T_H` has **no** range restrictions left: no edge — asserted,
existential, or composed by CR11 — needs a range seed beyond these.

**L5 — HOWL runs the nominal-free calculus, and each `I_a` stays in its own context.** Let `T_H′` be
`T_H` without its nominal axioms `I_a ⊑ {a}` and `{a} ⊑ I_a`, reading each `I_a` as a plain class
name. `T_H′` is nominal-free: HOWL has no `{a}` contexts and no nominal rule (CR6) to omit. Its
standard forms run under [BBL05]'s rules; the additional `⊥` forms have the soundness and report
equivalence established in L2; and L8 checks every form directly in the canonical model. The invariant the rest
of the argument turns on: **`I_a ∈ S(C)` only if `C = I_a`.** By induction over rule applications:
the initial sets hold `{C, ⊤}`; no GCI of `T_H′` has an `I_a` on the right — `T` never mentions
individuals, ABox GCIs put `I_a` only on the left (`I_a ⊑ C`) or as an existential filler
(`I_a ⊑ ∃r.I_b`, whose CR3 conclusion is an **edge**, not a subsumer), and seeds add class names; so
CR1, CR2 and CR4 add only right-hand-side names, and CR5 adds only `⊥`.

**L6 — role inclusions through the told closure equal CR10.** HOWL stores each edge under the role it
was derived for and reads `(C, D) ∈ R(s)` as `(C, D)` stored under some `e ∈ sub*(s)`; call that
`R*(s)`. `R*` is closed under CR10 by transitivity of `⊑*`. HOWL's CR7 composes an arriving edge
stored under `e₁` for every `r₁ ∈ sup*(e₁)` with stored edges under every `e₂ ∈ sub*(r₂)`, and
stores `(C, E)` under `r₃` — CR11 over `R*`; CR4 and CR5 read `R*` the same way. Every stored edge
is a CR3 conclusion, an asserted edge, or a CR11 conclusion over `R*`, so `R*` is the published least
`R`. ([§6.4](#64-completion-rules); AD 017b993e.)

**L7 — every context a rule can address exists, seeded, from the start.** [BBL05] keeps
`S(C) = {C, ⊤}` initially for every basic concept. HOWL seeds a context for every node
`signature-nodes` returns — declared classes and individuals, both ends of every asserted edge, every
class-assertion subject, every seed target, every fresh node — and for `⊤` and `⊥`
(`make-initial-saturation`). The invariant needed is that no rule ever addresses anything else, and it
holds on complete input. A rule's conclusion goes to its own context, to a CR3 filler (a node of a
normal axiom), or to the endpoint of an existing edge (CR4, CR5, CR11), so every address is a node of
a normal axiom or of an asserted edge. Every such node is in the registry: a fresh node by its id, `⊤`
and `⊥` always, an individual because it is an assertion operand, and a class node because a class
used in an accepted axiom but not declared is a missing-declaration omission — excluded by
`coverage.omitted = ∅`. So `ensure-context`, which creates a context mid-run without seeds, is never
reached on complete input; it exists for the partial runs of L9 (`hazards/undeclared-filler`).
`T_H′` has no nominal basic concepts, so there are no `{a}` contexts to seed (L5).

**L8 — the report: soundness, and a canonical model in place of Lemma 3's nominal arm.** By L1–L7,
HOWL's `S` and `R*` are the closure of the nominal-free `T_H′` under [BBL05]'s rules, with L2's
`⊥` forms.
- **Sound.** Every fact HOWL holds is entailed by `T_H′` (Lemma 3's if-direction: each rule preserves
  [BBL05]'s invariants (I1)/(I2); L2 for the `⊥` forms), and `T_H′ ⊆ T_H`, so by `T_H` — and so, on input names, by `O`
  (L1–L4).
- **The canonical model.** Let `I` have domain `Δ = {d_C | C a context, ⊥ ∉ S(C)}`, interpret each
  name `A` — input, fresh or `I_a` — as `A^I = {d_C ∈ Δ | A ∈ S(C)}`, and each role as
  `r^I = {(d_C, d_D) ∈ Δ × Δ | (C, D) ∈ R*(r)}`. Because `S` and `R*` are closed under the rules,
  `I` satisfies every axiom of `T_H′`, form by form:
  - `A ⊑ B` and `A₁ ⊓ A₂ ⊑ B`: CR1, CR2. `⊤ ∈ S(C)` for every `C`, so `⊤^I = Δ`, and an axiom with a
    `⊤` premise holds too.
  - `A ⊑ ⊥`: `A ∈ S(C)` puts `⊥` in `S(C)` (CR1), so `A^I = ∅`. A premise-`⊥` axiom holds because
    `⊥^I = ∅`.
  - `A ⊑ ∃r.B`, and each asserted edge `I_a ⊑ ∃r.I_b`: `(C, B) ∈ R*(r)` (CR3, or the edge itself)
    and `B ∈ S(B)`; and `d_B ∈ Δ`, since `⊥ ∈ S(B)` would put `⊥` in `S(C)` by CR5. (This also covers
    L2's `C ⊑ ∃r.⊥`: such a `C` is never in `Δ`.)
  - `∃r.A ⊑ B`: CR4. `r ⊑ s`: `R*(r) ⊆ R*(s)`. `r₁ ∘ r₂ ⊑ r₃`: CR11 over `R*` (L6).

  By L5, `I_a^I ⊆ {d_{I_a}}`, with equality when `⊥ ∉ S(I_a)`. So **if `⊥ ∉ S(I_a)` for every
  `a`**, reading `{a}` as `{d_{I_a}}` satisfies `I_a ⊑ {a}` and `{a} ⊑ I_a`, and `I` is a model of
  `T_H` itself. That is the step [BBL05]'s nominal completeness was meant to supply, obtained here
  from L5 instead.
- **Inconsistency.** If `⊥ ∈ S(⊤)`, then `T_H′ ⊨ ⊤ ⊑ ⊥`. If `⊥ ∈ S(I_a)`, then `T_H′ ⊨ I_a ⊑ ⊥` while
  `T_H` makes `I_a = {a}` non-empty. Either way `O` is inconsistent. Otherwise `d_⊤ ∈ Δ`, so `Δ` is
  non-empty and `I` is a model of `T_H`, and `O` is consistent (L1–L4). So `O` is inconsistent iff
  `⊥ ∈ S(⊤)` or `⊥ ∈ S(I_a)` for some `a` — `detect-inconsistent`, exactly.
- **Consistent `O`.** If `S(A) ∩ {B, ⊥} = ∅` for input names `A`, `B` (`A` has a context, L7), then
  `d_A ∈ A^I` and `d_A ∉ B^I` in a model of `T_H`, so `O ⊭ A ⊑ B`; the converse is soundness. So
  `O ⊨ A ⊑ B` iff `S(A) ∩ {B, ⊥} ≠ ∅` — `entails-sub`, and the `sub`/`unsat` lines
  ([§6.7](#67-output--classification)). Under inconsistency every subsumption holds, which is
  `entails-sub`'s first arm.
- **Class answers do not depend on the ABox.** Edges into an `I_b` context start only at individual
  contexts (asserted edges; CR3 targets are never individuals; a CR11 edge ends where a stored edge
  ends), and CR4/CR5 propagate backwards along edges, so no class context sees an individual's
  facts. That matches the semantics: for consistent `O`, `O ⊨ A ⊑ B` iff `T ⊨ A ⊑ B`, since a disjoint
  union of a model of `O` and a countermodel of `T` is a model of `O`.

**L9 — soundness needs none of the completeness conditions.** On partial coverage HOWL reasons over
the accepted subset `O′ ⊆ O_¬`, and a capped run stops below the fixpoint. Soundness is stated over the
translated theory, where HOWL's internal symbols have a meaning: every fact HOWL holds is entailed by
`O′`'s translation `T_H(O′)` read with `I_a = {a}` and each fresh name as the expression it stands
for — `B ∈ S(C)` means `C ⊑ B`, an edge `(C, D)` under `r` means `C ⊑ ∃r.D`. That holds without the
completeness conditions: the definitional names and L1, L4 are conservative; L3 (a) — the direction
soundness uses — needs no range restriction, since `X_{r,D} := D ⊓ ⨅ran_T(r)` works for any chains;
the seeds use `ran_T` over `O′`, a subset of the ranges `O` imposes; and each rule preserves
[BBL05]'s invariants (I1)/(I2) (Lemma 3's if-direction). Only findings about **input** names are
projected back: `⊥ ∈ S(⊤)` or `⊥ ∈ S(I_a)` means `O′` is inconsistent, and `B ∈ S(A)` or
`⊥ ∈ S(A)` for input classes means `O′ ⊨ A ⊑ B` or `O′ ⊨ A ⊑ ⊥`. Every axiom of `O_¬` is entailed by
`O` (L0), so by monotonicity those are `O`'s consequences too, so an *inconsistent*, *unsatisfiable* or *subsumption* finding is sound whatever
the coverage.

**What (f) asked for, and where it is.**

| (f) subject | Lemmas |
|---|---|
| Repeated-name identity (one `b` in two assertions) | L4, L5, L8 (each `I_a` a singleton) |
| Asserted edges | L1, L4, L6 |
| Range seeding | L3, L4 |
| Interaction with role inclusions and chains | L2 (restriction survives decomposition), L3, L6 |
| Every node the encoding introduces has a seeded context | L7 |
| Negation in a superclass, domain or range (not an (f) subject; added with it) | L0 |

**What is not claimed.** Instance retrieval and realization (not part of the report); OWL consistency
beyond the §5.2 language (equality, nominals and the rest are out of profile, so their input is
*inconclusive*, never *coherent*); completeness under omissions or a cap (L9 is soundness only).

**Evidence beside the proof.** The argument is about the calculus; the fixtures and the differential
check the code against it. One fixture per lemma is diffed against HermiT
([§10](#10-testing-strategy)), and a randomized ABox differential (`make abox-fuzz`) compares HOWL
with HermiT over generated v0 ontologies with ABoxes.

### 5.4 The el++ calculus

The `el++` rung ([§5](#5-fragment-roadmap)) adds nominals, `ObjectHasSelf`, reflexive roles,
equality and inequality of individuals, negative assertions and the empty role to `el`. Its
completeness rests on **one** published proof that covers that whole combination:
**[Krö10] Theorem 2**, Krötzsch's materialisation calculus **Ksc** for classification in
SROEL(⊓,×). The other candidates do not cover it:
- [KKS12] Theorem 4 (ELK's nominal calculus) is proved for **ELO only**: no `⊥`, role hierarchies,
  chains, ranges or Self. Its claim that the results "can be applied to other logics from the EL
  family" is not a proof.
- [JAR14] (*The Incredible ELK*) proves EL<sup>+</sup><sub>⊥</sub> complete and handles nominals
  only where they are *safe* (its Theorem 4, Remark 2).
- [BBL05]'s completion rules are incomplete with nominals ([KKS12] Example 5,
  [§5.3](#53-the-abox-reduction-is-sound-and-complete)).

HOWL implements Ksc as published, with four changes of representation:
- **K2, sharing by monotonicity**, which needs no new proof;
- **K3, rule (4) as a flag**, which needs a paragraph;
- **K6, one shared saturation** for classes no nominal reaches, after [Krö10] Theorem 3;
- **K7, role inclusions read through the told closure** instead of rule (13) materialised.

Everything else here is the translation from OWL into [Krö10]'s language and the bookkeeping
around it.

> **Review status.** Written 2026-09-30.
> - **Adversarial review (Codex, 2026-09-30): signed off.** It found no counterexample to K0's
>   translation (reflexivity, the empty role, the dropped top-role inclusions, assertions, domains),
>   to the gate conditions after reflexive-role introduction and chain decomposition, to shared
>   definitional and range-filler names, to leaving out rules (19)–(22), to K2 under punning, or to
>   inconsistency through the `owl:Thing` run. It confirmed the Fig. 2 erratum. Three findings,
>   each fixed in the text: the `el`/`el++` report equality failed under a cap (now claimed for
>   complete runs only); a run stopped on `⊥` is complete for its answers but not its facts (K3);
>   and K5 conflated the raw queries with the report's exclusions (`owl:Nothing`, inconsistency).
> - **Project owner: accepted, 2026-09-30** (PR #8; spec approval recorded as AD 465af4c0).
>   `--profile el++` runs it since slice 6 (2026-10-02); it exited 3 until then.
> - **K7 (role inclusions read through the told closure) and cancellation added 2026-10-02** for
>   slice 6's memory work. **Adversarial review (Codex, 2026-10-02): no counterexample** to K7's
>   closure claim, checked through rules (2) and (29) at the stored role, both legs of (15), the
>   triple legs of (16)–(17), role cycles, fresh roles, reflexive roles, the empty role and role
>   assertions; K6's cones and safety depend only on triple endpoints. Three findings, each fixed in
>   the text: the report-equality claim holds for complete runs only; §5.4's introduction and the
>   §7 rows now name K6 and K7; and the gate gained an independent oracle (HermiT on conformance) and
>   targeted fixtures for what K7 changes. **Project owner: accepted, 2026-10-02** (PR #16), on
>   the condition that K7 passes its conformance gate before it ships.
> - **K6 (sharing) added 2026-10-01** for slice 5, at the owner's direction after slice 4's
>   feasibility checkpoint. **Adversarial review (Codex, 2026-10-01): no counterexample** to K6.1–K6.3
>   or the ⊥ detection; it checked rules (18) and (29) against fact (a), the rule (25) inner induction
>   and its use of earlier `self` facts, misclassification of safety through W's merged seeds (only
>   ever conservative), and seeding `Q` rather than every class name. One finding, fixed in the text:
>   fact (b) held only for fresh witnesses, not a role assertion's individual witness.
>   **Project owner: accepted, 2026-10-01** (PR #14; the calculus AD 5570d76e supersedes 42c907c9).

**Sources.** [Krö10] Markus Krötzsch, *Efficient Inferencing for the Description Logic Underlying
OWL EL*, Technical Report 3005, Institute AIFB, KIT, 2010 (the long version of *Efficient
Inferencing for OWL EL*, JELIA 2010). Used here: the SROEL(⊓,×) restrictions (§2), Definition 1
(normal form), Fig. 1 and Proposition 1 (normalisation), Fig. 2 (input translation), Fig. 3
(rules (1)–(29)), Theorem 1 with Lemmas 1–3 (Kinst complete for instance checking) and Theorem 2
(Ksc complete for classification). [JAR14] Kazakov, Krötzsch, Simančík, *The Incredible ELK*,
J. Automated Reasoning 53(1), 2014. [KKS12] as in [§5.3](#53-the-abox-reduction-is-sound-and-complete).

**The language.** `el++` accepts [§5.2](#52-the-exact-v0-language)'s language, the negation rewrite
included, plus the constructs below, translated into SROEL(⊓,×):

| OWL | SROEL(⊓,×) |
|---|---|
| `ObjectHasValue(R a)` | `∃R.{a}` |
| `ObjectOneOf(a)`, one individual | `{a}` |
| `ObjectHasSelf(R)`, `R` simple | `∃R.Self` |
| `ReflexiveObjectProperty(R)` | `⊤ ⊑ ∃S_R.Self`, `S_R ⊑ R`, with `S_R` a fresh role |
| `SameIndividual(a₁ … aₙ)` | `{a₁} ⊑ {aᵢ}`, `{aᵢ} ⊑ {a₁}` for each `i` |
| `DifferentIndividuals(a₁ … aₙ)` | `{aᵢ} ⊓ {aⱼ} ⊑ ⊥` for each `i < j` |
| `NegativeObjectPropertyAssertion(R a b)` | `{a} ⊓ ∃R.{b} ⊑ ⊥` |
| `owl:bottomObjectProperty` | a role name `N` with the axiom `∃N.⊤ ⊑ ⊥` |
| `R ⊑ owl:topObjectProperty`, `R₁ ∘ … ∘ Rₙ ⊑ owl:topObjectProperty` | dropped: tautologies |
| `ObjectPropertyRange(R D)` | `R ⊑ ⊤ × D` — native; `el++` eliminates no ranges |
| `ObjectPropertyDomain(R C)` | `∃R.⊤ ⊑ C` — **not** `R ⊑ C × ⊤`, see the gate conditions |
| `ClassAssertion(C a)`, `ObjectPropertyAssertion(R a b)` | `C(a)`, `R(a, b)` — native; no I_a encoding |
| every other construct of §5.2 | as in §5.2 |

**Out of profile in `el++`:**
- **anonymous individuals** — OWL 2 EL excludes them (Profiles §2.2.1), and so does a `sameAs`,
  `differentFrom` or `AllDifferent` with a blank-node member;
- `ObjectOneOf` with more than one individual (a disjunction);
- data: datatypes, data properties, a literal-valued `owl:hasValue`, `HasKey`;
- `owl:topObjectProperty` in any other position (`∃U.C`, `U ⊑ R`, `U` as a chain step, ranges,
  domains, assertions) — its consumers need their own lemma before they are taken;
- `ObjectHasSelf` on a role that is not simple;
- everything §5.2 omits for other reasons: inverses, `∀`, unions, cardinalities, `¬` outside a
  positive position, SWRL.

**Gate conditions.** Each is at least as strict as [Krö10]'s restrictions, never looser:
- **Regularity** ([§5.2](#52-the-exact-v0-language)), which OWL 2 requires and [Krö10] does not.
- **Range/composition** ([§5.2](#52-the-exact-v0-language)), which is [Krö10]'s
  `ran(T) ⊆ ran(S)` for every `R ∘ S ⊑ T` once K1 has named equal range fillers alike. The
  ranges are those after the negation rewrite. That is why **domains are not products**:
  [Krö10]'s `ran(R)` collects the right factor of every product above `R`, so `R ⊑ C × ⊤` would put
  `⊤` into `ran(R)` and refuse chains whose last role has no `⊤` range. `∃R.⊤ ⊑ C` is the same
  axiom semantically and puts nothing into `ran(R)`.
- **Self on simple roles only**, with "simple" as OWL 2 Structural Specification §11.1 defines it
  over the expanded RBox (transitivity as `R ∘ R ⊑ R`). That is [Krö10]'s condition, made stricter by
  treating the built-in roles as composite. `S_R` is simple by construction: nothing is below it.
- **Role conjunctions and products on the left** have no OWL syntax here, `U` being dropped, so
  [Krö10]'s restrictions on them hold vacuously.

**K0 — the translation preserves every entailment the report reads** (elementary, row by row).
- `∃R.{a}`, `{a}`, `∃R.Self`, `R ⊑ ⊤ × D`, `∃R.⊤ ⊑ C`, `C(a)` and `R(a,b)` are the Direct Semantics of
  the OWL constructs, read off.
- `SameIndividual`, `DifferentIndividuals` and the negative assertion: `a^I = b^I` iff
  `{a}^I ⊆ {b}^I` and `{b}^I ⊆ {a}^I`; `a^I ≠ b^I` iff `({a} ⊓ {b})^I = ∅`; and
  `(a^I, b^I) ∉ R^I` iff `({a} ⊓ ∃R.{b})^I = ∅`.
- `owl:bottomObjectProperty`: the Direct Semantics fixes `N^I = ∅`, and with `N` an ordinary role
  name, `∃N.⊤ ⊑ ⊥` holds iff `N^I = ∅`. The models coincide.
- `owl:topObjectProperty`: the Direct Semantics fixes `U^I = Δ × Δ`, so `R ⊑ U` and every chain into
  `U` hold in every interpretation. Dropping them removes nothing.
- `ReflexiveObjectProperty(R)` is a **conservative extension**. A model of the translation has
  `(x, x) ∈ S_R^I ⊆ R^I` for every `x`, so `R` is reflexive. Conversely, a model of the original,
  extended with `S_R^I := {(x, x) | x ∈ Δ}`, satisfies `⊤ ⊑ ∃S_R.Self` and `S_R ⊑ R`. `S_R` occurs
  nowhere else, so entailments over the input signature agree.
- The positive-`¬` rewrite is [§5.3](#53-the-abox-reduction-is-sound-and-complete)'s L0, which
  holds in any description logic.

**K1 — the normal form.** HOWL normalises by [Krö10] Fig. 1, which Proposition 1 proves conservative
over the input signature, with the choices [§5.3](#53-the-abox-reduction-is-sound-and-complete)'s
L2 already justifies for `el`:
- one definitional name per (expression, polarity), not one per occurrence;
- n-ary chains decomposed left-associatively through fresh roles. A fresh role has no range, so
  `ran(f) = ∅ ⊆ ran(S)` holds for `R ∘ S ⊑ f`, and `ran(T) ⊆ ran(Rₙ)` holds for the last step by the
  gate.
- **Equal range fillers get the same name.** The gate compares range fillers as class expressions,
  and the normaliser names them by the same key. So the input's condition is [Krö10]'s condition on
  the normal form.
- `⊤` and `⊥` become the names `owl:Thing` and `owl:Nothing`, with `top(owl:Thing)` and
  `bot(owl:Nothing)` — OWL's own `⊤ ⊑ owl:Thing` and `owl:Nothing ⊑ ⊥`.
- **Definition 1 is a type in HOWL**, not a check: every position it reserves for a class name
  takes a name that cannot be an individual, only `subClass` and a role assertion take a nominal,
  and a witness is a fresh id (`KName`, `KTerm`, `KscAxiom` in `src/types.slop`). An axiom
  outside the normal form cannot be built, so the type checker enforces it at every construction.
- **An erratum in [Krö10] Fig. 2.** It prints `R(a, b) ↦ subEx(a, R, b, b)`. `subEx` is ternary
  and encodes `∃R.A ⊑ C`; the four-place predicate is `supEx`, which encodes `A ⊑ ∃R.B` with its
  witness. So `R(a, b) ↦ supEx(a, R, b, b)`: "`a ⊑ ∃R.b`, witnessed by `b`". Rules (9) and (10)
  then give `triple(a, R, b)` and `inst(b, b)`, which is `R(a, b)` read through Theorem 1's output.

**The calculus.** HOWL's rules are [Krö10] Fig. 3's rules (1)–(29), each carrying the assumption
parameter of Theorem 2's Psc. Rules (19)–(22) are not implemented. Their EDB predicates,
`subRConj` and `subProd`, are empty for every ontology K0 produces, because OWL has no role
conjunction here and the only product on the left would be `U`'s definition, which K0 drops. A rule
with an empty body predicate never fires, so leaving it out changes no closure. Rule (13) is not
materialised: the engine reads role inclusions through the told closure (K7).

**K2 — sharing by monotonicity.** For every class name `q` that the report asks about, Ksc's facts
under `q` are exactly `closure(G ∪ {inst(q, q)})`, where `G` is the closure of Kinst over the
translated ontology:
1. Every Psc rule joins IDB atoms that carry **one** assumption variable, and Pinst has no
   constants. So Ksc's closure is the disjoint union, over `q`, of independent closures. Theorem 2's
   proof identifies the one for `q` with Kinst run on `I(KB) ∪ {inst(q, q)}`.
2. A class name never occurs in the first position of a Kinst fact: rule (1) seeds individuals,
   and the witnesses are fresh. Theorem 2's proof needs exactly that ("the same results as the
   assertion q(c) for a new individual c"). HOWL keeps a class and an individual spelled by the same
   IRI apart ([§6.2](#62-data-model)'s tagged `Node`), so this holds under punning too.
3. The least fixpoint is monotone and idempotent, and `I(KB) ⊆ G ⊆ closure(I(KB) ∪ {inst(q, q)})`.
   So `closure(G ∪ {inst(q, q)}) = closure(I(KB) ∪ {inst(q, q)})`.

K2 alone would compute `G` once, then run each `q` from `G ∪ {inst(q, q)}`, storing only the facts
not already in `G`. HOWL runs a `q` that way only when K6 says it must: a class whose existential
cone reaches no nominal is answered from one shared saturation instead (K6). Runs for names the
report never reads — fresh names, witnesses — are not made, because no output reads them.

**K3 — rule (4) as a flag; inconsistency.**
- Rule (4) is `bot(z) ∧ inst(u, z) ∧ inst(x, z′) ∧ cls(y) → inst(x, y)`. Under `q`, once some element
  `u` holds a class `z` with `bot(z)`, every element that holds anything holds every class.
  `inst(q, q)` is always present, so `q` then holds every class. HOWL represents that state by a
  flag, `unsat(q)`, and stops the run: every answer under `q` is then *yes*, which is what the
  materialised rule (4) would give.
- `u` is **any** element, not only `q`. Under `q`, `⊥` can arise at a nominal or a witness. For
  example, with `q ⊑ ∃R.(A ⊓ {a})`, `B(a)` and `A ⊓ B ⊑ ⊥`, the witness for `q` is `a` (rule 27), so
  `a` gains `A` and `⊥` arises at `a`, not at `q`. The flag tests every element.
- Without the flag, rule (4) has not fired, so the represented facts are the whole closure.
- **A flagged run is complete for its answers, not for its facts.** It may stop before deriving facts
  the closure contains: with `A ⊑ ⊥`, `A ⊑ C` and `C ⊑ B`, `A`'s run can raise the flag before
  `inst(A, B)`. That is harmless because the flag already makes every answer about `q` *yes*, and
  no answer reads the stored facts of a flagged run.
- **Inconsistency is `unsat(owl:Thing)`.** The ontology is inconsistent iff it entails
  `owl:Thing ⊑ owl:Nothing`, which Theorem 2 decides through the run for `q = owl:Thing`. Reading
  inconsistency from `G` alone would be wrong: with no individuals, `⊤ ⊑ ⊥` makes `G` empty. A `⊥`
  in `G` flags every run (by K2), so it is a shortcut, not a second definition.

**K4 — soundness under omissions and caps.** [Krö10] Lemma 1 shows every fact the rules derive is
entailed, rule by rule. A capped run stops at a subset of the closure. An omitted axiom leaves an
accepted subset `O′ ⊆ O_¬`, every axiom of which `O` entails (K0, and
[§5.3](#53-the-abox-reduction-is-sound-and-complete)'s L0). So every *inconsistent*, *unsat* and
*sub* finding is a consequence of `O` whatever the coverage, which is
[§6.2](#62-data-model)'s "partial results are sound".

**K5 — what the report reads.** Two layers, kept apart as [§6.7](#67-output--classification) keeps
them for `el`. The **raw queries**, for class names `A` and `B`, are:
- `unsat(A)`, K3's flag for `A`'s run, read through K6 when `A` is safe;
- `holds(A, B)` iff `unsat(A)` or `inst(A, B)` holds in `A`'s run (`inst_sc(A, B, A)`, Theorem 2's
  output), read from W when `A` is safe (K6);
- `inconsistent` iff `unsat(owl:Thing)`.

The **report** is then extracted exactly as `el`'s is, from [§6.2](#62-data-model)'s three reportable
sets, with these raw queries in place of `⊥ ∈ S(·)` and `B ∈ S(A)`:
- `unsatisfiable` covers input classes other than `owl:Nothing`, which satisfies `unsat(owl:Nothing)`
  by construction and is never a finding;
- an inconsistent ontology reports no unsatisfiable classes and no hierarchy;
- `entails-sub(A, B)` iff `inconsistent`, or `unsat(A)`, or `holds(A, B)`;
- the taxonomy is bottom-compressed.

So **on input inside `el`, when both runs are complete** (`fixpoint`, nothing omitted), the two
rungs print the same report except for the `profile` and `rounds` lines. Capped runs carry no such
claim: the two calculi spend their rounds differently, so a cap that lets `el` derive `A ⊑ B` in its
first round can stop `el++` in phase G before `A`'s run starts. Both are still sound (K4, L9).

**K6 — one shared saturation, and runs only where nominals reach.** K2 shares only `G`, so every
class re-derives the existential cone it reaches (measured below: EL-GALEN, ~3.8M facts per class
for a third of its classes). [Krö10] Theorem 3 drops the assumption parameter altogether for
nominal-free ontologies: one closure, with each class name an element seeded `inst(A, A)`, decides
every subsumption. Its proof shows why — a fact about an element holds under every assumption that
reaches it, unless nominals intervene. K6 takes that construction for the part of any `el++`
ontology that nominals cannot reach, and keeps K2's per-class runs for the rest.

*Definitions.* Let `P⁻` be Fig. 3's rules without (4) (K3 handles (4)). For a set `S` of seeds,
`C(S)` is the least set of facts containing `I(KB) ∪ S` and closed under `P⁻`. Then
`G = C(∅)`, `R_q = C({inst(q, q)})` (q's run, K2, without rule (4)), and
- **`W = C({inst(A, A) | A ∈ Q})`**, where `Q` is the set of classes the report asks about, `owl:Thing`
  included. W is K2's run for every class at once, which is wrong in general (two classes assumed
  non-empty together can be merged through a nominal) and right on the safe part below.
- `cone_F(x)`: the elements reachable from `x` by `triple` facts in `F`, `x` included.
- `x` is **tainted** if it is an individual or `inst(x, {a}) ∈ W` for some `a`; `x` is **safe** if
  no element of `cone_W(x)` is tainted. A successor of a safe element is safe.
- `W_S`: the facts of W whose subject (first argument) is safe.
- `ran(v)` is §5.2's: every `D` with `v ⊑* S` and `S ⊑ ⊤ × D`. K1 states the gate's condition on the
  normal form: `ran(T) ⊆ ran(S)` for every `R ∘ S ⊑ T`.

*Two facts used throughout.* (a) A class element occurs in `C(S)` only if its seed is in `S`: no
rule concludes a fact about a class element except about one already present, and nothing has a
class element as a `triple`'s object except rule (18)'s `triple(x, w, x)`, whose object already
occurs. (b) A **fresh** witness `w` — the auxiliary constant of an `A ⊑ ∃R.B` axiom — first occurs
in any `C(S)` through rule (9) or (10) on a premise `inst(x, A)` with `supEx(A, R, B, w)`: every other
rule's conclusion mentions only elements its premises mention, except (27)–(29), whose new elements
are individuals. Both rules then fire, so `inst(w, B) ∈ C(S)` and some `triple(x, R, w) ∈ C(S)`
whenever `w` occurs in `C(S)`. (A role assertion's witness is the individual itself, introduced by
rule (1); individuals are tainted, so K6 never needs (b) for them.)

*K6.1 — a safe element's facts are the same in every run.* For any seeds `S` ⊆ W's seeds and any
safe `x` occurring in `C(S)`: every fact of W about `x` is in `C(S)`.

*Proof*, by induction on the stage `n` at which W's naive evaluation derives a fact `f` about a safe
`x` occurring in `C(S)`. The cases are W's rule applications:
- Seeds: `x` is a class element, so (a) puts its seed in `S`. Rule (1): `x` would be an individual,
  which is tainted.
- Rules whose premises are about `x` itself, or about a successor `y` through a premise
  `triple(x, v, y)` — (2), (3), (5)–(9), (11)–(18), (23), (24), (26). Every premise is derived before
  stage `n` and is about `x` or `y`; `triple(x, v, y)` is in `C(S)` by induction, so `y` occurs in
  `C(S)`, and `y` is safe. So every premise is in `C(S)`, which is closed.
- Rule (10), `f = inst(w, B)`: by (b), since `w` occurs in `C(S)`.
- Rule (25), `f = inst(x, z₂)` from `triple(y, t, x)` with `y` arbitrary. Claim: for every
  `triple(y, t, x) ∈ W` derived before stage `n` and every `z₂ ∈ ran(t)`, `inst(x, z₂) ∈ C(S)`. By
  induction on that triple's derivation. (9): `t` is the role of the axiom whose witness is `x`; by
  (b), `C(S)` has `triple(x′, t, x)`, so by (13) and (25) it has `inst(x, z₂)` for all of `ran(t)`.
  (13), from `triple(y, t₀, x)` with `t₀ ⊑ t`: `ran(t) ⊆ ran(t₀)`. (15) and (16), from
  `triple(·, v′, x)` with `· ∘ v′ ⊑ t`: `ran(t) ⊆ ran(v′)` by the gate. (17) and (18), from
  `self(x, v′)` with `· ∘ v′ ⊑ t`: `ran(t) ⊆ ran(v′)`, and `self(x, v′)` is a fact of W about `x`
  derived earlier, so in `C(S)` by the outer induction; (14) and (26) then give `inst(x, z₂)`.
  (29)'s object is an individual, so not `x`. This is [Krö10] Theorem 3's inner induction for rule
  (25), restricted to safe elements.
- Rules (27)–(29): their conclusion is about an individual (27), about an element holding a nominal
  (28), or a `triple` into an individual (29). None of these is safe.

*K6.2 — a safe class is answered from W.* For a safe class `q`, `R_q = G ∪ W|cone_W(q)`, where
`W|cone_W(q)` is W's facts about elements of `cone_W(q)`.
- `⊇`: `G ⊆ R_q` by monotonicity. `q` occurs in `R_q`; along any W-path from `q`, K6.1 puts each
  `triple` in `R_q`, so every element of `cone_W(q)` occurs in `R_q`, and K6.1 puts its W-facts in
  `R_q`.
- `⊆`: `Y = G ∪ W|cone_W(q)` contains `R_q`'s seeds (`inst(q, q)` and rule (1)'s facts) and is
  closed under `P⁻`, so `R_q ⊆ Y`. Take a rule application whose premises are in `Y`. If they are
  all in `G`, so is the conclusion. Otherwise some premise is a W-fact about a cone element `s`.
  - If the conclusion's subject `c` is in the cone, every premise is in W, so the conclusion is a
    W-fact about a cone element (for (10) and (25), the conclusion's subject is a successor of a
    cone element, so in the cone too).
  - If `c` is not in the cone, `s` is a successor of `c` reached through a premise
    `triple(c, v, s)`, which is about `c` and so in `G`. Then `s` occurs in `G`, and K6.1 with
    `S = ∅` puts all of `s`'s W-facts in `G`: every premise is in `G` after all.
  - (27)–(29) have no premise about a cone element: a cone element holds no nominal, an individual
    is not in the cone, and a `triple` from a cone element into a nominal-holder would put it in the
    cone.

So for a safe `q`: `holds(q, B)` iff `unsat(q)` or `inst(q, B) ∈ W` (a class element is never in `G`),
and by K3 `unsat(q)` iff `G` holds `⊥` somewhere or some element of `cone_W(q)` holds `⊥` in W.

*K6.3 — an unsafe class runs over `G ∪ W_S`.* For an unsafe `q`, let `T = C(G ∪ W_S ∪ {inst(q, q)})`.
Then `T = R_q ∪ W_S`.
- `⊇` is monotonicity.
- `⊆`: `Z = R_q ∪ W_S` is closed. A conclusion about a safe element has its premises in W, so it is
  in `W_S`. A conclusion about an unsafe `c` has every premise in `R_q`: one about `c` is not in `W_S`;
  one about a successor `s` is reached through `triple(c, v, s) ∈ R_q`, so `s` occurs in `R_q` and
  K6.1 applies if `s` is safe. (10) concluding about an unsafe `w`, and (25) about an unsafe `x′`,
  cannot have a safe premise subject, whose cone would contain the unsafe element. (27)–(29)'s
  premises are about tainted elements or about elements with a `triple` into one.

So the engine runs `q` from `G ∪ W_S ∪ {inst(q, q)}` and stores exactly `R_q`'s facts outside the
base. `q`'s answers are read from the run. `⊥` under `q` (K3) is held by an element of `R_q`: an
unsafe one, whose fact is in `G` or committed by the run, or a safe one, whose W-fact is in the base.
Every element of `R_q` is reached by `triple`s from a seed, and the seeds (`q`, the individuals) are
unsafe, so a safe one lies in `cone_W(s)` for the first safe `s` on its path, entered by a `triple`
that is in `G` or committed by the run. So: `unsat(q)` iff `G` holds `⊥`, or the run commits a fact
`inst(u, owl:Nothing)`, or it commits a `triple(x, v, s)` with `s` safe and some element of
`cone_W(s)` holding `⊥` in W. A `triple` of `G` into such an `s` puts that `⊥` in `G` by K6.1.

*Inconsistency* stays `unsat(owl:Thing)` (K3), read through K6.2 or K6.3 as `owl:Thing` is safe or
not.

*What K6 does not claim.* No answer is read from W for an unsafe class: W's facts about tainted
elements can merge classes that are only jointly assumed non-empty (`q₁ ⊑ {a}` and `q₂ ⊑ {a}` give
`inst(q₂, q₁)` in W, but `q₂ ⊑ q₁` does not follow). Safety is computed on the complete W; a W cut
short by the cap decides nothing (below).

**K7 — role inclusions are read through the told closure.** Rule (13),
`subRole(v, w) ∧ triple(x, v, x′) → triple(x, w, x′)`, copies every triple up the role hierarchy;
on EL-GALEN, with 958 role inclusions, those copies are most of W (measured below). `el` stopped
materialising the same rule in M1 6b ([§5.3](#53-the-abox-reduction-is-sound-and-complete)'s L6), and
`el++` follows it.

*The representation.* Let `sub*`/`sup*` be the reflexive-transitive closure of the told `subRole`
axioms and its inverse. The engine applies every rule but (13), and stores each `triple` under the
role it was derived with. A rule premise `triple(x, v, y)` is read as **`triple*(x, v, y)`: some
`triple(x, e, y)` is stored with `e ∈ sub*(v)`**. Concretely, in the dispatcher:
- an arriving `triple(x, e, y)` is offered to the axioms of every `v ∈ sup*(e)` that the rule reads
  (`subEx` for (7), `subRChain` for (15)–(17) by either leg, `supProd` for (23)–(26)), with `v` as
  the triple's role;
- a stored leg is walked under every `e′ ∈ sub*(v)` of the role the axiom names, with the axiom
  rewritten to name `e′`, so each per-instance rule function still sees one concrete role and its
  proved contracts apply unchanged;
- rules (2) and (29), whose conclusion copies the premise's role instead of naming an axiom's, are
  applied to the stored role only; their conclusions are themselves read through, and rule (14)
  (kept materialised: `self` facts are few) gives (2)'s `self` its super-roles.

*Claim.* For every seed set, the facts the engine stores — `inst` and `self` as stored, and
`triple*` for triples — are exactly Psc's closure with rule (13).
- **Every stored fact is in Psc's closure.** Each engine rule application is a Psc application on
  `triple(x, v, y)`, which Psc has from the stored `triple(x, e, y)` by rule (13) applied along
  `e ⊑* v`. Each rule (2) or (29) application on a stored role is literally Psc's.
- **Psc's closure is covered.** Let `D` be the stored facts, plus `triple(x, v, y)` for every
  stored `triple(x, e, y)` and `v ∈ sup*(e)`. `D` contains the seeds and is closed under Psc's
  rules. Rule (13) maps `triple(x, v, y) ∈ D` (via `e ⊑* v`) and `v ⊑ w` to `triple(x, w, y)`,
  which is in `D` because `e ⊑* w`. Every other rule's triple premises, read in `D`, are
  `triple*`-reads the engine makes. Its conclusion is stored, or is a `triple` read through `D`'s
  own definition. For (2), `self(x, v)` for `v ⊒* e` comes from (2) on `e` and then (14). For (29),
  `triple(z, u, a)` for `u ⊒* e` is read through from the stored `triple(z, e, a)`.

So Psc's closure is `D`, the least fixpoint containing the seeds and closed under the rules.

*What depends on it.* K2–K6 are stated over Psc's closure, so they hold of the engine as stored.
K6's cones and safety depend only on which elements a `triple` joins, and `triple*` joins the same
pairs as the materialised closure. The literal reference evaluator keeps rule (13), so the
engine-against-reference differential checks K7 on every fixture. The `rounds` figure can drop
where a hierarchy is in play: a super-role consequence no longer waits a round per level, as for
`el`. **On complete runs** every other report line is unchanged. A capped run carries no such
claim: K7 can reach a consequence rounds earlier than rule (13) would (`A ⊑ ∃r.B`, `r ⊑ s`,
`∃s.B ⊑ C` gives `C` from the stored `r` triple without waiting for its `s` copy), so a cap between
the two can leave one engine capped where the other is complete. Both are sound (K4).

*The gate K7 must pass before it ships* (owner's condition: K7 must not break `el++`
conformance). Three checks, because no one of them is enough alone.
- **Against the published rules.** The literal reference evaluator keeps rule (13), and the engine
  must answer every class as it does on every `el++` fixture. That includes new fixtures for what
  K7 changes:
  - a chain whose legs are stored under sub-roles of the axiom's roles, with each premise arriving
    first in turn;
  - Self on a sub-role, through (2) and (14), feeding a chain and a range;
  - (29) re-pointing a triple whose role has super-roles;
  - ranges on a super-role;
  - a role cycle from equivalent properties;
  - K6's safe-base boundary reached through a sub-role.
- **Against an independent oracle.** Every W3C OWL 2 and ELK conformance ontology inside `el++` (no
  omission under the `el++` gate) gives its stated result, checked against HermiT where the suite
  states none.
- **Against the engine before K7.** `main` before K7 and the engine with it give identical per-class
  answers — every `unsat(A)`, every `holds(A, B)`, inconsistency — on those conformance ontologies,
  every `el` and `el++` fixture, OBI, GO and EL-GALEN.

A single difference anywhere withholds K7: it is then a bug in the implementation or in this
lemma, and is resolved before anything ships.

*The gate's result (2026-10-02, slice 6's engine): no difference anywhere.*
- **Against the published rules.** The reference differential agrees on all 29 `el++` fixtures, 8 of
  them (21–28) new for K7, and every pinned entailment holds, the non-entailments included.
- **Against an independent oracle.** 115 conformance ontologies are inside `el++` whole. All give the
  suite's stated result (105 `ok`, none failing). HermiT agrees with 113 of them entailment for
  entailment; it cannot load the other two (`New-Feature-AnnotationAnnotations-001`,
  `WebOnt-Thing-003`), whose stated results HOWL meets.
- **Against the engine before K7.** Identical, `rounds` aside, on all 146 conformance reports, all 98
  corpus fixtures, and every class's answers on OBI (5,241), GO (51,988) and EL-GALEN (23,138).

Each part of the read-through was seen to fail under a mutation, each caught by the reference
differential or a pinned entailment:
- dropping `sup*` for an arriving triple;
- dropping `sub*` at each of the five stored-leg walks (rule (7) from `inst`, both legs of (15), and
  (16) and (17) from `self`);
- closing the hierarchy downward;
- reading `e ⊑* v` as `e = v`.

**Cancellation.** `cancel-ptr` is checked at every round boundary of every phase, and between the
runs of phase Q. A cancelled run yields `Fault::cancelled` and no Outcome, as for `el`
([§6.8](#68-determinism-binding)): a cancelled partial state is timing-dependent. As in `el`, the
flag is read before the cap, so a run with work pending is cancelled even with no round left to
spend.

**Rounds and the cap.** A round is one semi-naive step of all rules over the previous round's new
facts. It is a **barrier**, as `el`'s are ([§6.8](#68-determinism-binding)):
- the store `Sₙ` is frozen at the round's start, `Δₙ` included;
- every fact of `Δₙ` is derived against the frozen `Sₙ`. The derivations run in parallel over
  contiguous chunks of `Δₙ` (`--workers`), each keeping the conclusions `Sₙ` lacks;
- a commit, in `Δₙ`'s order, dedups them into `Sₙ₊₁` and `Δₙ₊₁`, raising K3's flag at the first
  `⊥` it stores. It runs on up to `--workers` threads over a store sharded by element, and is
  identical to committing serially: each fact is deduplicated in one shard, in `Δₙ`'s order, and
  `Δₙ₊₁` keeps that order. A round that may raise the flag in a run that stops at `⊥` commits
  serially, since only the serial commit can stop at the first one.

A derivation reads only the frozen store, and the commit sees the same sequence at every worker
count. So `Δₙ₊₁`, the flag and the rounds count, and with them every report, capped runs
included, are the same at every W. Phases G and W derive and commit in parallel. Phase Q's runs
use one worker each, since they already run in parallel across classes. (Until 2026-10-02 the engine
committed each conclusion as it derived it, so later derivations of the same round saw it. That
made the engine sequential, and its `rounds` counts differ slightly from these; its answers do
not.) Phase G runs first, then phase W (K6), then phase Q runs each unsafe `q` over `G ∪ W_S`.
- `rounds` = `rounds(G)` + `rounds(W)` + the most rounds any single unsafe `q` took.
- `--max-iterations n` bounds that same sum: W gets what G leaves, and phase Q's runs get what G and
  W leave. A phase stopped by the bound makes the termination `resource-limit`.
- **A capped W answers nothing.** Safety is a property of the complete W (K6), so when W is cut short
  no class is answered from it and phase Q does not run; the report carries `G`'s findings only
  (inconsistency if `G` holds `⊥`), which are sound (K4).
- A run stopped by `unsat(q)` counts as finished, not capped: its answers are complete (K3).
- Runs are independent, so the report is the same at every worker count
  ([§6.8](#68-determinism-binding)).

**Cost, stated plainly.** With K6, an ontology without nominals is one saturation, as in `el` and
ELK: every class is safe. Only classes whose existential cone reaches an individual or a nominal
pay a run of their own, and each such run re-derives only what is not safe (K6.3). Before K7, rule
(13) was materialised, so a deep role hierarchy multiplied `triple` facts in W, once rather than per
class; K7 stores each triple once.

**Measured before K6 (slice 4's single-threaded prototype, `src/kscsat.slop`, K2 only; arm64, this
repo's corpus).**
- OBI, el++ projection: all 5,241 classes in 1.6 s, a mean of 178 facts per class run.
- GO: 0.6 ms per class on a 1-in-20 sample, about 31 s projected for its 51,988 classes.
- EL-GALEN: 1.8 s per class on 11 sampled classes, about 11.5 h projected, 7.9 GB peak. The cost is
  bimodal: a class needs under 400 facts, or about 3.8M (594k `inst`, 3.2M `triple`) when its
  existential cone reaches the anatomy part. Every such class re-derives that cone, which is what K6
  removes.

**The store keeps ids.** The engine stores a fact as 16 bytes of dense ids (`src/kscids.slop`), and
an index entry as the one id its key does not give. The ids are arithmetic over the Ints the engine
boundary already renamed classes, roles and witnesses to, plus a table, fixed before any run, of
what still carries an IRI: individuals, nominals, owl:Thing and owl:Nothing. The rules, the deltas
and `ksc-join` still see whole facts, encoded on the way into the store and decoded on the way out.
The encoding is a bijection on what it covers, like the renaming, so it needs no lemma. It is tested
as one (every fact Psc derives on every fixture round-trips, distinct facts staying distinct), and
the stored G is compared with Psc's G fact for fact, through K7.

**Measured (slice 6's engine; G and W single-threaded, phase Q parallel; same machine; reasoning
times are the median of three runs, without parse and decode).**
- OBI: 0.15 s for all 5,241 classes; 156 are unsafe and run on their own.
- GO: 0.86 s; every class is safe, so it is one saturation, of 1.07M facts.
- EL-GALEN: 3.75 s; every class is safe. W holds 3.3M facts where rule (13) made it 10.3M, in 28
  rounds where it took 32.
- **On four workers** (barrier rounds, phase W in parallel): EL-GALEN 1.9 s and GO 0.56 s, down
  from 5.0 s and 1.2 s when phase W ran on one thread (`howl validate --profile el++`, reason
  phase). At eight workers they are 1.5 s and 0.45 s.
- **With the parallel commit** (2026-10-04; median of 3, the same session for both builds):

  | | W = 1 | W = 4 | W = 8 |
  |---|---|---|---|
  | EL-GALEN, serial commit → parallel | 3.41 → 3.48 s | 1.49 → 1.31 s | 1.19 → 0.90 s |
  | GO, serial commit → parallel | 0.84 → 0.85 s | 0.44 → 0.40 s | 0.38 → 0.31 s |

  Peak memory at four workers falls from 818 to 644 MB on EL-GALEN and from 630 to 565 MB on GO.
  One worker is about 2% slower: the shard lookup on every read, and filing split in two.
- **Peak resident memory**, `howl validate --profile el++ --workers 1`, against `el` on the same
  input:

  | | `el` | `el++`, K6 only | with K7 | with the id store |
  |---|---|---|---|---|
  | OBI | 109 MB | — | — | 97 MB |
  | GO | 565 MB | — | 1.30 GB | 622 MB |
  | EL-GALEN | 440 MB | 11.6 GB | 3.24 GB | 807 MB |

  Most of the step from 3.24 GB was a leak, not the encoding: each round's new delta grew in the
  store's arena, which is never freed, rather than in its own, about 0.9 GB on EL-GALEN.

**What is not claimed.**
- Instance retrieval is not in the report, although Kinst decides it (Theorem 1).
- Datatypes, keys, anonymous individuals, multi-member `ObjectOneOf` and `owl:topObjectProperty`
  outside a super-role position are out of profile, so their input is *inconclusive*, never
  *coherent*.
- There is no completeness under omissions or a cap: K4 is soundness only.
- **Not `ElPlusPlus`.** EL++ [BBL05] includes concrete domains, which `el++` omits. So the rung
  registers as `BoundedDl`, naming its logic ([§8.4](#84-the-moose-tboxreasoner-port)).

### 5.5 The sriq calculus

The `sriq` rung ([§5](#5-fragment-roadmap)) reasons over the **SRIQ object fragment with an ABox**:
`el`'s language plus inverse roles, `∀`, unions, full negation, qualified number restrictions,
`ObjectHasSelf`, every property characteristic OWL 2 DL allows, and every kind of object assertion.
It does **not** take class nominals (`ObjectHasValue`, `ObjectOneOf`). Those belong to a possible
later rung, `sroiq`, and nothing here may wall that rung off.

Its completeness rests on two published results, applied in sequence:
- **[Sim12] Theorem 3** eliminates complex role inclusions (chains, transitivity, and inclusions
  into the roles they make non-simple). It keeps every consequence over concepts, simple roles and
  individuals.
- **[TGH21] Theorems 1 and 2** prove the consequence-based calculus for ALCHOIQ+ sound, and
  complete for query clauses on any saturated context structure that meets Theorem 2's conditions. Without constants it is
  [Bate+18]'s calculus for ALCHIQ+, whose Theorems 8 and 9 are the special case ([TGH21] §4, and
  Theorem 6's proof).

**Why [TGH21] and not [Bate+18]: the ABox.** [Bate+18] has no individuals. [TGH21] normalises an
assertion through nominals (its §2.3). `R(a, b)` becomes `{a} ⊑ ∃R.{b}`, and that `{b}` becomes a
DL11 clause, `B(x) → x ≈ b`. Table 1 has no form for a role assertion without one. So nominals still
reach the calculus, as the encoding of assertions, even though the gate refuses them in class
expressions. HOWL therefore implements [TGH21] **whole, the Nom rule included** (S3). Dropping Nom
would need a new proof that it never fires on `sriq` input. Implementing the published rule needs
none, and `sroiq` needs that rule anyway.

HOWL implements [TGH21] as published. The rest of this section is the translation from OWL into its
normal form, the chain elimination in front of it, and the bookkeeping around them. The choices
[TGH21] leaves open are fixed in S5 and S6, each with its argument.

> **Review status.** Written 2026-10-08 on the `sriq-spec` branch.
> - **Adversarial review (Codex, three passes, 2026-10-08): signed off.** It found no
>   counterexample to:
>   - the role gate (the collapse of role-equivalence classes, and the constraint check over `R^c`);
>   - S1's elimination after the ABox encoding, with symmetric roles, `Ref` on non-simple roles,
>     and negative assertions on transitive roles;
>   - S6's R4: multi-premise rules, Succ and r-Succ with ground `K2` atoms, new contexts and
>     constants, equality at the root, and premises deleted in the round they are used;
>   - the data lemma, with top and bottom data properties, equivalence, disjointness,
>     functionality and the direction of the hierarchy.
>
>   Its findings, each fixed in the text:
>   - the stored Λ needed an argument that it changes no run (S3);
>   - a negated filler such as `∀R.¬B` had no Table 1 form (S2);
>   - `owl:Thing`'s queries needed an empty body (S4);
>   - R7 claimed monotonicity in the cap for the bottom-compressed report, not just the raw queries;
>   - E3 was left owed, and is now settled with a proof;
>   - `docs/coverage.md` misstated "idle".
> - **Project owner: accepted, 2026-10-08** (PR #34; spec approval recorded as AD e81ee7a2).
>   `--profile sriq` exited 3 until the wiring slice (11b), which made it selectable.
> - **Built so far:** the language's representation (`RoleId`'s inverse arm, [§6.2](#62-data-model))
>   and the gate below, with the census's independent column (slice 4). The gate runs only under
>   test until the wiring slice.
> - **Amended 2026-10-09 (slice 5):** S2 pins [TGH21] Table 1 and the choices it leaves open, and S5
>   lists `S_{B₂}`. Until S1 is built (slice 6), the normaliser refuses an input with a complex RIA,
>   transitivity included, with that reason, rather than normalise it wrongly.
> - **Amended 2026-10-09 (slice 6):** S1 pins what [Sim12] leaves open and corrects two errata in it
>   (see "What S1 fixes"). The size guard omits only the chains, and a HermiT differential checks
>   the normaliser's stages ([§10](#10-testing-strategy)).

**Sources.**
- **[TGH21]** Tena Cucala, Cuenca Grau, Horrocks, *Pay-as-you-go consequence-based reasoning for
  the description logic SROIQ*, Artificial Intelligence 298 (2021), article 103518,
  DOI 10.1016/j.artint.2021.103518. The authors' PDF is on cs.ox.ac.uk; there is no arXiv version.
  Used:
  - §2.1: containment up to redundancy, `∈̂`;
  - §2.3 and Table 1: the normal form and DL-clauses;
  - Definitions 1–7: nominal labels, context terms and clauses, context structures, triggers,
    expansion strategies, soundness, admissible orders;
  - Tables 2 and 3: the rules;
  - Theorems 1 and 2: soundness and completeness;
  - §5.1: Definition 9, Algorithm 1 and Corollary 1;
  - Theorems 5 and 6: termination and complexity;
  - §4.2: the Sequoia context order, with its admissibility proof in Appendix A.
- **[Bate+18]** as in [§5](#5-fragment-roadmap): Table 2, Definition 4, Theorems 8 and 9,
  Propositions 10–12, and the trivial, eager and cautious strategies (§4.2).
- **[Sim12]** František Simančík, *Elimination of Complex RIAs without Automata*, DL 2012. Used:
  - §2.1: SROIQ with the simple roles given in the signature, and ≺-regular RBoxes;
  - Definitions 1–6, Proposition 2, and Theorems 1–3.
- **[TGH18]** The IJCAI 2018 paper that [TGH21] extends (arXiv:1805.01396). Its Nom, Join and r-Succ
  rules and its orders differ from [TGH21]'s, so it is cited only for one remark on Nom.

**The language.** The OWL constructs, and what S0 makes of each before chain elimination. `R` and
`S` are object property expressions, possibly `ObjectInverseOf`. `C` and `D` are class expressions
from this table.

| OWL | SROIQ, before [Sim12] |
|---|---|
| `owl:Thing`, `owl:Nothing`, `ObjectIntersectionOf`, `ObjectUnionOf`, `ObjectComplementOf` | `⊤`, `⊥`, `⊓`, `⊔`, `¬` |
| `ObjectSomeValuesFrom(R C)`, `ObjectAllValuesFrom(R C)` | `∃R.C`, `∀R.C` |
| `ObjectMinCardinality`, `ObjectMaxCardinality`, `ObjectExactCardinality` (`n R C`; unqualified means `C = ⊤`), with `R` simple and `n ≤ 16` | `≥n R.C`, `≤n R.C`, and both |
| `ObjectHasSelf(R)`, `R` simple | `∃R.Self` |
| `SubClassOf`, `EquivalentClasses`, `DisjointClasses`, `DisjointUnion(C D₁ … Dₙ)` | GCIs. `DisjointUnion` is `C ≡ D₁ ⊔ … ⊔ Dₙ` with the `Dᵢ` pairwise disjoint |
| `ObjectPropertyDomain(R C)`, `ObjectPropertyRange(R C)` | `∃R.⊤ ⊑ C`, `⊤ ⊑ ∀R.C` |
| `SubObjectPropertyOf` with or without a chain, `EquivalentObjectProperties`, `InverseObjectProperties(R S)` | RIAs. `R ≡ S⁻` is `R ⊑ S⁻` and `S⁻ ⊑ R` |
| `TransitiveObjectProperty(R)`, `SymmetricObjectProperty(R)` | `R ∘ R ⊑ R`, `R⁻ ⊑ R` |
| `ReflexiveObjectProperty(R)` | `Ref(R)` |
| `IrreflexiveObjectProperty(R)`, `AsymmetricObjectProperty(R)`, `DisjointObjectProperties`, all on simple roles | `Irr(R)`, `Dis(R, R⁻)`, `Dis(R, S)` for each pair |
| `FunctionalObjectProperty(R)`, `InverseFunctionalObjectProperty(R)`, `R` simple | `⊤ ⊑ ≤1 R.⊤`, `⊤ ⊑ ≤1 R⁻.⊤` |
| `owl:bottomObjectProperty` | a role name `N` with `∃N.⊤ ⊑ ⊥`, as in [§5.4](#54-the-el-calculus) |
| `R ⊑ owl:topObjectProperty`, or a chain into it | dropped as tautologies, as in [§5.4](#54-the-el-calculus) |
| `ClassAssertion(C a)` | `{a} ⊑ C` |
| `ObjectPropertyAssertion(R a b)` | `{a} ⊑ ∃R.{b}` |
| `NegativeObjectPropertyAssertion(R a b)` | `{a} ⊑ ∀R.¬{b}` |
| `SameIndividual(a₁ … aₙ)` | `{a₁} ⊑ {aᵢ}` and `{aᵢ} ⊑ {a₁}` for each `i` |
| `DifferentIndividuals(a₁ … aₙ)` | `{aᵢ} ⊓ {aⱼ} ⊑ ⊥` for each `i < j` |
| data axioms that [§5.2](#52-the-exact-v0-language)'s data lemma sets aside | inert, as in every rung |

The `{a}` in the assertion rows are the only nominals, and only assertions produce them.

**Out of profile in `sriq`:**
- **Class nominals:** `ObjectHasValue`, `ObjectOneOf`. They belong to `sroiq`.
- **Anonymous individuals.** A later amendment may treat them as fresh named individuals
  (Skolemisation). That preserves every entailment that does not mention them, but it needs a
  canonical name for each, and blank-node labels do not give one ([§6.8](#68-determinism-binding)).
- **`owl:topObjectProperty` anywhere but a super-role.** The universal role has no [TGH21] form.
- **A cardinality with `n > 16`.** This is a resource guard, not a proof condition. Numbers are
  coded in unary, so a `≤n` clause has `C(n+1, 2)` equalities in its head. A gate stricter than its
  proof is allowed (Constraint ae25e3d4).
- **Other data, `HasKey`, `DatatypeDefinition` and SWRL.** "Other data" means anything the data
  lemma does not set aside.
- **RBoxes:** an RBox the gate below rejects, and the property chains (transitivity included)
  that S1's size guard omits.

**Gate conditions.** They are [Sim12]'s preconditions, checked as written, so the gate is exactly
as strict as the proof.
- **Simple roles.** "Simple" is as OWL 2 Structural Specification §11.1 defines it, over `AllOPE`,
  with `→` taking inverse and symmetric axioms into account. Cardinalities, Self, and functional,
  inverse-functional, irreflexive, asymmetric and disjoint axioms take simple roles only (§11.2's
  restriction on simple roles). This fixes [Sim12]'s `Σ_S`: a RIA between simple roles is simple,
  and every other RIA is complex.
- **Role-equivalence classes are collapsed first** (S0). Every strongly connected component of `→`
  becomes one role.
- **≺-regularity** ([Sim12] §2.1) of the completion `R^c` of the collapsed RBox: there must be a
  regular order under which every complex RIA has one of the forms (R1)–(R5). The check is
  [§5.2](#52-the-exact-v0-language)'s, with its dominance rule and witness policy, but over a
  different constraint set:
  - each complex RIA in `R^c`, length 1 included, contributes the ⊆-least constraint set among the
    forms it matches;
  - (R4) `R ∘ R ⊑ R` and (R5) `R⁻ ⊑ R` contribute nothing;
  - in (R1)–(R3), every position other than a recursive end (the `R` that opens an (R2) or closes
    an (R3)) contributes `Rᵢ ≺ R`;
  - the RBox is regular iff the constraint graph is acyclic.

  `R^c` is closed under `inv`, so the graph is too. Its transitive closure is then a regular order:
  `R₁ ≺ R₂` iff `inv(R₁) ≺ inv(R₂)`.
- **Why this is not OWL 2's own regularity check.**
  - OWL 2 §11.2 constrains only chains of length ≥ 2, and ties its order to `→*`. [Sim12]
    constrains every complex RIA, length 1 included, and has no `→*` condition.
  - The collapse reconciles the two on real input. Without it, RO's
    `InverseObjectProperties(part_of has_part)`, with both roles transitive, demands both
    `has_part ≺ part_of⁻` and `part_of⁻ ≺ has_part`.
  - The gate checks [Sim12]'s condition because that is the one the proof needs.
  - That the gate, after the collapse, accepts every RBox OWL 2 accepts is expected, not claimed.
    The gate's slice measures it on the corpus and the W3C tests. A refusal there is a defect in the
    expectation, never a license to loosen the gate.

**S0 — translation into SROIQ.** Elementary and row by row, as K0 is.
- **Read-off rows.** Every row of the table except the ABox rows is its construct's Direct Semantics
  read off (OWL 2 Direct Semantics §2.2–2.3). `owl:bottomObjectProperty` and the dropped top-role
  inclusions are [§5.4](#54-the-el-calculus) K0's arguments, unchanged.
- **The ABox rows.** Each is an equivalence, so the models coincide:
  - `a^I ∈ C^I` iff `{a}^I ⊆ C^I`;
  - `(a^I, b^I) ∈ R^I` iff `{a}^I ⊆ (∃R.{b})^I`;
  - `(a^I, b^I) ∉ R^I` iff `{a}^I ⊆ (∀R.¬{b})^I`;
  - equality and inequality are as in [§5.4](#54-the-el-calculus) K0.
- **The collapse.**
  - **Why it is safe:** if `R →* S` and `S →* R`, then `R^I = S^I` in every model, with `INV` read as
    the inverse.
  - **How:**
    - Each component's representative is its least role-name IRI, oriented positively.
    - Every role in the component is replaced by the representative, and every inverse by the
      representative's inverse.
    - A component that holds both `P` and `P⁻` keeps `P⁻ ⊑ P`.
  - **Why it preserves the report:**
    - Every model of the input is a model of the result.
    - A model of the result becomes a model of the input once each replaced name is interpreted as
      its representative or the representative's inverse.
    - The report names no role, so nothing it reads changes.
- **Punning** needs no special treatment. Classes, roles and individuals are separate sorts in
  [TGH21]'s signature, which is how OWL 2 DL's punning semantics treats them.

**S1 — chain elimination.** [Sim12] §4, run on S0's output. `R^c` is S0's collapsed RIAs, each
with its inverse `inv(w) ⊑ inv(R)` added. A role is simple exactly when the gate says so.
1. **Initialisation** (Definition 3):
   - drop every complex RIA;
   - keep the simple RIAs and the role assertions `Ref`, `Irr` and `Dis`;
   - label every positive `∀R.C` and every negative `∃R.C`.

   Polarity is [Sim12] §2.1's, read on the un-normalised GCI:

   | Position | Polarity |
   |---|---|
   | a GCI's right side; inside `⊓`, `⊔`, `∃R.·`, `∀R.·`, `≥n R.·` | kept |
   | a GCI's left side; inside `¬·` and `≤n R.·` | flipped |
2. **Expansion** (Definitions 4–6), repeated until nothing is labelled:
   - a labelled `∀^R R.C` is replaced by `I`, with `F ⊑ C` and `expand(I ⊑ ∀^R R.F)` added;
   - a labelled `∃^R R.C` is replaced by `F`, with `C ⊑ I` and
     `expand(I ⊑ ∀^R inv(R).F)` added.

   `expand′(I ⊑ ∀^R S.F)` (Definition 4) reads the RIAs into `S` in `R^c`, by form:
   - item 1: `I ⊑ ∀S.F`, **unlabelled**, and never labelled again;
   - item 2: `I ⊑ ∀^R R₁ … ∀^R Rₙ.F` for each (R1)-form `R₁·…·Rₙ ⊑ S`, length 1 included;
   - item 3: `F ⊑ ∀^R R₁ … ∀^R Rₙ.F` for each (R2) `S·R₁·…·Rₙ ⊑ S`;
   - item 4: `I ⊑ ∀^R R₁ … ∀^R Rₙ.I` for each (R3) `R₁·…·Rₙ·S ⊑ S`;
   - item 5: `F ⊑ I` if `S·S ⊑ S`.

   `expand` is `expand′` for `S`, and also for `inv(S)` with the same `I` and `F` when
   `inv(S) ⊑ S ∈ R^c`, so a symmetric role is expanded in both directions. A word in items 2–4
   that holds `S` or `inv(S)` fits no form; it is refused as an RBox the gate should have refused,
   never looped on.
3. **Simple roles are not expanded.** This is [Sim12]'s closing optimisation: a labelled
   restriction on a simple role is unlabelled in place.

**Two errata in [Sim12].** Both are read as the paper's own definitions and example require:
- **Definition 4 item 2 ranges over (R1)-form RIAs only.** Read literally ("each `Rᵢ` distinct
  from `R`"), it also matches (R5) `inv(S) ⊑ S`: its item 2 is `I ⊑ ∀^R inv(S).F`, whose expansion
  matches `S ⊑ inv(S)` in turn, without end. That reading also contradicts the paper's own claim
  (pp. 7, 9) that `expand` uses only roles `≺ S`, since `inv(S) ≺ S` holds under no regular order.
  §3's (E1), "of form (R1)", is the intended reading. Symmetry is `expand`'s second call.
- **Fig. 1 (p. 10) swaps the word shapes of its I-exp and F-exp rules.** Definition 4, §3's
  (E2)/(E3) and Example 1 agree with each other, and the paper's sentence pairing I-exp with
  (E1)/(E3) does too; they are what S1 implements.

**What S1 fixes that [Sim12] leaves open.** The owner approved these on 2026-10-09.
1. **One pair of names per labelled concept, reused.** `I` and `F` are keyed by what they name:
   (`∀` or `∃`, the role, and the filler, canonical, after its own labelled concepts are
   replaced). A labelled concept that recurs reuses its pair.

   Definition 6 asks for names fresh at each expansion, so this needs an argument. Take the run
   with fresh names: it terminates, by Theorem 3's bound. Map each of its names to its key's pair
   (σ).
   - From the output to the input: a model of S1's output, read through σ, is a model of that
     run's output, and Theorem 3 gives the input's model.
   - From the input to the output: Theorem 2's construction interprets every name as its labelled
     concept, `I := ∀^R R.C` and `F := ∃^R inv(R).∀^R R.C` (for `∃`: `I := ∀^R inv(R).∃^R R.C`,
     `F := ∃^R R.C`). Names that σ identifies therefore agree, so the model is well defined.
2. **The names are atoms of the working form,** written `I[∀R.C]`, `F[∀R.C]`, `I[∃R.C]` and
   `F[∃R.C]`. S2 treats them as class names, and S5 gives them ids from their content.
3. **Order cannot matter.** Labelled concepts are replaced innermost first, which is one of the
   sequences Theorem 3 allows. The output is canonical, sorted and deduped, so it is a function of
   S0's output.
4. **The bottom role is not special-cased.** The gate counts it as non-simple, as under el++,
   whether or not it is in an inclusion, and so does its component's representative. So
   `∃N.⊤ ⊑ ⊥` is a negative `∃` on a non-simple role, and is expanded like any other.
5. **A chain is eliminated, not lost.** It yields no clause of its own; its consequences arrive
   through the expansions.

**What survives.** [Sim12] Theorem 3: the result is **simple-conservative** over the input. Their
models coincide on the input's concept names, simple roles and individuals, so consistency, unsatisfiability and
subsumption between classes are preserved exactly, and they are all the report reads.

What is lost is entailments about non-simple roles, such as `T ∘ P ∘ S ⊑ T`, or a role assertion
derived through a chain. The report states neither.

The output has no complex RIA. What remains:
- the simple RIAs;
- `Ref`, `Irr` and `Dis`;
- GCIs. The new ones are `I ⊑ ∀R.F` (item 1, over possibly inverse roles), `F ⊑ C′` and
  `C′ ⊑ I` (Definition 6), `F ⊑ I` (item 5), and items 2–4's chains `I ⊑ ∀R₁ … ∀Rₙ.F`,
  `F ⊑ ∀R₁ … ∀Rₙ.F` and `I ⊑ ∀R₁ … ∀Rₙ.I`, in which a `∀` over a simple role stays in place. [Sim12]'s "only `I ⊑ ∀R.F`" is for the algorithm without the
  closing optimisation.

That is an ALCHOIQ+ TBox whose nominals all come from assertions.

The negative assertion `{a} ⊑ ∀R.¬{b}` is a positive `∀`, so a negative assertion on a transitive
role is expanded like any other. It then constrains every chain from `a` to `b`, as it must.

**Size guard.** [Sim12] Theorem 3 bounds the number of expansions by `‖T‖·(2‖R‖)^d`, where `d` is
the RBox's depth. That is exponential in the depth, and optimal.
- **What it counts:** distinct labelled concepts, that is, keys. They form a set, so whether the
  guard trips does not depend on the order of expansion.
- **What it omits:** over a fixed bound, the property chains (transitivity included, which arrives
  as `R ∘ R ⊑ R`) are omitted instead. S1's output is then S0's axioms minus its chains, unlabelled:
  literally a subset of S0, so every finding stays sound (S7). The witnesses are the accepted
  chain axioms (a `TransitiveObjectProperty` is accepted as `R ∘ R ⊑ R`), and the run is
  inconclusive.
- **The bound** is 100,000 distinct labelled concepts, set in slice 6e from the corpus. RO, whose
  RBox is the deepest (12), needs 10,173 and GO 9,033; BFO-core, CCO and OBI need under 100. So
  it is about ten times the worst, and every corpus entry runs whole.
- **What it bounds:** the work an input can demand of a correct S1, which Theorem 3's argument
  ties to the keys (a name nests at most the RBox's depth, plus one: 13 on RO). It is not a
  defence against an S1 defect that nests names without end; keys alone do not bound that, and
  S1's invariants and the normaliser differential catch it. The owner chose keys only
  (2026-10-09), over a second cap on the names' total size.

**S2 — normal form.** The structural transformation takes S1's output into [TGH21] Table 1's
DL1–DL11:
- Every GCI `C ⊑ D` becomes `⊤ ⊑ NNF(¬C ⊔ D)`, so every subconcept occurrence is then positive.
  Three forms are read as DL3 first, without that rewriting (choice 11): `∃R.C ⊑ D`, a domain
  `∃R.⊤ ⊑ D`, and a range `⊤ ⊑ ∀R.D`. Their fillers are named as below, so a filler's own name can
  still come from the rewriting.
- Each subconcept `E` that is not a concept name gets one fresh name `A_E` per distinct `E`, with
  `A_E ⊑ E`, and `E`'s own subconcepts are replaced by their names. The one exception is a literal
  standing directly in a disjunction, which goes to DL1 as it is. So the filler of every `∃`, `∀`,
  `≥` and `≤` is a name, even when it is a literal, except ⊤, which stays ⊤ (choice 6 below). `∀R.¬B`, for example, gets `A_{¬B}` with the
  DL1 clause `A_{¬B} ⊓ B ⊑ ⊥`. Three cases name differently:
  - in `≤n R.F`, `F`'s occurrence is negative, so it is named through `F ⊑ B`;
  - in choice 11's `∃R.C ⊑ D`, C's occurrence is negative, so it is named through `C ⊑ B₁`, built as
    any `F ⊑ B` is;
  - a literal `¬{o}` is named through `{o} ⊑ X` (DL10), and becomes `¬X`;
  - a literal `¬∃R.Self` is named through `∃R.Self ⊑ X` (DL6), and becomes `¬X`.
- The shapes are then read off:

  | Shape | Table 1 form |
  |---|---|
  | a disjunction of literals (negated names go to the body) | DL1 |
  | `∃R.B`, `≥n R.B` | DL2 |
  | `∀R.B` | DL3, over `inv(R)` |
  | `≤n R.B` | DL4 |
  | `∃R.Self` | DL5 |
  | `∃R.Self ⊑ B` (for `Irr`, with `B ⊑ ⊥`) | DL6 |
  | simple RIAs | DL7, DL8 |
  | `Dis` | DL9 |
  | `{o} ⊑ B` | DL10 |
  | `B ⊑ {o}` | DL11 |
- `Ref(R)` is `⊤ ⊑ ∃R.Self` ([TGH21] §2.3's rewriting): DL1's `⊤ ⊑ B`, then DL5's `B ⊑ ∃R.Self`.
- Table 1's forms take role *names*. So each name `P` whose inverse is needed as an argument gets a
  fresh name `P̄`, with the two DL8 clauses `P ⊑ P̄⁻` and `P̄ ⊑ P⁻`.

**[TGH21] Table 1, pinned** (AIJ 298, §2.3, p. 5). These are the clauses the reference evaluator and
the engine read. Every `B` is a class name, every `S` a role name, each `fᵢ` a fresh function
symbol, and `o` a constant. `n = 0` in DL1 is the empty body (`⊤`), and an empty head is `⊥`.

| Form | Axiom | DL-clauses |
|---|---|---|
| DL1 | `B₁ ⊓ … ⊓ Bₙ ⊑ Bₙ₊₁ ⊔ … ⊔ Bₘ` | `B₁(x) ∧ … ∧ Bₙ(x) → Bₙ₊₁(x) ∨ … ∨ Bₘ(x)` |
| DL2 | `B₁ ⊑ ≥n S.B₂` | `B₁(x) → B₂(fᵢ(x))` and `B₁(x) → S(x, fᵢ(x))` for `1 ≤ i ≤ n`; `B₁(x) → fᵢ(x) ≉ fⱼ(x)` for `1 ≤ i < j ≤ n` |
| DL3 | `∃S.B₁ ⊑ B₂` | `S(z₁, x) ∧ B₁(x) → B₂(z₁)` |
| DL4 | `B₁ ⊑ ≤n S.B₂` | `S(z₁, x) ∧ B₂(x) → S_{B₂}(z₁, x)`; `B₁(x) ∧ ⋀_{1≤i≤n+1} S_{B₂}(x, zᵢ) → ⋁_{1≤i<j≤n+1} zᵢ ≈ zⱼ` |
| DL5 | `B ⊑ ∃S.Self` | `B(x) → S(x, x)` |
| DL6 | `∃S.Self ⊑ B` | `S(x, x) → B(x)` |
| DL7 | `S₁ ⊑ S₂` | `S₁(z₁, x) → S₂(z₁, x)` |
| DL8 | `S₁ ⊑ S₂⁻` | `S₁(z₁, x) → S₂(x, z₁)` |
| DL9 | `Disj(S₁, S₂)` | `S₁(z₁, x) ∧ S₂(z₁, x) → ⊥` |
| DL10 | `{o} ⊑ B` | `⊤ → B(o)` |
| DL11 | `B ⊑ {o}` | `B(x) → x ≈ o` |

DL4's `S_{B₂}` is a fresh role, one for each pair of `S` and `B₂` ([TGH21]: "determined by `S` and
`B₂`"). It is a third kind of HOWL-minted role name, beside `P̄`.

**What S2 fixes that [TGH21] leaves open.** Each of these changes names, ids, rounds or capped
reports, so each is fixed here. None changes the proof below, which holds for any naming that puts a
name below what it names at a positive occurrence and above it at a negative one. (Owner-approved,
2026-10-09; AD 3f4c88fc.)
1. **One name per distinct concept, up to ⊓/⊔ commutativity, associativity and idempotence, and
   ⊤/⊥'s unit and zero laws** (`C ⊔ ⊥ = C ⊓ ⊤ = C`, `C ⊔ ⊤ = ⊤`, `C ⊓ ⊥ = ⊥`). The decoder keeps an
   RDF list's order, so the normaliser flattens, simplifies, dedupes and sorts every ⊓ and ⊔ before
   it names. Two occurrences of the same concept, in any order, share one `A_E`. The laws matter at
   the top level too: `⊤ ⊑ B ⊓ C` is `⊤ ⊑ NNF(⊥ ⊔ (B ⊓ C))`, which is `B ⊓ C`, so it splits (choice
   3) rather than naming the conjunction. (Owner-approved, 2026-10-09, during slice 5c.)
2. **No shortcut for a single-name body.** `A ⊑ ∃R.B` is DL1 `A → A_E` and then DL2 for `A_E`, as
   the transformation reads. Emitting DL2 for `A` directly would save a name and a rule application.
   It changes rounds, so it is an optimisation that needs its own amendment. Choice 11 is one, for a
   negative `∃`.
3. **A top-level ⊓ is split:** `⊤ ⊑ E₁ ⊓ … ⊓ Eₖ` is k axioms. A nested ⊓ is a concept like any
   other, named once.
4. **DL1 holds names only.** A positive `{o}` or `∃R.Self` standing in a disjunction gets its `A_E`,
   with DL11 or DL5. The literal exception above covers names and negated names, not these.
5. **One name per concept across polarities.** `A_E ⊑ E` and `E ⊑ A_E`, when both are needed, share
   `A_E`, as el's registry does with its direction bits. The proof sets `A_E^I := E^I` either way.
6. **⊤ and ⊥ are the empty body and the empty head.** A DL2 whose filler is ⊤ emits only its `S` and
   `≉` clauses. Its `B₂(fᵢ(x))` would be `⊤(fᵢ(x))`, a tautology, and every remaining clause is of a
   Table 1 form. The cautious strategy (S5) takes `v_⊤` for an `f` that occurs in no atom `B(f(x))`.
7. **Canonical forms, all equivalences:**
   - `≥1 R.C` is `∃R.C`;
   - `∃P⁻.Self` is `∃P.Self`: both say `(x, x) ∈ P^I`;
   - `=n R.C` is `≥n R.C ⊓ ≤n R.C`;
   - an unqualified number restriction is qualified by ⊤.
8. **"The canonical order of what they name"** (S5) is a structural comparison: `concept-cmp` on
   concepts, `role-cmp` on roles, `iri-cmp` on IRIs. It is never the byte order of a rendered key.
9. **NNF runs here,** after S1's polarity labelling, as written. S1 labels by polarity on the
   un-normalised GCIs.
10. **SameIndividual's hub** is its canonically least member, not the first written.
11. **A top-level `∃` on a GCI's left is read as DL3** (amends choice 2; owner-approved 2026-10-11, AD
    1cfde27c). Three GCI forms are Table 1's DL3 as they stand, and are read so before
    `⊤ ⊑ NNF(¬C ⊔ D)`:

    | GCI | Read as |
    |---|---|
    | `∃R.C ⊑ D`, C not ⊤ | DL3 `∃R.B₁ ⊑ B₂`, B₁ the name above C, B₂ the name below D; over `P̄` when R is an inverse |
    | `∃R.⊤ ⊑ D`, a domain | DL3 `∃R.T ⊑ B₂`, B₂ the name below D |
    | `⊤ ⊑ ∀R.D`, a range | DL3 `∃inv(R).T ⊑ B₂`, B₂ the name below D, over `P̄` as for any `∀` |

    - **The match.** It runs on canonical NNF (choices 1 and 7): the left side `C ⊑ D`'s C is in
      canonical NNF, so `≥1 R.C` and `¬∀R.¬C` are `∃R.C`, and C and D are canonical. A range is
      matched on each conjunct of `⊤ ⊑ NNF(D)` after choice 3's split, so `⊤ ⊑ ∀R.D ⊓ ∀S.E` reads both.
      Only an `∃` at the top of a left side is read so: `A ⊓ ∃R.C ⊑ D` is not, and a filler's name
      (B₁, B₂) is built as S2 builds any name above or below, not by this choice again.
    - **T** is S2's fresh name for ⊤, `A_⊤`. It is used by this choice only, and made only when one
      of these forms occurs, with the single DL1 axiom `⊤ ⊑ T`. It is numbered with the other fresh
      names from content (S5), and like every fresh name it is never a query class. The ⊤ fillers of
      DL2 and DL4 stay ⊤ (choice 6). Table 1's B₁ must be a class name, and the empty body is DL1's
      alone.
    - **Degenerate cases.** If C is ⊥ or D is ⊤, the GCI is a tautology and nothing is emitted. If
      D is ⊥, B₂ is the name below ⊥, as for any other D.
    - **Why.** Read through `⊤ ⊑ NNF(¬C ⊔ D)`, a negative `∃` becomes a named `∀` and a ⊤-headed
      DL1 clause. Hyper fires a bodiless clause in every context, so each domain put a disjunction,
      and each range a unit, into every context. On CCO these were 141 disjunctions and 151 units in
      each of its 1,424 contexts, and the checkpoint's first probe died in round 2 (Consequence
      8c82ff31). Read as DL3, the clause `S(z₁, x) ∧ B₁(x) → B₂(z₁)` fires only where an S-edge
      exists. Of what these readings emit, only T's one unit reaches every context. Other bodiless
      clauses still do: S1's `⊤ ⊑ I`, `≤ 1` units, and the names of complex fillers.
    - **Proof.** Each reading is an equivalence up to fresh names (a conservative extension), given
      S2's naming:
      - `∃R.C ⊑ D` is equivalent to `∃R.B₁ ⊑ B₂` with `C ⊑ B₁` and `B₂ ⊑ D`, by the proof below:
        B₁ stands above C at its negative occurrence, and B₂ below D at its positive one;
      - `∃R.⊤ ⊑ D` is `∃R.T ⊑ D` once `⊤ ⊑ T` makes T all of Δ;
      - `⊤ ⊑ ∀R.D` is `∃R⁻.⊤ ⊑ D`, and so `∃inv(R).T ⊑ D`.

      The axioms this choice emits, DL3 and `⊤ ⊑ T`, are Table 1 rows, so it adds nothing outside
      Table 1 (choice 6's DL2 with a ⊤ filler is unchanged). It changes names, ids and rounds, and so
      can change a capped report, as every S2 choice can (R7). It never changes a complete run's
      answer. The normaliser differential checks it against HermiT at S2.

*Proof.*
- **Input to output:** any model of the input becomes a model of the output by setting
  `A_E^I := E^I` and `P̄^I := (P^I)⁻`.
- **Output to input:** any model of the output satisfies the input, by induction on `E`. A name
  stands *below* what it names where the occurrence is positive (`A_E ⊑ E`), and *above* it where
  the occurrence is negative (`F ⊑ B`, choice 11's `C ⊑ B₁`, `{o} ⊑ X`, `∃R.Self ⊑ X`). So putting
  the named concepts back in place of the names can only grow each disjunct, and `⊤ ⊑ NNF(¬C ⊔ D)`
  still holds. For a
  GCI choice 11 reads as DL3, `∃R.B₁ ⊑ B₂` with `C ⊑ B₁` and `B₂ ⊑ D` gives `∃R.C ⊑ ∃R.B₁ ⊑ B₂ ⊑ D`,
  and T is ⊤ in every model of `⊤ ⊑ T`.
- **Input to output, for choice 11:** set `B₁^I := C^I`, `B₂^I := D^I`, `T^I := Δ^I`; then
  `∃R.B₁ ⊑ B₂` is the input GCI itself.

So the output is a conservative extension of the input, and agrees with it on every entailment over
the input signature. This is the standard argument for the transformation [TGH21] §2.3 cites. It is
written out here because the naming is HOWL's own: one name per distinct `E` (with the choices
above), the inverse names `P̄`, and DL4's `S_{B₂}`, which [TGH21]'s own translation introduces.

**S3 — the calculus, as published.** [TGH21]:
- **Tables 2 and 3.** In a context: Core, Hyper, Eq, Ineq, Factor, Elim, Join and Nom. Between
  contexts: Succ, Pred, r-Succ and r-Pred.
- **Definition 4:** the trigger sets.
- **Definition 5:** the expansion strategies.
- **Definition 3:** the context structure, with its root context `v_r`.

**As HOWL stores them** (`src/sriqctx.slop`):
- **The structure.**
  - It holds the contexts (each a core and whether it is `v_r`), each context's clause set, the
    edges `⟨v, w, f⟩` and `⟨v, w, u⟩`, and the constants (the order's table).
  - Every context shares S5's one order, so θ is not stored.
  - Ids: `v_r` is 0, `v_⊤` is 1, and `v_B` is 2 + B for each class B of the input signature (S4). In the ABox split's
    Run H, the hidden query classes' contexts follow, in the order of their ids.
    Contexts a strategy adds follow.
  - A context other than `v_r` is identified by its core, so a lookup by the empty core finds
    `v_⊤`, never `v_r` (Definition 5: `v ≠ v_r`).
- **The trigger sets** are read off O's clause bodies once, as flags by id, so each membership
  test is loop-free:
  - a body's `B(x)` puts `B(x)` and `B(u)` in Su(O);
  - `S(x, zᵢ)` puts `S(x, y)` in Su(O) and `S(y, x)` in Pr(O);
  - `S(zᵢ, x)` does the reverse;
  - any role a body names gives `S(u₁, u₂)` in both;
  - every class of O gives `B(y)` and `B(u)` in Pr(O).

  Suʳ(O) and Prʳ(O) range over O's predicates.
- **The tests read shapes, not the signature.** Membership in `Σ_u^O`, and Definition 3's
  "in the signature of O", hold by construction rather than by a check:
  - every constant a structure holds is in `Σ_u^O`: O's individuals, and Nom's constants, whose
    labels' letters are O's roles;
  - every rule builds its literals from O's predicates and those constants.

  So the trigger tests and the context-clause check (`ctx-clause-ok`) take that as given, and test
  only the forms Definitions 2 to 4 print.
- **K₁ reads "A′ mentions x".** The PDF prints "A′ mentions xσ" (p. 15). Read literally that is
  always empty, since no atom of Su(O) contains `f(x)` or `f(u)`. "A′σ mentions xσ" is the same as
  "A′ mentions x", which gives Definition 3's core forms `B(x)`, `S(x, y)` and `S(y, x)`.
  [TGH21]'s own Figure 2 has `K₁ = {B(x), R(y, x)}`.
- **The strategies.**
  - All three of Definition 5's strategies are built. Trivial always chooses `∅`. Eager chooses
    `K₁`. Cautious chooses `{B(x)}` when `f` occurs in O in exactly one atom `B(f(x))` and
    `B(x) ∈ K₁`, and `∅` otherwise (S5).
  - Each choice is returned as a kind and a class. Z3 proves that a cautious `{B(x)}` has
    `B(x) ∈ K₁`, so `core ⊆ K₁` holds of every choice.
  - Cautious is the engine's (S5). Trivial and eager serve the reference evaluator and the
    feasibility checkpoint.

**[TGH21] Table 3, pinned** (AIJ 298, §4.1, p. 15, read from the rendered page, since the text
extraction scrambles it). It is transcribed as printed. HOWL's readings follow it as bullets.
`v` and `w` are contexts, `σ` is fixed in each row, and `Δ ⊁_v L` is S5's maximality. The caption
omits "the precondition `Γ → Δ ∉̂ S_v` from Pred, and r-Pred", where `Γ → Δ` is the conclusion.

| Rule | If | Then |
|---|---|---|
| Succ | `Γ → Δ ∨ A ∈ S_v` with `Δ ⊁_v A`; A contains `f(x)` if `v ≠ v_r`, else `f(u)` for some `u ∈ Σ_u^O`; and there is no `⟨v, w, f⟩ ∈ E` with `A′ → A′ ∈̂ S_w` for each `A′ ∈ K₂ \ core_w` | Let `⟨w, core′, ≻′⟩ = strat(f, K₁, D)`. If `w ∉ V`, add `w` with `core_w = core′`, `≻_w = ≻′`, `S_w = ∅`. Add `⟨v, w, f⟩` to E if absent, and, if `v = v_r`, `⟨v, w, u⟩` if absent. Add `A′ → A′` to `S_w` for each `A′ ∈ K₂ \ core_w` |
| | where `σ = {y ↦ x, x ↦ f(x)}` if `v ≠ v_r`, else `{y ↦ u, x ↦ f(u)}`; `K₁ = {A′ ∈ Su(O) \| A′ mentions xσ and ⊤ → A′σ ∈ S_v}`; `K₂ = {A′ ∈ Su(O) \| Γ′ → Δ′ ∨ A′σ ∈ S_v, Δ′ ⊁_v A′σ}` | |
| Pred | `v ≠ v_r` and `⟨w, v, f⟩ ∈ E`; `⋀ᵢ₌₁ᵐ Aᵢ ∧ ⋀ᵢ₌₁ⁿ Cᵢ → ⋁ᵢ₌₁ᵏ Lᵢ ∈ S_v`, where each non-ground `Lᵢ` is in Pr(O) if `w ≠ v_r`, and in Pr(O) or of the form `S(x, u)` or `S(u, x)` if `w = v_r`; each `Aᵢ` is ground; and `Γᵢ → Δᵢ ∨ Cᵢσ ∈ S_w` with `Δᵢ ⊁_w Cᵢσ` for `1 ≤ i ≤ n′` | Add `⋀ᵢ₌₁ⁿ′ Γᵢ ∧ ⋀ᵢ₌₁ᵐ Aᵢ → ⋁ᵢ₌₁ⁿ′ Δᵢ ∨ ⋁ᵢ₌₁ᵏ Lᵢσ` to `S_w` |
| | where, if `w ≠ v_r`, `σ = {y ↦ x, x ↦ f(x)}` and `n′ = n`; else `σ = {y ↦ u, x ↦ f(u)}` for some `u ∈ Σ_u^O` (E4: `u ∈ U_H`) and `{C_{n+1}, …, C_{n′}} = core_v` | |
| r-Succ | `v ≠ v_r`; `Γ → Δ ∨ Aσ ∈ S_v` with `Δ ⊁_v Aσ`, `σ = {y ↦ x}`, and `A ∈ Suʳ(O)` containing `u ∈ Σ_u^O`; and there is no `⟨v, v_r, u⟩ ∈ E` with `A → A ∈̂ S_{v_r}` | Add `⟨v, v_r, u⟩` to E, and `A → A` to `S_{v_r}` |
| r-Pred | `⋀ᵢ₌₁ⁿ Cᵢ → ⋁ᵢ₌₁ᵏ Lᵢ ∈ S_{v_r}`; `Lᵢ ∈ Prʳ(O)` for each non-ground `Lᵢ`; `Cᵢ ∈ Suʳ(O)`, with `uᵢ` the named individual in `Cᵢ`; and for each `uᵢ` there is `⟨v, v_r, uᵢ⟩ ∈ E` such that `Γᵢ → Δᵢ ∨ Cᵢσ ∈ S_v` with `Δᵢ ⊁_v Cᵢσ` and `σ(y) = x` | Add `⋀ᵢ₌₁ⁿ Γᵢ ∧ ⋀ᵢ₌₁ᵐ Aᵢ → ⋁ᵢ₌₁ⁿ Δᵢ ∨ ⋁ᵢ₌₁ᵏ Lᵢσ` to `S_v` |

- **K₁ is read as "A′ mentions x"** (above): "xσ" is `f(x)` or `f(u)`, which no atom of Su(O)
  contains.
- **Pred's precondition is on its own target,** `S_w`. The caption names `S_v`, the set of Table
  2's rules, whose conclusions go to `v`.
- **r-Pred's `Aᵢ` are read by E3, and its conclusion is restricted by E5** (below).
- **r-Pred's `v` is not `v_r`,** though the table does not print it:
  - with a `Cᵢ`, its edge `⟨v, v_r, u⟩` comes from r-Succ, which requires `v ≠ v_r`;
  - with a non-ground `Lᵢ`, the conclusion has `x`, which `S_{v_r}` may not hold (Definition 3);
  - with neither, the conclusion into `v_r` would be the premise itself, which is `∈̂`.
- **Succ's trigger is any maximal atom with `f(x)`** (`f(u)` at the root), as printed. The rule
  does not ask that it lie in `Su(O)σ`; `K₁` and `K₂` read only Su(O)'s atoms.
- **r-Succ makes one instance per constant** of an atom with two, `S(u₁, u₂)` or `u₁ ≈ u₂`, since
  the table says only "contains `u`".

- **Nom is in.** It introduces auxiliary constants when "an inverse role, an at-most number
  restriction, and a nominal" interact ([TGH21] §4.1). [TGH18] adds that the rule "does not apply if
  the input ontology lacks either inverse roles, or nominals, or number restrictions."
  - An ABox-free `sriq` ontology has no nominal, so it never reaches Nom.
  - Slice 9, which runs Nom, counts its firings on the corpus. (Slice 7 builds Nom's function and
    runs nothing.)
- **The depth limit Λ** is Algorithm 1 step A4's, `2^τSu · 2^τPr · (ω + ω_D)`, which meets
  Theorem 2's precondition.
  - τSu and τPr count Theorem 2's atoms (Definition 4): Su(O)'s of the form `B(x)`, `S(y, x)` or
    `S(x, y)`, and Pr(O)'s of the form `B(y)`, `S(y, x)` or `S(x, y)`.
  - ω is Definition 9's bound on the contexts the strategy adds ([TGH21] §5.1): `|Σ_A^O|` under
    cautious ("the cautious strategy can introduce at most m contexts"), 1 under trivial (it only
    ever uses `v_⊤`), and `2^(m+m′+1)` under eager, for m and m′ the numbers of unary and binary
    predicates of O. Eager's is held at 2⁶².
  - ω_D is the number of contexts initialisation creates (A4): `v_r`, `v_⊤`, and one `v_B` per class
    name of the input signature (S4), so that number plus 2. In the ABox split, the hidden contexts count too: Run H's
    ω_D is the query classes plus the hidden ones plus 2, and Run C's is 2.
  - `depth-limit` (`src/rules/sriq.slop`) computes it exactly when it is below 2⁶², and gives 2⁶²
    otherwise, by a shift held at the cap before it can overflow. That changes no run:
  - Nom on `o_ρ` needs a clause that mentions `o_ρ`. Such a clause exists only from the round in
    which `o_ρ` was created, so Nom adds at most one to the longest label per round, and every label
    is no longer than the number of rounds run.
  - Every run stops within 10,000 rounds. That is the cap's range, which the CLI and the API both
    enforce ([§9](#9-cli--interface-sketch)).
  - So every label a run can build is shorter than 2⁶², and the test `|ρ| < Λ` has the same outcome
    under the stored value as under the true one.
  - HOWL stores `max(Λ, 10,001)` (`stored-lambda`, beside `depth-limit`; G1, below). Unlike the 2⁶²
    cap, that floor can change a run, but only one whose true Λ is at most 10,000; G1 says how. It
    also means Λ's exact value never decides a run that saturates, so τSu, τPr, ω and ω_D are held
    by test rows, not by an end-to-end run.
- **Errata.** Each is read as follows, and each is checked against the completeness proof:
  - **E1.** Table 2's Nom prints its DL4 premise's head as `⋁_{1≤i<j≤n}`. Table 1 has `n+1`
    neighbours, so the head is `⋁_{1≤i<j≤n+1}`.
  - **E2.** Definition 7(3) prints "`f(x) ≻ a` for every `f ∈ Σf` and `u ∈ Σu`". It means
    `f(x) ≻ u`.
  - **E3. r-Pred's conclusion carries `⋀_{i=1}^m Aᵢ`, which its premise never binds.** Read as
    Pred is written, the `Aᵢ` are ground body atoms of the main premise, carried into the
    conclusion unresolved. A root clause's body holds only atoms of `Su^r(O)` (from r-Succ) and
    ground atoms (from Pred), so its non-ground body atoms are exactly its `S(y, u)` and `S(u, y)`.
    - **HOWL's r-Pred.** Every non-ground body atom is resolved, as a `Cᵢ`, through an edge
      `⟨v, v_r, u⟩` and a side premise in `v`, exactly as the rule prints it. Every ground body atom
      is carried, as an `Aᵢ`. A root clause with no non-ground body atom therefore reaches every
      context, as the printed rule's empty edge condition says. [TGH21] §7.3.2 restricts that
      propagation as an optimisation, which would need its own argument here.
    - **Sound.** The root clause holds for every value of `y` (Definition 6, S1). Put `y := x`. The
      side premises supply each `Cᵢσ` or their `Δᵢ`, and the carried `Aᵢ` stay hypotheses. So the
      conclusion is entailed, the same argument as Pred's ([TGH21] Appendix B: "analogous to that
      used in the proof for the Pred").
    - **Complete under any reading** in which the `Aᵢ` are ground body atoms, including the one
      that resolves ground atoms too.
      - Take an instance that resolves a ground atom `A` with a side premise `Γ → Δ ∨ A`, `A`
        maximal. Carrying `A` instead, then Join with that same side premise, reaches the same
        conclusion: Join has the same maximality condition and needs no edge.
      - A store closed under HOWL's r-Pred and Join therefore holds that instance's conclusion up to
        redundancy. If the carried clause is subsumed by a stored clause without `A`, that stored
        clause subsumes the conclusion. Otherwise Join applies to the stored clause.
      - So Theorem 2's saturation holds for the printed rule under either reading.
    - **The paper's own Example 1 runs this way.** Root clause (118),
      `C(o) ∧ D(o) ∧ S(y, o) → F(y)`, gives `C(o) ∧ D(o) → F(x)` in `v_B`, and Join with (110),
      `⊤ → C(o)`, gives (112), `D(o) → F(x)`.
  - [Bate+18] Table 1 prints DL9 as `S₁(z₁,x) ∧ S₂(z₂,x) → ⊥`. HOWL uses [TGH21] Table 1's
    `S₂(z₁,x)`.
  - **E4. Hyper at the root takes σ(x) from O's individuals and the constants Nom has created.** Table 2's Hyper at
    `v_r` takes `σ(x) ∈ Σ_u^O`, which is infinite whenever O has a constant and a role, since a
    label may be any length. With a body, the premises fix `σ(x)` to a constant already in
    `S_{v_r}`. With none (`n = 0`), nothing does. For a bodiless clause whose head mentions `x` (a
    DL1 such as `⊤ → B(x)`), the rule read literally adds `⊤ → Δσ` for every constant of `Σ_u^O`,
    so no finite structure is saturated unless every such instance is redundant (as it is once
    `⊤ → ⊥ ∈ S_{v_r}`). That contradicts [TGH21]'s own finite derivations
    (§4.1) and Theorems 5 and 6. A ground bodiless clause, DL10's `⊤ → B(o)`, gives one conclusion
    whatever `σ` is.
    - **HOWL's reading:** `σ(x)` ranges over `U_H`: every individual of O, whether or not a clause
      mentions it, and each auxiliary constant from the round Nom creates it (S6: "a new constant
      takes the root's Hyper conclusions"). Sequoia does the same: its nominal contexts, one per
      constant, are added "whenever auxiliary constants are generated within the context
      structure" ([TGH21] §7.2.2).
    - **Pred into `v_r` has the same defect.** Table 3's Pred with `w = v_r` takes
      `σ = {y ↦ u, x ↦ f(u)}` "for some `u ∈ Σ_u^O`". With no body atom `Cᵢ` and an empty core
      (`v_⊤`), nothing fixes `u`: `⊤ → x ≈ o` in `v_⊤` would give `⊤ → f(u) ≈ o` for every `u`.
      Its `u` ranges over `U_H` too. The labels of the edges `⟨v_r, v, u⟩` are not enough: Succ
      at the root adds that edge only when it fires, and it does not fire for `f(u₂)` when an
      `f`-edge it can reuse already exists from `f(u₁)`. (Table 3 is built in slices 8 and 9.)
    - **The completeness proof, relativised.** Let D be the saturated structure, and
      `U = Orig(O) ∪ consts(D)`, O's individuals and the constants in D's clauses, so
      `U ⊆ U_H ⊆ Σ_u^O`, and U is finite. Two facts carry the argument:
      - **F1. Only Nom introduces an auxiliary constant.** Every other rule takes its constants
        from its premises or from O. The only premise-free instances, root Hyper with `n = 0`
        and Pred into `v_r` with no premise, are limited by HOWL's reading to `U_H`.
      - **F2. Every rewrite rule of every fragment is over U.** `N_t` grounds only `x` and `y`
        (by `σ_t`), and `S_{v_r}` has no `x` (Definition 3). `R_{R_t}` comes from `R_c`
        (D.4.1), and the default rule is `t ⇒ c`. So no rule names a constant of
        `Σ_u^O \ U`.

      Read Appendix D with `Σ_u^O` replaced by U, and its Herbrand universe by the ground terms
      over `U ∪ {c}`, `Σ_f^O`, the predicates of O and Q, and `true`:
      - Appendix C's Lemmas 3 to 6 are generic.
      - D.2's `R_{R_t}`, `Δ_{R_t}`, L1 to L7, Definitions 10 to 12, O1 to O3 and `>_t` range over
        U. They only bound `Γ_t`, `Δ_t` and the neighbourhood, which F2 keeps inside the universe.
      - Lemmas 7 to 23 keep their proofs: each `u` they use is taken from a clause or a rule
        (F2).
      - Lemma 24 holds for `u ∈ U`, if Lemma 9 is applied to the clause of `S_v` that contains
        Nom's conclusion up to redundancy, not to the conclusion itself. That clause's constants
        occur in D. A child constant absent from D is never named. (Definition 6's clauses (82),
        which do name such children, are not used to build the countermodel, which is a model of
        O, not of `C_D`; a sound initial structure stays a hypothesis of the theorem. Every
        inference HOWL makes is a Table 2 or Table 3 inference, so Theorem 1 is untouched.)
      - Lemma 26 needs root Hyper with `n = 0` only for `σ(x) ∈ U_H`.
      - Lemmas 27 to 31: the chain's constants `o₁, …, oₙ` occur in D, and `o₀` is in O. The
        witnesses come from D's clauses, and "greatest" ranges over a finite set.
      - D.4.1 builds fragments for `c`, for each `R_c`-irreducible `t ∈ U` and for each `f(t′)`.
        A constant's fragment uses only `R_c`, and `f(t′)`'s only `R_{t′}`, so the induction never
        uses a hypothesis about an absent constant.
      - Lemma 32: the precedence is finite, so the path order is well-founded. On `Σ_u^O` the
        proof's "since ≻m is a-admissible, it is well-founded" does not follow: `o_{S¹} ≻m o_{S²}
        ≻m …` is a-admissible.
      - Lemmas 33 to 38 hold with U for `Σ_u^O`.
      - Lemma 39: for `t ∈ U`, the case `n = 0` needs `⊤ → Δ{x ↦ t} ∈̂ S_{v_r}`, which
        saturation under HOWL's reading supplies, since `t ∈ U_H`.
      - Lemma 40 is unchanged: `nf(c)` is `c` itself or a constant of U.

      Then `R*` is a Herbrand model of O over this universe that refutes `Γ_Q → Δ_Q`, and its
      quotient, expanded arbitrarily to the rest of the signature, shows `O ⊭ Γ_Q → Δ_Q`. The
      paper restricts its universe the same way elsewhere: `c ∉ Σ_u^O` (D.1), and constants outside
      `Σ_u^O` and terms over `Σ_f \ Σ_f^O` get no fragment, though Lemma 38's proof assumes every
      irreducible term has one. The restriction needs `U_H ⊇ Orig(O)` even for an individual no
      clause mentions, because the proof builds a root fragment for each.

      **What this establishes:** every step of Appendix D that depends on which constants exist
      goes through over U, so E4's reading opens no gap that the literal reading lacks. It does not
      establish Theorem 2 outright: the printed proof has three open points of its own (below).
      Two reviewers found them, and the literal reading has each of them too.
  - **E5. r-Pred carries no term `f(u)` into a context.**
    - **The defect.** Table 3 restricts only r-Pred's non-ground head literals (`Lᵢ ∈ Prʳ(O)`), and
      E3 carries every ground body atom as an `Aᵢ`. Either can mention `f(u)`:
      - root Hyper on a DL2 clause `B₁(x) → S(x, f(x))`, with `⊤ → B₁(o)` in `v_r`, gives
        `⊤ → S(o, f(o))`, and r-Pred with no `Cᵢ` adds it to every context where it is `∉̂`;
      - from a sound structure with `B(f(o)) → B(o)` in `v_r`, which Definitions 2 and 3 allow,
        r-Pred carries `B(f(o))`.

      Definition 3 forbids every context but `v_r` a clause with a term `f(u)`. So the printed rule
      can build a structure that is not a context structure, and Theorem 1's claim fails for it.
      Appendix B's r-Pred case checks only "an arbitrary element in Prʳ(O) … A{y ↦ x} is a context
      term", and never a ground literal.
    - **HOWL's r-Pred** also requires that no literal of the conclusion mention a term `f(u)`:
      neither an `Lᵢ` nor a carried `Aᵢ`. The `Γᵢ` and `Δᵢ` come from `S_v`, which holds none.
      - Every non-ground `Lᵢ` is still in `Prʳ(O)`. A ground literal is then `B(u)`, `S(u₁, u₂)`,
        `u₁ ≈ u₂` or `u₁ ≉ u₂`.
      - In HOWL's runs the body half never refuses an instance. A1 starts `S_{v_r}` empty, and no
        rule writes `f(u)` into a root body. This goes by a joint induction with "no other context
        holds `f(u)`": Core's root core is empty; Hyper, Ineq, Factor, Join and Pred into `v_r`
        copy or drop premise bodies; Eq rewrites heads only; Nom needs `x`; Succ never targets
        `v_r`; and r-Succ adds `A → A` with `A ∈ Suʳ(O)`, which is function-free. The half is
        there so that the claim holds of every sound structure, as Theorem 1 states.
    - **Sound.** E5 only removes instances, so each conclusion is still entailed by Appendix B's
      argument. Each is now a context clause that `v` may hold: `Lσ` for `L ∈ Prʳ(O)` is a context
      literal (Appendix B), and a function-free ground literal is one in every context. r-Pred is
      the only rule that could write `f(u)` into another context. Hyper's and Pred's substitutions
      (Table B.5), Eq's guard ("if s₂|p = x then s₂ contains no f ∈ Σ_f^O and no y"), Succ and Nom
      never do.
    - **Complete.**
      - Every instance E5 keeps is a printed instance, so HOWL's derivations are derivations of the
        printed calculus: Theorem 2's "derivable", and D.3's Definitions 13 to 15 and Lemma 25, hold
        of them as they stand.
      - Only "no rule can be applied" changes. So every place the proof needs an r-Pred instance to
        be applied must need one that E5 keeps. These are all of them:
        - **D.4.1, condition L6, the case `t ∈ Σ_u^O`** (p. 59). The main premise is a root clause
          `Γ′ → Δ′` with `Γ′ ⊆ Γ_Rt` and `Δ′ ⊆ Δ_Rt`. The paper writes `Γ′ → ⊥`, its image in
          `N_t`, but `Δ′` is carried into the conclusion. Both sets are function-free (D.2.1).
          HOWL reaches the conclusion through E3's carry and then Join.
        - **Lemma 39, the case of a DL3, DL4a, DL7, DL8 or DL9 clause** (p. 64). These are the
          clauses whose body has an atom `S(z₁, x)`, so DL4a is DL4's first clause,
          `S(z₁, x) ∧ B₂(x) → S_{B₂}(z₁, x)`. The main premise is `A″₁ ∧ … ∧ A″ₙ → Δ′{x ↦ y}`: the
          clause with `x` a constant `t` and `z₁` read as `y`.
          - Its body atoms are of the forms `B(t)` and `S(y, t)`.
          - Its head is `B₂(y)`, `S_{B₂}(y, t)`, `S₂(y, t)`, `S₂(t, y)` or `⊥` (Table 1).

          Both are function-free. The paper's next sentence says those clauses' heads "consist
          exclusively of equalities", which fits only DL4's at-most clause. If the case is meant to
          cover that clause too, its head `zᵢ ≈ zⱼ` becomes `y ≈ t` or `t ≈ t′`, still function-free.
        - **Lemma 26's r-Pred case, and the replays of Lemmas 27, 29, 30 and 31** (pp. 53–57).
          These apply r-Pred to a subsumer of an instance's premises, or replay a derivation's own
          steps on subsumers or on ground-decomposition nodes. A subsumer's body and head are
          included in the original's, and a node's `Γ^Rt_w`, `Δ^Rt_w` are included in `Rt`, which is
          function-free (Definitions 10 and 16). So each replayed instance is one E5 keeps.
          Lemmas 27 to 31 serve only Lemma 24's case `|ρ| = Λ`, which the stored Λ rules out (G1).

        Lemmas 7 to 23, 32 to 38 and 40, and Corollary 19, use no r-Pred. Appendix E is Algorithm
        2's, which HOWL does not run.
    - **Rejected: every `Lᵢ ∈ Prʳ(O)`,** as Appendix B's wording suggests. It is too strong:
      `Prʳ(O)` has no inequalities, and L6's `Δ′ ⊆ Δ_Rt` can hold `u₁ ≉ u₂` (condition L1).
    - **Other support.** The paper defines a derivation step as one whose result "is a context
      structure for O" (p. 14), which is the filter E5 makes explicit. Sequoia's nominal contexts
      "prevent the derivation of literals containing both constants and function symbols"
      (§7.2.2), so the implementation never meets the case.
    - **Status.** The owner chose the head reading on 2026-10-11 (AD ec7a6eaf, S8-1). Review
      extended it to the carried atoms: the head alone leaves the second case above. Proposed AD
      4bb4d611, for ratification.
  - **Open points in Theorem 2's printed proof.** None is caused by E4, and none has been shown
    to make the calculus incomplete. HOWL's completeness rests on Theorem 2, so each is a gap in
    the argument HOWL cites until it is closed. **Decided** (the owner, 2026-10-10; AD 3f465834):
    HOWL builds on Theorem 2 with these recorded and claims nothing new, and M5 (a)'s completeness
    acceptance waits on them.
    - **G1. Lemma 27's descent chain can break at a premise-free inference.** Lemma 27 traces each
      literal mentioning `o_j` back through Definition 15's descent to a premise literal
      mentioning `o_j`, or to the Nom that created `o_j`. Root Hyper with `n = 0` and Pred into
      `v_r` with no premise produce literals mentioning a constant no premise mentions, and r-Pred
      with no `Cᵢ` carries such a root clause to a non-root context. So the chain can stop with
      neither case holding. Lemmas 29 to 31 replay inferences along the chain, and a break leaves
      fewer than Λ links for Lemma 31's pigeonhole. Only Lemma 24's case `|ρ| = Λ` uses Lemmas 27
      to 31. **Chosen** (the owner, 2026-10-10; AD d29622cd): HOWL stores Λ as at least 10,001,
      one more than the round cap. No label then reaches Λ in a run, since labels are no longer than the rounds run, so
      a run that saturates never meets the case `|ρ| = Λ`. The cost is that a run whose Nom
      recursion only a smaller true Λ would cut ends capped (sound, reported incomplete) instead of
      saturating. A true Λ that small needs `τSu + τPr ≤ 12`, since `ω + ω_D ≥ 2`.
      `depth-limit` computes Theorem 2's value, and `stored-lambda` the value HOWL stores.
    - **G2. `N_u` can hold rules outside `u`'s neighbourhood.** `N_u` takes every ground instance
      of `S_{v_r}` whose body is in `Γ_u` (D.2.1), and such a clause can mention `f(u″)` for
      `u″ ≠ u`. Definition 11's neighbourhood of `u` omits that term, and `>_u` is defined on the
      neighbourhood. Lemma 33 assumes `f(t)`'s rules arise only in `R_t`.
    - **G3. A reducible `c`.** When `c` is reducible in `R_c`, D.4.1 drops `R_c` from `R`, while a
      default fragment can still add `f(t′) ⇒ c`. So `c` can be an irreducible term of `R`
      without being irreducible in `R_c`, which Lemma 39 assumes ("if c appears, then it is
      irreducible w.r.t. `R_c`").

**S4 — queries, and what the report reads.**
- **Initialisation** (Algorithm 1, steps A1–A2) creates:
  - the root context `v_r`;
  - a context `v_B` with core `{B(x)}` for each class name `B` of the input signature other than
    `owl:Thing` and `owl:Nothing`;
  - `v_⊤`, with the empty core.

  All of them use S5's single context order, which satisfies Theorem 2's condition C2 for every
  query ([TGH21] §4.2: "The context order for Sequoia described above satisfies Condition C2 of
  Theorem 2 for any query Q"). C1 holds by Core. The initial structure is sound for `O` and mentions
  no auxiliary constant, as Theorem 2 requires.
- **Raw queries** ([TGH21] Algorithm 1 step A6, Corollary 1), for class names `A` and `B` other
  than `owl:Thing` and `owl:Nothing`:
  - `inconsistent` iff `⊤ → ⊥ ∈̂ S_{v_⊤}`;
  - `unsat(B)` iff `B(x) → ⊥ ∈̂ S_{v_B}`;
  - `holds(B, A)` iff `B(x) → A(x) ∈̂ S_{v_B}`;
  - `holds(owl:Thing, A)` iff `⊤ → A(x) ∈̂ S_{v_⊤}`. This is a query with an empty body, so C1 holds
    vacuously. For the other queries C1 holds by Core, which puts `⊤ → B(x)` in `v_B`.

  The rest need no query:
  - `unsat(owl:Thing)` is `inconsistent`;
  - `holds(B, owl:Thing)` is always true;
  - `holds(B, owl:Nothing)` is `unsat(B)`;
  - `owl:Nothing` is below everything.

  Fresh names are never queried: S1's `I` and `F`, S2's `A_E`, `P̄` and `S_{B₂}`. The one exception is the ABox
  split's hidden query classes: each is an `A_E`, and only its `unsat` is read, as an inconsistency (below).
- **The report** is extracted from these raw queries exactly as [§5.4](#54-the-el-calculus)'s K5
  extracts `el++`'s:
  - `owl:Nothing` is never an unsatisfiable finding;
  - an inconsistent ontology reports no unsatisfiable classes and no hierarchy;
  - `entails-sub(A, B)` iff `inconsistent`, or `unsat(A)`, or `holds(A, B)`;
  - the taxonomy is bottom-compressed.

  So on input inside `el`'s or `el++`'s language, **when both runs are complete**, `sriq`'s report
  equals theirs except for the `profile` and `rounds` lines. All three rungs are sound and complete
  for the same Direct-Semantics entailments.
- **A run that derives `⊤ → ⊥` in `v_⊤` stops after that round's commit.** It is complete for its
  answers, as K3's flagged run is: an inconsistent ontology entails everything, and the report says
  so.

**The ABox split (slice 9j).** *Status: drafted 2026-10-14, and reviewed by Codex and then the owner before any engine
code. Codex's first review confirmed L1–L3, L1′, the hidden queries and Run C's order. It found that a
tautological assertion names no nominal, so not every representative has a DL10 (now the set `E`). It also asked for:
- the universal role's reading in a union;
- clearing every individual at the boundary;
- the verdict's handling of caps and omissions.

The second review confirmed those fixes, found no further semantic counterexample, and asked for four more, all made:
- a definitive finding's precedence over an omission;
- that S1's guard may omit differently in each run;
- the comparison with the reference;
- the original signature as Run H's query classes.

**The model-theoretic argument closes. The owner reviewed it on 2026-10-14, and slice 9j implements it.***

`sriq` decides consistency, unsatisfiability and subsumption, and nothing about individuals (Requirement c0f9bfb3).
Class nominals are out of profile, so an individual occurs only in assertions. So an input is answered by two runs, and
neither needs the ABox whole:
- **Run H,** for the hierarchy: every individual is gone, and each distinct type set becomes a hidden query class. It
  has no constant, so R8's deferral applies.
- **Run C,** for consistency only: whatever the ABox says beyond class assertions, with no query context.

On CCO, all 350 individuals carry class assertions only, in 35 distinct type sets, so Run C does not run.
- **Definitions.** `K = (T, A)` is what the gate accepts: `A` the assertions, `T` everything else. The data lemma's
  axioms never reach S0, so `T` is what S0 reads besides `A`.
  - An individual `o` is **foldable** when it occurs in `A` only in class assertions, and in `DifferentIndividuals`
    lists, at most once in each.
    - Its **type** is the set of classes asserted of it, compared as the accepted axioms write them (`concept-cmp`). Two
      equivalent types written differently, such as `A ⊓ B` and `B ⊓ A`, each get a representative. That is one hidden
      class more, and still sound and complete. An individual with only a declaration is foldable, with the empty type.
    - Every other individual occurs in a property or negative property assertion, in `SameIndividual`, or twice in one
      list. A list with a member that is not an individual makes every member unfoldable, so the list reaches S0 whole
      and is refused as the unsplit input's is.
  - `A_rest` is every assertion except the foldable individuals' class assertions. In it, each `DifferentIndividuals`
    list is kept only with its members that are not foldable, and only when two of them remain.
  - **Representatives:** for each distinct non-empty type, the least individual by IRI with that type.
  - `K_H = (T, {C(o) | o a representative, C in its type})`, and `K_C = (T, A_rest)`.
- **L1 — disjoint unions.** Let `I_j`, for `j` in a non-empty set `J`, be interpretations with pairwise disjoint domains.
  Their disjoint union `U` has:
  - domain `⊎ Δ^{I_j}`;
  - `A^U = ⊎ A^{I_j}` for each class, and `R^U = ⊎ R^{I_j}` for each ordinary role;
  - `owl:topObjectProperty` as `Δ^U × Δ^U` and `owl:bottomObjectProperty` as `∅`, as OWL fixes them.

  Then:
  - **(i) Concepts.** `C^U = ⊎ C^{I_j}` for every concept of the accepted language (no nominals, and no universal
    role outside a super-role). By induction:
    - names, `⊤` and `⊥` are immediate;
    - `¬`, `⊓` and `⊔` act part by part;
    - an element's `R`-successors in `U` (for `R` or `R⁻`) are exactly its successors in its own part. So `∃`, `∀`,
      `≥n`, `≤n` and `∃R.Self` agree with that part.
  - **(ii) Axioms.** If every `I_j` satisfies `T`, so does `U`:
    - a GCI, by (i), and so `DisjointUnion`;
    - a role inclusion with a chain, since a chain of pairs never leaves a part;
    - every characteristic: transitive, symmetric, asymmetric, reflexive, irreflexive, functional,
      inverse-functional, and disjoint roles, each read part by part;
    - `R ⊑ owl:topObjectProperty`, the universal role's only accepted use, which holds in every interpretation.
  - **(iii) Assertions.** An individual interpreted inside part `j` satisfies the class assertions that `I_j` gives it.
    Two individuals in different parts are different, and related by no ordinary role.
- **L1′ — clauses.** A set of [TGH21] Table 1 clauses of the forms DL1–DL9 (no constant) is closed under disjoint
  union, with each function symbol read part by part.
  - In every one of these forms, each variable `zᵢ` occurs in a body atom `S(x, zᵢ)` or `S(zᵢ, x)`.
  - So an assignment that puts some `zᵢ` in another part than `x` falsifies the body.
  - Any other assignment stays inside one part, which is a model.
- **L2 — the hierarchy needs no ABox.** If `K` is consistent, then `K ⊨ B ⊑ A` iff `T ⊨ B ⊑ A`, for any concepts `B` and
  `A` of the accepted language, and so for unsatisfiability.
  - **⇐:** monotonicity.
  - **⇒:** take a model `I` of `T` with `e ∈ B^I \ A^I`, and a model `J` of `K`. Interpret every individual in `J`'s
    part of `I ⊎ J`. That is a model of `K` (L1 (ii), (iii)), and `e` is a counterexample there (L1 (i)).
- **L3 — consistency splits.** `K` is consistent iff `K_C` is consistent and `K_H` is consistent.
  - **⇒:** both are contained in `K`, up to the restricted lists, which are weaker.
  - **⇐:** take a model `J` of `K_C`, and a model `I` of `K_H`.
    - For each foldable `o` with a non-empty type, let `I_o` be a copy of `I` in which `o` is interpreted as that type's
      representative is in `I`. For each foldable `o` with the empty type, let `I_o` be any model of `T`; `J` is one.
    - Interpret each foldable `o` in its own part of `J ⊎ ⊎_o I_o`, and the others in `J`.
    - By L1 that is a model of `T`, of `A_rest` (in `J`'s part), and of every foldable `o`'s class assertions (its type
      holds in its part).
    - Every `DifferentIndividuals` list holds. Two of its members in different parts are different. Two members in `J`
      are both not foldable, so they are in the restricted list, which `J` satisfies.
  - When `A_rest` is empty, `K_C` is `T`, and `K_H` entails `T`. Then `K` is consistent iff `K_H` is.
- **Run H.** `K_H` goes through S0–S5 as any input does, and the clause boundary changes one thing.
  - **What S2 makes of `K_H`.**
    - S0 reads `C(o)` as `{o} ⊑ C`, and `C` mentions no nominal.
    - S2 reads that as `⊤ ⊑ ¬{o} ⊔ C` and names `¬{o}` through `neg-name`. That emits DL10 `⊤ → A_o(o)` once for the key
      `{o}`, and `A_o(x)` appears in the bodies of the rest.
    - A DL11 clause comes only from a positive nominal (`define-pos`): a property assertion or `SameIndividual`, and
      `K_H` has neither. Nor does S1 make or move a nominal.
    - **An assertion simplified to `⊤` names nothing.** `ClassAssertion(owl:Thing a)`, or any `C` whose canonical NNF
      holds `⊤` as a disjunct, gives `¬{a} ⊔ ⊤`, which `gci-nnf` canonicalises to `⊤` before the nominal is named. So
      no `A_a` and no DL10 exist for `a`. A tautology S2 does not simplify, such as `P ⊔ ¬P`, still names `{a}`. Let `E`
      be the representatives for which S2 does emit `dl10(o, A_o)`.
    - So `NF(K_H) = O′ ∪ {⊤ → A_o(o) | o ∈ E}`. `O′` holds only DL1–DL9 clauses, `A_o` is a fresh name, a different one
      for each `o`, and no individual occurs in any clause of `O′`.
  - **The fold.** The boundary drops each `⊤ → A_o(o)`, and clears **every** individual from the constants. The
    signature's individuals become constants on their own (`individuals-of`), so dropping the units alone would leave
    some. The run reads `O′`. Its query classes are the class names of the **original input's** signature, carried
    through S5, not rebuilt from `K_H`. That keeps a class whose only occurrence is an assertion on an individual that is
    not foldable. Each `A_o` for `o ∈ E` is a **hidden query class**:
    - it gets a context `v_{A_o}` with core `{A_o(x)}`, after the query contexts;
    - its one raw query is `unsat(A_o)`: `A_o(x) → ⊥ ∈̂ S_{v_{A_o}}`;
    - it is never reported.
    - `A_o` stays a fresh name in S5's ids and ranked order.
    - C1 holds by Core. C2 holds vacuously, as the query has an empty head.
  - **Claim F.**
    - (a) `K_H` is consistent iff `O′` is consistent and no `A_o` is unsatisfiable w.r.t. `O′`.
    - (b) If `K_H` is consistent, then for query classes `B` and `A`, `K_H ⊨ B ⊑ A` iff `O′ ⊨ B(x) → A(x)`, and so for
      unsatisfiability and `owl:Thing`.
    - **Proof,** for a normalisation without omissions: by S0–S2's correctness, `K_H`'s answers are `NF(K_H)`'s. With an
      omission, S1 and S2 stay sound but no longer equivalent, and only the run's definitive findings stand (below).
      - **(a) ⇒:** a model of `NF(K_H)` is a model of `O′` in which each `A_o` holds `o`.
      - **(a) ⇐:** take a model `M_o` of `O′` with an element `d_o ∈ A_o` for each `o ∈ E`. Their disjoint union is a model
        of `O′` (L1′), and interpreting each `o` as `d_o` makes it a model of `NF(K_H)`. When `E` is empty, a model of
        `O′` is one of `NF(K_H)`.
      - **(b) ⇐:** monotonicity.
      - **(b) ⇒:** take a model `M` of `O′` with a counterexample, and `M*` of `NF(K_H)`. `M ⊎ M*`, with the constants in
        `M*`, is a model of `NF(K_H)` (L1′) holding the counterexample.
  - Run H mentions no constant, so R8's deferral applies under cautious or trivial. A hidden query has its body in its
    core, so R8's conclusion covers it as it covers `unsat(B)`.
- **Run C,** when `A_rest` is not empty, reads `NF(K_C)` with **no query class**: `nquery = 0`.
  - Initialisation makes only `v_r` and `v_⊤`. S5's ranked order then ranks every class as a fresh name, by id.
  - That order is one of 9g's family (the query classes are none), so it is admissible. The one query, `inconsistent`,
    has an empty head, so C2 holds vacuously in `v_⊤`.
  - Run C reads only `inconsistent` (S4, with the root's early stop). It has constants, so R8's deferral stays off.
- **The verdict.** By L3 and Claim F (a):
  - **For complete runs without omissions:** `K` is **inconsistent** iff Run H derives `⊤ → ⊥` in `v_⊤`, or
    `unsat(A_o)` for some `o ∈ E`, or Run C derives `⊤ → ⊥`. Run C's early stop at the root counts, read through the
    shared ground view as S4 reads it.
  - **Otherwise,** `K`'s raw answers are Run H's (L2 for `K` and for `K_H`, then Claim F (b)).
  - **Order:** Run H runs first. If it finds `K` inconsistent, Run C does not run.
  - **An inconsistency is an answer** from whichever run derives it, since every derivation is sound. It stands even when
    the other run stopped at a cap.
  - **A cap:** with no inconsistency found, a run that stops at a cap or out of fuel makes the input n/a.
  - **Omissions:** the input's report carries every axiom either run omitted, as S1's size guard and the gate do today
    (S7). A run with an omission is complete only for the smaller theory it read. So, in the absence of a definitive
    finding, the report stays inconclusive. A derived inconsistency is definitive and stands (§6.2).
  - **The guard can omit differently.** S1's size guard counts every S0 GCI, assertions included, up to its fixed
    threshold. Run H, Run C and the unsplit input can therefore omit different axioms. That changes coverage, never
    soundness.

  Both runs are deterministic, and the split is a function of the accepted axioms' content, so every report stays the
  same at every worker count (R6).
- **The prototype** (`src/sriqabox.slop`):
  - **`abox-split`** makes the two inputs from the gate's result. The foldable individuals and one representative per
    type come from the accepted axioms. Run H's signature has no individual, and Run C's has the unfoldable ones.
  - **`fold-clauses`** drops Run H's DL10 units at S5's output, and records each `A_o` as a hidden id.
  - **`with-hidden`** (`src/sriqctx.slop`) appends their contexts after the query contexts, and **`q-hidden-unsat`** reads
    them.
  - **`consistency-input`** gives Run C `nquery = 0`.
  - **`split-run`** runs Run H, then Run C, and returns the verdict.
  - The test binary's `sriq-run` splits by default; `--no-split` runs the input whole.
  - **Tests.** Every sriq fixture runs through the split under trivial, eager and cautious, and the following are
    checked:
    - the unsplit reference's verdict, and its answers when consistent;
    - the fixture's expectations;
    - the reference on Run H's own input, hidden classes included, giving the prototype's Run H its answers and hidden
      verdict.

    Eight new clash/control pairs (`abox-fold-*`, `abox-mixed-*`, `abox-different-*`, `abox-max-successor-*`,
    `abox-declared-*`) each equal HermiT.
  - **Mutants seen red:**
    - folding an individual with a property assertion;
    - ignoring a hidden class's unsat;
    - skipping Run C;
    - comparing types by their first class only;
    - no hidden context;
    - Run H without the representatives' assertions.
- **The reference evaluator** keeps reading `K` whole and unsplit. The tests compare the split engine against it, so the
  split is checked by a run that never made it:
  - the logical answers are compared when both sides complete without omissions;
  - otherwise neither side's definitive finding may contradict the other's.

**The production run (slice 11a).** `prepare-sriq` and `reason`'s `sriq` arm (`src/howl.slop`) run the ABox split
through the library, the same way el and el++ run.
- **Prepare.** It gates under `sriq` in a scratch arena, splits, and normalises both runs. It then copies into the
  Prepared:
  - both runs' clauses;
  - the query classes' IRIs by id;
  - the coverage: the gate's omissions plus every chain S1's guard set aside in either run, sorted and each listed once.

  A normaliser refusal is a `Fault::input-error`, and `--strict` refuses any omission.
- **One round budget.** `max-iterations` covers both runs: Run H takes what it needs, and Run C gets the rest. The
  `rounds` line is their sum, as el++'s phases share theirs (§5.4).
- **The clause budget** is 500,000 clauses per run by default (`SRIQ_CLAUSE_BUDGET`). The owner chose 1,000,000 on 2026-10-13.
  It was halved before release, pending the owner's review (proposed AD; slice 11b): a W3C pigeonhole test
  (`WebOnt-description-logic-022`, 4 KB) passed 6 GB at 1,000,000, because its clauses are large, about 21
  literals each. At 500,000 it stops at 1.1 GB, and CCO still completes (1.0 GB). A run stops when
  its store passes the budget at a round boundary, or when a round's conclusions would take it past: the store's
  count plus the round's conclusions so far exceeds the budget.
  - **Hosts may set it (0.8.3).** `howl_Options.clause_budget`, the Rust crate's `Config::sriq_clause_budget`
    (§8.4): any value in `1..2147483647` (2^31 − 1), refused rather than clamped outside that. The bound is there
    because the budget also caps one rule instance's choices (below), and it keeps that count's product in range;
    it is the value `sriq-config` gives the contexts and Nom caps. It binds an explicit `sriq` run and `auto`'s
    `sriq` run alike, so a larger one lets a caller ask for a thorough run where the default stops, and `auto`
    steps down (§5.1) from whatever budget it was given. The CLI keeps the default.
  - **Why inside a round (slice 11b).** One round can outgrow memory long before the store passes the budget. OBI's
    Run H holds 716k clauses after round 6, and its seventh round takes the process from 5 GB past 16 GB. Its
    Run C's root derives 3.98M Hyper conclusions in one step. So the count is read after each context, and within
    a context after Hyper's every (clause, atom) pair and after each later Table 2 step. The rest of the round is
    skipped once the count passes.
  - **The pairing loops read it too.** Eq, ground Eq and Join, and the Joins with G read the room (`Here.room`)
    between premises, so a context whose premises pair quadratically stops early. So do Pred and r-Pred (slice
    11c): between edges, between jobs, and between one job's choices. Before that, one context's Pred kept every
    conclusion of every job, and the fuzzer's seed 158 reached 7.8 GB in one round; it now peaks at 2.7 GB.
  - **A firing's working memory is its own.** Each of Hyper's and Pred's (and r-Pred's) choices, each Eq
    firing and each Join firing is built in a scratch arena, and only its conclusion is copied out. Their
    intermediate lists cost 12 to 20 KB per conclusion, and kept in the round's arena they were what filled
    memory: the pigeonhole test's Eq passed 9 GB, and a generated ontology's Pred (slice 11c's fuzzer, seed
    14) passed 12 GB. Pred's choices share one scratch arena, emptied after each (`reuse-arena`): one arena per
    choice spent 40% of Pred's time in malloc and free. Succ's test for an old premise whose K₂ a new clause
    touches (`k2-touched-apart`) runs its K-set query in a scratch arena too, since only the answer is kept; the
    fuzzer's seed 367 went from 0.7 GB past 12 GB in one round without it, and peaks at 3.0 GB with it.
  - **An abandoned round is not committed.** The run reports the store as the previous round left it, with that
    round count, as the choices cap's stop does.
  - **It is deterministic.** A round's conclusions depend only on the store it starts from, and the count only
    grows. So whether the round passes the budget depends on neither the context order nor the worker count, only
    on how soon that is seen.
  - **Tests.** Over budgets 1 to 300 on two fixtures, Run H stops exactly where this rule says, computed from each
    round's store and conclusion counts, and reports the run capped at the same round. Some budget stops it inside
    a round.
  - **Mutants seen red:** the in-round check dropped, the abandoned round committed, and the room measured without
    the store. The checks inside a context only skip work: the round is abandoned either way, so no answer can show
    them. Their evidence is OBI: under `--profile sriq` it stops in 11 s at 4.9 GB, and under `auto` it steps down in
    13 s at 5.2 GB. Without them, both runs pass 16 GB.
  - It is a count, not a clock, so the report stays a function of the input and the budget (§6.8).
  - It binds every `sriq` run. A run that passes it stops at `resource-limit`, and `auto` steps
    down from it ([§5.1](#51-profiles-are-selectable)).
  - It is `ReasonerConfig.clause-budget`, which `default-config` sets and no host option reaches:
    the C and Rust surfaces do not change, and a test lowers it.
  - **It caps one rule instance's choices too (slice 11c).** The choices cap (`RefConfig.prod`: the choices of
    one Hyper or Pred instance, one side premise per slot) is the budget in production. The scratch arenas made
    a discarded choice cost no memory, so a product could outgrow time with the store unchanged: the fuzzer's
    seed 329 (38 lines) spent 85 s in its fifteenth round at 90 MB, every conclusion redundant. Its largest Pred
    job grew from 880 choices in round 13 to 119,658 in round 14 and past 500,000 in round 15. Now that job
    stops the run as the choices cap does (`rs-product`), uncommitted, in 12 s. That stop is the budget's: it is
    `resource-limit`, and `auto` steps down from it (`over-budget`, `src/howl.slop`). A test runs the fixture
    `corpus/fixtures/sriq-budget/pred-choices.ttl` at budget 50,000; the step-down ignoring this stop was seen
    red.
  - The contexts and Nom caps stay off outside the tests.
- **Termination.**
  - It is `fixpoint` when every run that ran finished, at its fixpoint or at ⊤ → ⊥.
  - Otherwise it is `resource-limit(rounds)`.
  - An inconsistency is definitive whatever stopped the other run, and §6.2's verdict reads it from the findings.
- **Cancellation** is read at every round boundary, ahead of the round cap, as `run-ksc` reads it. A cancelled Run H
  skips Run C. The result is `Fault::cancelled`.
- **The worker count** is accepted, and the run is single-threaded until slice 10. R6 makes the report the same at
  every W.
- **The findings** (`split-findings`) are read off Run H's final structure in one pass per query context.
  - `holds(B, A)` is `B(x) → A(x) ∈̂ S_{v_B}`. That is never a tautology, so it holds exactly when some stored clause has
    its body within `{B(x)}` and its head within `{A(x)}`; an empty head is `unsat(B)`.
  - `holds(⊤, A)` is the same in `v_⊤`, with an empty body.
  - The rows are built as el's and el++'s are: `owl:Thing ⊑ owl:Thing`, each `holds(⊤, A)`, and per query class
    either `(B, ⊥)` or `B ⊑ owl:Thing` with its subsumers. They are sorted, each once, and empty under inconsistency.
  - The probes read these findings.
- **Tests.**
  - Every fixture runs through `prepare-in-profile` and `reason`. Its verdict, termination, rounds and findings must
    equal the split run's with the same configuration, and S4's raw queries on that run's Run H.
  - Rows check cap 0, the shared budget, a clause budget of 5, cancellation (at the default cap and at cap 0), and
    S1's omitted chain listed once.
  - **Mutants seen red:** the hidden unsat ignored in the findings, the budget not shared, the cancel unchecked, the
    cancel read after the cap, and S1's omissions dropped.

**The harnesses (slice 11c): M5's evidence.**
- **(c) The differential.** `make probes` includes `corpus/fixtures/probes-sriq/`: one load-bearing probe per
  construct §5.5 adds, 20 in all. HOWL and HermiT pass every one; ELK passes 1, since it cannot read the rest.
  The record is `corpus/oracle-capabilities-sriq.txt`.
  - `make diff-fixtures` compares 140 fixtures with HermiT and finds them clean. Under `sriq`, HermiT routes
    every input.
  - `make diff-corpus` finds BFO-core and CCO clean against HermiT (CCO: 11,922 subsumptions). OBI is skipped,
    being out of reach.
  - RO, GO and EL-GALEN's `sriq` projections stop at the clause budget. They are recorded as `result=budget`
    with their report's hash, so a change shows (`corpus/corpus-differential-sriq.txt`).
- **(d) Conformance.** Under `sriq`, the selection is every approved Direct-Semantics W3C test, not the EL
  profile's only. The record is `corpus/conformance-status-sriq.txt`:
  - W3C (in)consistency: 115 ok, 0 FAIL;
  - W3C entailment: 7 ok, 0 FAIL;
  - ELK's classification tests: 58 ok, 0 FAIL;
  - stopped at the clause budget: 6 W3C tests, recorded as `budget`. Their findings are partial but sound, so
    each is still checked for what it claims (`budgeted`): an inconsistency the test says is wrong, a
    non-entailment the report entails, or (ELK's tests) a subsumption the expected taxonomy lacks fails the run.
    A report is validated (`entdiff.parse(partial=True)`) before it is taken for a budget stop, in every
    harness.
- **(e) Fuzzing.** `abox_fuzz.py --sriq` generates 400 ontologies with unions, complements, ∀, inverse roles,
  qualified cardinality and Self, and with role characteristics and disjoint roles on simple roles. Their ABoxes
  have equality, inequality and negative assertions. The record is `corpus/abox-fuzz.txt`: 333 equal HermiT's
  answer (207 of them inconsistent), 67 stop at the budget, and none fails. A budget-stopped run is never diffed,
  but each of its findings (an inconsistency, an unsatisfiable class, a subsumption) must hold in HermiT's
  answer (`entdiff.unsound`). Each run went through a per-child guard of 8 GB and 300 s, and none tripped it;
  the heaviest measured, seed 367, peaks at 3.0 GB.
- **(f) and (g)** are slice 11b's: determinism at every cap, and BFO-core and CCO exit 0.
- **(h) Performance** against HermiT and Sequoia is not yet recorded. A pinned Sequoia runner is owed.
- **Found on the way, fixed in every rung.**
  - **An omitted literal now renders on one line.** Its value is escaped as N-Triples, since an XML literal
    with newlines broke a report.
  - **A structural predicate on a named class is reported.** `:c owl:intersectionOf (…)` is OWL 1's way of
    stating an equivalence. It was dropped without an omission, so the run could report coherent. It is now
    omitted, and the run inconclusive (`hazards/named-class-intersection`). So is `owl:oneOf` on one, as in
    W3C `WebOnt-Thing-004` (`owl:Thing owl:oneOf ( :s )`), which moves from `ok` to `outside` in the el and
    el++ records. The census does not flag that triple (`census-clean` in the el++ record), so the census is the
    weaker check here.
- **The harnesses take HOWL's binary from `$HOWL`**, so a caller can wrap each child in its own memory and time
  guard; the slice's runs did (4 to 8 GB, 300 s). A guard on the harness process alone does not reach its
  children: one left an orphaned howl growing. No guard is part of the repository.

**Wiring (slice 11b).** `sriq` is selectable: `--profile sriq`, `auto` (with the step-down,
[§5.1](#51-profiles-are-selectable)), the C API and the Rust crate.
- **Tests.**
  - `test-profile-selection`: an explicit `sriq` runs, and `auto` picks `sriq` for a union or an
    inverse.
  - `test-auto-step-down`: a lowered budget steps `auto` down to the rung `el` and `el++` alone
    choose. An explicit `sriq`, a round cap and a cancel never step down. Over budgets 1 to 400 on
    `step-down-early-unsat`, `auto` steps down exactly when the explicit run stops at the budget
    with nothing definitive, and both cases occur.
  - **The three-rung report equality:** every `el` fixture gives the same report under `el`,
    `el++` and `sriq`, `profile` and `rounds` aside (K5, S4). The same holds of `el++` and `sriq` on
    every `el++` fixture both run complete without omissions (at least ten).
- **Surfaces.**
  - **Goldens:** `corpus/goldens/sriq/` covers every `sriq`, `v0` and `data` fixture, and pins
    BFO-core and CCO by hash.
  - **Acceptance:** `make acceptance` checks `sriq`'s exit codes, `corpus-acceptance` checks M5 (g),
    and `determinism --profile sriq` runs every cap from 0 to R on the fixtures.
  - **APIs:** the C API test and the Rust crate's tests run `sriq` at every worker count.

**S5 — representation.** [TGH21] leaves each of these choices open, so none needs a new proof. Each
is fixed here so that reports are input-determined.
- **One expansion strategy, fixed: cautious** ([Bate+18] §4.2). It picks `v_B` when `f` occurs in
  exactly one atom `B(f(x))` of `O` and `B(x) ∈ K1`, and `v_⊤` otherwise.
  - It is admissible: Definition 9, at most one context per class name.
  - It makes successor contexts and query contexts one family.
  - It gives Proposition 12's linear correspondence on EL under S6's rounds, as the proof below
    shows, although S6 gives Hyper no priority.
  - It is a pure function of `f` and `K1`.

  **Proposition 12 under S6.** [Bate+18] Proposition 12 assumes that "the Hyper rule is applied
  eagerly". Its proof uses that twice, in each direction of the correspondence, and for one reason:
  for a DL2 axiom `B₁ ⊑ ∃S.B₂`, "both clauses are derived before the Succ rule is applied", so the
  cautious strategy finds `B₂(x) ∈ K1` and picks `v_{B₂}`. S6 gives Hyper no priority, but it
  supplies exactly that:
  - The two clauses, `⊤ → B₂(f(x))` and `⊤ → S(x, f(x))` in `v_{B₁}`, are Hyper conclusions of the
    DL2 axiom's two DL-clauses `B₁(x) → B₂(f(x))` and `B₁(x) → S(x, f(x))` from one premise, the
    clause in which `B₁(x)` is maximal. So both instances run in the round after that premise
    arrives, and both conclusions join one `Δₙ₊₁`, or were already in `Sₙ₊₁`.
  - On EL, `f` occurs only in that axiom's clauses. So every Succ trigger for `f` is one of those
    conclusions or descends from them, and Succ for `(v_{B₁}, f)` runs no earlier than round
    `n + 1`, reading `Sₙ₊₁`, which holds both.
  - What changes is the count of repeated instances, which stays within a constant factor:
    - an instance with several premises in one `Δₙ` may run once per such premise, and an EL
      DL-clause (DL1 or DL3) has at most two body atoms;
    - Succ for `(v, f)` is re-checked whenever a clause contributing to its `K2` arrives (S6), and
      on EL those are only the two clauses of `f`'s DL2 pair.

    So the correspondence stays linear. The feasibility checkpoint measures inferences per class on
    GO and EL-GALEN against `el++`.
  - **One case is outside the argument: a context holding `⊤ → ⊥`.** There `∈̂` holds by
    subsumption, the commit deletes the clauses `⊤ → ⊥` subsumes, and the DL2 pair may never be in
    the store, so Succ does not fire where [BBL05]'s CR3 still adds the edge. [Bate+18]'s proof has
    the same case: its invariant "`B₂ ∈ S(B₁)` implies `⊤ → B₂(x) ∈ S_{v_{B₁}}`" fails once Elim
    removes that clause. The cost reading survives: `⊤ → ⊥` subsumes every clause, so once it is
    committed it is the context's only clause and no candidate enters, and its only further
    inferences are Pred's, which are [BBL05]'s CR5.

  Completeness holds for any admissible strategy (Theorem 2). Capped reports and `rounds` depend on
  which strategy runs, though, so the strategy is not a runtime option. The feasibility checkpoint
  measures eager against it, and a change is an amendment to this paragraph.
- **One context order, for every context:** [TGH21] §4.2's Sequoia order, admissible by Appendix A,
  as the reference evaluator runs it; the engine runs it ranked (below). It is the least order
  containing the lexicographic path order on a-terms induced by `⋗`, plus that section's seven
  comparisons. It compares two p-terms only when one is the other with smaller a-terms, so distinct
  class names are never ordered against each other.

  `⋗` orders `Σf ∪ Σu`. In each comparison below, the greater id, the later IRI and the longer label
  are the greater:
  - every function symbol is above every constant;
  - function symbols are ordered by id;
  - constants are ordered by label length, then by base individual (by IRI, as `canon.slop`'s
    `iri-cmp` does), then by label, lexicographically from the base. A label's letter `S^i` is
    compared by `S`'s id, then by `i`.

  That order is a-admissible (Definition 7): a longer label is greater, and the rest only needs to
  be total. It is total over every constant Nom could ever invent, so it is fixed before the run.

  `src/sriqorder.slop` implements the order as a case table over the a-term shapes (`x`, `y`, `f(x)`,
  `u`, `f(u)`), which Appendix A's proof of transitivity allows. A test builds the least order by
  closure over a bounded universe of Definition 2's context terms, and requires the table to equal
  it.

  **Literals and maximality.** Literals compare as [TGH21] §2.1 says: `A` as the multiset
  `{A, true}`, `s ≈ t` as `{s, t}` and `s ≉ t` as `{s, s, t, t}`, under the multiset extension of
  `≻`. In Table 2's side conditions, "`Δ ⊁ L`" means that no literal of `Δ` is `≻ L`, so `L` is
  maximal in `Δ ∨ L`; "`t ⊁ s`" means that `t ≻ s` does not hold. The paper's text extraction
  loses the symbol; the PDF prints `⊁`.
- **The ranked order (slice 9g, AD 1ffa7a22).** The engine adds a precedence on class names to
  Sequoia's order: every fresh name ranks above every query class, and fresh names rank among
  themselves by id. A query class is one of the input's, an id below `nquery`; the fresh names are
  S1's and S2's, at or above it. Query classes stay unordered among themselves.
  - **Why.** Sequoia's order makes every disjunct of a head `F₁(x) ∨ F₂(x) ∨ Q(x)` maximal, so
    Hyper resolves on each one. On CCO after 9f, context 41's DL3 clauses `A(x) ∧ R(z, x) → B(z)`
    met 1,000 to 2,600 premises selecting a fresh `A(x)`, times ~300 selecting `R(z, x)`, and every
    choice fired: more than 10.6M conclusions in round 10. [TGH21] §8 names the cause: most
    timeouts were on ontologies "where saturation produced many clauses with large numbers of
    disjuncts in the head".
  - **The order.** It is the least order containing Sequoia's and `F(x) ≻ G(x)` for every pair of
    class names where `F` ranks above `G`. Between unary atoms with different predicates, that
    closure is exactly: `P(t) ≻ P′(t′)` iff `P` ranks above `P′`, `t` is `x` or some `f(x)`, and
    `t′` is `x` or `y`.
    - A chain from `P(t)` to `P′(t′)` stays among unary atoms: Sequoia's order puts a p-term only
      above a-terms and above the same predicate with smaller a-terms, and never an a-term above a
      p-term.
    - So it reads `P(t) ⪰ P(x)`, one or more rank steps (rank is transitive), then
      `P′(x) ⪰ P′(t′)`. `t ⪰ x` holds only for `x` and `f(x)` (item 3; `x` is never compared with a
      constant). `x ⪰ t′` holds only for `x` and `y` (item 1).
  - **Strict.** The order is irreflexive, since no name ranks above itself and Sequoia's is strict.
    It is transitive, case by case:
    - rank, then the same predicate: `P(t) ≻ P′(t′) ≻ P′(t″)` needs `t′ ≻ t″`, so `t′` is `x` and
      `t″` is `y`, which is allowed;
    - the same predicate, then rank: `P(s) ≻ P(t) ≻ P′(t′)` needs `s ≻ t` with `t` in `{x, f(x)}`,
      so `s` is some `g(x)`, which is allowed;
    - rank, then rank: the middle term is `x`, and rank is transitive;
    - rank, then down to an a-term or `true`: `P(t) ≻ P′(t′) ≻ s` with `t′` in `{x, y}`, so `s` is
      `x`, `y` or `true`, and `P(t)` is already above each of those by items 4 and 5 (for example
      `F(x) ≻ Q(x) ≻ y`).
  - **Admissible (Definition 7).**
    - (1) to (3) concern `true`, p-terms against `x`, and a-terms, and are Sequoia's unchanged.
    - (4): p-terms do not nest, so monotonicity and the subterm property concern only a-terms
      inside one p-term, as before.
    - (5) constrains what a function-free p-term mentioning `y` or a constant may dominate. The new
      comparisons' greater side is `P(x)` or `P(f(x))`, neither of which is such a p-term, and no
      atom over `y` or a constant gains a comparison as the greater.
  - **C2 for every raw query** (Theorem 2):
    - `unsat` and `inconsistent` have `ΔQ = ∅`, so C2 holds vacuously.
    - `holds(B, A)` and `holds(⊤, A)` have `ΔQ = {A(x)}` with `A` a query class. `A` ranks above
      nothing, so `A(x)` dominates only `x`, `y`, `true` and atoms over `y`, all of which C2
      excludes.
    - This is why fresh names rank **above** the query classes. [TGH21] §7.1 says Sequoia makes
      them smaller. Read literally, that breaks C2: with `B ⊑ T ⊔ A` and `T ⊑ ⊥`, `T` fresh and
      `A ≻ T`, the clause `⊤ → T(x) ∨ A(x)` never resolves `T(x)`, so `B ⊑ A` is missed. A test row
      runs that ontology. Bate+18 §5.4's "smallest" advice is for a consistency check, where
      `ΔQ = ∅`.
  - **One order still serves every context**, so S6's single-order arguments (the shared ground
    view, D4) are untouched. Theorem 2 then gives completeness for the engine as for the reference.
    The reference keeps Sequoia's order as printed, and the tests require both to give the same raw
    answers, which checks this independently.
- **Ids are created from content.** These get dense ids in the canonical order of what they name,
  never in input order, as the gate's canonical forms already are
  ([§6.8](#68-determinism-binding)):
  - class and role names;
  - S1's `I` and `F`, and S2's `A_E`, `P̄` and `S_{B₂}`. `P̄` is keyed by `P`, and `S_{B₂}` by the
    pair `(S, B₂)`;
  - function symbols and constants. Each DL2 function symbol `fᵢ` is keyed by its axiom's content
    and its position `i`.

  A context's identity is its core.
- **The calculus reads flat records of dense ids** (`src/sriqclauses.slop`, data model only). One
  boundary numbers, once, before any rule runs:
  - **classes:** the input's class names and any other class a clause names (one used but not
    declared), in IRI order; then each `A_E` by its content id;
  - **roles:** each `P` a clause names, in IRI order; then each `P̄`, in `P`'s order; then each
    `S_{B₂}` by its content id;
  - **function symbols:** as above;
  - **constants:** the input's individuals and any other a clause names, in IRI order. The constants
    Nom invents follow them.

  An a-term is a kind (`x`, `y`, `zᵢ`, `f(x)`, `u`, `f(u)`) with its ids. A literal is a form (an
  atom `B(t)` or `S(s, t)`, or `≈`, or `≉`) with a predicate and two a-terms. An equality's or
  inequality's two a-terms are ordered by a fixed structural order (never `≻`), so that "`t1 ⋈ t2` is
  identical to `t2 ⋈ t1`" ([TGH21] §2.1) is equality of records. A clause is a body and a head, each
  sorted without repetition, since they are "treated as sets". Table 1 is expanded there, once, so
  the rules read DL-clauses, as [TGH21] defines Hyper and the trigger sets over them.

  The numbering is a bijection on the names it covers, as `el++`'s store ids are (AD 7910309f), so
  it needs no lemma. A name it does not cover, or `owl:Thing` or `owl:Nothing` in a name's place
  (S2 writes them as the empty body and head), is refused with its text, never dropped.

**S6 — rounds, and why every report is the same at every worker count.** [TGH21]'s rules are a set
of independent inferences, and S6 fixes their schedule. The state at boundary `n` is:
- the contexts with their cores, the edges `Eₙ`, and the constants;
- each context's clause set `S_vⁿ`;
- `Δₙ`: the clauses, edges, contexts and constants committed at boundary `n` (`Δₙ ⊆ Sₙ`).

A round has four steps:
1. **Derive**, in parallel over contiguous chunks of `Δₙ`, against the frozen `Sₙ`.
   - Every rule instance with at least one premise in `Δₙ` runs, reading its other premises from
     `Sₙ`. A Succ instance for `u` and `f` counts every clause that puts an atom into its `K2` as a
     premise, beside its trigger clause.
   - A new context also takes its Core clauses, plus the Hyper conclusions of every bodiless
     ontology clause.
   - A new constant takes the root's Hyper conclusions of those same clauses.
   - Each worker keeps, in its own arena, the conclusions not `∈̂` their context's `Sₙ`, and the
     Succ, r-Succ and Nom actions whose preconditions `Sₙ` satisfies. Nothing is written to the
     store.
2. **Create**, serially. New contexts (identified by core), edges and constants get ids in content
   order. Their Core clauses and `A → A` clauses join the candidates.
3. **Commit**, per context shard, with one committer each. Take each of the context's candidates `c`
   in turn, in any order (R1: the result does not depend on it), with `W` the context's current set:
   - if `c ∈̂ W`, skip it;
   - otherwise delete every `w ∈ W` that `c` subsumes, and insert `c`.

   What is inserted and survives the commit forms `Δₙ₊₁`, in context-id order and then content
   order, along with the new edges, contexts and constants. A candidate inserted and then subsumed
   by a later one is not in it: `Δₙ₊₁` is `S_vⁿ⁺¹ \ S_vⁿ`, so `Δₙ₊₁ ⊆ Sₙ₊₁`. `src/sriqsubsume.slop`
   implements `∈̂` and this step.
4. **Boundary.** Check cancellation, then the cap, as `run-ksc` does. An empty `Δₙ₊₁` is the
   fixpoint.

The argument, one short step at a time:
- **R1 — the commit does not depend on order.**
  - Under subsumption (`Γ′ ⊆ Γ`, `Δ′ ⊆ Δ`), set-clauses are partially ordered. A clause subsumed by
    a tautology is itself a tautology, by [TGH21] §2.1's definition of `∈̂`.
  - Exhaustive Elim on a finite set `X` leaves exactly `min(X)`: the non-tautologies that no other
    member subsumes.
  - Step 3 computes `min(Sₙ ∪ C)` in any processing order. A minimal clause is never skipped or
    deleted. A non-minimal one is skipped or deleted by some minimal clause below it.
  - So each `S_vⁿ⁺¹` is a function of `S_vⁿ` and the *set* of candidates.
- **R2 — `∈̂` persists.** If `c ∈̂ Sₙ`, then `c ∈̂ Sₙ₊₁`. A deleted subsumer has a surviving subsumer
  of its own (R1), and subsumption is transitive.
- **R3 — nothing comes back.** A deleted clause stays `∈̂` (R2), and no rule adds a conclusion that
  is already `∈̂`. So every clause in the final store `F` has been present without a break since it
  arrived.
- **R4 — the final store is saturated** in [TGH21]'s sense, so Theorem 2 applies.
  - **Every rule precondition is one of three kinds:**
    - *static*: an ontology clause, a literal's shape, maximality under `≻_v`, or membership in a
      trigger set;
    - *monotone*: a premise clause is present, or an edge is present;
    - *negative over a persistent property*: the conclusion is `∉̂`, or (Succ, r-Succ) there is no
      edge whose target holds each `A′ → A′`.
  - **Every instance over `F` ran.** Take any instance whose premises all lie in `F`, and its
    latest-arriving premise, which was in some `Δ_r`.
    - That premise was derived against `S_r`, which held all the others: they had arrived and never
      left (R3), and `Δ_r ⊆ S_r`.
    - So the instance ran. Its conclusion was already `∈̂` or became a candidate, and either way it
      is `∈̂ F` by R1 and R2.
  - **Succ.**
    - `K2` collects the atoms `A′σ`, for `A′ ∈ Su(O)`, that are maximal in a clause of `S_u`. Each
      either mentions `f(x)` (`f(u)` at the root) or is ground.
    - Its preconditions therefore read a set of clauses. That is why derive counts each clause that
      contributes to `K2` as a premise, and re-checks Succ for `(u, f)` whenever one arrives.
    - The last of `F_u`'s trigger and contributing clauses to arrive saw every earlier one. So the
      edge created or confirmed in that round covers `K2(F_u)`, and its `A′ → A′` clauses are `∈̂`
      from then on.
    - r-Succ is the same, per constant.
  - **Elim** is not applicable, because every `S_v` is a `min` set.
  - **Deleting a premise in the round it is used loses nothing.** The instances that matter are the
    ones over `F`, and a deleted clause is not in `F`.
- **R5 — termination.** Each round adds a clause not previously `∈̂`, or an edge, context or
  constant. Each of those is finite in number: terms are bounded, the strategy is admissible
  (Definition 9), and labels are shorter than Λ ([TGH21] Theorem 5).
- **R6 — independence from the worker count.**
  - Each step is a function of sets: derive of `(Dₙ, Δₙ)`, create of the action set, and commit of
    each context's candidate set (R1).
  - So `Dₙ₊₁`, the termination and `rounds`, and with them every report, capped runs included, are
    the same at every worker count.
  - This is stronger than `el++`'s order-preserving commit: permuting `Δₙ` changes nothing. The
    parallel-rounds slice tests that directly.
- **R7 — caps.**
  - **Sound:** every inference is one of [TGH21]'s, or HOWL's r-Pred, which E3 proves sound. So
    every structure reached is sound (Theorem 1), and a capped run's findings are sound.
  - **The raw queries are monotone in the cap.** `inconsistent`, `unsat` and `holds` are read
    through `∈̂`, so by R2 a larger cap only makes more of them true, and the complete run makes all
    the true ones true.
  - **The report is not monotone in the cap.** K5's extraction compresses the taxonomy at the
    bottom. So a larger cap that finds `A ⊑ ⊥` replaces `A`'s `sub` lines by its unsatisfiability,
    and one that finds inconsistency drops the hierarchy. Each report is still sound (S7).

**R8 — predecessor relevance (slice 9i).** *Status: drafted 2026-10-13. The first draft
was refereed by Codex the same day and did not close (constants, root units, Nom, the shared ground
view, Factor's lifting, edge triggers, new edges). The second draft narrowed the scope and replaced the
lifting argument. Its partial review found that a historical trigger can make a unit relevant in a
stale target, and that a filtered `K₂` changes Succ's conclusion. The third draft pushed units to
every target and rested on Theorem 2's hypotheses. Its review confirmed that use of Theorem 2, closed
the argument for trivial, and found that unrestricted Succ can still switch an `f` to a new cautious
target. The fourth draft refreshed the target, and
its review (the fourth) found no remaining counterexample in scope. It asked for these local
corrections, made here:
- a source holding `⊤ → ⊥`;
- the continuation's Λ;
- the forms of body atoms;
- edge arrival as a Pred trigger.

**The argument closes in scope. The owner reviewed it on 2026-10-13, and slice 9i implements it.** The idea comes from the owner-reviewed clean-room report on Sequoia
(`~/code/research_report.md`, items 1 and 7; graph Consequences 7ff9c324 and dbf7ae4b), re-derived here
in HOWL's terms.*

Derive may ignore a clause whose body no single predecessor supplies. The clause is kept and committed
as usual, but it is a premise of no rule until it becomes supported.

- **Scope.** Deferral is on only when the input has **no constants**: no individual of O, hence
  `Σ_u^O = ∅`. The strategy must be cautious or trivial.
  - Then `v_r` is inert. Hyper at the root binds `x` only to `U_H = ∅` (E4), and the root holds no
    clause.
  - Nom never fires (it needs an `o_ρ`), r-Succ and r-Pred have no constant to name, the shared ground
    view is empty, and no literal is ground.
  - With any constant present, deferral is off and S6 runs unchanged.
- **Definitions.**
  - **The triggers of a predecessor and a function symbol.** For a context `w` and a function symbol
    `f`, `trig(w, f)` is the union of `K₂` over **every** evaluation of Succ for `(w, f)`, whatever
    target it names and whether or not it adds a unit. `K₂` is computed, as derive reads it, over
    `w`'s supported clauses.
    - S6 already re-evaluates Succ for `(w, f)` whenever a clause contributing to its `K₁` or `K₂`
      arrives. Here, becoming supported counts as arriving.
    - `trig(w, f)` only grows. It is history: it belongs to the run's state beside the store.
  - **Unit pushing.** At every evaluation of Succ for `(w, f)`, after `trig(w, f)` absorbs `K₂`, the
    engine adds `A′ → A′` to `S_v` for every `A′ ∈ trig(w, f) \ core_v` and every edge
    `⟨w, v, f⟩ ∈ E`, unless it is already `∈̂ S_v`.
    - This covers the edge Succ creates or confirms, and any older edge, for instance one into `v_⊤`
      that cautious made before `K₁` grew.
    - A unit `A′ → A′` is a tautology, so the structure stays sound (Definition 6).
  - **Target refresh.** At the same evaluation, the engine makes sure `⟨w, strat(f, K₁), f⟩ ∈ E`,
    creating that context if needed, even when an older edge covers `K₂`. Pushing then fills it too.
    - `K₁` reads only clauses with an empty body, which are always supported. So it is the printed
      `K₁`, and the refreshed edge is sound exactly as Succ's own edge would be (Definition 6, S2):
      its target core lies in `K₁`, which the source's empty-body clauses entail.
    - An older edge stays sound when `K₁` grows later.
  - **Support.** A clause `c ∈ S_v` with body `Γ` is *supported* when `Γ ⊆ core_v ∪ trig(w, f)` for
    some edge `⟨w, v, f⟩ ∈ E`, or when `Γ ⊆ core_v`.
    - Every body atom is non-ground (there are no constants).
    - For a fixed run's final store `F`, *relevant* means supported with `F`'s edges and `F`'s
      final `trig`, frozen.
  - **The schedule.**
    - Derive reads, in each context, only the clauses supported at the round's boundary, as premises
      and side premises of every rule, with Succ's `K₁` and `K₂` read the same way.
    - When a stored clause becomes supported because some `trig(w, f)` grew or an edge arrived, it
      joins the next round's `Δ`. Activation is arrival, even when the round commits no clause.
    - The fixpoint is a round with no new clause, edge, context, activation or growth of `trig`.
- **P1 — bodies only grow,** in the conclusion's own context.
  - **Hyper, Eq, Ineq and Factor** conclude a body that is the union of their premises' bodies.
  - **Join** does too here: its `A` is ground, and none occurs.
  - **Core** concludes an empty body.
  - **Pred** concludes in the predecessor `w` the union of its side premises' bodies in `w`.
  - **Corollary.** "Unsupported" is upward closed under body inclusion, so an instance with an
    unsupported premise in the conclusion's context concludes an unsupported clause.
- **P2 — Pred reads supported clauses.** Pred along `⟨w, v, f⟩` takes `c ∈ S_v` and, for each atom `Cᵢ`
  of its body, a side premise in `S_w` with `Cᵢσ` maximal.
  - If those side premises are supported, then each `Cᵢσ` is maximal in a supported clause of `w`, so
    `Cᵢ ∈ K₂(w, f)` at Succ's evaluation on that clause's arrival. Hence `Cᵢ ∈ trig(w, f)`, and `c` is
    supported through that edge.
  - This holds for every edge out of `w` labelled `f`, including one an earlier cautious choice
    created before `K₁` grew. That is why `trig` is keyed by `(w, f)` and not by the target.
- **P3 — subsumers of supported clauses are supported:** if `D ⊆ C`, then `D`'s body is in `C`'s.
- **P4 — `y` needs a `y`-atom in the body.** Every clause of a context that mentions `y` has a body
  atom mentioning `y`. Cautious and trivial cores have no `y`, and every rule keeps it so:
  - units carry their atom in the body;
  - Hyper takes its `y` from a side premise through `σ(zᵢ) = y`, and keeps that premise's body;
  - Eq, Ineq, Factor and Join keep their premises' bodies;
  - Pred maps `y` to `x`;
  - Core and bodiless Hyper introduce none.

  Without constants, every non-ground literal of Pr(O) mentions `y` (`B(y)`, `S(x, y)`, `S(y, x)`,
  and `x ≈ y` if any). So a clause with an empty body and a Pr(O)-only head has an **empty** head.
- **P5 — saturation for supported premises.** At the fixpoint, every rule instance whose premises are
  all supported clauses of `F`, over edges of `F`, has its conclusion `∈̂ F`, and every Succ action it
  calls for is taken.
  - This is R4's argument. The latest premise to become supported entered `Δ`, on arrival or on
    activation. The others were present (R3) and supported, since support only grows.
  - **Edges are premises of Pred.** An edge's arrival schedules its Pred instances, as in S6.
  - **Succ, when the source does not hold `⊤ → ⊥`.** The clauses with an empty body that make up
    `K₁` are subsumed only by `⊤ → ⊥` or by themselves, so they persist once present.
    - The last arriving or activating contributor triggered an evaluation with `F`'s final `K₁` and
      supported `K₂`.
    - So `F` holds the edge to `strat(f, K₁(F))` (target refresh), and its target holds every unit
      of `trig(w, f)` (pushing).
  - **A source holding `⊤ → ⊥`.** There `F_w = {⊤ → ⊥}`, which subsumes every clause, so no clause
    can be added and no Succ trigger exists. Its old edges may name a target that `K₁` no longer
    picks, and nothing needs the current one.
  - **Units at the fixpoint.** By pushing, for every edge `⟨w, v, f⟩ ∈ F` and every
    `A′ ∈ trig(w, f) \ core_v`, `A′ → A′ ∈̂ F_v`. The last evaluation for `(w, f)` pushed all of
    `trig(w, f)`, and an edge created later was created by an evaluation, which pushed to it.
- **The theorem.** Let `F` be the final store of a deferred run on a constant-free input, under
  cautious or trivial. Then either `⊤ → ⊥ ∈̂ F_{v_⊤}`, in which case the run reports the ontology
  inconsistent (S4), or every raw query `Q` of context `q` with `O ⊨ Q` has `Q ∈̂ F_q`.
- **Proof.**
  - **Setup.** Let `S′` be any fair continuation of `F` under [TGH21]'s rules, with no deferral,
    until it saturates.
    - **Theorem 2's hypotheses** ([TGH21] p. 16, Definitions 5–7 and 9; checked against the PDF in the
      third review):
      - a structure derivable by the printed rules from a sound structure mentioning no auxiliary
        constant;
      - orders admissible relative to one a-admissible total order;
      - saturation under Tables 2 and 3;
      - `Λ ≥ 2^{τSu}·2^{τPr}·ω`;
      - C1 and C2 for the query context.

      There is no requirement that every edge's target be the strategy's current choice, nor that the
      derivation start from Algorithm 1's initial structure.
    - **Take `F` as the starting structure.**
      - It is sound for O:
        - every clause is a sound conclusion or a tautological unit;
        - every edge satisfies S2, because each was created or refreshed with its target core inside
          the printed `K₁`.
      - It mentions no auxiliary constant, since there are no constants at all.
      - S5's orders apply.
      - **Λ.** Take, for the continuation, a mathematical Λ meeting Theorem 2's bound. With no
        constants Nom never fires, so Λ changes no step of `F` or `S′`. HOWL's stored Λ, capped at
        2⁶², need not meet the bound.

      `S′` is derivable from `F` by the printed rules and is saturated, so Theorem 2 gives
      `Q ∈̂ S′_q`. Deferral's filtered `K₂` and the pushed units do not affect `S′`: `F` need not be
      derivable from S4's initial structure by the printed rules.
    - No Nom constant exists, so the continuation terminates (Theorem 5).
  - **Invariant.** Induction over the continuation's steps shows:
    - **(I1)** every clause it adds is irrelevant;
    - **(I2)** it adds no context;
    - **(I3)** every edge it adds has the form `⟨w, v_⊤, f⟩`, where `F_w` holds no relevant clause
      with an `f(x)`-atom maximal;
    - **(I4)** the relevant clauses of `S′` are exactly those of `F`.

    Each step:
    - **Elim.** It deletes a relevant clause only for a subsumer that is relevant too (P3), so the
      subsumer is in `F`, by (I1) and (I4). But `F_v` is a `min` set. So nothing relevant is deleted,
      which keeps (I4).
    - **A local rule in context `t`.**
      - If every premise is relevant, they are clauses of `F` (I4) and supported, so the instance ran
        in `F` (P5). Its conclusion is `∈̂ F ⊆̂ S′`, and the continuation does not add it.
      - Otherwise its conclusion is irrelevant (P1). No lifting to subsumers is needed, because
        relevant premises are literally in `F`.
    - **Pred along `e = ⟨w, v, f⟩` into `w`.**
      - *All side premises relevant, and `e ∈ F`.* The successor clause `c` is relevant (P2, with
        `F`'s `trig`), so it is in `F` (I4). The instance ran in `F` (P5).
      - *A side premise irrelevant.* The conclusion is irrelevant (P1).
      - *`e` new.* By (I3), `v = v_⊤` and `F_w` has no relevant clause with an `f(x)`-atom maximal.
        - **Body atoms in scope** are `B(x)`, `R(x, y)` or `R(y, x)`. Units have these forms, and the
          rules only combine bodies.
        - If `c` has a body atom `C₁`, then `C₁σ` mentions `f(x)`, so the side premise for it is a
          clause of `w` with an `f(x)`-atom maximal, which is irrelevant. So is the conclusion.
        - If `c` has an empty body, P4 makes `c = ⊤ → ⊥`. It is relevant, so `c ∈ F_{v_⊤}`, which
          is the theorem's first case.
    - **Succ for `(w, f)`.** `K₁` is read off clauses with an empty body. Those are relevant, and by
      (I1) and (I4) never added or deleted, so `K₁(S′_w) = K₁(F_w)`.
      - *`F` evaluated Succ for `(w, f)`.* `F` holds the edge to `strat(f, K₁(F))`, and that is the
        continuation's target too, so no new context or edge (target refresh, P5).
        - If the continuation's Succ applies anyway, its new `K₂` atoms come from irrelevant
          contributors (I1).
        - A unit `A′ → A′` it would add to a context `v` is relevant only if
          `A′ ∈ core_v ∪ trig(w′, f′)` for some edge `⟨w′, v, f′⟩ ∈ F`.
          - If `A′ ∈ core_v`, Core's `⊤ → A′` subsumes the unit.
          - Otherwise pushing put it there.

          Either way it is `∈̂ F_v`, so it is not added. Whatever is added is irrelevant (I1).
        - So every Pred it enables runs along an edge of `F`, and is covered by the Pred case.
      - *`F` never evaluated Succ for `(w, f)`.* Then `F_w` has no relevant clause with an `f(x)`-atom
        maximal. `K₁` consists of such clauses, so it is empty, and both strategies choose `v_⊤`,
        which exists. That gives (I2) and (I3). Its units are irrelevant, as above.
    - **Core and bodiless Hyper** run only in contexts of `F` (I2), where `F` ran them.
  - **Conclusion.** `Q ∈̂ S′_q` through some `D ∈ S′_q`. Every raw query has its body inside the core
    (`B(x) → A(x)` in `v_B`; `⊤ → ⊥` and `⊤ → A(x)` in `v_⊤`), so `D` is relevant (P3). By (I4),
    `D ∈ F_q`, so `Q ∈̂ F_q`.
- **Determinism.** `trig` is a deterministic function of the run's rounds, all functions of sets
  (R1). So the augmented state's transition is deterministic, and every report is the same at every
  worker count (R6). The caps (R7) count rounds.
- **The prototype** (`src/sriqsat.slop`, slice 9i). `SatConfig`'s `defer` asks for deferral, and
  `defer-on` turns it on only in scope: no constant, and cautious or trivial.
  - **Derive's view.** At each round's start, every context but the root is narrowed to its supported
    clauses, in `S_v`, `Δ_v` and the rest alike (`projected`). The store itself is committed as S6
    commits it.
  - **Succ.** All the triggers of one successor term share its K-sets, so each term in a round is one
    evaluation: an action naming `strat(f, K₁)` and carrying all of `K₂`. Succ's covered test is not
    read; refresh and pushing do its work.
  - **Create.** `trig` grows by the round's evaluations (`supplied`). The evaluations' targets are
    created and their edges ensured as Succ's are, which is target refresh. Every f-edge out of an
    evaluated `(w, f)` gets its target's units for all of `trig(w, f)` (`pushed`), in place of Succ's
    own.
  - **Activation.** After the commit, a stored clause of `S_v \ Δ_v` that is supported now, and was not
    under the edges and `trig` before the round, joins `Δ_v` (`activated`). Only a context with a new
    edge in, or a grown `trig` on one, is read. A round that only grew `trig` has changed.
  - **Tests.**
    - **P5 on every deferred fixture run.** One reference round over the supported clauses changes
      nothing in the whole store (`defer-stable`), and every f-edge's target holds the units of its
      `trig` (`units-pushed`).
    - **Fixtures:**
      - `deferred-reactivation`: under trivial, a merged body that is inert until `trig` grows, so a
        run that never activates misses `X ⊑ Q`;
      - `deferred-retarget`: under cautious, the edge to `v_B` that only target refresh adds;
      - `deferred-stale-unit`: a unit that only pushing puts into a stale target.
    - **Mutants seen red:** no activation; support over the union of the edges; no unit pushing; no
      target refresh; deferral with constants.
    - **A mutant that survives:** deferral at the root. In scope the root holds no clause, so no test
      can see it. The constants mutant guards that scope.
- **Out of scope:**
  - **Inputs with constants.** Deferral there needs root seeds, Nom's new constants, and a composition
    argument for the shared ground view (the first review's items 1–3, 7 and 8).
  - **The eager strategy,** whose cores can mention `y` (P4).

**The literal reference evaluator** (`src/sriqref.slop`; D7, D5(a), D10's fuel cap). The engine of
slices 9 and 10 must answer every fixture as this does. It is S6's semantics without S6's schedule:
- **Each round is naive.** It reads a frozen structure, and applies every Table 2 and Table 3 rule to
  every choice of premises in every context, and every Table 3 rule over every edge. Its products
  are its own: it folds the proved per-instance steps (`hyper-step`, `pred-step`) over every choice,
  and never calls `hyper-join` or `pred-join`. A test then checks that those two combinators conclude
  exactly what its products do, on every context of every finished run.
- **Premises are filtered before they are offered.** A premise is offered to a slot only if it meets
  conditions the step's `sound` property already requires, so no conclusion changes. It must be
  maximal. For Hyper it must have the body atom's form and predicate, and, away from the root, `x`
  where the atom has `x`. For Pred and r-Pred it must select exactly `Cᵢσ`.
- **Root Hyper with no body, and Pred into `v_r`,** range over every constant the structure holds
  (E4's `U_H`).
- **Nom** reads only DL4's at-most clauses: one `B₁(x)`, `n + 1` atoms `S_{B₂}(x, zᵢ)` of one role,
  and a head of exactly the `C(n + 1, 2)` equalities `zᵢ ≈ zⱼ`. It adds `o_ρ`'s missing children at
  the round's end, and its conclusion arrives the next round, once they exist.
- **At the round's end,** in content order:
  - Nom's new constants, by parent, role and index;
  - the new contexts, by core;
  - the new edges, each once (in the order their actions were found, which no rule reads);
  - each context's candidates, by content, each kept only if it is not `∈̂` the set so far.

  Nothing is deleted until the fixpoint (D5(a)). Then Elim runs once, leaving each set's `min`. A
  test checks that one more round then changes nothing, which is D5(a)'s argument.
- **The run stops** at the fixpoint, or at `⊤ → ⊥ ∈̂ S_{v_⊤}` (S4). It also stops when the fuel of
  10,000 rounds runs out, or at a cap: 512 contexts, 4,000 clauses, 10⁶ choices for one instance, or
  8 constants from Nom. A stop at the fuel or a cap is n/a, never an answer. Each round runs in a
  scratch arena, so a long run holds one structure and one round.
- **The strategy is a parameter:** trivial, eager or cautious. The engine keeps cautious (S5). On
  every fixture the three agree on every raw query wherever each completes.
- **Trivial can recurse through Nom.** Under trivial every successor shares `v_⊤`. On [TGH21]'s O4
  each new constant's successor then holds Nom's premises again, so Nom mints a constant every few
  rounds, and only Λ (at least 10,001 here) would end the chain. The reference ends it n/a at a cap.
  Eager and cautious reach O4's fixpoint with the one Nom constant Example 2 describes. This is the
  trivial strategy's behaviour, not a defect: Theorem 5 bounds it only by Λ.
- **[TGH21]'s Figure 6 misprints O3's (87).** It prints `C ⊑ F ⊔ D`, but Example 1's own run needs
  `A ⊑ F ⊔ D`: Hyper on (93) `⊤ → A(x)` gives (94) `⊤ → F(x) ∨ D(x)` in `v_A`, and `v_C` holds no
  `F ∨ D`. As printed, O3 does not entail `A ⊑ F`. A model with `o ∈ C ∩ F`, `o ∉ D`, `b S o` and
  `a R b`, and no other F, satisfies it, and HermiT agrees. With `A ⊑ F ⊔ D`, both HermiT and the
  reference find `A ⊑ F`. The tests run both.

**The prototype (slice 9).** `src/sriqsat.slop` runs S6's four steps at one worker (D8). The
parallel engine (slice 10) only chunks its derive and shards its commit. It shares the reference's
per-instance work: the same proved steps, the same slot filters, the same round's-end code. Only the
schedule is its own.
- **Derive anchors on Δₙ.** For an instance with slots 1 to k, slot i comes from `Δₙ`, the slots
  before it from `Sₙ \ Δₙ`, and the slots after it from `Sₙ`, so each instance runs once in the round
  its newest premise arrives. These are premises too:
  - an edge, of Pred and r-Pred;
  - every clause that puts an atom into K₂, of Succ;
  - a new constant, of Nom (its children) and of the root's E4 instances (Hyper on a bodiless clause,
    and Pred into `v_r`).

  A new context runs every instance: it reads all of its set as new (with Core and the bodiless
  ontology clauses, and every root clause for r-Pred). In the first round the root runs the
  reference's round. Running an instance none of whose premises is new concludes
  nothing new: it ran when its newest premise arrived, its conclusion is `∈̂ Sₙ` since (R2), and its
  actions were taken. So the anchoring may run more than `Δₙ` needs, never less.
- **Premise views are kept with the store** (slice 9k). Every rule reads a clause through its
  premises, `select`'s views. Their one costly part, whether the selected literal is maximal in the
  head, is a function of the clause and the run's one order (S5).
  - **That order is fixed for a stored clause.** Its rank is set once, and its constants only grow.
    `add-consts` runs before the commit, so every constant a stored clause names is already there.
  - **So the flags are kept, not recomputed.** A clause's maximal flags are computed once, when it
    commits, and kept beside `S_v` in its content order.
    - The commit walks them from the old set to the new one, and so does the root's re-commit at the
      boundary.
    - Derive builds the same `Premise` records from them, finding a clause's flags by content.
    - Succ's K-sets read the premises' flags (`k-index-premises`) instead of re-running the order over
      every clause.
    - **One place still recomputes:** the shared ground view selects its members afresh each round, in
      `ground-of`, twice. Only a run with constants has a ground view, so the ABox split's Run H never
      meets it.
  - **Nothing a run does changes.** On every fixture and hand-built case under every strategy, the
    tests require the same status, rounds, counts and answers as recomputing the flags every round
    (`SatConfig`'s `views` off). They also require the kept flags to equal a recomputation after every
    round (`check`).
  - **Mutants seen red:** a kept clause given its neighbour's flags, a new clause given none, the
    root's re-commit not walked, `single` read from the body alone, and flags from the wrong context.
- **Create** follows the reference's round's end, and adds each new context's Core clauses to the
  candidates (step 2). The reference derives them the round after, so the prototype can finish in
  fewer rounds.
- **Commit** computes each context's `min(Sₙ ∪ C)` (slice 9b, `src/sriqindex.slop`). It deletes as it
  goes, where the reference waits for the fixpoint (D5(a)). The two stores can therefore differ, and
  under cautious even their contexts: K₂ is read from a set already minimised. They are compared on
  their raw answers (M5 (b)), never on their stores.

  `commit-min` takes candidates one at a time, scanning W for each and copying it at each insert. The
  indexed commit computes the same set (R1) in one pass. With W a min set:
  - C₁ is the distinct candidates that are neither tautologies nor `∈̂ W`;
  - C₂ is the members of C₁ that no other member of C₁ subsumes;
  - W′ is the members of W that no member of C₂ subsumes.

  Then `min(W ∪ C) = W′ ∪ C₂`, and C₂ is `Δₙ₊₁`. Checking W against C₂ alone suffices: a member of C₁
  that C₂ drops is subsumed by one C₂ keeps, since subsumption is a preorder on a finite set, and a
  member of W that a candidate strictly subsumes is subsumed by a member of C₂. A candidate equal to a
  member of W is `∈̂ W`, never reaches C₁, and leaves that member in place, as `commit-min` does.

  "Does some x of X subsume c?" goes through an index. Each x is filed under one literal: its least
  body literal, or its least head literal when its body is empty. If x ⊆ c, that literal is in c on the
  same side, so probing c's literals finds every such x, and `subsumes` confirms each. The empty clause
  subsumes everything; it is kept aside by position, so that a query can skip it as it skips any
  clause. The index is complete by construction, and each index assumes at most one empty clause, as
  a min set or a list without repeats has. Each x also carries a signature, one bit of 63 per
  (side, literal) hashed (slice 9f). If x ⊆ c, then x's bits are among c's, so `subsumes` is asked
  only of an x with no bit c lacks. On CCO's round 9, the probes had asked it 133M times, and 392k
  held. The tests diff it against `commit-min` on hand rows and on
  every context's final set of every run, split into a W and candidates. They also require each run
  through it to give the same status, rounds, answers and work counts as the run through `commit-min`,
  on every fixture and hand row under every strategy.
- **Join is tried only where it can fire.** Its `sound` property requires a maximal premise whose
  selected literal is joinable and equal to the body literal. So the prototype pairs a premise only
  with the joinable body literals equal to its own, and builds no view of any other pair. These are the
  rule's own conditions, so no conclusion changes, as with the reference's slot filters.
- **The shared ground view (slice 9d, AD 59e16962).** r-Pred with no `Cᵢ` copies a root clause into
  every other context, with no edge needed (E3). After its first round, CCO's root holds about 9,800
  such clauses, and its 1,424 contexts would each hold a copy. The prototype stores them once.
  - **Definitions,** at each boundary `n`, so derive reads them frozen:
    - **G** is the set of root clauses that are ground and mention no term `f(u)`. `Δ_G` is
      `Δ_{v_r} ∩ G`.
    - For `v ≠ v_r`, the members of G **visible** in v are `V_v = {g ∈ G : g ∉̂ S_v}`. The others are
      *hidden* in v: `S_v` already holds a clause that subsumes them.
    - **The view** of v is `S_v ∪ V_v`. G is stored once and shared. Each context keeps only the list
      of its hidden members. A member is hidden only by a ground clause of `S_v`. So each boundary
      finds, for each ground clause of `S_v`, the members it subsumes, through an index of G under
      every literal of every member. `⊤ → ⊥` hides all of G.
  - **Three facts:**
    - *G1. A root clause that subsumes a member of G is in G.* Its body and head are subsets of the
      member's. So for a ground clause `c` with no `f(u)`, `c ∈̂ S_{v_r}` exactly when `c ∈̂ G`. `∈̂ G`
      persists from boundary to boundary (R2 at the root). No member of G is subsumed by an earlier
      member: the root is a min set, and `∈̂` persists there.
    - *G2. For `g ∈ G`, r-Pred into any `v ≠ v_r` concludes `g` itself.* Its body is all `Aᵢ`, so
      there is no `Cᵢ` and no edge to meet (E3). `σ = {y ↦ x}` changes no ground literal, E5 refuses
      nothing (no `f(u)`), and every ground `Lᵢ` is allowed.
    - *G3. Hidden stays hidden.* `g ∈̂ S_v` persists (R2 in v). So a member newly visible in v is in
      `Δ_G`, unless v itself is new.
  - **The printed derivation.** Read the prototype's run as a derivation P of the printed calculus,
    in which at each boundary every `v ≠ v_r` holds `P_v = S_v ∪ V_v` and `P_{v_r} = S_{v_r}`. Its
    edges are the prototype's plus `E_G`: the edges `⟨v, v_r, u⟩` that P's own r-Succ steps (below)
    have added, one for each constant `u` of a maximal literal `A ∈ Suʳ(O)` of a copy. `E_G` only
    grows, as printed edges do. It is virtual: never stored, and read by no prototype rule.
    - **From boundary `n` to `n + 1`,** P makes these steps, in this order:
      1. The prototype's round and commit. Each inference is on premises in `P_vⁿ` (the view).
      2. r-Pred copies each newly visible member into v. This is printed (G2): it is `∉̂ S_vⁿ⁺¹` by
         visibility, and `∉̂` the existing copies by G1.
      3. Elim deletes each copy that `S_vⁿ⁺¹` or another copy subsumes. This removes the copies that
         are now hidden, and the copies of members the root has deleted: each such member has a
         subsumer in G (G1), which is copied or hidden.
      4. r-Succ on each new copy, on each of its maximal `A ∈ Suʳ(O)`. It adds `E_G`'s edges, and
         `A → A` to `S_{v_r}` (redundantly after the first time). The prototype commits the same
         `A → A` into `S_{v_r}` at this boundary, right after its commit (`with-units`): one for each
         maximal `A ∈ Suʳ(O)` of a member visible in some context, when `A → A ∉̂ S_{v_r}`. A context
         made later can be the first. Each `A → A` is itself a member of G, so steps 2 to 4 run once
         more for them; their own r-Succ adds edges only, since their `A` is then held.

      So `P_{v_r} = S_{v_r}` at every boundary.
    - **A prototype r-Succ that P would not run** (its trigger is in `S_v`, `⟨v, v_r, u⟩ ∈ E_G`, and
      `A → A ∈̂ S_{v_r}`) adds an edge P already has and a candidate the commit skips. It changes
      nothing in P.
    - So every inference is printed, P is derivable from the initial structure, and Theorem 1
      applies. Clauses of `S_v` that a visible member subsumes stay in P with their Elim deferred,
      which the calculus allows. They are premises the prototype keeps, and their conclusions are
      sound. Building M performs the deferred Elims.
  - **The final M** is P at the fixpoint after Elim: `M_v = min(S_v ∪ G)`, which equals
    `min(S_v ∪ V_v)` since hidden members are `∈̂ S_v`. `M_{v_r} = S_{v_r}`, and the edges are the
    prototype's plus `E_G`.
  - **M is saturated.** Take any rule instance over M.
    - **At the root,** premises come from `S_{v_r}` only, which the view leaves as it is. Root Succ's
      coverage check reads the target `w` through its view, `S_w ∪ V_w`, which is `∈̂ M_w`. Root
      instances run as before (R4), root Hyper with all its premises in G among them.
    - **In `v ≠ v_r`,** premises come from `S_v` or `V_v`. The anchoring treats `Δ_G ∩ V_v` as new
      beside `Δ_v`, and the rest of `V_v` as old (G3). A new context reads all of `V_v` as old. Every
      branch that reruns all of an instance family (a new context, a new edge, new constants for
      Nom) reads the view.
    - **At least one premise in `S_v`:** the instance ran in the round its newest premise arrived.
      Its conclusion is `∈̂ S_v ∪ V_v`, so `∈̂ M_v`, and its action was taken.
    - **Every premise in `V_v`,** rule by rule:
      - *Join, Factor, Ineq.* None depends on the context but through `≻`, and every context shares
        one order (`premises-of` and `maximal-at` read `(. st ord)`). So the root ran the same
        instance on the same premises (`V_v ⊆ G ⊆ S_{v_r}`). Its conclusion is ground, with no
        `f(u)`, and `∈̂ S_{v_r}`, so `∈̂ G` (G1), and `∈̂ S_v ∪ V_v`.
      - *Eq.* Away from the root Eq rewrites one position; at the root it rewrites every occurrence
        of a constant. The two differ when the second premise selects a binary atom with the
        constant in both arguments, as `S(u₁, u₁)` beside `u₁ ≈ u₂`. So Eq with both premises in
        `V_v` is run in v. An existing context anchors it on `Δ_G ∩ V_v`. A new context runs it over
        every pair, since nothing would anchor those pairs later (G3).
      - *Hyper.* Every body atom of every Table 1 clause mentions `x`, and away from the root `x`
        meets only `x` (`x-fits`). So no Hyper instance away from the root has a premise in G.
      - *Nom, Succ, Pred and r-Pred side premises.* Nom's `S_{B₂}(o, x)`, Succ's trigger, and every
        `Cᵢσ` mention `x` or `f(x)`, so none comes from G.
      - *Pred, with `g ∈ V_v` as its main premise.* Into `w ≠ v_r` it concludes `g`, which is
        `∈̂ S_w ∪ V_w`. Into `v_r`, its conclusion adds the core side premises' `Γᵢ` to the body
        and their `Δᵢ` to the head, so `g ∈ S_{v_r}` subsumes it. Not run.
      - *r-Pred, with `g ∈ G` as its main premise.* It concludes `g` (G2). Not run. Every other root
        clause with no `Cᵢ` mentions an `f(u)`, and E5 refuses it:
        - a root clause's non-ground body atoms are its `S(y, u)` and `S(u, y)` (E3);
        - a `y` in its head comes with a `y` in its body. `y` enters the root only through r-Succ's
          `S(y, u) → S(y, u)`, every root rule keeps its premises' bodies, Join drops only a ground
          body atom, and Pred into `v_r` maps `y` to a constant;
        - so a root clause with no `Cᵢ` is ground.
      - *r-Succ on `g ∈ V_v`.* Its precondition fails in M: `E_G` has the edge, and `A → A ∈̂ S_{v_r}`
        (it was added at the boundary where `g` became visible, or was already `∈̂`).
    - **Hyper on DL10's `⊤ → B(o)`** away from the root concludes `⊤ → B(o)`. The root derives the
      same clause by E4 in its first round, since `o` is one of O's individuals and so in `U_H`. It
      is ground, with no `f(u)`, so `∈̂ G` (G1) from then on. Not run away from the root. DL1's
      `⊤ → ⊥` (`n = m = 0`) names no constant, and the root need not derive it (`U_H` can be empty),
      so it is still run in every context.
    - **Succ.** `K₁` needs a unit mentioning `x`, so G adds nothing to it. Nor does G add to `K₂`:
      - an atom it could add is a maximal ground Su(O) atom `A` of a visible member;
      - a ground atom in Su(O) is in Suʳ(O): a class or role in a body is one of O's;
      - so step 4 has put `A → A` into `S_{v_r}`, and `A → A ∈̂ G`;
      - every target reads G, so `A` is covered there, and its `A → A` is `∈̂` there already.

      For the same reason, Succ drops from `K₂` every atom `A′` with `A′ → A′ ∈̂ G`. Such an atom can
      come from `S_v`, from a clause that a visible member subsumes and whose Elim P defers. P's
      coverage holds for it, and P's Succ adds an `A′ → A′` that is `∈̂` already. The rest of `K₂`
      needs `A′ → A′ ∈̂ S_w ∪ V_w`, which for an atom G does not hold is `∈̂ S_w`. `K₂` over the view
      is a superset of `K₂` over `M_v`, so a fixpoint whose edges cover it covers M's too.
    - **`E_G` enables nothing else.** Edges `⟨v, v_r, u⟩` are read only by r-Succ and r-Pred. An
      r-Pred instance over one needs a side premise in `S_v` selecting a maximal `S(x, u)` or
      `S(u, x)` in `Suʳ(O){y ↦ x}`. Its own r-Succ (a premise in `S_v`, so run) made the same edge a
      prototype edge.
    - **Elim** is not applicable to M, whose sets are min sets.
    - So M is saturated in [TGH21]'s sense, and Theorem 2 applies as R4 says.
  - **The read-off and the stop** read M through the view. Every raw query's clause mentions `x`
    or is `⊤ → ⊥`, so a member of G can make one hold only by being `⊤ → ⊥`. When the root holds
    `⊤ → ⊥`, every context's view does.
  - **The commit** skips a candidate `∈̂ S_v ∪ G`, through an index of G built once per round. It does
    not delete members of `S_v` that a visible member subsumes; M's `min` does.
  - **What is unchanged:** every rule's function, E3 to E5, and the reference evaluator, which still
    copies every member of G into every context. The tests:
    - compare the two on their raw answers;
    - check the prototype's fixpoint by building M and running one naive reference round over it, in
      which nothing may change. The M they build has the edges of `E_G` for the members visible at
      the end, not those of members since deleted. That is the stronger check: an edge `⟨v, v_r, u⟩`
      only makes r-Succ's precondition fail, and enables no r-Pred instance (above). So if no rule
      applies with fewer such edges, none applies with all of them;
    - count the clause cap over what the view stands for (`view-total`): each context but the root
      counts all of G, unless it holds `⊤ → ⊥`, which hides all of G. Members hidden by another
      clause are still counted, so the count can run above M's. The cap is the tests' only, and on
      every fixture and row the prototype completes where the reference does. The stop at `⊤ → ⊥`
      reads the root as well, so it can come a round before the reference's.
- **Filters that change no conclusion (slice 9d).** Each skips work by a condition the rule's own
  `sound` property requires, as the reference's slot filters do:
  - **Eq** is tried on a pair only when the second premise's selected literal holds the rewritten
    term at one of Eq's four positions (`at-is`).
  - **Join's sites** are sorted by literal, and a premise finds the sites equal to its selected
    literal by search. Away from the root, G's sites are found through the same index of G that
    finds hidden members.
  - **Succ's K-sets** are indexed once per context (`k-index`, `src/sriqindex.slop`). K₂ has a part
    no successor term changes (the maximal ground literals with no `f(u)` that are Su(O) atoms) and
    the maximal literals that mention the term. The first is collected once; the second is filed by
    the f-terms it mentions. Each literal goes through `k-sets`' own steps (`succ-pre`, `in-su`,
    `mentions-x`), and a test diffs the two on every context and trigger of every finished run. The
    triggers are taken in successor-term order, and each term's K-sets and coverage are found once.
    Succ's re-check of an old trigger reads the index of `Δ_v` the same way.
  - **Pred's and r-Pred's side slots** are met only by a maximal premise selecting exactly `Cᵢσ`
    (`pred-step`). So their candidates are found through premises filed by selected literal. Every
    context's premises (all, of `Δ_v`, and the rest) are filed once per round (slice 9e). A context's
    derive reads its own, and Pred over an edge from `w` reads `w`'s.
  - **Hyper** (slice 9e). `hyper-step` fires only on a maximal premise whose selected literal is the
    body atom under σ: of its form and predicate, with `x` met by `x` away from the root (`x-fits`),
    and at the root with `σ(x)` one constant for every atom (`term-matches` binds `x` only to a
    constant there). So:
    - O's clauses with a body are filed by each body atom's form and predicate, once per run. An
      instance anchored on atom i needs a premise of `Δ_v` of that form and predicate, so a context
      runs Hyper only on the (clause, atom) pairs filed under the keys its maximal `Δ_v` premises
      select. A new context's `Δ_v` is all of `S_v`.
    - Each slot's premises are found by the atom's form and predicate in the context's filed
      premises (`lit-cmp` keeps each pair contiguous), then filtered by `x-fits`.
    - At the root, every Table 1 body atom mentions `x`, so each slot's premises are grouped by the
      constant at the atom's `x`. Only the choices within one constant's groups are tried; every
      other choice binds `σ(x)` to two constants, which `hyper-step` refuses. The choices cap is
      counted per constant, so an instance the reference stops n/a at the cap can complete here. No
      conclusion of a complete run changes. The cap is the tests' only, and on every fixture and row
      the two complete alike.

    A test diffs the indexed Hyper, with all of `S_v` as `Δ_v`, against the reference's
    `hyper-with` over every clause with a body, on every context of every finished run. `--counts`
    reports the choices tried. The code is `src/sriqhyper.slop`.
  - **Nom's DL4 clauses** are found once per run, not in every context and round. When constants
    are new, Nom runs on every pair of `S_v`'s premises, as the reference's `ref-nom` does.
  - **r-Pred's root clauses** are chosen once per round (slice 9f). `rpred-finish` fires exactly
    when the side premises meet, the view is ok (E3, E5) and every `Lᵢ` is allowed (its proved
    `sound`). The last two depend on the root clause alone, never on the context or the choice. So
    each round keeps the root clauses outside G that pass them (`rpred-able`, whose `@post` is
    those two conditions), with their views. A context builds only their slots' edges. On CCO,
    r-Pred used to finish 19.5M choices in round 9 without one firing. A root clause set aside is
    never counted against the choices cap, so a run the reference stops n/a at the cap, on a clause
    that could not fire, can complete here, as with Hyper's per-constant cap. No conclusion of a
    complete run changes.
  - **Create's edges** are added through one stable sort of the new edges and a binary search of the
    old ones (`edges-added`, slice 9f). The reference's `add-edges` folds `with-edge`, which copies
    the edge list for every edge. The result is the same list: the old edges, then each new edge at
    its first occurrence, in action order, when it is not already an edge. The prototype's scan
    mode, which the tests diff against, keeps the fold, and the tests compare the final edges too.
- **Derive does not filter by ∈̂.** S6's derive keeps only conclusions not `∈̂ Sₙ`; the prototype
  leaves that to the commit, whose `commit-min` skips exactly those. `Δₙ₊₁` is the same, and its
  candidate counts include the conclusions the commit skips.
- **Its stops** are the reference's, but for the clause cap. The reference commits a round and then
  stops when its store passes the cap. The prototype abandons a round whose store plus conclusions would
  pass it, so at a binding clause cap the prototype stops one round earlier, uncommitted (slice 11b,
  "The production run"). The agreement tests run with the clause cap not binding, and the budget's own
  rule is tested against an oracle of each round's counts. Outside the tests, the round cap and the clause
  budget apply, so it can answer where the reference ends n/a.
- **The tests:**
  - on every fixture, and on [TGH21]'s O1, O3 and O4 and 8c's root rows, under all three
    strategies and the reference's caps, it completes exactly where the reference does;
  - a complete run stops as the reference's does (at the fixpoint, or at `⊤ → ⊥`);
  - it passes the reference's checks: one more naive round changes nothing, so its fixpoint is the
    reference's;
  - it gives the reference's answers;
  - it gives them again in the same rounds with `Δₙ` reversed and rotated (R6);
  - its answers are monotone at every cap from 0 to its rounds (R7).

  `make diff-elim` adds a `proto~ref` leg per strategy. A pin on O1's work catches an instance that
  runs twice, or one skipped and recovered later, which no answer can see.
- **`howl-test sriq-run FILE [STRATEGY] [--counts] [--rounds N]`** runs it outside the tests.
  `--rounds` caps the run, for probing a large input round by round; a capped run is n/a, but
  `--counts` still prints its work.

**Cancellation.** As in `el++`. It is checked at every round boundary, before the cap, and yields
`Fault::cancelled` with no Outcome.

**S7 — soundness under omissions and caps.** Omitting an axiom only removes premises. The
description logic is monotone, so a run over the part the gate accepts is sound for the whole
ontology, and R7 covers a cap. As in every rung, a finding stands, and only the absence of a finding
needs a complete run ([§6.2](#62-data-model)).

**Cost.**
- **Without an ABox,** S2's output is ALCHIQ+, with no DL10 or DL11. The calculus runs in time
  exponential in it ([TGH21] Theorem 6; [Bate+18] Proposition 10). With chains, `sriq` is therefore
  doubly exponential in the input in the worst case. That is SRIQ's complexity, so it is optimal.
- **With an ABox,** the assertions' nominals make S2's output ALCHOIQ+. There [TGH21] proves only
  a bound triple-exponential in that output (Theorem 5), because Nom can invent doubly
  exponentially many constants; the output is itself exponential in the RBox's depth (S1). That is
  not worst-case optimal, since an ABox does not raise SHIQ's ExpTime. It is the price of citing
  [TGH21] unchanged. Nom fires only where inverse roles, an at-most restriction and an individual
  meet. In [TGH21]'s evaluation (§8), no ontology in the corpus needed it to invent a constant.
- **Pay-as-you-go.**
  - On ELH input, the calculus is polynomial with the cautious strategy ([Bate+18] Proposition 11;
    [TGH21] Theorem 6).
  - On EL input, its inferences correspond linearly to [BBL05]'s ([Bate+18] Proposition 12). The
    proposition assumes eager Hyper; S5 shows S6's rounds supply what its proof uses.
- **Measured on the targets.** Sequoia, the published implementation, was run on 2026-10-07
  (Consequence 237dd717). Its saturation took 18 ms on BFO-core, 164 ms on CCO and 259 ms on RO.
  RO's 205 complex RIAs, of depth 12, compile in about 2 s.

**What is not claimed.**
- **No instance retrieval and no entailment about roles.** S1 does not preserve role entailments over
  non-simple roles, so neither is in the report.
- **Out-of-profile input is inconclusive, never coherent.** That covers class nominals, anonymous
  individuals, data beyond the lemma, keys and the universal role.
- **Not OWL 2 DL:** no datatypes, nominals or keys ([§3](#3-scope-and-when-is-it-a-dl-reasoner)).
  The rung registers as `BoundedDl` with the name
  `"howl-sriq/SRIQ object fragment with ABox, no nominals, datatypes or keys"`
  ([§8.4](#84-the-moose-tboxreasoner-port)).
- **No completeness under omissions or a cap.** S7 is soundness only.

---

## 6. Architecture

### 6.1 Pipeline overview

```mermaid
flowchart TB
  A["Turtle / OWL"] --> B["parse · slop-rdf"]
  B --> C["decode → RawAxiom<br/>+ input signature"]
  C --> D["gate"]
  D --> E["normalize"]
  E --> F["saturate to fixpoint<br/>CR1–CR7, context-parallel"]
  F --> G["extract hierarchy<br/>+ findings"]
  G --> H["emit Turtle"]
  H --> I["GROWL · materialize"]
  D -. "out-of-profile" .-> X(["coverage.omitted"])
  style X stroke-dasharray: 4 3
```

Note the first two stages (parse, RDF→axiom) and the last (emit Turtle) are the composition
seam with GROWL — everything crossing the boundary is RDF.

### 6.2 Data model

Concept and role expressions are SLOP unions; the fact store is a context-indexed evolution of
GROWL's `Delta`.

```lisp
;; Concept expressions (pre-normalization form). Atoms carry a `Node`, not a bare IRI, so the
;; tags assigned at decode (§6.3 step 1) survive into normalization — otherwise the ABox
;; encoding cannot say `individual(a) ⊑ C` at all, and the "punning is no longer representable
;; downstream" claim is false because the only tagged type appears after normal form.
(union Concept
  (top)
  (bottom)
  (atom Node)                     ; class-node, individual-node, or fresh-node
  (and  (List Concept))
  (some RoleId Concept))          ; ∃r.C  — v0


;; Internal identity — declared BEFORE the normal form, because the normal form is
;; expressed in terms of it. NOT a bare IRI: OWL permits punning, so the same IRI can
;; denote a class AND an individual in one ontology, and the §5.2 ABox encoding would
;; otherwise merge them — given `:x ⊑ ⊥` for the class and an unrelated individual `:x`,
;; the merged context derives ⊥ ∈ S(:x) and reports a FALSE inconsistency. Tagging keeps
;; the populations disjoint by construction rather than by convention, and `fresh-node`
;; makes normalization's generated symbols collision-proof: "pick an unused IRI" is a
;; convention an adversarial or unlucky input defeats, a separate constructor is a proof.
(union Node
  (class-node      IRI)
  (individual-node IRI)
  (fresh-node      (Int 0 ..)))       ; introduced by normalization (§6.3)

;; Roles need the same treatment, for the same reason: decomposing an n-ary property
;; chain into binary steps (§5.2) introduces fresh intermediate roles, and a synthesized
;; role IRI could collide with a real one. Role punning against a class or individual
;; name stays harmless — roles never share an index with nodes — so only freshness needs
;; representing here, not the class/individual split.
(union RoleId
  (named-role IRI)
  (fresh-role (Int 0 ..))             ; binary-decomposition step (§6.3)
  (inverse-role IRI))                 ; ObjectInverseOf(P): sriq only (§5.5); every
                                      ; other rung's gate refuses it

;; ⊤ and ⊥ are reserved NODES, not reserved IRIs.
;;   ⊤ = (class-node owl:Thing)      ⊥ = (class-node owl:Nothing)
;; They are class-tagged; owl:Nothing can never name an individual (OWL 2 reserves it), so
;; the ⊥ node has no punning hazard at all.

;; EL normal form — the output of the normalization pass (§6.3).
;; Every input axiom is rewritten into one of these shapes. Operands are Node/RoleId
;; rather than Concept/Role: eliminating *structure* is the job of normalization, while
;; preserving *identity* is the job of the tags — an earlier draft flattened both at once
;; and reintroduced the punning bug the tags exist to prevent. So `A ⊓ B ⊑ ⊥` is
;; (sub-and A B ⊥) with ⊥ the reserved node above — still no special case in rule code.
(union NormAxiom
  (sub-name     Node Node)             ; A ⊑ B
  (sub-and      Node Node Node)        ; A₁ ⊓ A₂ ⊑ B
  (sub-some-rhs Node RoleId Node)      ; A ⊑ ∃r.B
  (sub-some-lhs RoleId Node Node)      ; ∃r.B ⊑ A
  (sub-role     RoleId RoleId)         ; r ⊑ s
  (role-chain   RoleId RoleId RoleId)) ; r ∘ s ⊑ t
;; No range constructor: ranges are ELIMINATED during normalization by the published
;; construction (§5.2), so they never reach the normal form. Domain needs none either —
;; domain(r) ⊑ A desugars to (sub-some-lhs r ⊤ A).

;; Saturation state — the DL analog of GROWL's Delta.
;; ELK's decomposition (§6.6) makes the *context* — one concept plus everything derived
;; about it — the unit of both storage and parallel work. So per-concept facts live in
;; the context that owns them; there are no global S(·)/R(·) maps to contend on.
(type Context (record
  (root      Node)                      ; the concept this context reasons about
  (subsumers (Set Node))                ; S(root)
  (succs     (Map RoleId (Set Node)))   ; outgoing role edges: role → target nodes
  (preds     (Map RoleId (Set Node))))) ; incoming role edges: role → source nodes

;; `preds` is not redundant bookkeeping. CR4/CR5 take a premise about Y (B ∈ S(Y)) to a
;; conclusion about X (A ∈ S(X)), so a context that learns a new subsumer must be able to
;; notify its predecessors. This is ELK's backward link, and it is why edges are stored twice.

;; Δₙ for one context — its inbox for the round about to run.
(type Queue (record
  (items (List Derived))))

;; The global state owns no per-concept facts — only the registry, the current round's
;; deltas, and run bookkeeping.
(type Saturation (record
  (contexts     (Map Node Context))
  (queues       (Map Node Queue))     ; Δₙ, keyed by destination context
  (active       (Set Node))           ; contexts with a non-empty Δₙ — the frontier
  (active-count (Int 0 ..))           ; |active|, so the fixpoint test is cheap and provable
  (iteration    (Int 0 ..))))

;; THE QUEUE LIVES IN `Saturation`, NOT IN `Context`, and the reason is representational
;; rather than conceptual. An earlier draft of this section gave `Context` a
;; `(queue (List Derived))` field. In SLOP, `(Set T)` and `(Map K V)` compile to POINTERS
;; while `(List T)` compiles to a VALUE STRUCT — so in a record stored in a
;; `(Map Node Context)`, `set-put` through a retrieved copy is visible in the map and
;; `list-push` through the same copy is not. Four fields needing no write-back and one
;; needing it, one keystroke apart, failing silently as a dropped conclusion.
;;
;; Splitting them makes `Context` uniformly aliased-by-pointer, so "a Context read out of
;; the map IS the one in the map" holds without exception. It also unwelds two lifetimes:
;; `subsumers`/`succs`/`preds` are the monotone result that survives into
;; `Outcome.saturation`, while a queue is per-round scratch — which is what §6.4 already
;; says by making the frontier a property of the ROUND (`active := contexts with a
;; non-empty Δₙ₊₁`) rather than of the concept.
;;
;; `active-count` is redundant with `active` and earns it: `set-elements` allocates the
;; whole frontier array and is uninterpreted to the WP checker, so testing emptiness
;; through it costs a copy per round and a proof. Both are written by the same loop at the
;; barrier, and the commit carries a postcondition tying them together.

;; A derived conclusion in transit, always addressed to exactly one context.
;; The destination rides in the envelope, so it is not repeated in every payload;
;; delivery strips it and the bare `Derived` lands on that context's queue.
(union Derived
  (derived-sub  Node)             ; add this node to the target's S(·)
  (derived-succ RoleId Node)      ; target gains a successor:   (role, node)
  (derived-pred RoleId Node))     ; target gains a predecessor: (role, node)

(type Addressed (record (to Node) (what Derived)))

;; EDGE-PAIR INVARIANT. A logical edge (X,Y) ∈ R(r) is ONE fact, but the context
;; decomposition stores it twice — as a successor at X and a predecessor at Y — and
;; `Derived` can only address one context at a time. So deriving an edge is never a
;; single message. Any rule concluding (X,Y) ∈ R(r) MUST emit both, into the same
;; next-round delta:
;;
;;     (addressed X (derived-succ r Y))
;;     (addressed Y (derived-pred r X))
;;
;; Emitting only one half is a silent under-derivation: CR4/CR5 read `preds` and CR7 reads
;; both sides, so the edge simply does less work than it should, with no error.
;; Splitting the pair across ROUNDS is weaker than that — stored facts persist and every
;; multi-premise rule triggers from either premise (§6.4), so a half arriving in round n+1
;; still joins the half stored in round n. Delayed, not lost. Same-round emission is
;; therefore an OPERATIONAL invariant (bounded latency, simpler reasoning about a round's
;; output) rather than a completeness requirement — worth keeping, not worth mis-justifying.
;; Rules emit edges via a single `emit-edge` helper rather than by hand.
;; It returns an EdgePair record, so "both halves exist" is a type guarantee, and its
;; postconditions pin each half's destination and payload - proved by `slop verify`.
(fn emit-edge ((arena Arena) (e LogicalEdge))
  (@intent "Derive the logical edge (e.from, e.to) ∈ R(e.role) as its two stored halves")
  (@spec ((Arena LogicalEdge) -> EdgePair))
  (@alloc arena)
  (@post {(. (. $result succ-half) to) == (. e from)})
  (@post {(. (. $result pred-half) to) == (. e to)})
  ;; @property rather than @post: a @post is also a runtime check under SLOP_DEBUG, and before
  ;; slop 0.4.0 the transpiler mis-lowered a multi-payload match there (slop-lang/slop#171).
  (@property succ-says-edge
    (match (. (. $result succ-half) what)
      ((derived-succ r y) (and (== r (. e role)) (== y (. e to))))
      (_ false)))
  (@property pred-says-edge
    (match (. (. $result pred-half) what)
      ((derived-pred r x) (and (== r (. e role)) (== x (. e from))))
      (_ false)))
  (record-new EdgePair
    (succ-half (record-new Addressed (to (. e from))
                 (what (union-new Derived derived-succ (. e role) (. e to)))))
    (pred-half (record-new Addressed (to (. e to))
                 (what (union-new Derived derived-pred (. e role) (. e from)))))))

;; How a run terminated. THREE INDEPENDENT AXES — an earlier draft made these exclusive
;; variants of one union, which is wrong: a run can perfectly well be BOTH out-of-profile
;; (the input carried axioms outside §5.2) AND resource-limited (the in-profile subset
;; still blew the cap). Collapsing them forces the report to lie about one of them, and
;; loses exactly what §8.4's consumer models independently.
;; Why coverage can be incomplete. EMPTY means full coverage; anything here means the
;; run saw less than the intended theory, whatever the reason.
(union Omission
  (out-of-profile InputRef)       ; a construct outside §5.2 — wrapped, e.g.
                                  ; (out-of-profile (owl-axiom ref)). InputRef, not IRI: an axiom
                                  ; is not a name, and the consumer must be told WHICH.
                                  ; For COLLECTIVE violations (a non-regular RBox is a
                                  ; property of an axiom set, not of one axiom) the witness
                                  ; policy in §5.2 fixes which refs appear — otherwise the
                                  ; report is not canonical and §6.8's hashing breaks.
  (unresolved-import IRI)         ; declared owl:imports the caller did not attest to
                                  ; supplying. Same disposition as out-of-profile — axioms
                                  ; are missing — reached by a different route.
  (missing-declaration            ; a class/property used without the declaration OWL 2 DL
    EntityKind IRI (List AxiomRef))   ; requires. NOT an out-of-profile AxiomRef: the missing
                                  ; declaration is by definition not an input axiom, so there
                                  ; is nothing to reference. Carries the entity and every
                                  ; referring axiom (canonically sorted) instead.
  (undeclared-property            ; a predicate no declaration gives a property kind (§5.2):
    IRI (List Text)))             ; the property, and the canonical N-Triples of every triple
                                  ; using it (sorted). Not a missing-declaration: there is no
                                  ; determinate EntityKind to name.

;; AxiomRef — the identity of an input axiom. Load-bearing: it is what omissions name, what
;; repairs remove, and what gets hashed into the consumer's verdict identity (§6.8), so it
;; needs a representation and a canonical order, not just a name.
;;   - `source`   : the document IRI the axiom was read from, so imports stay distinguishable.
;;                  OPTIONAL, because the frozen port flattens all documents into one
;;                  unlabelled buffer and the information is simply not there (§8.5, A1).
;;                  The CLI's align-check (M4) is to populate it — it reads three separate
;;                  files — so source-sensitive repair works there and degrades to text-only
;;                  identity through the port. A real capability difference, not a formatting
;;                  one. M4 populates it for named alignment documents. An omission's DOCUMENT reaches HOWL's own
;;                  API beside the coverage instead (`Coverage.origins`, §8.4), never inside
;;                  this identity, so ordering, dedup and the hash are unchanged by it.
;;   - `text`     : the axiom in canonical OWL functional syntax, with the §6.3 step-1
;;                  canonicalization already applied (flattened/deduped/sorted operands) and
;;                  annotations stripped. Blank nodes are rendered by their position in the
;;                  canonical serialization, never by parser-assigned label — two runs over
;;                  byte-identical input must produce byte-identical refs.
;; CANONICAL ORDER, defined exhaustively — every one of these feeds a hash (§6.8), so an
;; unstated case is a cross-implementation hash divergence:
;;   - Text/IRI compare by UTF-8 BYTE sequence (not Unicode scalar, not locale collation).
;;   - Option: None < Some(x); Some(x) vs Some(y) by x vs y.
;;   - Node: class-node < individual-node < fresh-node (tag order), then by payload.
;;   - Concept (needed to sort `and` operands and pick the least equivalence operand — its
;;     operands are Concepts, not Nodes): recursively, by tag in the order
;;       top < bottom < atom < and < some
;;     then by payload — `atom` by Node, `and` by element-wise comparison of its already-sorted
;;     operand list (shorter list first on a prefix tie), `some` by (RoleId, Concept).
;;   - Fresh-symbol allocation traverses in canonical AXIOM order (§6.2 AxiomRef order), and
;;     within an axiom by deterministic PREORDER, left operand before right. "First occurrence"
;;     is meaningless without both.
;;   - RoleId: named-role < inverse-role < fresh-role, then by payload.
;;   - InputRef: owl-axiom < rdf-fragment < synthetic, then by payload.
;;   - Omission: out-of-profile < unresolved-import < missing-declaration < undeclared-property,
;;     then by payload; missing-declaration compares (EntityKind, IRI, referring-list) and
;;     undeclared-property (IRI, triple-list), each list compared element-wise after its own
;;     canonical sort.
;;   - EntityKind: class < object-property < data-property < annotation-property < individual
;;     < datatype.
;;   - AxiomRef: lexicographic by (source, text) under the rules above.
;;   - Blank nodes are labelled by a named RDF canonicalization algorithm (pin the algorithm
;;     and its version in the repo) before any of this applies — parser-assigned labels are
;;     never compared.
;; Equality is equality of the pair; ordering is lexicographic by (source, text). An anonymous
;; or n-ary axiom therefore has a stable identity without needing an IRI of its own.
;;
;; ANNOTATED OCCURRENCES COLLAPSE, DELIBERATELY. OWL permits the same logical axiom to appear
;; several times with different annotations, each with its own reification in RDF. Since `text`
;; strips annotations, all of them share one AxiomRef. That is the intended semantics — HOWL
;; reasons over logical content, and two identically-worded mappings are one constraint — but it
;; fixes what a REPAIR means: removing an AxiomRef removes EVERY annotated serialization of that
;; logical axiom in that document, not one occurrence. Stated because the alternative reading
;; ("remove one occurrence") silently leaves an equivalent mapping active and the repair does not
;; repair. If a consumer ever needs occurrence-level edits, that is an AxiomRef change plus a
;; redefinition of the repair action — not a detail to settle in an adapter.
(type AxiomRef (record (source (Option IRI)) (text Text)))

;; What an omission can point AT. Not every out-of-profile input is an OWL axiom: RawAxiom
;; must carry well-formed-but-unrecognized RDF, and a triple decodable as neither a supported
;; axiom nor an annotation is out-of-profile — but it has NO canonical OWL functional syntax
;; to put in AxiomRef.text. Forcing it through AxiomRef leaves the front end choosing between
;; inventing nonconforming text, rejecting valid input, and dropping it silently.
(union InputRef
  (owl-axiom   AxiomRef)      ; repairs (§12 M4) require THIS variant specifically
  (rdf-fragment Text)         ; canonical N-Triples of the offending triples, sorted
  (synthetic   Text))         ; the reserved forms below (unresolved-import, missing-declaration, …)
;; Ordering across variants is by tag in the order declared, then by payload.

;; Crossing to the frozen port (§8.4), out_of_profile_axioms is Vec<AxiomRef>, so EVERY Omission
;; variant — including the InputRef payloads that are not OWL axioms — needs an encoding. The
;; mapping is total and injective, with source = None and these RESERVED prefixes (a real
;; axiom's canonical text can never begin with them):
;;     out-of-profile(owl-axiom r)      -> r                       (unchanged)
;;     out-of-profile(rdf-fragment t)   -> "rdf-fragment:<len>:<t>" (length-prefixed, so a
;;                                          fragment containing ':' cannot forge another form)
;;     out-of-profile(synthetic t)      -> "synthetic:<len>:<t>"
;;     unresolved-import(iri)           -> "unresolved-import:<iri>"
;;     missing-declaration(k,iri,refs)  -> "missing-declaration:<k>:<iri>:<len>:<refs ';'-joined,
;;                                          canonically sorted>"
;;     undeclared-property(iri,ts)      -> "undeclared-property:<iri>:<len>:<ts ';'-joined,
;;                                          canonically sorted>"
;; Specified here rather than left to the adapter because these are hashed into the consumer's
;; verdict identity: two adapters spelling them differently produce different verdict ids for
;; identical input. Dropping an unencodable variant — the other tempting shortcut — turns an
;; incomplete run into a false pass.

(type Coverage (record
  (omitted (List Omission))))

;; WHY EACH OMISSION WAS DROPPED (issue #125) is reported beside the coverage, like its
;; document (§8.4), never inside an Omission: `Coverage.reasons[i]` is omitted[i]'s cause,
;; and omissions are compared, ordered, deduplicated, rendered and hashed without it. The
;; gate records it when it omits the axiom:
;;     out-of-profile    the construct is not in the rung's language
;;     irregular-rbox    an RBox axiom of an RBox that failed regularity (§5.2, §5.5)
;;     non-simple-role   an axiom or restriction only a simple role may carry, over a role
;;                       the RBox makes non-simple; it names the canonically least such role
;;     range-condition   an el/el++ RIA that breaks §5.2's range/composition condition
;;     resource-guard    a sriq guard: a count above SRIQ_MAX_COUNT, or a chain S1's size
;;                       guard set aside
;;     undeclared        MissingDeclaration, UndeclaredProperty
;;     unresolved-import
;;     unrecognized      an input read as no axiom (ra-unrecognized)
;; An irregular RBox's witness (§5.2's policy, the union over every failure) is
;; `Coverage.witness`: its axioms rendered as their omissions, sorted, each once; empty
;; unless some reason is irregular-rbox. Like reasons, it is outside identity and hash.
;; When an axiom fails several conditions, the first in the gate's order decides: the
;; language check (where a count above the bound is a resource guard, not out of profile),
;; then regularity, then simple roles, then the range condition. When sriq's gate and S1's
;; guard give the same omission, it is listed once, with the earlier reason in the list
;; above. Under auto, or in an answer run, the reasons are those of the rung that ran.

;; NOTE cancellation is NOT here. A cancelled run stops at a scheduler-dependent point,
;; so its partial state is not reproducible (§6.8) and must never be serialized or hashed.
;; Modelling it as a Termination variant forced Outcome to carry maybe-absent findings AND
;; maybe-absent saturation, and still left "are cancelled findings returned?" ambiguous.
;; So cancellation leaves the result type entirely: it is a Fault on the error path.
;; Consequence: every Outcome that EXISTS is report-bearing and fully populated.
(union Termination
  (fixpoint)                      ; the frontier emptied — saturation is closed
  (resource-limit (Int 0 ..)))    ; max-iterations reached with a non-empty frontier

(type Outcome (record
  (coverage    Coverage)
  (termination Termination)
  (findings    Findings)          ; what WAS derived — always present, always meaningful
  (saturation  Saturation)))      ; always present; PARTIAL unless the run was complete

;; The error path. Distinct from an Outcome: these produce no result to report on.
(union Fault
  (cancelled)                     ; cancel-ptr observed at a round boundary — no payload
  (input-error Text)              ; unparseable / structurally malformed input
  (refused (List Omission)))      ; --strict: the gate found omissions and the caller asked
                                  ; to refuse rather than run partially. Carries WHAT was
                                  ; refused over, so the message is actionable; carries no
                                  ; findings, because nothing was classified.

;; classify : ... -> (Result Outcome Fault)

;; Findings are separated from the raw saturation because they are the part that stays
;; meaningful under partial coverage: monotonicity means a derived ⊥ is definitive even
;; when axioms were omitted (§6.7).
(type Findings (record
  (inconsistent        Bool)             ; see the three definitions below
  (unsatisfiable       (List IRI))       ; sorted; a LOWER BOUND unless complete
  (subsumptions        (List SubPair))   ; SubPair = (record (sub Node) (super Node)), sorted
                                         ; by (sub, super). An unsatisfiable C is stored as the
                                         ; single pair (C, ⊥) — NOT as C against every class —
                                         ; and serialization renders that one pair as
                                         ; `C owl:equivalentClass owl:Nothing` (§6.4). So the
                                         ; compressed taxonomy is a pair list after all, and
                                         ; equivalence is a serialization concern, not a
                                         ; second in-memory shape.
                                         ; CONTENT is an exact set, not a description. Let P be
                                         ; the named classes occurring in the input DOCUMENT (NOT
                                         ; the signature, which is pre-populated with built-ins —
                                         ; otherwise owl:Nothing heads a pair with every class).
                                         ; When findings.inconsistent: subsumptions = ∅ (§6.4).
                                         ; Otherwise exactly:
                                         ;   { (A,⊥) | A ∈ P, A ≠ owl:Nothing, ⊥ ∈ S(A) }
                                         ; ∪ { (A,B) | A ∈ P, A ≠ owl:Nothing, ⊥ ∉ S(A),
                                         ;             B ∈ S(A), B ≠ A, B a class node }
                                         ; An unsatisfiable A contributes EXACTLY (A,⊥), never the
                                         ; cross-product; a satisfiable A contributes its
                                         ; non-reflexive class subsumers, ⊤ included. owl:Nothing
                                         ; is never a SUBJECT: "⊥ is below everything" is a fact
                                         ; about entailment (entails-sub), synthesized at
                                         ; serialization if wanted, never stored. Asserted pairs
                                         ; are included, not only newly inferred ones.
                                         ; `--reduce` is a SERIALIZATION-only transform
                                         ; and never feeds baseline diff or hashing — a reduced
                                         ; baseline against an unreduced candidate manufactures
                                         ; representation-only "new" edges (§6.7).
                                         ; Complete only when complete. Produced by
                                         ; §6.4's EXTRACTION pass, not by reading S(·):
                                         ; ⊥ ∈ S(A) entails A ⊑ B for every B. EMPTY when
                                         ; `inconsistent` — undefined, not "nothing follows".
  (imports-seen        (List IRI))))     ; sorted owl:imports targets observed. Reported
                                         ; for diagnostics ONLY — the completeness effect
                                         ; goes through Coverage.omitted, because a field
                                         ; the consumer has to remember to read is not a
                                         ; safety mechanism (§8.4).
```

**Inconsistent, unsatisfiable, incoherent — three things, defined separately.** The flagship service
is *coherence* validation, and coherence is the weakest of the three: an ontology with an
unsatisfiable named class is incoherent whether or not it is inconsistent. Conflating them either
under-reports (missing the unsatisfiable class that is the whole point of §2.1) or over-reports.

```
inconsistent  :=  ⊥ ∈ S(⊤)   or   ∃ individual a.  ⊥ ∈ S(individual(a))

unsatisfiable :=  ∅                                          when inconsistent  (see below)
                  { iri | class-node(iri) ∈ input signature,   otherwise
                          iri ≠ owl:Nothing,
                          ⊥ ∈ S(class-node(iri)) }            ; excludes fresh-node by construction

incoherent    :=  inconsistent  ∨  unsatisfiable ≠ ∅
```

**Under inconsistency the set is empty *because it is undefined*, not because nothing is
unsatisfiable.** An inconsistent ontology has no model, so under Direct Semantics **every** class is
unsatisfiable — yet raw `⊥ ∈ S(A)` finds none of them when the inconsistency arrived through an
individual context (`C(a)`, `C ⊑ ⊥` leaves every class context untouched). Reporting that set would
be a lower bound so misleading it is worse than nothing: `inconsistent: true` alongside
`unsatisfiable: []` reads as "consistent classes". So it follows `subsumptions`
([§6.4](#64-completion-rules)) — empty and documented as *undefined-because-inconsistent*, with
differential tests skipping unsatisfiable-set comparison for inconsistent inputs. `incoherent`
is unaffected: `inconsistent` alone already makes it true.

**`owl:Nothing` must be excluded explicitly, or every ontology reports itself incoherent.**
Initialization seeds `Δ₀(N) = {N, ⊤}` for *every* node ([§5.2](#52-the-exact-v0-language)), so
`⊥ ∈ S(⊥)` holds by construction the moment `owl:Nothing` appears — which any disjointness axiom
guarantees. Without the exclusion, `unsatisfiable` is non-empty for essentially every real
ontology, `incoherent` is always true, and `howl validate` returns exit 1 universally. That is a
**false fail** — the mirror image of the false pass everything else here guards against, and it
would be discovered immediately by being uselessly noisy rather than dangerously quiet. It is still
a bug, and the fix is one predicate. (The statement `⊥ ∈ S(⊥)` is perfectly *true*; it is simply
not a finding.)

Individual and fresh contexts are excluded from `unsatisfiable` for the same reason
[§6.7](#67-output--classification) keeps them out of the hierarchy: a fresh node is a normalization
artifact with no input counterpart, and an unsatisfiable individual context is an *inconsistency*,
which the first definition already carries.

**Reading the axes.** A run is **complete** exactly when `coverage.omitted` is empty *and*
`termination` is `fixpoint`. That conjunction — not a status tag — is what licenses a **coherent**
verdict, a complete hierarchy, or a minimal repair. Everything else is a partial run whose
`findings` are still sound and whose silences mean nothing. Cancellation is not on this scale at
all: it yields `Fault::cancelled` and no `Outcome`, so there is nothing to read.

> **The verdict rule — stated once here, referenced everywhere else.** Every rule is *faithful*
> ([§7](#7-verification--contracts)), so anything in `findings` is sound whatever the coverage or
> termination. And because inference is **monotone**, restoring an omitted axiom can only *add*
> conclusions, never retract one — so a `⊥` derived from a subset of the ontology is a `⊥` in the
> whole ontology. A finding is **definitive**; the *absence* of a finding is what carries no
> information. The verdict therefore is not a function of a status tag but of both together:
>
> | Findings | Coverage + termination | Verdict |
> |---|---|---|
> | `incoherent` (see [above](#62-data-model)) | *anything* | **incoherent** — definitive, even under partial coverage |
> | not `incoherent` | `omitted` non-empty, or termination ≠ `fixpoint` | **inconclusive** |
> | not `incoherent` | `omitted` empty **and** `fixpoint` | **coherent** |
>
> [§8.4](#84-the-moose-tboxreasoner-port)'s fault precedence and [§9](#9-cli--interface-sketch)'s
> exit codes are both *this table*, in their own dialects — neither may restate it differently. The
> asymmetry between the first and second rows is not a compromise; it falls out of monotonicity.
> That same monotonicity is why a partial run may still never report a **complete** hierarchy or a
> **minimal** repair: those are claims about absence, and a hitting set computed over an incomplete
> justification set is not minimal.

```mermaid
flowchart TB
  S(["run finished"]) --> F{"any<br/>finding?"}
  F -- yes --> I["INCOHERENT · exit 1<br/><small>definitive, whatever the coverage</small>"]
  F -- no --> C{"complete?"}
  C -- no --> U["INCONCLUSIVE · exit 2<br/><small>omitted ≠ ∅, or no fixpoint</small>"]
  C -- yes --> K["COHERENT · exit 0"]
```

*The verdict rule of §6.2, as a decision procedure. §8.4's fault precedence and §9's exit codes are
this diagram in their own dialects.*

> **These types are `el`'s.** `el++` has its own fact store ([§5.4](#54-the-el-calculus)), and
> `sriq` has context clauses, a context structure with a root context, and [TGH21]'s rules
> ([§5.5](#55-the-sriq-calculus)). The Horn shapes above are not a special case that `sriq`
> generalizes; `sriq` is a separate engine behind the same front end and report.

### 6.3 Normalization

```mermaid
flowchart TD
  R(["RDF triples, per document"]) --> S0["<b>0 · header</b><br/>standardize apart · imports vs attestation"]
  S0 --> S1["<b>1 · decode → RawAxiom</b><br/>tag by operand position · canonicalize<br/>build input signature"]
  S1 --> S15["<b>1b · expand sugar</b><br/>the gates read the told hierarchy"]
  S15 --> S2["<b>2 · GATE</b><br/>3 categories · regularity · range/composition<br/>chains AS WRITTEN"]
  S2 --> S3["<b>3 · normalize</b><br/>polarity-correct fresh nodes<br/>chain decomposition · range elimination"]
  S3 --> S4["<b>4 · initialize</b><br/>contexts from the SIGNATURE<br/>seeds into Δ₀, not the store"]
  S4 --> OUT(["saturation"])
  S0 -. "unresolved import" .-> OM(["coverage.omitted"])
  S2 -. "out-of-profile" .-> OM
```

A preprocessing pass — structurally analogous to GROWL's `schema-materialize`. **The stage order is
load-bearing**, and two of its constraints pull against each other: the RBox gates must see chains
*before* decomposition, but they must also compare *class expressions*, which only exist after RDF
has been decoded. Decoding first resolves both, on the observation that **decoding an axiom is not
accepting it** — the gate can still enumerate an unsupported AST variant as out-of-profile.

0. **Reconcile the ontology header, and merge documents properly.** Collect every `owl:imports`
   target and compare it against the caller's closure attestation
   ([§8.4](#84-the-moose-tboxreasoner-port)). Each declared import the caller did **not** attest to
   supplying is appended to `coverage.omitted` as `(unresolved-import IRI)`. OWL 2 lets an import
   name the ontology IRI or its version IRI, so an attested ontology's `owl:versionIRI`, as the
   supplied documents declare it, counts as attested too; a version IRI declared by an unattested
   ontology does not (issue #71). Runs outside the
   three-category gate because imports are header metadata rather than logical vocabulary
   ([§5.2](#52-the-exact-v0-language)).

   **Documents are parsed separately and standardized apart before flattening.** Blank-node labels
   are document-scoped, so concatenating the triples of two documents that both use `_:x` merges two
   unrelated nodes — silently welding one ontology's restriction onto another's, or corrupting an
   RDF list mid-decode. This is RDF merge, not concatenation: rename blank nodes apart per source
   document first. The flat `Vec<Triple>` the port hands over is the *result* of that merge, so a
   caller that flattens carelessly has already destroyed the information — which is why the
   per-document manifest is the hardening path in [§8.4](#84-the-moose-tboxreasoner-port).

   The pass also consumes the rest of the **ontology header and axiom-annotation scaffolding** —
   `owl:Ontology`, `owl:versionIRI`, `owl:priorVersion`, and the reification vocabulary for
   annotated axioms (`owl:Axiom` with `owl:annotatedSource` / `owl:annotatedProperty` /
   `owl:annotatedTarget`, plus the annotations hanging off it). These are standard RDF-mapping
   structure, not unsupported logical constructs: an annotated `rdfs:subClassOf` is an ordinary
   subclass axiom that happens to carry provenance. Reconstruct the axiom, keep the annotations for
   `AxiomRef` if useful, and discard them semantically. Leaving this scaffolding to the gate would
   mark every versioned, annotation-heavy ontology out-of-profile — contradicting M0's acceptance
   criterion outright.

   The same holds for an **annotation on an annotation**: a node typed `owl:Annotation`, with the
   same three properties. It annotates an annotation assertion, never a logical axiom, so it is
   consumed and nothing is rebuilt from it.

   Consumption is by subject, since the signature doesn't exist yet at this stage, but it is
   **not consumption of everything**. A *logical* triple on a header node passes through to the
   decoder, where it becomes an omission instead of vanishing. Logical means an OWL/RDFS axiom or
   class-expression predicate, or an `rdf:type` other than ontology, axiom or annotation; for
   example, `rdfs:subClassOf` on an `owl:Annotation` node (`hazards/logical-triple-on-header-node.ttl`).

   What stage 0 can't see: a *user-defined* object property used on a header node is
   indistinguishable from an annotation property without the signature, so it is still consumed.
   OWL 2 DL gives a header node no such assertion.
1. **Decode RDF into a *raw* structural axiom AST** — `RawAxiom`, a **lossless** representation of
   every OWL 2 axiom and class/property expression form, *including the ones v0 does not support*.
   This layer is deliberately wider than [§6.2](#62-data-model)'s `Concept`/`NormAxiom`: those types
   hold only v0 constructs, so a union, a cardinality restriction, or a nominal has **no
   representable value** in them — and the gate cannot enumerate as out-of-profile something it
   cannot hold. Without `RawAxiom` an unsupported-but-well-formed axiom has nowhere to go but a
   parse error or the floor, and "never silently drop an axiom" becomes unimplementable.

   `RawAxiom` also carries a well-formed-but-unrecognized case, so a future profile's axiom decodes
   and gates rather than failing to parse. Lowering into `Concept`/`NormAxiom` happens **after**
   gating, over accepted axioms only.

   The RDF-to-structure mapping follows the OWL 2 RDF mapping, resolving list structure and blank
   nodes. **Every IRI is tagged here**, by **operand position in the decoded
   axiom**, with declarations supplying the class/property view and validating that the required
   ones are present ([§5.2](#52-the-exact-v0-language)). This is the only pass that may tag; once
   tagged, an **untyped or ambiguous** occurrence is no longer representable downstream — punning
   itself remains represented, as two distinct tagged nodes, which is what `Node` exists for. Decoding is *total over recognized shapes and non-committal*: an
   unsupported variant decodes to an AST node the gate will reject, it is not accepted by being
   decoded.

   Decoded expressions are **canonicalized on the way out**, because OWL intersections are
   *unordered* while `Concept.and` holds a `List`: flatten nested `and`s, deduplicate, and sort
   operands by a canonical node order. Structural equality is then plain list equality, and
   `A ⊓ B` compares equal to `B ⊓ A` however the RDF lists were serialized. Skipping this makes the
   step-2 range gate order-sensitive and rejects valid ontologies; it also makes normalization mint
   two different `fresh-node`s for one expression, and puts RDF serialization order into a report
   that [§6.8](#68-determinism-binding) requires to be input-determined.

   This pass also builds the **input signature**: every class, role, and individual IRI that appears
   either in a declaration or in a structural position, **pre-populated with the OWL built-ins**
   — the **complete** OWL 2 built-in declaration set, not only the ones v0 reasons over:
   `owl:Thing`, `owl:Nothing`, `owl:topObjectProperty`, `owl:bottomObjectProperty`,
   `owl:topDataProperty`, `owl:bottomDataProperty`, `rdfs:Literal`, every datatype in the OWL 2
   datatype map, and the built-in annotation properties. All are declared by the specification and
   no ontology is required to declare them; omitting the data-side entries would hang a spurious
   `missing-declaration` omission on an unsupported data axiom *in addition to* its real
   out-of-profile disposition, changing both diagnostics and hashed verdict identity.
   **Implicitly declared is not supported** — these gate exactly as
   [§5.2](#52-the-exact-v0-language) says, which for the data-side entries is out-of-profile
   unless the data lemma sets them aside ([§5.2](#52-the-exact-v0-language)). That lemma is
   decided here, in the decoder, so every rung inherits it. The signature — not the set of axioms
   — is what
   "occurs in the input" means everywhere else in this document ([§6.2](#62-data-model)'s
   `unsatisfiable`, [§6.7](#67-output--classification)'s output projection).
2. **Expand structural sugar the gates depend on, then gate the AST** against
   [§5.2](#52-the-exact-v0-language).

   The RBox gates run before normalization but read the **told role hierarchy**, so any sugar that
   *contributes hierarchy edges* must be expanded before them — otherwise the gate reasons over an
   incomplete `⊑*` and can accept a non-regular RBox, or miss an inherited range and apply the
   elimination construction outside its own precondition. Concretely:

   - `EquivalentObjectProperties(r₁ … rₙ)` → **canonically sort the operands, then emit a
     bidirectional star around the least**: `rᵢ ⊑ r₁` and `r₁ ⊑ rᵢ` for every i > 1, i.e. `2(n−1)`
     inclusions. Bidirectional because OWL's normative property-hierarchy relation includes
     equivalent properties both ways; *one fixed* expansion because "star or all pairs, either is
     fine" gives different axiom sets, different derivation depths, and therefore different partial
     findings under a round budget — and leaves M0's canonical fixtures with no unique expected
     answer.
   - `TransitiveObjectProperty(r)` → the chain `r ∘ r ⊑ r`, which then enters case matching as a
     complex RIA.
   - `EquivalentClasses(C₁ … Cₙ)` → the same canonical bidirectional star around the least operand.
   - n-ary `DisjointClasses(C₁ … Cₙ)` → all pairs `Cᵢ ⊓ Cⱼ ⊑ ⊥`, i < j, in canonical order.

   Only after that does the gate see a stable hierarchy. Anything outside the language is
   appended to `coverage.omitted` as `(out-of-profile AxiomRef)`; the gate never silently drops an
   axiom, since a dropped axiom is an incoherence the reasoner subsequently cannot see — the
   fail-silent hazard of [§5.1](#51-profiles-are-selectable).

   The two **RBox conditions** — property-chain regularity and the range/composition restriction —
   are checked here, over chains **as written** and before step 3's binary decomposition, which
   would otherwise introduce `fresh-role` steps that hide a non-regular dependency among the
   original roles. Because this runs on the AST rather than on triples, "the same class expression"
   in the range condition is *structural equality of decoded expressions*, not RDF node identity —
   two syntactically identical range expressions written with different blank nodes compare equal,
   as they must. Gating before decoding would have made that comparison either wrong (bnode
   identity) or a second copy of the structural mapper.
3. **Normalize accepted axioms** into `NormAxiom` form. Fresh symbols are `fresh-node` /
   `fresh-role` constructors, not synthesized IRIs, so freshness is a type guarantee rather than a
   naming convention a hostile or unlucky input could collide with.

   **Polarity decides the direction of every fresh definition, and getting it wrong loses the
   defining litmus.** For a subexpression `E` replaced by fresh `X`:

   | Position | Emit | Why |
   |---|---|---|
   | **negative** (left of `⊑`) | `E ⊑ X` | `X` must be *implied by* `E`, so a context that satisfies `E` acquires `X` |
   | **positive** (right of `⊑`) | `X ⊑ E` | `X` must *imply* `E`, so a successor built for `X` satisfies `E` |

   A one-sided "definitional" rewrite is conservative but incomplete, and
   [§3.1](#31-the-litmus-test-also-the-v0-acceptance-criterion) is exactly the case it breaks:
   `Person ⊓ ∃hasChild.Person ⊑ Parent` has the existential in **negative** position, so it needs
   `∃hasChild.Person ⊑ X` (a `sub-some-lhs`) before `Person ⊓ X ⊑ Parent` is in normal form. Emit
   only `X ⊑ ∃hasChild.Person` and `Mother ⊑ Parent` is never derived — the implementation fails the
   one test that defines the project while looking like it followed the spec's example.

   **The recursive rules**, applied to a GCI `C ⊑ D` (both sides walked with the polarity above):

   | Form | Rewrite |
   |---|---|
   | `C₁ ⊓ … ⊓ Cₙ ⊑ D`, n > 2 | left-associate into binary `sub-and`s via fresh nodes |
   | `… ⊓ E ⊓ … ⊑ D`, `E` complex | `E ⊑ X` (negative), replace `E` by `X` |
   | `∃r.E ⊑ D`, `E` complex | `E ⊑ X` (negative), then `sub-some-lhs r X D` |
   | `C ⊑ D₁ ⊓ … ⊓ Dₙ` | split into n GCIs `C ⊑ Dᵢ` — no fresh node needed |
   | `C ⊑ ∃r.E`, `E` complex | `X ⊑ E` (positive), then `sub-some-rhs C r X` |
   | `C ⊑ D`, `C` complex, `D` complex | introduce for both sides independently, each at its own polarity |
   | `C ≡ D` | two GCIs, normalized independently; n-ary equivalence is the canonical star above |
   | `DisjointClasses(C₁…Cₙ)` | all pairs `Cᵢ ⊓ Cⱼ ⊑ ⊥`, i < j |
   | `r₁ ∘ … ∘ rₙ ⊑ t`, n > 2 | **left-associated** decomposition: `r₁ ∘ r₂ ⊑ f₁`, `f₁ ∘ r₃ ⊑ f₂`, …, `f_{n−2} ∘ rₙ ⊑ t` |

   **Fresh symbols are keyed by canonical expression alone — one node, up to two definitions.** Each
   distinct canonicalized subexpression gets **one** `fresh-node`, carrying a negative-definition
   bit and a positive-definition bit; an expression occurring at both polarities gets that single
   node with *both* directions emitted, not two nodes. IDs are assigned in order of first occurrence
   under the canonical axiom ordering ([§6.2](#62-data-model)'s `AxiomRef` order).

   Both halves matter. Keying by `(expression, polarity)` — which an earlier draft's wording implied
   while its last sentence contradicted — would mint two nodes for one expression and change fresh
   IDs, saturation size, derivation depth, and therefore capped-run reports. And without
   deterministic allocation the "expected canonical `NormAxiom` fixtures" of M0 are untestable and
   [§6.8](#68-determinism-binding) is violated, since normal forms would depend on traversal order.
4. **Initialize the context registry — from the signature, not from the axioms.** One `Context` per
   `Node` in the input signature, plus every fresh node introduced in step 3, each with an **empty
   `subsumers` set** and its queue pre-loaded with `derived-sub(N)` and `derived-sub(⊤)`
   ([§5.2](#52-the-exact-v0-language)). `active` therefore starts as *every* context.

   Keying this on the signature rather than on occurrence-in-a-normalized-axiom is what gives a
   **declared-but-unused class a context at all**. `:C a owl:Class .` with no other mention
   contributes no axiom, so an axiom-driven registry would never create `class-node(:C)` — and HOWL
   could then not answer `C ⊑ ⊤`, could not list `C` in a hierarchy, and could not serve a probe
   naming it ([§8.4](#84-the-moose-tboxreasoner-port)'s agreement stage). Not an error, just a class
   the reasoner silently does not know exists.

   Writing the seeds into `subsumers` *instead of* the queue would leave every queue empty and the
   driver would report `fixpoint` before firing a single rule.

   **"Empty `subsumers`" describes S₋₁, not the state the driver first sees.** [§6.4](#64-completion-rules)
   defines the round-0 snapshot as S₀ = S₋₁ ∪ Δ₀ = Δ₀, so the seeds must be visible in the store
   *as well as* queued by the time round 0 joins — in an implementation that commits Δ at the
   preceding barrier, initialization **is** that barrier. Reading this step as "queue only" is silent
   and total: S(N) stays empty throughout round 0, so CR2 can never find the other conjunct of a
   `sub-and` and CR4 can never satisfy `B ∈ S(Y)` against a seed. The [§3.1](#31-the-litmus-test-also-the-v0-acceptance-criterion)
   litmus needs exactly that — CR4 joins the arriving edge against `Person ∈ S(Person)`, which is a
   seed — so `Mother ⊑ Parent` is never derived and the engine silently reverts to a materializer.

Normalization makes **two different guarantees**, and conflating them overstates the weaker one:

- **Definitional normal-form introduction** (fresh nodes for nested subexpressions) is a genuine
  *conservative extension* — every model of the result restricts to a model of the original.
- **Left-associated n-ary chain decomposition** (fresh *roles*, [§6.3](#63-normalization)) is a
  separate obligation with its own theorem, not a corollary of the fresh-concept one: it introduces
  role-level symbols and interacts with both range elimination and the direct-edge ABox extension.
  Listed explicitly because the input grammar admits arbitrary-length chains, so completeness for
  the accepted language depends on it.
- **Range elimination** is **not**. Models of the range-free result need not satisfy the original
  range axioms; the published proof establishes preservation of *subsumption between original
  concept names*, constructing a model of the original by deleting offending role edges. That is
  strictly weaker, and it is what v0 may rely on.

So the preserved-query list is explicit: subsumption between input concept names, unsatisfiability of
input concept names, and unsatisfiability of the individual-proxy concepts (which is what makes the
[§5.2](#52-the-exact-v0-language) ABox encoding usable). Anything outside that list — realization,
explanation over the rewritten theory, arbitrary model-level claims — must not assume preservation.
A later service that needs more must re-derive it, not inherit it.

Both guarantees split across the [§7](#7-verification--contracts) boundary the same way: the
*structural* half — fresh names really are fresh, every accepted axiom is *accounted for* — is a
per-function contract obligation, while preservation itself is model-theoretic and comes from the
published proofs plus differential testing.

### 6.4 Completion rules

Each completion rule is a `match` producing `Addressed` conclusions — structurally identical to
GROWL's `apply-cax-rules` / `apply-prp-rules` groups, except that a rule reads only the context it
is given and *emits* rather than mutates ([§6.6](#66-parallelism-context-based)).

#### Delta triggers: every rule fires on every premise

Semi-naive evaluation is only complete if a **multi-premise rule is re-triggered by each premise
independently**. CR4 joins `(X,Y) ∈ R(r)` with `B ∈ S(Y)`. If the subsumer arrives first and the
predecessor edge later, a handler that only fires on new subsumers never revisits the pair and the
conclusion is silently lost — and *which* order occurs is a scheduling artifact, so this is both an
incompleteness and a determinism bug. Every multi-premise rule below has this two-sided shape.

The trigger table is therefore part of the calculus, not an implementation detail. For each incoming
`Derived`, the receiving context runs exactly these handlers, each scanning the *stored* side of the
join against the *new* fact:

| Rule | Premises joined | On `derived-sub b` | On `derived-pred (r,x)` | On `derived-succ (r,y)` |
|---|---|---|---|---|
| CR1 | `B ∈ S(X)` × axiom | scan axioms `B ⊑ A` | — | — |
| CR2 | `B₁ ∈ S(X)` × `B₂ ∈ S(X)` | intersect stored `S(X)` with the **other** conjuncts of `B₁`'s conjunctions | — | — |
| CR3 | `B ∈ S(X)` × axiom | scan axioms `B ⊑ ∃r.A` | — | — |
| CR4 | `B ∈ S(Y)` × `(X,Y) ∈ R(r)` | scan stored `preds(e)`, `e ∈ sub*(r)` | for each `r ∈ sup*(e)`, intersect stored `S(Y)` with the fillers `B` of `∃r.B ⊑ A` | — |
| CR5 | `⊥ ∈ S(Y)` × `(X,Y) ∈ R(r)` | if `b = ⊥`, scan stored `preds` | if `⊥ ∈ S(Y)`, emit to the new `x` | — |
| CR7 | `(X,Y) ∈ R(r)` × `(Y,Z) ∈ R(s)` | — | for each `r ∈ sup*(e)`, scan stored `succs(e₂)`, `e₂ ∈ sub*(s)`, for the second leg | for each `s ∈ sup*(e)`, scan stored `preds(e₁)`, `e₁ ∈ sub*(r)`, for the first leg |

Here `e` is the role the arriving edge is stored under, and `sup*`/`sub*` are the told role
hierarchy's reflexive-transitive closure and its inverse (`premise.slop`'s `RoleClosure`).

**There is no role-hierarchy rule (M1 slice 6b D2).** `R(r)` is read through the told hierarchy: an
edge is stored under the role it was derived with, and `(X,Y) ∈ R(s)` whenever it is stored under
some `e` with `s ∈ sup*(e)`. The consumers of `R` apply the closure, as ELK does (Kazakov, Krötzsch &
Simančík, *The Incredible ELK*, 2014): CR4 and CR7 in the dispatcher, while CR5 ignores roles. The rule functions are unchanged. The dispatcher hands each
one a concrete role, and a stored-side walk gets the axiom rewritten to name each `e ∈ sub*(r)` of
the walked role, so every proved contract still applies. The fixpoint's subsumptions are those of the
materializing rule it replaces, `(X,Y) ∈ R(r), r ⊑ s ⟹ (X,Y) ∈ R(s)`: that rule added exactly the
edges `(X,Y):s` for `s ∈ sup*(e)`, and every reader of `R(s)` now sees them through the closure.
- **Why.** Those copies were about 1.6M of EL-GALEN's 1.8M new edges, each queued, joined and
  committed.
- **Cycles.** `sup*` is a breadth-first walk with a visited set, because equivalent properties make
  the hierarchy cyclic.
- **Transitivity is not in the closure.** `Trans(r)` is the chain `r ∘ r ⊑ r`, which CR7 applies,
  with both legs matched through `sup*`.
- **Reports.** The rounds figure drops where a hierarchy was in play: a super-role consequence no
  longer waits a round per level. Every other report line is unchanged, on every fixture and corpus.

Two rows are narrower than a literal reading of the calculus, each deliberately (M1 slice 6b):
- **"Intersect" means the smaller side is walked and the other probed** (ELK's lazy set
  intersection; `premise.slop`'s two-level buckets). Either side yields the same conclusions.
  Walking one side always was the costly part: on GO, CR2 walked every conjunction a general class
  takes part in, 77M rule calls for 131k conclusions. On EL-GALEN, CR4 walked S(Y) against every
  role's fillers, 27.8M calls for 579k conclusions.
- **A logical edge is admitted once, through its successor half** (`admit`). Every predecessor half
  that reaches the driver arrives with its successor sibling in the same rule output, because
  `emit-edge` builds both.

```mermaid
flowchart TB
  SN["freeze Sₙ = Sₙ₋₁ ∪ Δₙ<br/><small>includes this round's arrivals</small>"]
  SN --> J["join every δ ∈ Δₙ against Sₙ<br/><small>so Δₙ × Δₙ is covered too</small>"]
  J --> N["Δₙ₊₁ = conclusions \\ Sₙ<br/><small>NOVEL facts only — or it never terminates</small>"]
  N --> Q{"Δₙ₊₁<br/>empty?"}
  Q -- yes --> FP(["fixpoint"])
  Q -- "no · cap hit" --> RL(["resource-limit"])
  Q -- "no · budget left" --> SN
```

**What the "stored side" means, precisely.** Naming the wrong snapshot loses conclusions just as
surely as omitting a handler. Round *n* proceeds:

```
Sₙ   :=  Sₙ₋₁ ∪ Δₙ                      ; freeze at round start — INCLUDING this round's arrivals
for δ ∈ Δₙ:  join δ against Sₙ          ; so Δₙ × Δₙ pairs are seen, as well as Δₙ × Sₙ₋₁
Δₙ₊₁ :=  canonicalize(conclusionsₙ) \ Sₙ   ; NOVEL facts only — see below
active := contexts with a non-empty Δₙ₊₁
```

**The `\ Sₙ` is not an optimization — without it the loop does not terminate.** Conclusions must be
subtracted from the *accumulated store*, not merely deduplicated within the batch. Take
`A ⊑ B, B ⊑ A`: every round CR1 re-derives `B ∈ S(A)` and `A ∈ S(B)`, both already stored, and a
batch-only dedup keeps them because they are distinct *within* the batch. The frontier never empties,
the run burns its budget, and a perfectly coherent cyclic hierarchy — two mutually-subclassing
classes, which is ordinary in real ontologies — returns `resource-limit` and exit `2` forever. The
termination argument in [§7](#7-verification--contracts) assumes monotone growth toward a finite cap;
re-emitting stored facts satisfies "monotone" while never growing, so the argument does not apply.

The same novelty test governs **edges**, and it is applied to the *logical edge* before `emit-edge`
expands it into its two halves ([§6.2](#62-data-model)) — testing the halves separately would let a
half already present in one context re-enter because the other was novel.

The snapshot must include Δₙ. An earlier draft said to scan the *pre-round* state Sₙ₋₁, which is
wrong in a way that is silent and permanent: if a CR4 subsumer and its matching predecessor edge
both arrive in round *n*, neither sees the other, and in round *n+1* neither is in the delta any
more — so the conclusion is never derived, by any handler, ever. CR2 and CR7 have the same exposure,
and being self-joins they are *more* likely to hit it. Scanning Sₙ rather than Sₙ₋₁ fixes it without
weakening determinism: Sₙ is frozen before any joining begins and Δₙ is fully known at that point,
so the round's result is still a pure function of its input.

Conclusions must still be held for Δₙ₊₁ rather than folded into Sₙ as they are produced — that part
of the earlier statement was right, and it is what keeps a round's own output from re-entering the
same round and making the result order-dependent.

Two further notes. **CR2 and CR7 are self-joins**, so the Δₙ × Δₙ term above is not a corner case
for them but the main path. And a pair with both elements in Δₙ is visited twice, once from each
side; that is harmless because the target is a set, but it is worth knowing when reading a profile.

Representative rule — CR4's `derived-pred` handler, one of its two, with the faithfulness pair
[§7](#7-verification--contracts) requires, as `slop verify` proves it (`src/rules/el.slop`):

```lisp
;; CR4:  (X,Y) ∈ R(r),  B ∈ S(Y),  (∃r.B ⊑ A) ∈ O   ⟹   add A to S(X)
;; Runs in context Y when the edge (x, r, Y) arrives, and scans the STORED subsumers of Y.
;; THIS IS ONE OF CR4'S TWO HANDLERS. The companion, cr-exists-lhs-on-sub, fires when a new
;; subsumer B arrives and scans the stored predecessors instead. Omitting either loses every
;; conclusion whose premises arrive in the other order - see the trigger table.
(fn cr-exists-lhs-on-pred ((arena Arena) (ctx Context) (r RoleId) (x Node) (ax NormAxiom))
  (@spec ((Arena Context RoleId Node NormAxiom) -> (List Addressed)))
  (@alloc arena)
  ;; (a) nothing unlicensed is emitted
  (@property sound
    (forall (m $result)
      (and (== (. m to) x)
           (match ax
             ((sub-some-lhs r2 b a)
               (and (role-eq r r2)
                    (set-has (. ctx subsumers) b)
                    (match (. m what) ((derived-sub y) (== y a)) (_ false))))
             (_ false)))))
  ;; (b) nothing licensed is omitted - the direction a disabled engine fails
  (@property complete
    (match ax
      ((sub-some-lhs r2 b a)
        (or (not (role-eq r r2))
            (not (set-has (. ctx subsumers) b))
            (exists (m $result)
              (and (== (. m to) x)
                   (match (. m what) ((derived-sub y) (== y a)) (_ false))))))
      (_ true)))
  (let ((mut result (list-new arena Addressed)))
    (do (match ax
          ((sub-some-lhs r2 b a)
            (when (role-eq r r2)
              (when (set-has (. ctx subsumers) b)
                (list-push result
                  (record-new Addressed (to x) (what (union-new Derived derived-sub a)))))))
          (_ (do)))
        result)))
```

Three things about how the pair is written, each forced by what a contract can express:
- **The premises are the body's own terms.** `role-eq`, `node-eq` and `set-has` are opaque
  predicates to the prover, so the contract states the premise with the same calls the body
  tests, and the pair proves the body *faithful to that test*. That `role-eq` is role equality
  is its own module's business.
- **A premise the function does not establish is the driver's.** `ctx` is the round snapshot
  Sₙ, and that the arriving edge is really in R(r) is how the driver delivers it. Neither is a
  `@pre`: the rule is correct for whatever it is handed.
- **Completeness is an `exists` over field equalities, not `list-contains` of a constructed
  message.** A `record-new` in a contract is a fresh value that no emitted element can equal.

The four rules with a **loop** - CR4 and CR5 on an arriving subsumer, which walk the stored
predecessors, and CR7 in both directions - state neither direction yet: the prover's exact model of
an emitted list does not follow loops, so a quantified property over them comes back *unknown*.
[§7](#7-verification--contracts) carries them as owed.

> **These local numbers are HOWL's, not the paper's.** In the cited 2005 calculus, role hierarchy
> and role composition are **CR10** and **CR11**; its CR6 is nominal propagation and CR7–CR9 are
> concrete domains — none of which v0 has. Calling the set below "CR1–CR7 from the published
> formulation", as an earlier draft did, sends an implementer cross-referencing the proof to the
> wrong rules, and invites the assumption that the ABox proxy scheme is covered by the published
> nominal rule. It is not ([§5.2](#52-the-exact-v0-language)). The map:
>
> | HOWL | Published | |
> |---|---|---|
> | CR1–CR5 | CR1–CR5 | same rules |
> | — (was CR6) | CR10 | role hierarchy: realized by the role closure at CR4 and CR7, not by a rule |
> | CR7 | CR11 | role composition |
> | — | CR6 | nominals: not in v0 |
> | — | CR7–CR9 | concrete domains: not in v0 |

The complete v0 rule set, applied to the initialized state from
[§5.2](#52-the-exact-v0-language) — the `Δ₀ = {N, ⊤}` seeding is part of the calculus, and seeding
the *delta* rather than the store is what makes CR1 fire at all:

| Rule | Premise | Conclusion |
|------|---------|------------|
| CR1  | `B ∈ S(X)`, `B ⊑ A` | `A ∈ S(X)` |
| CR2  | `B₁,B₂ ∈ S(X)`, `B₁ ⊓ B₂ ⊑ A` | `A ∈ S(X)` |
| CR3  | `B ∈ S(X)`, `B ⊑ ∃r.A` | `(X,A) ∈ R(r)` |
| CR4  | `(X,Y) ∈ R(r)`, `B ∈ S(Y)`, `∃r.B ⊑ A` | `A ∈ S(X)` |
| CR5  | `(X,Y) ∈ R(r)`, `⊥ ∈ S(Y)` | `⊥ ∈ S(X)` (bottom propagation) |
| CR7  | `(X,Y) ∈ R(r)`, `(Y,Z) ∈ R(s)`, `r ∘ s ⊑ t` | `(X,Z) ∈ R(t)` (role composition) |

`R(r)` in every premise above is read through the told role hierarchy, as described under the
trigger table; the number CR6 is left unused, so CR7 keeps its name.

**The two edge-concluding rules go through `emit-edge`.** CR3 and CR7 conclude
`(X,Y) ∈ R(r)`, which is one logical fact stored as two halves — a successor at `X` and a
predecessor at `Y` ([§6.2](#62-data-model)'s edge-pair invariant). Each must emit *both* messages;
same-round delivery is the operational default rather than a completeness requirement. Writing only the successor half is the most tempting version of this
bug, because it looks complete from the deriving context's point of view and fails only in the
*consuming* rules: CR4 and CR5 read `preds`, and CR7 reads both sides. The symptom is under-derivation with no error.

**Ranges add no rule.** They are eliminated during normalization by the published construction
([§5.2](#52-the-exact-v0-language)), so the rule set is exactly the cited CEL formulation. Domain
adds none either: `domain(r) ⊑ A` desugars to `∃r.⊤ ⊑ A` and is handled by CR4. The
range/composition admissibility condition is a **precondition of that elimination construction**,
which is why it lives in the gate rather than in rule code.

Unsatisfiability is read off directly — `⊥ ∈ S(C)` — but the *reportable* sets are the three defined
in [§6.2](#62-data-model), not the raw predicate: `unsatisfiable` covers input-occurring class nodes
excluding `owl:Nothing` (which satisfies `⊥ ∈ S(⊥)` by construction and is never a finding), while
`inconsistent` covers `⊥ ∈ S(⊤)` and unsatisfiable individual contexts.

**Subsumption is NOT raw `S(·)` membership, and reading it that way is incomplete.** If
`⊥ ∈ S(A)` then `A ⊑ B` is entailed for **every** class `B`, yet nothing puts those `B`s into
`S(A)` — the completion rules have no reason to. The published formulation reads subsumption as
`B ∈ S(A) **or** ⊥ ∈ S(A)`, with global inconsistency as a separate case, and the extraction step
must implement that disjunction rather than the first half of it:

```
entails-sub(A,B)  iff   findings.inconsistent     (the ONTOLOGY is inconsistent — everything follows)
                    or  ⊥ ∈ S(A)                  (A is unsatisfiable — everything follows from A)
                    or  B ∈ S(A)
```

The first disjunct is not redundant with the second. Inconsistency can arrive through an **individual**
context — `C(a)` with `C ⊑ ⊥` gives `⊥ ∈ S(individual(a))`, which is `inconsistent`
([§6.2](#62-data-model)) — while leaving every *class* context untouched. Omitting it makes an
unrelated probe `A ⊑ B` answer **false** on an ontology that entails everything, and it does so
precisely when the inconsistency came from the ABox encoding that v0 exists to support. The prose
already called global inconsistency "a separate case"; this is that case, in the formula.

**Two different outputs follow from that disjunction, and they must not be confused.** The
*predicate* and the *serialized taxonomy* are different artifacts:

| Artifact | Definition | Used by |
|---|---|---|
| `entails-sub(A,B)` — the **probe** | `findings.inconsistent ∨ ⊥ ∈ S(A) ∨ B ∈ S(A)` — all three disjuncts, as above | the agreement stage's per-probe comparison ([§8.4](#84-the-moose-tboxreasoner-port)), `explain`, differential testing, `subsumption_delta` |
| `Findings.subsumptions` — the **taxonomy** | the compressed form below: unsatisfiable classes as `≡ owl:Nothing`, not enumerated against every `B` | Turtle emission |

They agree semantically and differ as data. A probe for `A ⊑ B` where `A` is unsatisfiable must
answer **true**; the taxonomy must *not* contain that pair, or every unsatisfiable class explodes the
list by the size of the signature. Reading one paragraph and implementing the other produces either
false negatives on probes or a quadratic hierarchy — and a differential test that reports mismatches
which are artifacts of representation.

So hierarchy extraction ([§6.7](#67-output--classification)) is a defined pass producing the
*taxonomy*, not a projection of the store:

1. **Unsatisfiable classes collapse into ⊥.** Every `C` with `⊥ ∈ S(C)` is emitted as
   `owl:equivalentClass owl:Nothing`, not as a class with whatever accidental subsumers it accrued.
2. **⊥ is below everything**, ⊤ above everything, by construction rather than by derivation.
3. **On ontology inconsistency** (`inconsistent` true) the hierarchy is **not emitted at all** — the
   entailed hierarchy is the full cross-product, which is useless to serialize and misleading to
   truncate. The report carries `inconsistent: true` and an empty `subsumptions`, explicitly
   documented as *undefined-because-inconsistent* rather than *empty-because-nothing-follows*.

Without step 1 a partially-collapsed hierarchy leaks into the output and into `subsumption_delta`;
without step 3 an inconsistent ontology yields a small, plausible, entirely meaningless hierarchy.
Both are silent — the classification looks fine. Both readings are **positively** valid on any run, complete or
not — monotonicity makes a derived `⊥` definitive ([§6.2](#62-data-model)'s verdict rule). It is the
*negative* reading that needs completeness: on a partial run the absence of `⊥` means nothing was
derived, not that nothing is derivable.

### 6.5 The fixpoint driver (shared substrate)

GROWL's `engine-run` is a semi-naive fixpoint: apply rule groups to the delta, collect new facts,
dedup/merge, iterate until the delta is empty (bounded by `max-iterations`, cancellable via
`cancel-ptr`). HOWL's saturation is *the same loop* with `Fact = Derived` instead of `Fact =
Triple` — with one structural difference worth stating plainly: GROWL's delta is a single global
set, while HOWL's is **sharded across contexts** ([§6.2](#62-data-model)). "The delta is empty"
becomes "`active` is empty", i.e. no context has anything in its inbox. The loop shape is
unchanged; what it iterates over is not.

The driver returns an `Outcome`, never a bare `Saturation`. It emits `(fixpoint)` on reaching the
fixpoint, `(resource-limit n)` when `max-iterations` is hit with `active` still non-empty, and
`Fault::cancelled` on the error path when `cancel-ptr` is observed — so what GROWL treats as an
ordinary loop exit becomes either a **first-class, non-authoritative result** (the cap) or **no
result at all** (cancellation). This is not defensive
bookkeeping: a capped run and a coherent ontology are indistinguishable at the `Saturation` level,
and conflating them is how a validator returns a false pass.

**Saturation runs over renamed nodes** (M1 slice 6b, `types.slop` `Names`). A class node, an
individual node or a named role is compared and hashed as its whole IRI; a `fresh-node` or
`fresh-role` as one integer. So at the boundary where normalized output enters saturation
(`normalize-input`), every node and role is renamed to a dense fresh id through one table: the
signature, the normal form, the asserted edges and the seeds. Extraction maps them back before
it tests for classes or sorts.
- **⊤ and ⊥ are never renamed.** The rules build them as constants.
- **Nothing in the rules, the premise index or the driver looks at a node's tag or IRI,** only
  at equality. So they run unchanged, with their proved contracts, and every report is the same
  as before.
- **Punned names stay two nodes.** The table is keyed by the whole node, tag included.

**Aspiration:** lift this into a shared `saturate` skeleton parameterized over the fact type and
rule set, instantiated twice (GROWL: triples; HOWL: derived axioms). **Open question**
([§15](#15-open-questions)): whether SLOP's generics/higher-order support make this a literally
generic driver or a *shared control skeleton reimplemented over each fact type*. Either way the
control logic — dedup, worker fan-out, iteration cap, cancellation — is copied intent, not
reinvented. The **rule set is the swappable unit**: selecting a profile
([§5.1](#51-profiles-are-selectable)) swaps the calculus while this driver and the I/O stages stay
fixed.

### 6.6 Parallelism (context-based)

ELK's decomposition — saturate each **concept-context** independently, exchange conclusions between
contexts as *propagation* messages — is exactly GROWL's fork-join delta exchange with the context
as the shard key. Consequences:

- The `worker-count` / `channel-buffer` machinery from GROWL's `ReasonerConfig` transfers almost
  unchanged.
- A context ([§6.2](#62-data-model)) is the unit of parallel work; the channel carries `Addressed`
  propagations between contexts.

**The ownership invariant** — the one rule that makes the above safe, and the reason
[§6.2](#62-data-model) puts facts inside contexts rather than in global maps:

> A worker mutates **only** the context it currently holds. Every conclusion about a *different*
> concept leaves as an `Addressed` message; nothing reaches across contexts to write.

So the completion rules are pure functions from (context, incoming `Derived`, axiom) to a list of
outgoing messages — see CR4 in [§6.4](#64-completion-rules) — and the only shared mutable structure
is the context registry plus the `active` frontier. A context is *saturated* when its queue is
empty; the global fixpoint is reached when `active` is empty and no worker holds a context. Global
`S(·)`/`R(·)` maps would have made every rule firing a write to shared state, which is exactly what
this decomposition exists to avoid.

### 6.7 Output / classification

- **Every output carries its coverage and termination.** These are part of the result, not log
  lines: Turtle emission from a run that was not complete is annotated as partial, and
  machine-readable output surfaces both axes ([§6.2](#62-data-model)). Downstream consumers — including GROWL — must be able to tell a complete
  hierarchy from a truncated one without re-reading stderr.
- **Primary output:** the inferred class hierarchy, emitted as Turtle `rdfs:subClassOf` (and
  `owl:equivalentClass` for mutual subsumption), optionally *reduced* to direct subsumers only.
  Reduction to *direct* subsumers is only meaningful on a complete outcome — a missing intermediate
  subsumer silently promotes an indirect edge to a direct one — so **`--reduce` is refused unless
  the run was complete**, emitting the unreduced partial hierarchy with a diagnostic instead. It
  transforms the **serialization only**: `Findings.subsumptions` is always the exact set of
  [§6.2](#62-data-model), which is what baseline diff and report hashing read.
- **The hierarchy is *extracted*, not projected** — unsatisfiable classes collapse to
  `owl:Nothing`, and nothing is emitted at all when the ontology is inconsistent. See
  [§6.4](#64-completion-rules); reading `S(·)` membership directly is incomplete.
- **Output is projected back to `class-node` contexts only.** `individual-node` and `fresh-node`
  contexts ([§6.2](#62-data-model)) are internal: fresh names are normalization artifacts that
  appear in no input and must appear in no output, and individual contexts encode assertions, not
  subsumptions — emitting `:a rdfs:subClassOf :C` for an individual would be a category error that
  a downstream RL engine would then faithfully materialize. Class membership derived for
  individuals is reported separately (as `rdf:type`) or not at all; it is never folded into the
  hierarchy. Unsatisfiability found in an individual context is still reported — as an
  inconsistency, which is what it is.
- **Coherence output:** the set of unsatisfiable classes (`⊥ ∈ S(C)`), plus the `inconsistent`
  flag. On a run that was not complete this set is a lower bound, and is labelled as one.

  **In v0 that is the whole of it — identifiers, no evidence.** `Findings` carries booleans, IRIs
  and pairs; neither it nor the frozen `TBoxReport` has an evidence channel, and justification
  computation is still an open question ([§15 Q4](#15-open-questions)). Promising "a reason plus
  witnesses" in the style of GROWL's `InconsistencyReport`, as an earlier draft did, described a
  type that does not exist and cannot be implemented against the declared ones. Justifications
  arrive with M4, where they are needed for repair, carrying their own completeness and minimality
  statements ([§12](#12-milestones--acceptance-criteria)) — and adding them to the port is a fifth
  amendment when that time comes ([§8.5](#85-required-port-amendments)).
- **The hierarchy is returnable as data, not only as Turtle-on-disk.** The primary consumer needs
  the inferred subsumptions — or their restriction to a supplied probe set — back across the FFI in
  canonical order, to cross-check against a second engine ([§8.4](#84-the-moose-tboxreasoner-port)).
  Turtle emission is one serialization of that result, not the result itself. Designing the output
  stage as "write a file" forecloses the integration.
- **Baseline diff is a first-class mode, and it is the one place partial results are NOT safe.**
  Consumers want *new* subsumptions relative to a committed baseline, not the full hierarchy — every
  validation is a small delta against a large stable TBox. v0 serves this as classify-baseline +
  classify-candidate + diff, which EL's performance makes viable; it is also the shape that makes
  incremental classification worth building later ([§15 Q6](#15-open-questions)).

  **But set difference is not monotone in its second argument, and that breaks the usual guarantee.**
  Everywhere else in this spec a partial run is sound and only its silences are uninformative. Here
  a silence in the *baseline* becomes a false positive in the output: if baseline classification was
  incomplete, a subsumption entailed by both theories can be missing from the baseline result and
  will be reported as **new** — a claim about the candidate that is simply untrue. That is a
  different error class from everything else here, and it needs its own rule rather than inheriting
  the verdict rule:

  | Condition | Required behaviour |
  |---|---|
  | **Computed over `entails-sub`**, not over `Findings.subsumptions` | see below |
  | **Either run `inconsistent`** | **delta unavailable** (A3's `Option` is `None`) — see below |
  | Baseline run not complete (`omitted` non-empty or no `fixpoint`) | **suppress the delta entirely** — emit none, do not emit a "partial" one |
  | Either run incomplete | combined `coverage.omitted` is the **union** of both runs' omissions |
  | Either run capped | combined `fixpoint_reached` is **false** |
  | Both runs complete | the delta is **exhaustive** — every new pair is present |

  > **The frozen port cannot currently express this, and that is a scheduling fact, not a detail.**
  > `TBoxInput` carries only `triples` — no baseline field, and
  > `classify` is required to be pure and stateless ([§6.8](#68-determinism-binding)), so HOWL
  > cannot hold a baseline between calls either. Every way to fake it is worse than admitting it:
  > hidden state breaks determinism and fingerprinting, returning the full candidate hierarchy
  > mislabels every subsumption as new, and returning an empty delta is a silent wrong answer.
  >
  > So **baseline-diff needs a consumer-side interface change** — either a second theory in the
  > input, or a supplied baseline classification carried with the engine fingerprint and input hash
  > that produced it (needed anyway, or the diff is against an unknown baseline). This is amendment
  > **A3** in [§8.5](#85-required-port-amendments); until it lands, **M2b ships without
  > `subsumption_delta`**, reporting the field unavailable rather than computed.

  Note the asymmetry between the two runs, which is the whole point: **baseline** completeness
  governs *soundness*, **candidate** completeness governs only *exhaustiveness*. Against a complete
  baseline, every pair the candidate derives and the baseline lacks is genuinely new, even if the
  candidate run was itself capped — the result is merely non-exhaustive, which the combined
  `fixpoint_reached: false` already says. So a partial *candidate* does not suppress the delta;
  only a partial *baseline* does. (An earlier version of this table said a pair could be labelled
  new only when both runs were complete, which contradicted its own first row and needlessly
  discarded sound results.)

  **The delta is a difference of *entailments*, not of taxonomies.** `Findings.subsumptions` is
  compressed — an unsatisfiable `C` appears as the single pair `(C, ⊥)` rather than against every
  class ([§6.2](#62-data-model)) — and differencing compressed forms is wrong in both directions.
  If the candidate newly makes `C` unsatisfiable it newly entails `C ⊑ B` for *every* `B`, yet the
  compressed delta shows one pair, breaking the exhaustiveness promise. If the baseline had `C`
  unsatisfiable and the candidate *retracts* the cause, ordinary `C ⊑ B` pairs surface in the
  candidate taxonomy and are reported **new** though the baseline entailed them all along —
  and retraction is explicitly in scope ([§11](#11-repository-layout) notwithstanding, the revision
  case is real). So the delta is
  `{ (A,B) | entails-sub_candidate(A,B) ∧ ¬entails-sub_baseline(A,B) }` over ordered pairs from the
  **union of both named-class signatures**. Quadratic, and correct; the compressed taxonomy remains a
  *serialization*.

  The union, specifically — the choice is not free. `entails-sub(A,B)` presupposes a context for `A`,
  which does not exist when `A` occurs only in the other revision, so comparing over the candidate
  signature alone makes half the pairs unqueryable and reports a newly declared `C`'s tautology
  `C ⊑ ⊤` as *new* even though the baseline entails it over the enlarged vocabulary. Take the union
  and inject inert declarations for it into **both** classifications before saturation, so every pair
  is queryable on both sides. Signature additions and removals are reported separately, as the
  vocabulary changes they are, not smuggled in as entailment changes.

  **Inconsistency breaks the diff in both directions, and completeness does not save it.** An
  inconsistent run stores an empty, *undefined* taxonomy ([§6.4](#64-completion-rules)) while
  entailing the full cross-product. So a **complete inconsistent baseline** is indistinguishable
  from a baseline that entailed nothing, and every ordinary candidate subsumption is reported *new*
  — though the baseline in fact entailed all of them. Symmetrically, a **complete inconsistent
  candidate** yields an empty delta while entailing everything, contradicting the last row's promise
  that two complete runs give an exhaustive delta. Neither case is a coverage problem, so the
  completeness rules above do not catch it; it needs its own row. Reporting *unavailable* is the
  only honest answer — which is a second reason A3 must widen the field to `Option`
  ([§8.5](#85-required-port-amendments)).

  Suppression rather than truncation is deliberate: an empty delta under non-empty combined
  `omitted` reads as inconclusive through the existing verdict rule, whereas a *partial* delta looks
  like an answer. The baseline's completeness is a precondition of the operation, not a caveat on
  its result.
- **Emitted subClassOf feeds GROWL** for downstream materialization/enrichment.
- **Every result field is canonically ordered** — sorted subsumption pairs, sorted unsatisfiable
  classes, sorted out-of-profile axiom references. Not cosmetic: the consumer content-hashes the
  report into a verdict identity ([§6.8](#68-determinism-binding)).

### 6.8 Determinism (binding)

**Byte-identical canonicalized input plus the same budget must produce an identical canonical
report.** No wall clock, no randomness, no network inside a reasoning call. This is a hard external
contract, not an internal preference: the consumer content-hashes the report into a verdict
identity, stores verdicts as immutable append-only records, and re-confirms them later
([§8.4](#84-the-moose-tboxreasoner-port)). A report that varies run-over-run does not merely look
untidy — it breaks verdict identity, and every downstream guarantee built on it.

**Where the risk actually is.** Not in the complete case: EL saturation is **confluent**, so a run
that reaches the fixpoint derives the same conclusion set regardless of the order contexts were
processed in. (`sriq` deletes redundant clauses, so its final store is not confluent in the same
sense; only its answers are. [§5.5](#55-the-sriq-calculus) S6 makes its rounds a function of sets
and argues W-independence directly, R1–R7.) Scheduling cannot change a completed answer. The exposure is entirely in the
**non-complete** runs — a `resource-limit` run stops at whatever partial state the
scheduler happened to produce, and with racing workers ([§6.6](#66-parallelism-context-based)) that
state is a function of thread timing. Two identical runs at the same budget could report different
unsatisfiable classes, or one could report `fixpoint` and the other `resource-limit`. Under
[§6.2](#62-data-model)'s discipline the second is a *different verdict*, so this is a correctness
bug, not a performance wobble.

**The fix: `iteration` is a deterministic global round, not a per-worker message count.** The driver
advances in semi-naive rounds with a barrier — every context processes the messages it held at the
start of round *n*, and messages produced during round *n* are delivered for round *n+1*. Round
count is then a function of the input alone, so `max-iterations` cuts at the same point on every
host, at any worker count. Within a round, work distribution stays free.

**How the round is parallelized** (M1 slice 5, `src/saturate.slop`; the barrier made parallel in
slice 6b):
1. **Split.** At `worker-count` W > 1 the frontier `active` is split into up to W contiguous
   shares.
2. **Join.** Each worker thread joins its share against the frozen store, writing only its own
   arena and `RoundDelta`. `round-join` is read-only over the store, and a store write in the join
   is a compile error, so workers share nothing mutable.
3. **Partition.** At the barrier the coordinator walks every delta's *keys*, gives each touched
   context one owner (round-robin, first seen), and creates any context a delta names. That
   creation is the one write to the context registry a round makes (an undeclared class used as
   an existential filler), so it happens here, serially.
4. **Commit.** One committer per owner, in parallel. Each processes its own bucket: the entries,
   drawn from every delta, for the contexts it owns. It grows those contexts' sets in its own
   arena. A fact joins the next queue only if
   it was new to the store, which is how two workers' copies of one fact become one. Nothing is
   merged first: on EL-GALEN at W = 4 the old merge-then-commit was two serial passes over every
   conclusion, 68% of the round.
5. **Collect.** The owners' queues become the next round's queues and frontier.

**Why any split gives the same result:** each delta holds only facts novel against the same frozen
Sₙ, every fact belongs to exactly one context, and every context has exactly one committer. So the
store after the barrier is the union of the deltas, each queue holds each novel fact once, and the
frontier is the touched set: exactly what one worker would have produced. Only queue *order* can
differ, and Δ is a set. So the frontier, the round count and every report are the same at every W,
capped runs included.

**Checks:**
- `make test-tsan` runs the join and the commit under ThreadSanitizer. That is evidence, not proof,
  since a race is reported only when it happens. Two deliberate breakages were each seen as races:
  giving one context two committers, and creating contexts in the committers rather than in the
  partition.
- `test-commit-dedups-across-deltas` checks that two workers' copies of a fact are committed and
  queued once, which the report alone cannot show.
- `make determinism` compares every report at W ∈ {1,2,4,8} for every cap in
  {0, 1, R/2, R−1, R, ∞}. It refuses to pass unless some cap actually cut a run short.

**Every worker thread starts, or the run aborts.** Since slop 0.4.0, `spawn` aborts the process
when `pthread_create` fails ([slop#192](https://github.com/slop-lang/slop/issues/192)); before it,
a share whose thread never started contributed no delta and nothing said so. An abort produces no
report, so it can never be read as a verdict. Worker arenas are kept small (1 MB, growing on
demand) so that `--workers 64` does not itself cause such a failure.

Consequences, stated honestly:

- **This costs throughput against pure ELK-style racing.** A barrier idles workers that finish a
  round early. That is the price of a decision-bearing cap, and it is the right trade here: the
  consumer's `max_iterations` is *decision-bearing* (it flips a verdict), so it cannot be allowed to
  depend on core count. Worker count must not appear in the engine's config hash as a way to dodge
  this — that would make verdicts non-reproducible across deployments, defeating re-validation.
- **Cancellation is inherently timing-dependent, so it never yields a report.** `cancel-ptr` is
  observed at a round boundary and produces `Fault::cancelled` — on the *error* path, carrying no
  payload ([§6.2](#62-data-model)). This is why cancellation is not a `Termination` variant: a
  cancelled partial state cannot be made reproducible, so it must be unrepresentable as a result
  rather than merely discouraged. Nothing from a cancelled run may be serialized or hashed.
- **HOWL never consults a clock.** Wall-clock timeouts belong to the host, which pulls `cancel-ptr`.
  A timeout is therefore the host's inconclusive verdict, and can never flip a pass to a fail.
- **Iteration accounting is part of the report**, so a budget-capped run is distinguishable from a
  fixpoint by the caller without inspecting internal state.
- **The budget's semantics are defined here, not left to the test.** `max-iterations = n` permits
  **`n` completed global rounds**. The fixpoint check happens at a round boundary, *before*
  consuming budget for the next round — so if the frontier empties on the final permitted round the
  result is `fixpoint`, **not** `resource-limit`: reaching the answer exactly on budget is success.
  `max-iterations = 0` performs no rounds and **always** yields `resource-limit`: the signature is
  pre-populated with `owl:Thing` and `owl:Nothing`, every signature node gets a context, and every
  context is seeded with two delta facts, so `Δ₀` is never empty and there is no reachable
  empty-frontier case at budget zero. Leaving this to "the test decides"
  lets two conforming implementations return different exit codes *and* different report hashes at
  the same budget, which [§6.8](#68-determinism-binding) forbids.

This is the constraint that most shapes [§6.5](#65-the-fixpoint-driver-shared-substrate) and
[§6.6](#66-parallelism-context-based), and it needs settling before M0 — retrofitting round
semantics onto a message-passing driver is a rewrite, not a patch.

---

## 7. Verification & contracts

HOWL keeps SLOP's Z3 weakest-precondition posture, but it is important to be precise about **what
Z3 reaches and what it does not**. The dividing line is not soundness-vs-completeness; it is
**structural vs. model-theoretic**. A WP checker reasons about program states, so it can prove that
the code implements the calculus it claims to. It cannot quantify over models, so it cannot prove
that the calculus's conclusions are *entailed* — that is what the published proofs are for. Every
row below sits on one side of that line.

| Property | How assured | Z3-reachable? |
|----------|-------------|---------------|
| **Per-rule faithfulness** — each step emits only conclusions licensed by its rule's premises, **and every licensed conclusion is emitted** | Two per-function `@property`s, `sound` and `complete` ([§6.4](#64-completion-rules)) | **Yes** — structural. **Proved** for the five loop-free rule functions (CR1, CR2, CR3, and CR4 and CR5 on an arriving edge). **Owed** for the four with a loop (CR4/CR5 on an arriving subsumer, CR7 both ways), which the prover's exact list model does not follow; empirical fixtures and the differential stand in |
| **Dispatch coverage** — the driver actually invokes every rule against every axiom, in every trigger-table direction | Driver-level obligation over the trigger table ([§6.4](#64-completion-rules)) | **Yes** — structural, but **not yet stated**: held by test (`test-indexed-dispatch-matches-reference` replays every stored fact through the premise index and the full scan) |
| **Initialization** — every context starts with an *empty* store, both seeds in its **queue**, and membership in `active` | Post-condition on the initializer ([§6.3](#63-normalization) step 4) | **Yes** — structural, but **not yet stated**: held by test (`test-context-starts-with-empty-store`) |
| **Context coverage** — every individual an axiom names gets a context, declared or not | `(forall (a (. no asserted)) (list-contains $result a))` on `signature-nodes` | **Owed** — true, but the body is loops, which the prover's exact model does not follow. Held by `@example`s on `signature-nodes` and `test-undeclared-individual-is-reasoned-over` (W3C DisjointClasses-002) |
| **No class assertion is set aside** — a typed triple over a named or anonymous class decodes to a class assertion, never `unrecognized` | `@post` on `decode-class-assertion` | **Owed** — true and loop-free, but slop reads an Option/Result payload as Int (slop-lang/slop#167), so the tag of a union inside `ok` is lost and the contract fails on a counterexample. Held by `test-anonymous-class-assertion-is-read` (W3C WebOnt-Restriction-001) |
| **Per-rule soundness** — each conclusion is *entailed* by the ontology | Faithfulness (above) **+** the calculus's published soundness proof | **No** — model-theoretic |
| **Normalization structural correctness** — fresh names are fresh; every gated-in axiom yields normal forms | Per-function contract on the rewrite | **Yes** |
| **Definitional normalization conservativity** — fresh-name introduction is a conservative extension | Published proof **+ differential testing** | **No** — model-theoretic |
| **Range-elimination preservation** — the *listed query classes* survive the rewrite, which is **not** conservative ([§6.3](#63-normalization)) | Published proof **+ differential testing** | **No** — model-theoretic |
| **ABox reduction correctness** — the direct-edge individual encoding is sound and complete | **Discharged** ([§5.3](#53-the-abox-reduction-is-sound-and-complete)): a reduction to the published EL++ calculus and its range-restriction extension, with the ABox's nominals discharged by a canonical-model argument (the published nominal completeness fails, [KKS12]), plus the steps specific to HOWL's encoding, proved there and reviewed; checked against HermiT by the ABox fixtures and `make abox-fuzz` | **No** — model-theoretic |
| **`el++` faithfulness** — each of [Krö10] Fig. 3's rules that `el++` uses is implemented exactly | Rule (13) is not a rule function: K7 replaces it with the dispatcher reading `triple` through the told role closure, and that coverage is held by the reference differential (which keeps rule (13)), not by a contract; each part of the read-through was seen to fail under a mutation, caught by that differential or a pinned entailment ([§5.4](#54-the-el-calculus), K7's gate). Every other rule: one loop-free function per rule instance (`src/rules/ksc.slop`), taking exactly the rule's premises and returning its head and whether it fires, with proved `@property`s that read as the Datalog rule: `sound` (fires only if the body matches), `complete` (fires whenever it does) and `head` (the conclusion is the rule's head over these premises' own terms). Rules (1) and (3) and Theorem 2's seed (*) always fire, so they carry `complete` and `head` only. Rules applied over stored partners go through **one** join combinator, `ksc-join`, which proves both directions through checked `@loop-invariant`s: every fact it returns is a firing instance's head for some partner in the snapshot, and every partner's firing head is returned (stated over `(list-visited ps)`, the partners visited so far, slop #247). Every contract was seen to fail under a mutation of its body: 112 mutants, 111 refuted by exactly the contract they target and one unknown, none verified. The literal Psc reference evaluator is the end-to-end check ([§5.4](#54-the-el-calculus)): the engine must answer every class of every fixture as the reference does | **Yes** — structural |
| **`el++` translation and sharing** — K0–K7: the OWL-to-SROEL(⊓,×) translation, the normal form, sharing by monotonicity, the ⊥ flag, soundness under omissions, extraction, the shared saturation for safe classes, and role inclusions read through the told closure (rule (13) is the dispatcher's `sup*`/`sub*` reads, not a rule function, so its coverage is held by the reference differential, not a per-rule contract) | [Krö10] Theorems 1–3 and Proposition 1 **+** [§5.4](#54-the-el-calculus)'s lemmas, reviewed and owner-accepted **+** the `el`/`el++` and HermiT differentials | **No** — model-theoretic |
| **`sriq` clause boundary** — [TGH21] Table 1 is expanded exactly into DL-clauses, over dense ids from content | `src/sriqclauses.slop`: one function per Table 1 form, checked row by row against Table 1 (`test-sriq-table1-rows`, with DL2 over three symbols and over a ⊤ filler, and DL4 over three neighbours, over `n = 0` and with a shared `S_{B₂}` clause). On every tracked `sriq` fixture (`make test`), every clause is a DL-clause (§2.3) in its one canonical record, every id is in range and maps back, every table is in content order, and reordered input gives the same clauses. The shape, canonical-record, range, round-trip and order checks (not the reordering) also pass on all 18 vendored documents, run by hand (`howl-test sriq-dump clauses-check`). The checks themselves reject a malformed clause, record and table (`test-sriq-clause-checks-reject`). 56 mutants: 53 seen red; the other 3 each exposed a check that another already made, now removed | **Owed** — the expansions build lists in loops, whose lengths and contents the checker does not track (as `sort-range`); the tests stand in |
| **`sriq` context order** — Sequoia's order (§5.5 S5) is implemented exactly, and is admissible | `src/sriqorder.slop`'s case table. Z3 proves [TGH21] §4.2's items 1 to 3 on a-terms, item 4 (everything else is above `true`), item 5 (a p-term is above `x` and `y`), that `x` and `y` are never compared with a constant or `f(u)`, that no a-term is above a p-term, that distinct predicates are never compared, and that `⋗` on constants is irreflexive. Every guarded post was checked for vacuity: its negation fails. The engine's ranked order (slice 9g) is proved the same way. Z3 proves that a query class ranks above nothing, that no name ranks above itself, and that a p-term of another predicate is below only a higher-ranked one. `test-sriq-ranked-order-closure` builds the least order with an independent copy of the precedence, over a universe with one query class and two fresh names, and requires the table to equal it. The ranked strictness test adds Definition 7(5), and the ranked C2 and max-flags tests check the query classes and the precedence row by row. Three mutants were all seen red: fresh names below query classes, a fresh atom over a constant ranked, and `f(x)` dropped. The first also makes the prototype disagree with the Sequoia-order reference on five fixtures. (Before slop 0.4.2, the posts of `fx-over` and `fu-over` leaked onto `aterm-gt`'s result, so item 1 and the constant-above-`x` case held only vacuously: slop-lang/slop#340, graph Lesson b9d4a569.) `test-sriq-order-closure` builds the least order containing a literal LPO and items 1 to 7, by closure over a bounded universe of Definition 2's context terms (eight constants, labels up to length 2, every `f(u)`), and requires the table to equal it pair by pair. Over the same universe the table is irreflexive, asymmetric and transitive, and meets Definition 7 (1) to (3) and Theorem 2's C2. Maximality is checked row by row, and the literal order is strict. 25 mutants, all seen red | **Partly** — the items above are proved. Transitivity, asymmetry and irreflexivity beyond constants, the multiset extension and the label walk (loops) are held by the tests |
| **`sriq` redundancy and commit** — `∈̂` is [TGH21] §2.1's, and S6's commit leaves `min(W ∪ C)` | `src/sriqsubsume.slop`. Z3 proves `in-hat` both ways through a checked `@loop-invariant` over `(list-visited ws)`, as `ksc-join`: it holds exactly when `c` is a tautology or some member subsumes it. The same way, it proves `tautology` (some head literal is `s ≈ s`, or `s ≉ t` beside `s ≈ t`; through `taut-in`), `has-eq-of`, and `holds-clause` (membership), and that Elim's `without-subsumed` keeps nothing `c` subsumes. `subsumes` (merge walks over canonical clauses) is held by rows of each case of `∈̂`, with no substitution. R1: in every one of the 720 orders of six candidates (a tautology, a subsumed and a subsuming candidate, and an insertion undone later in the same commit), the commit leaves `min(W ∪ C)` as its definition computes it, and adds exactly the new members. R2: whatever is `∈̂` before the commit is `∈̂` after it, though its subsumers are deleted. 15 mutants, all seen red. Contract mutants: 4, each refuted by exactly the contract it targets | **Partly** — `in-hat` and `tautology` are proved relative to `subsumes`; that and the commit are held by the tests |
| **`sriq` single-context rules** — [TGH21] Table 2's Core, Hyper, Ineq and Factor are implemented exactly | `src/rules/sriq.slop`: one loop-free function per rule instance over premise views (`select` gives a clause's body Γ, the selected literal L, the rest of its head Δ, and whether `Δ ⊁ L`), returning the conclusion's parts and whether it fires. Z3 proves `sound` and `complete` for Ineq and Factor, each stating the rule's side conditions, and for Hyper's step (one body atom against one premise) relative to `atom-matches`, which decides whether the premise's literal is the atom under σ; `head` for Ineq; and `complete` for Core, which takes each atom of `core_v` from its caller. Hyper's fold over the body atoms (`hyper-join`) keeps the step's verdict (`hyper-finish`) and only firing steps (`extend-one`), both proved; that it reaches every choice of premises is held by rows: O1's (16) to (21) under HOWL's order, each from its premises and ontology clause, a premise's body carried, a literal that is not maximal, DL4 with a repeated neighbour (it fires, and ∈̂ (i) drops the conclusion), Example 1's root Hypers (117) and (118) (`x` bound to `o`, `z₁` to `y`), a bodiless clause on a given constant (E4), `f(x)` at the root as `f(u)`, and `S(x, x)` on one constant twice. Ineq fires on a `t ≉ t` that is not maximal. Z3 also proves the helpers' contracts:
- `select`'s `@pre` (the index is in the head) and that its view keeps the body;
- `hyper-start` fires and binds x exactly when asked;
- `apply-term` maps x to σ(x) and leaves y, a constant and `f(u)` alone;
- a match in `atom-matches` agrees on form and predicate, and is of an atom;
- `holds-lit` is membership, `without-lit` drops every copy, and `other-side` is a side of its literal.

Z3 also proves that `apply-lit`, `with-arg`, `replace-at` and `replace-all` keep the literal's form, through the form each literal constructor posts (`types.slop`'s `atom1`, `atom2`, `eq-lit`, `neq-lit`). The constructors post the form alone: posts on every field left Z3 timing out on the rule contracts' counterexamples. Each rule also carries a firing and a non-firing `@example` from the paper, as the el++ rules do (`make example`). Factor is [TGH21] §3.1's example (whose order needs `f(x) ≻ g(x)`), and each side condition failing alone stops it. 37 mutants: 36 seen red; the other exposed a dead branch, now removed. Every contract was seen to go unverified under a mutation of its body: 16 mutants for the rules, each refuted by exactly the contract it targets, and 19 for the helpers and constructors, each refuted by its target or (`select`'s view) unknown, not verified | **Partly** — the per-instance functions are proved. The fold, the matching (`atom-matches`, `bind-atom`), what `apply-lit` builds beyond its form, and the heads of Hyper, Factor and Core (lists built by pushes) are held by the tests |
| **`sriq` Eq, Join, Nom and Λ** — the rest of [TGH21] Table 2 is implemented exactly, and Λ is Algorithm 1 step A4's | `src/rules/sriq.slop`, loop-free per rule instance as above. A position is an argument or side and whether it is the x or u under f (`subterm-at`, `replace-at`, `replace-all`). Z3 proves `sound` and `complete` for Eq, Join and Nom, each stating the rule's side conditions: Eq's both maximal, `t₁ ⊁ s₁`, `t₂ ⊁ s₂`, `s₂|p = s₁`, not `x ≈ y` or `y ≈ u`, and the x rule; Join's maximal ground atom or `u₁ ≈ u₂`; Nom's `B₁(o_ρ)` and `S_{B₂}(o_ρ, x)`, `|ρ| < Λ`, and the children (`kids-ok`). Nom's DL4 clause enters as its ids (`B₁`, `S_{B₂}`, n), as Hyper's ontology clause does: that it is one of O's is the caller's. For `depth-limit`, over the inputs a run supplies (atom counts, ω held at 2⁶², ω_D at least 1), that an exponent of 62 or more gives 2⁶². Also proved:
- `eq-rule`'s `@pre` (`k1` and the position's argument are 1 or 2);
- `nom-rule`'s (`Λ ≥ 0`);
- `body-at`'s (the index is in the body), and that its view keeps the head;
- `other-arg` and `arg-term` pick a side;
- `replace-const` rewrites the constant itself;
- a `kids-ok` that passes has exactly n children (that they are the right ones is held by the rows);
- `nom-head` builds only equalities, through a loop invariant. Rows: Eq as O1's (22), Example 1's (96) and Example 2's (149), the root rewriting a constant everywhere (under f too) where elsewhere it rewrites at p, and each exclusion alone; Join completing Example 1's (112) after r-Pred has carried (118)'s ground atoms (E3), and on `u₁ ≈ u₂`, and its refusals; Nom as Example 2's (150), with (131)'s ⊤ named by S2's fresh class A (the root's `⊤ → A(o)` carried in by r-Pred) and its `S₂` by the fresh sub-role `S_{B₂}` (`S_{B₂}(o, x)` derived from (149) by Hyper), with n = 1 and 2, depth against Λ, and each wrong child, class, role, constant or argument; Λ's exact and held values, just below and at the cap. 42 mutants, all seen red (five after filling the test gaps they exposed). Every contract was seen to go unverified under a mutation of its body: 17 mutants for the rules, each refuted by exactly the contract it targets, and 6 for the helpers, each refuted by its target or (`body-at`'s view) unknown, not verified | **Partly** — the rule functions are proved. Positions and replacement beyond the form, which children `kids-ok` accepts, `nom-head`'s literals beyond their form, and `depth-limit`'s exact branch (a shift, which the checker does not interpret) are held by the tests |
| **`sriq` context structure, triggers and strategies** — [TGH21] Definitions 3 to 5 are stored exactly, over the structure's own constants and O's predicates (§5.5 S3), and Λ is the value G1 fixes | `src/sriqctx.slop`. Z3 proves:
- each trigger test accepts only its definition's shapes: `in-su` only atoms and `u₁ ≈ u₂`, with an equality only between constants; `in-pr`, `in-sur` and `in-prr` never an inequality; and `in-prr` holds wherever `in-sur` does;
- `strat-choice`: trivial chooses ∅ and eager K₁, and a cautious `{B(x)}` has `B(x) ∈ K₁` with `B` the sole atom `B(f(x))` of `f`, so `core ⊆ K₁` holds of every choice. `core-of` returns K₁ itself for eager;
- `ctx-by-core` never returns `v_r`;
- τSu and τPr are non-negative; ω is 1 under trivial and `|Σ_A^O|` under cautious; `pow2-sat` holds at 2⁶²; and ω_D is the query classes plus 2;
- `has-lit` is membership, through a loop invariant;
- `stored-lambda` (`src/rules/sriq.slop`) is at least 10,001, and equals `depth-limit` from 10,001 up.

Rows: Definition 4 item by item on [TGH21] Figure 1's O1, on DL6's `S(x, x)` and on Table 1's DL4 (`test-sriq-triggers-rows`); on every fixture, each body atom's triggers are in Su and Pr; Definition 5 on O1's Figures 2 and 3 (eager K₁, cautious `{B(x)}`, trivial ∅, and cautious falling back to ∅ without the atom); ω, ω_D and the stored Λ; A1–A2's structure; and Definitions 2 and 3 on one clause of each kind. 24 test mutants: 22 seen red. One exposed redundant code in `side-x`, now removed. The other (`ctx-by-core` considering id 0) changes nothing a test can see, since id 0 is always `v_r`, and `ctx-by-core`'s contract refutes it. 21 contract mutants, each refuted by exactly the contract it targets. Every guarded post's negated twin fails | **Partly** — the flags' read-off, `ctx-clause-ok`'s shape table, and that `core-of`'s ∅ and `{B(x)}` have no and one member are held by the rows |
| **`sriq` multi-context rules** — [TGH21] Table 3's Succ, Pred, r-Succ and r-Pred are implemented exactly, as pinned in §5.5 S3, with E3 and E5 | `src/rules/sriq.slop`, loop-free per rule instance over premise views, as Table 2's rules are. σ (`csub-term`, `csub-lit`) replaces x and y and keeps every other term. Z3 proves:
- `succ-step`: `sound` and `complete` (it fires exactly when its premise's atom is maximal, contains the successor term, and no f-edge's target covers K₂), and `head` (its core is the strategy's choice for K₁);
- `rsucc-rule`: `sound`, `complete` and `head` (in a context other than `v_r`, a maximal `Aσ` with `A ∈ Suʳ(O)` containing `u`, no `y`, and not held);
- `pred-step` (`sound`, `complete`: the slot's edge exists and the side premise's selected literal is a maximal `Cᵢσ`), `pred-start`, `pred-finish` and `rpred-finish` (they fire exactly when every step did and the heads pass), and `pred-extend-one` keeps only firing states;
- `pred-heads-ok` and `rpred-heads-ok` are their conditions over every `Lᵢ` (E5 for r-Pred), `covers` is "each `A′ ∈ K₂` is in the core or `A′ → A′ ∈̂ S_w`", and `unit-held` is that `∈̂` (each through a loop invariant);
- `succ-pre` gives an atom when it gives one, and `rsucc-lit` keeps the form.

Owed, with the rows that stand in:
- `k-sets`, a fold over the clauses, held by `test-sriq-succ-rows` and, in 8c, by a forward computation over every final context;
- `pred-join`'s fold, as `hyper-join`'s;
- the conclusions' assembly: `succ-step`'s added atoms (K₂ outside the core), and the body and head that `pred-step`, `pred-finish` and `rpred-finish` build. The contracts fix when each rule fires and which core it chooses, and the rows fix what it concludes;
- that `succ-pre` inverts σ exactly, which `test-sriq-succ-pre-inverts` checks over every Su(O) shape at and away from the root (the constructors post only their form, so the checker does not see a rebuilt ground literal come back). Rows: Succ on O1's Figures 2 and 3 (K₁ and K₂, each strategy's core and adds (31), (39)–(40), (43), covered targets, a ground atom, the root's `f(u)`); r-Succ on Example 1's (114)–(116), one instance per constant; Pred on O1's (24) and (27), Example 1's (113), Example 2's (147), and into `v_r` for `u = a` but not `b` (E4, with the core as a side premise); r-Pred on Example 1's (118) carrying its ground atoms (E3), with no `Cᵢ`, and E5's refusal. 29 test mutants, all seen red, eight of them only after filling the test gaps they exposed: a non-maximal image, a non-unit clause in K₁, another constant's `f(u)` at the root, Succ on an equality, a non-maximal side premise, a slot outside Suʳ(O) that v could meet, two candidates for one slot, and a ground `f(u)` given to `succ-pre`. 27 contract mutants, each refuted by exactly the contract it targets. Every guarded post's negated twin fails | **Partly** — `k-sets`, `pred-join`'s fold, the conclusions' assembly and `succ-pre`'s exact inversion are held by the rows |
| **`sriq` faithfulness** — each of [TGH21] Tables 2 and 3's rules is implemented exactly | One function per rule instance (`src/rules/sriq.slop`: Table 2's and Table 3's rules, in the rows above), with `sound` and `complete` properties against the rule's line, and `head` where the checker follows the conclusion; Hyper and Pred split into a loop-free step and one join combinator. Slice 7's tally, over the five rows above: 175 test mutants, 171 seen red and four that each exposed redundant code, now removed; 62 contract mutants, each refuted by exactly the contract it targets or, in two cases, unknown (not verified). Every guarded post was checked for vacuity: its negation fails to verify, and so does each form post's. The literal reference evaluator (`src/sriqref.slop`, §5.5) is built. On every fixture, and on [TGH21]'s O1, O3 and O4, its trivial, eager and cautious runs agree wherever each completes (trivial can end n/a when Nom recurses), and HermiT agrees with it on every fixture. Its own 14 test mutants: 11 seen red, four of them only after filling the test gaps they exposed (root Hyper on a bodiless clause with `x`, for every constant; the fuel's count; Nom on a body like DL4's with another head). Three change no answer the tests can see: the root's `⟨v_r, w, u⟩` edges, which no rule reads; contexts numbered in discovery order; and r-Succ skipping a unary ground atom, whose answers reach the root another way in every row so far. 8d's HermiT leg runs the root on ABox fixtures. The prototype of S6's rounds (`src/sriqsat.slop`, slice 9) matches it: on every fixture and on O1, O3 and O4 under all three strategies, it gives the same answers, stops as it does, and passes its checks; it does so again with Δ permuted (R6), and its answers are monotone in the cap (R7). `make diff-elim` checks the same on every fixture. Its 18 test mutants: 16 seen red, three of them only through the work pin (an instance run twice; Succ's K₂ clauses as premises; a new context's Core at create), and one (r-Pred's side anchor) only after a row was built for it. Two survive: Pred into `v_r` anchored on a new constant alone, and r-Pred anchored on a new u-edge alone. Each fires only for an instance whose one new premise is that constant or edge: a slotless main clause whose head depends on u (the constant a Nom child, reusing an existing root f-edge), or a u-edge that r-Succ creates the round after the side premise that asked for it, when the root clause is older still. Both are reachable in the calculus, and the prototype runs them. No row reaches either, because in every row a ground fact about u gives each context its u-edge early, and neither has been shown to change an answer. Slice 9d's shared ground view and engine filters are checked the same way, and the prototype's fixpoint is checked through M (its view materialised). The K-set index is diffed against `k-sets` on every context and trigger. Three rows (the view's Eq, Join and units rows) reach the view's paths. 9d's 33 test mutants: 18 seen red, three of them only after a row was built or extended for them. 15 survive, none changing an answer or M's saturation. In five, every row also reaches the dropped instance's conclusion another way: G's equality into a context literal (old or new) and Eq inside an `f(u)` term are matched by r-Succ and r-Pred's round trip through the root, and G's premise into a context's carried ground atom by the root's own Join. Five change only the work done (storing copies: r-Pred from G, the commit's filter, DL10 in a new context; rerunning G as new). Four change only whether a step is printed: reading hidden members, hiding fewer, keeping held atoms in K₂, and an `A → A` for a member hidden everywhere. One is equivalent: a new context's r-Pred over old root clauses, since every root clause with no `Cᵢ` outside G mentions an `f(u)`. Slice 9e's indexed Hyper is diffed against the reference's `hyper-with` on every context of every finished run; a root row (three individuals, ∃S.B ⊑ C) reaches the grouping by `σ(x)`. 9e's 11 test mutants: 7 seen red. Four survive. Dropping `x-fits` before the step is equivalent (`hyper-step` refuses the same premises). Counting the choices cap over the whole product changes only capped runs. Nom over `Δ_v` alone when constants are new is the same gap as 9a's survivors, since no row has an instance whose only new premise is a constant. Keeping only the first DL4 clause shows no row has two DL4 clauses that both fire. The parallel engine (slice 10) must match it too | **Partly** — the prototype matches the reference; the parallel engine is to come |
| **`sriq` translation, elimination and rounds** — S0–S7: the OWL-to-SROIQ translation and role collapse, chain elimination, the normal form, the calculus with its errata and Nom, query read-off, the fixed strategy and order, the round model R1–R7, soundness under omissions and caps; and the data lemma | [Sim12] Theorem 3, [TGH21] Theorems 1, 2 and 5, Corollary 1 **+** [§5.5](#55-the-sriq-calculus)'s lemmas, reviewed and owner-accepted **+** the HermiT differential and, for TBoxes, a Sequoia one | **No** — model-theoretic |
| **Termination** — the saturation halts | `el`: EL saturates over a *finite* domain (name×name, role×pair), fixed once normalization has introduced all fresh names; expressible as a monotone-growth-toward-a-finite-cap loop invariant. `sriq`: finitely many contexts (admissible strategy), terms, and constants below Λ ([§5.5](#55-the-sriq-calculus) R5; [TGH21] Theorem 5) | **Yes** for `el`; **No** for `sriq`, whose bound is a counting argument over the clause universe |
| **Global completeness** — the rule set derives *every* entailed subsumption | Published calculus proof (CEL/ELK for `el`; [Krö10] for `el++`; [Sim12] then [TGH21] for `sriq`) **+ differential testing** against ELK/HermiT | **No** — meta-theoretic, not per-function |

So Z3 buys exactly one thing, and it is worth having: **the implementation cannot drift from the
calculus without a contract failing.** HOWL does **not** make that claim yet. Today it holds rule by
rule for the five loop-free rules only; the four loop rules, dispatch coverage and initialization
are held by tests, which is evidence but not the claim. The claim needs all three structural obligations — both
directions of each rule contract, dispatch coverage, **and initialization**. Drop any one and a
disabled engine passes verification: with only the soundness direction, rules returning the empty
list satisfy everything while deriving nothing; without the initialization obligation, seeds written
to the store leave `active` empty, the driver reports `fixpoint` before firing a rule, and every
per-rule contract remains true while dispatch coverage holds vacuously
([§5.2](#52-the-exact-v0-language)). The bootstrap test ([§10](#10-testing-strategy)) catches that
empirically, but a test is not what licenses the contract claim. Both soundness and completeness of the calculus itself rest
on **implementing a calculus that is proven correct** and **validating it against a reference
reasoner**. Do not overclaim "verified sound" any more than "verified complete" — the honest phrase
is *verified faithful to a proven calculus*.

Two consequences worth keeping in view:

- The faithfulness contracts are what license the [§6.2](#62-data-model) claim that partial results
  are still sound. If a rule can emit an unlicensed conclusion, a truncated run is not merely
  incomplete but wrong, and [§6.2](#62-data-model)'s verdict rule stops meaning anything.
- Termination being Z3-reachable does **not** make `max-iterations` redundant. The proof covers the
  calculus; the cap covers bugs, pathological inputs, and `sriq`, whose bounds are astronomical. That
  is precisely why the cap needs a result status rather than a silent exit.

---

## 8. Relationship to GROWL

### 8.1 Shared vs. new

| Shared substrate (reuse) | HOWL-only (new) |
|---|---|
| Turtle parse/serialize (`slop-rdf`) | Concept/Role expression ADTs |
| `Term` / `IRI` / blank-node interning | RDF/OWL → axiom structural mapping |
| Arena utilities | Normalization to normal form; the triple store decode reads (`termstore.slop`: term ids by content, an SPO index and an `rdf:type` index — HOWL's own since M1 slice 6b, replacing slop-rdf's four-index `IndexedGraph`) |
| The fixpoint **control skeleton** (`engine-run` → `saturate`) | `S(C)` / `R(r)` saturation state |
| Worker pool / channels / `ReasonerConfig` fields | The completion rules (calculus) |
| Vocab constants; CLI/config plumbing | Classification output, reduction, justifications |

### 8.2 Composition — via RDF, never shared state

```mermaid
flowchart TB
  O["ontology"] --> H["HOWL: classify"]
  H --> S["inferred subClassOf<br/>(Turtle)"]
  O --> G["GROWL: materialize / enrich"]
  S --> G
  G --> R["output graph"]
  H <-. "agreement stage:<br/>cross-checked on the EL ∩ RL overlap<br/>(disagreement = engine fault)" .-> G
```

The two engines never touch each other's memory. This keeps GROWL stable and production-safe while
HOWL evolves, and lets either run standalone.

### 8.3 Do not pre-refactor GROWL

Leaving GROWL untouched is deliberate. The first move *when HOWL work starts* is to lift the shared
substrate into a common library — not to copy-paste, and not to speculatively refactor GROWL now.

### 8.4 The MOOSE `TBoxReasoner` port

HOWL's first real consumer is MOOSE's Living Ontology, and the integration surface is already
specified and frozen on that side: HOWL is the unbuilt EL engine behind the `TBoxReasoner` port,
replacing an honest bounded stub as the TBox stage of a lockstep validation pipeline. **The port,
not the CLI, is the deliverable.** Design against it:

```rust
trait TBoxReasoner {
    fn profile(&self) -> TBoxProfile;                 // register honestly — see below
    fn fingerprint(&self) -> EngineFingerprint;       // name + version + config hash
    fn classify(&self, input: &TBoxInput, budget: &ReasonerBudget)
        -> Result<TBoxReport, ReasonerFault>;
}
struct TBoxReport {
    consistent: bool,
    unsatisfiable_classes: Vec<String>,     // sorted — canonical for hashing
    subsumption_delta: Vec<(String, String)>, // NEW subsumptions vs baseline
    out_of_profile_axioms: Vec<AxiomRef>,   // MUST be enumerated, never dropped
    fixpoint_reached: bool,
}
```

**The mapping is field-for-field, and that is not a coincidence.** The port models coverage and
termination as *independent* fields, which is what forced [§6.2](#62-data-model)'s `Outcome` onto
separate axes — an earlier draft here collapsed them into one status union and could not express a
run that was both out-of-profile *and* budget-capped:

| `Outcome` ([§6.2](#62-data-model)) | `TBoxReport` |
|---|---|
| `coverage.omitted` — **all three** `Omission` kinds | `out_of_profile_axioms`, sorted; the two non-axiom kinds via the reserved synthetic forms ([§6.2](#62-data-model)) |
| `termination = fixpoint` | `fixpoint_reached: true` |
| `termination = resource-limit` | `fixpoint_reached: false` |
| `Fault::cancelled` | never reaches the port as a report — the host's watchdog owns this and yields a host-side inconclusive ([§6.8](#68-determinism-binding)) |
| `findings.inconsistent` | `consistent: !inconsistent` — see below |
| `findings.unsatisfiable` | `unsatisfiable_classes`, sorted |
| `entails-sub_candidate \ entails-sub_baseline` over the **union** of both named-class signatures | `subsumption_delta` — **suppressed unless the baseline run was complete**, unavailable if either run is inconsistent; combined coverage/fixpoint are the union/conjunction of both runs ([§6.7](#67-output--classification)). **`findings.subsumptions` is never an input to the diff** — it is bottom-compressed, and differencing it produces exactly the two errors §6.7 warns about |
| `findings.imports-seen` | *(not carried)* — diagnostics only; the completeness effect already travelled via `omitted` |

**Row 1 is how import completeness reaches the consumer, and it has to be row 1 rather than a new
field.** The port is frozen, so an `imports_seen` field cannot be added — and the previous draft's
"HOWL reports imports, the caller checks them" was therefore not a mechanism at all: nothing carried
the obligation across the boundary, so `howl validate root.ttl` would still exit `0` on an ontology
with an unresolved import. Routing `unresolved-import` through `coverage.omitted` fixes that using
machinery already present: a non-empty `out_of_profile_axioms` is the consumer's existing trigger for
`Inconclusive`, which is exactly the right disposition. The `AxiomRef` is an opaque description on
the consumer's side, so it carries text naming the unresolved import — the *cause label* says
out-of-profile where "unresolved import" would be more precise, and that is the honest cost of a
frozen interface. **A safety property must ride on a field the consumer already has to read.**

**`consistent` means "no contradiction was derived" — it is not a verdict.** The port's `bool` has no
third state, so define it total and unambiguous:

```
consistent = !findings.inconsistent
```

Note this is `!inconsistent`, **not** `!incoherent` ([§6.2](#62-data-model)): the port carries
unsatisfiable classes in their own field, and the consumer's TBox stage fails on *either* an
inconsistency or a new unsatisfiable class. So the two fields must be read together — `consistent:
true` with a non-empty `unsatisfiable_classes` is a valid consistent-but-incoherent report from HOWL and a
failing condition for the consumer — not a "coherent" result in the [§6.2](#62-data-model) sense,
which requires both. `howl validate` collapses the same pair into exit `1`
([§9](#9-cli--interface-sketch)); the port keeps them separate because its consumer distinguishes
them downstream.

On a run with incomplete coverage or no fixpoint, `consistent: true` therefore means *nothing was
found*, **not** *nothing exists*. The precedence is exactly this, and the order matters:

```
if !consistent || !unsatisfiable_classes.is_empty() { Fail }          // findings win
else if !out_of_profile_axioms.is_empty() || !fixpoint_reached { Inconclusive }
else { Pass }
```

**Findings are tested first.** An earlier draft said to apply coverage and fixpoint "first" and read
`consistent` only once both cleared — which implements an early `Inconclusive` that *discards a
definitive finding*, the precise inversion [§6.2](#62-data-model)'s verdict rule forbids. The
disjunction in line 1 is also load-bearing: `consistent` alone is `!inconsistent`, so a
consistent-but-incoherent report has `consistent: true` and must still Fail on the second half. This is [§6.2](#62-data-model)'s
verdict rule expressed through a two-valued field: `consistent: false` is definitive in every case
(monotonicity), while `consistent: true` is definitive only when coverage and termination are clean.
The asymmetry is not in the field, it is in what the field can license.

The port's fault precedence and [§9](#9-cli--interface-sketch)'s exit codes are both
[§6.2](#62-data-model)'s verdict table in a different dialect. Neither restates it; both cite it.

Five things the port constrains that are easy to get wrong:

- **Out-of-profile is a report, not a refusal — so the port always consumes non-strict mode.** HOWL
  must saturate the in-profile subset and still report any `⊥ ∈ S(C)` it derived, because the
  consumer's fault precedence is *a detected inconsistency Fails even alongside out-of-profile
  axioms*: a monotone finding beats incomplete coverage. This is exactly what
  [§6.2](#62-data-model)'s "partial results are sound, absence means nothing" licenses.
  [§5.1](#51-profiles-are-selectable)'s `--strict` is a CLI affordance, never the library default.
- **`profile()` must not overclaim.** Registering v0 as `ElPlusPlus` while implementing
  [§5.2](#52-the-exact-v0-language) would be [§3.2](#32-terminology-discipline)'s error committed in
  code, in a system whose entire posture is anti-overclaim. Register as
  `BoundedDl(ProfileDecl { name: "howl-el-v0/ELH⊥R+ …" })` and reserve `ElPlusPlus` for an engine
  that is actually complete for EL++. The registration follows the rung the port configures — `el`
  by default ([§5.1](#51-profiles-are-selectable)). **No rung registers as `ElPlusPlus`:** EL++
  includes concrete domains, which `el++` omits, so `el++` registers as
  `BoundedDl(ProfileDecl { name: "howl-el++/SROEL(⊓,×) object fragment, no datatypes or keys" })`
  ([§5.4](#54-the-el-calculus)), and `sriq` registers as
  `BoundedDl(ProfileDecl { name: "howl-sriq/SRIQ object fragment with ABox, no nominals, datatypes or keys" })`
  ([§5.5](#55-the-sriq-calculus)).
- **The fingerprint is hashed into every verdict**, so it must cover name, version, profile, *and
  rule-set version* — it is what marks which stored verdicts need re-validation when the engine
  changes. Worker count must not appear in it ([§6.8](#68-determinism-binding)).
- **Input is a flat, copied triple buffer — never a store handle**, and reasoning must be pure over
  it. HOWL's parse→classify→report shape already fits; the FFI just needs to accept an in-memory
  buffer rather than a path.
- **The caller attests the import closure, and HOWL checks the attestation.** Since HOWL is
  network-free ([§6.8](#68-determinism-binding)) it *cannot* resolve `owl:imports`, so the buffer
  must be the complete import closure — an ontology plus everything it transitively imports, merged
  by the caller. An unresolved import means missing axioms, missing axioms mean missed incoherence,
  and a reasoner that shrugged would report `fixpoint` with empty `omitted` over a fragment of the
  intended theory: the false pass everything else here exists to prevent, arriving through the front
  door.

  So the input must carry an explicit **closure attestation** alongside the triples — the set of
  import IRIs the caller resolved and merged. **The frozen `TBoxInput` has no such field** — it is
  `{ triples: Vec<Triple> }` and nothing else — so what follows describes a *required amendment*,
  not the interface as it stands today. See [§8.5](#85-required-port-amendments).

  ```rust
  struct TBoxInput {
      triples: Vec<Triple>,
      imports_resolved: Vec<String>,   // AMENDMENT (A2) — sorted; what the caller merged
  }
  ```

  Once that lands, HOWL's header pre-pass ([§6.3](#63-normalization) step 0) computes
  `declared_imports \ imports_resolved` and puts each shortfall into `coverage.omitted` as
  `unresolved-import`. So the run is *structurally* incomplete and the existing verdict rule does
  the rest — no consumer has to remember to check anything.

  **Be precise about what this catches: forgetting, not lying.** Once documents are flattened into
  one triple buffer, nothing ties an import IRI to any content, so a caller that lists an IRI in
  `imports_resolved` while supplying none of its triples passes silently — and a missing imported
  disjointness then yields empty omissions, a fixpoint, and a false *coherent*. The attestation is
  therefore a **trust boundary**, not a proof: it converts a silent omission into a structural one,
  and it takes the caller's word for the rest. Saying "falsifiable" without that qualifier, as an
  earlier draft did, overstates it.
  
  The hardening path, if the trust is ever misplaced: pass a **per-document manifest** — document
  IRI, canonical content hash, triple count — and have HOWL check the transitive header graph and
  the per-document hashes before flattening. That is a port change, so it is deferred with the other
  two rather than half-implemented here.

**Probe queries are HOWL's side of A4** ([§8.5](#85-required-port-amendments)), on the C API, the
crate and the CLI (`--probe FILE`, `--ask-unsat C`, `--ask-sub A B`). A caller adds *probe
documents*, which define classes for the purpose (`:P rdfs:subClassOf ∃p.⊤` asks whether `p` can
have a value), and *queries*: is `C` unsatisfiable, is `A ⊑ B`, for named classes.

- **A second classification answers them.** Its input is the input, then the probe documents (one
  more document, standardized apart), then `C rdf:type owl:Class` for every class a query names, so
  a probe class never becomes a `missing-declaration`. Any other class a probe document
  introduces needs its own declaration, as in any document. It runs under the same options and
  cancellation, never strict. The main run is untouched: its report, verdict, omissions, rounds and
  termination are byte-identical to a run without probes. The rejected alternative, probe classes
  filtered out of one run, still lets them change the main run's rounds, its termination at the
  cap, its coverage and `auto`'s choice of profile.
- **Answers are three-valued, and both queries ask for an entailment.** `yes`: the probe run
  entails the inclusion (`entails-sub`, [§6.4](#64-completion-rules); unsatisfiable is
  `C ⊑ owl:Nothing`). That is sound whatever its coverage or budget, because adding back what it
  left out only adds conclusions. `no`: it does not, and the probe run was complete (no omission,
  fixpoint) — the condition `coherent` needs. `unknown`: anything else, including a class with no
  context or answer. `owl:Nothing ⊑ B`, `A ⊑ owl:Thing` and `A ⊑ A` are `yes` in every ontology.
- **An inconsistent probe run** entails every inclusion, so every answer is `yes`, and the run says
  it was inconsistent so the caller can tell a vacuous `yes` from a real one.
- **Answers are input-determined** ([§6.8](#68-determinism-binding)): each query once, in
  canonical order — unsatisfiability before subsumption, then by class, then by superclass.
- **Probe lines follow the report, and only when a query was asked:** `probes N`,
  `probe-inconsistent`, `probe-omitted N` with a `probe-omission` line each, then
  `probe unsatisfiable C yes|no|unknown` or `probe subsumed A B …` per query. A run that asks
  nothing prints exactly the report it printed before probes existed.
- **A probe run that faults takes the run with it:** cancelled is cancelled, and an input error in
  a probe document is the caller's, named as the probe run's. A query naming an empty IRI, or a
  probe document that does not parse, refuses the input as a bad document does.
- **The answer run asks without classifying first** (`howl_run_answer`, `Reasoner::answer`,
  `howl ask`). It is the probe run alone, with no main run before it: one classification, of the
  queries' module, instead of two of the whole input. When the module's run falls short in a way
  the whole input's might not, it classifies the whole input too (below) (Requirement e99fc9a2).
  - **It keeps every `yes` and `no` the two-run mode gives**, for the same input and options
    (Constraint 3e0a1e72, amending 499c3842). It runs the same probe input, over its module for the queries (below),
    so where the two-run mode is held back by an omission outside the module, it can answer `yes`
    or `no` instead of `unknown`. The tests hold the two modes to that on every class pair of the
    fixtures under el, el++ and sriq, and on the probe scenarios: an omission, a cap of 0 and an
    inconsistent run.
  - **It has no main outcome, so no report.**
    - Its verdict is `inconclusive`, and its findings, omissions and rounds are empty or 0.
    - Its probe accessors answer as the two-run mode's do.
    - Its profile is the one the run that answered ran. Under `auto` that is chosen for the
      module, or, on the fallback, for the whole input with its probe documents.
    - `howl_run_ok` is true. It reads "the run has a result", and an answer run's result is its
      answers.
  - **Its lines are `profile P`, then the probe lines.** With nothing asked, nothing runs: the lines
    are `probes 0`, `probe-inconsistent false` and `probe-omitted 0`, and the profile is never
    read. A fault is the run's own, with no `probe run:` prefix.
  - **`howl ask` exits 0 when it answered, whatever the answers.** A `no` is not a failure and a
    `yes` is not a pass. It exits 2 when cancelled and 3 when it could not run. It refuses a run
    that asks nothing, and refuses `--report`, `--strict` and `--timings`, since none applies to it.

**The answer run classifies a module, not the whole input** (Requirement e99fc9a2; Track P, P2).
With queries naming the classes Σ₀, the answer run classifies M, the **syntactic ⊥-locality
module** of O for Σ₀ [CGHKS08]. O is the probe run's input: the input, the probe documents and the
query declarations. The two-run mode is unchanged.
- **Why.** When HOWL can read every axiom of M, M entails exactly what O entails over the symbols
  that matter, and is consistent exactly when O is (L2 below). When it cannot, M's run is
  incomplete (L3) and answers no `no`. That run still answers when every axiom it omits is one O's
  run would omit too (L5); otherwise the answer run falls back to O. So a complete run on M answers
  `no` soundly for O, even when O has omissions outside M. M is usually far smaller than O. `auto` gates M, not O, so a module inside
  `el` runs under `el`.
- **Locality.** S is a set of IRIs (classes, properties and individuals alike: a punned IRI is in S
  once). A role R, or its inverse, is *outside* S when its property IRI is not in S. A fresh role
  or name never counts as outside, and nor does any IRI in OWL's namespace: `owl:Thing` is the
  whole domain and `owl:topObjectProperty` relates every pair in every interpretation, so neither
  can be emptied (`owl:Nothing` and the bottom property are empty anyway). Two sets of concepts are defined by simultaneous induction:
  Con⊥(S), whose members are empty, and Con⊤(S), whose members are everything, in every
  interpretation that leaves the symbols outside S empty (L0).
  - **Con⊥(S):**
    - `owl:Nothing`;
    - a class not in S;
    - `ObjectOneOf()` with no member;
    - a conjunction with a conjunct in Con⊥;
    - a disjunction whose disjuncts are all in Con⊥;
    - `¬C` with C in Con⊤;
    - `∃R.C` with R outside S or C in Con⊥;
    - `∃R.{a}` and `∃R.Self` with R outside S;
    - `≥n R` and `=n R` with n ≥ 1 and R outside S;
    - `≥n R.C` and `=n R.C` with n ≥ 1 and R outside S or C in Con⊥.
  - **Con⊤(S):**
    - `owl:Thing`;
    - a conjunction whose conjuncts are all in Con⊤;
    - a disjunction with a disjunct in Con⊤;
    - `¬C` with C in Con⊥;
    - `∀R.C` with R outside S or C in Con⊤;
    - `≥0 R` and `≥0 R.C`;
    - `≤n R` and `=0 R` with R outside S;
    - `≤n R.C` and `=0 R.C` with R outside S or C in Con⊥.
  - **Neither:** a data range or an undecodable class expression (`rc-data`, `rc-anon`) is in
    neither set, and nor is anything not listed.

  An axiom is **local** for S when:

  | Axiom | Local for S when |
  |---|---|
  | `C ⊑ D` | C ∈ Con⊥ or D ∈ Con⊤ |
  | `≡(C₁…Cₙ)` | all Cᵢ ∈ Con⊥, or all ∈ Con⊤ |
  | `Disjoint(C₁…Cₙ)` | all but at most one Cᵢ ∈ Con⊥ |
  | `DisjointUnion(A, C₁…Cₙ)` | A ∉ S and every Cᵢ ∈ Con⊥ |
  | `R ⊑ S′`; `Trans(R)`; `Func`, `InvFunc`, `Sym`, `Asym`, `Irr(R)` | R outside S |
  | `R₁∘…∘Rₙ ⊑ S′` | some Rᵢ outside S |
  | `≡(R₁…Rₙ)`; `R ≡ S′⁻` | every role outside S |
  | `Disjoint(R₁…Rₙ)` | all but at most one outside S |
  | `Domain(R, C)`, `Range(R, C)` | R outside S, or C ∈ Con⊤ |
  | `C(a)` | C ∈ Con⊤ |
  | `¬R(a, b)` | R outside S |
  | `Same(a…)`, `Different(a…)` | it names at most one individual |
  | declarations | always |

  Never local: `R(a, b)`; `Ref(R)`; keys; data axioms; SWRL; anonymous individuals; reserved
  vocabulary; unrecognized triples. These are the arms that carry only an `InputRef`.
- **The module.** Start with M = ∅ and S = Σ₀. While some axiom of O outside M is not local for S,
  add it to M and its signature to S. Each axiom is re-tested only when a symbol it mentions joins S,
  since locality can only be lost as S grows.
  - **The result is a function of O and Σ₀**: M keeps O's axiom order, so answers stay
    input-determined (§6.8).
  - **Signatures:** an axiom's signature is every IRI it names. An `InputRef`'s text is not read, so
    an axiom carrying one adds only what it names structurally.
  - **The decoded input.** M's decoded input is M's axioms, plus the input signature restricted to
    S and the built-ins. A class outside the module gets no context and no query.
  - **Decode-level omissions are kept whole:** unresolved imports and undeclared properties. They
    name no axiom, so they cannot be placed inside or outside M.
  - **Data lemma and S1's guard:** the data lemma has already run over O, so the inert data axioms
    are gone. S1's guard runs on M.
- **Proof** (HOWL's, for this representation; [CGHKS08] proves the general case):
  - **L0.** Let I be any interpretation, and I′ the one that agrees with I on S, on OWL's own
    vocabulary, and on every individual and datatype, and is empty on every other class and
    property. Then every concept in
    Con⊥(S) is empty in I′, and every concept in Con⊤(S) is the whole domain. This follows by
    induction over the two definitions together, with one case per row above; for example,
    `(≤n R.C)^{I′}` is everything when R^{I′} or C^{I′} is empty.
  - **L1.** I′ satisfies every axiom that is local for S, by L0 and the table, one row at a time.
    For example, `C ⊑ D` holds when C^{I′} = ∅ or D^{I′} = Δ.
  - **L2.** Let M be the module and S = Σ₀ ∪ sig(M), every symbol of M known.
    - Every model I of M gives a model I′ of O. I′ agrees with I on sig(M) ⊆ S, so it satisfies M;
      every axiom outside M is local for S, so by L1 it satisfies those too.
    - Hence O ⊨ β exactly when M ⊨ β, for every β whose symbols lie in S. The direction from O to M
      holds because I′ falsifies β whenever I does, as they agree on S. The other direction holds
      because M ⊆ O.
    - Hence O is consistent exactly when M is.
  - **L3.** Whenever M contains an axiom whose signature HOWL cannot read in full, the run on M is
    incomplete. Such an axiom has an `InputRef` arm, or a concept with `rc-data` or `rc-anon` in it.
    Neither is in any rung's profile (`disposition`, `concept-in-profile`), so the axiom is an
    omission in M's run, and that run answers no `no`. A test pins this for every rung.
    - So L2's condition "every symbol of M known" holds whenever a `no` is given.
    - `yes` needs only M ⊆ O, as does an inconsistency.
  - **L4.** The answers follow §8.4's three-valued rules over M's run:
    - `yes` is sound because M ⊆ O.
    - `no` needs M's run complete. Then M ⊭ β by the calculus's completeness, so O ⊭ β by L2, and O
      is consistent by L2, so the `no` is not vacuous.
    - An inconsistent M makes O inconsistent too, so every answer is a flagged, vacuous `yes`.
  - **L5 (0.6.1).** Let R be the rungs O's run could use: the one asked for, or el, el++ and sriq
    under `auto`, which chooses O's rung apart from M's and may step down. Suppose every axiom M's
    run omits is read by no rung in R, judged under each rung's own expansion (`unread-by-every`).
    Then classifying O adds no `yes` to M's run, and allows no `no`.
    - O under any r ∈ R omits those axioms too, so O_read ∩ M ⊆ M_read, where X_read is what a
      run reads of X.
    - Every axiom of O_read outside M is local for S, and syntactic locality for S implies
      locality for any subset of S, so O_read ∩ M is a module of O_read for Σ₀ (L2's argument over
      O_read). So O's run entails β over S only if O_read ∩ M does, and then M_read does.
    - Both runs carry the omitted axioms, so neither answers `no` to a query they touch (L4).
    - M's `yes`es can exceed O's: O can read less of M than M does, for example when an irregular
      chain anywhere makes O's gate omit its whole RBox. Each is sound, since M ⊆ O.
- **The module run is used when it is complete, found an inconsistency, or satisfies L5.** L5 is
  checked twice:
  - **Before reasoning**, over M's decoded axioms (`module-omissions-shared`). Every axiom of M must
    be either unread by every rung in R, or read whole by M's rung by its own form. Every
    out-of-profile omission of M's gate must render as a piece of an unread axiom, or as a carried
    decode-level omission. An RBox, simple-role or range omission of a piece the rung reads cannot
    match, since equal text is the same piece. Missing declarations drop no axiom, and unresolved
    imports and undeclared properties are decided over O at decode.
  - **After reasoning:** the run reached its fixpoint, did not step down, and has no out-of-profile
    omission beyond its gate's (sriq's S1 guard adds some).
  - **A module run whose gate omitted something gets a tenth of sriq's clause budget.** Such a run
    pays only when it finishes. When it would not, the whole input is classified anyway, as up to
    0.6.0. On OBI, the `sriq` module passes the full budget after 25 s, where the whole input's run
    takes 5 s. The tenth bounds that waste (OBI's 30 queries: 6.1 s against 0.6.0's 5.5 s) and
    leaves the answers as they were. It is a count, so answers stay input-determined (§6.8). A
    module with no omission keeps the whole budget.

  Otherwise the answer run classifies the whole of O instead, which is exactly the two-run mode's
  probe run. That covers an omission another rung in R would read, a collective or S1 omission, a
  round cap or the clause budget stopping M's run, and a step-down. When the first check already
  fails, M is not classified at all and O is classified directly. The cost of that shortcut: an
  inconsistency M's run could still have proved is found only if O's run finds it, and an RBox gate
  that rejects O's whole RBox (an irregular chain anywhere) can keep it from doing so. That edge case
  answers `unknown` where classifying M would have answered a flagged `yes`.
- **An answer run's omissions are its own run's.** When M answers, they are M's (each with its kind
  and document), not O's; O's may also name axioms and missing declarations outside M.
- **So it keeps every `yes` and `no` the two-run mode gives** (Constraint 3e0a1e72):
  - When the module run is used and complete, its answers are exact (L4), and so is every
    two-run `yes` and `no`.
  - An inconsistency the module run finds is O's (M ⊆ O). Every answer is then a flagged `yes`, as
    the two-run mode's would be.
  - When the module run is used under L5, it gives every `yes` the two-run mode gives, and neither
    gives a `no` to a query whose module holds the omission. It may give a `yes` where the two-run
    mode says `unknown`, which the constraint allows.
  - Otherwise the answers are the two-run mode's own.
  - Where the module run is complete but the two-run mode is not (an omission outside M), it
    answers where that mode says `unknown`.
  - The tests hold the two modes to this on every class pair of the fixtures, under el, el++ and
    sriq.

- **Evidence (P3, 2026-10-14).**
  - **The extractor against the OWL API's** (`make modules`, `corpus/module-differential.txt`).
    `SyntacticLocalityModuleExtractor` (BOT) ran through the pinned oracle on 50 seeds per corpus
    entry, compared by signature. Every module HOWL can read in full contains the OWL API's.
    - **Exact matches:** BFO-core, CCO, OBI, GO and EL-GALEN, symbol for symbol. The mean module is
      6, 420, 473, 28 and 4,919 symbols.
    - **RO falls back on every seed.** Its SWRL rules are in every module and HOWL never reads them
      (L3), so the answers come from the whole input.
  - **Answers against the routed oracle on the whole ontology** (`make answers`,
    `corpus/answer-differential.txt`). The oracle is HermiT, or ELK for EL-GALEN. With 30 queries
    per entry, none of the answers is wrong and none drops a two-run answer.
    - On GO, the module answers 15 `no`s that the two-run mode leaves `unknown`.
    - On Core (= CCO), it takes 0.2 s against 14.1 s.
  - **The fuzzer** (`abox_fuzz --ask`): 400 generated `sriq` ontologies and 2,321 queries, under el
    and under auto, the inconsistent ones included. No answer is wrong.
  - **Limits found:**
    - SWRL rules, data assertions (but a literal-asserted property's, which the data lemma sets
      aside) and other text-only axioms are in every module, as are
      decode-level omissions such as an undeclared property. Any of them makes every module run
      incomplete. Up to 0.6.0 that sent the answer run to the whole input. Since 0.6.1 these, like a
      datatype restriction, are omissions no rung reads (L5), so the module's run answers.
    - On Core with Trivyn's own files, the 0.5.0 answers therefore equalled the two-run mode's, at
      about half the time.
    - One module for all of a call's queries takes the union of their signatures. On GO that
      module needs `sriq` (13 s) where each query's own module would be small.

[CGHKS08] Cuenca Grau, Horrocks, Kazakov, Sattler, *Modular Reuse of Ontologies: Theory and
Practice*, JAIR 31 (2008), 273–318.

**Dual-engine cross-check changes §8.2's story.** The pipeline runs an agreement stage that
cross-checks the TBox and ABox engines on a deterministic probe set **in the EL ∩ RL entailment
overlap**, where disagreement is an *engine fault* — never resolved by preferring one engine. So
HOWL and GROWL are not only composed one-directionally through RDF: they are also **independent
oracles checked against each other in production**. Differential testing ([§10](#10-testing-strategy))
stops being a CI activity and becomes a live mechanism, and agreement with GROWL on the overlap
becomes a standing correctness obligation.

**HOWL's public C API is written in SLOP.** It is the `:c-name` section of `src/howl.slop`, and
slop's own header generator writes `include/howl.h` from it (`make csrc`, scoped to `src/` so a
dependency's `:c-name` functions stay out). Inputs and runs are opaque handles, one `(Ptr Void)`
field each, so no engine struct reaches the header. `libhowl.a` with that header is the C library;
`examples/c/classify.c` is a complete caller.

**The Rust crate (`rust/`) is the adapter's substrate,** and binds that API.
`Reasoner::classify(&Input)` returns an owned `Report` or a `Fault`.

- **The `Report`** holds the profile that ran, the engine's verdict (never recomputed in Rust),
  `inconsistent`, the unsatisfiable classes, the subsumptions, the omissions (rendered as the report
  renders them), the termination, the rounds, and the canonical report lines.
- **Each omission says where it came from** (issue #67): its kind (the rendering's head token), a
  `MissingDeclaration`'s entity kind, and the index of the document that introduced it, in `add`
  order, or none when no single document did. The probe run's omissions are placed among the input's
  documents or the probe documents. This is provenance BESIDE the coverage (`Coverage.origins`),
  found after the gate from each decoded axiom's document. It is not part of an omission's identity,
  so the report, its order and its hash are unchanged. In C it is `howl_run_omission_kind`,
  `_entity_kind` and `_document`, plus the `howl_run_probe_omission_*` equivalents and `_source`. In
  Rust it is `Report::omission_details`, `probe_omission_details` and `Answers::omission_details`.
- **Each omission says why it was dropped** (issue #125): out of profile, an irregular RBox, a
  non-simple role (naming the role), the range condition, a resource guard, undeclared, an
  unresolved import, or unrecognized (§6.2, `Coverage.reasons`). The gate records it as it omits the
  axiom, from the checks it already runs, so it costs an accepted axiom nothing. Like the document,
  it is not part of an omission's identity. In C it is `howl_run_omission_reason` and
  `howl_run_omission_reason_role`, and the `howl_run_probe_omission_*` equivalents. In Rust it is
  `Omission::reason`.
- **An irregular RBox's omissions name its witness** (§5.2's policy, `Coverage.witness`): the axioms
  that make it irregular, the same for each of them. It is computed only when the RBox has failed. In
  C it is `howl_run_omission_witness_len` and `howl_run_omission_witness`, and the probe
  equivalents. In Rust it is `OmissionReason::IrregularRbox { witness }`.
- **It always runs non-strict.**
- **The options** (`howl_Options`, Rust `Config`) are the worker count (`1..64`), the round cap
  (`0..10000`), the profile or `auto`, the cancel flag, and since 0.8.3 `sriq`'s clause budget
  (`clause_budget`, Rust `sriq_clause_budget`: `1..2147483647`, default 500,000;
  [§5.5](#55-the-sriq-calculus)). A value out of range is refused by name
  (`fault-invalid-options`, Rust `Fault::InvalidConfig`), never clamped. `howl_Options` grows only at
  its end, and a C caller starts from `howl_default_options()`.
- **An `Input`** holds one or more documents, each standardized apart as `-I` does, plus the
  caller's `imports_resolved` attestation. It is encoded as the CLI encodes, and classified by
  `howl.classify-encoded`, the CLI's own path as one call. So the CLI's goldens certify the crate's
  reports byte for byte (`rust/tests/goldens.rs`).
- **Cancellation** is a `CancelToken` that the engine reads at round boundaries.
- **What Rust mirrors:** only the API's small value types (`howl_Options`, `howl_TermIn`,
  `howl_TurtleResult`, `howl_types_Termination`, `slop_string`) and its enum values, each asserted against
  the generated header. Every engine result is read through the API's accessors. An `Outcome` embeds
  its whole `Saturation` or `KscResult` by value, and that is the GROWL 0.6.0 drift hazard at its
  largest.
- **A run frees everything it allocated.** el's store and last queues live in arenas of the
  engine's own, which the `Outcome` carries in `owned`. `howl.release-outcome` frees them once
  nothing reads the evidence. The crate calls it when it drops a run, and a process that exits need
  not.

### 8.5 Required port amendments

Four capabilities this spec relies on cannot cross `TBoxReasoner` as it exists today. They are
collected here rather than asserted inline, because an earlier draft invented fields on the frozen
struct and thereby specified a fix that could not be built. **`TBoxInput` is
`{ triples: Vec<Triple> }`. That is the whole of it.**

| # | Amendment | Unblocks | Consequence of not having it |
|---|---|---|---|
| **A1** | Per-document triple buffers, or a source IRI on every triple | `AxiomRef.source` ([§6.2](#62-data-model)); blank-node standardization apart ([§6.3](#63-normalization) step 0) | Flattening loses document identity, so equivalent axioms from different mapping documents are indistinguishable and blank nodes from different documents can merge |
| **A2** | `imports_resolved` closure attestation | Import reconciliation ([§6.3](#63-normalization) step 0) | A root document with a dangling import yields empty omissions, a fixpoint, and a **false coherent** — the failure the mechanism exists to close |
| **A3** | A baseline theory (or a supplied baseline classification with its fingerprint and input hash) **and** `subsumption_delta: Option<Vec<_>>` | `subsumption_delta` ([§6.7](#67-output--classification)) | No baseline can be identified, and `classify` is pure, so the delta cannot be computed at all |
| **A4** | Probe-set entailment readback | The consumer's agreement stage (below) | A non-stub engine fails that stage closed, so landing HOWL makes the pipeline *less* usable. HOWL's side is built (probe queries, [§8.4](#84-the-moose-tboxreasoner-port)); the port's is not |

**Until an amendment lands, the capability it unblocks is not delivered — it is not approximated.**
A2's absence means HOWL cannot verify closure and must not imply it does. The adapter never
fabricates a value the interface cannot carry, which is the same discipline
[§6.2](#62-data-model)'s verdict rule applies to reasoning results.

**A3 must include the `Option`, and that is why it is a hard prerequisite rather than a
nice-to-have.** The current field is an unconditional `Vec<(String,String)>`, in which an empty
vector means *"an available delta that is empty"* — there is no value for *"no delta was computed"*.
So "ship without it and report unavailable" is not expressible: the adapter would have to claim *no
new subsumptions*, which is a wrong answer rather than a missing one. Either A3 lands with the field
widened to `Option`, or baseline-diff is **removed from scope** — there is no honest middle.

A1 has a partial workaround worth noting: `AxiomRef.source` is `Option`al, and the **CLI populates
it** because `align-check` reads three separate files and therefore has document identity the port
discards. So source-sensitive repair works from the CLI before A1 lands, and identity degrades to
canonical text alone through the port. That is a real difference in capability between the two
surfaces, stated rather than papered over. (M4 populates `source` for alignment removal identities.) HOWL's own API already has document identity, because each `add` call is a document. Each
omission's document is reported through it ([§8.4](#84-the-moose-tboxreasoner-port), issue #67).
That is the API, not the port: A1 is still what the port needs.

Sequencing: A1–A2 gate M2's *correctness* claims, A3–A4 gate M2's *feature* claims, so the port
amendment is its own milestone ahead of the adapter ([§12](#12-milestones--acceptance-criteria)).

**Known integration blocker, on HOWL's critical path.** That agreement stage currently hard-codes a
non-stub `ElPlusPlus` engine to `Inconclusive(EngineUnavailable)`, because per-probe comparison needs
entailment access the report shape does not expose. Plugging HOWL in naively therefore makes the
stage fail closed — the engine lands and the pipeline gets *less* usable. Resolving it needs the
inferred hierarchy, or its restriction to a probe set, returned as canonically ordered data across
the FFI ([§6.7](#67-output--classification)). Coordinate this with the consumer; it is not
independently fixable from either side.

---

## 9. CLI & interface sketch

Mirrors GROWL's CLI conventions (separate `cli/` SLOP executable project).

> **The CLI is a harness, not the product.** HOWL's first consumer calls it through the FFI behind a
> reasoner port ([§8.4](#84-the-moose-tboxreasoner-port)); the commands below are for CI,
> differential testing, and standalone use. Where the two disagree the port wins — in particular the
> library path always runs non-strict and returns a report, while `--strict` is a CLI-only
> affordance. Keep every command a thin wrapper over the same library entry point, so the CLI cannot
> drift into being a second implementation with its own semantics.

```
howl validate    <ontology.ttl> [--profile P] [--strict] [-I FILE]...  # FLAGSHIP — coherence; see exit codes
                 [--report] [--max-iterations N] [--workers N] [--timings]
howl classify    <ontology.ttl> [--reduce] [--emit inferred.ttl]  # inferred subsumption hierarchy
howl unsat       <ontology.ttl>                                    # list unsatisfiable classes
howl align-check <o1.ttl> <o2.ttl> <mappings.ttl> [--repair]       # merged coherence + minimal repair
howl explain     <ontology.ttl> --sub A B                          # justification — POST-M4, see below
```

Global flags: `--profile el|el++|sriq|auto` selects the calculus (default **`el`**; `auto` picks
the cheapest built rung containing the ontology, else the one omitting the fewest logical axioms;
[§5.1](#51-profiles-are-selectable); when that is `sriq` and its run passes the clause budget with
nothing definitive, `auto` steps down to `el` or `el++` and says so on stderr). Every rung is
built. `horn-sriq` was dropped ([§5](#5-fragment-roadmap)) and is refused permanently, exit `3`
(`Fault::unavailable`), with a message naming `sriq`. The top rung is `sriq`, not `dl`, because it is the SRIQ *object
fragment* and a flag named `dl` would promise OWL 2 DL ([§3.2](#32-terminology-discipline));
`--strict` makes an out-of-profile construct refuse the run
outright — yielding `Fault::refused` and exit `2` ([§6.2](#62-data-model)) — instead of returning an
explicitly partial result.

**The CLI resolves imports; it does not ignore them.** `-I FILE` (repeatable) names a document the
caller attests as an `owl:imports` target: the CLI loads it, standardizes its blank nodes apart, reads
its `owl:Ontology` IRI, and passes the attested set to the library — being a front end, it may touch
the filesystem where the library may not. A `-I` document that declares no ontology IRI is a usage
error, since it would attest nothing while its triples were still merged. `-I` takes a **file, not a
directory**: attestation is a claim the caller makes about specific documents, and a directory scan
would attest whatever happened to sit there (and needs a platform-specific `dirent` binding SLOP does
not provide). Any declared import left unattested
becomes `unresolved-import` in `coverage.omitted` ([§6.2](#62-data-model)), so
`howl validate root.ttl` on an ontology with a dangling import exits `2`, never `0`. That case
previously slipped through: the spec made the caller responsible for closure while giving the CLI —
itself a caller — no means to discharge it. `--no-imports` asserts deliberate omission; it still
records them as omitted, so the run is inconclusive rather than silently narrowed. Neither flag can turn an
incomplete run into a **coherent** verdict. (Neither prevents an incomplete run from returning a
definitive **incoherent** verdict — that asymmetry is the point, see [§6.2](#62-data-model).)

**The report, the budget, and timings.** `--report` prints the **canonical report** in place of
the summary: a line each for verdict, termination, round count and inconsistency, then every
omission, unsatisfiable class and subsumption, each list in the canonical order
[§6.7](#67-output--classification) fixes. It is the text a run is *compared by* — goldens, the
worker-count determinism check of [§12](#12-milestones--acceptance-criteria) M1 (e) — so it carries
nothing that is not a function of input and budget. `--max-iterations N` sets the round budget
([§6.8](#68-determinism-binding)); a value outside `0..10000` is refused with exit `3`, never
clamped, since a clamped budget is a run the caller did not ask for. `--workers N` sets how many
threads join each round (`1..64`, default 4, refused rather than clamped outside that range). It
can change only speed, never the report, and it appears nowhere in the report or the engine
fingerprint. `--timings` prints phase
durations on **stderr**: `parse_ms` (the Turtle, streamed into HOWL's encoded document: a
dictionary of owned terms and the triples as ids), `decode_ms` (header pre-pass and decode, encoded
triples to axioms, which are then copied out so the encoded input can be freed before the gate), `prepare_ms` (gate, normalize, rename, initialize, premise index), `reason_ms`
and `total_ms`. A second line, `memory`, gives the process's peak resident set at the end of each
phase. **Timings are a CLI measurement, never
part of a report**: the engine never reads a clock, and a duration on stdout would make two correct
runs' reports differ. `prepare_ms + reason_ms`, axioms in hand to taxonomy, is the classification
figure M1 (c) compares against the oracle's (bench/bench.py; the boundary is pinned under §12's
benchmark protocol).

**Exit codes** are [§6.2](#62-data-model)'s verdict table, verbatim — a CI gate must distinguish
"checked, fine" from "couldn't check", and must not downgrade a real finding just because coverage
was partial:

| Code | Meaning | Condition |
|---|---|---|
| `0` | **Coherent** | an `Outcome` that is not `incoherent`, with `omitted` empty and `fixpoint` |
| `1` | **Incoherent** | an `Outcome` that is `incoherent` per [§6.2](#62-data-model) — inconsistent **or** any unsatisfiable named class — *regardless of coverage or termination* |
| `2` | **Inconclusive** | an `Outcome` that is not `incoherent` but has `omitted` non-empty or termination ≠ `fixpoint`, **or** `Fault::cancelled`, **or** `Fault::refused` |
| `3` | Usage, parse, or I/O error | `Fault::input-error`, `Fault::unavailable` (a profile not built yet), or CLI usage failure |

**Every `Fault` variant has a row, and they do not all land in the same place.** The table is over
`Result<Outcome, Fault>`, not over `Outcome` alone — an earlier version defined every code in terms
of an `Outcome`, which left faults with no defined exit code at all even though
[§10](#10-testing-strategy) asserts them.

`cancelled` and `refused` both map to `2`, because both are precisely inconclusive: the ontology may
be perfectly coherent and no verdict was reached. `refused` is `--strict`'s outcome — the gate found
omissions and the caller asked to refuse rather than run partially, so it exits `2` with the
refused omissions listed and **no report body**. That `--strict` had no representable result at all
was a real gap: [§5.1](#51-profiles-are-selectable) said it "refuses to run" while `Fault` had
nowhere to say so, which would have left the CLI silently choosing an exit code. Note `--strict`
makes an out-of-profile ontology *fail louder*, never *pass*: it cannot turn `2` into `0`.

`cancelled` likewise prints no body — a cancelled run has no reproducible partial state to show
([§6.8](#68-determinism-binding)) — so the three routes to `2` differ only in the diagnostic line,
which is correct: the *verdict* is identical. `input-error` stays on `3` with the usage failures,
because a file that will not parse is a different kind of problem from a theory that could not be
decided. An undeclared property is the second kind ([§5.2](#52-the-exact-v0-language)): an
`undeclared-property` omission, so `2`.

The subtle row is `1`. An earlier draft sent every out-of-profile run to `2`, which contradicted the
port's fault precedence and was simply wrong: monotonicity means a `⊥` derived from part of the
ontology is a `⊥` in all of it, so **a finding under partial coverage is a definitive failure, not a
provisional one**. Reporting it as inconclusive would discard a sound result. The reverse — treating
absence of findings under partial coverage as success — is the hazard exit `2` exists for.

So `2` must not be folded into either neighbour. Into `0` it gives CI a false pass; into `1` it
makes every ontology with an unsupported construct look broken and trains users to ignore the gate.
**A CI configuration that treats `2` as success reintroduces exactly the hazard
[§5.1](#51-profiles-are-selectable) exists to prevent** — document `0` alone as the pass condition.

**Exit `1` is keyed to *incoherence*, not inconsistency** — which is what `validate` advertises
([§2.1](#21-the-v0-goal-validate-an-ontology-in-reasonable-time): "surface *every* unsatisfiable
class"). An ontology with an unsatisfiable named class exits `1` even though it may be perfectly
consistent. This is a deliberate divergence from the port, where `consistent` means `!inconsistent`
and unsatisfiable classes ride in their own field for a consumer that distinguishes them
([§8.4](#84-the-moose-tboxreasoner-port)). A CLI gate has one bit to spend and should spend it on
the weaker, more useful condition.

- `validate` is the flagship (the v0 goal, [§2.1](#21-the-v0-goal-validate-an-ontology-in-reasonable-time)):
  it extends GROWL's exit-code convention (non-zero on incoherence) with the inconclusive case, so it
  drops into the same CI smoke-test slot GROWL's `--validate` fills — but sees the defined-class
  incoherence GROWL cannot, and unlike GROWL can say when it saw nothing at all.
- `classify --emit` produces the Turtle that feeds GROWL.
- `align-check --repair` is the LogMap-style minimal-mapping-repair path ([§2](#2-motivation)).
- **`explain` is post-M4 and is not a v0 deliverable.** v0 has no evidence channel at all
  ([§6.7](#67-output--classification)) and justification strategy is still open
  ([§15 Q4](#15-open-questions)), so the command is sketched here for shape only. Before it ships it
  needs a result type, the same coverage/termination axes the repair result carries, a minimality
  definition, and its own milestone acceptance — without those a stub returning one arbitrary
  justification satisfies the sketch.

---

## 10. Testing strategy

1. **Differential testing (the completeness oracle) — with the oracle's own limits checked.**
   Classify a corpus with HOWL and with **ELK** (EL) and **HermiT** (full DL) and compare — but
   compare the **entailment predicate**, not the serialized taxonomies. HOWL's taxonomy is
   deliberately compressed: an unsatisfiable `A` appears as `A ≡ owl:Nothing` rather than as `A ⊑ B`
   for every `B`, and an inconsistent ontology emits no hierarchy at all
   ([§6.4](#64-completion-rules)). Diffing that against an oracle's entailment closure reports a
   mismatch on every corpus entry containing an unsatisfiable class — a correct implementation
   failing its own acceptance test for purely representational reasons.

   So compare `entails-sub(A,B)` ([§6.4](#64-completion-rules)) over **all ordered pairs of named
   input classes**, or canonicalize both sides to the same bottom-collapsed form before diffing.
   *All* pairs, for acceptance: a "fixed probe set" that is any proper subset lets a reasoner omit
   every entailment outside it and still be certified complete, which turns the completeness
   criterion into a formality. Quadratic in the signature and therefore fine at acceptance-fixture
   size; sampled probe sets are for production cross-checks, never for M1 acceptance. Compare
   **inconsistency and unsatisfiable-class sets separately**, and do not hierarchy-diff a globally
   inconsistent theory at all — every pair is entailed there, so the comparison carries no
   information. Any genuine HOWL-missing or HOWL-extra entailment is a bug — *provided the oracle
   actually processed the same axioms.*

   That proviso is not boilerplate. **ELK has historically not supported object-property ranges**,
   which v0 admits ([§5.2](#52-the-exact-v0-language)). Run against an ELK that silently ignores a
   range axiom and a correct range-derived subsumption is reported as a HOWL *extra* — a false fail
   in the acceptance suite, blamed on the implementation. So:

   - **Pin exact ELK and HermiT versions** in the repo, alongside the corpus pins.
   - **Capability-probe every v0 construct** against each oracle at harness startup: a fixture per
     construct whose expected entailment the oracle must produce. An oracle that fails a probe is
     not an oracle for that construct.
   - **Fail the harness on any oracle warning or ignored-axiom diagnostic** rather than diffing
     through it.
   - **Route range-bearing cases to a confirmed-complete reasoner**: HermiT. The "HOWL ⊆ ELK"
     claim in [§5.2](#52-the-exact-v0-language) is about the *language*; it is not a promise that
     a given build implements all of it. An earlier draft let ELK gate ranges if the pinned
     version passed the range probe. It does not: ELK 0.6.0's release notes claim only *partial*
     range support, and a handful of passing probes doesn't make a partial implementation
     complete. So ELK's range-bearing diffs are printed for information and never gate.

   **How the harness does it** (M1 slice 3; `make probes diff-fixtures`):
   - **The oracle** is `oracle/`, a small Java program on one pinned OWL API rather than ROBOT.
     ROBOT writes a reduced ontology, bundles its own reasoner versions, and gives no control over
     log capture.
     - ELK, HermiT, the OWL API and the JDK are pinned in `oracle/build.gradle.kts`, with Gradle
       dependency locking and strict sha256 verification.
     - At startup the program checks each jar's manifest release against those pins, so a
       substituted artifact aborts the run.
     - A file fails, and gets no report, when the OWL API leaves a triple unparsed or guesses a
       declaration, or when anything logs a warning.
     - ELK's warning capture is proven live by a tripwire: `out-of-profile/allvalues.ttl` must make
       ELK warn both before the first file and after the last.
   - **The comparison reads HOWL's canonical report** ([§6.7](#67-output--classification))
     directly. There is no separate dump format for reports. (The normaliser differential below
     prints a normaliser stage, not a report.) The oracle writes the same bottom-compressed
     grammar, so `corpus/entdiff.py` compares sets and decides `entails-sub` for every ordered
     pair in time linear in the report. It **refuses** a HOWL report that didn't reach a fixpoint
     or omitted anything: such a report is a lower bound over a different theory.

     Before believing anything, it checks the report against itself:
     - every count must match its lines, `omitted` above all;
     - the `verdict` (and a golden's `exit`) must follow from the report's facts under
       [§6.2](#62-data-model)'s rule.

     Only a *well-formed* incomplete report is skipped; a malformed one fails. A test in
     `src/test.slop` holds `entails-sub` equal to the report's answer on every pair, so the
     function the port serves is the one the differential certifies.
   - **The normaliser differential** (`make diff-elim`, slice 6) checks `sriq`'s normaliser
     against HermiT rather than HOWL's report.
     - HOWL's test binary prints a stage as an OWL 2 functional-syntax document, with every
       entity declared. S0 and S1 print their axioms. S2 prints its normal form with S5's ids,
       each clause as the [TGH21] Table 1 axiom it encodes (DL4 without its `S_{B₂}`), since
       Skolem terms are not OWL.
     - `corpus/elimcheck.py` converts each document with the oracle. HermiT then classifies the
       input and each stage.
     - Restricted to the input's class names, the classifications must agree. That is what S0's
       translation, [Sim12] Theorem 3 and S2's proof promise. A guarded S1 run is weaker by
       design, so it is checked one way only: everything the guarded S1 entails, S0 must entail.
       A second pass trips the guard on purpose (a bound of 0) on every chain fixture that labels
       something.
     - Locally, `make diff-elim-corpus` runs BFO-core and CCO against HermiT, and S1's invariants
       on all five vendored ontologies. RO's and OBI's S1 documents are beyond HermiT (each
       unclassified after six hours in its own 24 GB JVM, 2026-10-10, recorded in
       `corpus/elim-differential-long.txt` by `make diff-elim-long`; HermiT classifies every
       class of a stage, fresh names included), so for them S1's invariants are the check; S1's
       determinism is tested on the fixtures.
     - The test binary already exists, so this adds no third binary.
   - **Capability probes** are `corpus/fixtures/probes/`: one ontology per v0 construct, with
     `# construct:` (a `corpus/census.py` label) and `# expect:` / `# expect-not:` lines.
     - Each probe's construct is load-bearing, **checked on every run**. The probe is rerun with
       its construct's axioms deleted (probes are one axiom per line), and HOWL and HermiT must
       both lose a positive expectation. The label must be one of the probe's census constructs.
     - Which oracle passes which probe is recorded in `corpus/oracle-capabilities.txt`, and a
       change fails the run until it is reviewed and regenerated.
     - The run fails if HOWL or HermiT misses any probe.
   - **Routing:** HermiT gates every fixture. ELK gates a fixture only when every census construct
     in it passes all of ELK's probes and it has no range axiom.
   - **External conformance** (`make conformance`) checks expected answers written by neither
     HOWL nor this project. Both sources are pinned by commit and sha256 in
     `corpus/conformance.sha256`.
     - *The W3C OWL 2 conformance suite* (as HermiT carries it): every Approved EL-profile,
       Direct-Semantics test.
       - Consistency and inconsistency tests are checked against HOWL's `inconsistent` line.
       - Positive and negative entailment tests are checked where the conclusion is a named-class
         `SubClassOf`/`EquivalentClasses`. The rest are recorded `not-expressible`: individual
         types, property axioms and complex expressions, which the report does not state.
     - *ELK's tests* (`elk-reasoner/src/test/resources/test_input`):
       - `classification/`: each input, converted to Turtle by the pinned OWL API, is checked
         against the taxonomy ELK's authors expect. The taxonomy is transitively reduced, so it
         is closed first, and `entdiff` compares it pair by pair.
       - `query/entailment/`: the named-class subsumptions among the expected (non-)entailments.

     **Outcomes and records.** Every outcome is recorded in `corpus/conformance-status.txt`, so a
     test that starts being omitted fails the run instead of silently leaving the checked set.
     - A test HOWL doesn't reason over completely is `outside-v0`, recorded with HOWL's omission
       kinds and flagged `census-clean` when the independent census disagrees.
     - A test whose input the OWL API cannot convert faithfully is `oracle-lossy` (see the
       OWL API blind spots below).
     - A mismatch is never recorded.

     **Defects found.** The suites found three HOWL defects. Each is now a fixture, a
     `src/test.slop` test and a golden:
     - **A false coherent** (`hazards/undeclared-individual.ttl`; W3C DisjointClasses-002). An
       individual that appears only in class assertions, with no `owl:NamedIndividual`
       declaration, got no context, so its assertions derived nothing.
     - **A needless inconclusive** (`hazards/anonymous-class-assertion.ttl`; W3C
       WebOnt-Restriction-001). An `rdf:type` with a blank-node class expression was not read
       as a class assertion.
     - **A needless inconclusive** (`hazards/annotated-annotation.ttl`; W3C
       AnnotationAnnotations-001). An annotation on an annotation (`owl:Annotation`) was read as
       an anonymous individual instead of being consumed, as `owl:Axiom` reification is.
   - **The OWL API's blind spots.** Both oracles, and `oracle convert`, sit behind the OWL API,
     so input it cannot load as HOWL reads it is never diffed (`corpus/differential.py`). Each
     blind spot has a fixture pinning HOWL's own answer instead.
     - **Repeated operands** where OWL 2 reads operands pairwise by position (`AllDisjointClasses`,
       `AllDifferent`, `disjointUnionOf`, and structurally equal anonymous operands too). The OWL
       API stores these operands as a set and drops the repeat silently, so `(A B A)` loses "A
       is empty" (ELK DisjointSelf; `hazards/disjoint-repeated-member.ttl`).
     - **An annotation on an ontology annotation.** The OWL API's RDF parser leaves its triples
       unparsed. The unparsed-triple refusal is not weakened to admit it.
2. **Corpus — and every input must clear the v0 gate.** Start with small hand-built defined-class
   fixtures (including the §3.1 litmus test), then GO / a SNOMED fragment / OBO ontologies for EL;
   BFO-core, CCO, RO and OBI for `sriq` (below).

   **Every differential and benchmark input must produce empty `coverage.omitted`.** HOWL v0 is
   narrower than OWL 2 EL ([§5.2](#52-the-exact-v0-language)), so an off-the-shelf "EL corpus"
   legitimately contains deferred constructs — and then both headline acceptance criteria quietly
   stop meaning anything. A hierarchy diff against ELK over an ontology HOWL only partly processed
   compares different theories and reports spurious mismatches; worse, a *timing* comparison makes
   HOWL look fast precisely to the extent that it skipped work. Neither failure announces itself.

   So each corpus entry is either accepted whole, or **mechanically projected** to the v0 fragment
   by dropping out-of-profile axioms, with the projection pinned in the repo alongside the corpus
   version and the projected ontology's own hash. Projection is part of the fixture, never a step
   the benchmark performs on the fly — otherwise the numbers are not reproducible and neither is the
   diff.

   **How the corpus is projected and diffed** (M1 slice 4):
   - **The projection is materialized** (`project.py --materialize`) as Turtle written by rdflib,
     pinned by content rather than bytes. Read back, three things must match the pinned removal
     list: its ground-triple hash, its blank-node triple count, and a digest of its blank-node
     *structure*, in which each blank node is named by a hash of its own content instead of the
     parser's label. Census must also find nothing out of profile. The corpus differential runs
     the same check before it compares anything.
     - N-Triples was rejected. HOWL's parser finds `_:` labels by linear scan, which is quadratic
       on GO, and deterministic labels need canonical relabelling (9.3 h on OBI).
     - A removed axiom takes its `owl:Axiom` reification with it: stage 0 would otherwise rebuild
       the axiom from the reification. A reification is kept only while it matches a *surviving*
       axiom.
     - Chain admissibility (§5.2) is judged on the graph the other removals leave, so a chain is
       not removed for a range the projection itself deletes.
   - **Census and the gate must agree** on the materialized file: HOWL must report `omitted 0`.
     A disagreement is triaged:
     - census too permissive: fix census and re-project;
     - gate too strict: fix HOWL, with a fixture;
     - removals are never derived from HOWL's gate, or the projection would certify itself.
   - **The corpus differential routes by the same rule as the fixtures.** ELK gates an entry only
     when it is probe-capable for every construct and has no ranges (GO, EL-GALEN). HermiT gates
     the rest (RO, OBI).
     - HermiT does not gate GO or EL-GALEN, as it does every fixture: it is not the confirmed
       oracle there, and it is far slower.
     - An oracle that does not finish inside the timeout is "no oracle", a failure.
     - The outcome is recorded in `corpus/corpus-differential.txt`.
   - **`sriq`'s evidence** ([§5.5](#55-the-sriq-calculus); M5 (b)–(f)):
     - **HermiT routes everything.** ELK cannot judge inverses, unions or counting.
     - **Sequoia** is a second oracle for TBoxes only. It drops ABox and irreflexive axioms. It is
       GPL-3.0, so it is run as a pinned external process, never linked or read as a source, and is
       capability-probed like HermiT.
     - **Probes:** `corpus/fixtures/probes-sriq/`, one load-bearing ontology per `sriq` construct.
     - **Conformance:** the approved Direct-Semantics W3C tests outside EL, filtered by construct
       membership.
     - **Corpus:** BFO-core and CCO are vendored and pinned beside RO and OBI. Each gets a `sriq`
       projection, which is empty for BFO and CCO once the data lemma applies.
     - **Fixtures:** `corpus/fixtures/sriq` holds ABox fixtures as clash and control pairs. A clash is
       inconsistent; its control drops one assertion and is consistent:
       - equality: a functional role with two asserted successors;
       - a negative assertion on a transitive role;
       - inverse functionality;
       - a root successor, whose context sends a class back to its individual;
       - `⊤ ⊑ X`, which the root takes for every individual.

       Beside them sits [TGH21]'s O1 as Turtle (`tgh21-o1.ttl`).
     - **Engine checks:** the literal reference evaluator (§5.5), and determinism with a shuffled
       `Δ` (S6, R6). `make diff-elim` runs the reference under trivial, eager and cautious on every
       fixture whose stages dump (one that does not already fails the harness):
       - its cautious run must agree with HermiT on the input and on S2;
       - its trivial and eager runs must agree with its cautious one;
       - on `corpus/fixtures/sriq` neither the reference nor HermiT may be missing or end n/a;
       - the prototype (`howl-test sriq-run`, slice 9) must give the reference's answers under each
         strategy, and may be n/a only where the reference is, and never on `corpus/fixtures/sriq`.

       The reports compare consistency and the class hierarchy, not individual equality, so a
       control's equality (`b = c` from functionality) is checked through its clash partner's
       `AllDifferent`.
3. **Contract obligations.** Every loop-free completion rule carries a `sound`/`complete`
   *faithfulness* pair of `@property`s ([§7](#7-verification--contracts)), each seen to stop
   verifying under a mutation of the rule's body; the four loop rules are owed. The driver
   carries the termination invariant (v0). CI runs `slop verify` (Z3) as GROWL does.
4. **Verdict discipline (adversarial).** [§6.2](#62-data-model)'s verdict rule is a *safety*
   property, so test it by trying to break it — **all three rows**, since the failure modes are
   opposite:
   - *No false pass.* On coherent ontologies, run with cancellation fired mid-run, and with an
     out-of-profile construct present (a nominal, an inverse); assert each yields exit `2`, never
     `0`. For the budget case use a fixture whose **derivation depth is provably greater than the
     cap** — a shallow ontology can legitimately reach fixpoint in one round, so "cap = 1 must give
     exit 2" would fail a correct implementation. The cap's semantics are fixed in
     [§6.8](#68-determinism-binding) (completed rounds; fixpoint-on-the-last-round wins); pick the
     fixture against that.
   - *No discarded finding.* On an ontology that is **both** incoherent in its in-profile subset
     **and** carries out-of-profile axioms, assert exit `1`, not `2`. This is the row an earlier
     draft got wrong, and it is the one that silently throws away a sound result.
   - *Not simply disabled.* A genuinely incoherent ontology wholly inside
     [§5.2](#52-the-exact-v0-language) still yields `1`.
   - *Dangling import.* `howl validate` on an ontology declaring an import that was neither
     resolved nor attested yields `2`, not `0` — the case that survived two revisions because the
     obligation was documented in prose instead of carried by the interface.
   - *Cancellation.* A cancelled run yields `2` with no report body, never `0` or `3`.

   Together these stop the [§9](#9-cli--interface-sketch) exit codes from decaying into either "0
   unless it crashed" or "2 unless it was trivial".
5. **Punning.** Classify an ontology where one IRI is both an unsatisfiable class and an unrelated
   individual; assert no false inconsistency, and assert no `fresh-node` or `individual-node`
   appears in emitted Turtle ([§6.2](#62-data-model), [§6.7](#67-output--classification)).
6. **Premise-arrival matrix.** For each multi-premise rule, drive its premises in **all three**
   arrival patterns and assert identical results:
   - *A then B* and *B then A* in different rounds — catches a missing trigger-table handler
     ([§6.4](#64-completion-rules)), which passes one order and fails the other.
   - ***A and B in the same round*** — catches a driver that snapshots `Sₙ₋₁` instead of
     `Sₙ = Sₙ₋₁ ∪ Δₙ`. This one is nastier than the ordering bugs: the conclusion is not
     late, it is *never* derived, because neither fact is in the delta of any subsequent round.
     Construct it deliberately for CR4/CR5 (subsumer and edge co-arriving) and for the CR2/CR7
     self-joins, where same-round co-arrival is the common case rather than the corner.

   All three patterns must be exercised at more than one worker count, since which pattern actually
   occurs under fan-out is not something a single-threaded happy-path test ever explores.
7. **Bootstrap.** A fixture whose *only* enabling premise is an initial seed — e.g. `⊤ ⊑ C` with a
   single otherwise-axiom-free class, where the answer depends entirely on `⊤ ∈ Δ₀` reaching CR1.
   Assert **`C ∈ S(⊤)`** specifically — i.e. `entails-sub(⊤, C)` — and assert it was *absent* before
   CR1 processed the initial delta. Asserting only "`C` is derived" is too weak: `C` is its own seed
   in context `C`, so the broken implementation this test exists to catch — seeds written to the
   store, no rule ever fired — satisfies that phrasing while deriving nothing. A driver that writes the seeds into the store instead of the delta
   ([§5.2](#52-the-exact-v0-language)) returns an instant, empty, *apparently complete*
   classification, so this test is the difference between a working reasoner and one that always
   answers "nothing follows" — and every richer fixture masks it, because their other axioms happen
   to generate deltas anyway.
8. **RBox gates, in both directions.** *Rejects:* a non-regular RBox (mutually recursive chain
   definitions) is enumerated out-of-profile, and is still caught when the chains are longer than
   two — i.e. the check ran before binary decomposition ([§6.3](#63-normalization) step 2); the
   range/composition condition rejects both an absent range on the last role and a range inherited
   only by the composed role. *Accepts (the false-fail suite):* equivalent simple roles
   (`r ⊑ s`, `s ⊑ r`), transitivity (`r ∘ r ⊑ r`), and the other permitted recursive chain forms all
   pass — these are cycles in the role-inclusion graph and non-cycles in the strict-order constraint
   graph, which is the distinction the gate must actually implement
   ([§5.2](#52-the-exact-v0-language)). *Determinism:* the same non-regular RBox with permuted axiom
   order yields byte-identical omission lists.
9. **Declared-but-unused class.** `:C a owl:Class .` with no other mention must still get a context:
   assert `C ⊑ ⊤` is answerable, `C` appears in hierarchy output, and a probe naming `C` is
   servable. An axiom-driven context registry silently omits it
   ([§6.3](#63-normalization) step 4).
10. **Structural equality of range expressions.** Two range axioms whose class expressions are
   syntactically identical but written with different blank nodes must compare **equal** in the
   range/composition gate, and so must **permuted operands** (`A ⊓ B` vs `B ⊓ A`) and nested vs
   flattened intersections. Comparing RDF node identity, or list order, rejects a valid ontology
   ([§6.3](#63-normalization) steps 1–2).
11. **Built-in properties and implicit declarations.** An ontology mentioning `owl:Thing` without
   declaring it must gate cleanly, not be rejected for a missing declaration. An ontology using
   `owl:topObjectProperty` or `owl:bottomObjectProperty` must be enumerated **out-of-profile** — in
   particular `A ⊑ ∃owl:bottomObjectProperty.⊤` must yield exit `2`, never a report that `A` is
   satisfiable ([§5.2](#52-the-exact-v0-language)).
12. **`--strict` refusal.** With `--strict` and an out-of-profile construct present, assert
   `Fault::refused` carrying the omissions, exit `2`, and no report body — and assert `--strict`
   never converts a `2` into a `0` ([§9](#9-cli--interface-sketch)).
13. **ABox individual identity.** The [§5.2](#52-the-exact-v0-language) counterexample —
   `DisjointClasses(C,D)`, `range(r)=C`, `range(s)=D`, `r(a,b)`, `s(c,b)` — must report
   **inconsistent**. It is the smallest case distinguishing the direct-edge encoding from the
   existential one, and the existential encoding returns a confident *coherent* on it.
14. **`owl:Nothing` is never a finding.** Any ontology with a disjointness axiom must report an empty
   `unsatisfiable` unless a *named input class other than* `owl:Nothing` is genuinely unsatisfiable.
   Without this, `⊥ ∈ S(⊥)` holds by construction and `validate` exits 1 on everything
   ([§6.2](#62-data-model)).
15. **Coherence vs consistency.** Two fixtures: one **inconsistent** (and therefore incoherent —
   `incoherent := inconsistent ∨ unsatisfiable ≠ ∅` makes the converse fixture impossible, so do not
   look for a coherent-but-inconsistent case), and one **consistent-but-incoherent** (an
   unsatisfiable named class, no inconsistency). Both must exit `1` from the CLI; from the port the
   first gives `consistent: false`, the second `consistent: true` with non-empty
   `unsatisfiable_classes` ([§8.4](#84-the-moose-tboxreasoner-port)).
16. **Baseline diff safety.** With a deliberately incomplete baseline run, assert `subsumption_delta`
   is suppressed entirely rather than emitted partially, and that a subsumption entailed by both
   theories is never reported as new ([§6.7](#67-output--classification)).
17. **Edge halves.** For every edge-concluding rule (CR3, CR7), assert both `derived-succ` and
   `derived-pred` land in the same next-round delta, and that a consuming rule reading `preds`
   (CR4/CR5) fires. Emitting one half under-derives silently, so assert the *consequence*, not just
   the message count.
18. **Alignment tests.** Construct incoherent merges (disjointness violated through a mapping chain)
   and assert HOWL detects the incoherence and returns **the complete, canonically ordered family of
   inclusion-minimal repairs** with a `complete` search status — not "a correct minimal repair",
   which an implementation stopping at its first hitting set satisfies while violating M4's API
   contract ([§12](#12-milestones--acceptance-criteria)). Include a fixture whose sources are
   incoherent without any mapping, asserting `unrepairable-by-mappings`.
19. **Regression against GROWL.** Confirm HOWL's emitted `subClassOf`, fed to GROWL, materializes
   the expected enriched graph.

---

## 11. Repository layout

Mirrors GROWL (SLOP static lib + separate CLI executable + Rust/C FFI), depending on the sibling
`../slop-rdf`.

```
howl/
  SPEC.md                 ← this document
  README.md
  slop.toml               ← [project] howl, entry src/howl.slop, output build/libhowl.a, [verify] Z3
  src/
    howl.slop             ← library root / entry, and the public C API (`:c-name`)
    types.slop            ← Concept, Role, NormAxiom, Saturation, Derived, Profile, ReasonerConfig, results
    termstore.slop        ← input triples, interned per document
    decode.slop, owl2.slop ← RDF → RawAxiom, lossless (§6.3 steps 0–1)
    gate.slop             ← dispositions, RBox gates (regularity, range/composition), per profile
    canon.slop, naming.slop ← canonical forms and fresh names (§6.8)
    select.slop           ← profile selection and `auto` (§5.1)
    normalize.slop        ← `el`'s normal form (§6.3)
    saturate.slop         ← `el`'s fixpoint driver
    classify.slop, report.slop ← extraction and the canonical report (§6.7)
    kscnormal.slop, kscnames.slop, kscids.slop, kscsat.slop ← `el++`'s normal form, ids and engine (§5.4)
    rules/
      el.slop, premise.slop  ← `el`'s completion rules (CR1–CR7) and premise index
      ksc.slop, kscpremise.slop ← `el++`'s rules ([Krö10] Fig. 3) and premise index
      sriq.slop ...          ← `sriq`'s rules (§5.5), planned; its normaliser, chain elimination and engine get their own files
    test.slop
  cli/
    slop.toml             ← [project] howl-cli, entry main.slop, output build/howl
    main.slop
    tests/
  rust/                   ← the `howl` crate: a safe API over the public C API (§8.4)
  examples/c/             ← a C caller of the public API, and its sanitizer test
  include/howl.h          ← the public C API's header, generated by slop from src/howl.slop
  Makefile
  .gitignore
```

**`.gitignore`** mirrors GROWL: `build/`, `.slop-test/`, `__pycache__`, `target/`, `rust/csrc`.

---

## 12. Milestones & acceptance criteria

```mermaid
flowchart TB
  M0["M0 · types, front end, normalization"] --> M1["M1 · CR1–CR7, driver, verdict discipline"]
  M1 --> M2b["M2b · port adapter"]
  A["M2a · port amendments<br/>A1 provenance · A2 attestation<br/>A3 baseline · A4 probe readback"] --> M2b
  M2b --> M3["M3 · emit + GROWL round-trip"]
  M3 --> M4["M4 · alignment, minimal repair"]
  M4 --> M5["M5 · sriq<br/>closes the coverage gap"]
  style A stroke-dasharray: 4 3
```

*M2a is consumer-side work HOWL is blocked on — scheduled here so the dependency is visible.*

- **M0 — types & normalization.** `Node`/`RoleId`/`NormAxiom`/`Context`/`Saturation`/`Outcome`
  compile; the header pre-pass reconciles declared imports
  against the caller's attestation ([§6.3](#63-normalization) step 0); the
  [§5.2](#52-the-exact-v0-language) gate then decides its **three** categories over the remaining
  *logical* vocabulary (`Consumed` having been settled by the decode pass). **Range elimination
  lands here, not at M1** — it is part of normalization, and M0's accounting relation covers range
  axioms, which cannot be discharged without it — in-profile classified, inert dropped, everything
  else enumerated as
  out-of-profile. The front-end stage order of [§6.3](#63-normalization) is fixed here: header →
  decode-to-AST (building the input signature) → gate → normalize → initialize.

  **Accounting, not "one normal form per axiom".** Every accepted logical axiom must be discharged by
  *one* of: the `NormAxiom`s it produced, the initial `Derived` facts it produced, or a named
  semantics-preserving elimination that consumed it. Requiring at least one `NormAxiom` each — as an
  earlier draft did — is unsatisfiable for correct input: a standalone `range(r) ⊑ C` legitimately
  vanishes when no existential GCI or asserted edge uses `r`, and a role assertion becomes edge
  messages rather than a `NormAxiom` at all. Test the accounting relation, which is what the
  invariant was reaching for.

  Normalization is checked against **expected canonical `NormAxiom` fixtures**, plus the structural
  invariants (fresh nodes really are fresh; canonicalization is idempotent; accounting holds). Not "round-trips": normalization introduces fresh nodes and roles
  and there is no denormalizer, so a literal structural round trip is impossible, while a *semantic*
  round trip would need exactly the model-theoretic proof [§7](#7-verification--contracts) says
  contracts cannot supply. Semantic checking arrives at M1 as differential testing, not here.

  **Acceptance:**
  (a) a real annotation-heavy ontology gates cleanly, with no label or declaration triple reaching
  the out-of-profile list — get this wrong and nothing downstream ever classifies; (b) an ontology
  declaring an unattested import yields non-empty `coverage.omitted`, so the false pass through a
  dangling import is closed at the earliest possible point; (c) a class that is declared and
  otherwise unmentioned gets a context, because the registry is keyed on the input signature rather
  than on axiom occurrence. No reasoning yet.
- **M1 — v0 EL validator/classifier ("it's a DL reasoner").** Completion rules CR1–CR7 + saturation
  driver + unsat detection (`⊥ ∈ S(C)`), behind the
  profile-selection seam ([§5.1](#51-profiles-are-selectable)) with `profile-el` the only calculus
  wired in. **Acceptance:** (a) derives `Mother ⊑ Parent` from the §3.1 litmus; (b) matches ELK on
  the EL corpus (completeness), compared as *entailments* rather than serialized taxonomies, against
  a **capability-probed complete oracle per construct** — ELK for the confirmed common subset,
  HermiT (or another confirmed-complete reasoner) for the rest, with **range-bearing fixtures
  mandatory** rather than avoided ([§10](#10-testing-strategy)) — over inputs that clear the v0 gate
  with empty `coverage.omitted`,
  per [§10](#10-testing-strategy); (c) meets the **benchmark protocol** below; (d) **never reports
  *coherent* from a run that was not complete, while still reporting *incoherent* whenever a
  contradiction was proven — including under partial coverage** — the adversarial suite in
  [§10](#10-testing-strategy) is green; (e) **byte-identical reports across worker counts** at the
  same budget, including on budget-capped runs ([§6.8](#68-determinism-binding)); (f) **the ABox
  reduction's proof obligation is discharged** — a reviewed soundness/completeness argument for the
  direct-edge individual encoding (repeated-name identity, asserted edges, range seeding, and their
  interaction with role inclusions and chains), or a published reduction shown to apply directly.
  (d), (e) and (f) are not nice-to-haves: (d) is the difference between a validator and a
  validator-shaped thing that returns 0, (e) is what makes a report hashable into a durable verdict,
  and (f) is what keeps "sound and complete" honest — [§7](#7-verification--contracts) lists that
  obligation as **owed**, and an acceptance list that never mentions it lets M1 ship with a
  model-theoretic hole the spec itself flagged. Until (f) is met, ABox support ships *outside* the
  sound-and-complete v0 claim rather than inside it.

  **Status: all six met; M1 is complete.** (f) is discharged by
  [§5.3](#53-the-abox-reduction-is-sound-and-complete), reviewed 2026-09-30, so ABox support is
  inside the claim. Writing it found four soundness defects in the fresh-name keys and the
  `AllDisjointClasses` decode, fixed with a fixture each.

  > **Benchmark protocol (replaces "a small multiple of ELK").** That phrase was not a criterion —
  > it named no corpus version, no hardware, no worker count, and no measurement boundary, so it
  > could not be passed or failed. Concretely: **corpus** — GO and GALEN at pinned release versions,
  > recorded in the repo *together with their v0 projections and hashes*
  > ([§10](#10-testing-strategy)), plus SNOMED CT if a licence is available; note "GALEN" names several
  > ontologies of wildly differing difficulty, so the variant is part of the pin. **Benchmark against
  > ELK only over the capability-probed common subset** — range-bearing entries are timed separately
  > against a confirmed-complete oracle, since comparing HOWL doing the work against ELK skipping it
  > measures nothing. **Measurement** —
  > wall-clock of classification only, excluding parse and serialization, measured separately from
  > end-to-end; median of 5 runs after 1 warm-up, single machine, worker count fixed at 4 and
  > reported alongside. **Threshold** — within **5×** ELK's time on the same corpus and machine,
  > with ELK's own numbers regenerated rather than quoted from the literature. 5× is a starting
  > line, not a target: it is loose enough to be achievable for a first implementation and tight
  > enough that a wrong data structure fails it.
  >
  > **How the protocol is pinned** (M1 slice 6, `bench/bench.py`, results in `bench/results.txt`):
  > - **Classification window: axioms in hand to taxonomy, on both sides.** For the oracle it is
  >   reasoner creation + the consistency check + `precomputeInferences`, over an `OWLOntology` its
  >   untimed parse built. The OWL API's parse does the text *and* the RDF-to-OWL mapping
  >   (reification, lists, class expressions); ELK then loads, normalizes and indexes the axioms
  >   lazily at the first query, and HermiT in its constructor, inside the window. For HOWL it is
  >   `prepare_ms + reason_ms`: gate, normalize, rename, initialize, premise index, saturation and
  >   extraction, over the axioms its untimed parse and decode built. HOWL's decode (triples →
  >   axioms) is the counterpart of the OWL API's mapping, so it is outside the window as that is.
  >   It is recorded beside the window (`howl_decode_ms`), never hidden. Until M1 slice 6b the
  >   window included decode, which charged HOWL for work the oracle was not charged for.
  > - **Which oracle.** The routing `make diff-corpus` recorded. ELK times GO and EL-GALEN, and only
  >   those are gated. HermiT times the range-bearing RO and OBI, with the result reported, not gated.
  > - **Runs.** HOWL's runs are separate processes. The oracle's share one JVM, so its measured runs
  >   are JIT-warm. The machine's load average is recorded at the start and end of each run.
  > - **Every timed run reproduces the certified answer.** HOWL's report must hash to the
  >   differential's `howl-report`, with `termination fixpoint` and `omitted 0`. The oracle's
  >   entailment lines must hash to `oracle-entailments`. A timing is always of the exact input and
  >   answer the differential certified clean.
  > - **The certified input and answer, every run.** The input must first pass `make diff-corpus`'s
  >   content check (ground, blank-node count and structure against the pinned projection).
  > - **Status: met.** EL-GALEN is at 3.1× and GO at 0.8× (`bench/results.txt`; ELK's time varies
  >   more between benches than HOWL's). With decode still
  >   inside the window they were 6.1× and 5.05× after slice 6b and slop's map and lazy-collection
  >   work (slop-lang/slop#205, #217), down from 30.1× and 19.2× at S6a. Slice 6b's changes: each
  >   rule join done once from its cheaper side, HOWL's own triple store, a parallel round barrier,
  >   saturation over renamed nodes, the axioms-in-hand boundary, and role inclusions matched
  >   through the told closure.
- **M2a — port amendments.** Land A1–A4 from [§8.5](#85-required-port-amendments) on the consumer
  side. Not HOWL work, but HOWL work is blocked on it, and it is listed as a milestone so the
  dependency is scheduled rather than discovered. **Acceptance:** `TBoxInput` carries per-document
  provenance and a closure attestation; a baseline channel and probe readback exist.
- **M2b — the port adapter.** FFI + a `TBoxReasoner` implementation registering honestly as
  `BoundedDl` ([§8.4](#84-the-moose-tboxreasoner-port)); `Outcome` → `TBoxReport` mapping with
  canonical ordering. `subsumption_delta` and probe readback are **in scope only if A3/A4 landed**
  — not "delivered as unavailable", which the current field types cannot express
  ([§8.5](#85-required-port-amendments)). **Acceptance:** HOWL replaces the stub with no regression on the
  checks the stub decided *soundly* — told subsumption, told disjointness — and instance-bearing
  deltas reach a verdict for the first time.

  > **Two stub checks are deliberately NOT preserved, because they are unsound.** The stub reports
  > `consistent = false` for (a) `rdfs:subClassOf` cycles and (b) a property carrying two
  > told-disjoint domains or ranges. Neither is a DL contradiction: a subclass cycle forces class
  > *equivalence*, and a property with incompatible domains is merely necessarily *empty* — an
  > ontology asserting both is perfectly consistent. The stub's own source calls the first an
  > "implementation choice, not spec text". Reproducing them would mean either HOWL is unsound under
  > its own [§6.2](#62-data-model) definitions, or `consistent` stops meaning `!inconsistent`.
  >
  > So: cycles and incompatible domain/range become **modelling lints** — reported in their own
  > channel, never folded into `consistent` or `unsatisfiable`. A property with contradictory
  > domains does surface as an unsatisfiability *when* something forces it to be non-empty (an
  > assertion, or an existential requiring a successor), which is the sound version of the same
  > check and is derived rather than special-cased. Flag this to the consumer before the swap: it is
  > a deliberate behaviour change, and a verdict that used to Fail will now Pass with a lint.
- **M3 — emit + GROWL round-trip.** Turtle emission of the inferred hierarchy; `classify --emit`
  feeds GROWL; round-trip test green.
- **M4 — alignment.** `align-check` merged-coherence + minimal repair; alignment test suite green.

  > **What "minimal" means** — settled here because M4's acceptance is untestable without it, and
  > three defensible readings give three different algorithms. HOWL computes **all inclusion-minimal
  > repairs** (minimal hitting sets over the justification sets), not one repair and not a
  > minimum-cardinality repair: returning one hides the steward's actual choice, and
  > minimum-cardinality silently prefers removing a single high-value mapping over two trivial ones.
  > Only *mappings* are removable — axioms from either input ontology are fixed, since repairing a
  > source ontology is a different operation with different consent. Output is **sorted by
  > cardinality then lexicographically by their sorted `AxiomRef`s** ([§6.2](#62-data-model)) —
  > *not* by "mapping IRI", since an OWL mapping axiom need not be a named resource and often is
  > not. This makes ties deterministic
  > without inventing a confidence metric HOWL has no basis to supply. A consumer with mapping
  > confidences ranks the returned set itself — that is a policy judgement, and pushing it into the
  > reasoner would bake one deployment's weighting into the engine.
  >
  > **"All" needs its own coverage and termination axes, exactly as classification does.** Repair
  > search has two phases that can each run out of budget — enumerating minimal justifications, then
  > computing hitting sets over them — and neither is covered by the saturation budget. Without a
  > status, returning one repair or a prefix after exhausting resources silently satisfies an API
  > that promised *all* of them, and an empty list ambiguously means "none exists" or "none found
  > yet". So a repair result carries:
  >
  > | Field | Meaning |
  > |---|---|
  > | `repairs` | the inclusion-minimal repairs found, canonically ordered |
  > | `coverage` / `termination` | as [§6.2](#62-data-model), but for the *search*. **`complete` is the conjunction of all four phases**, not just the first: (i) minimal-justification enumeration exhaustive, (ii) hitting-set enumeration exhaustive, (iii) candidate-verification queue drained, (iv) every classification used to establish repairhood or minimality itself `complete`. Any phase capped ⇒ the whole search is incomplete |
  > | `unrepairable-by-mappings` | set when the merged theory is incoherent with **all** mappings removed, i.e. the fixed union is incoherent and no mapping-only repair exists (even if its sources are individually coherent) |
  > | `already-coherent` | set when the merge needs no repair at all |
  >
  > `already-coherent` exists so that `repairs` never has to carry the ambiguity: mathematically the
  > complete family for a coherent merge is `{∅}` — the singleton containing the empty repair — and
  > an implementation returning `[]` for "nothing to do" is indistinguishable from one returning
  > `[]` for "found nothing yet". With the flag, `repairs` is `[]` in both cases and the flag says
  > which. M4 carries a fixture for it.
  >
  > Only a `complete` search may describe its output as *all* minimal repairs. An incomplete search
  > may return **individually verified minimal repairs**, with family completeness false, separately
  > from **unverified candidates**. **A hitting set over an
  > incomplete set of justifications is not a repair** — it need not hit a conflict that was never
  > enumerated, so applying it can leave the merged theory incoherent. Promotion from candidate to
  > repair requires two verifications, neither optional:
  >
  > 1. **Re-classify** the theory with the candidate's mappings removed and confirm a `complete`,
  >    coherent outcome. Only then is it a repair.
  > 2. **Minimize by deletion** — for each mapping in the candidate, confirm that putting it back
  >    makes the theory incoherent again. Otherwise the candidate is not inclusion-minimal.
  >
  > Both verifications consume budget and can themselves be capped, which is why they are phases
  > (iii) and (iv) above. Defining completeness off justification enumeration alone — as an earlier
  > draft did — lets a capped hitting-set pass, or a half-verified candidate list, be returned
  > labelled *all* minimal repairs. That is the same false-success this section exists to prevent,
  > one level further in.
  >
  > `unrepairable-by-mappings` follows the verdict rule rather than overriding it: it may be set
  > whenever the mapping-free run **derives** incoherence, complete or not, since a derived
  > incoherence is definitive under monotonicity ([§6.2](#62-data-model)). Demanding completeness
  > here would suppress a *proven* "no mapping-only repair exists" merely because an unrelated axiom
  > was out-of-profile — the false-fail mirror of the error the rule exists to prevent. Completeness
  > is required only for the opposite conclusion: declaring the mapping-free theory **coherent**,
  > and so some repair to exist, is a claim about absence. The M4 test asserts the **entire expected repair family**, not one member —
  > "returns a correct minimal repair" is satisfiable by an implementation that stops after the
  > first, which is precisely the thing that needs testing.

  **M4 implementation contract (accepted 2026-10-27).** The graph is authoritative:
  Requirement `https://moosedev.dev/kg/Requirement/ffccd05e-09c8-40fa-9843-c784cb82dcb9` and
  ArchitecturalDecision `https://moosedev.dev/kg/ArchitecturalDecision/7a3f3f63-daeb-417e-afb6-d902f3803785`.

  Let `B` be the fixed sources and imports, and `M` the canonically indexed removable mapping
  axioms. A conflict is an inclusion-minimal `J ⊆ M` such that `B ∪ J` is incoherent. This is a
  justification **relative to B**, sufficient for all mapping-only repairs; full axiom explanations
  stay post-M4. Preserve the original signature and declarations in every subset.

  - **Input and identity:** named documents have unique absolute source IRIs and fixed/mapping
    roles. Only completely decoded logical OWL axioms become removal units. Unsupported RDF and
    data forms without OWL axiom identity remain explicit coverage gaps. Declarations, imports,
    annotations and fixed logical axioms are never removal units. Annotation variants collapse
    within a source; equivalent occurrences in distinct sources remain distinct. The front end
    retains axiom anchor ownership and removes only scaffolding exclusively owned by removed
    axioms, then recomputes decoding/data preprocessing, the gate and normalization. Reification
    deduplication includes source document identity.
  - **Oracle and search:** exact subset results are cached. A definitive incoherence can drive
    search; coherence needs empty omissions and fixpoint. Conflicts are certified with a complete
    incoherent retained set and complete coherent single-deletion checks. Deterministic block
    deletion shrinks conflicts. An exclusion tree visits sets by cardinality then lexicographic
    index order, branching on each member of a certified conflict. Hitting-set DFS branches on
    the first unhit conflict and emits only inclusion-minimal transversals. Verification requires
    complete coherence after removal and complete incoherence for every single reinsertion.
    If conflict discovery is incomplete and B is completely coherent, verification first tries
    minimizing the remove-all candidate. Unknown classifications never count as coherent.
  - **Why exhaustive:** for any distinct minimal conflict K, a discovered minimal conflict J has
    a member outside K; excluding that member leaves K in a child. Thus exhausting the exclusion
    tree discovers all minimal conflicts. Repairs are exactly the hitting sets of those conflicts;
    minimal transversal enumeration plus independent candidate checks establishes the entire
    minimal repair family. Single-deletion/reinsertion checks suffice because incoherence is
    monotone over the retained fixed signature.
  - **Deterministic budgets:** defaults are 128 conflict classification cache misses, 100,000
    conflict child attempts, 100,000 hitting-set child attempts, and 128 verification cache misses.
    Preflight classifies the merge and fixed background at most once each. Charge child attempts
    before allocation, duplicates included; cache hits do not spend classification allowances.
    Zero is valid; negatives are refused. Each classification also keeps the existing round and
    engine bounds. Discovery caps do not consume verification allowances. Cancellation returns
    a fault without a result; the engine never reads a clock.
  - **Interfaces:** `align-encoded` is shared by CLI, generated C (`howl_run_align`) and Rust
    (`Reasoner::align` / `align_cancellable`). Named input documents are added through
    `AlignmentInput` in Rust or named with `howl_input_set_document` in C. `RepairOptions` is
    additive; existing `Options` and opaque handle layouts are unchanged. The original merge's
    verdict determines CLI exit status, even when a repair is found. No input file is rewritten.
    The consumer-owned port adapter and M3 emission are separate work.
  - **CLI:** `align-check LEFT RIGHT MAPPINGS [--repair] [-I FILE]...`, with existing profile,
    worker, strictness and round flags. `--left-source`, `--right-source`, `--mapping-source`
    override default absolute file IRIs. Search options are `--conflict-calls`, `--conflict-nodes`,
    `--hitting-nodes`, `--verification-calls`. The `howl-repair 1` block carries source-aware
    mapping identities, verified repairs, separately labeled candidates, search omissions,
    phase exhaustion/caps/unresolved checks, work counts and terminal flags. Timing and peak
    memory are stderr-only.
  - **Acceptance:** `make alignment-test`, `make alignment-oracle`, C/Rust API tests, existing
    regression and verification gates. `make alignment-bench` uses pinned full BFO/CCO under
    explicit sriq at W=4, with 32 mappings, two overlapping conflicts, and repairs of cardinality
    one and two. HermiT checks all eight subsets of the three conflict-bearing mappings; the
    other 29 mappings are tautological subclass axioms. One warm-up, then three measured runs:
    median ≤600 seconds and every peak ≤8192 MiB. The benchmark records source/mapping/binary/
    report hashes and verifies every timed repair family before recording success.

- **M5 — `sriq` (`--profile sriq`, [§5.5](#55-the-sriq-calculus)).** The SRIQ object fragment
  with an ABox, on [Sim12]'s chain elimination and [TGH21]'s calculus.

  **This is where the first consumer's coverage gap actually closes.** 33 `owl:inverseOf` uses in
  its corpus are out-of-profile until then, so `el` buys instance-bearing verdicts and range
  coherence, not a clean pass on its own theory. BFO and CCO, whose taxonomies `el` already gets
  right, become *certifiable*.

  M5 is met when all eight hold:
  - **(a) The specification is accepted.** §5.5 and the data lemma are signed off by adversarial
    review and accepted by the owner, and their Requirements and Constraints are in the graph.
  - **(b) Faithfulness.** Every rule function carries its contracts, each seen to fail under
    mutation, or an explicit owed row in [§7](#7-verification--contracts). The engine answers every
    class of every fixture as the literal reference evaluator does, and the reference's trivial,
    eager and cautious runs agree wherever each completes (§5.5: trivial can end n/a when Nom
    recurses).
  - **(c) Differential.** HermiT agrees on consistency and on every ordered pair of named classes,
    for BFO-core, CCO and RO, ABoxes included. Sequoia, run as a pinned external process, agrees on
    their TBoxes. Every oracle is capability-probed per construct (Constraint b293cf6e).

    *Amended 2026-10-13 (owner): OBI is recorded as out of reach for this calculus.* Its `sriq`
    projection's Run H passes the clause budget: at round 7 the store grows from 716k to 1.35M
    clauses, with 5,284 contexts of about 31 bodiless clauses each. HermiT classifies it in about
    4 s, and is its reference. Sequoia 0.6.1, the calculus's own implementation, did not finish in
    30 minutes (graph Consequence bbb60fcb). `auto` steps down from it
    ([§5.1](#51-profiles-are-selectable)), and an explicit `--profile sriq` reports it
    inconclusive.

    *Measured 2026-10-13: the budget leaves RO short too.* RO's `sriq` projection reaches HermiT's 275
    subsumptions, but one of its runs passes the clause budget, so it ends at `resource-limit` (24 s, 3.4 GB at
    1,000,000).
    Unbudgeted, it completes and equals HermiT (54 s, 10 GB). (c) for RO therefore waits on a larger budget or a
    leaner store.

    *Decided 2026-10-14 (owner): keep the budget and ship.* The budget stays at 500,000 (AD 0345ae3e), and 0.4.0
    ships with RO inconclusive under `sriq`. `auto` steps down to `el++`, whose run omits RO's inverses and so is
    inconclusive too (measured 2026-10-14: 4 s, 3.35 GB).

    *Measured 2026-10-14: RO's stores are almost all copies of `v_⊤`'s facts.*
    - **The source is S1.** Chain elimination turns RO's working form (2,171 lines) into 20,346 fresh names and
      32,842 `∀` axioms, and `v_⊤` derives 14,689 facts `⊤ → A(x)` on those names.
    - **Run H** stores 889,500 clauses: `v_⊤`'s 14,689 again in each of its 59 query contexts (866,651 in all), and
      only 8,160 of their own.
    - **Run C**'s root holds 588,611 clauses, 97.3% of them `v_⊤`'s facts at each of its 39 constants. The clause
      cap reads the view's total, which counts G once more in every context but the root, so Run C stands at
      3,589,066 against a store of 663,326.
    - **Slice 10 does not change this.** It runs the same per-instance work in parallel and stores the same
      clauses (R6), so RO passes the budget at every worker count.
    - **What would: both of two changes.**
      - The store holds `v_⊤`'s facts once, as the shared ground view holds G. Run H would then store about
        23,000 clauses.
      - The cap counts what is stored, not what the view stands for. It reads the view's total on purpose, so
        that the engine stops where the literal reference does. With today's reading, shared facts would still
        count once per context.

      Each needs its own slice and proof, and the owner chooses.
  - **(d) Conformance.** The approved Direct-Semantics W3C tests whose constructs are all in `sriq`
    run with 0 FAIL.
  - **(e) Fuzzing.** `abox-fuzz --profile sriq` matches HermiT on generated ontologies that use
    inverses, functionality, counting, unions, `SameIndividual`/`DifferentIndividuals` and negative
    assertions.
  - **(f) Determinism.** Every cap from 0 to R, at W ∈ {1, 2, 4, 8}, gives identical reports, and a
    shuffled `Δ` changes nothing (S6).
  - **(g) BFO and CCO pass.** `howl validate --profile sriq` exits 0 on both.
  - **(h) Performance is recorded** against HermiT and Sequoia. The target is set at the
    feasibility checkpoint, which may also stop and re-plan the program.

  **Status at 0.4.0 (2026-10-14): (a), (b) and (d)–(g) are met; (c) is met for BFO-core and CCO; (h)
  is open.** The owner chose to release `sriq` with RO's (c) and (h) still open, and the CHANGELOG
  says so. M5 is complete when RO meets (c) and (h) is recorded.

  It is built in slices on the `sriq` branch, as `el++` was (owner's plan, 2026-10-10; AD
  00b7c42d):
  1. the specification: §5.5 and the data lemma;
  2. `horn-sriq` dropped from every surface;
  3. the data lemma, implemented in every rung;
  4. the `sriq` gate and census;
  5. S0, S2 and S5: the working form, the normal form and ids from content;
  6. S1, chain elimination, and the normaliser differential against HermiT;
  7. the clause language (dense ids, Table 1 expanded into DL-clauses), the context order, `∈̂`
     and the commit's `min`, and Table 2's rules with their contracts;
  8. the context structure, triggers and strategies, Table 3's rules, Λ, S4's read-off, and the
     literal reference evaluator with a HermiT leg;
  9. a single-threaded prototype of S6's rounds, and the feasibility checkpoint ((h));
  10. the parallel engine;
  11. wiring. The owner put this before 10, since CCO already passes (g) single-threaded:
     11a, the production run; 11b, selectable everywhere with `auto`'s step-down; 11c, the
     harnesses' evidence.

  Each slice's SPEC amendments ship in the PR that implements them.
- *Earlier rungs and plans:*
  - **`el++`** was specified in [§5.4](#54-the-el-calculus) and built in slices:
    1. decode fixes;
    2. a profile-aware gate and census;
    3. the Ksc normaliser;
    4. the rules with their contracts, with a single-threaded prototype engine and the literal
       reference evaluator;
    5. the engine;
    6. wiring.

    It has been selectable as `--profile el++` and by `auto` since 2026-10-02.
  - **`horn-sriq`** was dropped on 2026-10-08 ([§5](#5-fragment-roadmap)).
  - **The approximation mode** is shelved.
  - **`sroiq`** is not planned ([§5](#5-fragment-roadmap)).

---

## 13. Execution trigger

> **Status update: the trigger has fired.** The list below was written assuming HOWL's demand would
> come from Trivyn's generation/alignment stages. It arrived from a different direction — MOOSE's
> Living Ontology needs the engine now ([§8.4](#84-the-moose-tboxreasoner-port)) — so the
> plan-on-the-shelf posture no longer holds. The original triggers are retained below because they
> remain valid *additional* reasons, and because the contrast is informative: the consumer that
> actually materialized was a **platform capability with a stub in production**, not a pipeline
> stage. Weight that when reading the rest of this section.

**Trigger 0 (live) — a consumer is stub-gated in production.** MOOSE's TBox validation stage ships
an honest bounded stub in place of a real engine. Two concrete ceilings follow, and neither is
removable by any other means:

- **Instance-bearing changes cannot pass.** The stub reports every assertion-bearing delta as
  inconclusive, so the promotion path is restricted to annotation-only changes. HOWL v0's
  individuals-as-concepts encoding ([§5.2](#52-the-exact-v0-language)) is what lifts this.
- **Dual-engine attestation cannot exist.** The agreement stage needs a second real engine to
  cross-check against; with a stub there is nothing to compare
  ([§8.4](#84-the-moose-tboxreasoner-port)).

This is a stronger trigger than the three below, because the cost of *not* building is being paid
continuously by a shipped system rather than deferred until a pipeline stage matures.

**The original (Trivyn-side) triggers**, still valid, none yet fired:

- The **ontology generator** begins emitting *defined* classes (necessary-and-sufficient
  conditions), so that inferred hierarchy ≠ asserted hierarchy becomes worth diffing.
- The **alignment** stage needs *automated minimal repair* (not just detection), or mappings begin
  interacting with existential structure — which tends to arrive *before* the generation trigger,
  because combining ontologies surfaces incoherence sooner than authoring one does.
- An incoming external ontology in Trivyn's pipeline is itself defined-class-heavy (SNOMED/OBO
  territory).

For Trivyn specifically, GROWL + its `--validate` smoke test remains the correct, sufficient tool
until one of those fires. That is now a statement about Trivyn, not about whether to build HOWL.

---

## 14. Non-goals

- **Not** a replacement for GROWL. GROWL remains the production RL materialization/enrichment engine.
- **Not** a tableau reasoner. No model construction, backtracking, or blocking.
- **Not** OWL 2 Full, rule extensions (SWRL), or datatype reasoning. No rung has a concrete domain.
  The property axioms of *idle* data properties, and the string and date-time assertions and ranges
  of *literal-asserted* ones, are inert by the data lemma ([§5.2](#52-the-exact-v0-language)), because
  they provably change no answer. Every other datatype
  axiom is enumerated as out-of-profile, and the consumer partitions those off and keeps its own
  told-coherence side-check rather than HOWL growing a concrete domain to absorb them. Keeping the language honest is worth more here than
  absorbing one more construct.
- **Not** an ABox-scale query engine. HOWL classifies TBoxes and checks coherence; bulk ABox
  materialization stays GROWL's job.
- **Not** an OWL 2 DL reasoner. `sriq` ([§5.5](#55-the-sriq-calculus)) is scheduled, but it is the
  SRIQ *object* fragment. OWL 2 DL is SROIQ**(D)**, so class nominals, datatypes and keys would all
  have to land before the unqualified phrase is earned ([§3.2](#32-terminology-discipline)).

---

## 15. Open questions

1. **Generic driver vs. shared skeleton.** Does SLOP support generics / higher-order enough to make
   `saturate` a literally-parameterized driver over the fact type, or is it a copied control
   skeleton per engine? Resolve early — it determines the shared-lib boundary in [§8](#8-relationship-to-growl).
2. **Where does the shared substrate live?** New `slop-reason-core` lib, or promote it inside
   `slop-rdf`, or a `howl`/`growl` common crate? Affects both repos.
3. ~~**Nominals & EL++ extras.**~~ **ANSWERED — no nominals in v0; ranges pulled in.** A construct
   census over the first consumer's corpus found zero `ObjectHasValue` and no nominal use (only
   inert `owl:NamedIndividual` declarations), so the construct that would have broken
   [§6.6](#66-parallelism-context-based)'s context independence is not needed. (`sriq` reopens this
   for itself: its ABox brings a root context that exchanges clauses with every context reaching an
   individual. [§5.5](#55-the-sriq-calculus) S6's barrier rounds keep that deterministic. `el` and
   `el++` are unaffected.) Range restrictions
   went the other way — 90 uses, and the stub HOWL replaces already decides range coherence — so
   they moved **into** v0, handled by the published elimination construction rather than a new
   rule ([§5.2](#52-the-exact-v0-language)). Concrete domains stay out; the
   consumer partitions datatype axioms and keeps a told-coherence side-check rather than HOWL
   growing a concrete domain. Revisit only if a later consumer's census differs.
4. **Justification computation.** **M4 chooses black-box classification** to enumerate minimal
   mapping conflicts relative to fixed sources. It does not minimize source axioms or add full
   source-axiom explanations; those remain post-M4. Tracking provenance in `Derived` would require
   changes to all three calculi and their contracts. **Design for widening:** the port's out-of-profile and
   evidence fields are opaque descriptions today, sized to one consumer — yet steward-facing
   ratification is the natural consumer of MUPS ("*these two delta axioms conflict with this
   committed disjointness*" beating "*your delta broke something*"). Keep the report shape able to
   grow a justification channel without breaking it.
5. ~~**FFI surface.**~~ **ANSWERED — yes, day one.** The port
   ([§8.4](#84-the-moose-tboxreasoner-port)) *is* the integration surface, and it is a Rust host
   calling into a C-compiled engine on blocking tasks under a host watchdog. Input crosses as a
   verified in-memory triple buffer, never a store handle; the adapter must be `Send + Sync`. The
   CLI remains useful for CI and standalone runs but is not how the first consumer calls HOWL. Mind
   the `ffi-abi-sync` gotcha recorded in GROWL's memory.
6. **Incremental classification.** ELK supports incremental reasoning. **Upgraded from "would
   benefit" to a want (for `el` first):** every validation in the first consumer is a small delta against a
   large committed TBox, and the port's `subsumption_delta` field asks for exactly this shape. v0
   serves it as classify-baseline + classify-candidate + diff, which EL's speed makes viable — so
   this is a performance want, not a correctness blocker. The hard part when it does land is
   **deletion**: retracting an axiom can un-derive conclusions, which monotone saturation does not
   do for free, and `sriq`'s store also deletes subsumed clauses (S6), which makes retraction
   harder still.
7. ~~**Does SLOP's `@post` support quantifiers?**~~ **ANSWERED — yes, for loop-free rules.**
   `forall`/`exists` over `$result` translate, and since slop-lang/slop #166 and #170 a result
   built by guarded pushes with no loop is modelled exactly and a contract can `match` a union's
   payloads, so both faithfulness directions are *proved* on the five loop-free rule functions,
   with the rule signatures unchanged. Neither fallback (witnesses, bound-unrolling) was needed.
   What remains open is narrower: the **four loop rules**, whose emitted lists the exact model
   does not follow. Their properties stay owed in [§7](#7-verification--contracts); proving them
   needs a loop model in the prover or a `@loop-invariant` per rule.

---

## 16. Glossary & references

**Glossary.**
- **TBox / RBox / ABox** — terminological (class) axioms / role axioms / assertional (individual) facts.
- **Classification** — computing the complete subsumption (subclass) hierarchy.
- **Primitive vs. defined class** — asserted necessary conditions only vs. necessary-and-sufficient
  (`≡`) conditions; defined classes are what require DL reasoning.
- **Consequence-based (CB)** — derive entailments forward by saturation; contrast tableau (refutation
  by model construction).
- **Completion rules** — the inference rules of a CB calculus (`el`: CR1–CR7, [§6.4](#64-completion-rules); `el++`: [Krö10] Fig. 3; `sriq`: [TGH21] Tables 2–3).
- **Context clause / context structure** — `sriq`'s unit of storage: clauses `Γ → Δ` over the terms
  `x`, `y`, `f(x)` and constants, held per context; contexts are created on demand by an expansion
  strategy, plus one root context for individuals ([§5.5](#55-the-sriq-calculus)).
- **Chain elimination** — rewriting complex role inclusions into GCIs over fresh concepts ([Sim12]),
  preserving every consequence over concepts, simple roles and individuals.
- **`S(C)` / `R(r)`** — subsumer sets / role-edge relation, the core CB EL data structures.
- **Horn fragment** — no disjunction in consequents. `el` and `el++` are Horn. `sriq` is not, yet its
  calculus is still deterministic saturation with no case splits.
- **MUPS / justification** — a minimal axiom set responsible for an (un)satisfiability, used for repair.

**References.**
- Baader, Brandt, Lutz. *Pushing the EL Envelope.* IJCAI 2005. (EL++ and the CEL completion rules —
  note its numbering: role hierarchy/composition are CR10/CR11, [§6.4](#64-completion-rules).)
- Baader, Brandt, Lutz. *Pushing the EL Envelope Further.* OWLED 2008. (**The range-restriction
  extension and the `X_{r,D}` elimination construction** — [§6.3](#63-normalization). The 2005 paper
  does not cover ranges; citing it for them was an error in an earlier draft.)
- Kazakov, Krötzsch, Simančík. *The Incredible ELK.* J. Automated Reasoning 2014. (ELK; parallel CB EL.)
- Kazakov. *Consequence-Driven Reasoning for Horn SHIQ Ontologies.* IJCAI 2009. (Cited by an earlier draft for v1; no rung uses it.)
- Bate, Motik, Cuenca Grau, Tena Cucala, Simančík, Horrocks. *Consequence-Based Reasoning for
  Description Logics with Disjunctions and Number Restrictions.* JAIR 63, 2018. (ALCHIQ+; the constant-free case of [TGH21].)
- Tena Cucala, Cuenca Grau, Horrocks. *Pay-as-you-go consequence-based reasoning for the description
  logic SROIQ.* Artificial Intelligence 298 (2021), 103518. (`sriq`'s calculus,
  [§5.5](#55-the-sriq-calculus); Sequoia.) Its IJCAI 2018 version is arXiv:1805.01396.
- Simančík. *Elimination of Complex RIAs without Automata.* DL 2012. (`sriq`'s chain elimination,
  [§5.5](#55-the-sriq-calculus) S1.)
- Kazakov, Krötzsch, Simančík. *Practical Reasoning with Nominals in the EL Family of Description
  Logics.* KR 2012. (ELK's nominal calculus, complete for ELO only; the nominal counterexample
  [§5.3](#53-the-abox-reduction-is-sound-and-complete) routes around.)
- Krötzsch. *Efficient Inferencing for the Description Logic Underlying OWL EL.* Technical Report
  3005, Institute AIFB, KIT, 2010; short version *Efficient Inferencing for OWL EL*, JELIA 2010.
  (**The `el++` calculus**: Ksc, Theorem 2, [§5.4](#54-the-el-calculus).)
- Jiménez-Ruiz, Cuenca Grau. *LogMap: Logic-based and Scalable Ontology Matching.* ISWC 2011. (alignment repair precedent.)
- W3C. *OWL 2 Web Ontology Language Profiles* (EL, QL, RL) and *Direct Semantics* — which
  **extends** SROIQ and interprets the structural language directly, including keys and punning.
  Not an equality ([§3.2](#32-terminology-discipline)).
- W3C. *OWL 2 Structural Specification* §11.2 (property-hierarchy restriction) and
  *Mapping to RDF Graphs* (the axiom surface the [§5.2](#52-the-exact-v0-language) matrix must
  cover).

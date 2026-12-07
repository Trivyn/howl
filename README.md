# HOWL

**HOWL classifies OWL ontologies.** Given an ontology in Turtle, it computes the complete
subsumption hierarchy, finds every unsatisfiable class, and says whether the ontology is coherent.
That includes the subsumptions that follow from *defined* classes, which forward-chaining (OWL 2 RL)
materialization cannot see:

```turtle
:Parent owl:equivalentClass [ owl:intersectionOf ( :Person [ owl:onProperty :hasChild ; owl:someValuesFrom :Person ] ) ] .
:Mother rdfs:subClassOf     [ owl:intersectionOf ( :Person [ owl:onProperty :hasChild ; owl:someValuesFrom :Person ] ) ] .
```

From these two axioms HOWL derives `Mother ⊑ Parent`. The only route to that conclusion runs through
the existential on `Parent`'s *defining* side, so a rule engine that materializes forward never
finds it.

HOWL is a consequence-based reasoner for the OWL 2 EL family and, under `--profile sriq`, the SRIQ
object fragment. It is written in
[SLOP](https://github.com/slop-lang/slop) and compiled to C. It is the sibling of
[GROWL](https://github.com/Trivyn/growl), which materializes OWL 2 RL; the two compose through RDF.

## Quick start

Each [GitHub release](https://github.com/Trivyn/howl/releases) has the `howl` binary and the C
library for linux-x86_64, macos-arm64 and windows-x86_64 (built with MinGW-w64, so its `libhowl.a`
links with MinGW toolchains; on MSVC, the crate builds the C with clang-cl). From Rust, use the
[`howl-reasoner`](https://crates.io/crates/howl-reasoner) crate ([below](#rust)). Anywhere else,
HOWL builds from the committed C with nothing but a C compiler:

```sh
make                 # builds ./build/howl
./build/howl validate ontology.ttl
./build/howl --version
```

```
$ howl validate corpus/fixtures/v0/litmus.ttl
howl: 10 subsumptions, 0 unsatisfiable, 0 omitted
howl: coherent                                                    # exit 0

$ howl validate corpus/fixtures/v0/negation-superclass.ttl
howl: 11 subsumptions, 1 unsatisfiable, 0 omitted
howl: INCOHERENT                                                  # exit 1

$ howl validate corpus/fixtures/out-of-profile/union.ttl
howl: 7 subsumptions, 0 unsatisfiable, 1 omitted
  omitted: SubClassOf(http://example.org/t#C ObjectUnionOf(http://example.org/t#A http://example.org/t#B))
howl: INCONCLUSIVE — coverage gaps, this is NOT a pass            # exit 2
```

Add `--report` for the full result: the hierarchy, each unsatisfiable class and each omission, one
per line.

An import that isn't supplied is a coverage gap too, and `--strict` turns any gap into a refusal:

```
$ howl validate corpus/fixtures/hazards/unattested-import.ttl
howl: 6 subsumptions, 0 unsatisfiable, 1 omitted
  omitted: UnresolvedImport(http://example.org/does-not-exist)
howl: INCONCLUSIVE — coverage gaps, this is NOT a pass            # exit 2

$ howl validate corpus/fixtures/out-of-profile/union.ttl --strict
howl: refused (--strict), no report — 1 omitted
  omitted: SubClassOf(http://example.org/t#C ObjectUnionOf(http://example.org/t#A http://example.org/t#B))
                                                                  # exit 2
```

## Alignment and mapping repair

Check two sources together with a mapping document, then enumerate the complete family of
inclusion-minimal mapping removals:

```sh
howl align-check left.ttl right.ttl mappings.ttl --profile auto --repair
```

Source ontologies and supplied imports (`-I FILE`) stay fixed. A repair removes whole mapping
axioms, including every annotated occurrence of that axiom in the mapping document. Finding a
repair does not edit the input or change the original merge's exit code.

The `howl-repair 1` output distinguishes `verified-repairs` from unverified `candidates` and says
whether the family is complete. `already-coherent` means no removal is needed;
`unrepairable-by-mappings` means the fixed union itself is incoherent. Partial searches never
claim to have found all repairs.

`--conflict-calls`, `--conflict-nodes`, `--hitting-nodes`, and `--verification-calls` control separate
search allowances (defaults 128, 100000, 100000, 128). Existing per-classification round limits
still apply. `--left-source`, `--right-source`, and `--mapping-source` supply stable document IRIs
when output must remain identical after files move; otherwise source identities are absolute file
IRIs. `--timings` writes elapsed times and peak memory to stderr.

Rust exposes `AlignmentInput` and `Reasoner::align(&input, Some(RepairOptions::default()))`;
`None` performs the merged coherence check alone. C uses `howl_input_set_document` to name each
added document and `howl_run_align` to run it. All interfaces use the same SLOP implementation.
See [the C example](examples/c/alignment_test.c) and [Rust tests](rust/tests/alignment.rs).

## Verdicts and exit codes

| Exit | Verdict | Meaning |
|---|---|---|
| `0` | coherent | Checked completely, and nothing is wrong. **The only pass.** |
| `1` | incoherent | The ontology is inconsistent, or a named class is unsatisfiable. |
| `2` | inconclusive | Something could not be checked: an axiom HOWL does not reason over, an import you did not supply, or the round budget ran out. **Not a pass.** |
| `3` | error | A usage, parse or I/O failure. |

**Treat exit 0 alone as a pass.** A CI job that accepts `2` passes ontologies HOWL never fully
checked. Don't fold `2` into `1` either, or every ontology that uses an unsupported construct looks
broken.

**A finding beats incomplete coverage.** Adding back an omitted axiom can only add conclusions; it
never retracts one. So an incoherence found while part of the ontology was set aside is still an
incoherence, and HOWL reports `1`, not `2`. Only the *absence* of a finding needs complete coverage.

HOWL never silently drops what it cannot reason over. Every such axiom is listed as an omission, and
any omission makes an otherwise clean run inconclusive.

That includes a property used without a declaration: in `:A :editorNote "x"` an undeclared
`:editorNote` could be an annotation or a data property, and HOWL does not guess. It reports
`UndeclaredProperty(<iri>)` and reads the rest; declaring the property (for example
`:editorNote a owl:AnnotationProperty`) clears it.

## Using the CLI

```
howl validate <ontology.ttl> [--profile P] [--strict] [--no-imports] [-I FILE]...
                             [--report] [--timings] [--max-iterations N] [--workers N]
                             [--probe FILE]... [--ask-unsat C]... [--ask-sub A B]...
howl ask <ontology.ttl> [--profile P] [-I FILE]... [--probe FILE]... --ask-unsat C | --ask-sub A B ...
howl --version
```

- **`-I FILE`** loads an imported document and attests it. HOWL never fetches anything, so each
  `owl:imports` target must be passed as a file. One that isn't stays an omission
  (`UnresolvedImport`), and the run is inconclusive. The file must declare its `owl:Ontology` IRI,
  and its blank nodes are kept apart from the root document's. An import may name that IRI or the
  file's `owl:versionIRI`.
- **`--profile P`** picks the logic to reason in:

  | Profile | Logic | Status |
  |---|---|---|
  | `el` (default) | ELH⊥R+: EL with role hierarchies, ⊥, transitive roles and property chains, domains and ranges, ABox assertions, and `¬` in a superclass, domain or range | built |
  | `el++` | the OWL 2 EL object fragment: `el` plus nominals, `hasValue`, `hasSelf`, reflexive roles, individual equality and inequality, and negative assertions | built |
  | `sriq` | the SRIQ object fragment with an ABox: `el` plus inverses, `∀`, unions, full negation, qualified cardinalities and every OWL 2 DL property characteristic ([SPEC §5.5](SPEC.md#55-the-sriq-calculus)) | built; bounded by a clause budget, 500,000 by default and settable by a C or Rust host (a run that passes it is inconclusive) |
  | `auto` | the cheapest built profile that covers the whole ontology (else the one omitting the fewest axioms). If that is `sriq` and it passes its clause budget with nothing definitive, `auto` steps down to `el` or `el++` and says so on stderr | built |

  The report names the profile that ran. `el` and `el++` run in polynomial time, and `sriq` in
  exponential time at worst; that is why `el` stays the default. `horn-sriq` was dropped from the
  plan, since `sriq` covers its language at the same cost; asking for it exits 3 with a message
  saying so.
- **`--no-imports`** records that leaving the imports out is deliberate. It changes nothing in the
  result: an unattested import is still an omission, and the run still inconclusive.
- **`--strict`** refuses to run at all if anything would be omitted (exit 2, no report).
- **`--report`** prints the canonical report instead of the summary. It holds nothing that depends
  on the machine or the run (no timings, paths or worker counts), so it is byte-identical across
  runs and worker counts, and safe to hash or diff.
- **`--workers N`** (1–64, default 4) sets the number of worker threads. It never changes the result.
  `sriq` runs on one thread whatever N is.
- **`--max-iterations N`** (0–10000, default 1000) caps the reasoning rounds. A run that hits the cap
  is inconclusive, unless it has already found an incoherence (which stands, exit 1).
- **`--timings`** prints phase durations and peak memory to stderr, never into the report.
- **`--ask-unsat C`** and **`--ask-sub A B`** ask whether class `C` is unsatisfiable, or whether `A`
  is subsumed by `B`. **`--probe FILE`** adds a probe document, which defines classes to ask about
  (`<urn:probe:1> rdfs:subClassOf [ owl:onProperty :p ; owl:someValuesFrom owl:Thing ]` asks whether
  `:p` can have a value) and is never part of the main run. A second run answers each query `yes`,
  `no` or `unknown`. The answers print after the report, which is unchanged, so a probe class never
  shows up as unsatisfiable or changes the exit code. `yes` holds even when the probe run was
  incomplete; `no` needs a complete one.
- **`howl ask FILE --ask-unsat C | --ask-sub A B ...`** answers the queries alone. It runs only the
  probe run, with no main run and no report: one classification of the queries' ⊥-locality
  module, instead of two of the whole ontology (the whole ontology is classified too only when the
  module's run falls short in a way the whole ontology's might not; an omission no profile reads,
  such as a datatype restriction, is not one). Because only the module counts, an omission elsewhere in the ontology does
  not hold back a `no`: it gives every `yes` and `no` the two-run mode gives, and may answer where
  that mode says `unknown`. It prints `profile P` and the probe lines, and exits 0 when it answered,
  whatever the answers (2 if cancelled, 3 on an error). The library's `howl_run_answer` and the
  crate's `Reasoner::answer` do the same.

## What HOWL reasons over

**HOWL tracks OWL 2 EL construct by construct.** Of the 24 rows in
[`docs/coverage.md`](docs/coverage.md), `el++` reasons over 21 and `el` over 14. They are:
- **class constructors:** intersection, existential and `hasValue` restrictions, single-individual
  nominals and `hasSelf`;
- **TBox and RBox axioms:** class and property inclusions, equivalences, disjointness, chains,
  transitivity, domains and ranges, reflexivity, the bottom property, and the top property as a
  super-role;
- **assertions:** class, property, equality, inequality and negative property assertions.

**What HOWL reports as omitted instead:**
- `HasKey`;
- datatypes and data properties (a deliberate non-goal), except the domains, ranges and other
  property axioms of a data property nothing uses, which provably change no answer and are set
  aside (CCO's 16 data axioms are of that kind);
- anything outside OWL 2 EL, such as unions, universal restrictions, cardinalities and inverse
  properties, under `el` and `el++`. `--profile sriq` reasons over these four.

The construct-by-construct table, and the evidence behind each profile, is in
[`docs/coverage.md`](docs/coverage.md).

## Embedding HOWL

### C

`make lib` builds `build/libhowl.a`, and `make lib dist PLATFORM=<name>` packages it with its header
as `libhowl-<name>.zip`. The API is `include/howl.h`. Link with `-lpthread`.

```c
#include "howl.h"

howl_Input in = howl_input_new();
howl_TurtleResult parsed = howl_input_add_turtle(in, (slop_string){ len, text });
howl_Run run = howl_run_classify(in, howl_default_options());

if (howl_run_ok(run) && howl_run_verdict(run) == howl_types_Verdict_verdict_coherent) {
    /* the only pass */
}
for (int64_t i = 0; i < howl_run_unsat_len(run); i++) {
    slop_string c = howl_run_unsat(run, i);   /* valid until howl_run_free */
}

howl_run_free(run);
howl_input_free(in);
```

[`examples/c/classify.c`](examples/c/classify.c) is a complete program. Things to know:

- **Inputs and runs are opaque handles.** An input can hold several documents (each `add` call is
  one), and each document keeps its own blank nodes. `howl_input_attest_import` plays the role of
  `-I`.
- **Strings.** Every string a run returns stays valid until `howl_run_free`. Strings you pass in are
  copied before the call returns.
- **A run with no result** (`howl_run_ok` is false) says why through `howl_run_fault`: it was
  cancelled, the input was in error, the profile isn't built, or an option was out of range. Its
  verdict reads inconclusive.
- **Cancellation.** Point `options.cancel` at a `uint32_t`. Setting it non-zero stops the run at the
  next round boundary. HOWL never reads a clock, so timeouts are yours.
- **Threads.** Distinct inputs and runs may be used from different threads at once.
- **Where an omission came from.** `howl_run_omission_kind` gives an omission's head token
  (`SubClassOf`, `MissingDeclaration`, ...). `howl_run_omission_document` gives the index of the
  document that introduced it, counting `add` calls from 0, or -1 when no single document did. A
  host that loads a background ontology before its own document can tell the two apart in one run.
  The probe run's omissions also say whether that document is an input or a probe document
  (`howl_run_probe_omission_source`).
- **Why an omission was dropped.** `howl_run_omission_reason` says which gate condition it failed:
  out of profile, an irregular RBox, a non-simple role, the range condition, a resource guard,
  undeclared, an unresolved import, or unrecognized. For a non-simple role,
  `howl_run_omission_reason_role` names the role. A host can refuse an edit that breaks an OWL 2 DL
  global restriction without also refusing a harmless profile gap. The probe run has the same pair.
  For an irregular RBox, `howl_run_omission_witness_len` and `howl_run_omission_witness` list the
  axioms that make it irregular (SPEC §5.2), which is the edit to undo.

The library always runs as the CLI does without `--strict`: an omission is reported, never refused.

### Rust

The [`howl-reasoner`](https://crates.io/crates/howl-reasoner) crate wraps the C API in a safe
interface whose results are owned Rust values. It builds the engine from vendored C, so it needs a C
compiler but no SLOP toolchain.

```sh
cargo add howl-reasoner
```

The crate is imported as `howl` (the name `howl` on crates.io belongs to an unrelated crate):

```rust
use howl::{Input, Reasoner, Verdict};

let mut input = Input::new();
input.add_turtle(&std::fs::read_to_string("ontology.ttl")?)?;

let report = Reasoner::new().classify(&input)?;
match report.verdict {
    Verdict::Coherent => println!("coherent"),
    Verdict::Incoherent => println!("unsatisfiable: {:?}", report.unsatisfiable),
    // NOT a pass: something was omitted, or the run stopped early.
    Verdict::Inconclusive => println!("omitted: {:?}", report.omissions),
}
```

[`rust/README.md`](rust/README.md) covers input, the report, cancellation and threads. The API
reference is on [docs.rs](https://docs.rs/howl-reasoner).

## Performance

Classification time against [ELK](https://github.com/liveontologies/elk-reasoner), the standard
OWL 2 EL reasoner, on two large biomedical ontologies. Measured on an Apple M3 Ultra with 4 workers,
median of 5 runs, and both sides timed from axioms in hand to finished taxonomy:

| Ontology | HOWL `el` | HOWL `el++` | ELK | HOWL peak memory (`el`) |
|---|---|---|---|---|
| Gene Ontology (2026-07-26) | 0.42 s | 0.52 s | 0.51 s | 0.57 GB |
| EL-GALEN | 0.87 s | 1.42 s | 0.29 s | 0.60 GB |

Every timed run reproduced the certified result. Each ontology's in-profile part is checked against
ELK or HermiT over every pair of named classes. The protocol, history and memory figures are in
[`docs/performance.md`](docs/performance.md).

## Status

**Beta.** The `el`, `el++` and `sriq` profiles are built. The testing of `el` and `el++`:
- **fixtures:** compared with HermiT, and with ELK where ELK is probed capable of the construct;
- **conformance:** the W3C OWL 2 and ELK conformance suites, against their expected answers;
- **real ontologies:** each of six has its in-profile part compared with its routed oracle (ELK or
  HermiT) over every pair of named classes;
- **generated ontologies:** compared with HermiT.

Results are byte-identical across worker counts. `sriq` ([SPEC §5.5](SPEC.md#55-the-sriq-calculus))
classifies BFO-core and CCO whole: CCO takes 32 rounds, about 7 s and 0.9 GB, and agrees with
HermiT. Each of its rules is a function whose contracts Z3 proves where it can, and whose tests pin
the paper's own derivations ([SPEC §7](SPEC.md#7-verification--contracts) records what is proved and
what is owed). OBI is out of its reach: `--profile sriq` stops there at the clause budget, and
`auto` steps down to `el++`.

`howl classify` (Turtle output of the inferred hierarchy with `--emit`, and `--reduce`) is planned;
until then both flags are refused with exit 3.

## Documentation

- [`docs/coverage.md`](docs/coverage.md): what each profile reasons over, construct by construct
- [`docs/performance.md`](docs/performance.md): benchmarks and memory
- [`docs/verification.md`](docs/verification.md): contract checking, and the guards on the FFI
- [`rust/README.md`](rust/README.md): the Rust crate
- [`CONTRIBUTING.md`](CONTRIBUTING.md): building, testing and changing HOWL
- [`SPEC.md`](SPEC.md): the full design, approved 2026-08-17. `spec/human/` has PDF renderings,
  including a 6-page brief.

## License

[Apache 2.0](LICENSE).

# PERCEIVE

A governance kernel with a verifiable audit ledger, for event-driven state. A pediatric early-warning manifest is the worked example. It is not a medical device, not a certified system and not a compliance instrument. Reconstructed from conversation archives; see [PROVENANCE.md](PROVENANCE.md) for what was recovered and what was corrected.

Status: reference implementation, version 2.0.0 (`pyproject.toml`). Last checked 2026-12-09 at commit `0bb72ef`. This repo's history was rewritten after the 2026-11-15 review, which used commit `6de9d40` (its twin is `ccc8722`). License: Apache-2.0. Standard library only, Python 3.10 or newer.

**Contents**

- [Role Within ≡TACK](#role-within-tack)
- [Gates](#gates)
- [Install](#install)
- [Use](#use)
- [Command line](#command-line)
- [CNS connector](#cns-connector)
- [Acting on a verdict](#acting-on-a-verdict)
- [CI](#ci)
- [What the ledger is for](#what-the-ledger-is-for)
- [Unanimous, and why](#unanimous-and-why)
- [MicroPatch, inside the envelope](#micropatch-inside-the-envelope)
- [Compliance exports](#compliance-exports)
- [The clinical layer](#the-clinical-layer)
- [Tests](#tests)
- [Recovered later lineage](#recovered-later-lineage)
- [Scope](#scope)
- [Limits and trust](#limits-and-trust)
- [Documentation](#documentation)
- [Changes of 2026-11-19](#changes-of-2026-11-19)

## Role Within ≡TACK

- **What it is.** A standalone policy evaluator for state changes. sentinel_os describes an order (`Admission → Observe/Keys → Locks → PERCEIVE → Decision → Conservation → Execution → Custody`) with a PERCEIVE stage; on the orchestrator path that stage is observe-perceive's own `perceive_consolidated.py`, not this package (see "Depended on by"). It judges an `Event` against a `State` and a `Manifest` and records every decision.
- **What it owns.** Gate evaluation (a veto per gate), manifest-declared invariants checked before and after a transition, micropatch handling, a hash-linked ledger, and an in-process quorum model.
- **What it contributes.** Evaluation and evidence generation: a decision plus a ledger entry naming the rule that decided it.
- **What it does not own.** Enforcement. PERCEIVE returns `accepted` or not; nothing here stops a caller that ignores it. It does not own authentication of the caller (`metadata["authority"]` is a caller-supplied label), custody, admission, or execution.
- **Depends on.** Python standard library only. CNS is optional (`src/perceive/cns_connector.py`).
- **Depended on by.** None found. Checked 2026-11-22 across every repository in the ≡TACK workspace: nothing imports `perceive` or declares this package as a dependency. `observe-perceive` carries its own `perceive_consolidated.py`, a different design that judges action requests (who wants to escalate, export or override) rather than state changes (see `recovered/` and PROVENANCE). Two of this repo's protections were ported there because they fit a request: the event-shape idea (shape before words) and read-only snapshots of what callers are handed (observe-perceive PR #112, open at the time of writing). This repo's refusal-clearance lifecycle was not, because that kernel has no way to clear a refusal.
- **Verified versus declared.** Verified in this repo's tests: gate vetoes, the ledger check, patch re-governance. The CNS connector is optional and tested separately. Everything about the wider pipeline is declared by other repos.
- **Governance and control design.** Policy evaluation, not enforcement. A passing ledger shows the entries are consistent with each other. It does not show who wrote them.

## Gates

The default engine has six gates in `CANONICAL_ORDER`: `boundary`, `invariant_validator`, `fortress`, `citadel`, `sentinel`, `micropatch`. A transition proceeds only if all allow it. Running the clinical engine (`PERCEIVEEngine()`) loads nine: the six plus `event_shape`, `vitals_plausible` and `monotonic_time` (EXECUTED 2026-11-20). `event_shape` runs first and checks structure, not words: the event type must be `admission` or `observation`, the delta may hold only that type's fields, and every vital must be a real, finite number (not text, `None`, a bool, NaN or infinity). Fewer than the four modelled vitals is allowed, as is an extra measurement the model ignores. It does not judge plausibility; the invariants and `vitals_plausible` do. Before it, an event of any other type, a text value such as `"140"`, a `None` vital and an extra delta field were all accepted (EXECUTED 2026-11-20). It covers only the clinical engine's two event types; free text in `metadata` is still screened by the word lists only. After a refusal for a subject, an extra `_UnresolvedRefusalGate` is added for that subject until it is resolved (INSPECTED in `engine.py`). `perceive gates` prints only the six.

What the content gates really check: `boundary`, `fortress`, `citadel` and `sentinel` match 16 fixed English words (for example `harm`, `forbidden`, `unsafe`, `drift`) as literal text in the event. They do not analyze meaning, and the `sentinel` "drift" check is the word, not a measurement. Treat these four gates as a tripwire for obvious problems, not as a safety control: they block some harmless text and miss harmful text that is reworded, misspelled or in another language (`tests/test_screen_known_limits.py` records both). Anything that must be caught needs a check on what an event does or a person who reviews it. That is not built here. A note such as "tissue damage noted", "restricted diet" or "no anomaly" is refused, and a misspelling such as "h4rm" passes (EXECUTED 2026-11-15).

Fail behavior: an exception in a gate or invariant is recorded as a fault and never read as permission. Two cases that used to fail open are closed (2026-11-19). An engine or node built with an empty gate list is refused with a `ValueError`. And a refusal is cleared only by `resolve_refusal`, which now needs a caller named in the `approvers` list given when the engine was built (`PermissionError` otherwise; with no list, nobody can), and writes each clearance into the hash-linked ledger as a `REFUSAL_RESOLVED` entry as well as `engine.resolutions`.

```
                        event
                          │
              ┌───────────▼────────────┐
              │  micropatch            │  emergency rules
              │  → re-govern output    │  patched output goes back
              └───────────┬────────────┘  through the gates
                          │
              ┌───────────▼────────────┐
              │  1. boundary           │  capability and scope
              │  2. invariant_validator│  manifest sealed? expired?
              │  3. fortress           │  forbidden content
              │  4. citadel            │  unsafe content, risk routing
              │  5. sentinel           │  drift, monotonic time
              │  6. micropatch         │  budget of its own rules
              └───────────┬────────────┘  unanimous: every gate vetoes
                          │
              ┌───────────▼────────────┐
              │  invariants (pre)      │
              │  apply to a copy       │  original untouched on refusal
              │  invariants (post)     │
              └───────────┬────────────┘
                          │
                 hash-linked audit ledger
```

## Install

```bash
pip install -e ".[dev]"
```

No runtime dependencies; the standard library only.

The optional CNS connector installs from a clone with `pip install -e ".[cns]"`. Without CNS, the connector's error message prints the same install from this repository's address, not a bare package name: this package is not published under the name `perceive`, and an unrelated public package with that name (a browser-automation helper) exists on the public package index.

## Use

```bash
perceive demo --patients 50
```

```
cohort           50 patients (seed 42)
chain verified   True
acceptance rate  100.00%

governance decisions:
  ACCEPTED                   50

clinical outcomes (accepted subjects only):
  normal                     36
  early_warning               8
  deterioration               3
  critical                    3
```

```python
from perceive import PERCEIVEEngine, Event

engine = PERCEIVEEngine()
state, response = engine.submit(
    Event("observation", {"vitals": {...}}, context_id="PT_0001",
          metadata={"authority": "attending"})
)

response.accepted        # bool
response.decision        # ACCEPTED | GATE_REJECTED | INVARIANT_VIOLATED |
                         # FAULT_DETECTED (PATCH_REJECTED is defined but no
                         # current path returns it)
response.patches_rejected  # micropatches refused for this event, if any
response.reason          # which rule decided, and why
response.audit_hash      # this decision's link in the chain
engine.verify()          # does the whole ledger still verify?
```

## Command line

`perceive` is installed by `pip install -e ".[dev]"` (entry point `perceive.cli:main`). Checked 2026-12-09:

| Command | What it does |
|---|---|
| `perceive demo [--patients N] [--seed S] [--json]` | Govern a synthetic cohort and print the decision counts (defaults: 50 patients, seed 42) |
| `perceive verify [--patients N] [--seed S]` | Run a cohort and verify the whole audit chain; prints `chain verified: <entries> entries, tip <hash>` and exits 0 |
| `perceive export {hipaa,fda,sox,gdpr} [--subject ID] [--patients N] [--seed S]` | Render the ledger in that layout; `--subject` is required for `gdpr`. A layout, not compliance (see "Limits and trust") |
| `perceive gates` | Describe the six canonical gates (the clinical engine loads nine, see "Gates") |

## CNS connector

Optional. Install with `pip install -e ".[cns]"` (CNS tag v4.4.0). `PerceiveCnsGate` wraps one existing gate and returns a CNS `GateResult` bound to the content it judged: allow is `PASS`, refusal or a fault is `TERMINAL_BREACH`. Run in a throwaway environment 2026-12-09:

```python
from perceive.cns_connector import Judged, PerceiveCnsGate
from perceive.gates import BoundaryGate
from perceive.models import Event, Manifest, State

manifest = Manifest("M", "v1", [], []).seal()
gate = PerceiveCnsGate(BoundaryGate(), position="alpha")   # "alpha" judges the event before it is applied
gate.check(Judged(Event("observation", {"note": "routine"}, "PT_0001"), State(), manifest)).outcome   # pass
gate.check(Judged(Event("observation", {"note": "harm"}, "PT_0001"), State(), manifest)).outcome      # terminal_breach
```

A gate is wrapped only at an end it declares; asking for another raises `GatePositionNotSupported`. At `"omega"` the candidate must carry `produced_fingerprint` (see "Changes of 2026-11-19"). Without CNS, building a connector raises `CnsNotInstalled`.

## Acting on a verdict

PERCEIVE judges and records; it does not act. A caller is meant to apply the effect of an event only when `response.accepted` is true, and to stop or escalate on any other `response.decision`. The engine helps in two ways only: a refused event leaves the engine's own state untouched, and the engine records the refusal and refuses every later event for that subject until a listed approver resolves it with `resolve_refusal`. Nothing stops a caller that ignores the verdict (see "Role Within ≡TACK").

## CI

`.github/workflows/ci.yml` has three jobs. `test` installs `.[dev]` on Python 3.10, 3.11 and 3.12, runs `python -m pytest -q`, then runs the CLI (`demo`, `verify`, `gates`, `export sox`). `cns` installs `.[dev,cns]` on 3.11 and 3.12 with `PERCEIVE_REQUIRE_CNS=1`, so a missing CNS fails instead of skipping. `recovered` runs the tests in `recovered/consolidated-2026-06/` (standard library and pytest only; the root suite does not collect it). There is no lint or type-check job.

## What the ledger is for

Every decision is appended, refusals included. Each entry carries the state
before, the state after, the event, the manifest hash in force, every gate and
invariant outcome, and a hash over all of it linked to the entry before.

```bash
perceive verify --patients 50
```

`verify_chain` recomputes every hash and checks every link, raising
`ChainIntegrityError` naming the first bad entry. Altering a reason, changing
a decision, deleting an entry, or reordering two entries all break it -
there's a test for each.

This matters because the archival kernel built the chain and never checked it.
Its `audit_chain_valid` field was computed as `audit_chain_tip is not None`,
which is true as soon as any entry exists, including in a ledger that has been
rewritten. A hash chain nobody verifies is decoration.

## Unanimous, and why

Every gate is a veto. A transition proceeds only if every gate allows it, which
means **adding a gate can only ever make the system more conservative.** You
can extend the policy without auditing whether your new rule accidentally
unlocked something. `test_adding_a_permissive_gate_cannot_unlock_a_denial`
pins it.

The same asymmetry governs the multi-node case (in one process):

```python
from perceive import DistributedGovernanceKernel, GovernanceNode

cluster = DistributedGovernanceKernel([node_a, node_b, node_c])
result = cluster.decide(event, state)
```

Allowing needs a quorum of allows. A single node's refusal denies, regardless
of quorum. Quorum exists to tolerate a *faulty* node, not to overrule a
correct one; a quorum that could vote away another node's veto would let a
compromised majority approve what an honest node refused. An unreachable node
registers as a fault vote rather than crashing the cluster. The nodes are
Python objects in one process, with no network and no signing: "unreachable"
means the node's `vote` call raised an exception.

`cluster.manifest_divergence()` reports nodes running different rulesets. Two
groups means a governance incident, whether or not a decision has failed yet.

## MicroPatch, inside the envelope

The archival pipeline ran the patch engine *after* every governance control,
with nothing between it and the model. The corpus says so plainly: "there is
no subsequent governance-control pass before model execution."

Here, patched output is re-governed. A patch whose output the gates refuse is
discarded and the **original event restored, then judged on its own**. So a
patch cannot smuggle content past the gates, but a tightening patch (for
example a redaction) that fails re-governance leaves the original, unpatched
event to be accepted if the gates allow it. Do not rely on a patch to keep
data out of the ledger. The discard is recorded: the entry for that event lists
the patch in `patches_rejected`, which is hashed (since 2026-11-19; before then
the discard left no trace, EXECUTED 2026-11-15).

```python
engine.patches.register("redact_identifiers", redact, expires_after=100)
```

Patches expire by application count, because an emergency rule that never
retires becomes permanent policy that never went through review.

The `micropatch` gate's budget (32 by default) counts only rules added to that
gate with `add_rule`. Patches registered on `engine.patches` are not counted
by it.

## Compliance exports

```bash
perceive export sox
perceive export gdpr --subject PT_0001
```

Four regimes: HIPAA, FDA 510(k), SOX, GDPR. Each renders the ledger into the
shape that regime expects, and each envelope carries its own integrity status
and its own caveats.

To be explicit, because the archives are not: **these exports do not establish
compliance.** They render decisions already in the ledger. What the ledger
genuinely supports is narrower and real; every decision recorded with its
inputs, the rule that decided it, the manifest in force, and a hash link to
the decision before. That is a defensible decision record. Whether the rules
themselves satisfy a regulation is a determination for someone with standing
to make it.

The HIPAA export deliberately carries no vitals: an export that reproduces the
protected data it accounts for defeats its own purpose.

## The clinical layer

The kernel is domain-neutral. `clinical.py` supplies one manifest for
pediatric early warning: four vital-sign invariants plus append-only history,
a plausibility gate rejecting jumps above 60% between readings, and a risk
model summing squared z-scores into an energy score across four outcome
classes.

Bounds, reference distributions, thresholds and cohort mix are all recovered
from the archive. Three corrections to the recovered model are documented in
[PROVENANCE.md](PROVENANCE.md); the sharpest is that a *missing* heart rate
used to default to zero, giving a z-score of −7 and making an absent sensor
the loudest alarm in the system.

## Tests

```bash
python -m pytest          # 220 passed, 1 skipped on 2026-12-09 at 0bb72ef, 250 passed with the cns extra (142 at review; later commits added gate-position tests)
```

Properties worth knowing about: an exception in a gate or an invariant is
recorded as a fault and never read as permission, and a rejected event leaves
state untouched.

Until 2026-11-19 the state `submit` returned was the same object the engine
keeps (`engine._states`), so a caller who mutated it changed what the engine
governs from next (EXECUTED 2026-11-15). `submit` and `state_of` now return a
read-only `StateSnapshot` that shares nothing with the engine's state (see
"Changes of 2026-11-19").

## Recovered later lineage

`recovered/consolidated-2026-06/` holds a later, more complete state of this
system, recovered from the archive: seven OBSERVE risk engines, a request-based
PERCEIVE kernel, an orchestrator that wires them together, compliance exporters
and 186 tests. It is kept as a historical artifact and is not part of the
installed package. Run it with
`cd recovered/consolidated-2026-06 && python -m pytest`. Read its
[README](recovered/consolidated-2026-06/README.md) and the "A later lineage"
section of [PROVENANCE.md](PROVENANCE.md) before relying on either design.

## Scope

A governance kernel for event-driven state, with a clinical manifest as a
worked example. It is not a medical device, not a certified system, and not a
compliance instrument. The synthetic cohort is synthetic: it exists to
exercise the kernel, not to validate a clinical model against anything.

## Limits and trust

- The ledger is in memory and hash-linked with plain SHA-256. It detects inconsistency when recomputed. It has no key, so anyone who can rewrite the whole ledger can recompute every hash. That is integrity checking, not authentication or tamper-proof custody.
- The ledger and every governed state live only in process memory and are lost when the process exits.
- Manifest sealing (`Manifest.seal`) is an unkeyed SHA-256 of the manifest's contents, not a signature: a changed manifest can simply be sealed again.
- `metadata["authority"]` is a label the caller supplies. Approver names for `resolve_refusal` are plain strings, checked against the list given at build time, with no authentication.
- The quorum model runs its nodes in one process; it has no network and no signing.
- A compliance export renders ledger entries. It does not establish compliance.
- Synthetic cohort only. No clinical validation.

## Documentation

[PROVENANCE.md](PROVENANCE.md), `NOTICE`, `recovered/consolidated-2026-06/README.md` (historical, not installed).

Maintainer: William N. King.

## Changes of 2026-11-19

- `PERCEIVEEngine.submit` and `state_of` return a read-only `StateSnapshot` (tuple history, read-only context), not the engine's own state.
- Every patch attempt is recorded: the ledger entry and the response carry `patches_rejected` as well as `patches_applied` (the field is hashed only when non-empty, so earlier entries keep their hashes).
- An OMEGA CNS check (`PerceiveCnsGate` at `"omega"`) now needs `Judged.produced_fingerprint`, the `state_hash` the engine returned for that state, and refuses a post-state that does not hash to it or carries none. `state_fingerprint(state)` computes it. Limit: the connector does not run the engine, so the caller supplies that fingerprint. The check catches a state that does not match the fingerprint the engine returned (`tests/test_cns_connector.py` hands it a forged state with the real fingerprint, and it is refused). It does not stop a caller who forges the state and also computes the matching fingerprint with `state_fingerprint`; the fingerprint only binds the state to the engine's run when it comes straight from the engine's response. Not run as a both-forged case.

---
name: contract-diff
description: Check that a new Rattle release refines the old contracts, by emitting and proving the two semver obligations a conventional diff misses. Use when reviewing a contract change, a release bump, or a suspected weakened postcondition.
license: Apache-2.0
---

# contract-diff

A conventional package manager diffs versions. This diffs *contracts*. For each
declaration both releases share, it generates the two AnTT proof obligations a
SemVer checker would need, checks them with `antt`, and reports which hold.

Rattle's README says "never get a pass by weakening a contract", but nothing in
the toolchain checks that rule. contract-diff is that check: on a demo it caught
5 of 6 deliberate contract mutations, the one it missed being a weakened
precondition (anthropics/rattle#355).

## Usage

```console
$ contract-diff OLD_DIR NEW_DIR [--antt antt] [--json] [--receipt PATH]
```

Each version folder holds an `antt-project.json` and a `Lib.antt` whose public
contract is declared as a pair of predicates, by convention:

```
pub <name>_req : (x : A) -> Type 0            # the precondition (requires)
pub <name>_ens : (x : A) -> (r : B) -> Type 0 # the postcondition (ensures)
```

For each name shared by both releases the tool generates and checks:

- **O1 (precondition refinement)** `(x : A) -> old_req x -> new_req x`
  Proved means the new release accepts every input the old one did.
- **O2 (postcondition preservation)**
  `(x : A) -> (r : B) -> old_req x -> new_ens x r -> old_ens x r`
  Proved means a caller relying on the old postcondition still gets it.

Obligations are checked with `omega`. An unproved obligation is recorded with
the counterexample antt found, not hidden.

## Exit codes

- **0** every shared contract's obligations are proved and no contract is lost.
- **1** otherwise. Declarations only in the new release are reported as
  additions, never as breaks.

## Receipts

`--receipt PATH` writes a receipt carrying the sha256 of each version's
`Lib.antt`, so a receipt is bound to the contract text it judged. Record it
next to the release, the way rattle-pm records `check` receipts in `rattle.toml`.

## What v1 does NOT do

- It reads only simple `(x : A)` binders over `Nat`. A domain it does not
  recognise makes that obligation `incomplete`, not proved.
- It checks that the new contract *refines* the old, not that either is
  meaningful: if both releases promise nothing (e.g. `0 <= r`), O2 passes
  vacuously. Adversarially read the contract text too; the tool cannot.

## Implementation notes

The two versions are copied into one scratch project as modules
`ContractDiff.Old` / `ContractDiff.New`, and their contract predicates are
marked `abbrev pub` there so the obligation checker can unfold them (the
package's own files keep their `pub`). The script is self-contained Python 3
plus an `antt` binary on `--antt` (default: `antt` on PATH).

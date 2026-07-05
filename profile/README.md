# ◆ ChemField

**Signed, votable chemistry facts.** ChemField is the chemistry field of the [KnitWeb](https://github.com/Knitweb/knitweb) fabric: chemical claims — assay results, phase compositions, leaching yields — published as cryptographically signed records (*knits*), connected by voted relations (*fibers*), and verifiable by any peer. No platform to trust; the record carries its own provenance.

> *Meten = melden* — if it was measured, it gets reported: signed, sourced, and open to dispute.

## Why this exists

Chemical data online is mostly unsourced, unsigned, and unfalsifiable. ChemField applies three rules that academics will recognise:

1. **Hard fact boundaries** — a record states *what was measured, by which method, by whom*. Lithology databases are provenance, not assay sources; templates stay locked until measured chemistry is attached.
2. **Mass-balance closure** — composition records must close to 100 wt% (dry basis, with LOI/moisture/residual terms) before any derived quantity is computed.
3. **Signatures over reputation** — every knit is keccak256-hashed and secp256k1-signed; disputes are voted relations, not edit wars.

## Repositories

| Repo | Role |
|---|---|
| [**chemfield**](https://github.com/ChemField/chemfield) | Flagship — installable Python package (`pip install chemfield`): signed composition records, mass-balance validation, leaching benchmarks (roadmap) |
| [**openchem**](https://github.com/ChemField/openchem) | The ChemField composition dataset (`chemfield-compositions.json`), aliases, validation, and the 5mart/OriginTrail publication path |
| [**closedchem**](https://github.com/ChemField/closedchem) | Permissioned field with one-way OpenChem assimilation — for data that must stay gated while still consuming the open corpus |
| [**chemfield.github.io**](https://chemfield.github.io) | Live backlog board — every open task across the org, written as agent-ready specs |

The ChemField portal itself is rendered by the [KnitWeb field-kit](https://github.com/Knitweb/knitweb) (one codebase, N fields; ChemField is a config file, not a website).

## Data

- Composition web (live): [`chemfield-compositions.json` on 5mart.ml](https://www.5mart.ml/Slag/chemfield-compositions.json)
- OriginTrail DKG publication: prepared, going live — [ChemField/openchem#5](https://github.com/ChemField/openchem/issues/5)
- License: CC-BY-4.0 for published records; source/author/lab attribution is a required field, not a courtesy.

## Status & how we build

Early stage, built in the open. Development runs as a reviewed night-shift queue: every task is a spec with explicit goal, acceptance tests, and boundaries ([board](https://chemfield.github.io)); agents deliver PRs, humans review, CI-green is the merge condition. Measured chemistry is never generated — records without lab evidence stay marked and locked.

*A [VirtualV Holding](https://github.com/Knitweb) project · The Netherlands*

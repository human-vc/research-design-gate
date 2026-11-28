# Research Design Gate

A pre-build screen for applied micro and econometrics papers. It does two jobs:

1. **Find a shock**: where natural experiments come from and how to collect them.
2. **Null-proof the design**: check scoop risk, timing, incentives, and power before you touch the data.

Most failed empirical papers fail at the design stage. Either there is no clean source of variation, or the design cannot detect a realistic effect. Both can be checked in a day, before any data work.

## Workflow

| Stage | What to do | File |
|---|---|---|
| 1. Harvest | Collect candidate shocks from catalogs and origin patterns (statutory cutoffs, staggered adoption, assignment, data releases) | [shocks/PLAYBOOK.md](shocks/PLAYBOOK.md) §1, §5; [shocks/catalogs.md](shocks/catalogs.md) |
| 2. Day-one screen | One-sentence variation, scoop check, four dates, incentive check, composition check | [shocks/PLAYBOOK.md](shocks/PLAYBOOK.md) §2; [shocks/tooling.md](shocks/tooling.md) |
| 3. Null-proofing gate | Aspirational intro, MDE vs discounted prior, retrodesign, design preference | [NULL_PROOFING.md](NULL_PROOFING.md) |
| 4. Kill test | Raw first stage, robust event study with pre-trend test, placebos, portability | [shocks/PLAYBOOK.md](shocks/PLAYBOOK.md) §4 |
| 5. If null | Equivalence tests, framing, venues that take nulls | [NULL_PROOFING.md](NULL_PROOFING.md) |

Kill or redesign at the first failed step.

## One-page checklist

**Before any data**
- [ ] Source of variation in one sentence: why some units got more treatment for reasons unrelated to the outcome
- [ ] Scoop check: OpenAlex filtered to SSRN, Crossref prefix 10.2139, NBER, NEP, citers of the anchor paper, recent conference programs
- [ ] Four dates (debate, enactment, legal effect, implementation), and no earlier event that already treats the "pre" period
- [ ] The rule changed someone's payoff at the margin
- [ ] The shock does not change who is in the outcome sample (or there is a plan for bounds)
- [ ] An aspirational intro with invented numbers is exciting
- [ ] Prior effect from meta-analyses or at-scale evidence, discounted by about half or more
- [ ] MDE at the real number of clusters is below the discounted prior (power above about 0.5)
- [ ] Retrodesign: Type M below about 2 to 3, Type S near zero

**Day one on data**
- [ ] Raw first-stage plot shows the effect by eye
- [ ] Heterogeneity-robust event study with a joint pre-trend test
- [ ] Placebos: immune subgroup, fake dates, fake cutoffs, outcomes that should not move
- [ ] Second episode or jurisdiction where the design should also work

## Files

- [NULL_PROOFING.md](NULL_PROOFING.md): the 8-step gate, with sources.
- [shocks/PLAYBOOK.md](shocks/PLAYBOOK.md): the shock finder playbook, with origin patterns, the day-one screen, power, the kill test, catalogs, weekly feeds, and 7 worked kills.
- [shocks/guides.md](shocks/guides.md): 15 methods sources on finding ideas and natural experiments (Shapiro, Blattman, Angrist-Krueger, Angrist-Pischke, Varian, Davis, Kleven, Card, Cattaneo-Idrobo-Titiunik, and others).
- [shocks/catalogs.md](shocks/catalogs.md): about 55 catalogs of policy changes, thresholds, and effective-dated rules, rated by usefulness.
- [shocks/tooling.md](shocks/tooling.md): scoop-check and power tools (OpenAlex, Crossref, RePEc, rdpower, DeclareDesign, HonestDiD, retrodesign).
- [shocks/origins.md](shocks/origins.md): where 30 published law and economics papers got their shocks.

Parts marked [LAW] are specific to law and economics. The rest applies to any applied micro paper.

Sources were checked live in October 2026. Links and access terms change, so recheck a source before you cite it.

## License

CC BY 4.0. See [LICENSE](LICENSE).

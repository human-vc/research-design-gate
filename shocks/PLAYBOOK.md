# Shock Finder Playbook
Version 1, 2026-10-09. Built from 7 killed candidates plus four research files in this folder: guides.md (15 verified methods sources), catalogs.md (~55 catalogs), tooling.md (scoop and design tools), origins.md (where 30 law-econ papers got their shocks). Applies to any applied-micro / econometrics paper; the law-specific layer is marked [LAW].

## 0. Rules that kill early
- No null papers: the expected first stage must be big enough to see in a raw plot.
- Any prior paper or working paper (including SSRN) that takes the headline is a kill.
- Downstream outcomes far from the rule are presumed underpowered until an MDE says otherwise.

## 1. Where to look (origin patterns, ranked)
1. A numeric cutoff in a statute, rule, tax schedule or program that people skim past (bunching, RD, notch/kink). General examples: tax notches (Kleven-Waseem), age/eligibility cutoffs, firm-size thresholds. [LAW]: drug-weight minimums (Cooper), the Subchapter V debt cap (HIZ).
2. Inside knowledge of how an institution actually runs (a job, an internship, a family business, a clerkship). Waseem's decade in Pakistan's tax service; Yang's JD.
3. A data gap a prior paper names in its limitations section. Read limitations paragraphs, not abstracts.
4. An agency releasing or linking data for the first time.
5. Random or rotational assignment (judges, examiners, caseworkers, teachers, lotteries). Strongest first stage, most crowded.
6. Practitioner or trade-press complaints that a behavior changed (Patently-O, Law360, industry newsletters, local news).
7. Policy reversals (on/off/on), mainly as a second test bolted onto pattern 1.

## 2. Day-one screen (before ANY data work, in this order)
1. **One-sentence source of variation**: why some units got more treatment for reasons unrelated to the outcome. None, stop.
2. **Scoop check** (30 minutes):
   - OpenAlex restricted to SSRN: `api.openalex.org/works?filter=locations.source.id:S4210172589,abstract.search:KEYWORDS&sort=publication_date:desc` (1-2 day lag)
   - Crossref with SSRN prefix: `api.crossref.org/works?query.bibliographic=PHRASE&filter=prefix:10.2139` (same day)
   - Unfiltered OpenAlex/Crossref, NBER API, NEP reports (nep.repec.org)
   - Citers of the closest anchor paper (OpenAlex `cites:` filter, 2023+)
   - Conference programs: NBER Summer Institute (by field), field conferences (ALEA, CELS, SIOE for law/org; ASSA for general)
   - Do NOT rely on Semantic Scholar or AI literature tools; they missed a 13-day-old SSRN paper.
3. **Four dates**: debate, enactment, legal effect, implementation. Search for any earlier ruling, law, pilot or announcement that makes the "pre" period already treated (this killed McGirt and pay-to-play).
4. **Incentive check**: did the rule actually change anyone's payoff at the margin? (This killed Good Neighbor: allowance prices were already below abatement cost.)
5. **Composition check**: does the shock change who appears in the outcome sample? (Litigated cases, filers, applicants, survivors.) If yes, plan an unconditional outcome or bounds.

## 3. Power before building
- Write the aspirational one-paragraph intro with invented numbers. If it isn't exciting, stop (Shapiro).
- Prior effect from meta-analyses or at-scale evidence, then discount by roughly half.
- MDE at the real N, counting clusters, not rows. Tools: rdpower/rdmde (RD), DeclareDesign (simulation), pretrends (Roth), HonestDiD (Rambachan-Roth), retrodesign (Gelman-Carlin), bunchr / Stata `bunching`.
- If power at the discounted prior is under about 0.5, redesign or kill.

## 4. Kill test on real data (one day)
- The cheapest version of the first stage on existing public data: a raw time series or histogram.
- An event study with a heterogeneity-robust estimator (did, csdid, didimputation, pyfixest) and a joint pre-trend test.
- Placebos: a subgroup immune to the rule, fake dates, fake cutoffs, outcomes that shouldn't move.
- Portability: a second jurisdiction or episode where the same design should work.

## 5. Where to harvest shocks (catalogs)
General econ:
- State policy adoption: SPID (Harvard Dataverse doi:10.7910/DVN/CVYSR7), Correlates of State Policy, LawAtlas, UKCPR National Welfare Data, IPUMS CDOH, KFF/Medicaid.gov waiver lists
- Labor/tax: Vaghul-Zipperer minimum wage (GitHub), NBER TAXSIM (calculator, not a change list); Tax Foundation rate histories (unverified)
- Health/substance: APIS (alcohol), OPTIC (opioids)
- Macro/narrative: Romer-Romer shocks and the Wieland-Yang extension
- Federal rules: Federal Register API (`effective_on`), Unified Agenda, GAO Congressional Review Act database
- Mining published designs: AEA openICPSR packages; Brodeur-Cook-Heyes "Methods Matter" data; Currie-Kleven-Zwiers NBER method codes; Goldsmith-Pinkham credibility-revolution query tool; I4R replication reports; Mixtape/causaldata
[LAW]: CourtListener/RECAP bulk, Supreme Court Database, FJC Integrated Database, Carp-Manning district courts, US Sentencing Commission data.
Known gap (an edge if you build it): no catalog of all numeric thresholds in the CFR or all RD cutoffs used in published papers.

## 6. Weekly habits (ongoing idea flow)
- General: the NBER new-working-papers feed (read limitations sections), GAO reports RSS, oversight.gov IG reports, Federal Register effective dates, BLS/Census/agency "new data release" pages, field trade press.
- [LAW]: Patently-O, CourtListener docket alerts, SCOTUSblog cert grants and circuit splits, the NAAG settlements database, USSC data reports, Law360/Bloomberg Law.

## 7. Lessons from the 7 kills (2026-10-09)
| Candidate | Killed by | Screen step that would catch it |
|---|---|---|
| Subchapter V lapse | SSRN scoop (Li 2026) | 2.2 scoop check via OpenAlex SSRN filter |
| CVRA district switches | precise null on spending | 3 power and prior (downstream outcome) |
| McGirt credit | pre-period contaminated (Murphy v. Royal 2017) | 2.3 four dates |
| SEC pay-to-play | earlier state bans contaminate; outcomes underpowered | 2.3 + 3 |
| Good Neighbor stay | no change in marginal incentive | 2.4 incentive check |
| AIA first-to-file quality | null on quality; the rush itself is obvious | 3 aspirational intro |
| Patent claim fees | already documented; confounded shock | 2.2 + 2.3 |

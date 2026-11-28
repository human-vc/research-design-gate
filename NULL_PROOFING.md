# Null-Proofing Gate

An 8-step screen to run before any data work on an empirical paper that tests a hypothesis or estimates an effect. Run every step. If a step fails, redesign or kill the project.

It does not apply to prediction or leaderboard competitions. Those have no null to get: the score is the result.

## Why this exists

In one portfolio of 12 empirical papers, about half had null or negative headlines. The pattern was clear. Papers where the researcher controlled the treatment (LLM experiments, survey experiments) found large effects. Observational papers that started from a new measurement and had no shock found nulls. The fix is upstream, in the choice of question, not in more robustness checks after the fact.

## The gate

### 1. Source of variation in one sentence
Why did some units get more treatment for reasons unrelated to the outcome? If you cannot say it in one sentence, stop.
- Angrist and Pischke, "The Credibility Revolution in Empirical Economics," JEP 2010.
- Blattman (2011): be "suspicious whenever someone puts the method before their question." https://chrisblattman.com/blog/2011/10/14/how-to-pick-a-research-project/

### 2. Aspirational intro
Write the introduction with invented results. If the imagined result is not exciting, stop. Attack the least clear, riskiest part first.
- Shapiro, "Four Steps to an Applied Micro Paper."

### 3. MDE at the planned sample
Compute the minimum detectable effect at the real sample size and compare it to the prior effect size (step 4). Clusters count, not raw rows.
- Correlation: r_min = tanh(2.8 / sqrt(n - 3)). At n = 393, r_min = 0.141, so a true rho of 0.065 is undetectable by design.
- Ex-post MDE = 2.8 x SE (McKenzie and Ozier, World Bank Development Impact blog).

### 4. Prior effect, discounted
Take the prior from meta-analyses or at-scale evidence, then discount it.
- Published nudge effects average 8.7 pp; at scale they are 1.4 pp, about 6x smaller (DellaVigna and Linos, Econometrica 2022).
- Campaign persuasion is about zero in general elections (Kalla and Broockman, APSR 2018).
- Crowded-outcome literatures (turnout, growth) imply small effects by default: the piranha problem (Tan, Ternovski and Gelman, arXiv 2105.13445).

### 5. Retrodesign
Run Gelman and Carlin (2014) `retrodesign(D, s)` with the discounted prior D and the planned standard error s. If the Type M exaggeration ratio is above about 2 to 3, or the Type S error rate is not trivial, redesign.

### 6. Kill test on day one
Run the cheapest version of the key correlation or first stage on data that already exists. Score the project on duration, risk, cost, and exit cost (Blattman 2013).

### 7. Validate ML measures
Treat ML or embedding measures as hypotheses. Validate them on held-out data, then identify their effect causally (Ludwig and Mullainathan, QJE 2024).

### 8. Prefer controlled treatments
Rank designs in this order of preference: LLM experiments, survey experiments, sharp thresholds, staggered rollouts, shift-share.
- LLMs predict survey-experiment effects at r = 0.85 but overestimate their size (Hewitt, Ashokkumar, Ghezae and Willer, Nature 2026). Use them as a free pre-pilot. See also Horton, "Homo Silicus," NBER w31122.

## If a null happens anyway

- Set a smallest effect of interest in advance. Report equivalence tests (TOST) and the 90% CI as "rules out effects larger than X" (Lakens 2017, the TOSTER package).
- Frame the result with Abadie, "Statistical Nonsignificance in Empirical Economics," AER: Insights 2020.
- Venues that take nulls: JDE pre-results review, JEPS registered reports, SURE (Series of Unsurprising Results in Economics), PLOS ONE.
- Nulls are published far less often: 10 of 48 null studies vs. 56 of 91 strong ones (Franco, Malhotra and Simonovits, Science 2014).

## Where to find shocks

Topic-first searches yield few designs, because a topic, a clean shock, and usable data rarely meet. Turn it around: collect shocks first from catalogs, then attach outcomes. See [shocks/PLAYBOOK.md](shocks/PLAYBOOK.md) and [shocks/catalogs.md](shocks/catalogs.md).

High-yield sources:
- Numeric thresholds in statutes and rules: bank asset cutoffs ($10B, $50B), the SEC $75M accelerated-filer cutoff, the ACA 50-employee rule, municipal population cutoffs, the federal Simplified Acquisition Threshold ($250k to $350k, effective Oct 1, 2025).
- Staggered state adoption catalogs: Correlates of State Policy Project (MSU), SPID (Boehmke et al.), NCSL.
- Close-election RD (Lee 2008), lotteries, judge and examiner assignment.
- Randomized market pilots: Reg SHO, the 2016-18 Tick Size Pilot, the Russell 1000/2000 cutoff.
- Federal Register effective dates.

The highest-yield move is to reuse a validated shock for a new outcome. The identification is borrowed; the contribution is the new measurement.

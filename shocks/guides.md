# Guides, essays, and lectures on how to find research ideas and natural experiments

Compiled 2026-10-09, companion to `origins.md` (empirical catalog of JLEO shocks) and `tooling.md` (scoop-check tools) in this folder. Every source below was fetched directly (PDF downloaded and read page-by-page, or page fetched live) — nothing is cited from training-data memory. Quotes are verbatim and under 15 words; where a technique is paraphrased instead of quoted, it is marked "(paraphrase)." Items that were searched for but could not be verified by direct fetch are listed separately at the end rather than described from memory.

---

## Part 1. Verified sources

### 1. Jesse M. Shapiro, "Four Steps to an Applied Micro Paper"
Brown University and NBER. Undated one-pager, widely circulated; cites Cochrane 2005 as a resource, so written after 2005.
URL: https://shapiro.scholars.harvard.edu/sites/g/files/omnuum7731/files/shapiro/files/foursteps.pdf (mirror: https://www.ahmedgc.com/files/phds/shapiro_four_steps_to_an_applied_micro_paper.pdf)

Techniques:
- Write the introduction for the paper you aspire to write before doing any research; if imaginary results don't excite you, real ones won't either.
- Start the research phase with "whatever aspect is least clear," not the easiest part.
- "Return frequently to the introduction. It is your compass" — use it to catch scope creep.
- Write the body "as if you were writing it for a robot": state assumptions, methods, findings with no persuasion.
- Rewrite the introduction last as "a contract between you and the reader" — cut any claim the paper doesn't deliver.

### 2. Chris Blattman, "How to pick a research project"
Blog post, chrisblattman.com, October 14, 2011.
URL: https://chrisblattman.com/blog/2011/10/14/how-to-pick-a-research-project/

Techniques (Blattman largely channels Don Davis in this post, see #6 below, but states his own diagnostic criteria for why most papers fail):
- A paper is boring if "it does not address interesting questions."
- A paper is boring if "it has nothing new to add that is itself important."
- A paper is boring if the researcher "does such a poor job of articulating" the contribution that readers can't find it.
- Commenter-endorsed technique on the same thread: reading qualitative/narrative sources is more likely to surface a fresh puzzle than reading journals.

### 3. Joshua D. Angrist and Alan B. Krueger, "Instrumental Variables and the Search for Identification: From Supply and Demand to Natural Experiments"
*Journal of Economic Perspectives* 15(4), Fall 2001, pp. 69–85.
URL: https://economics.mit.edu/sites/default/files/publications/Instrumental%20Variables%20and%20the%20Search%20for%20Identifi.pdf (also AEA: https://www.aeaweb.org/articles?id=10.1257/jep.15.4.69)

Techniques:
- "Good instruments often come from detailed knowledge of the economic mechanism and institutions" determining the regressor — not from statistical search.
- Use institutional discontinuities that mechanically bind different people differently — e.g., school-entry-age cutoffs crossed with compulsory-schooling laws created their quarter-of-birth design (paraphrase).
- Check the reduced form graphically before trusting the IV estimate: plot the outcome against the instrument directly and see if it "parallels" the first-stage pattern.
- Test identifying assumptions on a subgroup immune to the instrument: quarter of birth should (and did) show no relationship to earnings/education among the college-educated, who aren't bound by compulsory schooling.
- Remember instrumental variables estimate a *local* effect (LATE) — "the population one learns about in a natural experiment is often of intrinsic interest" in its own right, so heterogeneity is a reason to run more natural experiments, not fewer.

### 4. Joshua Angrist and Jörn-Steffen Pischke, "The Credibility Revolution in Empirical Economics: How Better Research Design Is Taking the Con out of Econometrics"
NBER Working Paper 15794 / *Journal of Economic Perspectives* 24(2), Spring 2010, pp. 3–30.
URL: https://www.nber.org/system/files/working_papers/w15794/w15794.pdf

Techniques:
- "Design-based studies... are distinguished by their prima facie credibility" and by how much attention investigators give to making an institutional case for causality, not just a statistical one.
- Look for a human institution or "forces of nature" that can substitute for an infeasible randomized trial — their example is Card's use of the Mariel boatlift as a labor-supply shock for Miami.
- A credible design is "portable": replicate the same design across settings (minimum-wage border-county studies have since been run in multiple countries) to convince skeptics the first result wasn't a fluke (paraphrase).
- Favor studies with explicit pre-treatment comparisons/event-study specification tests — this is what a credible research design makes "easier to construct," per the authors.
- Watch for this generic failure mode across decades of bad empirical work: a regressor and outcome move together for institutional reasons that create reverse causality or confounding that the author never isolates (paraphrase of their capital-punishment and class-size case studies).

### 5. Hal R. Varian, "How to Build an Economic Model in Your Spare Time"
UC Berkeley, December 1994 (current version June 11, 1997); published in *Passion and Craft: Economists at Work* (University of Michigan Press, 1997) and *The American Economist* 41(2), 1997.
URL: http://researchswinger.org/others/model.pdf

Techniques:
- "Look for your ideas outside the academic journals — in newspapers, in magazines, in conversations" and TV/radio, because journal articles mostly hand you someone else's already-worked ideas.
- "Conversations, especially with people in business, are often very fruitful" — practitioners know rules that work without knowing why, which is exactly what economists find interesting.
- "Don't look at the literature too soon" — work the idea for a few weeks first so your approach isn't pre-shaped by someone else's framing, and your ideas get time to incubate.
- Before refining the model, phrase the idea so a non-economist understands it and ask whether it's interesting — "if it isn't interesting, no one will care whether it is correct."
- Build the simplest possible example first ("KISS"), not a theorem or regression — generalize only after the simple version reveals what's actually going on.

### 6. Don Davis, "Ph.D. Thesis Research: Where do I Start?"
Notes by Don Davis, Columbia University, February 2001.
URL: http://www.columbia.edu/~drd28/Thesis%20Research.pdf

Techniques:
- "There is no 'Right Topic'" — chase something you're genuinely interested in and that is demonstrably important, not whatever is hot this year ("you don't want the nineteenth best paper of the year on a hot topic").
- Use the "skeptical colleague" test: imagine someone repeatedly asking "Why should I care?" and make sure you can answer concretely, with real-world magnitudes.
- "Read the working papers of the intellectual leaders in your narrowly focused research area" — current work is close to (but not exactly) a sufficient statistic for the state of the field; check NBER/CEPR and personal web pages rather than relying on published journals, which reflect thinking from years earlier.
- "There is a 'Research Frontier'; Your job is to find it" — go to weekly departmental seminars and junior-faculty job talks specifically to see where leaders are currently stuck.
- Test for novelty efficiently: talk to someone actually working in the area first, rather than reading the entire history of the literature, which is "a very inefficient path."
- "Question Authority!" — restate prior papers' arguments in your own words and look for the lapses; that's usually where the open papers are.

### 7. Henrik Jacobsen Kleven, "Bunching"
*Annual Review of Economics* 8, 2016, pp. 435–464.
URL: https://eml.berkeley.edu/~saez/course/kleven_annualreview.pdf

Techniques:
- Distinguish *kinks* (discontinuities in the marginal incentive, e.g., a tax-bracket cutoff) from *notches* (discontinuities in the average/total incentive, e.g., a benefit cliff) — they imply different dominated regions and different empirical tests.
- Bunching requires large administrative micro-data, not survey data: "we rarely see any bunching in survey data due to small sample sizes and measurement error" — a direct power constraint on threshold designs.
- A threshold design is self-diagnosing: simply plotting the raw density around the cutoff "provides prima facie evidence of a causal effect," before any estimation.
- Separate real behavioral response from frictions (inattention, adjustment costs, search costs) before interpreting bunching as a clean elasticity — frictions can mute or delay bunching even when the kink is real.
- Threshold designs are everywhere once you look for discontinuous incentive schedules: taxes, social security claiming ages, benefit phase-outs, regulatory size caps, and reference-dependent pricing all generate kinks or notches (paraphrase of the survey's application list).

### 8. David Card, "Design-Based Research in Empirical Microeconomics"
Nobel Memorial Lecture, November 2021.
URL: https://davidcard.berkeley.edu/papers/CardNobelLecture.pdf

Techniques:
- Card's own origin story for his most famous design: "the idea of looking at the Boatlift arose in discussions with a talented undergraduate... who was raised in Miami" — a research idea came from a student's personal/local knowledge, not the literature.
- Build the comparison group from cities whose *prior trends* tracked the treated city closely (the parallel-trends condition), rather than picking a comparison group on convenience.
- Deliberately chase "big shocks": Richard Freeman "pushed the idea of looking for 'big shocks'... to help cut through the statistical noise in labor market data" — Card credits this directly for the boatlift and minimum-wage work.
- Prefer designs whose comparison group is itself constructed from a classical-RCT logic (a true untreated control, frozen survey instrument decided in advance) — in the NJ/PA study, "our hands were tied once we conducted the first-wave survey," which he says people found credible precisely because it couldn't be adjusted after seeing results.
- Portability as a validity check: within a decade the Mariel Boatlift design was replicated in France, Portugal, and Israel, and the NJ/PA border design in multiple countries — convergent estimates across replications is evidence the first result wasn't a fluke.
- An event-study/parallel-pre-trends check is now the default specification test: Jacobson, LaLonde, and Sullivan's mass-layoff design was credible specifically because "prior to the event the two groups had very similar earnings for many years."

### 9. Matias D. Cattaneo, Nicolás Idrobo, and Rocío Titiunik, "A Practical Introduction to Regression Discontinuity Designs: Foundations"
Cambridge Elements in Quantitative and Computational Methods for Social Science, Cambridge University Press (arXiv version dated November 22, 2019).
URL: https://arxiv.org/abs/1911.09511 (PDF: https://arxiv.org/pdf/1911.09511)

Techniques:
- "The first step to employ the RD design in practice is to learn how to recognize it" — look for any setting with a known score, a known cutoff, and a treatment probability that jumps discontinuously at that cutoff.
- RD is a research design, not an estimator: the score/cutoff/discontinuous-assignment structure "must exist and be well defined" before any regression is run — don't retrofit RD onto data that merely has a threshold-like pattern.
- The key testable condition is that units "are unable to perfectly 'sort' around this threshold" — manipulation of the running variable near the cutoff is the design-killer to check first.
- The design comes with "an extensive array of falsification tests" (density/manipulation tests, placebo cutoffs, covariate-smoothness tests) that should be run before trusting any RD estimate (paraphrase).

### 10. Alexander C. Wagenaar and Kelli A. Komro, "Natural Experiments: Research Design Elements for Optimal Causal Inference Without Randomization"
Methods Monograph, Center for Public Health Law Research, Temple University Beasley School of Law, October 2023.
URL: https://phlr.org/sites/default/files/downloads/resource/CPHLR-TheoryMethods2023_NaturalExperiments.pdf

This is a law/public-health-specific design monograph, directly useful against contaminated pre-periods:
- "Incorporate hundreds of repeated observations before and after a law takes effect, creating a time series" — a single before/after comparison is explicitly flagged as weak inference.
- "Measure outcomes at an appropriate time resolution" matched to theory about how fast the law should bite — using annual data when effects emerge within weeks will bury the effect in the wrong window.
- Build in multiple comparison jurisdictions (with/without the law, synthetic comparisons, within-jurisdiction exposed/unexposed groups, and outcomes *not* expected to move) as a bundle, not a single comparison.
- "Replicate the study in additional jurisdictions implementing similar laws" and check whether the "dose" of the law tracks the size of the effect — a dose-response test as a design element, not an afterthought.
- Nail down which date actually matters before measuring a pre-period: introduction-for-debate, enactment, legal effective date, and actual implementation are four different dates, and anticipatory or lagged effects attach to different ones — get the wrong one and your "pre-period" is already contaminated by anticipation or your "post-period" starts before real implementation.
- Check seasonality explicitly: if outcomes cycle within the year, measure pre- and post-periods "at exactly the same time each year," or a seasonal cycle can masquerade as (or hide) a law's effect.

### 11. Jonah B. Gelbach, "Can the Dark Arts of the Dismal Science Shed Light on the Empirical Reality of Civil Procedure?"
*Stanford Journal of Complex Litigation* 2, 2014, pp. 223ff.
URL: https://law.stanford.edu/wp-content/uploads/2018/05/gelbach.pdf

Law-and-econ-specific caution against a contaminated/confounded design:
- Litigants are strategic agents, not balls drawn from an urn: "the facts of litigation are behaviorally and socially generated," so an empirical design that ignores party behavior "fails to adequately represent" what actually drives the outcome measured.
- An "identification strategy" is explicitly defined as the full bundle of behavioral assumptions + statistical assumptions + data sources + estimation method — all four have to be stated, not just the statistical piece (paraphrase).
- Changes in a measured outcome (e.g., motion-grant rates after a pleading-standard change) can be driven by parties changing which cases they bring/litigate in response to the rule change itself — a selection response to the "treatment" that can masquerade as (or mute) the true effect, so the researcher must model who self-selects into the sample after the shock.

### 12. Daniel Klerman and Yoon-Ho Alex Lee, "Inferences from Litigated Cases"
*Journal of Legal Studies* 43(2), June 2014, pp. 209–248.
URL: https://masonlec.org/site/rte_uploads/files/Manne/Readings/Litigation%20and%20Civil%20Procedure%20Workshop/Klerman%20and%20Lee%20Inferences%20from%20Litigated%20Cases.pdf

The canonical law-and-econ treatment of why litigated-case samples are selected, and when you can still use them — essential reading before treating any court-record outcome as an unbiased downstream measure:
- States the core hazard directly: because litigated cases are "the outcome of the parties' choices rather than random factors," trial data reflect "significant selection effects" by construction.
- The Priest-Klein (1984) baseline result this paper revisits: under strong assumptions, selection can be so complete that a change in the legal standard produces *no* observable change in the plaintiff trial win rate — i.e., a downstream outcome (win rate) can look flat even when the underlying law genuinely changed.
- The paper's contribution is to show selection is usually *partial*, not complete, so win-rate shifts can still be informative — but only "under a wide range of reasonable conditions," meaning the researcher must justify which settlement model (screening vs. signaling vs. divergent-expectations) applies before trusting a litigated-sample outcome.
- Direct implication for picking a downstream outcome: before using any litigated-case metric (win rate, award size, motion-grant rate) as the dependent variable, check whether case composition itself could have shifted in response to the shock — the shift in composition, not the legal change, may be what's moving the number.

### 13. John H. Cochrane, "Writing Tips for PhD Students"
University of Chicago Graduate School of Business, June 8, 2005.
URL: https://www.ahmedgc.com/files/phds/cochrane_writing_tips.pdf (also at johnhcochrane.com)

Not about idea-finding directly, but Shapiro's "Four Steps" cites it as a companion resource, and two tips bear on avoiding wasted downstream effort:
- "Figure out the one central and novel contribution of your paper. Write this down in one paragraph" before doing much else — forces an early gut-check on whether the project has a real contribution.
- "A good paper is not a travelogue of your search process. We don't care how you came to figure out the right answer" — a discipline check: if you can't state the one finding, the project may not have one yet.

### 14. Paul Goldsmith-Pinkham, "Applied Empirical Methods" (Yale PhD course)
Course materials and lecture videos, GitHub repository.
URL: https://github.com/paulgp/applied-methods-phd

Verified via the repository's own listing: the course is structured as "Research Design, Randomization, and Design-Based Inference" followed by a sequence of "Canonical Research Designs" — difference-in-differences, event studies and synthetic control, a three-lecture instrumental-variables sequence (including Bartik/shift-share and examiner/judge IV designs), and a three-lecture regression-discontinuity sequence. The organizing principle stated in the repo is to "approach research papers with the desire to disentangle the underlying framework and 'experiment'" that supports the paper's causal claim — i.e., read any applied paper by first asking what natural experiment is doing the identifying work, as a deliberate reading practice for generating your own design ideas.

### 15. Susan Athey, interviewed by Simon W. Bowmaker
In *The Art and Practice of Economics Research: Lessons from Leading Minds* (Edward Elgar Publishing, 2012); interview conducted July 13, 2010.
URL: https://static1.squarespace.com/static/56ec62678a65e20b89da5f33/t/5f481c378f691221f1a3fda8/1598561335875/athey.pdf

- Her research-origin story: a summer research-assistant job translating "a real-world problem about procurement auctions" into a policy-relevant model was "transformative" — an applied problem came from an actual job, not a seminar.
- "When there's an economic problem, I come to it and ask about the best approach" — pick the method (RCT, structural model, theory) to fit the question, rather than starting from a favorite method and hunting for an application.
- On depth before breadth: "it's important to develop expertise" in a field first so you "understand the limitations of what you're doing," rather than spreading across methods before mastering any one.
- Bring in co-authors for the pieces you don't have depth in rather than forcing a solo paper past your own technical limits (paraphrase of her comment on collaborating with econometricians).

---

## Part 2. Searched for but not independently verified

Per the task's citation-hallucination discipline, these are flagged rather than described from memory, because a live fetch did not succeed or did not turn up the specific named item:

- **Jörn-Steffen Pischke, LSE lecture notes/slides on "how to find a natural experiment"** — a URL (`econ.lse.ac.uk/staff/spischke/ec524/evaluation3.pdf`) surfaced in search results, but the LSE server timed out on every fetch attempt (DNS resolved, TCP connection hung). Content not verified; do not cite without a successful fetch.
- **Chris Blattman, "How to pick a dissertation project (and why it should not be a field experiment)"** (chrisblattman.com, Feb 2013) — title confirmed to exist via search, not fetched for content in this pass.
- **Dynarski / Chetty / Gentzkow "how I find ideas" interviews** — Minneapolis Fed and Third Way interviews exist and were partially surfaced (Chetty's Minneapolis Fed interview discusses picking big cross-sectional-variance questions like intergenerational mobility across commuting zones), but no single passage was fetched verbatim on *ideation method* specifically; treat as a lead, not a sourced quote.
- **Scott Cunningham's "Mixtape" Substack post(s) on finding designs** — the Substack exists (causalinf.substack.com) and runs a "Mixtape University" video series, but no single canonical post titled around "finding a design" was identified and fetched.
- **World Bank "Development Impact" blog posts by McKenzie/Özler on "where do research ideas come from"** — the blog exists and McKenzie/Özler are confirmed regular authors, but no post with this specific theme was located.
- **Jennifer Doleac's resources page** — fetched directly; confirmed it does *not* contain a dedicated "how to find a topic" resource, despite being referenced as a possible source.
- **Kevin Bryan, "A Fine Theorem"** — about page fetched directly; contains no substantive ideation-method content beyond "this site... is really just a way for me to keep track of articles I might need in my own research."
- **Cass Sunstein / Michael Frakes dedicated ELS-identification guides** — no standalone "how to do empirical legal studies identification" essay by either author was located; Harvard's Empirical Legal Studies Series lists talk titles but not methods guides.
- **"Shock-first vs. question-first" as a named framework** — no single canonical source using this exact framing was found. The distinction is real in the literature (Card's lecture explicitly credits Richard Freeman's "look for big shocks" advice as a shock-first heuristic, while Shapiro's and Davis's guides are explicitly question/importance-first), but it should be synthesized from those sources, not attributed to a specific named essay.

---

## Part 3. Synthesized top-10 techniques

Ranked by how directly each addresses the four failure modes from the one-day kill list: (a) scoops, (b) underpowered downstream outcomes, (c) weak first stages, (d) contaminated pre-periods.

1. **Chase "big shocks," not clever instruments.** Richard Freeman's advice, relayed in Card's Nobel lecture, is to look for shocks large enough to "cut through the statistical noise" before worrying about econometric sophistication — this is the single highest-leverage defense against a weak first stage (c). *Card, "Design-Based Research in Empirical Microeconomics," 2021.*

2. **Recognize the design before you estimate anything: score, cutoff, discontinuous assignment, or score+time+group must all demonstrably exist.** Cattaneo/Idrobo/Titiunik's RD framework and Kleven's kink/notch typology both start from "learn to recognize it" as step one — this prevents retrofitting a design onto data that only superficially has a threshold. *Cattaneo, Idrobo & Titiunik, 2019; Kleven, 2016.*

3. **Before trusting any downstream outcome, check whether the sample reaching that outcome was itself reshaped by the shock.** Klerman & Lee show litigated-case outcomes can look flat (or move) purely from compositional selection, independent of the true legal effect — this is the direct fix for underpowered/misleading downstream outcomes in law-and-econ work (b, d). *Klerman & Lee, "Inferences from Litigated Cases," 2014.*

4. **Build the pre-period as a long, correctly-resolved time series, not a single snapshot — and pin down which of the four relevant dates (debate, enactment, legal effect, implementation) actually matters before you call it "pre."** This is the direct fix for contaminated pre-periods (d). *Wagenaar & Komro, "Natural Experiments," 2023.*

5. **Scoop-check by talking to people, not just searching, and go to seminars specifically to find out "where leaders are currently stuck."** Don Davis's "research frontier" advice turns the scoop problem into an ongoing practice (attend seminars, read current working papers, ask someone in the area) rather than a one-time literature search — catches a scoop before you've sunk months in (a). *Davis, "Ph.D. Thesis Research," 2001.*

6. **Treat identification strategy as a four-part bundle — behavioral assumptions, statistical assumptions, data source, and estimator — and state all four, because a design can be contaminated by actors' strategic responses even when the statistics look clean.** Gelbach's framing catches the law-specific failure mode where parties change behavior *in response to* the legal shock itself. *Gelbach, "Can the Dark Arts...," 2014.*

7. **Check the reduced form graphically before running 2SLS, and test the instrument against a subgroup that should be immune to it.** Angrist & Krueger's quarter-of-birth test on college graduates is the template: if the "immune" subgroup shows the same spurious pattern, the design is contaminated by something other than the claimed mechanism. *Angrist & Krueger, JEP 2001.*

8. **Demand portability: replicate the same design logic across jurisdictions/countries/time periods before trusting the first estimate.** The Mariel Boatlift design was independently run in France, Portugal, and Israel; the NJ/PA minimum-wage border design has been run across multiple countries — convergence across replications is direct evidence the first result wasn't a fluke (partial defense against both weak power and false positives). *Card, 2021; Angrist & Pischke, 2010.*

9. **Get ideas from institutions and conversations, not journals, and work the idea for weeks before the literature search.** Varian's "look outside the academic journals" and "don't look at the literature too soon" jointly reduce two risks at once: anchoring on someone else's (possibly already-scooped) framing, and killing a genuinely novel idea too early because it superficially resembles existing work. *Varian, "How to Build an Economic Model in Your Spare Time," 1997.*

10. **Before finalizing a downstream outcome, ask Don Davis's "skeptical colleague" question with real magnitudes attached — not just statistical significance.** Davis's test, echoed in Cochrane's "state the fact behind the result," forces an explicit check that the outcome is powered to matter economically, not just detectable statistically — the direct fix for underpowered/uninteresting downstream outcomes (b). *Davis, 2001; Cochrane, "Writing Tips for PhD Students," 2005.*

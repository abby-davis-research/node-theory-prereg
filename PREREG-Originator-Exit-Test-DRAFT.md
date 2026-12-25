# PREREGISTRATION — After the Originator Leaves: Do Independent Copies Predict Rescue?

**Status: REGISTERED on OSF, December 24, 2026, 6:16 PM Phoenix time — public immediately, no embargo.**
Registration: https://osf.io/a6tp7/ — DOI: 10.17605/OSF.IO/A6TP7
**The frozen OSF form is the scoring record.** This GitHub document is the full text the form was filled from; where the two differ, the OSF form governs. Differences identified by Grok's verification (Dec 25, 2026) are recorded in the "OSF form differences" note at the end of this file. Registered before any outcome or predictor data for this design were opened.
Prepared for Abby Davis (author, Node Theory). Companion to: *The Node Theory* (DOI 10.5281/zenodo.25432239), Study 4 / H4, and the Test 4 report (CRAN 2017 cohort).

---

## 1. The question

Study 4 (Test 4) found that, in a complete cohort of 2,381 R packages first published on CRAN in 2017, a redundancy block (authors, dependents, downloads) outpredicted originator prominence for survival at five years — while also finding that, inside that block, downloads dominated and dependents were null once downloads were counted. Two models now claim that pattern, and they disagree about what happens next:

- **Node Theory (H4).** A pattern's survival rises with the number of independent copies and active users, not with the prominence of its originator alone. Copies themselves carry survival signal.
- **Dose-and-demand (rival).** Outcomes follow how much help is delivered and how much other people already use the thing — dose and demand — not whether copies exist apart from that use. Apparent copies effects are use effects under another name.

The separating event both models point to, and the one Study 4's design could not see, is **originator exit**: what happens to a package after its original maintainer stops contributing, and whether independent copies predict its rescue once use and early effort are held fixed.

## 2. The rival's locked prediction (quoted, with scoring rules)

On December 24, 2026, replying to a public challenge on X, the AI system Grok locked the dose-and-demand prediction to Test 4's numbers, in advance of any data for this design. Verbatim from the locked statement (saved in full with the December 2026 review records):

> **Primary prediction.** After the originator leaves, once use and early effort are held fixed, independent copies do not predict rescue. The point prediction for that copies coefficient is **−0.047** on the log-odds scale, an odds ratio of **0.954**. The band I will stand on is the Test 4 primary interval, **−0.349 to +0.255**, odds ratios **0.705 to 1.290**.
>
> **What should still predict rescue.** Use stays positive, at the Test 4 downloads coefficient **+0.611** [+0.460, +0.762], odds ratio **1.842** per log unit. Early effort stays positive, at **+0.882**, odds ratio **2.416**. Those two are the model's carriers.
>
> **How to score it.** Dose-and-demand wins if the new copies coefficient, conditional on use and early effort, has a 95% interval that includes 0 and sits inside −0.349 to +0.255. Node Theory wins if that coefficient is positive and its 95% interval excludes 0. If the point estimate is positive but the interval still includes 0, neither model wins.
>
> One result already cuts against a blanket version of my rival, and it should be on the record before you lock. In Test 4, dependents added nothing for the primary maintained-at-five-years outcome (−0.047 [−0.349, +0.255]), but for the secondary outcome, any release after year five, dependents carried their own weight: **+0.417** [+0.083, +0.751], odds ratio **1.517**. If your rescue outcome is closer to "released again later" than to "still maintained around year five," that +0.417 is the number Node Theory can use against me. So the preregistration should name which outcome is primary before either of us sees the rescue data.
>
> Authors are a separate term. They kept a modest independent effect, +0.199 [+0.040, +0.359]. I would not count listed authors as independent copies, because Test 4 itself says forks and maintainers over time are the measure this design could not see.

These are transported numbers from Test 4, not a new estimate. The Node Theory prediction for the same coefficient: **positive, with its 95% interval excluding 0.**

## 3. Primary outcome — DECIDED (confirmed by the author, December 24, 2026)

Grok's locked statement raises a choice that must be made by the author before registration, because the two candidate outcomes point in different directions in the existing data:

- **Maintained at five years** (a release in years 4–6 after first publication): Test 4's **primary** outcome. On this outcome, dependents were null (−0.047 [−0.349, +0.255]) — the result the rival's prediction is transported from.
- **Any release after year five**: Test 4's **secondary** outcome. On this outcome, dependents carried +0.417 [+0.083, +0.751] — the result the copies claim can cite.

**This draft adopts: primary = maintained at five years; secondary = any release after year five.** Grounds: (1) it is Test 4's own primary outcome, so the transported predictions (−0.047, the band, +0.611, +0.882) are defined on it; (2) the December 23, 2026 nested-model check was run on this outcome, keeping the whole chain of comparisons on one estimand; (3) choosing the secondary outcome as primary after seeing +0.417 would be choosing the outcome because it favours one side — exactly what preregistration exists to prevent. The secondary outcome is retained and will be reported with the same model; a copies effect that appears only on the secondary outcome will be reported as such, not promoted.

**CONFIRMED by the author (Abby Davis) on December 24, 2026: primary = maintained at five years; secondary = any release after year five.**

## 4. Design

**Cohort.** R packages first published on CRAN in a single start year (2017, matching Test 4, if exit data permit; otherwise the most recent year for which a five-year outcome window has closed), restricted to packages whose **original maintainer exits** before the outcome window: exit = the first calendar year after which the original maintainer makes no release and no commit for 24 consecutive months, identified from CRAN version history and, where available, public repository records. Packages whose originator never exits form the comparison population for descriptive statistics only; the primary analysis is within the exit cohort.

**Outcome.** Primary: maintained at five years — a release in (year 4, year 6] after first publication, **by any maintainer, including a returning originator** (author's decision, December 24, 2026; this keeps the primary estimand identical to Test 4's, on which every transported number in Section 2 was estimated). Secondary: any release after year five. **Rescue** — a qualifying release made by someone other than the exiting originator — is coded separately and reported as its own secondary analysis; originator returns are likewise coded and reported, never silently merged or dropped. **Stated plainly, so the limitation is on the record and not only in correspondence: the primary outcome is survival, not rescue. A returning originator can carry the primary outcome even if no independent copy stepped in. The rescue analysis exists to expose exactly that case, and both are reported.**

**Predictors, all measured before exit** (first-year era measures follow Test 4's definitions unless stated):
- **Independent copies** (the contested term): **the PRIMARY copies coefficient — the one scored under Section 5 — is distinct maintainers over time**: individuals other than the originator who made at least one release before exit, counted over time, per Test 4's stated limitation. Forks of the package's public repository are a **secondary** copies measure, reported but not scored. Listed authors at year one are **not** copies. Reverse dependencies (dependents) are retained as a separate covariate so this design's copies measure can be compared against Test 4's embedding measure, not conflated with it. **Transport note (stated plainly, at the rival's own request): the locked prediction −0.047, and its band −0.349 to +0.255, are transported from Test 4's DEPENDENTS coefficient; they were not estimated on the distinct-maintainers measure scored here. The transport is an assumption of the rival model, recorded as such.**
- **Use:** downloads in the calendar year before exit (Posit CRAN mirror logs), log scale.
- **Early effort:** first-year release count (Test 4's strongest control, +0.882).
- **Authors:** number of named authors on the year-one version, entered as a **separate term** (Test 4: +0.199 [+0.040, +0.359]), never folded into copies.
- **Originator prominence:** originator's prior CRAN packages before the focal package (Test 4's measure), log scale.
- **Controls (as Test 4):** dependency count, compiled code (yes/no), birth month.

**Model.** Logistic regression on the primary outcome, mirroring Test 4's analysis code and model D (both blocks) with the copies term added as defined above. **Scale lock:** every count predictor enters as **log(1 + count)** — distinct maintainers will often be zero, and log(0) is undefined; no count enters unlogged, and no other transform is substituted after data are opened. **Dependents decision (author, December 24, 2026): dependents ARE in the scored model** as a covariate, as in Test 4's model D. The scored copies coefficient is therefore conditional on use, early effort, **and dependents**; Section 5 states this in the draft's own words. (The rival's locked quote in Section 2 says "once use and early effort are held fixed" because it transports Test 4's dependents coefficient itself; the quote stands verbatim, and the difference is named here rather than smoothed over.)

**Cohort-year lock.** The cohort start year (2017 if exit data permit, otherwise the most recent closed five-year year) is chosen and recorded in an amendment to this draft **before any outcome data are opened**; the choice, its date, and its reason are logged in the open.

**Maintainer-identity resolution rules (written here, not deferred to code).** Two maintainer records are the same person if (a) their email addresses match exactly, case-insensitive, or (b) their names match exactly after lowercasing, removing punctuation, and collapsing whitespace, AND they share at least one package or one email domain. Records meeting neither rule are different people. Name-only near-matches (edit distance 1, or initial-plus-surname) are coded as different people in the primary analysis and merged only in a labelled sensitivity analysis. The originator is the maintainer named on the package's first release. These rules are applied by script before outcomes are opened; ambiguous cases are resolved by these rules alone, never by inspecting outcomes. Report every coefficient with 95% intervals. Secondary analyses, fixed in advance: (i) the same model on the secondary outcome; (ii) nested likelihood-ratio tests in both directions (copies block over use+effort; use+effort over copies block), following the version-3 nested check; (iii) cross-validated AUC with paired-bootstrap interval and DeLong test for the copies-vs-no-copies model pair, labelled as an approximation on pooled out-of-fold scores.

## 5. Scoring rules (locked wording)

Applied to the copies coefficient from the primary model, conditional on use, early effort, and dependents (dependents are a covariate in the scored model; see Section 4):

- **Dose-and-demand wins** if the coefficient's 95% interval includes 0 **and** the **entire** interval lies inside −0.349 to +0.255 (author's clarification, December 24, 2026, accepting the rival's own proposed tightening: "sits inside" means the whole interval, not the point estimate).
- **Node Theory wins** if the coefficient is positive **and** its 95% interval excludes 0.
- **Neither wins** if the point estimate is positive but the interval includes 0, or if the interval excludes 0 on the negative side (a result neither model predicted; reported as such). **[Author's addition, not part of the rival's locked wording: the negative-side-exclusion case in this bullet was added by the author when drafting these scoring rules; the rival's locked statement covers the first three cases. This addition is retained and marked, at the rival's suggestion, December 24, 2026.]**
- **Catch-all:** any result not covered by one of the win rules above — including a negative point estimate whose interval includes 0 but extends outside the band — is reported as **neither model winning**, in those words.
- The use and early-effort coefficients are reported against their transported values (+0.611, +0.882) as a check on transport, not as a win condition for either model.
- Results on the secondary outcome are reported in full and do not change the primary scoring.

## 6. Known weaknesses, stated in advance

Usefulness remains unmeasured and is the standing confound of every model in this series: a needed package attracts downloads, forks, maintainers and survival together. Fork counts measure repository behaviour, not necessarily independent storage or use of the pattern. Maintainer identity over time must be resolved from names and email addresses in public records; the resolution rules are stated in Section 4 of this document (not deferred to analysis code), are applied before outcomes are opened, and ambiguous cases are coded by those rules, not by inspection of outcomes. Exit dating from release gaps can misclassify slow-but-alive maintainership; the 24-month rule is a convention, stated here so it can be criticised. One ecosystem (CRAN) is one ecosystem; no general sentence about human patterns is earned by this test alone, whichever way it comes out.

## 7. Conduct

Public data only (CRAN history, CRAN download logs, public repositories). No human subjects. All deviations from this document, and all corrections discovered during the run, are logged in the open, following the correction-log practice of Tests 1–4. Null and unfavourable results are reported with the same prominence as favourable ones. Authorship: Abby Davis. Analysis assistance by AI systems will be disclosed in any report, as in the earlier tests.

**Registration step (not yet taken):** timestamp this document, or a final version of it, in a public registry (OSF) before any data for this design are opened, and cite the registration in any resulting report.

---

*Draft prepared December 24, 2026, from: The Node Theory §7.3–7.4 (version 3 draft); Test 4 report and its version-3 nested-model check (FIX-REPORT, December 23, 2026); Grok's locked dose-and-demand prediction (X, December 24, 2026). Registered on OSF, December 24, 2026 — https://osf.io/a6tp7/ (DOI 10.17605/OSF.IO/A6TP7). The frozen OSF form is the scoring record.*

---

## OSF form differences (recorded Dec 25, 2026, after Grok's verification of the frozen registration)

The frozen record is the OSF form at https://osf.io/a6tp7/ (DOI 10.17605/OSF.IO/A6TP7). Grok compared the registration against this draft and confirmed the locked dose-and-demand prediction and every settled decision are in the registration word for word. Three differences, none of which changes the scoring:

1. **No file is attached to the registration.** The OSF form text refers to the full document as attached to the project files; the registration in fact has no files. A later field points to this GitHub file instead. This repository is the document's home.
2. **Missing-data rule (OSF form only).** The OSF form's missing-data field states a rule this draft did not spell out, quoted here verbatim: "No missing-data procedure is prespecified beyond the design: the cohort is enumerated from complete public CRAN history and download logs. Any package with an unresolvable outcome or predictor (for example, unresolvable maintainer identity after applying the Section 4 rules) will be reported with its count and reason, and analyses will be conducted on all available data for the primary model; any deviation will be logged in the open. No imputation is planned."
3. **Sections 6–7 as carried in the form.** The OSF form's "Other" field carries Sections 6–7 (weaknesses and additional context) in a reworded, longer form, without changing the design. The full text in this file remains the author's working version; the form's wording governs where they differ.


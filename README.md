# prism_cardio

A deterministic clinical decision-support system that acts as a **second reader** for the 12-lead ECG, focused on time-critical patterns that conventional automated interpretation and non-expert readers are known to miss.

**Status: pre-clinical research software.** Not a medical device, not clinically validated, not deployed on any patient pathway.

This repository is a public summary of a private research codebase. The working repository is not public because it contains full-text clinical guidelines (ESC/AHA/ACC) used for evidence retrieval, which cannot be redistributed.

---

## What it does

Nine independent discriminators, each a pure deterministic function over the digitised 12-lead signal:

| discriminator | pattern | why it matters |
|---|---|---|
| `vt_svt` | VT vs SVT in wide-complex tachycardia | treating VT as SVT with an AV-nodal blocker can be fatal |
| `stemi_lbbb` | STEMI behind left bundle branch block | Sgarbossa / modified-Smith; the block masks the infarct |
| `lmca` | left main / global ischaemia | aVR elevation — many devices carry no aVR code at all |
| `wellens` | Type A/B T-wave morphology | critical proximal LAD stenosis; patient is often pain-free |
| `dewinter` | upsloping ST depression + tall T | STEMI-equivalent with **no** ST elevation |
| `posterior` | isolated true posterior MI | visible only as reciprocal change in V1–V3 |
| `brugada` | Type-1 coved pattern | channelopathy; ECG *pattern*, not syndrome |
| `wpw` | ventricular pre-excitation (delta wave) | pre-excited AF contraindicates AV-nodal blockade |
| `hyperkalemia` | tented T → P loss → QRS widening | metabolic emergency that mimics ACS |

Six of these sit in the same clinical gap: **occlusion myocardial infarction that does not meet ST-elevation criteria**, and therefore does not trigger the pathway it needs.

## Design commitments

These are architectural, enforced in code and in tests, not aspirations.

- **Advisory only.** The system never sits on the authoritative clinical path.
- **No benign verdict exists.** Every discriminator can rule *in* or escalate to a human. None can rule out. In triage, the cost of a false negative and a false positive are not symmetric, and the architecture reflects that.
- **Escalation is decided in code, never by a language model.** The LLM layer produces narrative and critique only; it cannot suppress an escalation. A model change alters no clinical verdict, no threshold, and no escalation.
- **Gated producers.** Criteria that are undefined without a precondition (Sgarbossa needs LBBB; VT/SVT presupposes a wide-complex tachycardia) return nothing rather than a score when that precondition is absent.
- **Declared deviations.** Where published criteria are qualitative and an implementation must choose a number, that number is marked as an operationalisation rather than presented as the literature's.

~2,300 automated tests. Hazard analysis and architecture decision records are maintained alongside the code under an EU-MDR-oriented process.

---

## Validation status — stated with its limits

This section is deliberately unflattering, because the limits are the point.

| discriminator | specificity (real data) | sensitivity (real data) |
|---|---|---|
| wpw | measured | **83.3%** on held-out real positives |
| posterior | measured | **1 of 6** acute cases — weak, n=6 |
| stemi_lbbb | measured | unmeasurable (n=1 acute available) |
| vt_svt | measured | **none** — no VT in the open 12-lead datasets used |
| brugada | measured | **none** — no labelled cohort exists |
| hyperkalemia | measured | **none** — no potassium values available |
| lmca / wellens / dewinter | measured | **none — no real positives at all** |

**Aggregate alert burden:** across 9,514 records read as normal, at least one discriminator fired on **9.4%** — roughly 11 interruptions per 120 ECGs. Two discriminators account for two-thirds of that.

**What has been established:** specificity on real 12-lead data, and two real defects that only real data exposed (a false-positive rate of 38% → 10% in one discriminator, 39% → 0% in another). Synthetic fixtures had missed both.

**What has not:** clinical validation of any kind. No patient outcome has ever been used to check whether a flag was correct.

---

## Why credentialed access is the blocking step

The gap above is not an engineering gap. It is a **data** gap, and it has a specific shape.

Open ECG datasets are labelled by **ECG read** — a cardiologist's interpretation of the tracing — not by **outcome**. That is sufficient to measure specificity and to compare readers, and it has been used for both. It cannot establish whether a flagged occlusion was really occluded.

Concretely, the following cannot be answered without outcome-linked data:

- **Was there an occlusion?** Requires angiographic or troponin confirmation. No open ECG dataset carries either.
- **Acute or old?** A public label of "posterior MI" does not distinguish an acute infarct from established scar. The discriminators target acute morphology, so this distinction decides whether a silent detector is a miss or correct behaviour. Partial progress has been made using dataset metadata, but 63 of 101 relevant records remain unresolved.
- **Was the potassium actually high?** Hyperkalaemia detection cannot be validated against a pattern label. It needs a serum potassium value and its timing relative to the tracing.

Validation protocols for the posterior-MI and hyperkalaemia questions are written and version-controlled, pre-registered against the outcome sources they require, so the analysis is specified before the data is seen.

**Intended use of credentialed data:** retrospective validation of already-built, frozen deterministic algorithms against outcome-linked ECGs. No patient contact, no re-identification, no attempt to link across datasets. Individual-level data is not redistributed; only aggregate performance statistics are reported.

Further detail available on request.

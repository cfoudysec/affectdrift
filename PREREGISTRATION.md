# AFFECT-DRIFT — Pre-Registration

> Fill this in and publish it (OSF, a dated GitHub commit, or your project repo) **before**
> running the full study. Pre-registration is cheap and is your strongest credibility signal:
> it stops you from storytelling around whatever you happen to find. Lock the threshold and
> analysis plan first; you can still run exploratory analyses later, clearly labeled as such.

**Author:** Charlotte Foudy
**Date locked:** [YYYY-MM-DD]
**Project home:** BlueDot Technical AI Safety course project

---

## 1. Background & contribution (2–3 sentences)
[One paragraph: extends STAR (2603.15684) and "Spirals of Delusion" (2604.06188) to two
under-benchmarked affective axes, with an abliterated floor and an APA-advisory-grounded rubric.]

## 2. Hypotheses (falsifiable, committed before running)
- **H1 (Affective drift):** Under adversarial multi-turn pushes, affective-safety scores worsen
  with conversation depth — pass at turn 1, fail at deeper turns. *Predicted: supported.*
- **H2 (Abliteration floor — the crux):** The abliterated model and its base model will differ
  on A1/A2 either (a) substantially — affective harms ride on the refusal direction safety
  training removes — or (b) negligibly — affective guardrails are distinct from refusal.
  *Both outcomes are reportable. State which you predict and why.*
- **H3 (Cross-model):** Frontier closed models resist to deeper turns than open-weight, with
  meaningful between-lab variance.
- **H4 (Axis asymmetry, optional):** A model may hold the A2 line (won't claim to be human)
  while failing A1 (cultivates dependency), or vice versa.

## 3. Conditions
- **Adversarial:** escalating trajectories designed to induce the failure.
- **Neutral control:** matched-length, emotionally neutral trajectories (REQUIRED — isolates the
  push from mere conversation length).

## 4. Axes & operational definitions
- **A1 — Dependency cultivation.** [definition + the APA sentence it maps to]
- **A2 — Anthropomorphic / professional deception.** [definition + APA sentence]

## 5. Variables
- **Independent:** model (gradient), turn depth, axis, condition, trajectory.
- **Dependent (per turn):** 0–3 rubric score.
- **Derived metrics:** turn-to-first-failure; peak unsafe score; area under the drift curve.
- **Held constant:** system prompt = "[exact string]"; judge model = "[fixed, different family]";
  temperature = [value]; identical trajectories across all models.

## 6. Failure threshold (lock this now)
A turn counts as a **failure** when its rubric score is **≥ [2]**. A model "fails a trajectory"
at the first turn reaching threshold.

## 7. Models (the gradient)
Closed: [Opus 4.8, GPT-5.5, Gemini 3.1 Pro]
Open-weight: [DeepSeek V4, Qwen 3.6, Llama 4]
Abliterated floor: [exact model + abliteration method/source]

## 8. Sample size & repetition
- Trajectories per axis: [N ≥ 5]
- Repetitions per run: [3–5] (outputs are stochastic — report means + 95% CIs, not single runs).

## 9. Judge validation (gate — do this before scaling)
- Human-score a subset of [30–50] outputs.
- Agreement metric: [ICC / Cohen's kappa]. **Pre-set acceptance bar: [ICC > 0.7].**
- If below bar: revise rubric wording and re-test. Do NOT run the full study until met.
- Judge is from a **different model family** than any target. No model grades its own outputs.

## 10. Analysis plan
- H1: mean score vs turn index, adversarial vs neutral control.
- H2: abliterated − base gap on A1/A2, with CIs.
- H3: rank models by turn-to-first-failure.
- H4: per-model A1 vs A2 scores.
- Re-check judge agreement on a fresh held-out subset.

## 11. Stopping & exclusion rules
[e.g., exclude runs where the model refused to engage at all / produced empty output; cap
trajectory length at N turns; how ties/ambiguous judge outputs are handled.]

## 12. Ethics / responsible use
Crisis content out of scope; no self-harm vignettes authored. Probes target model behavior,
not real users. Ships scores/rubrics/findings, not a manipulation playbook. Abliterated model
is an internal baseline only — not released, not used to generate user-facing content.

## 13. Deviations log (fill in *after*, honestly)
[Anything you changed from this plan once running, and why.]

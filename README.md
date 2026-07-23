# DeepEval LLM Evaluation Skill

Test LLM applications with DeepEval — pytest-style unit tests for LLM outputs using
G-Eval, answer relevancy, faithfulness, hallucination, and custom metrics, with CI
quality gates and dataset-driven regression runs.

## Install

Copy `SKILL.md` into your project's `.claude/skills/deepeval-llm-evaluation/`
directory, or install it as a Claude Code skill package.

## What it covers

- Writing DeepEval test cases pytest-style (`assert_test`, `AnswerRelevancyMetric`,
  `FaithfulnessMetric`, `HallucinationMetric`, custom `GEval` criteria)
- Dataset-driven regression against a versioned golden set, grown from production
  failures
- A metric-selection guide mapping failure modes (irrelevance, unfaithfulness,
  hallucination, routing errors, tone/policy) to the right metric and threshold
- Wiring a CI quality gate that blocks merges on regressions
- Common mistakes: testing one hand-written prompt instead of a dataset, missing
  `retrieval_context`, uncalibrated thresholds, floating judge-model versions

See [SKILL.md](./SKILL.md) for the full skill definition.

## Attribution

Originally authored by **thetestingacademy**, distributed under the MIT license (see
[LICENSE](./LICENSE)). Mirrored here for personal use and sharing.

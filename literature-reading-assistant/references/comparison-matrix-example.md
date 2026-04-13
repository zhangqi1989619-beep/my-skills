# Multi-Paper Comparison Matrix Example

Use this reference when the user provides multiple papers, asks for a literature matrix, wants cross-paper comparison, or needs a field trajectory summary.

This example shows how to compare papers without collapsing them into a single blended summary.

## Example

```markdown
## Comparison Matrix

| Title | Time | Author / Institution | Research purpose | Method | Result | Immediate thoughts |
|---|---|---|---|---|---|---|
| Paper A | 2018 | Team A / University X | Establish a baseline for task T | Standard supervised model with curated dataset | Moderate improvement over previous benchmark | Useful baseline, but novelty is low and external validity is unclear |
| Paper B | 2020 | Team B / Lab Y | Improve robustness under distribution shift | Adds domain adaptation and uncertainty calibration | Better robustness, smaller gain on in-domain metrics | More valuable than Paper A because it targets a real deployment weakness |
| Paper C | 2023 | Team A + Hospital Z | Translate task T into clinical workflow | Multimodal pipeline with prospective validation | Lower raw accuracy than lab settings, but better real-world feasibility | Important shift from benchmark chasing to operational relevance |

## Cross-Paper Synthesis
- Field trajectory: The line of work moves from benchmark improvement to robustness, then to deployment realism.
- Method trend: Early work optimizes the core predictor; later work adds adaptation, calibration, and workflow integration.
- Evidence trend: Reported performance becomes less flashy but more credible as evaluation settings become more realistic.
- Open space: There is still a gap between strong retrospective results and prospective multi-site validation.

## Critical Comparison
- Paper A is useful as a reference point, but it does not substantially change the problem framing.
- Paper B contributes more methodologically because it addresses a known failure mode rather than only pushing the headline metric.
- Paper C may look weaker on raw numbers, but its evaluation setting is harder and more decision-relevant.

## Follow-Up Questions
- Which papers test external validity rather than only internal benchmarks?
- Which team is building a sustained research program rather than isolated papers?
- Where are the unresolved tradeoffs between accuracy, robustness, cost, and deployability?
```

## Usage Notes

- Keep each row concise; the synthesis section carries the cross-paper insight.
- Do not compare only metrics. Compare question framing, method choice, and evidence quality.
- If the user provides many papers, summarize clusters or trajectories instead of treating every paper as equally important.

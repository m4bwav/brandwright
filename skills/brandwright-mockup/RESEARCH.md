# Research: brandwright-mockup

Findings behind [SKILL.md](SKILL.md). Changes they caused are in [CHANGELOG.md](CHANGELOG.md); lessons from use in [LEARNINGS.md](LEARNINGS.md); test runs in [TESTS.md](TESTS.md); state in `evergreen.json`. Protocol: [MAINTENANCE.md](MAINTENANCE.md).

## Current understanding

- Code route for anything final; pictures for exploration.
- Quote every string; keep labels to 1-3 words.
- Sweep weights on one seed before batches.
- Rank on-brand pictures two at a time against real references, over several unpicked outputs; absolute scores are hard to calibrate (R-20261221-1).
- The Apache-2.0 set is unchanged: Z-Image, Qwen-Image-2512, FLUX.2 klein 4B, MOSS-Image. Newer open weights with stronger text (Qwen-Image-2.1, MiniMax-H3-Image, Ideogram 4.6 Dev) carry restricted licences.

## Open questions

- No controlled test of trigger words on LLM text encoders (Z-Image, Qwen-Image, FLUX.2) was found.
- The two volatile claims in `evergreen.json` (Qwen-Image-2512 word accuracy, klein seconds a view) were not re-measured on 2026-12-21; both need a local run.
- No published dataset-size study for UI LoRAs; the 20-40 and 40-100 counts are style-LoRA numbers.

## Search plan

Four tracks; every refresh runs at least one query on each, scoped to the period since the last refresh. Protocol: [MAINTENANCE.md](MAINTENANCE.md).

Subject (the goal and the latest thinking on reaching it):

- `text rendering in open image models`; `huggingface.co/api/models?pipeline_tag=text-to-image&sort=trendingScore` and each candidate's `license` field
- `UI generation benchmarks`

Tooling (skills, plugins, MCP servers, scripts built for this subject):

- `ComfyUI reference/edit nodes`
- `screenshot-to-code tools`
- https://github.com/figma/mcp-server-guide (commits: Figma's own skills and code-to-canvas)
- Forums and discussions: https://forum.figma.com/ (Dev Mode and MCP), https://github.com/black-forest-labs/flux2/discussions , https://github.com/Comfy-Org/ComfyUI/discussions

Practice (how others use agents on this goal):

- `brand-consistent mockup workflows with AI <year>`

Testing (how work on this subject is verified, and how skills for it are tuned):

- `OCR word accuracy (STRICT), CSD style similarity, delta-E palette checks`

## Findings

### R-20261221-1 · 2026-12-21 · Pairwise brand judging, written component notes, no licence change
- Summary: Two practice findings, both older than the last check but new here. VIST (Toloka, dated 2025-12-16) ranked 12 image systems on brand style by showing raters references and two blinded outputs, 39,300 judgments over five brands; consistency over the first four outputs separated good systems from weak ones as much as peak quality did. A 2026-02-03 proceedings paper fed brand guides to a UI code generator: weighted CSS recall was 0.29 with none, 0.31 with plain text, 0.48 with structured CSS and 0.75 with written notes per component, though its four judges mostly preferred the structured CSS output. Subject: no new Apache-2.0 image model since MOSS-Image, and no successor to FLUX.2 klein 4B. Tooling: Figma's own skills moved to 2.2.272 (2026-12-17), nothing that replaces a step here. Testing: AUV-Bench (2026-09-28) found 12 models identify the exact cause of a UI's visual fault at most 24.7% of the time, one more reason to compare instead of asking a model what is wrong.
- Track: subject, tooling, practice, testing
- Sources: https://toloka.ai/blog/vist-a-new-benchmark-for-brand-style-transfer-in-ai-image-generation/ , https://www.mdpi.com/2673-4591/120/1/37 , https://arxiv.org/abs/2609.34854 , https://github.com/figma/mcp-server-guide , https://huggingface.co/Qwen/Qwen-Image-2.1
- Magnitude: 0.3
- applied: C-20261221-1

### R-20261015-1 · 2026-10-15 · Text accuracy, reference routes, code route, evaluation
- Track: subject, tooling, practice, testing
- Sources: [2026-10-15-ui-lora-practice-and-fact-check.md](../../ai-docs/research/2026-10-15-ui-lora-practice-and-fact-check.md) (every source and its date is listed there)
- Magnitude: n/a (creation)
- applied: C-20261015-1

# Learnings: brandwright-mockup

Procedural lessons for [SKILL.md](SKILL.md). Research lives in [RESEARCH.md](RESEARCH.md); changes in [CHANGELOG.md](CHANGELOG.md); test runs in [TESTS.md](TESTS.md). Format and write-time gate: [MAINTENANCE.md](MAINTENANCE.md). Retired entries go to LEARNINGS-ARCHIVE.md.

## Active

### L-005 · 2026-12-22 · `one-queue-file`: read a job's status and its place in the queue, not only its outputs
- Trigger: `gen`, `sweep` and `ref` polled `/history` with a plain request in a loop. One poll that a loading server did not answer ended the run with a traceback, and waiting behind another program's job counted against `--timeout`. The caption command had a second loop with other gaps, and several sibling plugins had their own.
- Hypothesis: a loop like this looks finished after the first good render, and every copy learns the busy cases separately.
- Rule: queue, wait, upload and download only through `../brandwright/scripts/comfy_queue.py`. Its copies in the sibling plugins are kept equal, and so is its test file.
- Evidence: C-20261222-1; `tests/test_comfy_queue.py`; tried on a real server behind another render: 97 seconds in the queue with a 60 second limit, and the picture came back
- Scope: skill
- Status: active · helpful 0 · harmful 0 · last_confirmed 2026-12-22

### L-004 · 2026-10-16 · `fonts-fail-quietly`: a render can fall back to another font without a word
- Trigger: `render` opens the mock-up from disk in a fresh browser with no login session. `@font-face` URLs that need a login, or that refuse pages opened from disk (no CORS header), fail, and the browser draws the next font in the stack. On a public site the fonts loaded; on a company intranet that is the likely failure.
- Hypothesis: nothing in the PNG says the font is wrong unless someone compares it with a captured page.
- Rule: `render` now prints `warning: font X did not load`. When it does, ask for the font files and point `@font-face` at local copies in the kit, then render again; never hand over a fallback-font render as on brand.
- Evidence: T-20261016-3, C-20261016-1
- Scope: skill
- Status: active · helpful 0 · harmful 0 · last_confirmed 2026-10-16

### L-003 · 2026-10-16 · `fallbacks-hide-wrong-variable-names`: check variable names against brand.css
- Trigger: a dry-run mock-up used `var(--bw-color-primary, #1a65a6)`; brand.css calls it `--bw-primary`. The fallback value drew the right colour, so the mistake was invisible, and the mock-up would not follow a re-captured brand.css.
- Hypothesis: agents guess token names from habit (`color-primary`, `spacing-md`) instead of reading the file.
- Rule: list the names first (`grep -o -- "--[a-z0-9-]*" brand.css | sort -u`) and use only those. Write `var(--name)` without a fallback, so a wrong name shows up as a missing style instead of a hard-coded colour.
- Evidence: T-20261016-3
- Scope: skill
- Status: active · helpful 0 · harmful 0 · last_confirmed 2026-10-16

### L-002 · 2026-10-16 · `base-loras-weak-on-turbo`: judge base-trained LoRAs on the base graph
- Trigger: LoRAs trained on Z-Image base and generated on the Turbo graph changed the output only a little, while ai-toolkit's samples on the base model showed the brand strongly.
- Hypothesis: the distilled Turbo weights drift from the base the LoRA was trained against.
- Rule: generate base-trained LoRAs on the `zimage` graph (needs `z_image_bf16.safetensors` in ComfyUI); use Turbo only for quick drafts, or train with `--model zimage_turbo` when Turbo is the target.
- Confirmed by T-20261016-4: on the base graph, brand 1.0 + residual site 1.0 gave recognisable design-system start pages (masthead, header, bold heading, green start button, even its arrow at brand 1.4); Turbo with the same brand LoRA gave clean but generic rounded UI. The base graph costs about 78 s a picture against 13 s on Turbo.
- Evidence: T-20261016-1, T-20261016-4, ../brandwright-train T-20261016-1
- Scope: skill
- Status: active · helpful 1 · harmful 0 · last_confirmed 2026-10-16

### L-001 · 2026-10-15 · `ref-copies-logos-garbles-long-text`: the reference route copies the brand mark and only short quoted labels survive
- Trigger: first `ref` run on a captured government site: its crest and wordmark were redrawn in both pictures; "Get email updates" was right, a five-word title came out misspelled, and unquoted lines were nonsense.
- Hypothesis: klein copies salient reference details; text beyond a few words is beyond the 4B model.
- Rule: keep labels to one to three quoted words, expect the logo to appear (never let such a picture leave the company), and rebuild anything with real copy through the code route.
- Evidence: T-20261015-1
- Scope: skill
- Status: active · helpful 0 · harmful 0 · last_confirmed 2026-10-15

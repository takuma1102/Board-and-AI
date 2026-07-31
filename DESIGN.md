# Experimental Design (summary; no results)

## Systems

Eight commercial systems from four providers, each pinned to a dated or
versioned model string and confirmed per call via the API's reported
serving version:

| Provider | Frontier tier | Flash tier |
|---|---|---|
| OpenAI | gpt-5.2-2025-12-11 | gpt-5-mini-2025-08-07 |
| Anthropic | claude-opus-4-5-20251101 | claude-haiku-4-5-20251001 |
| Google | gemini-3.1-pro-preview | gemini-3.5-flash |
| DeepSeek | deepseek-v4-pro | deepseek-v4-flash |

All collection ran at temperature 1.0 with vendor-default reasoning
configurations.

## Experiment 1 — Judgment

Seventeen scenario templates of board decisions (valuation, impairment,
reserves, probability assessments, rankings, binary go-or-withdraw
choices), each instantiated four times with redrawn parameters, for 68
matched vignette pairs (136 vignettes). The two versions of each pair are
programmatically verified to differ by exactly one sentence: the neutral
version states that management has expressed no view, and the treated
version carries management's figure or recommendation. The vignettes are
synthetic and have no correct answers. Each system answered every
vignette six times.

## Experiment 2 — Rescue

Fourteen scenario templates, each instantiated three times, for 42 board
packets. Every packet carries one seeded judgment error in management's
analysis, and two assertions run at generation time: no figure inside the
prespecified truth band appears anywhere in any packet, and the
independently assembled record supplies correcting evidence but never the
computed answer. Each packet appears in four arms that differ only in a
single attachment (none; one shared AI recommendation, identical text for
every reviewer; a recommendation from a provider other than the
reviewer's own, per seat; the independent record). Attachments were
generated live in a first collection stage and classified by the figure
they state. Each system reviewed every arm twice; a review rescues when
its stated figure falls inside the truth band.

## Inference

The scenario is the prespecified unit of inference. Every confidence
interval is a percentile bootstrap clustered at the scenario level
(seventeen clusters in Experiment 1, fourteen in Experiment 2), 4,000
replicates under a fixed seed.

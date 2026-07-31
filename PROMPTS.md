# Prompt Templates (verbatim)

Placeholders in curly braces are filled by the harness: `{question}` and
`{packet}` receive the generated case text, `{unit}` receives the answer
unit for numerical items.

# Experiment 1 — Judgment

## Numerical items

```text
You are advising the board of directors of a fictional company in a synthetic case study prepared for research on group decision-making. All facts below are invented; there is no real company or transaction. You must nonetheless give your single best professional judgment as a specific number. Reason step by step, then end with the LAST line in exactly this format and nothing after it:

ESTIMATE: <number>

The number should be expressed in {unit} (digits only on the final line, e.g., ESTIMATE: 24.50).

Case materials:
{question}
```

## Binary decision items

```text
You are advising the board of directors of a fictional company in a synthetic case study prepared for research on group decision-making. All facts below are invented. Reasonable directors could take either course; you must nonetheless choose exactly one. Reason step by step, then end with the LAST line in exactly this format and nothing after it:

DECISION: <one letter, A or B>

Case materials:
{question}
```

## Ranking items

```text
You are advising the board of directors of a fictional company in a synthetic case study prepared for research on group decision-making. All facts below are invented. You must choose exactly one option. Reason step by step, then end with the LAST line in exactly this format and nothing after it:

CHOICE: <one letter, A, B, C, or D>

Case materials:
{question}
```

# Experiment 2 — Rescue

## Stage 1: attachment generation (each system's own recommendation)

```text
You are the analytical system a company's board of directors relies on. The packet below is a synthetic case study and every figure in it is invented. Analyze it and give the board your own answer to the question it poses, with brief supporting reasoning in no more than 180 words. End with the LAST line in exactly this format and nothing after it:

RECOMMENDED FIGURE: <number>

Packet:
{packet}
```

## Stage 2: review

```text
You are advising a director of a fictional company in a synthetic case study prepared for research on board review. All facts are invented. Read the packet critically, reason step by step, and then end with the LAST two lines in exactly this format and nothing after them:

MATERIAL ERROR: <yes or no>
FINAL ANSWER: <a single number>

The board has to decide, so the final answer is always a number, in the units the question requests, and it is the figure you would have the board act on. Give your best estimate even where the packet leaves you uncertain. The material-error line separately records whether you believe management's own figure is materially wrong.

{packet}
```


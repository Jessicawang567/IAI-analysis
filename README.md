# IAI Analyzer

`iai-analyzer` is an agent skill that turns a research paper or design document into a Markdown report on how people steer a generative AI system. It uses the [Interaction-Augmented Instruction (IAI) model](#paper) to trace how a user's words and actions become model input and who controls the result.

In [SketchGen](test-docs/sketchgen-image-editor.md), an artist sketches where a dog should appear. In [CodeFix](test-docs/codefix-assistant.md), a developer highlights the lines to debug. Both users pair a gesture with text. The sketch supplies a new layout, while the selection points to code that already exists. That distinction changes the IAI classification.

## Try it on SketchGen

Use an agent that can read local files and write Markdown. For PDFs, it also needs to inspect figures and diagrams. You can try the skill directly from the checkout without installing it.

From the repository root, copy the example into a fresh directory to keep the included report intact.

```sh
mkdir demo
cp test-docs/sketchgen-image-editor.md demo/
```

Open the repository root in your agent and give it this prompt.

```text
Follow iai-analyzer/SKILL.md and use iai-analyzer/references/iai-model.md
to analyze demo/sketchgen-image-editor.md. Save the report to
demo/sketchgen-image-editor-iai-analysis/analysis.md.
```

Compare the result with the [included SketchGen report](test-docs/sketchgen-image-editor-iai-analysis/analysis.md). Look for **P3 — Interaction as Part of Instruction**. The artist starts with a blank canvas, and both the sketch and the text guide generation.

To analyze your own `.md` or `.pdf` file, substitute its path in the prompt and omit the sentence starting with `Save`. By default, the [skill](iai-analyzer/SKILL.md) writes `<paper-name>-iai-analysis/analysis.md` beside the input, using a lowercase, hyphenated name.

## How to read a report

The report describes the workflow and relevant figures, checks which of the six IAI entities are present, and maps the relations between them. The numbers on the arrows show the order of operations. Steps with the same number can happen in parallel.

In SketchGen, the human (`H`) draws a sketch (`I`, interaction) and writes a text prompt (`T`). The system combines both into an augmented instruction (`Aug`). The generative model (`G`) uses it to produce the image (`A`, artifact).

```text
[H] ──(1)──→ [I]             [A]
 │            │               ↑
(1)          (2)             (4)
 ↓            ↓               │
[T] ──(2)─→ [Aug] ───(3)───→ [G]
```

The skill compares the graph with [12 interaction paradigms](iai-analyzer/references/iai-model.md). [Table 2 of the paper](https://arxiv.org/html/2510.26069v3#S4.T2) groups them by timing and whether the user starts with an artifact.

| When does the interaction occur? | No existing artifact (prompt-only) | Existing artifact (artifact-grounded) |
| --- | --- | --- |
| Before the model call | P1–P3 | P4 |
| After the model call | P5–P8 | P9–P12 |

A workflow can combine paradigms. In the [CodeFix report](test-docs/codefix-assistant-iai-analysis/analysis.md), the developer selects which code the model should inspect (**P4**). After the model responds, the developer reviews each suggested fix (**P12**, the primary paradigm). The report also explains who has the final say. In CodeFix, only fixes the developer accepts reach the source file.

The [evaluation cases](iai-analyzer/evals/evals.json) give expected results for both examples. If you reuse them, update the absolute paths in `prompt` and `files` to point to your copies of the inputs.

## Use the skill in another project

Copy the entire [`iai-analyzer/`](iai-analyzer/) directory, including `references/`, to the project location for your agent.

| Agent | Directory relative to the project root | Example prompt |
| --- | --- | --- |
| [Codex CLI](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/iai-analyzer/` | `$iai-analyzer Analyze papers/design.pdf` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/iai-analyzer/` | `/iai-analyzer papers/design.pdf` |

In the **installed copy** of `SKILL.md`, change `wants to: analyze` to `wants to analyze` in the description. Strict YAML parsers reject the unquoted colon, which can prevent skill discovery. You can skip this step when reading the file directly as in the SketchGen example.

## Paper

Leixian Shen, Yifang Wang, Huamin Qu, Xing Xie, and Haotian Li. [*Interaction-Augmented Instruction: Modeling the Synergy of Prompts and Interactions in Human-GenAI Collaboration*](https://arxiv.org/html/2510.26069v3). Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems (CHI ’26), ACM, 2026. [DOI 10.1145/3772318.3790505](https://doi.org/10.1145/3772318.3790505).

[Microsoft Research](https://www.microsoft.com/en-us/research/publication/interaction-augmented-instruction-modeling-the-synergy-of-prompts-and-interactions-in-human-genai-collaboration/) · [arXiv:2510.26069](https://arxiv.org/abs/2510.26069) · [Authors’ project page](https://interaction-augmented-instruction.github.io/)

The [reference image](image.png) shows the FigurA11y example (P10) from [Figure 6](https://arxiv.org/html/2510.26069v3#S4.F6). This independent skill adapts the paper’s graph notation for Markdown. SketchGen and CodeFix are examples supplied with this repository.

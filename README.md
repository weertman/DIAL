# ![DIAL · Dialogue-Informed Agentic Loops. Five stages: Manifest, Thesis, Scope, Report and Release. Thesis and Report repeat until approved.](DIAL_BANNER.jpeg)

**DIAL (Dialogue-Informed Agentic Loops)** is a protocol for writing research reports by talking through the work. You read, question the evidence and decide what the report should say. AI agents assemble the research record, draft the text, check it against the sources and carry your decisions into the next version.

DIAL has two aims: **reduce the work of writing without giving up scientific rigor**, and **help readers reproduce results and understand why the authors reported them**. You choose how much of that record to share.

[Try the skill](#get-started) · [Follow a worked example](docs/example.md) · [Read the agent instructions](SKILL.md)

## What a conversation changes

> **Researcher:** “The count doubled. Can we say there were twice as many animals?”
>
> **Colleague:** “We also spent twice as long looking.”
>
> **Researcher:** “Right. Show the counts and the effort together. Leave abundance open.”

The researchers agree to show search effort, then ask for hourly rates during review. The agent checks the field log. The revised report reads:

> Observers recorded 12 sightings in 30 minutes on the first visit and 24 in 60 minutes on the second. Both visits yielded 24 sightings per hour.

A reader can check the calculation against the field log. A decision note explains why the authors stopped short of a claim about abundance. The conversation itself can stay private. [Follow this fictional example from source to release →](docs/example.md)

## How a project runs

![Two loops. First, the lead reviews and corrects the thesis until it is ready for discussion. Then researchers discuss the evidence and confirm decisions as agents draft, check and revise the report.](docs/two-loops.svg)

1. **[Manifest](docs/1-manifest.md).** Agree on what the agent may read, which sources count, who confirms decisions and what you intend to share.
2. **[Thesis](docs/2-thesis.md).** The agent writes a broad account of the project, including dead ends, contradictory results and open questions. The person running DIAL corrects missing context with the agent until they approve a version for discussion. This is a research record, not a degree thesis. No meeting is needed for these corrections.
3. **[Scope](docs/3-scope.md).** Everyone reads the approved thesis. Record a discussion, alone or with colleagues. The agent proposes what to include, what to leave out and why. You confirm the decisions and the plan.
4. **[Report](docs/4-report.md).** Read a checked draft and talk through it, citing lines, figures or sections. Confirm the agent's account of what you decided before it revises. Repeat until you approve the final report.
5. **[Release](docs/5-release.md).** Prepare a separate package for each audience, or keep the work private. Review exactly what will be shared.

People change their minds mid-conversation. The [discussion guide](docs/discussion.md) tells the agent how to handle withdrawn suggestions and unresolved disagreements. The [review guide](docs/critics.md) tells it when to stop: a factual contradiction must be resolved before release, even if the authors like the prose.

## How much should you share?

A transcript preserves context a summary may miss. It may also contain things someone would never put in a paper. Decide what fits your project. You might publish the report, methods and data; add a record of decisions and caveats; or include drafts, reviews, transcripts and agent sessions where appropriate. Different audiences can receive different materials.

**Agree before recording or processing. Approve again before sharing.** A private discussion can inform a public decision note without anyone being quoted. Keep the working record private unless you have agreed otherwise.

## Get started

DIAL is a **skill**: a set of instructions an AI agent follows inside an existing research project. It is not a recording app or a hosted service. You need an agent that can work with files and a way to record and transcribe a discussion with permission. One person thinking aloud is enough.

Copy the whole skill folder into your agent's skills directory. For example, with Claude Code:

```bash
git clone https://github.com/weertman/DIAL.git ~/.claude/skills/dial
```

Or point a file-capable agent at [SKILL.md](SKILL.md) with the `docs/` folder beside it. Open your research project and try:

> Start DIAL. Ask me where you may work and what must stay private. Help me identify the sources and stop when the manifest is ready for review.

To pick up later:

> Resume DIAL. Show me the last confirmed version, any unresolved questions and what you need from me next.

Use the tools your team already trusts. No particular model, discipline, typesetting system or version-control system is required. You still need time to read the material and check the science.

## Status

DIAL is an experimental protocol. The example illustrates the method, not evidence that it saves time or improves papers. A complete, shareable real-project demonstration and a comparative evaluation are still needed. See [how to evaluate a pilot](docs/5-release.md#optional-evaluate-dial).

<details>
<summary>Optional tools and related projects</summary>

- Figures: [ChenLiu-1996/figures4papers](https://github.com/ChenLiu-1996/figures4papers)
- LaTeX: [ndpvt-web/latex-document-skill](https://github.com/ndpvt-web/latex-document-skill)
- Writing and citation checks: [KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills)
- Checking a paper against its code: [claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)
- Field-specific methods: [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)

</details>

[Apache License 2.0](LICENSE)

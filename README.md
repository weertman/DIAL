![](./DIAL_BANNER.jpeg)

**DIAL (Dialogue-Informed Agentic Loop)** is a protocol for writing a research report with AI agents. Recorded discussion among the researchers steers the agents, in place of manual drafting or unsupervised automation. This repository packages the protocol as a skill: instructions an AI coding agent follows inside an existing project.

> This is one way to do dialogue-guided report writing, not the definitive one. Adapt it to your team, tools and field.

## How a project goes

1. **Manifest.** The agent scans your project, asks which material is current, and writes an index of what counts as a source.
2. **Thesis.** The agent writes one long document covering everything in the manifest. You read it and record a discussion of it. It is written once; errors are corrected in the report.
3. **Scope.** From that discussion the agent writes down what the report will claim and include. You confirm it.
4. **Report.** The agent drafts the report. You read each version and record a discussion of it, citing line and figure numbers, and the agent revises from the transcript. This repeats until you say the report is finished.
5. **Release.** The agent prepares `dial/` for publication with your project.

Optionally, the finished report is compared blind against one written without the discussions.

## What to expect

- Discussions are recorded because people say reasons, doubts and caveats aloud that they leave out when typing.
- It is slow by intent. You read each document, then talk it through at length, alone or with co-authors. A project takes several sittings over days or weeks.
- You need a way to record a discussion and get a transcript with speaker names. One recorded track per speaker works best; one person thinking aloud is enough.
- After each discussion the agent lists the decisions it heard and changes nothing until you confirm them. A one-line reply will do.
- Separate agents check every document against its sources and your decisions before you see it. You remain responsible for what the report says.
- The record is published with your project: manifest, thesis, every report version you discussed, transcripts and decision logs. Everyone recorded agrees to this first.

The agent's instructions are in [SKILL.md](SKILL.md) and [docs/](docs/).

## Install

Copy or clone this folder to wherever your agent loads skills, for example:

```bash
git clone https://github.com/weertman/DIAL.git ~/.claude/skills/dial
```

Then open your project and ask the agent to start DIAL on it. Everything DIAL writes goes into a `dial/` folder; your own files are not moved.

## Optional skills

DIAL uses whatever tools the agent has. These are worth installing if you write papers:

- Figures: [ChenLiu-1996/figures4papers](https://github.com/ChenLiu-1996/figures4papers)
- LaTeX: [ndpvt-web/latex-document-skill](https://github.com/ndpvt-web/latex-document-skill)
- Writing and citation checks: [KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills)
- Checking a paper against its code: [claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)
- Field-specific methods: [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)

## Status

- The protocol has not yet been run from start to finish on a real project.
- The banner shows an earlier version of the stages.
- Still to add: a worked example with its manifest, thesis, transcripts, decision logs, report versions and session logs, with names removed and no raw audio.

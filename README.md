# DIAL — Dialogue-Informed Agentic Loop

**DIAL (Dialogue-Informed Agentic Loop)** is a human-in-the-loop research workflow where recorded, transcribed discussions steer multi-agent AI systems. Researchers pool source files, talk through ideas to guide drafting, and iterate via line-referenced verbal critiques and AI revisions until the paper is ready to publish.

> **Note:** This repository serves as a platform for sharing and demonstrating the concept of dialogue-guided report generation—it is not meant to be *the* definitive or canonical implementation of DIAL. The approach is general and can take many shapes depending on your team, tools, and domain.

---

## Core Workflow

* **Core Concept:** DIAL uses recorded human conversation—rather than manual drafting or unsupervised automation—to steer multi-agent AI systems from raw research materials to a finished paper.
* **Information Pooling:** AI gathers, extracts, and summarizes raw inputs (files, emails, GitHub repos, PDFs) into a shared, queryable pool.
* **Pre-Discussion Briefing:** Multi-agent creator-critic loops produce a concise human-facing brief so collaborators enter discussions aligned on the same evidence. A human prompts this report into existence using best practices, and it is disseminated to the dialogue team prior to meeting so everyone has time to review it. The brief generated is a comprehensive theses scale analytical report of the data pool.
* **Voice-Driven Ideation:** Researchers hold unhurried, purposeful conversations recorded with per-user audio tracks (e.g., via Discord) and transcribed via speech-to-text (STT). Agentic workflows combine the transcripts, and researchers optionally add written addendums.
* **Multi-Agent Drafting:** Specialized models split the heavy lifting—such as Claude for coordination, analysis, and writing, and Gemini subagents for search, summarization, and critique—to generate a full draft. A human prompts the report into existence using best practices, and the draft is distributed to the research team for review.
* **Line-Referenced Critique Loop:** Humans review the draft in recorded critique sessions, referencing specific line numbers for agentic interpretability. The resulting STT transcripts drive iterative AI rewrites—guided by a human prompter using best practices—until the authors are satisfied.
* **Packaging & Release:** Agents handle final formatting and preparation for open distribution (e.g., arXiv). Packaged with the final report is the whole generation process, the data pool files, the STT transcripts, the session logs of the creating agents. This is to improve transparency outside researchers to interrogate the process of generation.
* **Validation:** Benchmark human+AI papers against pure-AI outputs using domain-expert human reviewers.

---

## Repository Contents

This repository will include:

* **Data Pile Examples:** Sample pooled source materials used to seed the workflow.
* **Audio STT Transcripts:** Combined, speaker-attributed speech-to-text transcripts (plus optional written addendums).
* **AI-Generated Reports:** Drafts generated using best practices, alongside post-critique refined versions.
* **AI-Generated Session Logs:** Full logs of what the human user sees, including the prompts used to generate and revise reports.
* **Audio-to-Text Code:** Scripts and pipelines used to convert per-user audio into text.

### Privacy & Exclusions

* **No raw audio files** are stored in this repository.
* **No sensitive information** is included (e.g., student names, API keys, credentials, or personal information of authors).

---

## TODO

- [ ] Add example data pile
- [ ] Add audio-to-text (STT) processing scripts
- [ ] Upload anonymized STT transcripts
- [ ] Add initial and refined AI-generated reports
- [ ] Add human-facing AI session logs and prompts

![DIAL — Dialogue-Informed Agentic Loop](./DIAL_BANNER.jpeg)

# DIAL — Dialogue-Informed Agentic Loop

**DIAL (Dialogue-Informed Agentic Loop)** is a human-in-the-loop research workflow where recorded, transcribed discussions steer multi-agent AI systems. Researchers pool source files, talk through ideas to guide drafting, and iterate via line-referenced verbal critiques and AI revisions until the paper is ready to publish.

> **Note:** This repository serves as a platform for sharing and demonstrating the concept of dialogue-guided report generation—it is not meant to be *the* definitive or canonical implementation of DIAL. The approach is general and can take many shapes depending on your team, tools, and domain.

---

## Core Workflow

- **Core Concept:** DIAL uses recorded human conversation—rather than manual drafting or unsupervised automation—to steer multi-agent AI systems from raw research materials to a finished paper.
- **Information Pooling:** Humans and AI collaborate to gather, extract, and summarize raw inputs (files, emails, GitHub repos, PDFs) into a shared, queryable data pool.
- **Pre-Discussion Briefing:** Guided by a human prompter using best practices, multi-agent creator-critic loops produce a comprehensive, thesis-scale analytical report of the data pool. This report is disseminated to the dialogue team prior to meeting so collaborators have time to review it and enter discussions aligned on the same evidence.
- **Voice-Driven Ideation (Round 1 Discussion):** Researchers hold unhurried, purposeful conversations interrogating the analytical report, recorded with per-user audio tracks (e.g., via Discord) and transcribed via speech-to-text (STT). Agentic workflows combine the transcripts, and researchers optionally add written addendums.
- **Multi-Agent Drafting:** Specialized models split the heavy lifting—such as Claude for coordination, analysis, and writing, and Gemini subagents for search, summarization, and critique—to synthesize the report and audio transcripts into a full draft that reduces complexity. A human prompts the draft into existence using best practices, and it is distributed to the research team for review.
- **Line-Referenced Critique Loop:** Humans review the draft in recorded critique sessions, referencing specific line numbers for agentic interpretability. The resulting STT transcripts and human prompts drive iterative AI rewrites—designed to further reduce complexity, improve human interpretability, and sharpen agent understanding of the data—until the authors are satisfied.
- **Transparent Packaging & Release:** Agents handle final formatting and preparation for open distribution (e.g., arXiv). Bundled with the final report is the complete generation record—data pool files, STT transcripts, and agent session logs—to maximize transparency and allow outside researchers to interrogate and audit the generation process.
- **Validation:** Benchmark human+AI papers against pure-AI outputs using domain-expert human reviewers.

---

## Repository Contents

This repository will include:

- **Data Pile Examples:** Sample pooled source materials used to seed the workflow.
- **Audio STT Transcripts:** Combined, speaker-attributed speech-to-text transcripts (plus optional written addendums).
- **AI-Generated Reports:** Drafts generated using best practices, alongside post-critique refined versions.
- **AI-Generated Session Logs:** Full logs of what the human user sees, including the prompts used to generate and revise reports.
- **Audio-to-Text Code:** Scripts and pipelines used to convert per-user audio into text.

### Privacy & Exclusions

- **No raw audio files** are stored in this repository.
- **No sensitive information** is included (e.g., student names, API keys, credentials, or personal information of authors).

---

## TODO

- [ ] Add example data pile
- [ ] Add audio-to-text (STT) processing scripts
- [ ] Upload anonymized STT transcripts
- [ ] Add initial and refined AI-generated reports
- [ ] Add human-facing AI session logs and prompts

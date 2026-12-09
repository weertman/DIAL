# DIAL
DIAL (Dialogue-Informed Agentic Loop) is a human-in-the-loop research workflow where recorded, transcribed discussions steer multi-agent AI systems. Researchers pool source files, talk through ideas to guide drafting, and iterate via line-referenced verbal critiques and AI revisions until the paper is ready to publish.

TODO for this repo

this repo will contain..

the data pile examples
audio STT transcripts
ai generated reports (report generated from best practices + after refinement)
ai generated session logs (what the human user would see + user prompts to generate reports)

code by which the audio is turned into text, but not the raw audio files
no sensitive information (e.g., student names, important codes like api keys, personal information of authors)

* **Core concept:** **DIAL** (**D**ialogue-**I**nformed **A**gentic **L**oop) uses recorded human conversation—rather than manual drafting or unsupervised automation—to steer multi-agent AI systems from raw research materials to a finished paper.
* **Information pooling:** AI gathers, extracts, and summarizes raw inputs (files, emails, GitHub repos, PDFs) into a shared, queryable pool.
* **Pre-discussion briefing:** Multi-agent creator-critic loops produce a concise human-facing brief so collaborators enter discussions aligned on the same evidence.
* **Voice-driven ideation:** Researchers hold unhurried, purposeful conversations recorded with per-user audio tracks (e.g., via Discord) and transcribed via speech-to-text (STT).
* **Multi-agent drafting:** Specialized models split the heavy lifting—such as Claude for coordination, analysis, and writing, and Gemini subagents for search, summarization, and critique—to generate a full draft.
* **Line-referenced critique loop:** Humans review the draft in recorded critique sessions, referencing specific line numbers for agentic interpretability; transcripts drive iterative AI rewrites until the authors are satisfied.
* **Packaging & release:** Agents handle final formatting and preparation for open distribution (e.g., arXiv).
* **Validation:** Benchmark human+AI papers against pure-AI outputs using domain-expert human reviewers.

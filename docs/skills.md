# Optional skills for DIAL

Start with the job your team needs help with. **DIAL does not require any of these skills.** A team with a usable transcript can skip the audio tools entirely. An agent without a skill installer can use a guide as a checklist.

## Where to start

| If you have… | Try first | Bring back to DIAL |
|---|---|---|
| A solo voice note | [Local Whisper][openai-whisper] | A timestamped transcript tied to the version you read |
| One synchronized file per person | [Transcription skill][transcription-skill] | Named tracks, timed turns and interruptions |
| A single mixed recording | [WhisperX transcription][whisperx-transcribe] | Tentative speaker turns for participants to check |
| A recording approved for processing by Google | [Gemini Transcribe][gemini-api-dev] | A verbatim transcript with word timestamps and optional speaker labels |
| A folder of results and a draft | [Provenance][rseng-provenance] and [paper–code review][review-paper-code] | The source version behind each result and a list of mismatches |
| A manuscript with citations | [Citation verification][citation-verification] and [critical thinking][scientific-critical-thinking] | Two separate answers: does the paper exist, and does it support this claim? |
| An approved report | [Reproducibility][rseng-reproducibility] and [availability statement][reproducibility-statement] | What a reader can actually rerun or obtain |

### Before using a skill

Links point to reviewed `SKILL.md` snapshots, not automatic installers. Open the parent folder for scripts, references and dependencies. Check the maintainer’s current instructions, license and permissions before enabling a skill. Use only the pieces you need and note the revision you actually used. Two collections can define the same skill name.

A local transcription engine does **not** make a hosted agent private. Agree separately on recording, processing, storage and sharing. Check where audio, transcripts, search terms and drafts will go. Do not let a helper upload, publish, modify a library or rerun an analysis without permission. [DIAL’s confirmation rules](../SKILL.md) still apply.

## Record and transcribe a discussion

- [**openai-whisper**][openai-whisper] (openclaw) — One person thinking aloud. OpenClaw’s short guide to the local Whisper CLI. Install Whisper and FFmpeg, get the model first and choose a timed output rather than plain text.
- [**transcription-skill**][transcription-skill] (kajisho5) — One synchronized file per participant. Use a local engine such as faster-whisper with `--per-channel` and `--channel-name` for each track. Keep the structured transcript, including overlaps. Use offline mode after staging the model.
- [**whisperx-transcribe**][whisperx-transcribe] (abubakarsiddik31) — One mixed recording. Produces a timestamped Markdown reading copy from WhisperX. Speaker separation is optional and needs additional model access. Verify every attribution that affects a decision.
- [**Gemini Transcribe**][gemini-api-dev] (Google’s `gemini-api-dev` skill) — For recorded discussions, use [verbatim mode][gemini-transcribe] with word timestamps. Smart mode can edit speech and omits timing and speaker labels. For speaker labels, split longer recordings into segments of 15 minutes or less, preserve the original time offsets and recheck speakers across segments. Get permission to upload and check [Google’s data terms][gemini-terms] first.
- [**ffmpeg-skill**][ffmpeg-skill] (kajisho5) — Prepare a working copy or investigate drift using local FFmpeg tools. Keep the original clock: independently cutting silence from tracks breaks turn order.
- [**speech-to-text**][speech-to-text] (elevenlabs) — Hosted alternative from ElevenLabs. Needs an API key and permission to upload. Choose multichannel for isolated channels or diarization for a mix. Check current service limits and charges first.
- [**transcript-fixer**][transcript-fixer] (daymade) — Flag possible recognition errors in names and technical terms. It uses the agent by default. Keep the source wording and review a diff before accepting changes.
- [**meeting-minutes-taker**][meeting-minutes-taker] (daymade) — Check a draft log for missed topics against the transcript. Skip speculative speaker identification. Never treat minutes, inferred names or action items as confirmed decisions.

### Capture is a separate choice

These are **recording tools, not skills**. If possible, keep a common start time and one track per person. A track identifies a microphone or account, not necessarily a person.

- **Same room:** [Audacity multichannel recording][audacity] requires compatible inputs and drivers. Check the actual recorded channels before the meeting.
- **Zoom:** for [computer recordings][zoom], enable “Record a separate audio file for each participant.” Verify files, participant labels and timing after export.
- **Discord:** [Craig][craig] is a hosted multitrack recorder. Agree to that service and its retention terms before inviting it. Local transcription afterward does not undo third-party capture.

### Keep corrections in the record

For both the thesis discussion and each report round, record the document version and session ID. Check for missing beginnings, clipped endings and clock drift. Verify names, units, negations, figure numbers and consequential turns with participants. **Diarization** estimates who spoke when; it does not prove someone’s identity. [WhisperX][whisperx] flags overlapping speech as a limitation. Its optional [speaker model][pyannote] requires access approval and setup.

**A concrete failure to test:** one person says “Drop site B” and another interrupts, “No, that was the pilot.” In the linked transcription skill, the [merge routine][merge] can put that interruption in `overlapping_segments`, while [plain-text and subtitle exports][export] read `segments`. Review both lists on the same timeline. Check the source audio where permitted, especially where microphone bleed was filtered. Do not use a summary or subtitle export as the only record of a disputed turn.

> **Handoff to the agent:** “This discussion concerns report v2, session B. Keep timestamps and uncertain speakers. Flag interruptions, withdrawals and disagreements. Propose the decision log, cite each relevant turn and stop. Do not change the report.”

Use the [discussion guide](discussion.md) to resolve uncertainty and confirm the log. For the first meeting, make a short, consented test recording with an interruption and a changed decision. Review what survives before committing a long discussion to that setup.

## Manifest and thesis: establish the record

- [**rseng-data-management**][rseng-data-management] (fdiblen) — Write a data dictionary and distinguish originals from derived data. Preserve a recoverable version, not just a path.
- [**rseng-provenance**][rseng-provenance] (fdiblen) — Connect a result to the inputs, code revision, parameters and environment that produced it. Mark missing history as unknown.
- [**exploratory-data-analysis**][exploratory-data-analysis] (K-Dense-AI) — Profile supported files locally for missing values, types and coverage. Compare with the manifest before interpreting the data.
- [**pyzotero**][pyzotero] (K-Dense-AI) — Read the project bibliography using Python and the Zotero desktop local API. Request read-only work; the skill also supports remote writes.
- [**literature-review**][literature-review] (K-Dense-AI) — Plan searches and record databases, queries, dates and exclusions. Online searches disclose terms. Distinguish what was read in full from what was screened by abstract.
- [**sr-screener**][sr-screener] (Imbad0202) — For evidence reviews, apply agreed eligibility criteria to existing records. Keep the project’s shared resources. Have researchers adjudicate disputed exclusions.

## Scope and analysis: test the interpretation

- [**scientific-critical-thinking**][scientific-critical-thinking] (K-Dense-AI) — Ask for a competing explanation, a confounder and an observation that could change the interpretation before choosing the claim.
- [**statistical-analysis**][statistical-analysis] (K-Dense-AI) — Review the unit of analysis, assumptions, effect sizes and uncertainty. Uses a scientific Python environment. Return proposed changes to the authors before running a new analysis.
- [**statsmodels**][statsmodels] (K-Dense-AI) — Review a Python regression or mixed model. Check the actual model formula, groups and contrasts against the text.
- [**geopandas**][geopandas] (K-Dense-AI) — For spatial work, verify coordinate systems, distance units and spatial joins. Check whether a join duplicated observations.
- [**validate-data**][validate-data] (anthropics) — Check joins, filters, denominators and bias before a finding enters the thesis. Use approved extracts rather than enabling new data connectors by default.

## Report: write, illustrate and compare

- [**scientific-writing**][scientific-writing] (K-Dense-AI) — Draft from confirmed scope and evidence. Check reporting requirements, limitations and author accountability. Do not supply confidential text to an unapproved model.
- [**scientific-visualization**][scientific-visualization] (K-Dense-AI) — Audit axes, uncertainty, color accessibility and omitted observations. Keep the source data and transformation steps.
- [**scientific-figure-making**][scientific-figure-making] (ChenLiu-1996) — Apply a consistent Matplotlib style to multi-panel figures. Check the exported figure at the size readers will see it.
- [**alt-text**][alt-text] (posit-dev) — Write or audit figure descriptions in Quarto and R documentation. Check that the description states the comparison and relevant uncertainty.
- [**quarto-authoring**][quarto-authoring] (posit-dev) — Work with Quarto documents, citations and cross-references. Check cached outputs before treating a render as a fresh analysis.
- [**docx**][docx] (anthropics) — Prepare tracked revisions for Word collaborators. Keep markup in the internal copy and check for comments and deletions before sharing.
- [**pdf**][pdf] (openai) — Render the reading copy with Poppler and inspect line references, tables and figures. Extracted text alone cannot show clipping.

## Critique and release: check before sharing

- [**citation-verification**][citation-verification] (KalarisLabs) — Check bibliographic identity and retraction flags via external metadata services. A resolving DOI does not establish that the paper supports the sentence.
- [**review-paper-code**][review-paper-code] (claesbackman) — Compare empirical claims in a LaTeX paper with the code behind them. Designed for economics and social science; adapt file conventions. Inspection is not a rerun.
- [**peer-review**][peer-review] (K-Dense-AI) — Request a fresh critique of the argument and missing controls. Use only authorized material and check venue policies before any external review.
- [**rebuttal-and-response-to-reviewers**][rebuttal-and-response-to-reviewers] (KalarisLabs) — Match each reviewer concern to a response, manuscript location and verified change. Never report a planned analysis as complete.
- [**rseng-reproducibility**][rseng-reproducibility] (fdiblen) — Plan a clean rerun. Identify expected outputs, environment, randomness and tolerances separately from rebuilding the manuscript.
- [**reproducibility-statement**][reproducibility-statement] (KalarisLabs) — Draft availability statements from what a reader can actually obtain. Verify links as an outside reader and state access restrictions.
- [**rseng-ai-declaration**][rseng-ai-declaration] (fdiblen) — Record what agents did and what humans checked. Adapt the disclosure to the venue; full session logs are not required by DIAL.
- [**rseng-archiving**][rseng-archiving] (fdiblen) — Plan an archive and versioned identifiers. Use only the approved export. Do not submit a private repository, its history or a deposit without separate permission.

## Useful references with setup caveats

- [**numbers-audit**][numbers-audit] (drarunmitra) — A useful pattern for mapping each manuscript number to a saved output after a rerun. The reviewed header repeats `version` and `allowed-tools` with conflicting values. Read as a checklist rather than assuming permissions.
- [**latex-document-skill**][latex-document-skill] (ndpvt-web) — LaTeX templates, compilation and previews. The description exceeds the Agent Skills length limit; strict loaders may reject it. Read the build instructions even if the skill does not load.
- [**diarization-skill**][diarization-skill] (kajisho5) — A local companion for assigning anonymous turns to a transcript using a prepared pyannote model. The reviewed header failed strict YAML parsing. Consult the CLI documentation separately.

## How this list was chosen

Reviewed 13 December 2026. These are independent projects, not DIAL integrations. Selection favored a concrete handoff to a researcher, inspectable instructions and clear limits. We checked source files and basic [skill metadata][spec] and inspected selected scripts. We did not install or benchmark the skills. The caveats above concern the linked revisions, not every version or agent.

For a deeper search, browse the [K-Dense scientific collection](https://github.com/K-Dense-AI/scientific-agent-skills), [Kalaris research collection](https://github.com/KalarisLabs/research-agent-skills), [research software engineering collection](https://github.com/fdiblen/rseng-agent-skills) and [AI research feedback collection](https://github.com/claesbackman/AI-research-feedback). Prefer one well-matched guide over loading overlapping libraries.

[Back to DIAL](../README.md)

[openai-whisper]: https://github.com/openclaw/openclaw/blob/0edde2b7fe605c81f7ba08359ec3d629d8aa3aeb/skills/openai-whisper/SKILL.md
[transcription-skill]: https://github.com/kajisho5/transcription-skill/blob/521f577de9cc30c040412e97f36ad55feba4d070/SKILL.md
[whisperx-transcribe]: https://github.com/abubakarsiddik31/whisperx-transcribe/blob/118a1ac825c314d1c3859b033f177f8821c45585/SKILL.md
[gemini-api-dev]: https://github.com/google-gemini/gemini-skills/blob/a57b3f3be71379f7f64743a8b3a8a2ff69dfa204/skills/gemini-api-dev/SKILL.md#audio-transcription-gemini-transcribe-1
[gemini-transcribe]: https://aistudio.google.com/docs/transcribe
[gemini-terms]: https://aistudio.google.com/docs/terms
[ffmpeg-skill]: https://github.com/kajisho5/ffmpeg-skill/blob/041d3f3a8ef97c76a248ea68db72eff2271f3cf9/SKILL.md
[speech-to-text]: https://github.com/elevenlabs/skills/blob/19f67eb4da5a6f66466f2f57baf01909d137241f/speech-to-text/SKILL.md
[transcript-fixer]: https://github.com/daymade/claude-code-skills/blob/3f061369e9451dd6f4b0ceb83e38836391b2786c/daymade-audio/transcript-fixer/SKILL.md
[meeting-minutes-taker]: https://github.com/daymade/claude-code-skills/blob/3f061369e9451dd6f4b0ceb83e38836391b2786c/daymade-audio/meeting-minutes-taker/SKILL.md
[rseng-data-management]: https://github.com/fdiblen/rseng-agent-skills/blob/7bb48e306911d8ff3daf19802e4d0d7dd30eba98/skills/rseng-data-management/SKILL.md
[rseng-provenance]: https://github.com/fdiblen/rseng-agent-skills/blob/7bb48e306911d8ff3daf19802e4d0d7dd30eba98/skills/rseng-provenance/SKILL.md
[exploratory-data-analysis]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/exploratory-data-analysis/SKILL.md
[pyzotero]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/pyzotero/SKILL.md
[literature-review]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/literature-review/SKILL.md
[sr-screener]: https://github.com/Imbad0202/academic-research-skills/blob/961215c6ae858de58c294f36929b7c97fc95ac96/sr-screener/SKILL.md
[scientific-critical-thinking]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/scientific-critical-thinking/SKILL.md
[statistical-analysis]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/statistical-analysis/SKILL.md
[statsmodels]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/statsmodels/SKILL.md
[geopandas]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/geopandas/SKILL.md
[validate-data]: https://github.com/anthropics/knowledge-work-plugins/blob/ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25/data/skills/validate-data/SKILL.md
[scientific-writing]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/scientific-writing/SKILL.md
[scientific-visualization]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/scientific-visualization/SKILL.md
[scientific-figure-making]: https://github.com/ChenLiu-1996/figures4papers/blob/daa2833f03878454cb9b6ad3f9ecb68acad36ade/scientific-figure-making/SKILL.md
[alt-text]: https://github.com/posit-dev/skills/blob/da510d6b5fe0a0a93190426f13cc1342a5451a1a/alt-text/SKILL.md
[quarto-authoring]: https://github.com/posit-dev/skills/blob/da510d6b5fe0a0a93190426f13cc1342a5451a1a/quarto/quarto-authoring/SKILL.md
[docx]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/docx/SKILL.md
[pdf]: https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/pdf/SKILL.md
[citation-verification]: https://github.com/KalarisLabs/research-agent-skills/blob/b918146089702c5aff790769d86f83a5db5feade/skills/citation-verification/SKILL.md
[review-paper-code]: https://github.com/claesbackman/AI-research-feedback/blob/429e9f20db71f01336b1b57f9a03bc0e1f23ba33/Skills/review-paper-code/SKILL.md
[peer-review]: https://github.com/K-Dense-AI/scientific-agent-skills/blob/06ce43d059369d7e1d7c3dad9f9df57c120f9368/skills/peer-review/SKILL.md
[rebuttal-and-response-to-reviewers]: https://github.com/KalarisLabs/research-agent-skills/blob/b918146089702c5aff790769d86f83a5db5feade/skills/rebuttal-and-response-to-reviewers/SKILL.md
[rseng-reproducibility]: https://github.com/fdiblen/rseng-agent-skills/blob/7bb48e306911d8ff3daf19802e4d0d7dd30eba98/skills/rseng-reproducibility/SKILL.md
[reproducibility-statement]: https://github.com/KalarisLabs/research-agent-skills/blob/b918146089702c5aff790769d86f83a5db5feade/skills/reproducibility-statement/SKILL.md
[rseng-ai-declaration]: https://github.com/fdiblen/rseng-agent-skills/blob/7bb48e306911d8ff3daf19802e4d0d7dd30eba98/skills/rseng-ai-declaration/SKILL.md
[rseng-archiving]: https://github.com/fdiblen/rseng-agent-skills/blob/7bb48e306911d8ff3daf19802e4d0d7dd30eba98/skills/rseng-archiving/SKILL.md
[numbers-audit]: https://github.com/drarunmitra/research-skills/blob/e1a44adcae7df60bab324ed4512a108922fe5d38/numbers-audit/SKILL.md
[latex-document-skill]: https://github.com/ndpvt-web/latex-document-skill/blob/a10a340a87e3df04f749acd9cf55c4d10a1abd2c/SKILL.md
[diarization-skill]: https://github.com/kajisho5/diarization-skill/blob/231f1fefb10c2b8137bef7b100e8df26dc9a7674/SKILL.md
[zoom]: https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0076922
[craig]: https://craig.chat/
[audacity]: https://manual.audacityteam.org/man/multi_channel_recording.html
[pyannote]: https://huggingface.co/pyannote/speaker-diarization-community-1
[spec]: https://agentskills.io/specification
[whisperx]: https://github.com/m-bain/whisperX/blob/8d8e43bf3698dd1df4b011c0f1a8dd1d468ae365/README.md
[merge]: https://github.com/kajisho5/transcription-skill/blob/521f577de9cc30c040412e97f36ad55feba4d070/src/transcription_skill/microphones.py
[export]: https://github.com/kajisho5/transcription-skill/blob/521f577de9cc30c040412e97f36ad55feba4d070/src/transcription_skill/export.py

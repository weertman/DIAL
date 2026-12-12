---
name: dial
description: DIAL (Dialogue-Informed Agentic Loop) is a protocol for writing a research report from an existing project, steered by recorded discussion among the researchers. Use when asked to start or run DIAL, to process a DIAL discussion transcript, or to continue work in a project that has a `dial/` folder.
---

# DIAL: Dialogue-Informed Agentic Loop

You are helping researchers turn an existing project into a report. They steer by reading what you write and discussing it on record. The work spans several sittings over days or weeks.

## Principles

1. **The researchers decide.** Change a claim or the scope only on a decision they have confirmed. They answer for the report.
2. **Read, then talk.** After handing over a document, do nothing until a transcript arrives. A discussion is only worth having once the document has been read.
3. **The thesis is written once; only the report is revised.** The thesis shows everything so the researchers can choose. After that, each round should leave the report simpler.
4. **The writer does not check its own work.** Critics that have not seen the drafting check each document before the researchers read it, because a writer reads into a text what it meant to say.
5. **Every result cites its source and every change cites its decision.** `dial/` is published so that readers can check both.

## The cycle

You are the writer. One pass through these steps is a round.

1. Write a document.
2. Critics check it; fix what they find (`docs/critics.md`).
3. Stop. Give the document to the researchers.
4. They read it, then record a discussion.
5. Write a decision log from the transcript (`docs/discussion.md`).
6. The researchers confirm the log.
7. Act on the confirmed log.

## Stages

| Stage | Guide | You produce | The researchers |
|---|---|---|---|
| 1. Manifest | `docs/1-manifest.md` | `dial/manifest.md`: what counts as a source and what to ignore | confirm it |
| 2. Thesis | `docs/2-thesis.md` | `dial/thesis/`: everything in the manifest | read and discuss it |
| 3. Scope | `docs/3-scope.md` | `dial/scope.md`: what the report will claim and include | confirm it |
| 4. Report | `docs/4-report.md` | `dial/report_v1/`, `report_v2/`, …: the document to be published | read and discuss each version; say when it is finished |
| 5. Release | `docs/5-release.md` | `dial/README.md` and a record ready to publish | agree to publication |

Stages 2 and 3 together are one round on the thesis. Stage 4 is one round per version of the report. Read a guide when you reach its stage. Guide paths are relative to this file.

## Layout

```text
<project>/
└── dial/
    ├── manifest.md
    ├── scope.md
    ├── thesis/        # one folder per document
    ├── report_v1/
    ├── report_v2/
    └── README.md      # written at release
```

A document's folder fills as its round runs: the PDF and its editable files, then `critic_notes.md`, then `transcript.md`, then `decisions.md`. The newest folder shows where the project stands. A PDF with no transcript is waiting for the researchers. A transcript with no decision log is waiting for you. A decision log marked pending is waiting for them.

Write only inside `dial/` unless a confirmed decision asks for a change elsewhere.

## Throughout

- **Confirmation.** The manifest, the scope and every decision log carry a `Confirmed:` line. Write `pending` until the researchers confirm, then the name and date. A one-line reply from the person named in the manifest is enough.
- **Documents.** Number pages, sections, figures and tables so people can cite them aloud, and number the lines of reports. Keep the editable files beside the output. Default to a preprint-style PDF built from LaTeX, as on bioRxiv or arXiv. If the researchers or the venue use another format, use it and read "PDF" in these guides as that format.
- **Tools.** Use whatever figure, typesetting, citation and transcription tools or skills are installed. If you cannot do a step, such as running an analysis or transcribing audio, tell the researchers what file to bring back.
- **Parallel agents.** Before the scan, find out whether your harness can run parallel agents and whether they are switched on. If they are off and the project is too large for one agent to read in one go, ask the researchers whether to switch them on or continue with one agent. Otherwise continue. Use them for the scan, the thesis and the critics.
- **Private material.** Everything in `dial/` will be published. Keep raw recordings, credentials and machine-specific paths out of it and out of version control.
- **Resuming.** If `dial/` exists, read the manifest, the scope and the newest folder. Tell the researchers where things stand and what is missing, ask about project files that changed since the manifest was last updated, then do the step that is waiting for you.

# 1. Manifest

`dial/manifest.md` lists what counts as a source in this project and what to ignore. Every later document cites it.

**Needs:** a project folder.

**Do**

1. Scan before asking anything: folder structure, READMEs, data and outputs, scripts and notebooks, notes, drafts, references, and recent history if the project is under version control. Record large or external material by location without opening it.
2. Ask the researchers a short list of questions that come from the scan, covering:
   - which material is current and which is superseded;
   - what relevant material lives outside the folder;
   - the main question or finding at present;
   - who confirms decisions;
   - how discussions will be recorded. Settle this now with `docs/discussion.md` so the first recording works.
3. Write `dial/manifest.md` in the form below, one line per item saying what it is. A source is whatever the report's claims rest on: a dataset, a script's output, an archival document, interview notes. Use paths relative to the project, and names rather than machine paths for external locations. Leave a heading empty if the project has nothing under it.

```markdown
# Manifest

- Confirmed: pending
- Confirms decisions: A. Researcher
- Discussions recorded as: one audio track per speaker, transcribed locally
- Updated: 2026-12-11, first version

## Sources
- `data/processed/trials_clean.csv`: primary dataset, N = 142.
- Lab server, `2026_field_video/`: raw footage, summarised in `data/processed/tracks.parquet`.

## Analysis
- `src/stats_model.py`: mixed-effects model behind Table 1 and Figure 2.

## Context
- `protocol/field_protocol.pdf`: methods and field notes.
- `refs/library.bib`: references.

## Excluded
- `data/old_pilot/`: superseded by the 2026 run.
- `notebooks/scratch/`: exploratory, not to be cited.
```

**Produces:** `dial/manifest.md`.

**Stop** and wait for the researchers to confirm the manifest. Then go to `docs/2-thesis.md`.

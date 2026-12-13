# 1. Manifest · What counts as evidence?

**Start with boundaries.** Ask the person running DIAL (the *lead*) where you may read and write, what to avoid, and which tools, services and agents may see the material. Honor existing instructions. Keep working files out of public repositories, shared folders and automatic exports unless explicitly authorized. This skill's `.gitignore` does not protect a different project.

Scan the permitted material before asking detailed questions. Look for results, methods, data, scripts, notebooks, field notes, references and earlier drafts. Index large or restricted collections by an approved reference. Distinguish material inspected from material merely located.

Ask only what the scan leaves unclear: the research question, current versus superseded material, outside sources, who approves the thesis, who confirms decisions and how discussions will be captured. One person can play all roles. Agree on [recording and processing](discussion.md) before the first discussion.

## Choose what to share

Ask **who should be able to see what?** Record a starting choice in the manifest. These are examples, not mandatory tiers. Mix them by artifact, participant or audience. If undecided, keep everything private.

| Choice | What the intended audience may receive, subject to approval |
|---|---|
| Private | No distribution. Keep the working record for the team. |
| Report | Report plus permitted sources, methods and reproduction instructions. |
| Decisions | Add decisions, reasons, alternatives and caveats, paraphrased if needed. |
| Process | Include selected thesis or report versions, comparisons and reviews. |
| Dialogue | Include approved excerpts, transcripts or shareable agent session records. |

A team might share decisions publicly and transcripts only with collaborators. Specify what may be retained and for how long. Permission to collect, process or retain material is not permission to disclose it. Revisit choices at any time; expanding access requires fresh permission. Check the actual [release](5-release.md) separately.

## Write `manifest.md`

Give each source a stable reference and a way to recover the version used: an archived copy, dated edition, commit, dataset version or digest with a retrievable location. Record limits on access. No particular software is required.

```markdown
# Manifest · M1
Confirmed: pending
Lead and decision confirmer: A. Researcher
Question: How did counts differ between surveys?
Access: approved survey folder only; local processing
Discussion: separate tracks; permissions pending
Sharing: public report and paraphrased decisions; transcripts team-only
Retention: delete recordings after transcript verification, as agreed

- S1 · survey.csv, archived edition 2 — final counts, inspected
- S2 · field notebook, survey dates, pp. 8–9 — effort and methods
- Excluded · training survey — different sampling method
```

**Stop for confirmation.** If the evidence base changes later, preserve the previous manifest, identify affected conclusions and confirm the revision before relying on it. Do not silently substitute a newer file at the same path.

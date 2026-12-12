# Discussion

A discussion is the researchers talking about one document after they have read it: one person thinking aloud, or several on a call. Expect it to be long.

## Recording

The transcript needs timestamps and speaker names. A recording that mixes several voices cannot be separated reliably afterwards, so agree the method before the first discussion:

- **One track per speaker**, recorded by the call platform or by each person. Preferred: attribution is exact.
- **One mixed recording**, from a room microphone or the platform's own transcript. Software separates the speakers; ask the researchers to check the names.

Ask speakers to name the page, line, figure or section they are talking about. Everyone recorded should know that they are being recorded and that the transcript will be published.

Written comments can add to a discussion but do not replace it. Save them as `notes.md` beside the transcript, with author and date, and log them the same way. Log instructions typed to you in the same decision log, with the date.

## Transcript

Save it as `transcript.md` in the folder of the document discussed, one turn per paragraph. Remove only what a speaker asks to strike, and mark each removal. If the same document is discussed again, append under a dated heading.

```text
[00:14:02] Alice: The variance in Figure 2 looks wrong.

[00:14:09] Bob: The outlier is the third site.
```

## Decision log

Read the whole transcript before writing. People propose things and drop them later; what counts is where they ended up.

Write `decisions.md` in the same folder:

```markdown
# Decisions: report_v1

Confirmed: pending

## Settled
- [00:14:22] Alice: "Drop the tank B trials, the sensor drifted."
  - Change (cut): remove Figure 3; move `data/tank_b/` to Excluded in the manifest.
- [00:31:05] Bob: "The threshold result needs the caveat about site 3."
  - Change (add): state the caveat at line 212.

## Open
- [00:52:40] Alice and Bob disagree on whether the site effect is real.
  - Alice: it survives the sensitivity check. Bob: the check used the same sites.
```

- Each settled item gives the timestamp, the speaker, their words, the change it calls for, and whether it cuts or adds. An addition needs someone to have asked for it.
- Record the reasons and caveats the researchers gave, not only their instructions.
- Do not resolve a disagreement. Put both positions under Open, leave the document unchanged on that point, and carry the item into the next log until it is settled.
- For the thesis, list errors the researchers found under a third heading, Errata.

Then stop. Change nothing until the researchers have read the log, corrected it if needed, and confirmed it. After that, apply the changes. Where a decision affects the manifest or the scope, update that file in place and add a dated line naming the decision.

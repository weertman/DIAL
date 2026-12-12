# Critics

Critics check a document before the researchers read it.

Give each critic only the document, the manifest and the sources it lists, the scope, and the confirmed decision logs. Use a subagent or a new session so that it has not seen the drafting. If you have neither, check from the files alone, say so in `critic_notes.md`, and ask the researchers to spot-check the evidence.

Run four checks, in parallel if you can:

- **Evidence.** Every number, quotation, figure and table matches its source.
- **Decisions.** The document does what the confirmed decision logs and the scope say, and nothing else. For the thesis, which has neither yet: everything in the manifest is covered and nothing excluded is used.
- **Sceptical reader.** Gaps in the argument, claims stronger than the evidence, missing limitations, references that cannot be verified.
- **Clarity.** Figures are legible, captions complete, numbering intact, wording plain.

Merge the findings into `critic_notes.md` in the document's folder, each with its location in the document. Then, for each finding:

- If the fix leaves every claim saying what it said, make it and note it.
- If the fix would change what a claim says, or the scope, correct any number to match its source but leave the claim as written, and list the finding under "Questions for the researchers" at the end of `critic_notes.md`.

Check again with a fresh critic and append its findings. Stop when a pass adds only wording or questions already listed, or after three passes.

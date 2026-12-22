# Visuals · What should a reader see first?

A correct thesis can still bury its point. Researchers can only discuss what they managed to take in, so show the point first and keep the detail behind it.

These are defaults. Depart from one when the material or venue calls for it, and tell readers why. Draw only on manifest sources. If a source lacks an interval, repeat runs or timings, say so. Computing them is a new analysis and needs the usual authorization.

## Open with one page

Open every thesis and report version with a summary on **one printed page**. In a format without pages, keep to about 300 words, one figure and one small table. Put it before any background (PLAIN 2011). In two small trials, adding a summary table to a long review helped readers find and understand the key results (Rosenbaum et al. 2010).

The limit is the point: a five-page summary needs its own summary. If it does not fit, group items or cut whole ones. Keep the caveats that make the remaining ones true. Do not shrink the type or add pages. A document that already fits on one page needs no summary. An invented example:

```markdown
# Summary · Thesis v2

## Takeaways
1. A is slightly more accurate than B: 0.83 vs 0.82 (one run each,
   no interval). Section 4
2. B is three times as fast: 120 vs 40 frames per second. Section 5
3. Neither works on night footage. Section 7

## Trade-offs
[Figure: accuracy against speed, one labelled point per method]
- A gains accuracy and costs speed. Its feature extractor is six
  times larger.
- B gains speed and costs a little accuracy. How much of the speed
  comes from its smaller extractor was not measured.

## Open decisions
- Does the report need night footage? Labelling 200 night frames
  would settle it. All 12 open questions: Section 9
```

- **Takeaways.** Seven at most, each with its key number, uncertainty and section. Put those that bear most on the open decisions first. Include negative or contrary results that could change a decision.
- **Trade-offs.** Plot the two measures the decision turns on, and put any others in the table. Share an axis only between values measured under the same conditions, such as speeds on the same hardware; otherwise use separate panels and say so. For each option give the main gain, the main cost and **the design difference that causes them**, or say the cause is unknown. Omit this heading when nothing is compared.
- **Open decisions.** The few that matter most, with the evidence that would settle each, or the options if it is a judgement. Point to the full list. In a report, call this *Open questions*.

A thesis summary does not recommend an option, because that choice belongs to the discussion. It can say which option leads on each measure. A report summary states only claims the authors confirmed. Every number also appears in the body with its source.

A long thesis can follow this page with a **section guide**: one line per body of evidence, in order, giving its finding. Full coverage belongs there, not in the summary.

If a venue requires its own opening, such as an abstract, keep the summary as a cover page on the reading copy.

## Show how each method works

Readers cannot weigh a trade-off between methods they cannot picture. Before comparing results, give each method a descriptive name, a sentence on how it works and **the same kind of figure**. A diagram for one method and none for the others is confusing.

Show the structure: the parts, what passes between them, and their size or cost where known. Draw the methods in one layout with matching stages lined up (Matlen et al. 2020). Mark what differs and keep what is shared plain. A common worked example can help but is optional.

## Then figures, tables and prose

Lead a body of evidence with a figure when it shows data or a mechanism better than words. Otherwise lead with the finding. Decoration does not help: an infographic of a text summary was better liked but taught readers no more (Buljan et al. 2018). Add a table when readers need exact values, then prose that interprets. Write results headings as findings so that the headings alone tell the story. Use only images the manifest allows for this audience.

**Figures**

- **Title data figures with the finding.** “B runs three times as fast as A (120 vs 40 frames per second),” not “Speed by method.” Claim no more than the data show: a slanted title changes what readers take away (Kong et al. 2018). Diagrams take descriptive titles.
- **Make the point the most visible thing.** If the caption points to something the chart does not make prominent, readers take away what the chart shows instead (Kim et al. 2021). Highlight and annotate the pattern (Ajani et al. 2022). In a thesis, highlight the pattern, not a preferred option.
- **Compare positions on a shared axis,** not angles, areas or shades (Franconeri et al. 2021). Plot the difference itself when that is the message. When methods were scored on the same items, show the paired difference and its interval: separate intervals can overlap even when the difference is clear.
- **Show the spread.** Plot individual runs when there are few (Weissgerber et al. 2015). Say what each interval is, such as SD or 95% CI, and give the n. Many researchers misjudge what CI and standard-error bars imply (Belia et al. 2005).
- **Do not exaggerate.** Start bars at zero. Scale other axes to the smallest difference that matters. Narrowing the axis inflated differences in line charts as well as bars, and marking the break did not fix it (Correll et al. 2020).
- **Label marks directly** instead of using a legend (Franconeri et al. 2021). Give each option one colour and shape, and keep them, the units and the order the same in every figure.
- **Use colour only for meaning.** Check that it survives greyscale and colour-vision deficiency, and avoid rainbow scales (Crameri et al. 2020). Use a local checker; do not upload figures without permission.
- **Keep it readable at printed size.** No text under 7 pt. The caption gives the finding, axes, marks and n. Put the figure beside the text that discusses it.

**Tables.** Order rows by the value under discussion and say which value that is. Round to the digits that matter (Ehrenberg 1977). Give units and uncertainty, and mark whether higher or lower is better.

**Wording.** Open each paragraph with its point. Use one descriptive name for each thing; jargon slows readers even when it is defined (Shulman et al. 2020). If people will meet a code elsewhere or say it aloud, add it in brackets at first use and in figure labels. Give both values beside a ratio.

## Check it

People who know what a figure shows overestimate how obvious it is to others (Xiong et al. 2020). The first two checks therefore need a reviewer who has not read the document: a fresh agent, or a researcher. If there is nobody, record that they were not run.

1. **Figure test.** Show each figure at its printed size without title or caption. For a data figure, ask what stands out first; it should be the titled finding. For a diagram, ask how the method works or what differs between the methods. If the answer is wrong, check the title against the data, then redesign the figure. Do not just lengthen the caption.
2. **Summary read.** Show the summary alone. Is it one page? Can the reader state the takeaways, the trade-offs, **why the options differ** and what is left to decide?
3. **Whole copy.** Check the rendered document against this guide, including captions, numbering and wording.

Record the results in `critic_notes.md` and act on them as in the [review guide](critics.md#act-on-findings). A title or highlight that claims more than the data show is a factual finding, not a matter of style.

## Sources

Most are experiments or reviews, often with students or online participants rather than researchers. Treat them as good defaults, not proof for your readers.

- Ajani K et al. (2022) Declutter and focus: empirically evaluating design guidelines for effective data communication. *IEEE Transactions on Visualization and Computer Graphics* 28(10):3351-3364. https://doi.org/10.1109/TVCG.2021.3068337
- Belia S, Fidler F, Williams J, Cumming G (2005) Researchers misunderstand confidence intervals and standard error bars. *Psychological Methods* 10(4):389-396. https://doi.org/10.1037/1082-989X.10.4.389
- Buljan I et al. (2018) No difference in knowledge obtained from infographic or plain language summary of a Cochrane systematic review: three randomized controlled trials. *Journal of Clinical Epidemiology* 97:86-94. https://doi.org/10.1016/j.jclinepi.2017.12.003
- Correll M, Bertini E, Franconeri S (2020) Truncating the y-axis: threat or menace? *Proceedings of CHI 2020*, 1-12. https://doi.org/10.1145/3313831.3376222
- Crameri F, Shephard GE, Heron PJ (2020) The misuse of colour in science communication. *Nature Communications* 11:5444. https://doi.org/10.1038/s41467-020-19160-7
- Ehrenberg ASC (1977) Rudiments of numeracy. *Journal of the Royal Statistical Society, Series A* 140(3):277-297. https://doi.org/10.2307/2344922
- Franconeri SL, Padilla LM, Shah P, Zacks JM, Hullman J (2021) The science of visual data communication: what works. *Psychological Science in the Public Interest* 22(3):110-161. https://doi.org/10.1177/15291006211051956
- Kim DH, Setlur V, Agrawala M (2021) Towards understanding how readers integrate charts and captions: a case study with line charts. *Proceedings of CHI 2021*, 1-11. https://doi.org/10.1145/3411764.3445443
- Kong H-K, Liu Z, Karahalios K (2018) Frames and slants in titles of visualizations on controversial topics. *Proceedings of CHI 2018*, 1-12. https://doi.org/10.1145/3173574.3174012
- Matlen BJ, Gentner D, Franconeri SL (2020) Spatial alignment facilitates visual comparison. *Journal of Experimental Psychology: Human Perception and Performance* 46(5):443-457. https://doi.org/10.1037/xhp0000726
- PLAIN (2011) *Federal Plain Language Guidelines*, revision 1. Plain Language Action and Information Network. Archived copy: https://web.archive.org/web/20240112165602/https://www.plainlanguage.gov/media/FederalPLGuidelines.pdf
- Rosenbaum SE, Glenton C, Oxman AD (2010) Summary-of-findings tables in Cochrane reviews improved understanding and rapid retrieval of key information. *Journal of Clinical Epidemiology* 63(6):620-626. https://doi.org/10.1016/j.jclinepi.2009.12.014
- Shulman HC, Dixon GN, Bullock OM, Colón Amill D (2020) The effects of jargon on processing fluency, self-perceptions, and scientific engagement. *Journal of Language and Social Psychology* 39(5-6):579-597. https://doi.org/10.1177/0261927X20902177
- Weissgerber TL, Milic NM, Winham SJ, Garovic VD (2015) Beyond bar and line graphs: time for a new data presentation paradigm. *PLOS Biology* 13(4):e1002128. https://doi.org/10.1371/journal.pbio.1002128
- Xiong C, Van Weelden L, Franconeri S (2020) The curse of knowledge in visual data communication. *IEEE Transactions on Visualization and Computer Graphics* 26(10):3051-3062. https://doi.org/10.1109/TVCG.2019.2917689

[Back to DIAL](../README.md)

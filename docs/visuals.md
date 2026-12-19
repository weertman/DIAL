# Visuals · What should a reader see first?

A correct thesis can still bury its point in prose and tables. Show the point first and keep the detail behind it. [Critics](critics.md) check these rules on the rendered copy, as described in [Check it](#check-it). Break a rule only for a stated reason: in the caption or table note for one figure or table, and for a whole document in the thesis handover or the report scope. In a report, a departure that changes what readers see needs the scope or a confirmed decision.

Draw only on manifest sources. Where a source gives no interval, per-run values or stage timings, say so in the caption, for example “no interval available” or “cause unknown.” Computing them is a new analysis: rerun only what is authorized for the thesis or what a confirmed decision requests for the report, and mark which values were computed for this document.

## Open with a summary

Open every thesis and report version with a summary of at most one printed page, before any background (PLAIN 2011; Rosenbaum et al. 2010; Lavis et al. 2005). In an unpaginated copy, keep to about 300 words, one figure and one small table. A thesis longer than about 25 pages may add an overview of up to three pages before the full record (Lavis et al. 2005); readers rate such graded summaries clearer (Opiyo et al. 2013). Use these headings, and omit Trade-offs when the work compares no approaches:

- **Takeaways.** Numbered findings, each with the section that holds the evidence, plus its key number and uncertainty when the finding is quantitative. A report keeps to seven or fewer. A thesis covers every body of evidence in section order, including negative and contrary results and abandoned approaches; to fit the page, group related findings rather than drop any.
- **Trade-offs.** When options compete on two measures, such as accuracy and speed, plot one against the other, so both measures are read as positions (Heer and Bostock 2010). Label each option's point directly (Franconeri et al. 2021), show its interval if it has one, mark the better corner and give exact values in a small table beside it. Name each option's main gain, its main cost and the design difference behind them, or say that the cause is unknown. If more than three options compete, do this only for the options the open decisions concern and put the rest in the body. If more than two measures matter, plot the two the decisions turn on and give the others in the table.
- **Open decisions.** What readers must still decide, and what would settle each question. In a report, title this heading Open questions: the decisions still pending and what the work leaves open.

The thesis summary sets out the trade-offs without choosing among them. It may sort options by one stated measure or mark the best value of each measure, but it gives every option equal emphasis and never calls one best overall or says which to use. The report summary states only the claims the authors confirmed. Every number in the summary appears in the body with its source.

In a report, the confirmed scope says where the summary goes. If the venue sets its own opening, such as an abstract, keep the summary as a cover page of each reading copy; a venue abstract does not replace it there.

## Explain what differs

Before comparing methods, introduce each with a descriptive name and one sentence on how it works (Mayer 2023). When methods run in stages, draw them in one diagram with the same stages in the same order, stacked so matching stages line up, one above the other for left-to-right pipelines (Matlen et al. 2020). Highlight the stages that differ (Mayer 2023). If one method has a figure showing how it works on an example, give every method compared with it the same figure, on the same example and in the same layout, or say in the caption why not. When options differ on a measure, show what causes the difference, such as the time each stage takes, if the sources hold it. Otherwise say that the cause is unknown, and if finding it needs a new analysis, list that analysis under Open decisions.

## Figures, then tables, then prose

Lead each body of evidence with a figure: data, or a diagram of how a method works. Show only images the manifest allows for this document's audience; a plot or schematic can stand in for a photo of a person or animal. A figure earns its place by showing data or a mechanism the text cannot: an infographic that restated a text summary did not improve readers' knowledge over the text, though readers preferred it (Buljan et al. 2018). Follow with a table only when readers need exact values, then with prose that interprets. Write results headings and data-figure titles as findings, so the headings alone outline the argument. Place each figure beside the paragraph that discusses it (Ginns 2006).

## Figures

- **Data-figure titles state the finding**, with a direction or a number: “Method A runs three times faster (120 vs 40 frames per second) at equal accuracy,” not “Speed by method.” A data-figure title that would fit another figure fails. Claim only what the data show (Borkin et al. 2016; Kong et al. 2018). Diagrams take plain descriptive titles.
- **The point is the most visible mark.** Annotate it and draw context that is not an option in grey (Ajani et al. 2022). Readers take away what the chart makes most visible, even when the caption points elsewhere (Kim et al. 2021), so make the point visible rather than relying on the caption. When options are compared, keep each option's own colour and shape and highlight the measure, interval or region that carries the point. A report may fade the other options to lighter tints of their colours; a thesis gives every option equal weight.
- **Compare positions on a shared axis.** For the main comparison, use dots, or bars from zero, not angles, areas, stacked segments or shades (Heer and Bostock 2010; Franconeri et al. 2021). Put compared values side by side, and plot the difference when it is the message (Franconeri et al. 2021).
- **Show every run.** When there are few enough runs or items to see each one, plot each as a dot beside the mean and its interval, not a bar of means (Weissgerber et al. 2015). Readers judging a typical case need this spread, not only an interval of the mean (Hofman et al. 2020).
- **Name the uncertainty.** Give an interval for every estimate that has one, and say in the caption what it is (SD, 95% CI or range) and the n (Belia et al. 2005). For a single run, a census count or an exact value, say so instead.
- **Do not exaggerate.** A narrower axis range makes a difference look larger in dot and line charts as much as in bars, and marking the break does not undo it (Correll et al. 2020). Start bars at zero. Narrow any other axis only to the scale of the smallest difference that matters, and state that difference in absolute units.
- **Label at the data.** Put names in dark text beside the marks, not in a legend (Franconeri et al. 2021). Give each option one colour and one marker shape (Nothelfer et al. 2017).
- **Keep figures consistent.** Use the same colours, shapes, units and option order in every figure, and the same axis range for the same measure, or say where they differ (Qu and Hullman 2018).
- **Use colour only for data or focus.** For continuous values, choose a perceptually uniform scale such as viridis, never a rainbow. Do not rely on red against green. Check each figure in greyscale and with a local colour-vision-deficiency simulation, such as a plotting-library filter (Crameri et al. 2020). Do not upload figures to an online simulator without permission.
- **Caption explains how to read it:** the finding, then the axes, marks, intervals and n (Rougier et al. 2014). No text in a figure is smaller than 7 pt at the printed size.

## Tables

Use a table when readers need to look up exact values (Vessey 1991). A table that compares options can shade each cell by its value, light to dark, so the best values stand out; in one study, older adults chose a drug plan faster and more accurately from a colour-coded table than from a plain one (Price et al. 2016). State each comparison table's takeaway in the summary or a figure title. Round to the digits that vary, compare down columns and order rows by the value discussed, not by name (Ehrenberg 1977). Beside a chart of the same options, follow the chart's order instead. In a thesis, say which measure sets the row order. Give units and uncertainty, and mark whether higher or lower is better (Peters et al. 2009).

## Plain wording

Open each paragraph with its point (PLAIN 2011). Use one name for each thing. Use descriptive names in prose and avoid internal codes and abbreviations where you can: jargon slows readers even when it is defined (Shulman et al. 2020). Where a code must appear, for example to match a file or command, give it in parentheses after the descriptive name the first time it appears in each major section. Define any remaining abbreviation at first use in each major section. Give both absolute values beside any ratio: “40 and 120 frames per second,” not only “three times faster” (Akl et al. 2011).

## Check it

The critics' Legibility check has three parts. Record each result in `critic_notes.md`. People who know what a figure is meant to show overestimate how obvious that pattern is to others (Xiong et al. 2020), so the first two parts need a reviewer who has not read the document. The drafting agent cannot run them on itself. If no fresh agent or session is available, ask a researcher who has not read the document, or record that these parts were not run.

1. **Figure test.** Show the reviewer each figure as an image at the size readers will see it, with its title and caption cropped out, and ask what pattern stands out first. If it is not the titled finding, record it. The drafting agent first checks the title against the data. If the title holds, the agent redesigns the figure rather than lengthening the caption, and a fresh reviewer repeats the test. Critics do not edit the document.
2. **Summary read.** Then give the same reviewer the summary alone. Can they state the takeaways and, where options are compared, the trade-offs and what makes the options differ? Compare their answers with what the document intends.
3. **Rules.** Check the whole rendered copy against this guide, including tables, captions, numbering and wording.

Act on the results as in the [critics' table](critics.md#act-on-findings). A title or highlight that claims more than the data show is an evidence finding, and a factual blocker if the claim is material. A thesis summary that calls one option best overall or says which to use is an editorial issue: rewrite it as the trade-off. An unexplained departure from this guide is an editorial issue.

## Sources

- Ajani K et al. (2022) Declutter and focus: empirically evaluating design guidelines for effective data communication. *IEEE Transactions on Visualization and Computer Graphics* 28(10):3351-3364. https://doi.org/10.1109/TVCG.2021.3068337
- Akl EA et al. (2011) Using alternative statistical formats for presenting risks and risk reductions. *Cochrane Database of Systematic Reviews* CD006776. https://doi.org/10.1002/14651858.CD006776.pub2
- Belia S, Fidler F, Williams J, Cumming G (2005) Researchers misunderstand confidence intervals and standard error bars. *Psychological Methods* 10(4):389-396. https://doi.org/10.1037/1082-989X.10.4.389
- Borkin MA et al. (2016) Beyond memorability: visualization recognition and recall. *IEEE Transactions on Visualization and Computer Graphics* 22(1):519-528. https://doi.org/10.1109/TVCG.2015.2467732
- Buljan I et al. (2018) No difference in knowledge obtained from infographic or plain language summary of a Cochrane systematic review: three randomized controlled trials. *Journal of Clinical Epidemiology* 97:86-94. https://doi.org/10.1016/j.jclinepi.2017.12.003
- Correll M, Bertini E, Franconeri S (2020) Truncating the y-axis: threat or menace? *Proceedings of CHI 2020*, 1-12. https://doi.org/10.1145/3313831.3376222
- Crameri F, Shephard GE, Heron PJ (2020) The misuse of colour in science communication. *Nature Communications* 11:5444. https://doi.org/10.1038/s41467-020-19160-7
- Ehrenberg ASC (1977) Rudiments of numeracy. *Journal of the Royal Statistical Society, Series A* 140(3):277-297. https://doi.org/10.2307/2344922
- Franconeri SL, Padilla LM, Shah P, Zacks JM, Hullman J (2021) The science of visual data communication: what works. *Psychological Science in the Public Interest* 22(3):110-161. https://doi.org/10.1177/15291006211051956
- Ginns P (2006) Integrating information: a meta-analysis of the spatial contiguity and temporal contiguity effects. *Learning and Instruction* 16(6):511-525. https://doi.org/10.1016/j.learninstruc.2006.10.001
- Heer J, Bostock M (2010) Crowdsourcing graphical perception: using Mechanical Turk to assess visualization design. *Proceedings of CHI 2010*, 203-212. https://doi.org/10.1145/1753326.1753357
- Hofman JM, Goldstein DG, Hullman J (2020) How visualizing inferential uncertainty can mislead readers about treatment effects in scientific results. *Proceedings of CHI 2020*, 1-12. https://doi.org/10.1145/3313831.3376454
- Kim DH, Setlur V, Agrawala M (2021) Towards understanding how readers integrate charts and captions: a case study with line charts. *Proceedings of CHI 2021*, 1-11. https://doi.org/10.1145/3411764.3445443
- Kong H-K, Liu Z, Karahalios K (2018) Frames and slants in titles of visualizations on controversial topics. *Proceedings of CHI 2018*, 1-12. https://doi.org/10.1145/3173574.3174012
- Lavis J et al. (2005) Towards systematic reviews that inform health care management and policy-making. *Journal of Health Services Research and Policy* 10(Suppl 1):35-48. https://doi.org/10.1258/1355819054308549
- Matlen BJ, Gentner D, Franconeri SL (2020) Spatial alignment facilitates visual comparison. *Journal of Experimental Psychology: Human Perception and Performance* 46(5):443-457. https://doi.org/10.1037/xhp0000726
- Mayer RE (2023) Research-based principles for designing multimedia instruction. In Overson CE et al. (eds) *In Their Own Words*. Society for the Teaching of Psychology. https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf
- Nothelfer C, Gleicher M, Franconeri S (2017) Redundant encoding strengthens segmentation and grouping in visual displays of data. *Journal of Experimental Psychology: Human Perception and Performance* 43(9):1667-1676. https://doi.org/10.1037/xhp0000314
- Opiyo N et al. (2013) Comparison of alternative evidence summary and presentation formats in clinical guideline development: a mixed-method study. *PLoS ONE* 8(1):e55067. https://doi.org/10.1371/journal.pone.0055067
- Peters E et al. (2009) Bringing meaning to numbers: the impact of evaluative categories on decisions. *Journal of Experimental Psychology: Applied* 15(3):213-227. https://doi.org/10.1037/a0016978
- PLAIN (2011) *Federal Plain Language Guidelines*, revision 1. Plain Language Action and Information Network. Archived copy: https://web.archive.org/web/20240112165602/https://www.plainlanguage.gov/media/FederalPLGuidelines.pdf
- Price MM, Crumley-Branyon JJ, Leidheiser WR, Pak R (2016) Effects of information visualization on older adults' decision-making performance in a Medicare plan selection task: a comparative usability study. *JMIR Human Factors* 3(1):e16. https://doi.org/10.2196/humanfactors.5106
- Qu Z, Hullman J (2018) Keeping multiple views consistent: constraints, validations, and exceptions in visualization authoring. *IEEE Transactions on Visualization and Computer Graphics* 24(1):468-477. https://doi.org/10.1109/TVCG.2017.2744198
- Rosenbaum SE, Glenton C, Oxman AD (2010) Summary-of-findings tables in Cochrane reviews improved understanding and rapid retrieval of key information. *Journal of Clinical Epidemiology* 63(6):620-626. https://doi.org/10.1016/j.jclinepi.2009.12.014
- Rougier NP, Droettboom M, Bourne PE (2014) Ten simple rules for better figures. *PLOS Computational Biology* 10(9):e1003833. https://doi.org/10.1371/journal.pcbi.1003833
- Shulman HC, Dixon GN, Bullock OM, Colón Amill D (2020) The effects of jargon on processing fluency, self-perceptions, and scientific engagement. *Journal of Language and Social Psychology* 39(5-6):579-597. https://doi.org/10.1177/0261927X20902177
- Vessey I (1991) Cognitive fit: a theory-based analysis of the graphs versus tables literature. *Decision Sciences* 22(2):219-240. https://doi.org/10.1111/j.1540-5915.1991.tb00344.x
- Weissgerber TL, Milic NM, Winham SJ, Garovic VD (2015) Beyond bar and line graphs: time for a new data presentation paradigm. *PLOS Biology* 13(4):e1002128. https://doi.org/10.1371/journal.pbio.1002128
- Xiong C, Van Weelden L, Franconeri S (2020) The curse of knowledge in visual data communication. *IEEE Transactions on Visualization and Computer Graphics* 26(10):3051-3062. https://doi.org/10.1109/TVCG.2019.2917689

[Back to DIAL](../README.md)

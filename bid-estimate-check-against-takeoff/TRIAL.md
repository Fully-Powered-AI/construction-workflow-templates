# Bid estimate check against the takeoff: a trial on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID claude-sonnet-5-5)
- **Date:** 2026-11-30

The inputs are the template's own example: illustrative sample inputs for "Project K", an office fit-out. No client data was used. The run took the settings, the takeoff export, the estimate export, the inclusions and exclusions list and the quotes summary from `public/example.md`, and followed the instruction block and output format in the template exactly. The example's output was read only after the run.

## What came out

The check produced all eight groups, A to H, plus the agreed checks and the "Not checked" line. It reported 10 findings in groups A to G, 2 of them following from another, and 7 questions for the estimator.

- **A.** 06-100 Wood blocking: takeoff 420 LF, estimate 400 LF, difference -20 LF (-4.76% of the takeoff quantity).
- **B.** 03-100 Slab on grade: takeoff 180 SY, estimate 30 CY. Not compared, not converted.
- **C.** 09-300 Carpet tile: 1,250 SF, no estimate line.
- **D.** 09-901 Painting subcontract: 1 LS, 10,800.00, Q-03, no takeoff item. See item 7.
- **E.** Every line was recomputed with its working. Six agreed. 26-100 Light fixtures: 64 x 145.00 = 9,280.00 plus 96 h x 60.00 = 5,760.00 gives 15,040.00, shown 15,400.00, difference 360.00. The total row, 107,840.00, equals the lines as shown; the recomputed lines sum to 107,480.00, so the 360.00 gap follows from item 5.
- **F.** Q-03 is carried 2 times (09-900 and 09-901, 21,600.00 carried). Q-04, 31,000.00, is not carried, and bid exclusion EX-1 names the same item, 21-100.
- **G.** IN-2 (carpet tile) is included but not priced, which follows from item 3. EX-2 (steel stair) is excluded but priced, 38,000.00 on 05-200, Q-01.
- **H.** Seven questions, each giving the facts and asking what the estimator wants to stand. They were grouped as items 4 and 7, items 5 and 6, and items 3 and 9.
- **Not checked:** EX-3 "Permits and fees", because it names no item.

## What was observed

- **Every required part was produced.** Nothing in the instructions made me stop. All inputs had the default headers, no value was negative or non-numeric, and no id repeated.
- **My output matched the published example in substance.** The findings, numbering, figures, links between findings and questions were the same. The differences were wording only:
  - The example's "Checks that agree" paragraph is more detailed. For instance, it names that Q-02's excluded item 06-100 is carried on its own line, and that EX-1's item is not priced. I reached the same conclusions but wrote a shorter paragraph.
  - The example's "Not checked" adds two statements that the template does not call for: that unit costs and labour hours were used as supplied and not judged, and that no drawing revision was checked.
  - The example words some questions as a choice between two answers, for example "is carpet tile to be priced, or is IN-2 to change?" and "does the estimator want Q-04 left out of the estimate?". The template says to propose no answer. My questions were open ("what quantity does the estimator want to stand?"). The example's two-way wording comes close to suggesting an answer, and the template does not say whether naming the options is allowed.
- **Facts not in the inputs:** none in my output or in the example's output. Every figure, id and quoted wording traces to the inputs.
- **Places the instructions were ambiguous and I had to guess:**
  1. Whether the total row line in group E, when the total row agrees with the lines as shown, counts as a numbered finding. The format numbers it and the example counts it (10 findings, including item 6), so I did the same. A reader following only the instruction block might not.
  2. Whether the 2 findings "following from another" should count items marked "See item N". I counted only "Follows from item N" (items 6 and 9), as the example does. The template does not say.
  3. Item 4 points forward to item 7, which is not yet printed at that point. This is allowed, but the template does not say that forward references are fine.
  4. Whether a quote that agrees but whose item is also named by a bid exclusion (Q-01 and EX-2) belongs in group F. I put it only in group G, since Q-01 had no quote finding. The template's wording ("Where a bid exclusion names the same item as a quote finding") supports this, but only by reading it closely.
  5. How much detail "Checks that agree" needs. Checklist items 4 and 5 ask that every quote and every entry with items is "either listed or named as agreeing", so the paragraph has to name them all, but the output format only says "short paragraph".
  6. The line "Prepared for: ... read by ..." with no reviewer named, and the export date format, are not specified. I used the dates as written in the settings.
- **Acceptance tests.** The template says none has been run. This trial covers only parts of tests 1, 2, 3, 5, 6, 7 and 8 on one data set, and not tests 4, 9 or 10.
- **Limits of this trial.** One run, one model, one set of inputs. The example is clean enough that it does not test tolerance, equivalent units, a missing input or a request for a price.

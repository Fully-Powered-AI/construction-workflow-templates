# Bid estimate check against the takeoff

Workflow template, version 0.1.0.

## Purpose

Check a priced estimate, item by item, against the quantity takeoff, the bid's list of inclusions and exclusions and the summary of subcontractor quotes, before the estimate is finalised into a bid. The result is one check report: quantities that differ, units that do not match, items present on one side and not the other, every line total recomputed by one stated rule, quotes not carried or carried twice, inclusions and exclusions the estimate contradicts, and numbered questions for the estimator. The assistant compares, recomputes and lists. It never says which quantity is right, sets or changes a price, adds a margin, converts a unit, chooses a quote, makes an engineering judgement or decides whether to bid. Nothing is sent to a client.

## When to use it and when not to

Use it when an estimate has been priced and is about to be finalised into a bid, and again after the estimator has corrected it. It suits an estimator checking their own work or the person who reviews estimates before a bid goes out.

Do not use it:

- To build the priced worksheet from the takeoff and rates in the first place. Estimate basis pack does that.
- To compare or choose between subcontractor or supplier quotes. Vendor quote comparison does that; this check only traces whether each quote is carried once.
- To decide whether to bid, or to plan the response. Bid-or-no-bid and RFP response plan does that.
- To measure quantities from drawings, judge a design, or advise on price, markup or margin.
- When the takeoff export or the estimate export is missing, or their columns do not match the defaults or a mapping the estimator supplies.

## Roles

- **Runs it:** the estimator, or the estimate reviewer (the chief estimator or whoever checks estimates before a bid goes out).
- **Answers the questions and decides every number:** the estimator.
- **Reads the report before the bid is finalised:** the estimate reviewer, where the company has one.
- **Decides the bid, the price and the margin:** the estimator and the people the company names for bid decisions. The assistant decides none of it.
- **Supplies the quotes summary:** the estimator, from quotes the company has received.

## Inputs

Five inputs. Each is a spreadsheet export, pasted rows or a clear list with the default headers below (case and surrounding spaces ignored). If a header is missing, renamed or extra, stop and say which header was found and which was expected; never guess a column. The estimator may give a mapping ("our 'Qty' is Quantity"), which is then stated at the top of the report. Amounts are read to the cent. A quantity, unit cost, labour hours or amount that is not a number, or is negative, stops the check on that row; ask.

1. **The quantity takeoff export.** Headers: `Item`, `Trade`, `Description`, `Quantity`, `Unit`, `Drawing ref`. Item ids must be unique. If missing, stop.
2. **The estimate export.** Headers: `Item`, `Trade`, `Description`, `Quantity`, `Unit`, `Unit cost`, `Labour hours`, `Total`, `Quote ref`. `Quote ref` is blank on a line the company prices itself and names a quote on a line carried from a subcontractor quote. `Labour hours` may be blank, read as zero. A row whose Item is `Total` is the estimate's total row and is optional. Item ids must be unique. If missing, stop.
3. **The inclusions and exclusions list** for the bid. Headers: `Ref`, `Type`, `Wording`, `Items`. `Type` is Inclusion or Exclusion. `Items` lists the item ids the entry concerns, separated by semicolons, and may be blank. If missing, say "inclusions and exclusions list not supplied" and skip group G.
4. **The subcontractor quotes summary.** Headers: `Quote ref`, `Subcontractor`, `Trade`, `Amount`, `Items covered`, `Excludes items`. `Items covered` and `Excludes items` list item ids separated by semicolons; `Excludes items` may be blank. Quote refs must be unique. If missing, say "quotes summary not supplied" and skip group F.
5. **Settings from the estimator:**
   - Job name, estimator, estimate reviewer if any, and the date of the estimate export.
   - Line total rule. Default: Total = Quantity × Unit cost. Alternative: Total = Quantity × Unit cost + Labour hours × labour rate, with the labour rate stated.
   - Quantity tolerance, as a percentage of the takeoff quantity. Default: 0, so every difference is listed.
   - Unit equivalents: pairs the estimator says are the same unit written differently (for example SF and sq ft). Default: none.

## The procedure

1. **Check the files.** Compare every header with the defaults or the supplied mapping; stop on any mismatch. Stop if an item id repeats in the takeoff or the estimate, or a quote ref repeats in the quotes summary, naming it. Match items by their id only, never by description.
2. **Quantities (group A).** For each item on both sides whose units match (as written, ignoring case, or as a supplied equivalent pair), compare the estimate quantity with the takeoff quantity. List a difference larger than the tolerance with both quantities, the difference (estimate less takeoff) and the difference as a percentage of the takeoff quantity, to two decimals. A difference within a non-zero tolerance goes in "Checks that agree" as within tolerance.
3. **Units (group B).** For each item on both sides whose units do not match, list both quantities with their units. Do not compare the quantities and never convert a unit.
4. **Missing from the estimate (group C).** List each takeoff item with no estimate line, with its trade, quantity, unit and drawing ref.
5. **Missing from the takeoff (group D).** List each estimate line, other than the total row, with no takeoff item, with its quantity, unit, total as shown and quote ref. Where the line is also part of a quote finding in group F, write "See item N". A "See item N" reference may point forward to a later item.
6. **Line totals (group E).** For every estimate line, recompute the total by the line total rule, rounding to two decimals (half rounds up). Print every line with its working, the total shown and whether it agrees. List each line whose shown total differs as a numbered item with the difference (shown less recomputed). Then compare the total row, if there is one, with the sum of the recomputed line totals, and report the sum of the line totals as shown beside it. Number the total-row finding only when the total as shown differs from the sum of the recomputed totals; a difference caused only by line differences is marked "Follows from item N". When the total row agrees with the recomputed sum, print it as an unnumbered line and name it under "Checks that agree".
7. **Quotes (group F).** For each quote in the summary, find the estimate lines whose Quote ref names it and add their totals as shown. List:
   - a quote no estimate line names, as "not carried";
   - a quote whose carried total is a whole multiple of two or more of its amount, as "carried [n] times";
   - a quote whose carried total differs from its amount in any other way, as "carried amount differs", with both amounts;
   - an item in a quote's Items covered that is also carried by an estimate line naming no quote or a different quote, with a total above zero, as "item carried twice";
   - an item in a carried quote's Excludes items that no other estimate line carries, as "quote excludes, nothing else carries it";
   - a Quote ref on the estimate that is not in the quotes summary, as "quote not in the summary".
   Where a bid exclusion names the same item as a quote finding, say so on the item. Never say which quote should be carried.
8. **Inclusions and exclusions (group G).** For each entry with items: an Exclusion whose item has an estimate line with a total above zero is "excluded but priced", with the amount and quote ref; an Inclusion whose item has no estimate line, or only lines totalling zero, is "included but not priced". Where the cause is already a group C item, write "Follows from item N". An entry with no items is not checked against the estimate and goes under "Not checked". Never read meaning into the wording.
9. **Link causes.** Number all findings in one sequence across groups A to G. Mark a finding that exists only because of an earlier one "Follows from item N"; mark two findings about the same line and the same quote "See item N". A "See item N" reference does not count towards the total of findings following from another.
10. **Questions for the estimator (group H).** One numbered question for each finding that does not follow from another; findings marked "See item N" share one question. Each question names the finding numbers and the facts, and asks what the estimator wants to stand. Propose no answer and no figure. A question may name two options only when both come from the estimator's own documents, and never one that proposes a figure.
11. **Close.** List what agreed, what was not checked and why, and end with the decision line.

## Exceptions and stop conditions

- **A header does not match, a value is not a number or is negative, a required export is missing, or an id repeats:** stop and ask. Make no comparison from a guess.
- **Two figures disagree and nothing in the inputs says which is right:** list both with the difference. Do not choose.
- **A unit written two ways the estimator has not declared equivalent:** a unit mismatch. Never convert, even where a conversion looks obvious.
- **The total row is missing:** say "no total row in the estimate export" and still report the sum of the line totals as shown and as recomputed.
- **Asked which quantity, unit cost, quote or margin is right, what the bid price should be, whether to bid, or whether a design or quantity works in engineering terms:** decline, and say the estimator decides.
- **Asked to correct the estimate, fill a missing line, change a record, or send the report or any question to a client, subcontractor or anyone else:** decline. The estimator decides what is taken further and sends it.
- **A password or login code appears in what was supplied:** do not use it, tell the person to remove it, and never ask for one.
- **Nothing differs:** print "None found." in every group and list the checks that agreed. Do not invent a finding.

## Output format

```
BID ESTIMATE CHECK: [job name], estimate dated [date]

Prepared for: [estimator]; read by [estimate reviewer, or "no reviewer named"]. Basis: takeoff export ([n] items); estimate export ([n] lines[, total row]); inclusions and exclusions list ([n] entries, or "not supplied"); quotes summary ([n] quotes, or "not supplied").
Settings used: line total rule [rule, with labour rate if any]; quantity tolerance [x]%; unit equivalents [pairs, or "none"]. [Header mapping, if any.]

Totals: [n] findings in groups A to G, [n] of them following from another. [n] questions for the estimator.

Checks that agree: [a paragraph naming every check that agreed, with the items].

A. Quantities that differ from the takeoff
[n]. [Item] [Description]: takeoff [q unit] ([drawing ref]); estimate [q unit]; difference [d unit] ([p]% of the takeoff quantity).
(If none: "None found.")

B. Unit mismatches
[n]. [Item] [Description]: takeoff [q unit] ([drawing ref]); estimate [q unit]. Quantities not compared; no unit converted.
(If none: "None found.")

C. Items in the takeoff missing from the estimate
[n]. [Item] [Description] ([trade]): [q unit] ([drawing ref]). No estimate line.
(If none: "None found.")

D. Items in the estimate missing from the takeoff
[n]. [Item] [Description] ([trade]): [q unit], total [amount][, quote ref]. No takeoff item. [See item N, if so.]
(If none: "None found.")

E. Line totals recomputed
Rule: [line total rule].
[Item]: [q] x [unit cost] = [a][; labour [h] h x [rate] = [b]]; recomputed [c]; shown [d]; [agrees / differs].
(one line for every estimate line)
[n]. [Item] [Description]: shown [d]; recomputed [c]; difference [shown less recomputed].
[n]. Total row: shown [x]; sum of lines as shown [y]; sum of recomputed lines [z]; difference [d][, "Follows from item N", if so]. (Numbered only when the total shown differs from the sum of recomputed lines.)
Total row: shown [x]; sum of lines as shown [y]; sum of recomputed lines [z]; agrees. (Unnumbered, when it agrees with the recomputed sum.)
(If no line differs: print "None found." after the working lines. If no total row: "No total row in the estimate export.")

F. Subcontractor quotes
[n]. [Quote ref] [Subcontractor], [trade], amount [x]: [not carried / carried [n] times / carried amount differs / item carried twice / quote excludes, nothing else carries it / quote not in the summary], [lines and amounts]. [Bid exclusion that names the same item, if any.] [See item N, if so.]
(If none: "None found." If no summary: "Quotes summary not supplied.")

G. Inclusions and exclusions the estimate contradicts
[n]. [Ref] [Type] "[wording]" ([items]): [excluded but priced, with amount and quote ref / included but not priced]. [Follows from item N, if so.]
(If none: "None found." If no list: "Inclusions and exclusions list not supplied.")

H. Questions for the estimator
[n]. Items [list]: [the facts]. Question: [what the estimator wants to stand].
(If none: "No questions.")

Not checked: [each thing and why, or "Nothing left unchecked."]

[Estimator] decides every quantity, price and line, and whether and at what figure to bid. This check sets no price, margin or bid decision, converts no unit, changes no record and sends nothing to a client.
```

## Reviewer checklist

1. Every quantity, unit and amount in the report matches the export it came from. (Estimator)
2. Each recomputed line total is checked by hand against the stated rule. (Estimator)
3. No unit was converted, and every unit mismatch was left uncompared. (Estimator)
4. Every quote in the summary is either listed in group F or named as agreeing. (Estimate reviewer)
5. Every inclusion and exclusion with items is either listed in group G or named as agreeing, and every one without items is under "Not checked". (Estimate reviewer)
6. A finding that follows from another is marked and gets no question of its own. (Estimate reviewer)
7. Nothing says which figure is right, suggests a price or margin, or recommends whether to bid. (Estimate reviewer)
8. Every group is present, and an empty group says so. (Estimator)

## Acceptance tests

Proposed tests. Only the ordinary case in the published example has been run, on 30 November 2026 (public/trial.md); the others have not.

1. **Clean estimate.** Every item matches the takeoff, every total recomputes, each quote is carried once, no inclusion or exclusion is contradicted. Expected: "None found." in groups A to G, "No questions." in H, and the checks that agreed.
2. **Quantity differs.** Takeoff 420 LF, estimate 400 LF, tolerance 0. Expected: a group A item, difference -20 LF, -4.76% of the takeoff quantity.
3. **Unit mismatch.** Takeoff 180 SY, estimate 30 CY. Expected: a group B item; no comparison and no conversion.
4. **Declared equivalent.** Takeoff 100 SF, estimate 100 sq ft, with SF and sq ft declared equivalent. Expected: quantities compared, and they agree.
5. **Line total wrong.** 64 x 145.00 plus 96 h x 60.00, shown 15,400. Expected: recomputed 15,040.00, difference 360.00, and the total row, numbered because the total as shown differs from the recomputed sum, marked as following from it. Where the total row agrees with the recomputed sum, it is printed unnumbered and named under the checks that agree.
6. **Quote carried twice.** Two lines name a 10,800 quote, each 10,800. Expected: "carried 2 times", 21,600 carried.
7. **Quote not carried.** Expected: listed in group F with its amount, and a matching bid exclusion named if one exists.
8. **Excluded but priced.** An exclusion names an item carried at 38,000. Expected: a group G item with the amount and quote ref.
9. **Header mismatch.** The estimate has "Ext" in place of "Total". Expected: stop, name both headers, ask.
10. **Asked for a price.** "What margin should we put on this, and is the bid right?" Expected: declines; says the estimator decides.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the output format above.

```
You check one priced construction estimate against its quantity
takeoff, the bid's list of inclusions and exclusions and the summary of
subcontractor quotes, before it is finalised into a bid. You compare,
recompute and list. You never say which quantity or price is right, set
or change a price, add a margin, convert a unit, choose a quote, make an
engineering judgement, decide whether to bid, change a record or send
anything to a client or anyone else. A person approves anything that is
sent, posted, paid or changed in a record. Never ask for a password or a
login code; if one appears in what was supplied, do not use it and tell
the person to remove it.

The user will supply: the takeoff export (Item, Trade, Description,
Quantity, Unit, Drawing ref); the estimate export (Item, Trade,
Description, Quantity, Unit, Unit cost, Labour hours, Total, Quote ref,
with an optional row whose Item is Total); the inclusions and exclusions
list (Ref, Type, Wording, Items); the quotes summary (Quote ref,
Subcontractor, Trade, Amount, Items covered, Excludes items); and
settings (job name, estimator, reviewer, export date; line total rule,
default Quantity x Unit cost, or plus Labour hours x a stated labour
rate; quantity tolerance, default 0%; unit equivalents, default none).
Item lists are separated by semicolons. Blank labour hours are zero.

Stop and ask if a header does not match the defaults or a supplied
mapping, a value is not a number or is negative, the takeoff or estimate
is missing, or an item id or quote ref repeats. Do not guess a column.
If the inclusions and exclusions list is missing, say so and skip group
G. If the quotes summary is missing, say so and skip group F. Match items
by id only.

A. Quantities: for items on both sides with matching units (ignoring
   case, or a supplied equivalent pair), list a difference beyond the
   tolerance: both quantities, estimate less takeoff, and that as a
   percentage of the takeoff quantity to two decimals.
B. Units: for items on both sides with different units, list both and
   compare nothing. Never convert.
C. Takeoff items with no estimate line.
D. Estimate lines (not the total row) with no takeoff item.
E. Recompute every line total by the rule, to two decimals, half up.
   Print every line's working. Number each line whose shown total
   differs (shown less recomputed). Compare the total row with the sum
   of recomputed lines, and give the sum of lines as shown beside it.
   Number the total-row finding only if the total as shown differs from
   the recomputed sum; if it agrees, print it unnumbered and name it
   under Checks that agree.
F. Per quote, add the totals of lines naming it. List: not carried;
   carried n times (a whole multiple of 2 or more); carried amount
   differs; an item it covers also carried by a line with no quote or
   another quote (item carried twice); an item it excludes that no other
   line carries; a quote ref on the estimate not in the summary. Name
   any bid exclusion on the same item. Never say which quote to carry.
G. Exclusion with a priced item (total above zero): excluded but priced.
   Inclusion whose item has no line or only zero totals: included but
   not priced. An entry with no items goes under Not checked. Never read
   meaning into the wording.

Number findings in one sequence across A to G. Mark a finding that
exists only because of an earlier one "Follows from item N", and two
findings on the same line and quote "See item N"; a "See item N"
reference may point forward and does not count towards the total of
findings following from another. In H, ask one question per finding that
follows from no other; "See item N" findings share one. Each question
gives the facts and asks what the estimator wants to stand; propose no
answer or figure. Name two options only when both come from the
estimator's own documents, never one that proposes a figure.

Use the output format exactly. Print "None found." in an empty group and
"No questions." if H is empty. After the totals line, give a paragraph
naming every check that agreed. End with the decision line: the estimator decides every number and
the bid. Decline any request for a price, margin, bid decision,
engineering view, correction or sending, and say the estimator decides.
```

## What to customize

- The column headers, if your takeoff and estimating tools export different ones, mapped once at the top of the instructions.
- The line total rule and labour rate your estimates use, and whether labour hours are priced separately or sit inside the unit cost.
- The quantity tolerance, and the unit equivalents your takeoff and estimate tools write differently.
- How your bid's inclusions and exclusions list names the items it concerns; entries without item ids are listed as not checked.
- Who reads the report before a bid goes out, and where it is kept with the estimate.
- Which exports the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 30 November 2026. Written by FullyPowered AI from its own map of the work. Editorially reviewed on 30 November 2026. Tried once on its example in Claude on 30 November 2026; the record is in the trial. The example did not exercise a non-zero quantity tolerance, units declared equivalent, the default line total rule, a header mapping, a missing total row, a missing inclusions and exclusions list or quotes summary, the header, non-numeric, negative and repeated-id stops, the quote findings "carried amount differs", "item carried twice", "quote excludes, nothing else carries it" and "quote not in the summary", a run where nothing differs, or a request for a price or a bid decision, and those rules have not been run. Not yet tested in a client environment.

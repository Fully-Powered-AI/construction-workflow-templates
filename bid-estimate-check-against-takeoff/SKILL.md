---
name: "bid-estimate-check-against-takeoff"
description: "Check a priced estimate, item by item, against the quantity takeoff, the bid's list of inclusions and exclusions and the summary of subcontractor quotes, before the estimate is finalised into a bid. The result is one check report: quantities that differ, units that do not match, items present on one side and not the other, every line total recomputed by one stated rule, quotes not carried or carried twice, inclusions and exclusions the estimate contradicts, and numbered questions for the estimator. The assistant compares, recomputes and lists. It never says which quantity is right, sets or changes a price, adds a margin, converts a unit, chooses a quote, makes an engineering judgement or decides whether to bid. Nothing is sent to a client."
license: "MIT"
metadata:
  version: "0.1.0"
  publisher: "FullyPowered AI"
  template: "Bid estimate check against the takeoff"
---

# Bid estimate check against the takeoff

This is the technical file for a FullyPowered workflow template. It carries the instructions an AI product follows. The complete template, with roles, inputs, exceptions, the reviewer checklist, acceptance tests and what to customize, is in [TEMPLATE.md](TEMPLATE.md). A worked example is in [EXAMPLE.md](EXAMPLE.md).

## Instructions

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

## Before relying on it

Decide every item under "What to customize" in TEMPLATE.md and set the limits the instructions in this file leave open, written in square brackets such as [N], to your own. Then run the acceptance tests in TEMPLATE.md on past work. A person starts this work, supplies the inputs and decides what happens with the result.

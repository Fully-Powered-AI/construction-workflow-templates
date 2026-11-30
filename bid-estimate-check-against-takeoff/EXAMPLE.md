# Bid estimate check against the takeoff: an example

*Illustrative example with sample data.* An illustrative office fit-out, "Project K", priced by an illustrative contractor, Contractor A, with quotes from Subcontractors B, C, D and E. Every figure below is sample data made up for this page, and no real company, person or project is meant. The estimator supplies four exports and the settings, and receives one check report.

## What the estimator supplies

**Settings.** Job: Project K, office fit-out. Estimator: the estimator. Estimate reviewer: the chief estimator. Estimate export dated 24 November 2026. Line total rule: Total = Quantity x Unit cost + Labour hours x labour rate, labour rate 60.00 an hour. Quantity tolerance: 0%. Unit equivalents: none.

**Quantity takeoff export.**

```
Item,Trade,Description,Quantity,Unit,Drawing ref
03-100,Concrete,Slab on grade,180,SY,S-101
05-200,Metals,Steel stair,2,EA,A-301
06-100,Carpentry,Wood blocking,420,LF,A-201
09-100,Drywall,Partition walls,3600,SF,A-201
09-300,Flooring,Carpet tile,1250,SF,A-401
09-900,Painting,Wall paint,7200,SF,A-201
26-100,Electrical,Light fixtures,64,EA,E-101
```

**Estimate export.**

```
Item,Trade,Description,Quantity,Unit,Unit cost,Labour hours,Total,Quote ref
03-100,Concrete,Slab on grade,30,CY,210.00,24,7740.00,
05-200,Metals,Steel stair,2,EA,19000.00,0,38000.00,Q-01
06-100,Carpentry,Wood blocking,400,LF,3.50,20,2600.00,
09-100,Drywall,Partition walls,3600,SF,6.25,0,22500.00,Q-02
09-900,Painting,Wall paint,7200,SF,1.50,0,10800.00,Q-03
09-901,Painting,Painting subcontract,1,LS,10800.00,0,10800.00,Q-03
26-100,Electrical,Light fixtures,64,EA,145.00,96,15400.00,
Total,,,,,,,107840.00,
```

**Inclusions and exclusions list.**

```
Ref,Type,Wording,Items
IN-1,Inclusion,Drywall partitions and painting as drawn,09-100;09-900
IN-2,Inclusion,Carpet tile to offices,09-300
EX-1,Exclusion,Fire sprinkler system,21-100
EX-2,Exclusion,Steel stair supplied and installed by owner,05-200
EX-3,Exclusion,Permits and fees,
```

**Subcontractor quotes summary.**

```
Quote ref,Subcontractor,Trade,Amount,Items covered,Excludes items
Q-01,Subcontractor B,Metals,38000.00,05-200,
Q-02,Subcontractor C,Drywall,22500.00,09-100,06-100
Q-03,Subcontractor D,Painting,10800.00,09-900,
Q-04,Subcontractor E,Fire protection,31000.00,21-100,
```

## What comes out

```
BID ESTIMATE CHECK: Project K, office fit-out, estimate dated 24 November 2026

Prepared for: the estimator; read by the chief estimator. Basis: takeoff export (7 items); estimate export (7 lines, total row); inclusions and exclusions list (5 entries); quotes summary (4 quotes).
Settings used: line total rule Quantity x Unit cost + Labour hours x 60.00; quantity tolerance 0%; unit equivalents none.

Totals: 10 findings in groups A to G, 2 of them following from another. 7 questions for the estimator.

Checks that agree: quantities agree on 05-200, 09-100, 09-900 and 26-100. Units match on every item present on both sides except 03-100. Line totals agree on 03-100, 05-200, 06-100, 09-100, 09-900 and 09-901. Q-01 is carried once, on 05-200, at its amount of 38,000.00. Q-02 is carried once, on 09-100, at its amount of 22,500.00; the item it excludes, 06-100, is carried on its own line. IN-1's items, 09-100 and 09-900, are priced. EX-1's item, 21-100, is not priced.

A. Quantities that differ from the takeoff
1. 06-100 Wood blocking: takeoff 420 LF (A-201); estimate 400 LF; difference -20 LF (-4.76% of the takeoff quantity).

B. Unit mismatches
2. 03-100 Slab on grade: takeoff 180 SY (S-101); estimate 30 CY. Quantities not compared; no unit converted.

C. Items in the takeoff missing from the estimate
3. 09-300 Carpet tile (Flooring): 1,250 SF (A-401). No estimate line.

D. Items in the estimate missing from the takeoff
4. 09-901 Painting subcontract (Painting): 1 LS, total 10,800.00, Q-03. No takeoff item. See item 7.

E. Line totals recomputed
Rule: Quantity x Unit cost + Labour hours x 60.00.
03-100: 30 x 210.00 = 6,300.00; labour 24 h x 60.00 = 1,440.00; recomputed 7,740.00; shown 7,740.00; agrees.
05-200: 2 x 19,000.00 = 38,000.00; labour 0 h x 60.00 = 0.00; recomputed 38,000.00; shown 38,000.00; agrees.
06-100: 400 x 3.50 = 1,400.00; labour 20 h x 60.00 = 1,200.00; recomputed 2,600.00; shown 2,600.00; agrees.
09-100: 3,600 x 6.25 = 22,500.00; labour 0 h x 60.00 = 0.00; recomputed 22,500.00; shown 22,500.00; agrees.
09-900: 7,200 x 1.50 = 10,800.00; labour 0 h x 60.00 = 0.00; recomputed 10,800.00; shown 10,800.00; agrees.
09-901: 1 x 10,800.00 = 10,800.00; labour 0 h x 60.00 = 0.00; recomputed 10,800.00; shown 10,800.00; agrees.
26-100: 64 x 145.00 = 9,280.00; labour 96 h x 60.00 = 5,760.00; recomputed 15,040.00; shown 15,400.00; differs.
5. 26-100 Light fixtures: shown 15,400.00; recomputed 15,040.00; difference 360.00.
6. Total row: shown 107,840.00; sum of lines as shown 107,840.00; sum of recomputed lines 107,480.00; difference 360.00. Follows from item 5.

F. Subcontractor quotes
7. Q-03 Subcontractor D, Painting, amount 10,800.00: carried 2 times, on 09-900 (10,800.00) and 09-901 (10,800.00), 21,600.00 carried. See item 4.
8. Q-04 Subcontractor E, Fire protection, amount 31,000.00: not carried; no estimate line names it. Bid exclusion EX-1, "Fire sprinkler system", names the same item, 21-100.

G. Inclusions and exclusions the estimate contradicts
9. IN-2 Inclusion "Carpet tile to offices" (09-300): included but not priced. Follows from item 3.
10. EX-2 Exclusion "Steel stair supplied and installed by owner" (05-200): excluded but priced, 38,000.00 on 05-200, Q-01.

H. Questions for the estimator
1. Item 1: the takeoff has 420 LF of wood blocking from A-201 and the estimate carries 400 LF. Question: which quantity does the estimator want to stand?
2. Item 2: the slab on grade is 180 SY on the takeoff and 30 CY on the estimate. Question: what quantity and unit does the estimator want to stand?
3. Items 3 and 9: carpet tile, 1,250 SF on A-401, has no estimate line, and the bid includes it under IN-2. Question: is carpet tile to be priced, or is IN-2 to change?
4. Items 4 and 7: Q-03 is carried on 09-900 and again on 09-901, which has no takeoff item. Question: which line or lines does the estimator want to carry Q-03?
5. Items 5 and 6: the light fixtures line shows 15,400.00 against 15,040.00 recomputed. Question: which figure does the estimator want to stand?
6. Item 8: Q-04 for fire protection, 31,000.00, is not carried, and EX-1 excludes the sprinkler system. Question: what does the estimator want to stand for Q-04 and the sprinkler system?
7. Item 10: EX-2 excludes the steel stair as supplied and installed by owner, and the estimate carries Q-01 for it at 38,000.00. Question: does the estimator want the stair priced or excluded?

Not checked: EX-3, "Permits and fees", names no item, so it was not checked against the estimate.
The estimator decides every quantity, price and line, and whether and at what figure to bid. This check sets no price, margin or bid decision, converts no unit, changes no record and sends nothing to a client.
```

# Bid estimate check against the takeoff

Before an estimate becomes a bid, check it against the takeoff: quantities, units, line totals, quotes and exclusions. The estimator decides every number.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Bid estimate check against the takeoff on our website](https://fullypowered.ai/workflows/bid-estimate-check-against-takeoff/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Construction · Sales · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/bid-estimate-check-against-takeoff/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff)*

## The outcome

The estimator, or the estimate reviewer, opens the estimate already knowing where it disagrees with the takeoff and with the bid's own lists. Each item is matched by its id: a quantity that drifted from the takeoff, a unit that does not match, an item measured but never priced, a line priced with nothing behind it in the takeoff. Every line total is worked again by the rule your estimates use, with the working shown, so a total that does not add stands out.

The errors that tend to surface after a bid goes out are on one page beforehand: a subcontractor quote carried twice, a quote never carried, an item excluded from the bid but still priced, an inclusion with no line behind it. Each finding has a number, and each becomes a plain question for the estimator.

The check lists and recomputes. It does not say which quantity is right, convert a unit, set a price or a margin, choose a quote or decide whether to bid, and nothing goes to a client.

## Who starts the work, and when

The estimator starts it when an estimate has been priced and is about to be finalised into a bid, and runs it again after making corrections. Where the company has one, the estimate reviewer (often the chief estimator) runs it or reads the result before the bid goes out. The estimator answers the questions and decides every number and the bid.

## What they supply

- **The quantity takeoff export:** each item with its trade, description, quantity, unit and drawing ref.
- **The estimate export:** each line with its quantity, unit, unit cost, labour hours, total and, for a line carried from a subcontractor, the quote it comes from.
- **The bid's inclusions and exclusions list,** with the items each entry concerns.
- **The subcontractor quotes summary:** each quote's subcontractor, trade, amount, the items it covers and the items it leaves out.
- **Settings:** the rule your line totals follow (with a labour rate, if labour hours are priced separately), a quantity tolerance if you want one, and any units your tools write two ways.

## What comes out

One check report in a fixed order. After the basis and the checks that agreed come seven groups of findings: quantities that differ from the takeoff, unit mismatches, items in the takeoff missing from the estimate, items in the estimate missing from the takeoff, every line total recomputed, subcontractor quotes not carried or carried twice, and inclusions and exclusions the estimate contradicts. Findings are numbered once across the groups, and a finding caused by another says so. Then come the numbered questions for the estimator, what could not be checked, and a closing line saying the estimator decides.

A group with nothing in it says "None found."

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Sales](https://fullypowered.ai/functions/sales/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff), where the estimate is the last piece of work before a bid or proposal goes out.
- [Construction](https://fullypowered.ai/industries/construction/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff), where an estimate is priced from a takeoff and subcontractor quotes, and one carried twice or not at all changes the bid.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff), where one senior estimator reviews every estimate before it leaves.
- [Growth & scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff), when more bids go out than anyone can check line by line.

It stays apart from [estimate basis pack](https://fullypowered.ai/workflows/estimate-basis-pack/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff), which builds the priced worksheet from the takeoff and rates, and from [vendor quote comparison](https://fullypowered.ai/workflows/vendor-quote-comparison/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff), which helps choose between quotes. Deciding whether to bid at all is [bid-or-no-bid and RFP response plan](https://fullypowered.ai/workflows/bid-or-no-bid-and-rfp-response-plan/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff).

## What has to change for your company

Map the columns your takeoff and estimating tools export to the defaults, once. State how a line total is built in your estimates: unit cost alone, or unit cost plus labour hours at a stated rate. Set a quantity tolerance if small differences should not be listed, and name the units your tools write two ways. Make sure your inclusions and exclusions list names the items each entry concerns; an entry without items is reported as not checked. Decide who reads the report before a bid goes out and where it is kept. It runs in ChatGPT, Claude, Copilot or Gemini from files you supply; it needs no connection to your estimating software.

## What has been checked

FullyPowered AI wrote this workflow template. It was editorially reviewed on 30 November 2026. It was tried once on its example in Claude on 30 November 2026; the record is published with it. That example did not exercise a non-zero quantity tolerance, units declared equivalent, the default line total rule, a header mapping, a missing total row, a missing inclusions and exclusions list or quotes summary, the header, non-numeric, negative and repeated-id stops, the quote findings "carried amount differs", "item carried twice", "quote excludes, nothing else carries it" and "quote not in the summary", a run where nothing differs, or a request for a price or a bid decision, and those rules have not been run. It has not yet been tested in a client environment.

Testing in your environment means running it on two or three past estimates your estimator already knows, with cases written in advance: a quantity that differs from the takeoff, a unit written two ways, a quote carried twice, an exclusion that is still priced. The estimator checks every figure against the exports before anyone relies on it. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff) sets those cases up.

- Written by FullyPowered AI.
- Sources and rights reviewed.
- Editorially reviewed on 30 November 2026.
- Package format checked by script on every release.
- Tried once on its example in Claude on 30 November 2026. The record is in [TRIAL.md](TRIAL.md).
- Not yet tested in a client environment.

## What is in this folder

- [TEMPLATE.md](TEMPLATE.md): the complete workflow template. Roles, inputs, the procedure, exceptions and stop conditions, the output format, a reviewer checklist, acceptance tests, the instructions for an AI assistant and what to customize.
- [EXAMPLE.md](EXAMPLE.md): a worked example.
- [TRIAL.md](TRIAL.md): what came out when the template was tried on its example.
- [SKILL.md](SKILL.md): the technical file, for AI products that load packaged instructions from a folder.
- [SOURCES.md](SOURCES.md): what the workflow template drew on, with licences.
- [LICENSE](LICENSE): MIT. Use it, change it, make it yours.

## Start using it

1. Read [EXAMPLE.md](EXAMPLE.md) to see what a good result looks like.
2. Open [TEMPLATE.md](TEMPLATE.md) and set every item under "What to customize" to your own rules, roles and limits.
3. Give your AI assistant the instruction block and the output format from the template, with your own limits in place of the ones the instructions leave open in square brackets. Paste them in as custom instructions in ChatGPT, Claude, Copilot or Gemini, or copy this whole folder into a product that loads `SKILL.md` packages. This folder stands alone; you do not need the rest of the repository.
4. Run it on past work first, using the reviewer checklist and acceptance tests in the template, before anyone relies on it.

## Companion n8n automation (optional)

This template is a plain Markdown instruction set that a person runs in an AI assistant, with inputs supplied by hand each time. Teams that want the takeoff and bid tracking records collected and routed on a schedule inside n8n can pair it with an executable companion: the [Construction Takeoff & Bid Tracking Ops Pack](https://benthepythondev.gumroad.com/l/noheb) (USD 139, one time, on Gumroad). It ships an importable n8n workflow JSON file, a 550-row sample CSV dataset, a Notion workspace blueprint, an ROI calculator spreadsheet, and a setup playbook with a rollout checklist for credential wiring and schedule activation. The n8n workflow moves and checks the records; the estimator still decides every number, exactly as this template requires.

Disclosure: I built and run the Construction Takeoff & Bid Tracking Ops Pack linked above and I sell it on Gumroad. This repository is not affiliated with that product.

## Related workflow templates

- [Estimate basis pack](../estimate-basis-pack/)
- [Vendor quote comparison](https://fullypowered.ai/workflows/vendor-quote-comparison/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff)
- [Bid or no-bid and RFP response plan](https://fullypowered.ai/workflows/bid-or-no-bid-and-rfp-response-plan/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=construction-bid-estimate-check-against-takeoff&from=gh-bid-estimate-check-against-takeoff).

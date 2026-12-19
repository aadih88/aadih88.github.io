---
title: "MStack: Letting an Agent Quote"
summary: "How an agent could take over quoting at MStack, which steps a person should keep, and a ladder for earning autonomy."
date: 2026-12-19
---

NOTE: This is an independent product teardown of MStack's commerce engine, based on the public web content available on 19 December 2026. I am not affiliated with MStack and have no inside knowledge of how its systems work. I could not try the product, so nothing here is measured. Claims are tagged as:

1. **Seen** (as per available sources)
2. **Inferred** (my interpretation of the available facts in the sources)
3. **Hypothesis** (my opinion/proposal)

## Background

MStack describes itself as an AI-native chemical manufacturer: its AI designs synthesis routes, its labs validate them, and a manufacturing network delivers to enterprise customers. *(seen: [MStack home page](https://mstack.ai/))* Its commerce platform is how buyers source chemicals from approved manufacturers, and it has three modules. *(seen: [MStack commerce page](https://mstack.ai/commerce/))*

1. SalesStack : enquiries, customers and a shared CRM. *(seen: [MStack commerce page](https://mstack.ai/commerce/))*
2. ProcureStack : pricing and quotes. It is described as weighing tariffs, freight, lead times and capacity to pick where to manufacture and to generate pricing. *(seen: [MStack commerce page](https://mstack.ai/commerce/))*
3. LogiStack : route planning, 3PL integration, invoices, vendor management and inventory. *(seen: [MStack commerce page](https://mstack.ai/commerce/))*

The same page claims a 48-hour enquiry turnaround, 98% on-time-in-full delivery and 15-50% cost savings. These are company claims and I could not verify them. *(seen: [MStack commerce page](https://mstack.ai/commerce/))* The page also promises "instant quotes" and does not say how that fits with the 48 hours; one reading is catalogue prices versus custom enquiries. *(inferred)*

Why quoting is hard right now: press coverage cites tariffs of 10-50% on some critical chemical intermediates, which pushes buyers to switch suppliers. *(seen: [Sovereign Magazine, 24 Sep 2025](https://www.sovereignmagazine.com/article/mstack-s-ai-breaks-chemicals-supply-chains-bottleneck))* Prices that depend on policy can move quickly. *(inferred)*

MStack also says what it wants agents to do. A public MStack job post for a Product Manager, AI Commerce asks for agents to run routine work "from a buyer's first enquiry through quoting, sourcing, logistics, invoicing and collections", with people stepping in where judgment matters. *(seen: MStack's LinkedIn job post, December 2026; the post may be taken down, so I do not link it)* On the engineering side, its AI Engineer post describes agents that plan, call tools and retry, with handoffs to human experts, plus evaluation and tracing. *(seen: [MStack careers, AI Engineer](https://mstack.ai/careers/member-of-technical-staff-ai-engineer))* And in its research engine, every recipe passes three approvals (Process, Safety and Commercial) before it is locked, with a decision trail. *(seen: [MStack home page](https://mstack.ai/))* So the company already designs "AI proposes, people approve" into its science. *(inferred)*

## The shift: from a quote desk to a quote agent

MStack's page claims a 48-hour turnaround on enquiries. The public material does not say how much of that is human work, but a quote is likely to involve a lot of it. *(inferred)* If an agent can do the routine part, a buyer could get an answer sooner, and the sales team could spend its time on the quotes that need thinking. *(hypothesis)*

I find it useful to split a quote into six jobs. Only the pricing inputs in job 3 are named publicly; the rest is my reading. *(inferred)* The diagram below is mine and illustrative, not MStack's.

<div class="diagram-frame">
<figure>
<svg viewBox="0 0 560 616" role="img" aria-label="The six jobs in a quote. 1 Understand the enquiry, 2 Find who can make it, 3 Cost it: these three can be checked against specifications, supplier lists and numbers, and an agent can start here (inferred). 4 Set margin and terms and 5 Check the risks are judgment calls where a person stays longer (hypothesis). 6 Send it and follow up is routine once steps 1 to 5 are right.">
<g font-family="IBM Plex Mono, monospace" fill="currentColor">
<rect x="10" y="14" width="400" height="88" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
<text x="24" y="38" font-size="12" font-weight="600" letter-spacing="1">1  UNDERSTAND THE ENQUIRY</text>
<text x="24" y="58" font-size="10.5">Which chemical, grade, quantity, destination,</text>
<text x="24" y="72" font-size="10.5">and deadline.</text>
<text x="24" y="92" font-size="10" fill="var(--muted)">Check: is the specification complete?</text>
<line x1="210" y1="102" x2="210" y2="106" stroke="currentColor" stroke-opacity="0.6"/><polygon points="205,106 215,106 210,112" fill="currentColor" fill-opacity="0.6"/>
<rect x="10" y="114" width="400" height="88" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
<text x="24" y="138" font-size="12" font-weight="600" letter-spacing="1">2  FIND WHO CAN MAKE IT</text>
<text x="24" y="158" font-size="10.5">Approved manufacturers, by country and</text>
<text x="24" y="172" font-size="10.5">capacity.</text>
<text x="24" y="192" font-size="10" fill="var(--muted)">Check: against supplier lists.</text>
<line x1="210" y1="202" x2="210" y2="206" stroke="currentColor" stroke-opacity="0.6"/><polygon points="205,206 215,206 210,212" fill="currentColor" fill-opacity="0.6"/>
<rect x="10" y="214" width="400" height="88" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
<text x="24" y="238" font-size="12" font-weight="600" letter-spacing="1">3  COST IT</text>
<text x="24" y="258" font-size="10.5">Material, tariffs, freight, lead time and</text>
<text x="24" y="272" font-size="10.5">capacity.</text>
<text x="24" y="292" font-size="10" fill="var(--muted)">Check: against numbers. Inputs named on MStack's page.</text>
<line x1="210" y1="302" x2="210" y2="306" stroke="currentColor" stroke-opacity="0.6"/><polygon points="205,306 215,306 210,312" fill="currentColor" fill-opacity="0.6"/>
<rect x="10" y="314" width="400" height="88" rx="4" fill="var(--correct-soft)" stroke="var(--correct)" stroke-width="1.6"/>
<text x="24" y="338" font-size="12" font-weight="600" letter-spacing="1">4  SET MARGIN AND TERMS</text>
<text x="24" y="358" font-size="10.5">How much to earn on this order, and the</text>
<text x="24" y="372" font-size="10.5">payment terms.</text>
<text x="24" y="392" font-size="10" fill="var(--muted)">Judgment: too low loses margin, too high loses the buyer.</text>
<line x1="210" y1="402" x2="210" y2="406" stroke="currentColor" stroke-opacity="0.6"/><polygon points="205,406 215,406 210,412" fill="currentColor" fill-opacity="0.6"/>
<rect x="10" y="414" width="400" height="88" rx="4" fill="var(--correct-soft)" stroke="var(--correct)" stroke-width="1.6"/>
<text x="24" y="438" font-size="12" font-weight="600" letter-spacing="1">5  CHECK THE RISKS</text>
<text x="24" y="458" font-size="10.5">Can it ship there, will they pay, is the</text>
<text x="24" y="472" font-size="10.5">specification clear.</text>
<text x="24" y="492" font-size="10" fill="var(--muted)">Judgment: a wrong call is expensive.</text>
<line x1="210" y1="502" x2="210" y2="506" stroke="currentColor" stroke-opacity="0.6"/><polygon points="205,506 215,506 210,512" fill="currentColor" fill-opacity="0.6"/>
<rect x="10" y="514" width="400" height="88" rx="4" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1"/>
<text x="24" y="538" font-size="12" font-weight="600" letter-spacing="1">6  SEND IT AND FOLLOW UP</text>
<text x="24" y="558" font-size="10.5">Deliver the quote, chase, revise.</text>
<text x="24" y="592" font-size="10" fill="var(--muted)">Routine, once steps 1 to 5 are right.</text>
<line x1="426" y1="14" x2="426" y2="302" stroke="var(--signal)" stroke-width="2"/>
<text x="438" y="82" font-size="11" font-weight="600" fill="var(--signal)" letter-spacing="1">AGENT</text>
<text x="438" y="98" font-size="11" font-weight="600" fill="var(--signal)" letter-spacing="1">FIRST</text>
<text x="438" y="118" font-size="9.5" fill="var(--muted)">(inferred)</text>
<line x1="426" y1="314" x2="426" y2="502" stroke="var(--correct)" stroke-width="2"/>
<text x="438" y="400" font-size="11" font-weight="600" fill="var(--correct)" letter-spacing="1">PERSON</text>
<text x="438" y="416" font-size="11" font-weight="600" fill="var(--correct)" letter-spacing="1">LONGER</text>
<text x="438" y="436" font-size="9.5" fill="var(--muted)">(hypothesis)</text>
</g>
</svg>
<figcaption>Illustrative diagram by the author, not MStack's design. Teal: where an agent can start (inferred). Amber: where a person stays longer (hypothesis). The list below says what each job is.</figcaption>
</figure>
</div>

1. **Understand the enquiry** : which chemical, grade, quantity, destination and deadline.
2. **Find who can make it** : approved manufacturers, by country and capacity.
3. **Cost it** : material, tariffs, freight, lead time and capacity.
4. **Set margin and terms** : how much to earn on this order, and the payment terms.
5. **Check the risks** : can it ship there, will the buyer pay, is the specification clear.
6. **Send it and follow up** : deliver the quote, chase, revise.

My view *(hypothesis)* : an agent can help first with jobs 1 to 3, because the answers can be checked against specifications, supplier lists and numbers. Jobs 4 and 5 are the weakest link. They hold the judgment, and a wrong answer is expensive: a quote that is too low loses margin on a signed order, and one that is too high loses the buyer.

## Where it breaks

I could not try the product, so these are risks from the design and the public material, not things I observed.

1. **Stale inputs.** Tariffs and freight rates move. An agent that costs a quote with last week's numbers gives an answer that looks right and is wrong. How often MStack refreshes its inputs is not public. *(inferred)*
2. **Unclear enquiries.** A buyer who writes "need 5 tonnes of an additive for coatings" has not given a full specification. An agent that guesses the missing details produces a confident wrong quote; one that always asks wastes the speed it was meant to gain. *(inferred)*
3. **Quotes for something not yet made.** MStack says its research engine produces a cost per kilogram and a scale-viability view for a route. *(seen: [MStack home page](https://mstack.ai/))* If that estimate feeds a customer quote for a custom molecule, the price carries real uncertainty, and the agent has to show that uncertainty to the person approving, not hide it. *(inferred; the link between the research estimate and commerce quotes is my reading, not something MStack states)*

What MStack already says it has, and what I could not find:

- **Human approval in the research engine** : three approvals before a recipe is locked. *(seen: [MStack home page](https://mstack.ai/))*
- **Handoffs, evaluation and tracing in the agent design** : described in the engineering post. *(seen: [MStack careers, AI Engineer](https://mstack.ai/careers/member-of-technical-staff-ai-engineer))*
- **How a commerce agent decides to hand a quote to a person** : I found nothing public on this. *(inferred, my search of public pages and press)*
- **Whether commerce agents are live today** : I could not tell from public sources.

## Bet 1: run the agent in shadow mode first *(hypothesis)*

The move: for the first period, the agent drafts a quote for every enquiry, but no customer ever sees it. The sales team quotes as usual, and then the two are compared. The measures are set before anything is built.

| What to measure | What it shows |
|---|---|
| Price difference between the agent's draft and the final human quote | Whether the agent can match a person on the cases MStack already handles |
| Margin difference | Whether errors lean towards losing money or losing the buyer |
| Time the agent would have saved | The size of the prize, in hours and in days to quote |
| How often the agent said "I need a person", and how often it should have | Whether it knows what it does not know |
| Misses on hard constraints (a shipment that cannot go to that country, a missing specification) | The failures that matter most |

Two rules keep it honest:

1. **Build the test set from real past enquiries,** including the messy ones, not from clean examples. Label each disagreement with a reason (stale input, missing detail, judgment call), so the team learns where the agent fails and not only how often.
2. **Agree the pass mark with sales and finance in advance,** not after seeing the results.

How to tell it worked:

- the share of enquiries where the agent's draft is inside the agreed tolerance of the human quote
- the share of "I need a person" calls that a reviewer agrees were right
- how many disagreements fall into each reason, and whether that number falls over time

Risks: the past enquiries may not look like next year's; a reviewer who sees the agent's draft before quoting may copy it, so the human quote must be made first; and shadow results show whether the agent can match a person, not how buyers react to faster quotes. That needs a separate test.

## Bet 2: an autonomy ladder, one rung at a time *(hypothesis)*

Self-driving cars use levels because "automatic" is not one thing. The same idea works for quoting: the agent earns each level with a measured result, and can be moved back down.

| Rung | What the agent does | What a person does |
|---|---|---|
| 0. Shadow | Drafts every quote, unseen | Quotes as usual |
| 1. Suggest | Drafts a quote with its reasoning and uncertainty | Reviews every quote before it goes out |
| 2. Approve exceptions | Sends repeat, low-risk quotes alone | Reviews flagged or high-value quotes |
| 3. Act, then audit | Sends most quotes alone | Samples, audits and handles escalations |

What moves an agent up a rung: a sustained run of results inside the agreed tolerance, on enough volume to mean something. The numbers are for sales and finance to set. What moves it back down: an input change (a new tariff, supplier or product family) or a run of misses. Automatic demotion matters as much as promotion, because the world the agent learned from keeps moving.

Where the line sits first: repeat orders of catalogue items under a value limit, where the customer, the specification and the price history are known. New customers and custom molecules stay at rung 1 for longer.

One lesson from my own work, which is my experience and not MStack's: in the last market-intelligence product I managed, I drew the human line in layers. A question-and-answer layer answered users directly with no person in the loop, but every answer was tied to its sources, labelled as AI-generated, and the user was told to check it against those sources. Upstream, a separate pipeline tagged and summarised incoming news articles. There, a person could edit every tag and had to approve every summary before anything was published, so nothing entered the knowledge base without a human decision.

The point I took from it: the answer layer could act alone because the content under it had a human gate. I would apply the same rule to quoting. An agent should only reach rungs 2 and 3 where the data it prices from (supplier prices, tariff tables, lead times) has been approved by a person or refreshed on a schedule someone owns. Autonomy at the top is only as safe as the gate underneath. *(hypothesis)*

I would test it by tracking how many quote types sit at each rung, how often an agent is moved back down and why, and whether time to quote falls without the margin gap widening. The cost to watch is reviewer attention: a rung that asks people to approve everything can turn into rubber-stamping.

## The artifact: the quote ladder, with the gate marked

The diagram below is mine and illustrative, not MStack's design.

<div class="diagram-frame">
<figure>
<svg viewBox="0 0 560 644" role="img" aria-label="The quote autonomy ladder. Rung 0 shadow: the agent drafts every quote unseen and the person quotes as usual. Rung 1 suggest: the agent drafts with reasoning and uncertainty and the person reviews every quote. Rung 2 approve exceptions: the agent sends repeat low-risk quotes alone and the person reviews flagged or high-value quotes. Rung 3 act then audit: the agent sends most quotes alone and the person samples, audits and handles escalations. Under every rung is a gate: pricing inputs are approved or refreshed by a named owner. Move up after a sustained run inside the agreed tolerance; move down after an input change or a run of misses.">
<g font-family="IBM Plex Mono, monospace" fill="currentColor">
<rect x="10" y="14" width="440" height="88" rx="4" fill="none" stroke="var(--correct)" stroke-dasharray="5 3" stroke-width="1.4"/>
<text x="24" y="38" font-size="12" font-weight="600" fill="var(--correct)" letter-spacing="1">0  SHADOW</text>
<text x="24" y="62" font-size="10.5">Agent: drafts every quote, unseen.</text>
<text x="24" y="80" font-size="10.5">Person: quotes as usual.</text>
<line x1="110" y1="102" x2="110" y2="112" stroke="currentColor" stroke-opacity="0.6"/><polygon points="105,112 115,112 110,118" fill="currentColor" fill-opacity="0.6"/>
<rect x="40" y="120" width="440" height="88" rx="4" fill="none" stroke="var(--correct)" stroke-dasharray="5 3" stroke-width="1.4"/>
<text x="54" y="144" font-size="12" font-weight="600" fill="var(--correct)" letter-spacing="1">1  SUGGEST</text>
<text x="54" y="168" font-size="10.5">Agent: drafts, with its reasoning and uncertainty.</text>
<text x="54" y="186" font-size="10.5">Person: reviews every quote before it goes out.</text>
<line x1="140" y1="208" x2="140" y2="218" stroke="currentColor" stroke-opacity="0.6"/><polygon points="135,218 145,218 140,224" fill="currentColor" fill-opacity="0.6"/>
<rect x="70" y="226" width="440" height="88" rx="4" fill="none" stroke="var(--correct)" stroke-dasharray="5 3" stroke-width="1.4"/>
<text x="84" y="250" font-size="12" font-weight="600" fill="var(--correct)" letter-spacing="1">2  APPROVE EXCEPTIONS</text>
<text x="84" y="274" font-size="10.5">Agent: sends repeat, low-risk quotes alone.</text>
<text x="84" y="292" font-size="10.5">Person: reviews flagged or high-value quotes.</text>
<line x1="170" y1="314" x2="170" y2="324" stroke="currentColor" stroke-opacity="0.6"/><polygon points="165,324 175,324 170,330" fill="currentColor" fill-opacity="0.6"/>
<rect x="100" y="332" width="440" height="88" rx="4" fill="none" stroke="var(--correct)" stroke-dasharray="5 3" stroke-width="1.4"/>
<text x="114" y="356" font-size="12" font-weight="600" fill="var(--correct)" letter-spacing="1">3  ACT, THEN AUDIT</text>
<text x="114" y="380" font-size="10.5">Agent: sends most quotes alone.</text>
<text x="114" y="398" font-size="10.5">Person: samples, audits and handles escalations.</text>
<rect x="10" y="448" width="540" height="78" rx="4" fill="var(--correct-soft)" stroke="var(--correct)" stroke-width="1.8"/>
<text x="24" y="472" font-size="12" font-weight="600" fill="var(--correct)" letter-spacing="1">THE GATE UNDER EVERY RUNG</text>
<text x="24" y="494" font-size="10.5">The prices the agent works from (suppliers, tariffs, lead times)</text>
<text x="24" y="510" font-size="10.5">are approved, or refreshed, by a named owner.</text>
<rect x="10" y="544" width="265" height="84" rx="4" fill="none" stroke="currentColor" stroke-opacity="0.45"/>
<text x="24" y="568" font-size="12" font-weight="600" letter-spacing="1">MOVE UP</text>
<text x="24" y="588" font-size="10.5">A sustained run inside the</text>
<text x="24" y="602" font-size="10.5">tolerance agreed with sales</text>
<text x="24" y="616" font-size="10.5">and finance, on enough volume.</text>
<rect x="285" y="544" width="265" height="84" rx="4" fill="none" stroke="currentColor" stroke-opacity="0.45"/>
<text x="299" y="568" font-size="12" font-weight="600" letter-spacing="1">MOVE DOWN</text>
<text x="299" y="588" font-size="10.5">A new tariff, supplier or</text>
<text x="299" y="602" font-size="10.5">product family, or a run of</text>
<text x="299" y="616" font-size="10.5">misses.</text>
</g>
</svg>
<figcaption>Illustrative diagram by the author, not MStack's design. Amber dashed boxes are my proposal.</figcaption>
</figure>
</div>

What each part is for:

- **The four rungs** show that autonomy is earned one step, and one kind of customer, at a time. *(hypothesis)*
- **The gate** shows that the safety of the top rungs depends on who owns the data under them. *(hypothesis)*
- **Move up and move down** show that going back down is part of the design, not a failure. *(hypothesis)*

## What would change my mind

- If most MStack quotes are catalogue prices with little judgment, the ladder would be shorter and most quotes could move up quickly.
- If quote errors are cheap to fix before an order is signed (a quote can be revised), rung 3 could come sooner than I suggest.
- If MStack already runs commerce agents with measured handoffs, Bet 1 is something it has done, and the useful question becomes how it chose its rungs.
- I could not find public detail on how ProcureStack's pricing works, how often its inputs refresh, or whether commerce agents are live today, so I treated all of this as design reasoning, not description. *(inferred, my search of public pages and press coverage)*
- I could not try the product; there is no public demo.
- Figures such as customer counts differ across MStack's own pages and press coverage, so I have not relied on them.
- I have no inside knowledge of MStack. Where its roadmap already covers part of this, I mean this view to sit beside it.

## Sources

- [MStack home page](https://mstack.ai/), MStack, read 19 December 2026
- [MStack commerce platform](https://mstack.ai/commerce/), MStack, read 19 December 2026
- [MStack careers: Member of Technical Staff, AI Engineer](https://mstack.ai/careers/member-of-technical-staff-ai-engineer), MStack, posted 24 November 2026
- MStack job post, Product Manager, AI Commerce, LinkedIn, December 2026 (no link, because job posts expire)
- [Mstack's AI Breaks Chemicals Supply Chains Bottleneck](https://www.sovereignmagazine.com/article/mstack-s-ai-breaks-chemicals-supply-chains-bottleneck), Sovereign Magazine, 24 September 2025 (updated 26 February 2026)

---
title: "Couchbase Capella Vector Indexes - The Cost of Changing an Index"
summary: "A product teardown of how a vector index gets changed over a product's life: a small hands-on test, where it breaks, two bets, and a diagram."
date: 2026-12-19
---

NOTE: This is an independent product teardown of vector indexes in Couchbase Capella, based on the public web content available on 19 December 2026 and a small hands-on test I ran on 18 December 2026 on a free Capella cluster. I am not affiliated with Couchbase. Claims are tagged as:

1. **Seen** (as per available sources)
2. **Tested** (what I measured myself on the free tier; small and synthetic, so it shows the method and not real-world performance). This tag is an addition to the three used on the Owls piece, for work I ran myself
3. **Inferred** (my interpretation of the available facts in the sources)
4. **Hypothesis** (my opinion/proposal)

## Background

A vector is a fixed-length list of numbers produced by an embedding model. Similar content gets nearby vectors, and the length of the list is its dimension. A vector index finds the nearest vectors to a query without scanning all of them, so its answer is approximate: it can miss some of the true nearest neighbours. Quantization is lossy compression of the stored numbers. Capella supports scalar (SQ) and product (PQ) quantization. *(seen: [best-practices page](https://docs.couchbase.com/cloud/vector-index/vector-index-best-practices.html))* SQ8 stores each number in 8 bits, one byte instead of the four a raw 32-bit number takes, and `IVF,SQ8` is the default setting. *(seen: [CREATE VECTOR INDEX](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/createvectorindex.html))*

Couchbase Capella offers three vector index types, each for a different scale and use.

1. Hyperscale : for tens of millions to billions of vectors, first available in Couchbase 8.0. *(seen: [Choose the Right Vector Index](https://docs.couchbase.com/cloud/vector-index/use-vector-indexes.html))*
2. Composite : for filtered search, when scalar filters exclude a large share of the data, also first available in 8.0. *(seen: [Choose the Right Vector Index](https://docs.couchbase.com/cloud/vector-index/use-vector-indexes.html))*
3. Search Vector Indexes : hybrid keyword and vector search, at roughly 100 million vectors at most, first available in 7.6. *(seen: [Choose the Right Vector Index](https://docs.couchbase.com/cloud/vector-index/use-vector-indexes.html))*

The index is trained when it is built. The docs say the codebook (the result of sampling the data) is created at build time and is not updated incrementally, and that if the data changes dramatically you must drop and rebuild the index. *(seen: [CREATE VECTOR INDEX](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/createvectorindex.html))* Couchbase's blog adds that the build learns the cluster centroids and decides how each vector is compressed, and that these choices are then effectively frozen. *(seen: [Vector Indexes Are Not Interchangeable](https://www.couchbase.com/blog/vector-indexes-are-not-interchangeable-most-applications-treat-them-like-they-are/))* Two settings matter below: nList is the number of clusters the vectors are split into at build time, and nProbes is how many of those clusters a query scans.

"Recall" is used loosely in search, so I name three levels and use one of them:

<div class="diagram-frame">
<figure>
<svg viewBox="0 0 560 600" role="img" aria-label="Three levels of search quality, stacked. Level 1, index recall: does the index return the same top 10 as an exact search over the same vectors; no labelled data needed; moved by index type, nList, nProbes and quantization; this is the level the article covers. Level 2, retrieval recall: is the chunk that really answers the question among the results; needs labelled questions; also moved by chunk size, embedding model and dimensions. Level 3, answer quality: is the LLM answer correct and relevant; needs questions with known good answers; also moved by the prompt and the LLM.">
  <g font-family="IBM Plex Mono, monospace" fill="currentColor">
    <rect x="10" y="20" width="540" height="170" rx="4" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1"/>
    <text x="26" y="48" font-size="12" font-weight="600" letter-spacing="1">3  ANSWER QUALITY (RELEVANCE)</text>
    <text x="26" y="74" font-size="11.5">Is the final answer written by the LLM correct and relevant to</text>
    <text x="26" y="90" font-size="11.5">the question?</text>
    <text x="26" y="114" font-size="10.5" fill="var(--muted)">Needs labelled data: questions with known good answers.</text>
    <text x="26" y="136" font-size="10.5" fill="var(--muted)">Moved by: the prompt and the LLM, plus everything below.</text>
    <rect x="10" y="215" width="540" height="170" rx="4" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1"/>
    <text x="26" y="243" font-size="12" font-weight="600" letter-spacing="1">2  RETRIEVAL RECALL</text>
    <text x="26" y="269" font-size="11.5">Is the chunk that really answers the question among the</text>
    <text x="26" y="285" font-size="11.5">results returned?</text>
    <text x="26" y="309" font-size="10.5" fill="var(--muted)">Needs labelled data: real questions with the correct chunks</text>
    <text x="26" y="323" font-size="10.5" fill="var(--muted)">marked.</text>
    <text x="26" y="345" font-size="10.5" fill="var(--muted)">Moved by: chunk size, embedding model and its dimensions, plus the</text>
    <text x="26" y="359" font-size="10.5" fill="var(--muted)">index below.</text>
    <rect x="10" y="410" width="540" height="170" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.6"/>
    <text x="26" y="438" font-size="12" font-weight="600" letter-spacing="1" fill="var(--signal)">1  INDEX RECALL</text>
    <text x="26" y="464" font-size="11.5">Does the index return the same top 10 as an exact search over</text>
    <text x="26" y="480" font-size="11.5">the same vectors?</text>
    <text x="26" y="504" font-size="10.5" fill="var(--muted)">No labels needed: exact search is the reference.</text>
    <text x="26" y="526" font-size="10.5" fill="var(--muted)">Moved by: index type, nList, nProbes, quantization.</text>
    <rect x="426" y="424" width="108" height="20" rx="2" fill="none" stroke="var(--correct)"/>
    <text x="480" y="437.5" text-anchor="middle" font-size="8.5" fill="var(--correct)" letter-spacing="0.8">THIS ARTICLE</text>
    <line x1="280" y1="408" x2="280" y2="394" stroke="currentColor" stroke-opacity="0.6"/>
    <polygon points="275,396 285,396 280,388" fill="currentColor" fill-opacity="0.6"/>
    <line x1="280" y1="213" x2="280" y2="199" stroke="currentColor" stroke-opacity="0.6"/>
    <polygon points="275,201 285,201 280,193" fill="currentColor" fill-opacity="0.6"/>
  </g>
</svg>
<figcaption>Illustrative diagram by the author. Level 1 is the one this piece covers.</figcaption>
</figure>
</div>

1. **Index recall** : does the index return the same top 10 as an exact search over the same vectors? No labelled data is needed, because exact search is the reference.
2. **Retrieval recall** : is the chunk that really answers a question among the results returned? This needs real questions with the correct chunks marked, and it depends on chunk size, the embedding model and its dimensions, as well as the index.
3. **Answer quality (relevance)** : is the final answer written by the LLM correct and relevant? This needs questions with known good answers and also depends on the prompt and the LLM.

This piece is about level 1 only. Below, "index recall" always means level 1.

## The shift: from choosing an index to changing it

On day one, the index is a setup decision. Over the life of a product it becomes a change decision. Couchbase describes the pattern in its own post: an application that works at about 20 million vectors strains at about 130 million, and its index types are not interchangeable. *(seen: [Vector Indexes Are Not Interchangeable](https://www.couchbase.com/blog/vector-indexes-are-not-interchangeable-most-applications-treat-them-like-they-are/))* The same post puts one billion vectors at 768 dimensions at about 3 TB of raw data *(seen: [same post](https://www.couchbase.com/blog/vector-indexes-are-not-interchangeable-most-applications-treat-them-like-they-are/))*, which works out to 4 bytes per number *(inferred, my arithmetic)*.

This is written for the developer on that team. They cannot predict the growth, but they have to choose now. *(inferred)*

The cost of changing grows in two ways *(inferred)*. With the data: build time, memory to run the old and new index side by side, re-embedding if the model changes. With the age of the product: more teams and queries depend on the index, and moving to another index type can mean rewriting queries, which the Couchbase post also says *(seen: [same post](https://www.couchbase.com/blog/vector-indexes-are-not-interchangeable-most-applications-treat-them-like-they-are/))*.

I find it useful to split the work into five jobs *(inferred)*:

1. **Choose the index** : the developer, from the docs.
2. **Build it** : the Couchbase service.
3. **Measure whether the results are still good** : nobody. The docs describe a manual method. *(seen: [best-practices page](https://docs.couchbase.com/cloud/vector-index/vector-index-best-practices.html))*
4. **Decide it is time to change** : the developer, usually after users complain.
5. **Move to the new index** : the developer, by hand.

My view *(hypothesis)* : the product can own the building, but the weakest link is job 3. Without a number for index recall, jobs 4 and 5 are guesses, and the people who decide on a change cannot see what it will cost.

## Where it breaks

I could not check the paid tiers, so some of this is what I saw on the free tier and some is inferred from the design.

1. **The setup is fixed when the index is built.** Changing settings such as the number of clusters later almost always means dropping the index and rebuilding it, and on a large dataset the rebuild can take hours. *(seen: [Vector Indexes Are Not Interchangeable](https://www.couchbase.com/blog/vector-indexes-are-not-interchangeable-most-applications-treat-them-like-they-are/))*
2. **A changed setting quietly changes the results.** In my test, raising the number of clusters from 10 to 100 cut index recall at the same query setting. The numbers are just below the list. *(tested)*
3. **The product does not show index recall.** The Index Service dashboard shows latency, memory, how much of the index is resident in memory, item counts and scans per second. I found no recall figure on the free tier. *(tested)* The paid Health Advisor was not available to me, so I cannot say whether paid plans show one.

The test behind point 2 *(tested)* : I loaded 10,000 synthetic documents, each with 32 random numbers as its vector, built a Hyperscale index (nList 10, SQ8) and measured index recall for one query vector against the exact top 10.

| Index | Clusters (nList) | Clusters scanned per query (nProbes) | Index recall@10 |
|---|---|---|---|
| First | 10 | 1 | 4 of 10 |
| First | 10 | 4 | 7 of 10 |
| Second | 100 | 4 | 4 of 10 |

The second index scored lower at the same nProbes because scanning 4 of 100 clusters covers about 4% of the data, while 4 of 10 covers about 40% *(inferred, my arithmetic)*. The fix is to scan more clusters, which means retuning every query. *(inferred)* The test used random vectors and one query vector, so it shows the method and not real-world performance.

It also gets worse with time. Couchbase's blog says that as new data drifts away from the original sample, recall slowly decays, with no error and no alert. *(seen: [Vector Indexes Are Not Interchangeable](https://www.couchbase.com/blog/vector-indexes-are-not-interchangeable-most-applications-treat-them-like-they-are/))* When the app is new, rebuilding is quick and little depends on it. Years later, many teams and queries depend on it. *(inferred)*

What Couchbase already offers, and what it doesn't cover:

- **Measuring index recall** : run the same question twice, once with the approximate search and once with the exact one, then compare the top 10. The docs warn that the exact search is expensive, so use it on small test data. *(seen: [best-practices page](https://docs.couchbase.com/cloud/vector-index/vector-index-best-practices.html), "Determine Recall Rate")*
- **Adjusting per query** : nProbes and reranking are arguments of the query itself. *(seen: [best-practices page](https://docs.couchbase.com/cloud/vector-index/vector-index-best-practices.html), "Tune Queries")* So changing them does not touch the index *(inferred)*.
- **When a rebuild is needed** : after a dramatic change in the data *(seen: [CREATE VECTOR INDEX](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/createvectorindex.html))*, and for the Composite type also after a significant shift in the vector distribution or a change of embedding model or dimensions. *(seen: [Composite vector indexes, part 2](https://www.couchbase.com/blog/filtered-ann-search-with-composite-vector-indexes-2/))*
- **A manual way to retrain** : the vector docs say recall can decrease over time as the data changes, and that you can retrain periodically or after big changes by creating a new index with the same or tweaked settings under a different name. *(seen: [Use Vector Indexes for AI Applications](https://docs.couchbase.com/server/current/vector-index/vectors-and-indexes-overview.html))* This is the manual version of the guided switch in Bet 2.
- **A smooth swap for another index** : full-text Search indexes have a documented zero-downtime pattern using [index aliases](https://docs.couchbase.com/cloud/search/index-aliases.html): copy the index, update the copy, point the alias at it, then remove the old one. *(seen)* I found no one-step equivalent for Hyperscale or Composite indexes *(inferred, from not finding one)*.
- **An advisor** : an August 2026 Couchbase blog post describes a Vector Index Advisor. *(seen)* I found no documentation page for it, so I do not know what it covers after launch.

For comparison, MongoDB Atlas rebuilds an edited vector index in the background, keeps serving queries from the old one, and replaces it when the rebuild finishes. *(seen: [MongoDB Atlas, manage indexes](https://www.mongodb.com/docs/atlas/atlas-vector-search/manage-indexes/))* Azure AI Search says search indexes are immutable and recommends building a new index and swapping an alias to it, which is a preview feature. *(seen: [Azure AI Search, index aliases](https://learn.microsoft.com/azure/search/search-how-to-alias))* I checked only these two.

## Bet 1: measure index recall first *(hypothesis)*

Four options, each building on the one above. My ratings come from public information only, so treat them as an outsider's view *(inferred)*.

| Option | What it does | Effort for Couchbase | Main risk |
|---|---|---|---|
| 1. Watch index recall all the time | Shows when results get worse | Low to medium: the method already exists | The exact search is slow, so check only a small sample of queries |
| 2. Advise when to switch | Tells the team when the index no longer fits | Medium | Advice without measured data is a guess |
| 3. Guided switch: build the new index beside the old one, compare, then cut over | Makes change cheaper and safer | High | Needs memory for two indexes at once; queries may need rewriting |
| 4. One query layer over all index types | Hides the differences between types | Highest | Can hide real differences in cost and behaviour |

I would build option 1 first. It is the cheapest, and the others need it. The feature would be a dashboard panel for each vector index. It would show index recall, using a small sample of real queries checked against the exact search. The team could set a limit and get an alert when index recall falls below it. This first step needs no AI; a fixed rule is enough.

Two rules keep it honest:

1. Sample with a cap and a quiet-hours schedule, because the exact search is expensive.
2. Let each team set its own limit. A good index-recall limit differs between applications, so the product should not set one for everyone.

This covers the index layer only. It does not tell a team whether its chunk size or embedding model is a good choice. That is level 2, and it needs labelled questions.

How to tell it worked:

- how many vector indexes have index-recall monitoring turned on
- how long it takes from a drop in index recall to the team noticing
- how many index changes include a before-and-after index-recall check

Risks: sampling adds load, a good limit differs between applications, and Couchbase's advisor may already cover part of this.

## Bet 2: advise, then a guided switch *(hypothesis)*

Once index recall is measured, the next two options become possible. First a rule-based advisor that says when the index no longer fits, using those numbers; the choice follows a fixed set of rules, so it does not need an agent. Then a guided switch: build the new index beside the old one, compare index recall on the same sample, and cut over. The alias pattern already exists for Search indexes, and the vector docs describe the manual version (a new index under a different name), so the idea is to guide and compare that route, not to invent it.

I would test it by tracking how many index changes include a before-and-after check, and whether the time to switch falls. The cost to watch is memory, since two indexes run side by side while they are compared.

## The artifact: the life of an index, with the checks marked

The diagram below is mine and illustrative, not Couchbase's documentation.

<div class="diagram-frame">
<figure>
<svg viewBox="0 0 560 640" role="img" aria-label="The life of a vector index in six steps: 1 choose the index type, nList and quantization; 2 build, which samples the data, learns the clusters and sets the compression, then freezes them; 3 serve, where queries scan nProbes clusters; 4 grow, with more vectors, teams and queries; 5 drift, where index recall can fall and nothing shows it today; 6 change, a rebuild or a switch of index type, after which queries are served again. Bet 1 sits beside steps 3 to 5: measure index recall on a sample of queries against exact search and alert below a limit. Bet 2 sits beside step 6: advise, then build the new index beside the old one, compare, and cut over.">
  <g font-family="IBM Plex Mono, monospace" fill="currentColor">
    <rect x="10" y="14" width="270" height="78" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
    <text x="24" y="38" font-size="12" font-weight="600" letter-spacing="1">1  CHOOSE</text>
    <text x="24" y="58" font-size="10.5">Index type, nList, quantization (SQ or</text>
    <text x="24" y="72" font-size="10.5">PQ).</text>
    <line x1="145" y1="92" x2="145" y2="105" stroke="currentColor" stroke-opacity="0.6"/>
    <polygon points="140,104 150,104 145,110" fill="currentColor" fill-opacity="0.6"/>
    <rect x="10" y="110" width="270" height="78" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
    <text x="24" y="134" font-size="12" font-weight="600" letter-spacing="1">2  BUILD</text>
    <text x="24" y="154" font-size="10.5">Samples the data, learns the clusters,</text>
    <text x="24" y="168" font-size="10.5">sets the compression. Then frozen.</text>
    <line x1="145" y1="188" x2="145" y2="201" stroke="currentColor" stroke-opacity="0.6"/>
    <polygon points="140,200 150,200 145,206" fill="currentColor" fill-opacity="0.6"/>
    <rect x="10" y="206" width="270" height="78" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
    <text x="24" y="230" font-size="12" font-weight="600" letter-spacing="1">3  SERVE</text>
    <text x="24" y="250" font-size="10.5">Queries scan nProbes clusters. Fast,</text>
    <text x="24" y="264" font-size="10.5">but approximate.</text>
    <line x1="145" y1="284" x2="145" y2="297" stroke="currentColor" stroke-opacity="0.6"/>
    <polygon points="140,296 150,296 145,302" fill="currentColor" fill-opacity="0.6"/>
    <rect x="10" y="302" width="270" height="78" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
    <text x="24" y="326" font-size="12" font-weight="600" letter-spacing="1">4  GROW</text>
    <text x="24" y="346" font-size="10.5">More vectors, more teams, more kinds</text>
    <text x="24" y="360" font-size="10.5">of queries.</text>
    <line x1="145" y1="380" x2="145" y2="393" stroke="currentColor" stroke-opacity="0.6"/>
    <polygon points="140,392 150,392 145,398" fill="currentColor" fill-opacity="0.6"/>
    <rect x="10" y="398" width="270" height="78" rx="4" fill="var(--correct-soft)" stroke="var(--correct)" stroke-width="1.4"/>
    <text x="24" y="422" font-size="12" font-weight="600" letter-spacing="1">5  DRIFT</text>
    <text x="24" y="442" font-size="10.5">Index recall can fall. Nothing shows</text>
    <text x="24" y="456" font-size="10.5">it today.</text>
    <line x1="145" y1="476" x2="145" y2="489" stroke="currentColor" stroke-opacity="0.6"/>
    <polygon points="140,488 150,488 145,494" fill="currentColor" fill-opacity="0.6"/>
    <rect x="10" y="494" width="270" height="78" rx="4" fill="var(--signal-soft)" stroke="var(--signal)" stroke-width="1.4"/>
    <text x="24" y="518" font-size="12" font-weight="600" letter-spacing="1">6  CHANGE</text>
    <text x="24" y="538" font-size="10.5">Rebuild or switch index type. Queries</text>
    <text x="24" y="552" font-size="10.5">may need rewriting. Then back to step</text>
    <text x="24" y="566" font-size="10.5">3.</text>
    <rect x="310" y="206" width="240" height="270" rx="4" fill="none" stroke="var(--correct)" stroke-dasharray="5 3" stroke-width="1.4"/>
    <text x="324" y="232" font-size="12" font-weight="600" fill="var(--correct)">BET 1</text>
    <text x="324" y="252" font-size="11.5" font-weight="600">Measure index recall</text>
    <text x="324" y="276.0" font-size="10.5">Sample real queries. Compare</text>
    <text x="324" y="290.5" font-size="10.5">the index's top 10 with the</text>
    <text x="324" y="305.0" font-size="10.5">exact top 10. Show one number</text>
    <text x="324" y="319.5" font-size="10.5">per index and alert below a</text>
    <text x="324" y="334.0" font-size="10.5">limit the team sets. No AI</text>
    <text x="324" y="348.5" font-size="10.5">needed: a fixed rule is</text>
    <text x="324" y="363.0" font-size="10.5">enough.</text>
    <line x1="282" y1="245" x2="308" y2="245" stroke="var(--correct)" stroke-dasharray="4 3"/>
    <line x1="282" y1="437" x2="308" y2="437" stroke="var(--correct)" stroke-dasharray="4 3"/>
    <rect x="310" y="492" width="240" height="118" rx="4" fill="none" stroke="var(--correct)" stroke-dasharray="5 3" stroke-width="1.4"/>
    <text x="324" y="516" font-size="12" font-weight="600" fill="var(--correct)">BET 2</text>
    <text x="324" y="534" font-size="11.5" font-weight="600">Advise, then guide</text>
    <text x="324" y="556.0" font-size="10.5">Build the new index beside the</text>
    <text x="324" y="570.5" font-size="10.5">old one, compare recall on the</text>
    <text x="324" y="585.0" font-size="10.5">same sample, then cut over.</text>
    <line x1="282" y1="533" x2="308" y2="533" stroke="var(--correct)" stroke-dasharray="4 3"/>
    <text x="324" y="42" font-size="10" fill="var(--muted)">Teal: what exists today.</text>
    <text x="324" y="58" font-size="10" fill="var(--muted)">Amber dashed: the two bets.</text>
    <text x="324" y="86" font-size="10" fill="var(--muted)">Steps 1 to 4 are documented</text>
    <text x="324" y="100" font-size="10" fill="var(--muted)">and visible. Step 5 is not</text>
    <text x="324" y="114" font-size="10" fill="var(--muted)">measured by the dashboards</text>
    <text x="324" y="128" font-size="10" fill="var(--muted)">I checked.</text>
  </g>
</svg>
<figcaption>Illustrative diagram by the author, not Couchbase's documentation. Teal boxes are what exists today; amber dashed boxes are the two bets.</figcaption>
</figure>
</div>

What each part is for:

- **Steps 1 to 4** are documented and visible today: choose, build (then frozen), serve, grow. *(seen)*
- **Step 5, drift**, is where index recall can fall, and it is the step the dashboards I checked do not measure. *(tested)*
- **Bet 1** sits under serve and drift: it gives one number per index and an alert.
- **Bet 2** sits under change: it makes the move cheaper by comparing the new index with the old one before cutting over.

## What would change my mind

- Couchbase already names the silent recall decay and a manual way to retrain. If teams find that manual route easy enough, Bet 2 adds less than I think, and Bet 1 is mostly about the alert.
- If Couchbase's Vector Index Advisor already measures index recall after launch, Bet 1 is an extension of an existing feature, not a new one.
- If paid plans already show an index-recall metric, the gap I found is only a free-tier gap.
- If teams rarely change their index after the first build, the cost of changing matters less than I think. The forum evidence I found for developer demand was thin. *(inferred)*
- I could not confirm which index the database picks on its own when two are available (I named the index in each query), whether search keeps working during a long rebuild (my rebuilds took seconds), or what the Vector Index Advisor does after launch. Anything I say about those is a hypothesis.
- I have no inside knowledge of Couchbase. Where its roadmap already covers part of this, I mean this view to sit beside it.

## Sources

- [Vector Indexes Are Not Interchangeable](https://www.couchbase.com/blog/vector-indexes-are-not-interchangeable-most-applications-treat-them-like-they-are/), Couchbase blog, August 2026
- [Hyperscale and Composite vector index best practices](https://docs.couchbase.com/cloud/vector-index/vector-index-best-practices.html), Couchbase docs
- [Choose the Right Vector Index](https://docs.couchbase.com/cloud/vector-index/use-vector-indexes.html), Couchbase docs
- [CREATE VECTOR INDEX](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/createvectorindex.html), Couchbase docs
- [Search index aliases](https://docs.couchbase.com/cloud/search/index-aliases.html), Couchbase docs
- [Use Vector Indexes for AI Applications](https://docs.couchbase.com/server/current/vector-index/vectors-and-indexes-overview.html), Couchbase docs
- [Filtered ANN Search With Composite Vector Indexes (Part 2)](https://www.couchbase.com/blog/filtered-ann-search-with-composite-vector-indexes-2/), Couchbase blog
- [Manage MongoDB Vector Search indexes](https://www.mongodb.com/docs/atlas/atlas-vector-search/manage-indexes/), MongoDB docs
- [Create an index alias in Azure AI Search](https://learn.microsoft.com/azure/search/search-how-to-alias) and [Update or rebuild an index](https://learn.microsoft.com/azure/search/search-howto-reindex), Microsoft Learn
- My own test on a free Capella cluster (Couchbase 8.0.4), 18 December 2026

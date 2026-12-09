---
title: "Paper title — replace this"
summary: "One sentence: the paper's core claim, in your words."
date: 2026-01-01
---

<!--
HOW THIS WORKS
- The leading underscore keeps this out of the built site (Jekyll's standard
  convention for ignoring a file) — it will never appear on /papers/ as-is.
- To publish a real review: copy this file into _reviews/, rename it to
  something like paper-slug.md, fill it in, delete this comment block.
- Set date to when you're actually publishing the review (not the paper's own
  date) — it's what sorts this into the "Latest" feed on the homepage and
  orders it on /papers/.
- The front matter only has title, summary, and date — there's no field for
  authors, venue, or a link, because the layout doesn't render them separately. Put the
  citation and link as the first line of the body instead (see below), so it's
  one less thing to keep in sync with a layout change.

WHAT A GOOD REVIEW DOES HERE
Not a summary — Google Scholar already has the abstract. The reason to put a
review on your own site is to show how you read a paper: what you believed,
what you doubted, and where it connects to something you've actually built
(controls, UAVs, physical AI, retrieval/evaluation). That connection is the
part nobody else can write.

VOICE
Same as the blog: specific, plain, willing to disagree with the paper if you
do. "I don't buy the ablation in Section 5" is more useful than "interesting
results."
-->

A. Author and B. Author, "[Paper Title](https://arxiv.org/abs/xxxx.xxxxx)."
*Venue*, year.

## What it claims

State the core claim in one or two sentences, in your own words — not the
abstract's wording.

## What holds up

What's actually convincing, and specifically why — point at the experiment,
proof, or design choice that earned it.

## What's weaker, or what I'd want to see next

Where the argument is thinner than it looks, an assumption that might not
generalize, or the obvious follow-up experiment nobody ran.

## Where this connects to my own work

The one paragraph only you can write — how this maps onto something you've
built or are building.

<!--
If this review needs a diagram (an architecture sketch from the paper, a
comparison), use the same standard as the product pages: a plain
<div class="diagram-frame"> wrapping a <figure>/<svg>/<figcaption>. One
shared CSS rule caps the width and centers it across every page on the
site — don't override it per-review.
-->


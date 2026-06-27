# PageRank — Link Analysis Algorithm

**Rank web pages by importance using Google's original PageRank algorithm, implemented two ways: random-surfer simulation and iterative convergence.**

## The Problem

Given a corpus of HTML pages with links between them, estimate the relative "importance" of each page — where importance is defined as the probability that a random web surfer lands on that page at any given moment.

## What It Does

Implements PageRank two independent ways and verifies they agree:

**Random Surfer (sampling):** Simulate 10,000 steps of a random walk. At each step, with probability 0.85 follow a random outgoing link; with probability 0.15 jump to any page uniformly at random. The proportion of visits to each page estimates its PageRank.

**Iterative formula:** Start with rank `1/N` for every page. Repeatedly apply the PageRank update rule — `PR(p) = (1-d)/N + d * Σ PR(i)/NumLinks(i)` — until all values converge (change < 0.001). Pages with no outgoing links are treated as linking to all pages.

```
PageRank Results from Sampling (n = 10000)
  1.html: 0.2191
  2.html: 0.4287
  3.html: 0.2148
  4.html: 0.1374
PageRank Results from Iteration
  1.html: 0.2202
  2.html: 0.4289
  3.html: 0.2202
  4.html: 0.1307
```

## My Role

Solo — implemented `sample_pagerank` (random surfer with transition probability model) and `iterate_pagerank` (convergence loop with dangling-node handling).

## Tech Stack

`Python` · `random` · `os` · `re` (link extraction from HTML)

## The Hard Part

Dangling nodes — pages with no outgoing links. If a surfer lands on one, they can't follow a link. The correct treatment is to treat them as linking to every page in the corpus, so the surfer teleports uniformly. Without this fix, probability mass "leaks" out of the graph and the iterative formula doesn't converge to a proper distribution.

## How to Run

```bash
python pagerank.py corpus0
python pagerank.py corpus1
python pagerank.py corpus2
```

## What I Learned

The two implementations converge to the same result, which validates both — this cross-check is a useful pattern when you have two mathematically equivalent approaches. The damping factor (0.85) is what prevents rank sinks (pages that accumulate all probability) and makes the algorithm work on real-world graph structure.

---

*CS50 AI with Python — Week 2: Uncertainty*

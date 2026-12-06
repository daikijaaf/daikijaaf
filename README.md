# Daiki Jaafoura

Executive Officer at Glance (InMobi Group), Commerce and Alliances, Japan.

I build commerce and partnership businesses in Japan, from 0 to 1 and
1 to 100, scaling from Japan across the globe. I also prototype the AI
systems behind that work myself, in Python, and measure them before I
trust them.

## Range

- Go to market: commerce, content and partnership businesses. Agency
  and advertiser ecosystems, revenue operations, Japan P&L.
- AI engineering: retrieval systems, multi-agent deliberation, and
  browser agents, built small, evaluated with labeled data, and run
  with explicit stop rules.

## Projects: environments for careful AI work

Three runnable projects. Each runs locally with no API key, and each
reports measured results, including where the numbers did not improve.

- [multi-agent-langgraph-lab](https://github.com/daikijaaf/multi-agent-langgraph-lab):
  deliberation. A LangGraph pipeline with a planner, three fixed-role
  workers (research, analysis, and a designated critic that attacks
  premises), and a judge. Failure injection and recovery are built in.
  It includes a structural comparison against a single-agent template:
  the pipeline template scores higher on premise checking (10.0/10
  against 8.83/10), a difference that follows from how the two
  templates are constructed (the single-agent critique is a fixed
  line) rather than a measured effect of role separation, and it
  costs five times the calls. The comparison and its limits are
  documented in the README.
- [rag-eval-lab](https://github.com/daikijaaf/rag-eval-lab):
  grounded knowledge. A retrieval lab comparing BM25, TF-IDF, hybrid
  search, query rewrite and reranking on a labeled question set, with
  unanswerable questions refused instead of answered from thin air.
- [browser-agent-lab](https://github.com/daikijaaf/browser-agent-lab):
  safe delegation. A Playwright browser agent with explicit stopping
  conditions, safety gates at purchases, sending and credentials, and
  a verifier that is independent of the agent.

## Documentation set

- [research-verification-workbench](https://github.com/daikijaaf/research-verification-workbench):
  the same three prototypes taken through a full documentation flow
  for a fictional product: a Business Requirements Document, a
  Product Requirements Document, a Software Design Document, and a
  Technical Specification Document, with requirements traced from
  business objectives to technical specifications. Business to
  engineering, in one set.

## Background

- ByteDance: TikTok Ads agency partnerships, TikTok Shop Ads, TikTok
  LIVE creator ecosystem development and growth, Japan P&L and revenue
  operations.
- Founder: three companies built, two exits.
- Earlier: built a cruise business in Japan from zero to US$100M in
  revenue through a revenue share partnership.
- Languages: Japanese, English, Arabic, French.

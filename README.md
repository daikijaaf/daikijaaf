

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

## Autonomous agent

- [autonomous-baseline-agent](https://github.com/daikijaaf/autonomous-baseline-agent):
  self-running collection and modeling. An agent that maintains a
  structured baseline of public information in a workbook. It has no
  schedule: it starts from a goal and a deadline, derives its plan
  backwards, connects the dots it collects into models that carry
  their own falsifiers, and changes its own sources, rules and
  thresholds when the gap between the goal and the current state is
  large. Every self-change is logged in an Evolution Log, and the
  workbook it produced is published in the repository.

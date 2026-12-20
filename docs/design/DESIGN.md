# DESIGN.md — Hybrid RAG Engine

Decision log for this project. Process rules come from the owner's working
profile: design before code, evidence before design, and every assumption is
provisional with an owner and a validation condition.

## How decisions get made here

1. Research (`docs/research/`) answers the question with cited evidence.
2. Competing approaches get compared against written requirements (A2), not vibes.
3. The chosen approach is recorded as an ADR in `docs/design/adr/`
   (one paragraph: choice / why / rejected alternative / source links).
4. Where sources disagree, the disagreement is logged below and resolved by:
   official docs > replicated local experiment > vendor engineering post > blog.

## Standing assumption challenges

The owner's protocol is a two-agent review (owner takes assumptions to a second
adviser separately). For this build cycle the assistant performs the challenge
pass itself and logs it here; the owner reviews at milestone boundaries.

| # | Assumption | Challenge | Status |
|---|-----------|-----------|--------|
| 1 | One vector store is enough for the portfolio scale | At 100k+ chunks, single-node stores can bottleneck; but scale is not the goal — operability and evidence are | Accepted for scope; revisit if corpus > 500k chunks |
| 2 | Local llama.cpp default is representative | Local small model quality differs from cloud; mitigation = provider-agnostic client + eval numbers per backend | Accepted; eval must report per-backend numbers |
| 3 | Hybrid always beats dense-only | Literature says it depends on query mix; we must measure on our golden set, not assume | Open — R1/R6 must settle it with numbers |
| 4 | Reranking is worth its latency | Gains are query-mix dependent; must be measured, ADR required | Open — R2 must settle it with numbers |

## Decision log

(empty — entries added when ADRs are written)

## Disagreement log

(empty)

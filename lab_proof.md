# Lab Proof: First Match ≠ Right Match — Relevance Scoring & Rerankers

## Code / Workflow

**File:** `relevance_scoring_rerankers.ipynb`

Pipeline: EU AI Act PDF (144 pages, `PyPDFLoader`) + Trustworthy AI podcast (transcribed via Whisper API from a compressed 6MB mp3) → chunked with `RecursiveCharacterTextSplitter` (1000 chars / 150 overlap) → tagged with `source_type` metadata (`EU_AI_Act` / `podcast`) → embedded (`text-embedding-3-small`) → loaded into Pinecone (811 vectors total, verified via `describe_index_stats()`) → baseline similarity search → LLM-based relevance reranking (structured output via Pydantic, `gpt-4o-mini`, `temperature=0`) → metadata-filtered search → full RAG pipeline with a single `rag_pipeline()` function supporting both reranked and non-reranked modes for direct comparison.

**Optional/Advanced Step 4 (Cohere/cross-encoder reranker) was deliberately not implemented** — scoped out to prioritize completing the required Steps 5–7 and a deeper investigation of a chunking failure found during Step 3, rather than adding a second reranking method for its own sake.

## Query

> "What are the transparency requirements for high-risk AI systems?"

(This exact query is the lab intro document's own worked example.)

## Retrieved Evidence

**Baseline vector search (top 5, unfiltered):**
1. Page 21 — Recital 72, similarity 0.6851
2. Page 39 — unrelated financial-services recital, similarity 0.6468
3. Page 15 — general AI-system documentation text, similarity 0.6413
4. Page 82 — **Chapter IV, "TRANSPARENCY OBLIGATIONS..."** (truncated at the heading), similarity 0.6307
5. Page 33 — EU database access text, similarity 0.6297

**After LLM relevance reranking** (structured `RelevanceScore` output, scored independently of similarity):
1. Page 21 — relevance 0.90
2. Page 15 — relevance 0.70
3. Page 82 — relevance 0.70
4. Page 33 — relevance 0.50
5. Page 39 — relevance 0.20 (correctly demoted — confirmed irrelevant)

## Final Output

**Without reranking** (evidence: pages 21, 39, 15): a general answer about deployer understanding, instructions for use, and documentation — built partly on page 39, an irrelevant chunk.

**With reranking** (evidence: pages 21, 15, 82): the same core content, **plus one additional accurate fact absent from the baseline answer** — "High-risk AI systems must also be registered at the national level" — pulled from the surviving intact sentence in page 82's otherwise-truncated chunk.

## Evidence Supporting the Answer

Every claim in both answers traces to a specific page number captured in the `evidence` list returned by `rag_pipeline()` — directly inspectable, not inferred. Reranking's improvement is concretely attributable: it correctly demoted page 39 (LLM relevance 0.20, confirmed off-topic on inspection) and promoted page 82, recovering one genuine fact the baseline missed.

## Failure / Limitation

**Primary finding: reranking quality is bounded by chunking quality, and chunk-size adjustment does not straightforwardly fix this.**

The actual operative transparency requirements (Article 13's detailed obligations) were never retrieved intact by any configuration tested:

- **At 1000-char chunks:** the chunk containing Chapter IV's heading was cut off almost immediately after ("TRANSPARENCY OBLIGATIONS FOR PR...") — the reranker correctly identified this as the most relevant remaining option among weak candidates, but could only recover one intact sentence from it, not the actual transparency article text.
- **At 400-char chunks (isolated test, `InMemoryVectorStore`):** re-chunking did not recover the missing content. Instead, Chapter IV disappeared from the top-5 results entirely, while a different genuine Article (Article 8, on compliance requirements) surfaced instead. Similarity scores for the top matches improved (0.71 vs. 0.69), but the specific answer needed was still not retrieved.

**Conclusion:** smaller chunking traded one failure mode for a different one rather than resolving the underlying problem. This demonstrates that reranking and chunk-size tuning are not sufficient on their own — the root cause is that fixed-size, character-count-based splitting has no awareness of the document's actual legal structure (Articles, Sections), so it can sever a heading from its content regardless of the size chosen.

**A second, independent limitation was found via metadata filtering:** on a second test query ("Why should people trust AI systems?"), filtering to `source_type=EU_AI_Act` correctly excluded podcast content — but the two excluded podcast chunks were actually the *highest*-scoring, most relevant results (0.63+) for that conversationally-phrased question. Metadata filtering enforces a source preference, not a relevance guarantee, and can silently discard the best answer if the "authoritative source" assumption doesn't hold for a given query.

## What Would Actually Fix This (Stated Next Step, Not Implemented)

Structure-aware chunking — splitting on the document's own boundaries (e.g., at each `Article N` heading via regex) rather than by character count — would guarantee each Article remains a single, complete, intact chunk regardless of its length, eliminating the truncation problem observed here at its source rather than working around it after the fact.
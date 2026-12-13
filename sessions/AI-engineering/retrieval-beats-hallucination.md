# Retrieval Beats Hallucination

## 1. What is an AI Hallucination?

An AI hallucination occurs when a model generates information that is incorrect, fabricated, unsupported, or inconsistent with available facts.

### Types of hallucinations

- **Extrinsic hallucination:** The AI invents information not supported by the source material.
  - Example: Documentation says refunds are allowed within 7 days, but AI claims 30 days.

- **Intrinsic hallucination:** The AI produces an incorrect result while processing information or performing a task.
  - Example: Incorrectly counting letters in a word.

RAG helps ground factual answers, but does not automatically solve mechanical or reasoning errors.

## 2. Retrieval-Augmented Generation (RAG)

RAG = Retrieval + Augmentation + Generation.

- **Retrieval:** Find relevant information from trusted sources.
- **Augmentation:** Supply retrieved information as context to the AI.
- **Generation:** Generate an answer using the question and supplied context.

**Without RAG:** AI primarily relies on learned knowledge.

**With RAG:** AI can use relevant external information at runtime.

Benefits:
- Grounds answers in authoritative sources.
- Reduces unsupported claims.
- Supports citations and source references.
- Allows knowledge to be updated without retraining the model.

RAG reduces hallucinations but does not eliminate them.

## 3. Simple Retrieval Workflow — LLM.txt

The lesson introduces Firecrawl's `create-llmstxt-py` project.

Workflow:
1. Crawl authoritative documentation websites.
2. Extract and prepare website content.
3. Generate reference files.
4. Supply the files to an AI model or retrieval system.
5. Instruct the AI to answer using the provided context.

### Generated files

| File | Purpose |
|---|---|
| `llm.txt` | Short documentation briefing. |
| `llm-full.txt` | More detailed documentation content. |

### Required API keys
- Firecrawl API key.
- OpenAI API key.

This is a lightweight documentation preparation workflow, not a complete production RAG pipeline.

## 4. Full RAG Pipeline

A production RAG system typically contains these stages:

1. **Ingestion:** Collect documents from trusted sources.
2. **Chunking:** Split large documents into smaller meaningful sections.
3. **Indexing:** Prepare searchable representations and store them.
4. **Retrieval:** Find relevant sections for the user's question.
5. **Re-ranking:** Prioritize the most relevant retrieved results.
6. **Generation:** Give the retrieved context to the AI to generate an answer.
7. **Evaluation:** Measure retrieval and answer quality.
8. **Refresh:** Update the knowledge index when source information changes.

## 5. Important Terminology

| Term | Meaning |
|---|---|
| Chunking | Breaking large documents into smaller sections. |
| Embeddings | Numerical representations of text that capture semantic meaning. |
| Vector database | Stores and searches vector representations. |
| Retrieval | Finds relevant information from a knowledge source. |
| Re-ranking | Reorders retrieved results by relevance. |
| Evaluation | Tests retrieval and answer quality. |
| Observability | Monitors system performance, quality, errors and cost. |
| Abstention | AI declines to answer when reliable information is unavailable. |
| Guardrails | Controls that reduce unsafe or incorrect AI behavior. |

## 6. RAG Guardrails

- **Abstention:** Don't guess when reliable information is missing.
- **Schema validation:** Enforce expected response formats such as JSON.
- **Evaluation metrics:** Measure retrieval relevance and answer correctness.
- **Observability:** Monitor latency, failures, quality and cost.
- **Knowledge refresh:** Keep the indexed information up to date.

## 7. Staff+ Engineering Mindset

A dependable RAG system requires more than connecting a model to documents.

A Staff+ engineer must consider:
- Source authority and data quality.
- Document ingestion and indexing.
- Retrieval accuracy and relevance.
- Answer validation and citations.
- Missing-information handling.
- Security and access permissions.
- Monitoring, evaluation and knowledge refresh.

**Key Takeaway:** Don't expect AI to remember everything correctly. Retrieve trusted information, provide it as context, validate the answer and allow the system to abstain when evidence is insufficient.
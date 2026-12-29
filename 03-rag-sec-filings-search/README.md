# SEC Filings Search with RAG

**Python, OpenAI embeddings, FAISS, BM25, tiktoken** · October 2026

## Goal
Build a question-answering system over SEC filings (10-Ks and earnings call transcripts) for RLI Corp. (an insurer) and Peoples Bancorp (a bank), where every answer cites the exact passage it came from.

## How it works
1. Split filings into chunks and counted tokens with tiktoken.
2. Embedded each chunk and searched by cosine similarity, then with FAISS (exact and approximate).
3. Compared against BM25 keyword search.
4. Built an `answer()` function that retrieves the top chunks, answers only from them, and cites the chunk ID.
5. Added metadata filters (company, document type, period) to fix retrieval mistakes.

## Results

| Question | Plain RAG | With filters |
|---|---|---|
| Peoples Bancorp employees | 1,454 ✓ | 1,454 ✓ |
| RLI combined ratio, Q3 2026 | "Not found" ✗ (missed the Q3 call) | 86.2 ✓ |
| Peoples latest margin outlook | 4.00–4.20% ✗ (from the February 10-K, not the latest call) | 4.2–4.3% ✓ |
| Peoples latest acquisition | Capital Bancorp ✓ | Capital Bancorp ✓ |
| RLI catastrophe loss (10-K) | 99.6% chance under 2.8% of surplus ✓ | Misread a footnote ✗ |
| RLI net interest margin | Correctly refused (RLI is an insurer) ✓ | Correctly refused ✓ |

## What I learned
- **A confident wrong answer is more dangerous than "not found."** The margin answer looked fully sourced but came from the wrong quarter; only checking the citation's date caught it.
- **Filters fix retrieval, not reading.** On the catastrophe question, the right document was retrieved and the model still misread a nearby number.
- **Each search method misses different things.** Embeddings missed the name "Capital Bancorp," while keyword search missed meaning-based matches, so an analyst tool should combine both.

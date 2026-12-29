# AI & Machine Learning in Finance Projects

**Joshua Duran** · FIN 4317 (Machine Learning & AI in Finance), UTEP · Fall 2026 · Python, Langflow, OpenAI/OpenRouter APIs, scikit-learn, FAISS

Five projects that apply large language models and machine learning to real finance problems: trading, research, filings analysis, consumer complaints and credit risk. A theme runs through all of them: AI is useful, but it makes mistakes that look convincing, so every system needs checks it can't talk its way past.

| # | Project | What I built | Key result |
|---|---|---|---|
| 1 | [AI Trading Assistant](01-ai-trading-assistant-langflow/) | Multi-agent Langflow system that turns client requests into NVDA paper trades under house rules, with a code-based order check | Followed all 4 test cases, including capping an $8,000 request at $5,000 and refusing a short sale |
| 2 | [RAG Research Assistant](02-rag-research-assistant-0dte/) | Agent that combines a finance-paper database with live news search to write a report on 0DTE options | Plain model's 3 citations were all fabricated; the RAG agent's could all be checked |
| 3 | [SEC Filings Search (RAG)](03-rag-sec-filings-search/) | Retrieval system over 10-Ks and earnings calls with embeddings, FAISS, BM25 and metadata filters | Filters fixed 2 of 2 retrieval failures, including a confident answer from the wrong quarter |
| 4 | [Complaint Relief Prediction](04-cfpb-complaint-relief-model/) | Text-embedding models predicting which CFPB complaints get relief | Best models reached AUC 0.77 vs. 0.57 for a zero-shot LLM |
| 5 | [Credit Signal Screener](05-muni-credit-signal-screener/) | Pipeline that generates municipal credit warning signals and has an AI panel judge them, with planted bad signals | The AI panel caught 0 of 4 planted defects |

**Skills used:** prompt design, multi-agent workflows, retrieval-augmented generation (RAG), embeddings, vector search (FAISS), keyword search (BM25), classification models, model evaluation (AUC, hit rate), LLM-as-judge testing.

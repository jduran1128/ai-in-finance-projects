# RAG Research Assistant: 0DTE Options

**Langflow, OpenRouter (gpt-4o-mini), finance-paper database, live news search** · November 2026

## Goal
Build an AI research assistant that writes a four-section report on zero-days-to-expiration (0DTE) options, combining published research with this week's news, and test whether retrieval makes it more trustworthy than a plain AI model.

## How it works
- **Paper Search** retrieves abstracts from a database of published finance papers.
- **Financial News Search** (a tool the agent can call) pulls recent articles.
- **Research Brief** and **Research Assistant** (which I built) combine both into a structured report that keeps papers and news separate.

## Results
- **Retrieval found the real 0DTE research,** including Chong and Todorov's 2026 *Journal of Finance* paper, which an AI trained on older data wouldn't know.
- **The plain model fabricated sources.** Asked the same question with no retrieval, it cited three papers. I checked each one, and none of them exist.
- **RAG reduced errors but didn't remove them.** When my agent got only paper titles instead of abstracts, it invented what the papers said. In another run it reversed Chong and Todorov's finding, saying arbitrage exists when the paper found none. Both errors could be caught because every claim pointed to a real source.
- **Search wording matters by source.** "0DTE options" worked well for news (most results relevant); the spelled-out "zero-days-to-expiration" worked for papers but returned mostly junk from news sites.

## What I learned
Retrieval makes AI research checkable, not automatically correct. The value is that every claim can be traced back to a source and verified.

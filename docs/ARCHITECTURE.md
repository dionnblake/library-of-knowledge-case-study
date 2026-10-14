# Library of Knowledge: architecture

Node.js drives extraction, indexing and a loopback browser interface. SQLite FTS5 supplies lexical candidates, followed by term, phrase and context ranking. Model synthesis is a separate stage with citation checks and a search-only fallback. The MCP evidence boundary returns bounded excerpts; explicit reviewed export is separate from retrieval.

- Lexical retrieval keeps the baseline local, inspectable and inexpensive; it can miss paraphrases. Vector and hybrid experimentation must be evaluated separately and is not the demonstrated default.
- Citations retain source and page or section provenance. TXT and EPUB locations are synthetic, so the interface must not imply physical PDF pages.
- Retrieval supplies evidence, while human review controls promotion and export. This adds friction but avoids treating an answer as permission to write a note or act.

This diagram is a conceptual architecture visual, not a runtime screenshot.

```mermaid
flowchart LR
 S[Original sample documents] --> X[Extraction and provenance]
 X --> F[SQLite FTS5]
 F --> R[Lexical ranking]
 R --> P[Cited passages]
 P --> M[Separate local synthesis]
 M --> C[Citation and review signals]
 M -->|unavailable| O[Search-only evidence]
 R -->|no evidence| A[Abstention]
 C --> H[Human review]
```

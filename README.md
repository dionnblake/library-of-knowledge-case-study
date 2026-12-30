# Library of Knowledge

**Private document search and evidence retrieval.**

![Library of Knowledge: Search and Citations screen](assets/search-citations.png)

*Actual app screen. Search and Citations over a local library of 7,535 books and 2,460,680 passages, with page-level citation provenance.*

[![Library of Knowledge: animated visual walkthrough](assets/demo.gif)](docs/WALKTHROUGH.md)

*15-second looping slideshow of the existing public images. Original synthetic documents | Recorded retrieval reports | Not an app UI recording.*

Researchers need to find the passage behind an answer, especially when a model is unavailable or the available evidence does not answer the question. This local system organizes document ingestion, lexical retrieval, source provenance and explicit review. The implementation and private document corpus remain private.

![Library of Knowledge: library overview](assets/library-overview.png)

*Locally rendered genuine output report; this is not an application UI screenshot. Read its scope and limitations below.*

**Status:** Isolated local demonstration; private implementation.

[Walkthrough](docs/WALKTHROUGH.md) · [Technical explanation](docs/ARCHITECTURE.md) · [Validation scope](docs/EVIDENCE.md)

## From input to output

In the isolated demonstration, two original synthetic guides are indexed into a separate SQLite database. A question about an expired password-reset link retrieves the matching guide and its synthetic page reference. A deliberately unavailable model transport leaves the result in search-only mode; an unrelated query returns an explicit insufficient-evidence response.

## My contribution

I defined the local research workflow, source-retention requirements, citation presentation and human-review boundaries. I directed AI-assisted implementation, reviewed decisions and used agent-run tests and evidence to assess behavior. These checks were performed with agent assistance; I do not claim manual authorship of every line.

## Architecture and decisions

Node.js drives extraction, indexing and a loopback browser interface. SQLite FTS5 supplies lexical candidates, followed by term, phrase and context ranking. Model synthesis is a separate stage with citation checks and a search-only fallback. The MCP evidence boundary returns bounded excerpts; explicit reviewed export is separate from retrieval.

- Lexical retrieval keeps the baseline local, inspectable and inexpensive; it can miss paraphrases. Vector and hybrid experimentation must be evaluated separately and is not the demonstrated default.
- Citations retain source and page or section provenance. TXT and EPUB locations are synthetic, so the interface must not imply physical PDF pages.
- Retrieval supplies evidence, while human review controls promotion and export. This adds friction but avoids treating an answer as permission to write a note or act.

## Validation

Fresh isolated execution used source commit 9fe814d8beb030a30b237574af9f2339bda73aee. Both original TXT inputs were indexed, the relevant passage was retrieved, unavailable synthesis produced search-only output, and the unrelated query abstained. The model transport was deliberately disabled. This establishes the illustrated local retrieval and fallback behavior, not model answer quality, corpus-wide accuracy or production readiness.

## Failure and human review

Weak evidence remains unresolved. Unavailable synthesis preserves cited search results. Extraction failures and source-health limitations belong in review queues rather than disappearing from accounting. The demonstration opened no production database and wrote no Obsidian note. Human quality decisions remain human decisions.

## Limitations

The small synthetic sample is not a benchmark for a private library. No private-corpus performance figure is presented. Semantic answer support, OCR coverage, model latency and private-source recovery are outside this demonstration. A valid citation marker alone does not prove a model claim is true.

## Inspect or run

Inspect the walkthrough and captured JSON below. The private application cannot be installed from this case-study repository. The original sample documents are included so the input and returned passage can be compared directly.

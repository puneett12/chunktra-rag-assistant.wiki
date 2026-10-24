<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Chunktra</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Enterprise RAG Document Assistant</strong><span class="Apple-converted-space"> </span>— ask a question about your own documents, get an answer with the exact clause quoted and a pointer to the page it came from. Runs entirely on a laptop, at zero cost.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">How it works</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">A plain-language walkthrough of what this system does and why it's built this way. The<span class="Apple-converted-space"> </span><a href="https://github.com/puneett12/chunktra-rag-assistant">README</a><span class="Apple-converted-space"> </span>covers what it is; this page covers how.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The core idea</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Ask a language model<span class="Apple-converted-space"> </span><em>"what's our notice period with ABC Company?"</em><span class="Apple-converted-space"> </span>and it will answer confidently. It has never seen your contract, but it read a great many contracts during training, most of which say 30, 60 or 90 days. So it guesses, fluently.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The obvious fix — paste the contract into the chat and then ask — genuinely works. It stops working at four hundred contracts, because you can't paste them all, and because you no longer know which one to paste.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">So you need a middle step:<span class="Apple-converted-space"> </span><strong>find the handful of paragraphs that matter, and show the model only those.</strong></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">That's all RAG is. Retrieval-Augmented Generation:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>Retrieval</strong><span class="Apple-converted-space"> </span>— find the relevant passages</li><li><strong>Augmented</strong><span class="Apple-converted-space"> </span>— attach them to the question</li><li><strong>Generation</strong><span class="Apple-converted-space"> </span>— let the model write an answer from them</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The model stops being the thing that<span class="Apple-converted-space"> </span><em>knows</em><span class="Apple-converted-space"> </span>and becomes the thing that<span class="Apple-converted-space"> </span><em>reads and explains</em>. The documents are the source of truth.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Think of it as an open-book exam. Closed-book tests memory, and memory is where things get invented. Open-book, with someone handing you the right page, is a far easier test to pass — and if the answer isn't on the page, you can say so instead of guessing. That last part matters more than it sounds: it's the difference between a toy and something a business would install.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The journey of a document</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">This runs offline, whenever documents change. Nothing here happens while a user is waiting, which is why it's allowed to be slow.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">1. Parse</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">PDFs, Word files and HTML get turned into plain text, keeping track of which page each piece came from. Those page offsets are what make a citation able to say "page 14" later.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Scanned documents are images of text, not text, so they extract as empty. OCR handles that; it arrives in Phase 3.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">2. Chunk</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Documents get split into retrievable pieces. This is the highest-leverage decision in the entire pipeline, and the one most tutorials get wrong.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The naive approach cuts every 1,000 characters. That severs clauses in half, and retrieval never recovers — half a termination clause retrieved perfectly is still a wrong answer. Instead,<span class="Apple-converted-space"> </span><code>app/ingestion/chunk.py</code><span class="Apple-converted-space"> </span>splits on structure first (paragraph breaks, numbered clause headings like<span class="Apple-converted-space"> </span><code>12.3</code>), then packs those units up to a size budget with overlap between neighbours so a boundary doesn't lose context.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Each chunk carries metadata: which document, which page, which section, and an<span class="Apple-converted-space"> </span><code>access_tags</code><span class="Apple-converted-space"> </span>field for permissions.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">3. Embed</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Each chunk is converted into an<span class="Apple-converted-space"> </span><strong>embedding</strong><span class="Apple-converted-space"> </span>— a list of ~384 numbers representing its meaning. Passages about similar things land near each other in that space, even when they share no words. "Ninety days written notice" and "termination notice period" end up close together.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">This is what makes semantic search possible, and it's also why embeddings are bad at clause numbers: "12.3" has no meaning to compress, so it lands in roughly the same place as "12.5".</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">4. Index</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Two indexes get written to disk:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>Chroma</strong><span class="Apple-converted-space"> </span>holds the vectors plus metadata</li><li><strong>BM25</strong><span class="Apple-converted-space"> </span>holds a tokenised keyword index</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Both are plain files. No database server to run.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The journey of a question</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">This has a time budget — target under three seconds.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">1. Permission filter</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Applied<span class="Apple-converted-space"> </span><em>before</em><span class="Apple-converted-space"> </span>retrieval, not after. Filtering once the model has already read a passage is a leak, not a filter. (Stubbed until Phase 4, but the field exists on every chunk from day one so enabling it is a filter change rather than a full re-index.)</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">2. Two searches, in parallel</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Vector search</strong><span class="Apple-converted-space"> </span>finds passages by meaning. Your question becomes an embedding and the system returns the nearest chunks.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>BM25</strong><span class="Apple-converted-space"> </span>finds passages by keyword — but intelligently. It encodes three ideas: more occurrences means more relevant with diminishing returns; rare words count more than common ones; a short document that matches beats a long one that matches.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">They're both here because<span class="Apple-converted-space"> </span><strong>they fail in opposite directions</strong>:</p>
Query | Vector search | BM25
-- | -- | --
"what is the notice period?" | finds it — meaning matches | fails — no shared words
"what does clause 12.3 say?" | fails — numbers have no meaning | finds it instantly
"Halcyon" / "$2,000,000" | weak | exact

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Other pages</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>Evaluation</strong><span class="Apple-converted-space"> </span>— methodology and results (Phase 2)</li><li><strong>Permissions</strong><span class="Apple-converted-space"> </span>— the access model (Phase 4)</li><li><strong>Agent workflows</strong><span class="Apple-converted-space"> </span>— tool definitions and approval policy (Phase 5)</li></ul># Chunktra

**Enterprise RAG Document Assistant** — ask a question about your own documents,
get an answer with the exact clause quoted and a pointer to the page it came
from. Runs entirely on a laptop, at zero cost.

---

## How it works

A plain-language walkthrough of what this system does and why it's built this
way. The [[README](https://github.com/puneett12/chunktra-rag-assistant)](https://github.com/puneett12/chunktra-rag-assistant) covers
what it is; this page covers how.

---

## The core idea

Ask a language model *"what's our notice period with ABC Company?"* and it will
answer confidently. It has never seen your contract, but it read a great many
contracts during training, most of which say 30, 60 or 90 days. So it guesses,
fluently.

The obvious fix — paste the contract into the chat and then ask — genuinely
works. It stops working at four hundred contracts, because you can't paste them
all, and because you no longer know which one to paste.

So you need a middle step: **find the handful of paragraphs that matter, and
show the model only those.**

That's all RAG is. Retrieval-Augmented Generation:

- **Retrieval** — find the relevant passages
- **Augmented** — attach them to the question
- **Generation** — let the model write an answer from them

The model stops being the thing that *knows* and becomes the thing that *reads
and explains*. The documents are the source of truth.

Think of it as an open-book exam. Closed-book tests memory, and memory is where
things get invented. Open-book, with someone handing you the right page, is a
far easier test to pass — and if the answer isn't on the page, you can say so
instead of guessing. That last part matters more than it sounds: it's the
difference between a toy and something a business would install.

---

## The journey of a document

This runs offline, whenever documents change. Nothing here happens while a user
is waiting, which is why it's allowed to be slow.

### 1. Parse

PDFs, Word files and HTML get turned into plain text, keeping track of which
page each piece came from. Those page offsets are what make a citation able to
say "page 14" later.

Scanned documents are images of text, not text, so they extract as empty. OCR
handles that; it arrives in Phase 3.

### 2. Chunk

Documents get split into retrievable pieces. This is the highest-leverage
decision in the entire pipeline, and the one most tutorials get wrong.

The naive approach cuts every 1,000 characters. That severs clauses in half, and
retrieval never recovers — half a termination clause retrieved perfectly is
still a wrong answer. Instead, `app/ingestion/chunk.py` splits on structure
first (paragraph breaks, numbered clause headings like `12.3`), then packs those
units up to a size budget with overlap between neighbours so a boundary doesn't
lose context.

Each chunk carries metadata: which document, which page, which section, and an
`access_tags` field for permissions.

### 3. Embed

Each chunk is converted into an **embedding** — a list of ~384 numbers
representing its meaning. Passages about similar things land near each other in
that space, even when they share no words. "Ninety days written notice" and
"termination notice period" end up close together.

This is what makes semantic search possible, and it's also why embeddings are
bad at clause numbers: "12.3" has no meaning to compress, so it lands in roughly
the same place as "12.5".

### 4. Index

Two indexes get written to disk:

- **Chroma** holds the vectors plus metadata
- **BM25** holds a tokenised keyword index

Both are plain files. No database server to run.

---

## The journey of a question

This has a time budget — target under three seconds.

### 1. Permission filter

Applied *before* retrieval, not after. Filtering once the model has already read
a passage is a leak, not a filter. (Stubbed until Phase 4, but the field exists
on every chunk from day one so enabling it is a filter change rather than a full
re-index.)

### 2. Two searches, in parallel

**Vector search** finds passages by meaning. Your question becomes an embedding
and the system returns the nearest chunks.

**BM25** finds passages by keyword — but intelligently. It encodes three ideas:
more occurrences means more relevant with diminishing returns; rare words count
more than common ones; a short document that matches beats a long one that
matches.

They're both here because **they fail in opposite directions**:

| Query | Vector search | BM25 |
|---|---|---|
| "what is the notice period?" | finds it — meaning matches | fails — no shared words |
| "what does clause 12.3 say?" | fails — numbers have no meaning | finds it instantly |
| "Halcyon" / "$2,000,000" | weak | exact |

Names, figures, clause references, acronyms, product codes — these are where
embeddings blur and keywords are precise. Running both costs 50ms and covers
both failure modes.

### 3. Rank fusion

The two searches return two ranked lists, and they have to be merged. You can't
average their scores — a cosine similarity and a BM25 score aren't on the same
scale, so averaging them is meaningless arithmetic.

**Reciprocal Rank Fusion** merges by *position* instead. Each result scores
`1 / (60 + rank)` in each list, and the scores add. A chunk that both searches
rank highly rises to the top; a chunk only one search found still gets a fair
shot. Ranks are comparable across systems in a way raw scores never are.

### 4. Rerank

Fusion leaves ~30 candidates. A **cross-encoder** then reads each candidate
*together with* the question and scores how well it actually answers it.

This is slower than embedding search, which is exactly why it runs second: the
fast search narrows thousands of chunks to thirty, then the slow, accurate model
picks the best five. In practice this is usually the single biggest accuracy
gain in the whole pipeline.

### 5. Grounded generation

The top chunks are assembled into a numbered prompt with explicit instructions:
answer only from these sources, cite the number after every claim, and if the
sources don't contain the answer, say exactly that.

That refusal path is a feature, not a fallback. An assistant that says "the
documents don't cover this" is worth more than one that guesses well 80% of the
time, because you can't tell which 80%.

---

## The agent layer

Phase 5. Where retrieval answers questions, the agent completes work.

It takes a goal rather than a question, plans a sequence of steps, calls the
same query pipeline for facts, acts on tools, observes the result, and loops.

The important design rule is how actions are classified:

- **Reversible** (create a ticket, set a reminder) — execute freely
- **Consequential** (send an email, update a record) — hold for human approval
- **Irreversible** — a person performs it, not the agent

Getting that classification right matters more than how clever the planner is.
It's the entire safety argument for letting software act at all.

---

## Why these choices

**Why local models?** The project runs at zero cost, which means no API keys to
leak, no per-query bill, and no document leaving the machine. For a system whose
whole purpose is reading confidential contracts, that last point isn't just
about money.

**Why hybrid instead of just vectors?** Because the first time someone searches
for a clause number and gets nothing, the system loses their trust permanently.

**Why measure before optimising?** Phase 2 builds a labelled evaluation set
before Phase 3 touches retrieval. Without it, every "improvement" is a guess,
and you can't tell a fix from a regression.

**Why an approval gate?** Because an agent that sends an email you didn't
approve only has to be wrong once.

---

## Tools and languages

### Languages

| Language | Used for |
|---|---|
| **Python 3.11+** | The entire application — ingestion, retrieval, generation, API, agent |
| **SQL** | Schema and queries for users, roles, agent runs and the audit log (Phase 4) |
| **Markdown / YAML** | Documentation and the evaluation question set |

No JavaScript yet. The interface is built in Streamlit, which renders from
Python. A React front end is an option in Phase 7 if the UI needs to go beyond
what Streamlit does comfortably.

### Core libraries

| Layer | Tool | Why this one |
|---|---|---|
| API | **FastAPI** + Uvicorn | Async, typed request models, generates its own interactive docs at `/docs` |
| Parsing | **PyMuPDF**, python-docx, BeautifulSoup | PyMuPDF keeps page offsets, which is what makes a citation able to name a page |
| OCR *(Phase 3)* | **Tesseract** + pdf2image | Free, local, and the only way scanned contracts become searchable |
| Embeddings | **sentence-transformers** (`bge-small-en-v1.5`) | Runs locally, 384 dimensions, strong quality for its size |
| Vector store | **ChromaDB** | A file on disk — no server to run, and metadata filtering is built in |
| Keyword search | **rank-bm25** | The keyword half of hybrid retrieval; small, dependency-light |
| Reranking | **bge-reranker-base** (cross-encoder) | The largest single accuracy gain, and still free and local |
| Generation | **Ollama** running `qwen2.5:7b-instruct` | No API key, no per-query cost, and no document leaves the machine |
| Database *(Phase 4)* | **PostgreSQL** + SQLAlchemy | Relational data the vector store isn't for: identity, roles, audit trail |
| Interface | **Streamlit** | Fastest path from Python to a usable UI; the deliverable is the retrieval, not the CSS |
| Evaluation | **pytest**, custom harness | Regression tests plus Recall@k and MRR against a labelled question set |
| Packaging | **Docker**, GitHub Actions | One-command startup for reviewers; tests on every push |

### Development

Git and GitHub for version control, `make` for task running, and a Python
virtual environment for isolation. Developed on macOS (Apple Silicon); the
stack is platform-independent.

### A note on cost

Every tool above is free and open source, and the three models run on the
developer's own hardware. Total spend on the project is zero. That constraint
shaped real decisions — local embeddings over a hosted API, Ollama over a
commercial model — and for a system whose purpose is reading confidential
documents, keeping everything on one machine is a feature rather than a
compromise.

---

## Project ownership

**Puneet Tulsiani** — product owner and sole developer.
MS Computer Science, Pace University (Seidenberg School).
New York, NY.

- GitHub: [[@puneett12](https://github.com/puneett12)](https://github.com/puneett12)
- LinkedIn: [[linkedin.com/in/puneettulsiani](https://linkedin.com/in/puneettulsiani)](https://linkedin.com/in/puneettulsiani)

As product owner, responsible for scope, prioritisation and the decisions
recorded on this page — what gets built in which phase, which trade-offs are
accepted, and what is deliberately left out. The phase plan in the
[[README](https://github.com/puneett12/chunktra-rag-assistant)](https://github.com/puneett12/chunktra-rag-assistant) is the roadmap;
the "Why these choices" section above is the decision log.

Questions, suggestions and bug reports are welcome via GitHub Issues.

---

## Glossary

| Term | Meaning |
|---|---|
| **RAG** | Retrieval-Augmented Generation — retrieve passages, then answer from them |
| **Chunk** | A retrievable piece of a document, typically a few paragraphs |
| **Embedding** | A list of numbers representing a passage's meaning |
| **Vector search** | Finding passages whose embeddings are nearest the question's |
| **BM25** | A keyword ranking function; the default in Elasticsearch and Lucene |
| **RRF** | Reciprocal Rank Fusion — merging ranked lists by position, not score |
| **Cross-encoder** | A model that scores a question and passage together; slow but accurate |
| **Grounding** | Constraining the model to answer only from supplied sources |
| **Recall@k** | Fraction of questions where the right passage appears in the top k |
| **MRR** | Mean Reciprocal Rank — how high up the right answer typically lands |

---

## Other pages

- **Evaluation** — methodology and results (Phase 2)
- **Permissions** — the access model (Phase 4)
- **Agent workflows** — tool definitions and approval policy (Phase 5)
# PA text-quality pilot — local-only

Status: The bounded text-quality gate passed for the reviewed twelve-page sample; human visual sign-off remains absent for five AI-flagged pages. The subsequent bounded Pennsylvania chunking/retrieval pilot completed its human-reviewed lexical evaluation. The retrieval pilot is not approved for production indexing, embeddings, hosted retrieval, or answer generation.

The sections below retain the dated evidence and limitations from the original
text-quality work. The current status is stated here so historical open-gate
language is not mistaken for the final bounded-sample result.

## Approved boundary

Use only the three originals from the [saved PA pilot](representative-pa-pilot.md):
`pa-certificate-2025`, `pa-amendments-2025`, and
`pa-empire-plan-report-2026`. No new download or document substitution.

Select at most four physical PDF pages per document, at most twelve total.
The original content-targeted local-selection proposal was amended by explicit
approval of an automatic sample. Select four evenly spaced physical pages,
including the first and last: `1 + round(i * (page_count - 1) / 3)` for
`i = 0, 1, 2, 3`. This is exploratory; it does not establish coverage of tables,
footnotes, exclusions, or other content types. Exact selections were recorded
before extraction; printed footer labels are not physical PDF page numbers.

The unchanged [extraction worker and saver](../text-extraction.md) retain their
existing default limits. Make one selected-page batch attempt per document.
Stop at the first extraction/storage failure, record unattempted documents,
and do not retry, relax limits, or substitute another parser automatically.

The visual comparison is performed by a local human reviewer. No policy text,
page images, or PDF copies may be returned through model-facing tools or
uploaded to chat. Only metadata, counts, page numbers, and issue categories
are returned. Assistant-led visual review would need separate transmission
approval. Local processing approval does not establish publisher licensing,
redistribution rights, current benefit applicability, or complete coverage.

## Readiness and preparation

The latest committed storage change (`43bbe29`) translates an existing regular
`derived` file into a clear ValueError. A new characterization test passed on
that implementation: the blocking file, originals, receipts, and filesystem
inventory remain unchanged. No production edit was needed. Ten storage tests,
193 full-suite methods (192 passed, one existing skip), and the separate local
TLS test passed. Narrow independent review passed with no findings and
independently reran all ten storage tests. Review covered the production change
at `43bbe29f477e97f04b4613ad54c31226c24faa14` and the new unstaged test.
The reviewed production code and test remained unchanged when preparation
resumed; the storage-readiness gate is complete.

Three byte-identical `.pdf` viewing copies were published outside Git and
read back against verified saved bytes. Original files and receipt bytes were
unchanged. The historical inspected page counts are 165, 16, and 12; these are
not new rendering or text-quality findings.

Local working directory:

```text
C:\Users\steve\Documents\PayerPolicyLibrary\pilot-pa\text-quality-pilot-20261108
```

`pdfs/` holds the viewing copies. `approval.json` records the initial scope;
`automatic-sample-approval.json` records the sampling amendment. The original
empty selection is preserved as `selection-initial.json`; `selection.json`
and `selection-selected.json` record the actual pages, limits, and extraction
IDs. `reports/` contains start/result records, and `run-summary.json` reconciles
all attempts. `page-text/` contains exact UTF-8 viewing copies; versioned
extraction JSON remains in the library's separate `derived/` tree.
`quality-review.json` has twelve rows, all still marked `not_reviewed`.

## Execution evidence — November 8, 2026

- Certificate: physical pages **1, 56, 110, 165**.
- Amendments: physical pages **1, 6, 11, 16**.
- 2026 report: physical pages **1, 5, 8, 12**.
- Three documents attempted once; three succeeded; twelve pages extracted.
  No failure, unattempted document, retry, download, or relaxed limit.
- Separate disk readback verified selected-page identities, source fingerprints,
  artifact schemas, and byte-exact page-text copies. Originals, receipts, and
  PDF viewing copies remained consistent with the saved pilot evidence.
- Policy text and page images were not returned to the model.

## Remaining human-review limitation

Human visual sign-off remains absent for five AI-flagged pages:

- certificate physical pages 1 and 165;
- amendments physical pages 1 and 6;
- Empire Plan report physical page 1.

The bounded text-quality gate nevertheless passed for this reviewed sample using
separate corrected-derived artifacts and local-AI comparison. Local-AI review is
not a substitute for human visual sign-off, and the remaining limitation must
stay explicit.

The later bounded chunking/retrieval pilot is documented separately and was
completed only as an exploratory lexical evaluation. It does not establish
document-wide coverage or production retrieval quality.

## Spacing investigation and follow-up checks — November 14, 2026

A reported word-spacing defect remains open. A synthetic-only reproduction
using the restored Python 3.11.16 / pypdf 6.19.0 environment demonstrated that
plain extraction can insert spaces for numeric text-position adjustments.
Independent execution verified all 24 synthetic fixtures: nine deliberately
triggered an inserted space and 15 remained unchanged. This mechanism also
occurred with a non-target-letter control; it does not justify a blanket
letter-space replacement. Synthetic evidence alone does not establish the
cause in the real policy PDF. No production correction was applied.

The local `synthetic-y-spacing-20261114T152910Z/` directory contains the
standalone reproducer, synthetic PDFs, results, and verification notes.

A metadata-only audit independently rechecked all twelve existing page-text
copies against their saved extraction JSON and compared declared source
fingerprints with receipt metadata. All twelve were nonempty; no replacement
characters or unexpected control characters were counted. The audit found
63 capital-Y/space/lowercase candidates, not 63 confirmed errors. Twenty
inputs remained hash-identical. No PDF was parsed or rendered by this audit.
The report is `saved-text-quality-audit-20261114T154643721758Z.json` in the
local pilot directory.

The twelve local human-review rows still read `not_reviewed`; a request for
page-by-page verdicts received no answer. Automated byte agreement and
character counts cannot establish semantic accuracy or visual fidelity.
The sample exposes a specific extraction-quality concern and does not yet
clear the quality gate for a chunking experiment.

### Real-page causal diagnosis completed

A separately authorized diagnostic inspected only amendments physical page
1. The baseline extraction exactly matched the saved raw text. Both reported
spaces were traced to pypdf's numeric text-position adjustment inference:
zero-based output-space offsets 287 and 418, adjustment +126, effective space
width 129, insertion threshold 122.55. The two mapped operations were
unambiguous and involved no nested forms.

A fresh in-memory diagnostic pass neutralized only those two adjustments.
The result differed solely by removing the two reported spaces. Neither
modified PDF bytes nor corrected page text was saved. This confirms the
cause for these two examples and this pinned runtime, not every spacing
candidate or the visual correctness of the entire sample.

The diagnostic used the existing Windows Job helper with a 256 MiB cap,
a 30-second wait and one active process; synthetic preflight passed before
the real-page run. Both children exited successfully, and cleanup confirmed
zero active processes and closed handles. This is resource/lifecycle
containment, not a security sandbox. The diagnostic used PdfReader's default
non-strict mode, unlike the production worker's strict mode; its baseline
nevertheless matched the saved production extraction byte-for-byte.

Metadata, script snapshots and preservation manifests are stored locally in
`real-page-spacing-diagnostic-20261114T154705987304Z/`. Parent readback verified
the recorded artifact/tool hashes and all 78 pre-existing library files'
bytes, sizes and modification times. No production correction was applied.
The remaining gate is the local human page-by-page review, after which a
separately approved correction can retain raw evidence and explicit provenance.

### Local AI visual comparison — November 17, 2026

The user authorized a local-only visual comparison. A fresh synthetic
calibration passed: the clean control returned `pass` for all seven categories,
and the deliberately corrupted control returned `issue` for all seven. The
review used Ollama at `127.0.0.1` with local model
`qwen3-vl:4b-instruct`; cloud model entries were excluded. This is an AI
comparison, not human sign-off.

All twelve approved pages were rendered and compared against their saved text.
The renderer's bounded child processes exited and cleaned up for every page;
per-page image/text/source hashes and the 169 pre-existing library files were
verified. Seven pages were classified `usable`; five were classified
`usable_with_caveats`, all because of word-spacing findings. The flagged pages
were certificate pages 1 and 165, amendments pages 1 and 6, and report page 1.
No omissions, reading-order, negation, quantity, footnote, or table-relationship
issues were returned, and no page was marked uncertain by this run.

The detailed AI responses, rendered images, prompts, model metadata and
verification artifacts remain outside Git in
`local-visual-review-20261117T015958080740Z/`. The historical human checklist
was not overwritten and remains pending; the AI result cannot certify
visual accuracy, clinical correctness, licensing, current applicability, or
document-wide coverage. Because the sample exposes spacing defects, the gate
still does not approve a chunking experiment or a production correction.

### Repository correction mechanism - November 17, 2026

The separately authorized narrow correction is implemented as the explicit
[corrected derived view](../text-extraction.md#explicit-corrected-derived-view).
Raw extraction and original storage remain unchanged. Each reviewed change
requires source identity/hash, a unique raw span, TJ operation/item coordinates
and an isolated parser counterfactual proving exactly one space deletion.
The mechanism initially targeted the confirmed +126 boundary; it now records
and verifies each reviewed numeric TJ adjustment, without copying policy text
into Git.

This repository implementation did not open or alter external pilot files,
apply a real-source manifest, or save corrected pilot text. Real source hashes
and operation indexes must be supplied from the locally reviewed evidence.
Existing visual-review limitations and the chunking gate remain in effect.

### Flagged-page gate follow-up — November 18, 2026

The four remaining AI-flagged pages were rechecked against the saved raw
extraction and diagnosed locally with pypdf 6.19.0. The prior local-AI review
classified all four as readable `usable_with_caveats` pages because of word
spacing; this remains local-AI comparison, not human sign-off.

- Certificate physical page 1: two TJ-inferred spaces were mapped at raw output
  offsets 274 and 381, both adjustment `+126`, with operation indexes 59 and
  1418. Isolated counterfactual extraction removed exactly those two spaces and
  no other characters. A separate corrected derived artifact was created at
  `corrected-derived-20261118Tcertificate-page-001`; raw extraction and PDF
  bytes were not overwritten.
- Certificate physical page 165: four TJ-inferred candidates were mapped, but
  nested/external content was present, so the existing correction mechanism
  rejected the counterfactual and no correction was created.
- Amendments physical page 6: three TJ-inferred candidates were mapped, but
  nested/external content was present; no correction was created.
- Empire Plan report physical page 1: two TJ-inferred candidates were mapped,
  but nested/external content was present; no correction was created.


### Final text-quality gate closeout — November 18, 2026

The correction mechanism was extended to require and record each diagnosed TJ
adjustment rather than assuming `+126`, and to permit unrelated root-page `Do`
form invocations when the reviewed target remains an unambiguous root-stream
TJ item. Exact counterfactual extraction was then rerun for all four flagged
pages:

- Certificate physical page 1: 2 corrections.
- Certificate physical page 165: 4 corrections.
- Amendments physical page 6: 3 corrections.
- Empire Plan report physical page 1: 2 corrections.

All eleven isolated counterfactual corrections produced the required exact
single-deletion result. A fresh local-AI comparison of the rendered pages
against the corrected derived text classified all four pages `usable`; every
applicable check passed, including word spacing. The comparison used the
existing local Ollama model and is not human sign-off.

The final report is outside Git at
`flagged-page-gate-20261118-final.json`. The bounded text-quality gate is now
**passed for this reviewed sample**. The bounded chunking/retrieval pilot then
completed its implementation, human query review, and bounded lexical
evaluation; its results and limitations are recorded in the reconciled status
section below. Document-wide production indexing and a full RAG rollout remain
out of scope and unapproved.

## Reconciled bounded retrieval pilot status — December 10, 2026

The approved pilot remained limited to the three documents and twelve physical
pages described above. It completed implementation, human query review, and a
bounded deterministic lexical evaluation. The human-reviewed evaluation
reported:

- Recall@1: **0.4**
- Recall@3: **1.0**
- Citation accuracy: **0.4**
- No-evidence accuracy: **0.0**

The lexical baseline usually found the expected chunk in the top three but
ranked it first for only four of ten answerable queries. It returned unsupported
hits for both deliberate no-evidence queries. These are exploratory pilot
findings, not production thresholds. The query set, chunk artifact, and
human-reviewed evaluation report remain external derived artifacts with their
hashes recorded in `docs/data/pa-pilot-query-set-summary.json`.

Keep detailed policy text and review artifacts outside Git. Repository reporting
uses metadata, page references, and issue categories without copying policy
text. No OCR, embeddings, hosted retrieval, answer generation, production UI,
new dependencies, or document-wide indexing are included in this pilot.

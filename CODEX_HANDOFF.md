# Codex handoff: Research Notes and Research Paths

## Current homepage revision — 2026-12-14

The publication source now contains 29 author-verified records. Six new records
cover SURE, MotionCore, GenTA, Counterfactual Velocity Steering, Dreaming in
Flow / BiSe, and TelePhysica. Their canonical paper pages and citation exports
are generated from `data/publications.json`.

The homepage and Research hub revision is now in the tracked public source after
the author's explicit request to replace the old homepage lists. The selected
cards are grouped as Physical AI, World Models & Embodied Interaction, and Video
Diffusion Post-Training & Unified Multimodal Models. Embodied Brains remains in
the full catalog and existing Research Path membership but is absent from the
selected homepage cards.

Six new English Research Notes are held in `.review/research-notes.json` with
`ready_for_review` status. They are linked in the preview paper pages and
selected cards only. They must be checked for scientific interpretation, author
voice, evidence locators, and responsive presentation before any promotion.

The generator now emits selected-area ItemList JSON-LD with stable homepage
anchors, breadcrumb entities for collection and Research pages, explicit paper-page
relations, concise search descriptions, and area relationships in generated
publication records. Selected cards link to the related Research Paths when a
public path explains the paper. The six new Notes remain review-only and are excluded from the public
build, sitemap, feeds, `llms*`, and IndexNow payload until article-by-article
approval.

## External retrieval audit — 2026-12-14

Three independent retrieval audits covered English and Chinese exact-title
queries, topic queries for world models, physical AI, video diffusion
post-training, visual preference optimization, reward modeling, unified
multimodal models, motion generation, and virtual human synthesis, together
with metadata, JSON-LD, sitemap, robots, feed, and `llms*` inspection. The
local preview exposes 29 papers, 83 public HTML pages, 45 Atom entries, 83
canonical sitemap URLs, and all six new paper URLs across the discovery files.

The deployed GitHub Pages site remains the earlier 23-record build. Its live
homepage still exposes the former Recent Work and Selected Publications lists,
its `llms.txt` still reports 23 records, and the six new publication URLs are
not deployed. No commit, push, deployment, or public promotion was performed
in this review pass. External search and AI retrieval can reflect the revised
content only after this reviewed build is promoted and the resulting sitemap
and changed URLs are submitted through the normal webmaster workflows.

## Current baseline

- Repository: `C:\Users\liang\Documents\code\akira-l.github.io`
- Pre-publication comparison point: `master` at commit `687fde4`
- Date verified: 2026-12-14
- Canonical corpus: 29 author-verified bilingual publication records
- Yuanzhi Liang approved the Research hub/homepage copy, all three bilingual
  Research Paths, and all 13 Research Notes for publication on 2026-08-04.
- The approved publication and Research hub records are tracked public data.
  `.review/research-notes.json` contains six new `ready_for_review` Notes.

`C:\Users\liang\Documents\pr_draft` remains read-only and was not modified.
No X, LinkedIn, or other platform copy was created, and no paper figure or table
was reused.

## Implementation status

The approved Research organization and discoverability plan is implemented in
the public build, with the same generator retaining an isolated review workflow
for future drafts.

### Public/review separation

- Tracked `data/research-notes.json` contains 13 approved `published` Notes.
- Tracked `data/research-paths.json` contains the published Research hub,
  homepage selection, and three approved bilingual Paths.
- Ignored `.review/research-notes.json` contains six review-only Notes.
  `.review/research-paths.json` was promoted and removed.
- `python _rebuild.py --preview` merges public and review records into ignored
  `.preview-site/`. The default build never reads `.review/`.
- `dist/js/file-preview.js` is inert on HTTP/HTTPS but makes direct `file://`
  clicks resolve `index.html` and routes Research/Research Notes into the local
  `.preview-site/`, avoiding browser directory listings during author review.
- Public builds include only approved Note and Path records. Any future pending
  title, summary, body, direct detail URL, structured claim, sitemap/feed entry,
  `llms*` entry, or IndexNow URL remains isolated from the public build.

### Research information architecture

The public site contains:

- `/research/` and `/zh/research/`;
- `/research/video-generation-world-models/` and its Chinese counterpart;
- `/research/trustworthy-visual-post-training/` and its Chinese counterpart;
- `/research/semantic-motion-embodied-interaction/` and its Chinese counterpart.

The homepage keeps the research profile and long-term goal inside About without
duplicating the three Path cards. Its top navigation has one `Research` item,
immediately after `Publications`; the separate `Research Notes` item was
removed. The Research hub now states a longer research thesis: scaling data and
model capacity is a powerful driver of generalization, but offline learning
remains bounded by data collected before deployment. Its first arc moves from
fixed datasets to feedback-driven learning; its second moves from post-training
to learning through interaction. Visual representations, task-relevant semantics,
dynamic scene state, and reward-based adaptation are presented as distinct
research questions rather than stages of one architecture. The hub then presents
digital and physical environments as two settings for continual interactive learning
before introducing the three Research Paths. The shared “Beyond proxy metrics” /
“不把代理指标当成真实能力” thread
remains visible. Rain One Go and Food-Ingredient remain visible as earlier and
adjacent work rather than being forced into a main Path.

Each Path uses the same visible structure: core question, research evolution,
paper relationships, boundaries that should not be collapsed, and open
questions. Relationship roles are limited to `foundation`, `core`, `bridge`,
`framing`, and `horizon`; every relation has visible English and Chinese prose.
Publication metadata continues to come only from `data/publications.json`.

The revised Path openings are intentionally framed as research interests rather
than inventories of techniques. The video path distinguishes temporally coherent
generation from action-conditioned world modeling. The post-training path studies
reward validity, uncertainty, and spatial or temporal credit assignment without
equating reward optimization with environment interaction. The semantic-motion
path studies semantic alignment, action-conditioned affordance, multi-entity
coordination, and execution verification. Their common long-term connection is
stated as a causal action–observation–update loop rather than as a list of
unrelated technical concepts.

The Research hub, Paths, publication collection, bilingual publication pages,
Research Notes collection, and Note pages link to one another where applicable.
The video/world-model Path now includes MotionCore, TelePhysica, and
Counterfactual Velocity Steering. The visual post-training Path now includes
SURE, GenTA, and BiSe, so selected cards have a crawlable path relationship.
`/research/paths.json`, `publications/records.json`, and each paper `record.json`
derive `research_paths` from the same source contract. CSL, BibTeX, and RIS are
unchanged.

### Protected Research Notes

The 13 Notes were approved after title, dek, retrospective framing, and section
heading review. Their approved editorial fields, body sections, evidence
locators, and keywords are guarded by exact per-record SHA-256 fingerprints in
`tests/validate_research_notes.py`.

Strict body word counts remain:

```text
teleboost=1100, bpgo=1105, taros=1112, vipo=1131, otca=1100,
uni-inter=1113, mhem=1100, anteval=1101, icocap=1100, maal=1100,
seeg=1100, elp=1114, vrr-vg=1130
```

Visible English Path word counts are 897, 930, and 768 respectively. The preview
`/research/paths.json` also exposes the same visible four-question arc and two
learning environments. The homepage and path pages were rechecked after the
new path relationships and metadata vocabulary were generated. The Research hub and Chinese pages carry equivalent visible
information rather than hidden or crawler-only text.

The visual-generative-model RL survey remains available in the complete
publication catalog, but it is intentionally absent from the four-stage
personal research arc and all three Path membership lists. The homepage now
uses the two selected-paper areas rather than the former Recent Work and
Selected Publications lists. Primary research papers, especially ELP, VrR-VG,
SEEG, and Uni-Inter, carry the historical narrative in the catalog and Paths.

## Build and validation

Generate the isolated author-review site first, then check the public build:

```powershell
python _rebuild.py --preview
python _rebuild.py --check
python tests/validate_site.py
python tests/validate_citations.py
python tests/validate_research_notes.py
python tests/validate_research_paths.py
node tests/validate_file_preview.js
python _notify_updates.py --dry-run
```

Latest public-build results:

```text
Generated 209 files from 29 publication records, 13 published Research Notes, and 3 published Research Paths.
Checked 209 files from 29 publication records, 13 published Research Notes, and 3 published Research Paths.
Validated 29 bilingual research records, 83 HTML files, discovery feeds, citations, and internal links.
Validated 29 records across 87 BibTeX/RIS/CSL citation artifacts.
Validated 13 published and 6 review-only Research Notes with public/preview isolation and protected content.
Validated 3 published and 0 review-only bilingual Research Paths, relationship data, reciprocal links, and public isolation.
Validated title and description budgets, canonical URLs, social metadata, sitemap completeness, and crawler discovery surfaces.
```

Local HTTP review covered the revised English and Chinese Research hubs and all
three bilingual Paths at 1440×900 and 390×844. The homepage was also checked
at both widths after the mobile container and wrapped-navigation correction. The
four-question arc, digital/physical horizon cards, three Path cards, bilingual
labels, and return links were checked
in the rendered preview. No document-level horizontal overflow or browser
console error was found. The temporary server was stopped.

## Review and approval boundary

- `RESEARCH_NOTES_REVIEW.md` records approval of all 13 existing Notes and the
  review queue for six new Notes.
- `RESEARCH_PATHS_REVIEW.md` records approval of the Research hub/homepage pair
  and all three bilingual Path pairs.
- Future Notes may still be promoted independently. Future Paths require both
  languages, and a future homepage/Research-hub revision remains one approval unit.
- A passing build alone is not approval; future drafts stay in `.review/` until
  Yuanzhi Liang explicitly approves them.

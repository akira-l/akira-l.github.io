# Research Notes author-review checklist

## Current review revision — 2026-12-15

The public set contains 23 approved Notes. The latest revision promotes the ten
previously review-only Notes, including LaxMotion, InterSyn, and RATS. The
review source is now empty and remains available for future drafts.

Automated checks establish structural consistency; they do not approve the
scientific interpretation or the author's voice. The original 13 Notes were approved by Yuanzhi Liang on 2026-08-04. The ten
additional Notes in this revision were approved for publication by the latest
user instruction and promoted from `.review/research-notes.json` into the tracked
public data.

## Per-note review

- [x] The note maps to the intended paper and does not duplicate title,
  authors, venue, year, links, abstract, or citation metadata.
- [x] The first two paragraphs state the concrete problem and the paper's
  concise answer without implying sole or lead authorship.
- [x] Method names and acronyms are expanded correctly on first use.
- [x] Every numerical claim and central method claim has been checked against
  the primary paper version named in the publication record.
- [x] Each evidence-map locator resolves to the stated page, section, figure,
  or table; reported results are distinguished from interpretation.
- [x] The note explains the nearest related approaches, the experimental
  scope, and at least one material limitation without inventing motivation or
  anecdote.
- [x] Work from 2019–2024 is explicitly framed as a retrospective and says
  what still holds up in hindsight. Online-first and volume years are not
  conflated.
- [x] The visible body is 1,100–1,500 English words and reads naturally for a
  junior researcher without removing details useful to a specialist.
- [x] The canonical URL, paper-record link, BibTeX, RIS, and CSL-JSON links are
  correct, and the corresponding publication page links back to the note.
- [x] The page has been reviewed at desktop and narrow mobile widths over a
  local HTTP server; headings, tables, navigation, long titles, and citations
  do not overflow.
- [x] The article title, dek, structured data, and visible copy describe the
  same work. No hidden, crawler-only, or keyword-stuffed scientific claim is
  present.
- [x] The author has explicitly approved publication and supplied the real
  publication date before `status` is changed to `published`.

## Approved 23-note set

| Paper | Status | Scientific review | Voice/title review | Mobile review | Publish approval |
| --- | --- | --- | --- | --- | --- |
| TeleBoost | `published` | [x] | [x] | [x] | [x] |
| ViPO | `published` | [x] | [x] | [x] | [x] |
| BPGO | `published` | [x] | [x] | [x] | [x] |
| OTCA | `published` | [x] | [x] | [x] | [x] |
| TaRoS | `published` | [x] | [x] | [x] | [x] |
| Uni-Inter | `published` | [x] | [x] | [x] | [x] |
| AntEval | `published` | [x] | [x] | [x] | [x] |
| MAAL | `published` | [x] | [x] | [x] | [x] |
| IcoCap | `published` | [x] | [x] | [x] | [x] |
| ELP | `published` | [x] | [x] | [x] | [x] |
| SEEG | `published` | [x] | [x] | [x] | [x] |
| MHEM | `published` | [x] | [x] | [x] | [x] |
| VrR-VG | `published` | [x] | [x] | [x] | [x] |
| SURE | `published` | [x] | [x] | [x] | [x] |
| MotionCore | `published` | [x] | [x] | [x] | [x] |
| GenTA | `published` | [x] | [x] | [x] | [x] |
| Counterfactual Velocity Steering | `published` | [x] | [x] | [x] | [x] |
| Dreaming in Flow / BiSe | `published` | [x] | [x] | [x] | [x] |
| TelePhysica | `published` | [x] | [x] | [x] | [x] |
| TeleWorld | `published` | [x] | [x] | [x] | [x] |
| RATS | `published` | [x] | [x] | [x] | [x] |
| LaxMotion | `published` | [x] | [x] | [x] | [x] |
| InterSyn | `published` | [x] | [x] | [x] | [x] |

All 23 approved Notes are tracked in `data/research-notes.json`. The public build
and validation suite confirm that every Note appears exactly once in `sitemap.xml`,
`feed.xml`, `llms.txt`, `llms-full.txt`, and the IndexNow dry-run payload.

## Current publication status

All 23 Notes are currently marked `published` in the tracked public source.
Future Notes must remain in `.review/research-notes.json` with
`ready_for_review` status until the author approves them.

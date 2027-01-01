# UN6C v1.0.1 — United Nations Sixth Committee English–Arabic Parallel Corpus

**Version:** 1.0.1 · **Publication date:** 1 January 2027 · **Coverage:** General Assembly sessions 45–79 (1990–2024)

UN6C contains 1,957 bilingual Sixth Committee document identities and 290,447 English–Arabic correspondence records.

| Measure | Count |
|---|---:|
| Sessions | 35 |
| Bilingual documents | 1,957 |
| Bilingual correspondences | 290,290 |
| English-only correspondences | 120 |
| Arabic-only correspondences | 37 |
| Total correspondences | 290,447 |
| English words | 9,062,482 |
| Arabic words | 7,845,116 |

Word counts use whitespace-delimited tokens in the exported text, excluding blank language sides. Line endings and page-feed whitespace are normalised to LF consistently across formats.

## Access the corpus

- [Complete correspondence dataset (JSONL.GZ)](data/current/WEBSITE_VISIBLE_CORRESPONDENCES.jsonl.gz)
- [Session-level JSONL and TSV files](data/current/sessions/)
- [Complete translation memory (TMX.GZ)](data/tmx/UN6C_v1.0_en-ar.tmx.gz)
- [Session-level translation memories](data/tmx/sessions/)
- [Document index](metadata/DOCUMENT_INDEX.tsv)
- [Session statistics](metadata/SESSION_STATISTICS.tsv)

The correspondence dataset retains bilingual and one-sided records in document order. The TMX derivative includes only bilingual records. The complete-file paths retain their established names for compatibility; the content is the v1.0.1 edition. See [DATA_DICTIONARY.md](DATA_DICTIONARY.md) for field conventions, [PUBLICATION_MANIFEST.json](metadata/PUBLICATION_MANIFEST.json) for dataset provenance and counts, and [SHA256SUMS.txt](SHA256SUMS.txt) for file integrity.

## Scope and representation

English and Arabic documents are paired by their UN symbols and edition designations. Revisions, addenda and corrigenda remain separate identities. The corpus preserves unmatched passages within admitted document pairs, source-language differences, and grouped 1:N or N:1 correspondences. A correspondence record may represent a sentence, a group of sentences, a legal clause, a heading, a table row or corresponding document metadata; it is not necessarily a single sentence or an independent translation unit. Source-language content is not reconstructed by translating unmatched passages.

The release reflects the effective corpus alignments and has undergone structural and integrity checks. These checks do not constitute independent manual adjudication of every correspondence.

## Original source-linked representation

The earlier frozen source-unit and alignment representation is retained in [data/baseline_v16/](data/baseline_v16/) for provenance:

- `DOCUMENT_INDEX.tsv`
- `FROZEN_ORIGINAL_UNITS.jsonl.gz`
- `FROZEN_COMPANION_LINKS.jsonl.gz`
- `PRIMARY_SELECTED_LINKS.jsonl.gz`

This separate layer preserves the original unit identifiers and source alignment links. Use the released correspondence dataset in `data/current/` for the v1.0.1 text and alignments; do not infer unit membership where it has not been established.

The original official UN documents are the underlying provenance. See the associated corpus paper for selection and processing methodology; follow the repository's applicable licensing terms for reuse. This release does not add a new licence to UN documents.

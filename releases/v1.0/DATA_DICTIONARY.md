# UN6C v1.0.1 field conventions

The correspondence dataset is UTF-8 JSON Lines (JSONL), with one record per line, compressed with gzip.

| Field | Meaning |
|---|---|
| `id` | Unique release record identifier, combining the document identity and zero-padded row ordinal. |
| `doc_key` | Corpus document key linking the correspondence to its admitted document identity. |
| `doc_id` | UN document identity, with revision, addendum or corrigendum suffix where applicable. |
| `session` | General Assembly session number, 45–79. |
| `row` | One-based correspondence order within the document. |
| `alignment` | `bilingual`, `EN_ONLY` or `AR_ONLY`, according to the presence of English and Arabic text. |
| `en`, `ar` | Original English and Arabic source-unit identifier arrays, when established. Empty arrays indicate unavailable unit membership; identifiers are not inferred from text. |
| `english_text` | Released English text; empty for Arabic-only records. |
| `arabic_text` | Released Arabic text; empty for English-only records. |

The session TSV files provide the corresponding text and core identification fields: `id`, `document_id` (the JSONL `doc_id`), `session`, `row`, `alignment`, `english_text` and `arabic_text`. Use JSONL when source-unit arrays and document keys are required.

The document-level identifiers and row numbers support deterministic retrieval of records in document order. A row may be a sentence, grouped passage, legal clause, heading, table row or corresponding documentary metadata.

The document index records per-document session, bilingual and one-sided record counts, and English and Arabic whitespace-delimited word counts. The session index records the same counts aggregated by session.

## Translation memory

TMX 1.4 uses UTF-8, language tags `en` and `ar`, one `tu` per bilingual correspondence, and document identity and session properties. All one-sided records remain in the JSONL and TSV dataset and are omitted from TMX.

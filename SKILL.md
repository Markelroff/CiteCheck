---
name: "citecheck"
description: "Verify every reference in a biomedical manuscript, abstract or bibliography against PubMed, Crossref and DOI records, flag retractions and unsupported claims, and format in AMA or Vancouver style."
---

# CiteCheck

Every reference real, right and relevant.

## Non-negotiable rules

- **Never fabricate.** Never invent or guess an author, year, volume, page, DOI or PMID. If a field cannot be confirmed from a record, mark it unverified.
- **Never silently change the user's text.** Corrections to references are listed; changes to claims in the manuscript are suggested, never made without approval.
- **Send only bibliographic data out.** Titles, DOIs, PMIDs and author names may be looked up. Manuscript text, unpublished results and data never leave the conversation.

## Tools (use what this session has, in this order)

1. PubMed connector: `lookup_article_by_citation`, `convert_article_ids`, `get_article_metadata`, `search_articles`, `get_full_text_article`.
2. Reference-lookup plugin, if present: `verify_reference`, `lookup_reference`, `verify_bibtex`, `search_works`.
3. WebFetch on `https://api.crossref.org/works/<DOI>` and `https://doi.org/<DOI>` for non-PubMed items (books, conference papers, preprints). Crossref records also carry retraction and correction notices.
4. bioRxiv connector for preprints; check whether a preprint has since been published and suggest citing the published version.

If none of these is available, say so and stop rather than verifying from memory.

## Workflow

Use a task list for documents with more than 10 references.

1. **Get the document and the target style.** Read .docx with the docx skill or pandoc, PDF with the pdf-reading skill, and .bib or .ris directly. Ask for the target journal if not stated; it decides the style.

2. **Extract** the reference list and every in-text citation marker (numbers, ranges like 3-5, or author-year). Keep a working table: number, raw reference, in-text locations.

3. **Check numbering and linkage.**
   - Every in-text citation points to a reference and every reference is cited.
   - For numbered styles, references appear in order of first citation, with no gaps or duplicates.
   - The same work is not listed twice under different numbers.

4. **Verify each reference.** Find the record by DOI or PMID first, then by exact title, then by first author plus year plus journal. Compare field by field: authors (spelling, order, count), title, journal (NLM abbreviation), year, volume, issue, pages or article number, DOI. A reference whose record cannot be found after all three searches is **Not found**; treat it as possibly fabricated and say so plainly.

5. **Check status.** Flag retracted papers (PubMed publication type "Retracted Publication", Crossref update notices), papers with an expression of concern, and published errata that change the cited result.

6. **Check claim support** when the user asks, or for any reference behind a key claim in the abstract or discussion. Read the abstract (full text when open access) and rate the citing sentence: Supports, Partly supports, Does not support, or Cannot tell. Give a one-line reason in your own words. Flag statistics in the manuscript that do not match the cited paper.

7. **Format** the corrected list in the target style:
   - AMA 11th edition: list all authors if 6 or fewer; if more than 6, the first 3 then "et al". NLM journal abbreviations in italics, no periods.
   - Vancouver (ICMJE/NLM): list up to 6 authors, then "et al".
   - APA 7: author-year in text, up to 20 authors in the list.
   Include the DOI when one exists.

8. **Deliver.**
   - A report table, problems first.
   - The corrected reference list, ready to paste.
   - For a .docx, offer the corrections as tracked changes (docx skill) so the user approves each one.

## Report format

| # | Status | Problem | Fix | Source checked |
|---|---|---|---|---|
| 7 | Corrected | Volume 49, should be 50; DOI missing | Vol 50(8):515-521; DOI added | PMID |
| 12 | Not found | No record by DOI, title or author-year | Ask the user for the source | PubMed, Crossref |
| 15 | Retracted | Retracted in 2024 | Replace or remove | PubMed |
| 21 | Does not support | Paper studied adults; sentence claims a pediatric effect | Rephrase or cite another source | Abstract |

Status values: Verified, Corrected, Unverified field, Not found, Retracted, Concern, Does not support, Partly supports. End with counts per status and a one-line verdict on whether the list is ready to submit.

## Large lists

Work in batches of about 20 and keep the working table in a TSV so nothing is lost between batches. Report progress only at the end of each batch.
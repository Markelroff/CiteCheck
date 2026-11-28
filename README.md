# CiteCheck

*Every reference real, right and relevant.*

CiteCheck is a Claude skill for verifying the references in a biomedical manuscript, abstract, poster, grant or bibliography. It checks each reference against PubMed, Crossref and DOI records, flags retracted papers and claims the cited paper does not support, and formats the corrected list in the target journal's style.

Version 1.0.0 (2026-11-28). See [`CHANGELOG.md`](CHANGELOG.md).

## What it does

- **Catches fabricated and wrong references.** Each reference is matched by DOI, PMID or title and compared field by field: authors, title, journal, year, volume, issue, pages and DOI. A reference with no record is reported as possibly fabricated.
- **Checks numbering.** Every in-text citation points to a reference, every reference is cited, and numbered styles follow order of first citation.
- **Flags retractions.** Retracted papers, expressions of concern and errata that change the cited result.
- **Checks claim support.** Optionally rates whether each cited paper supports the sentence that cites it.
- **Formats.** AMA 11th edition, Vancouver (ICMJE/NLM) or APA 7, with DOIs.
- **Clear report.** A table with problems first, a status for every reference and a corrected list ready to paste, or tracked changes in a Word file.

## Requirements

A Claude session with at least one lookup tool: the PubMed connector, a reference-lookup plugin, or web fetch access to Crossref and doi.org. Without one, CiteCheck stops rather than verifying from memory.

## Install as a Claude skill

1. Download this repository as a ZIP (or use the `CiteCheck.zip` release file).
2. In Claude, open the Skills settings and upload the ZIP. The folder must contain `SKILL.md` at its root.
3. Ask for a check, for example: "Use CiteCheck to verify the references in this manuscript and format them in AMA style."

## Files

- `SKILL.md`: the skill, with the rules, workflow, style notes and report format.
- `CHANGELOG.md`: release history.
- `LICENSE`: MIT License.

## Privacy and security

- Only bibliographic details (titles, DOIs, PMIDs and author names) are sent to lookup services. Manuscript text, unpublished results and data never leave the conversation.
- Claude is told never to invent or guess a citation field, and never to change claims in the manuscript without approval.

## Credit and disclaimer

Citation styles follow the AMA Manual of Style (11th edition), the ICMJE and NLM recommendations, and APA 7. This project is not affiliated with or endorsed by these organizations, PubMed or Crossref. Released under the MIT License.

---
name: manuscript-citation-inserter
description: Analyze manuscript introduction text, identify citation-worthy claims, search and verify supporting literature when literature-search tools are available, insert citations in GB/T 7714, MLA, or APA style, and return cited text, references, and a citation-to-claim map.
---

# Manuscript Citation Inserter

## Overview

Use this skill to add appropriate scholarly citations to a manuscript introduction or related background section. It is designed for text or DOCX manuscripts where the user wants citations inserted directly into sentences and a verified reference list in GB/T 7714, MLA, or APA format.

## Required Output

Always produce these deliverables unless the user asks for a narrower result:

- Cited manuscript text with citation markers inserted at the correct locations.
- A reference list in the requested style: `GB/T 7714`, `MLA`, or `APA`.
- A citation map linking each citation number or author-year marker to the exact claim, phrase, or sentence it supports.
- A verification note identifying any references that could not be fully verified.

If editing a DOCX, preserve the original file and create a new cited copy.

## Default Constraints

Apply these constraints unless the user explicitly overrides them:

- Insert at least 20 references for a full manuscript introduction. If the introduction is too short for 20 meaningful references, explain the limitation and do not pad with weak citations.
- Number citations strictly in forward reading order. The first citation in the text must be `[1]`, the next newly inserted citation must be `[2]`, and so on.
- Do not use cross-references in numbered styles: avoid jumping ahead, reusing earlier citation numbers for later claims, or placing non-sequential groups such as `[1,7]` in an early sentence. If the same source is relevant again later, either cite it only at the first relevant location or choose another direct source for the later claim.
- Prefer literature from the last 20 years. Use older references only for classic, original, or field-defining works that cannot be replaced by a newer source.
- Within the 20-year window, prefer recent, high-quality, directly relevant papers over older or less specific papers.

## Workflow

1. Identify the manuscript topic, field, study object, methods, and 5-10 search keywords.
2. Extract the introduction or user-specified section. Do not cite methods, results, or claims about the current manuscript unless the user explicitly asks.
3. Split the text into citation units. A citation unit may be a full sentence, several adjacent sentences describing one study or method, or a phrase inside a sentence when several methods or studies are listed.
4. Classify each citation unit:
   - Background fact or field consensus.
   - Specific method, algorithm, database, instrument, or software.
   - Prior study or empirical finding.
   - Limitation, challenge, or unresolved problem.
   - The current manuscript's own contribution.
5. Decide whether each unit needs a citation. Do not cite purely transitional sentences or the current manuscript's claims unless background support is needed.
6. Search for candidate references when search tools or internet access are available. Prefer original research or method papers for specific claims, and high-quality reviews for broad background statements.
7. Verify each chosen reference by title, author, venue, year, and DOI/PMID/arXiv ID when available. Never invent bibliographic metadata.
8. Insert citations:
   - If one sentence contains multiple methods, datasets, or studies, place each citation directly after the corresponding phrase.
   - If one sentence or several adjacent sentences summarize one prior study or one coherent background claim, place the citation at the sentence end or after the final sentence in that unit.
   - Avoid over-citation; 1-3 references per claim is usually enough.
9. Number or format citations consistently, keeping references in the exact order they first appear in the text. For numbered styles, do not merge repeated citations into later cross-references unless the user asks for conventional citation reuse.
10. Run a QA pass: every citation must support a specific claim, every reference must be traceable, and uncertain matches must be labeled.

## Citation Marker Options

Ask only if the user has not specified a marker style and the target document clearly requires one. Otherwise use numbered bracket markers by default.

- `numbered-bracket`: `[1]`, `[2]`. Default marker style.
- `superscript-number`: superscript `1`, `2` when the document format supports superscript.
- `author-year`: APA/MLA-style in-text citation when requested.

Numbered markers can be combined with GB/T 7714 reference-list formatting.

## Reference Style Options

Use `references/citation-styles.md` when the user requests GB/T 7714, MLA, APA, or asks to convert styles.

Default behavior:

- If the user requests `GB/T 7714`, use numbered in-text citations and GB/T-style reference entries.
- If the user requests `MLA`, use author-page in-text citations when page numbers are available; otherwise use author/title markers and MLA Works Cited entries.
- If the user requests `APA`, use author-year in-text citations and APA reference entries.
- If no style is specified, use numbered brackets in the text and a GB/T 7714-like numbered reference list.

## Search And Verification

Use `references/search-and-verification.md` before searching. If literature-search tools are unavailable, explain the limitation, avoid fabricating references, and mark unverified suggestions clearly.

Preferred sources, when available:

- PubMed for biomedical and life-science claims.
- Crossref for DOI and metadata verification.
- arXiv for preprints and machine-learning methods.
- Semantic Scholar, OpenAlex, publisher pages, or official project pages for additional verification.

## Placement Policy

Use `references/placement-policy.md` for detailed citation-unit and placement rules, especially for sentences that contain multiple methods or studies.

Hard rules:

- Do not attach a citation to a claim it does not directly support.
- Do not cite a review as the original discovery unless the user allows review-level support.
- Do not cite generated, missing, or unverifiable papers.
- Preserve the author's prose as much as possible; citation insertion is not a rewrite task unless requested.

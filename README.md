# Manuscript Citation Inserter

<p align="center">
  <img src="manuscript-citation-inserter/assets/hajimi-citation-meme.png" alt="Hajimi citation meme" width="760">
</p>

![Skill](https://img.shields.io/badge/Codex-Skill-2563eb)
![Citation Styles](https://img.shields.io/badge/styles-GB%2FT%207714%20%7C%20APA%20%7C%20MLA-16a34a)
![References](https://img.shields.io/badge/default-%E2%89%A520%20references-f97316)
![Recency](https://img.shields.io/badge/prefer-last%2020%20years-7c3aed)

`manuscript-citation-inserter` is a Codex skill for automatically adding scholarly references to manuscript introductions and background sections. It analyzes the text, identifies citation-worthy claims, searches or verifies supporting literature when tools are available, inserts citations in the right position, and returns a reference list plus a citation-to-claim map.

中文用途：用于论文引言自动补引用、插入参考文献、按句子或短语匹配支撑文献，并生成引用对应关系表。

## What It Does

- Extracts the manuscript topic and key search terms.
- Splits the introduction into citation units: claims, methods, software, datasets, limitations, and prior findings.
- Decides whether a citation belongs at the sentence end or directly after a specific method/research phrase.
- Supports `GB/T 7714`, `APA`, and `MLA` reference styles.
- Defaults to numbered bracket citations such as `[1]`.
- Keeps numbered citations in forward reading order.
- Avoids cross-references by default.
- Prioritizes references from the last 20 years, while allowing classic foundational papers.
- Inserts at least 20 references by default for a full manuscript introduction when enough meaningful sources are available.
- Produces a citation map that links every citation to the exact claim it supports.

## When To Use

Use this skill for prompts such as:

```text
使用 $manuscript-citation-inserter 给这篇论文引言插入参考文献，格式为 GB/T 7714，近20年文献优先，至少20篇，不使用交叉引用。
```

```text
帮我自动补引用：论文引言加参考文献，编号按正文顺序排列，并输出 citation map。
```

```text
Use $manuscript-citation-inserter to add APA citations to my manuscript introduction and provide a citation-to-claim map.
```

## Trigger Keywords

Chinese keywords:

`插入参考文献`, `自动补引用`, `论文引言加引用`, `引言插参考文献`, `文献引用标注`, `自动找文献`, `给论文加参考文献`, `GB/T 7714`, `APA`, `MLA`, `顺序编号引用`, `不交叉引用`, `近20年文献`, `参考文献不少于20篇`, `引用对应关系表`

English keywords:

`insert references`, `add citations`, `manuscript citation insertion`, `introduction citations`, `cite manuscript introduction`, `citation placement`, `sequential numbered citations`, `no cross references`, `recent references`, `verified references`, `citation-to-claim map`

## Citation Rules

By default, the skill follows these rules:

- The first citation in the text is `[1]`, the next new citation is `[2]`, and numbering continues strictly in reading order.
- Numbered references are not reused as cross-references unless the user explicitly requests conventional citation reuse.
- Most references should be from the last 20 years.
- Older references are allowed only for classic or original foundational works.
- A full introduction should receive at least 20 meaningful references when enough directly relevant literature exists.
- The skill must not invent titles, DOIs, PMIDs, authors, journals, or page numbers.

## Output

A complete run should return:

- A cited manuscript file or cited text.
- A formatted reference list.
- A citation-to-claim map.
- Verification notes for uncertain or partially verified references.

Example citation map entry:

```text
[12] supports: "deep learning improves Raman spectral analysis"
Evidence type: review / method-level support
Verification: DOI confirmed
Confidence: high
```

## Repository Layout

```text
manuscript-citation-inserter/
  SKILL.md
  agents/
    openai.yaml
  references/
    citation-styles.md
    placement-policy.md
    search-and-verification.md
```

## Installation

Copy the skill folder into your Codex skills directory:

```text
~/.codex/skills/manuscript-citation-inserter
```

Then invoke it explicitly:

```text
Use $manuscript-citation-inserter to insert references into this manuscript introduction.
```

## Important Note

The skill defines the citation workflow and quality rules. It does not itself provide a literature-search engine. When PubMed, Crossref, web search, arXiv, Semantic Scholar, or other scholarly search tools are available, Codex should use them to verify references. If no search tools are available, the skill should label suggested references as unverified rather than fabricating metadata.

## Example Result

This repository includes a sample manuscript and generated outputs:

- `手稿.docx`: original manuscript.
- `手稿_插入参考文献_20篇顺序版.docx`: manuscript with 20 sequential citations inserted.
- `citation_map_20篇顺序版.md`: citation-to-claim map for the generated example.


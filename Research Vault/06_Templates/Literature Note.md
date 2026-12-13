---
type: literature-note
citekey: "{{citekey}}"
title: "{{title}}"
authors: "{{authors}}"
year: {{date | format("YYYY")}}
journal: "{{publicationTitle}}"
doi: "{{DOI}}"
zotero: "{{desktopURI}}"
status: unread
projects: []
last-updated: <% tp.file.creation_date() %>
created: "{{importDate | format("YYYY-MM-DD")}}"
aliases: []
tags:
  - literature-note
  - flashcards/literature
{% for t in tags %}  - "topic/{{t.tag | lower | replace(' ', '-')}}"
{% endfor %}
---

# {{title}}

> [!abstract]- Abstract
> {{abstractNote}}

**Authors:** {{authors}} · **Year:** {{date | format("YYYY")}} · **Journal:** {{publicationTitle}}
**DOI:** [{{DOI}}](https://doi.org/{{DOI}}) · **Zotero:** [Open in Zotero]({{desktopURI}})

---

## Summary
> [!faq]- FAQ
> 3–5 sentences in your own words. Write this AFTER reading.


{% persist "summary" %}{% if isFirstImport %}

{% endif %}
{% endpersist %}

---

## Key Contributions
> [!faq]- FAQ
> What does this paper add that did not exist before?

{% persist "contributions" %}{% if isFirstImport %}

{% endif %}
{% endpersist %}

---

## Methodology
> [!faq]- FAQ
> How was the work done? What assumptions are baked in?

{% persist "methodology" %}{% if isFirstImport %}

{% endif %}
{% endpersist %}

---

## Findings
> [!faq]- FAQ
> Main results. Be specific — numbers and comparisons matter.

{% persist "findings" %}{% if isFirstImport %}

{% endif %}
{% endpersist %}

---

## Limitations & Critiques
> [!faq]- FAQ
> What did the authors not address? What would you push back on?

{% persist "limitations" %}{% if isFirstImport %}

{% endif %}
{% endpersist %}

---

## 横向管理 · 同题方法对比

> [!tip]- 怎么选对照文献？
> 先写一个共同问题，例如“行走速度变化时，控制器如何决定髋关节助力力矩？”选一篇回答同一问题的论文，把表中的“对照”换成 `[[文献笔记名]]`。有更多对照时再加行。
>
> 同一问题沿用相同的主题标签，如 `#topic/任务无关型控制`。方法和场景可填 `#method/强化学习` 和 `#scene/变速行走`。在正文中直接输入标签，多个标签用空格分开。
>
> 看结果前先核对验证方式（仿真、台架或人体）、工况、基线和指标。若两篇论文分别报告肌肉激活和代谢消耗，说明各自支持的结论，避免直接比较降幅。

{% persist "horizontal" %}{% if isFirstImport or (_retained and not _retained.horizontal) %}

- **共同问题**　
- **主题标签**　
- **本文方法与场景标签**　

| 文献 | 输入 → 助力决策 → 输出 | 验证方式、工况与基线 | 指标与结果 | 优势与代价 |
| --- | --- | --- | --- | --- |
| 本文 |  |  |  |  |
| 对照 |  |  |  |  |

**哪种方法更适合我的课题？关键取舍是什么？**

{% endif %}{% endpersist %}

---

## 纵向管理 · 技术演进

> [!tip]- 如何追溯一条技术路线？
> 从本文的方法和参考文献找前序工作，再从引用本文的论文中找改进、复现或质疑。同一路线沿用相同的标签，如 `#lineage/肌骨仿真与强化学习`。
>
> 文献栏用 `[[文献笔记名]]` 关联原笔记。关系依据写明章节、图表或引用编号。仅凭方法相似推断的联系标为“待核实”。尚无后续证据时可留空。

{% persist "vertical" %}{% if isFirstImport or (_retained and not _retained.vertical) %}

- **技术路线标签**　

| 阶段 | 年份与文献 | 关键变化 | 关系依据 |
| --- | --- | --- | --- |
| 前序工作 |  | 本文沿用了什么？ |  |
| 本文 | {{date | format("YYYY")}} | 针对前序工作的哪项局限做了什么改动？ |  |
| 后续研究 |  | 哪项结论得到验证、修正或质疑？ |  |

**这条路线还缺什么证据？我能用什么对照实验补上？**

{% endif %}{% endpersist %}

---

## Connections
> [!faq]- FAQ
> Link to related literature notes, permanent notes, MOCs, or ideas.

{% persist "connections" %}{% if isFirstImport %}

{% endif %}
{% endpersist %}

> [!example]- 关联文献索引 · 同题对比与技术演进
> 在 Bases 中切换视图。横向列出与本文共享 `#topic/` 标签的其他文献，纵向按发表年份排列共享 `#lineage/` 标签的文献，含本文。先后发表不能证明方法继承。
>
> ```base
> filters:
>   and:
>     - 'note.type == "literature-note"'
> formulas:
>   methods: 'file.tags.filter(value.startsWith("#method/")).map(value.replace("#method/", "")).join("、")'
>   scenarios: 'file.tags.filter(value.startsWith("#scene/")).map(value.replace("#scene/", "")).join("、")'
> properties:
>   file.name:
>     displayName: 文献
>   note.year:
>     displayName: 年份
>   formula.methods:
>     displayName: 方法
>   formula.scenarios:
>     displayName: 场景
> views:
>   - type: table
>     name: 横向 · 同题文献
>     filters:
>       and:
>         - 'file.path != this.file.path'
>         - 'file.tags.filter(value.startsWith("#topic/") && this.file.tags.contains(value)).length > 0'
>     order:
>       - file.name
>       - note.year
>       - formula.methods
>       - formula.scenarios
>   - type: table
>     name: 纵向 · 技术演进
>     filters:
>       and:
>         - 'file.tags.filter(value.startsWith("#lineage/") && this.file.tags.contains(value)).length > 0'
>     order:
>       - note.year
>       - file.name
>       - formula.methods
>       - formula.scenarios
>     sort:
>       - property: note.year
>         direction: ASC
> ```

---

## Questions & Follow-Ups
> [!faq]- FAQ
> Things to chase down, or open questions this paper raised. Use the tagged paragraph for ideas and questions that should be captured later.

{% persist "follow-ups" %}{% if isFirstImport %}

{% endif %}
{% endpersist %}

---

## Flashcards

> [!tip]- How to add flashcards
> Add 1-3 flashcards for key findings, methodology, or limitations to review later.
> Format: `Q: question :: A: answer`
> These will appear in your weekly spaced repetition review.

Q: What is the main finding of {{title}}? :: A: [The core result or contribution]

Q: What methodology did the authors use? :: A: [Key approach or technique]

Q: What is the main limitation of this work? :: A: [Gap or weakness you noticed]

{% persist "questions" %}{% if isFirstImport %}
- #idea/emerging 
- #idea/questions
{% endif %}
{% endpersist %}

---

## Annotations
{% persist "annotations" %}
{% set newAnnotations = annotations | filterby("date", "dateafter", lastImportDate) %}
{% if newAnnotations.length > 0 %}
### Imported {{importDate | format("YYYY-MM-DD")}}
{% for a in newAnnotations %}
{% if a.annotatedText %}
{% if a.colorCategory == "Yellow" %}{% set label = "Key-Claim" %}
{% elif a.colorCategory == "Red" %}{% set label = "Critique" %}
{% elif a.colorCategory == "Green" %}{% set label = "Evidence" %}
{% elif a.colorCategory == "Blue" %}{% set label = "Method" %}
{% elif a.colorCategory == "Purple" %}{% set label = "Definition" %}
{% elif a.colorCategory == "Orange" %}{% set label = "Follow-Up" %}
{% else %}{% set label = "Highlight" %}
{% endif %}
> [!quote]+ {{label}} — p. {{a.page}}
> {{a.annotatedText}}
{% if a.comment %}
>
> **↳** {{a.comment}}
{% endif %}
{% endif %}
{% endfor %}
{% endif %}
{% endpersist %}
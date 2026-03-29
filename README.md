# 1689 Reformed AI

A theological research toolkit containing public domain Reformed Baptist resources and Common Lisp tools for semantic search, cross-reference, and analysis.

## Vision

An agent-assisted theological research environment that combines:
- **Primary sources**: Public domain Reformed texts (Confessions, Catechisms, classic works)
- **Search tools**: Semantic search, keyword indexing, cross-referencing
- **Analysis tools**: Doctrine comparison, historical development tracking, citation mapping
- **Agent integration**: OpenClaw skill for natural language theological queries

## Contents

### Texts (`/texts/`)

**Confessional Documents:**
- 1689 London Baptist Confession of Faith
- Westminster Confession of Faith (1646)
- Westminster Shorter & Larger Catechisms
- Belgic Confession
- Heidelberg Catechism

**Classic Works:**
- John Bunyan - Pilgrim's Progress, Grace Abounding
- John Owen - Glory of Christ, Mortification of Sin
- Richard Baxter - The Reformed Pastor, Saints' Rest
- Charles Spurgeon - Morning and Evening, Lectures to Students
- John Gill - Body of Divinity (selections)

**Historical Documents:**
- Church Fathers (Augustine, Chrysostom - public domain portions)
- Reformation texts (Luther, Calvin - public domain works)
- English Puritan writings

### Tools (`/tools/`)

**Common Lisp Scripts:**
- `search.lisp` - Full-text and semantic search across corpus
- `index.lisp` - Build searchable indices of doctrinal topics
- `compare.lisp` - Side-by-side confession/catechism comparison
- `citations.lisp` - Track biblical citations and cross-references
- `concordance.lisp` - Generate topical concordances

**OpenClaw Integration:**
- `SKILL.md` - Agent instructions for theological research
- Query interface for natural language theological questions

## Usage

```lisp
;; Load the theological research environment
(load "tools/research.lisp")

;; Search for texts on justification
(search-doctrine "justification by faith alone")

;; Compare confessions on a topic
(compare-confessions "predestination" '(:1689 :westminster :belgic))

;; Find all biblical citations for a doctrine
(citations-for-topic "sanctification")
```

## Principles

1. **Sola Scriptura** - Scripture is the ultimate authority; these are helps for study
2. **Historical continuity** - Learn from the faithful who went before
3. **Confessional fidelity** - Organized around the 1689 LBC as framework
4. **Open access** - Public domain texts, open source tools
5. **Agent-assisted** - Built for AI-human collaborative research

## Contributing

Focus areas:
- Additional public domain Reformed texts
- Better search algorithms
- Cross-reference mapping
- Historical timeline construction
- Doctrinal taxonomy development

## License

All included texts are public domain. Tool code is MIT licensed.
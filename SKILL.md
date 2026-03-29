---
name: reformed_theology
description: Reformed Baptist theological research using 1689 London Baptist Confession framework and public domain Reformed sources.
metadata:
  openclaw:
    emoji: "⛪"
    requires:
      bins: ["sbcl", "git"]
---

# Reformed Theology Research Skill

This skill provides access to a curated collection of public domain Reformed Baptist and broader Reformed theological resources, with Common Lisp tools for semantic search, doctrinal comparison, and biblical cross-referencing.

## When to Use

- Theological questions requiring primary source consultation
- Doctrinal comparison across confessions and catechisms
- Historical development of Reformed theology
- Biblical exegesis within Reformed framework
- Sermon preparation and pastoral research

## Quick Access

The skill loads when you:
- Ask theological questions mentioning Reformed doctrines
- Request comparison of confessions or catechisms
- Want historical Reformed perspective on a topic
- Need biblical citations for a particular doctrine

## Core Functions

### Search Operations
```lisp
;; Search across all texts for a topic
(theological-search "justification by faith alone")

;; Search within specific confession
(search-confession :1689 "predestination")

;; Find all uses of a biblical passage
(biblical-citations "Romans 8:29-30")
```

### Comparison Tools
```lisp
;; Compare confessions on a doctrine
(compare-doctrines "perseverance of saints" 
  '(:1689-lbc :westminster :belgic))

;; Show historical development
(doctrine-timeline "covenant theology")
```

### Research Aids
```lisp
;; Generate topical outline
(doctrine-outline "sanctification")

;; Cross-reference related topics
(related-doctrines "effectual calling")

;; Citation map for preaching
(preaching-outline "Romans 3:21-26")
```

## Primary Sources Available

**Confessional Standards:**
- 1689 London Baptist Confession of Faith (authoritative)
- Westminster Confession & Catechisms (comparative)
- Three Forms of Unity (Belgic, Heidelberg, Dort)

**Classic Reformed Works:**
- John Owen: *Glory of Christ*, *Mortification of Sin*
- John Bunyan: *Pilgrim's Progress*, *Grace Abounding*
- Richard Baxter: *The Reformed Pastor*
- Charles Spurgeon: Sermons and devotionals
- John Gill: *Body of Divinity* (selections)

**Historical Documents:**
- Augustine: *Confessions*, anti-Pelagian writings
- Luther: *Bondage of the Will*, major treatises
- Calvin: *Institutes* (public domain portions)

## Theological Framework

Research is organized around the **1689 London Baptist Confession** as the primary doctrinal framework, with these core emphets:

1. **Sola Scriptura** - Scripture as ultimate authority
2. **Sola Gratia** - Salvation by grace alone
3. **Solus Christus** - Christ alone as mediator
4. **Sola Fide** - Justification by faith alone
5. **Soli Deo Gloria** - All for God's glory

**Distinctive Baptist Emphases:**
- Believer's baptism by immersion
- Congregational church government
- Religious liberty and soul freedom

## Search Strategies

**For Doctrinal Questions:**
1. Start with 1689 LBC chapter on the topic
2. Cross-reference with Westminster for broader Reformed view
3. Consult historical development through classic works
4. Examine biblical citations and their exegesis

**For Practical Ministry:**
1. Search pastoral works (Baxter, Spurgeon) for application
2. Find biblical foundations in confessional standards  
3. Trace topic through classic devotional works
4. Generate outline with supporting citations

**For Historical Research:**
1. Timeline construction through chronological texts
2. Development tracking across confessions
3. Controversy resolution through historical documents

## Agent Instructions

When answering theological questions:

1. **Ground in Scripture first** - biblical passages are primary
2. **Consult 1689 LBC** as the confessional framework
3. **Compare with broader Reformed tradition** via Westminster, etc.
4. **Cite historical sources** for historical development
5. **Distinguish levels of authority**: Scripture > Confession > Historical Theology
6. **Note Baptist distinctives** when relevant
7. **Provide citations** for all claims with specific text references

## Cautions

- These are human documents subordinate to Scripture
- Historical context matters for proper interpretation
- Not all included authors agree on every point
- Some sources may contain dated language or perspectives
- Always encourage direct Scripture study

## Technical Implementation

The skill uses Common Lisp for:
- Full-text indexing and search
- Semantic similarity for related concept discovery
- Citation extraction and cross-referencing
- Automated outline generation
- Statistical analysis of doctrinal emphasis

Search is optimized for theological terminology, with awareness of:
- Synonymous doctrinal terms
- Historical vs. modern theological language
- Biblical citation formats
- Cross-references between works
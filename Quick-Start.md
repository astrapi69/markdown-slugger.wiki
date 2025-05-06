# Quick Start

This guide helps you get up and running with **markdown-slugger** in just a few steps.

---

## ✅ What You'll Learn

* Configure slug generation rules
* Generate a Table of Contents (TOC)
* Inject anchor IDs for Pandoc/EPUB compatibility
* Modify Markdown files in-place

---

## 🛠️ Configuration Example

Create a `SlugifyConfig` to normalize your anchors:

```java
SlugifyConfig config = SlugifyConfig.builder()
    .replacementRules(SlugifyConfig.DEFAULT_REPLACEMENT_RULES)
    .toLowerCase(true)
    .stripNonAlphanumeric(true)
    .removeAccents(true)
    .collapseDashes(true)
    .whitespaceReplacement("-")
    .trimEdges(true)
    .allowedCharactersRegex("[^a-z0-9\\s-]")
    .build();
```

---

## 🧠 Extract a Table of Contents

```java
List<String> toc = MarkdownAnchorFixer.generateMarkdownToc(Path.of("chapter-04.md"), config);
toc.forEach(System.out::println);
```

---

## ✏️ Add Missing Anchor IDs to a File

Inject `{#anchor-id}` fragments into all headings that are missing them:

```java
MarkdownAnchorFixer.addMissingHeadingIdsInPlace(Path.of("chapter-04.md"), config);
```

---

## 🔁 Generate TOC Without Regex (Plain Parsing)

```java
List<String> lines = Files.readAllLines(Path.of("chapter-04.md"));
List<String> toc = MarkdownAnchorFixer.generateMarkdownTocWithoutRegex(lines, config);
```

---

## 🧪 Test a Single Heading Line

```java
String line = "### ✎ Exemple 1 : Élargir son vocabulaire";
String fixed = MarkdownAnchorFixer.addMissingHeadingIdToLine(line, config);
System.out.println(fixed);
// Output: ### ✎ Exemple 1 : Élargir son vocabulaire {#exemple-1-elargir-son-vocabulaire}
```

---

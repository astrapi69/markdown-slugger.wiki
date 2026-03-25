## Injecting Anchor IDs

To ensure compatibility with tools like **Pandoc**, **EPUB converters**, and Markdown parsers that rely on `{#...}`
fragment identifiers, you can inject missing anchor IDs directly into your Markdown headings.

### Add missing heading IDs in-place

Use this method to modify a Markdown file directly and add `{#anchor}` fragments where missing:

```java
MarkdownAnchorFixer.addMissingHeadingIdsInPlace(Paths.get("chapter-04.md"),config);
```

This will:

* Read all lines from the file
* Detect headings without fragment identifiers
* Generate consistent, slugified anchors (based on your `SlugifyConfig`)
* Append `{#...}` to headings in-place

### Behavior example

Given the input:

```markdown
### Exemple 1 : Élargir son vocabulaire
```

After running the method, it becomes:

```markdown
### Exemple 1 : Élargir son vocabulaire {#exemple-1-elargir-son-vocabulaire}
```

This ensures all TOC links or external references like `[#exemple-1-elargir-son-vocabulaire]` work reliably.

### Single-line testing

To test injection behavior for individual lines:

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

String input = "### Exemple 1 : Élargir son vocabulaire";
String result = MarkdownAnchorFixer.addMissingHeadingIdToLine(input, config);
System.out.

println(result);
// → "### Exemple 1 : Élargir son vocabulaire {#exemple-1-elargir-son-vocabulaire}"
```

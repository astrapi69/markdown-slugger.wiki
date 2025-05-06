## Overview

`MarkdownAnchorFixer` is a utility class for processing Markdown documents to ensure all headings have appropriate anchor IDs and to generate nested tables of contents (TOC) with normalized, slugified links. It also supports custom slugification rules including symbol and emoji normalization for print-safe or platform-specific output.

---

## Features

### ✅ Add Missing Heading IDs

Automatically adds `{#...}` anchor IDs to Markdown heading lines (`#` to `######`) that are missing them. Anchor IDs are derived from the heading text using a configurable slugification strategy.

```java
public static void addMissingHeadingIdsInPlace(Path path, SlugifyConfig config) throws IOException
```

* Reads Markdown file line-by-line
* Adds `{#slug}` if no anchor is present
* Overwrites the original file

### ✅ Generate Table of Contents (TOC)

Extracts headings and builds a nested TOC with links to each section.

```java
public static List<String> generateMarkdownToc(Path path, SlugifyConfig config) throws IOException
```

* Uses regex to find heading lines
* Applies slugify rules to create anchor links
* Preserves indentation for heading levels

### ✅ Regex-Free Heading Parser

Experimental method that builds the TOC and anchor logic without relying on regex.

```java
public static List<String> generateMarkdownTocWithoutRegex(List<String> lines, SlugifyConfig config)
```

---

## Slugification

Slugification is controlled via `SlugifyConfig` and includes:

* Replacement rules (e.g. `é → e`, `✓ → check`)
* Case normalization
* Accent removal
* Character stripping
* Dash collapsing

Example configuration:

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

## Testing Utilities

### Test Line Slug Conversion

```java
public static String addMissingHeadingIdToLine(String line, SlugifyConfig config)
```

Unit-testable method for checking single lines of Markdown.

```java
@Test
void testPromptAdviceLanguage() throws IOException {
    String line = "### \u2713 Conseils pour les prompts d'apprentissage de langue";
    String expected = "### \u2713 Conseils pour les prompts d'apprentissage de langue {#conseils-pour-les-prompts-dapprentissage-de-langue}";
    String result = MarkdownAnchorFixer.addMissingHeadingIdToLine(line, config);
    assertEquals(expected, result);
}
```

---

## Roadmap / TODO

* [ ] Add unit tests for all known broken edge cases
* [ ] Support alternative Markdown heading formats (e.g. Setext)
* [ ] Add undo/backup logic for file-safe operations
* [ ] CLI wrapper for batch-processing files
* [ ] GitHub Actions or Gradle plugin

---

## File Structure

* `MarkdownAnchorFixer.java` – main class
* `SlugifyConfig.java` – configuration for slugification
* `ReplacementRule.java` – emoji and character normalization
* `MarkdownAnchorFixerTest.java` – test coverage for all scenarios

---

## Authors

Maintained by [[Asterios Raptis](https://github.com/astrapi69)](https://github.com/astrapi69) with contributions by ChatGPT-assisted prompt engineering.

---

## License

MIT or Apache 2.0, depending on repository context
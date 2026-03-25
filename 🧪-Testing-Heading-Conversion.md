### Overview

The `markdown-slugger` library includes tools and helper methods to test how individual Markdown headings are
processed — especially useful for debugging slug generation and anchor injection.

---

## Why Use the Testing Utilities?

* Isolate issues in slug creation
* Validate special characters and emoji handling
* Check edge cases like duplicated headings or non-Latin scripts
* Automate regression testing for large content sets

---

## Example Test Case

You can write unit tests for a single Markdown heading line using `addMissingHeadingIdToLine`:

```java

@Test
void testPromptAdviceLanguage() {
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

    String line = "### Conseils pour les prompts d'apprentissage de langue";
    String expected = "### Conseils pour les prompts d'apprentissage de langue {#conseils-pour-les-prompts-dapprentissage-de-langue}";

    String result = MarkdownAnchorFixer.addMissingHeadingIdToLine(line, config);

    assertEquals(expected, result);
}
```

---

## In-Memory Processing (No File I/O)

To test what changes *would* happen without modifying any files, process lines directly in memory:

```java
// Generate slugs for a set of headings
List<String> headings = List.of("Getting Started", "Advanced Usage");
List<String> slugs = MarkdownAnchorFixer.convertToFragmentIds(headings, config);
// → ["getting-started", "advanced-usage"]

// Inject IDs into lines without writing to disk
List<String> lines = Files.readAllLines(Path.of("chapter-04.md"));
Set<String> ids = new HashSet<>(slugs);
List<String> updated = MarkdownAnchorFixer.addMissingHeadingIds(lines, ids, config);
```

---

## Batch Testing

Write a parameterized JUnit test using `@MethodSource` to ensure correctness across many edge cases:

```java
static Stream<Arguments> headingCases() {
    return Stream.of(
            Arguments.of("# Title", "# Title {#title}"),
            Arguments.of("## Titre en français", "## Titre en français {#titre-en-francais}"),
            Arguments.of("### Start here!", "### Start here! {#start-here}")
    );
}

@ParameterizedTest
@MethodSource("headingCases")
void testAnchorGeneration(String input, String expected) {
    String result = MarkdownAnchorFixer.addMissingHeadingIdToLine(input, config);
    assertEquals(expected, result);
}
```

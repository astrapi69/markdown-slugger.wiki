### Overview

The `markdown-slugger` library includes tools and helper methods to test how individual Markdown headings are processed — especially useful for debugging slug generation and anchor injection.

* * *

✅ Why Use the Testing Utilities?
--------------------------------

* Isolate issues in slug creation
    
* Validate special characters and emoji handling
    
* Check edge cases like duplicated headings or non-Latin scripts
    
* Automate regression testing for large content sets
    

* * *

🔧 Example Test Case
--------------------

You can write unit tests for a single Markdown heading line:

```java
@Test
void testPromptAdviceLanguage() throws IOException {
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

    String line = "### ✓ Conseils pour les prompts d'apprentissage de langue";
    String expected = "### ✓ Conseils pour les prompts d'apprentissage de langue {#conseils-pour-les-prompts-dapprentissage-de-langue}";

    List<String> processed = MarkdownAnchorFixer.addMissingHeadingIdsToLines(List.of(line), config);

    assertEquals(expected, processed.get(0));
}
```

* * *

🔁 Dry-Run Capability
---------------------

You can now test what changes _would_ happen without modifying any files:

```java
List<String> updatedLines = MarkdownAnchorFixer.addMissingHeadingIdsToLines(markdownLines, config);
```

* * *

🧪 Batch Testing
----------------

Write a parameterized JUnit test using CSV or Markdown lines to ensure correctness across many edge cases:

```java
@ParameterizedTest
@CsvSource({
    "'# Title', '# Title {#title}'",
    "'## Titre en français', '## Titre en français {#titre-en-francais}'",
    "'### ✅ Start here!', '### ✅ Start here! {#start-here}'"
})
void testAnchorGeneration(String input, String expected) {
    List<String> result = MarkdownAnchorFixer.addMissingHeadingIdsToLines(List.of(input), config);
    assertEquals(expected, result.get(0));
}
```

* * *

Would you like to continue with a **CLI Usage** or **Advanced Topics** wiki page next?
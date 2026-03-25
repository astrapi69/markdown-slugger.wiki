# Slugify Configuration

The `SlugifyConfig` class in `markdown-slugger` allows full control over how heading texts are transformed into
URL-friendly fragment IDs. This configuration is crucial for generating consistent and compatible anchor IDs across
platforms (e.g., GitHub, Pandoc, EPUB).

---

## Fields in `SlugifyConfig`

| Field                    | Description                                                                |
|--------------------------|----------------------------------------------------------------------------|
| `replacementRules`       | A list of `ReplacementRule` used to replace specific characters or emojis  |
| `toLowerCase`            | Convert the slug to lowercase                                              |
| `stripNonAlphanumeric`   | Remove all characters except letters and numbers (after replacement phase) |
| `removeAccents`          | Normalize and remove accented characters (e.g., é → e)                     |
| `collapseDashes`         | Collapse multiple `-` into a single one                                    |
| `whitespaceReplacement`  | Replace spaces with this character (commonly `-` or `_`)                   |
| `trimEdges`              | Trim leading and trailing dashes                                           |
| `allowedCharactersRegex` | Whitelist regex for allowed characters in final output                     |

---

## Example Configuration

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

This configuration:

- Transforms emojis and special characters using the default replacement rules
- Converts everything to lowercase
- Removes accents and non-alphanumeric characters
- Normalizes whitespace and removes edge dashes

---

## Custom Emoji Replacement

To support emoji/symbol-to-text mapping, construct `ReplacementRule` directly:

```java
List<ReplacementRule> customRules = List.of(
        new ReplacementRule("\u2705", "check", false),
        new ReplacementRule("\u2728", "sparkle", false),
        new ReplacementRule("\u26a1", "zap", false)
);

SlugifyConfig config = SlugifyConfig.builder()
        .replacementRules(customRules)
        .toLowerCase(true)
        .stripNonAlphanumeric(true)
        .build();
```

Or using the builder:

```java
ReplacementRule rule = ReplacementRule.builder()
        .pattern("\u2705")
        .replacement("check")
        .regex(false)
        .build();
```

---

## Testing and Fine-Tuning

You can use unit tests to validate expected outputs:

```java

@Test
void testSlugConversion() {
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
    String heading = "Conseils pour les prompts d'apprentissage de langue";
    String expected = "conseils-pour-les-prompts-dapprentissage-de-langue";
    assertEquals(expected, SlugifyExtensions.slugify(heading, config));
}
```

Use this approach to validate multilingual and emoji-heavy headings.

---

## Preset Ideas (WIP)

We plan to add prebuilt configurations for:

- GitHub-compatible slugs
- Pandoc-style fragments
- EPUB-friendly anchors
- SEO-optimized URLs

Pull requests are welcome!

---

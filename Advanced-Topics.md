### Overview

This section covers deeper features and design considerations when using **markdown-slugger**.

---

## Custom Slug Strategies

While the default `SlugifyConfig` works for many use cases, you can define your own slug strategy by implementing the
`SlugStrategy` interface.

### Example

```java
public class CustomSlugStrategy implements SlugStrategy {
    @Override
    public String toSlug(String heading) {
        return heading.trim().toUpperCase().replace(" ", "_");
    }
}
```

Pass it into your `MarkdownProcessor` pipeline:

```java
MarkdownProcessor processor = MarkdownProcessor.defaultPipeline(new CustomSlugStrategy());
```

---

## Extending the Pipeline

`MarkdownProcessor` supports composable processing steps. You can build custom pipelines using your own steps.

### Example

```java
MarkdownProcessor processor = new MarkdownProcessor();
processor.

addStep(new HeadingExtractor())
        .

addStep(new CustomTocGenerator())
        .

addStep(new AnchorIdInjector());
```

Or use the Lombok builder directly:

```java
MarkdownProcessor processor = MarkdownProcessor.builder()
        .step(new HeadingExtractor())
        .step(new CustomTocGenerator())
        .step(new AnchorIdInjector())
        .build();
```

You can reuse, replace, or omit built-in steps as needed.

---

## Working with GitHub-style Anchors

If you're targeting GitHub-style heading links, configure your `SlugifyConfig` accordingly:

```java
SlugifyConfig githubStyle = SlugifyConfig.builder()
        .toLowerCase(true)
        .removeAccents(true)
        .stripNonAlphanumeric(true)
        .whitespaceReplacement("-")
        .collapseDashes(true)
        .build();
```

This mimics the behavior of GitHub's Markdown rendering engine.

---

## EPUB Compatibility

To avoid EPUBCheck issues like `RSC-012`, `markdown-slugger` injects `{#anchor}` IDs for every heading. This ensures
compatibility with Pandoc conversions.

Make sure to call `AnchorIdInjector` as part of your processing pipeline.

---

## Preview TOC Without Modifying Files

Use `addMissingHeadingIds(Path, SlugifyConfig)` to get the updated content as a `String` without writing back to disk,
or process lines in memory:

### Example

```java
MarkdownContext ctx = new MarkdownContext();
ctx.

setOriginalContent(Files.readString(Path.of("chapter-04.md")));
        processor.

process(ctx);

// Preview the generated TOC
System.out.

println(ctx.getToc());

// Preview the processed lines with injected anchor IDs
        ctx.

getProcessedLines().

forEach(System.out::println);
```

This is useful for testing, previewing, or CI pipelines.

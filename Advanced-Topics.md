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
    public String toFragmentId(String heading) {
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
MarkdownProcessor processor = new MarkdownProcessor.Builder()
        .addStep(new HeadingExtractor())
        .addStep(new CustomTocGenerator())
        .addStep(new AnchorIdInjector())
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

## Dry-Run Support

Use the `MarkdownContext.dryRun = true` flag if you want to preview TOCs or anchor changes without modifying the
original content.

### Example

```java
MarkdownContext ctx = new MarkdownContext();
ctx.dryRun =true;
ctx.originalContent =Files.

readString(Path.of("chapter-04.md"));
        processor.

process(ctx);
System.out.

println(ctx.result);
```

This is useful for testing, previewing, or CI pipelines.

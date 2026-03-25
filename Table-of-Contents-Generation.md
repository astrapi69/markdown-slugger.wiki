🧭 Working with TOCs
--------------------

The **markdown-slugger** library allows you to easily generate nested Markdown tables of contents (TOCs) from any file
or string.

### ✅ Generate a TOC from a file

```java
List<String> toc = MarkdownAnchorFixer.generateMarkdownToc(Paths.get("chapter-04.md"), config);
toc.

forEach(System.out::println);
```

This reads the Markdown file, detects all heading lines, generates a slugified anchor for each, and returns a
well-indented TOC with clickable links.

### 🪄 Generate TOC without regex

If performance or regex edge cases matter, use the alternative:

```java
List<String> lines = Files.readAllLines(Paths.get("chapter-04.md"));
List<String> toc = MarkdownAnchorFixer.generateMarkdownTocWithoutRegex(lines, config);
```

This version uses manual parsing instead of regex and is more tolerant of unusual characters like emojis or symbols.

### 🧪 Test individual lines

You can also test TOC generation for individual headings, useful in unit tests:

```java
String line = "### ✎ Exemple 1 : Élargir son vocabulaire";
List<String> toc = MarkdownAnchorFixer.generateMarkdownTocWithoutRegex(List.of(line), config);
System.out.

println(toc.get(0)); // prints "- [Exemple 1 : Élargir son vocabulaire](#exemple-1-elargir-son-vocabulaire)"
```

### Overview

In performance-critical or restricted environments, regular expressions can introduce overhead or complexity. `markdown-slugger` offers a **regex-free** alternative for parsing and processing Markdown headings.

* * *

🔍 When to Use Regex-Free Mode
------------------------------

* You want faster processing on large Markdown files
    
* You need simpler, more maintainable parsing logic
    
* You're running in environments with limited regex support (e.g., certain embedded systems)
    

* * *

🚫 No Regex? No Problem
-----------------------

The method `generateMarkdownTocWithoutRegex(...)` provides a faster and simpler alternative to traditional heading detection with regex:

```java
List<String> lines = Files.readAllLines(Paths.get("chapter-04.md"));
List<String> toc = MarkdownAnchorFixer.generateMarkdownTocWithoutRegex(lines, config);
```

This works purely by checking for leading `#` characters and parsing the remainder as heading text.

* * *

✅ Output Example
----------------

Given the input line:

```markdown
### ✎ Exemple 1 : Élargir son vocabulaire
```

The output TOC entry will be:

```markdown
    - [✎ Exemple 1 : Élargir son vocabulaire](#exemple-1-elargir-son-vocabulaire)
```

* * *

🧪 Integration with Other Features
----------------------------------

The regex-free mode integrates seamlessly with:

* `SlugifyConfig` for custom replacements
    
* In-place heading anchor injection
    
* Line-level unit testing
    

# Troubleshooting markdown-slugger

Having issues with `markdown-slugger`? Here's a guide to common problems and how to solve them.

---

## ❓ Nothing happens when running the processor

**Symptoms:** Output is empty or unchanged.

**Fix:**

* Check that the input file is being read correctly
* Make sure your pipeline includes the steps you expect (e.g., `TocGenerator`, `AnchorIdInjector`)
* Confirm `MarkdownContext.originalContent` is not `null`

---

## ❌ Broken or missing anchor links

**Symptoms:** TOC links don’t work in output.

**Fix:**

* Ensure `AnchorIdInjector` is part of your pipeline
* Slugify config must be consistent between TOC and anchor generation
* Check that headings aren’t duplicated (which causes conflicting slugs)

---

## 🧪 Unit test fails for a single heading line

**Symptoms:** Expected slug or output doesn’t match

**Fix:**

* Use `MarkdownAnchorFixer.generateMarkdownTocWithoutRegex()` for better control
* Confirm that the emoji or special character is replaced as expected (adjust your `SlugifyConfig`)

---

## 🧼 Unexpected characters in anchor ID

**Symptoms:** Anchor includes accents or symbols

**Fix:**

* Use `removeAccents(true)` and `stripNonAlphanumeric(true)` in your `SlugifyConfig`
* Check your `allowedCharactersRegex` to allow only desired characters

---

## 📚 Markdown file is overwritten incorrectly

**Symptoms:** Headings are malformed or lost

**Fix:**

* Always backup your file before using `addMissingHeadingIdsInPlace`
* Validate your headings using the `extractHeadingsWithoutHashes()` method

---

## 🛠 Still need help?

* [Open an Issue](https://github.com/astrapi69/markdown-slugger/issues/new)
<html><head></head><body><h1>Slugify Configuration</h1>
<p>The <code inline="">SlugifyConfig</code> class in <code inline="">markdown-slugger</code> allows full control over how heading texts are transformed into URL-friendly fragment IDs. This configuration is crucial for generating consistent and compatible anchor IDs across platforms (e.g., GitHub, Pandoc, EPUB).</p>
<hr>
<h2>🔧 Fields in <code inline="">SlugifyConfig</code></h2>

 Field                  | Description                                                                
------------------------|----------------------------------------------------------------------------
 replacementRules       | A list of ReplacementRule used to replace specific characters or emojis    
 toLowerCase            | Convert the slug to lowercase                                              
 stripNonAlphanumeric   | Remove all characters except letters and numbers (after replacement phase) 
 removeAccents          | Normalize and remove accented characters (e.g., é → e)                     
 collapseDashes         | Collapse multiple - into a single one                                      
 whitespaceReplacement  | Replace spaces with this character (commonly - or _)                       
 trimEdges              | Trim leading and trailing dashes                                           
 allowedCharactersRegex | Whitelist regex for allowed characters in final output                     

<hr>
<h2>✅ Example Configuration</h2>
<pre><code class="language-java">SlugifyConfig config = SlugifyConfig.builder()
    .replacementRules(SlugifyConfig.DEFAULT_REPLACEMENT_RULES)
    .toLowerCase(true)
    .stripNonAlphanumeric(true)
    .removeAccents(true)
    .collapseDashes(true)
    .whitespaceReplacement("-")
    .trimEdges(true)
    .allowedCharactersRegex("[^a-z0-9\\s-]")
    .build();
</code></pre>
<p>This configuration:</p>
<ul>
<li>
<p>Transforms emojis (e.g. ✅ → check) using defaults</p>
</li>
<li>
<p>Converts everything to lowercase</p>
</li>
<li>
<p>Removes accents and special characters</p>
</li>
<li>
<p>Normalizes whitespace and removes edge dashes</p>
</li>
</ul>
<hr>
<h2>✍ Custom Emoji Replacement</h2>
<p>To support emoji/symbol-to-text mapping:</p>
<pre><code class="language-java">List&lt;ReplacementRule&gt; customRules = List.of(
    ReplacementRule.of("\u2705", "check"),
    ReplacementRule.of("\u2728", "sparkle"),
    ReplacementRule.of("\u26a1", "zap")
);

SlugifyConfig config = SlugifyConfig.builder()
.replacementRules(customRules)
.toLowerCase(true)
.stripNonAlphanumeric(true)
.build();
</code></pre>
<hr>
<h2>🔬 Testing and Fine-Tuning</h2>
<p>You can use unit tests to validate expected outputs:</p>
<pre><code class="language-java">@Test
void testSlugConversion() {
    Slugify slugify = new Slugify(config);
    String heading = "### ✅ Conseils pour les prompts d'apprentissage de langue";
    String expected = "conseils-pour-les-prompts-dapprentissage-de-langue";
    assertEquals(expected, slugify.slugify(heading));
}
</code></pre>
<p>Use this approach to validate multilingual and emoji-heavy headings.</p>
<hr>
<h2>🧠 Preset Ideas (WIP)</h2>
<p>We plan to add prebuilt configurations for:</p>
<ul>
<li>
<p>GitHub-compatible slugs</p>
</li>
<li>
<p>Pandoc-style fragments</p>
</li>
<li>
<p>EPUB-friendly anchors</p>
</li>
<li>
<p>SEO-optimized URLs</p>
</li>
</ul>
<p>Pull requests are welcome!</p>
<hr>
</body></html>

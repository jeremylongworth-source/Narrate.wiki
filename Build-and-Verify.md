# Build and verify a report

1. Open [the sample definition](https://github.com/jeremylongworth-source/Narrate/blob/main/examples/review/definition.json). Keep [its evidence file](https://github.com/jeremylongworth-source/Narrate/blob/main/examples/review/count.json) beside it.
2. Choose **Check definition** to validate the definition and pinned sources. Use **Preview** to open a temporary copy in your browser.
3. Choose **Export HTML** and select a new filename. The sample shows **17 observed items** and an **Unknown** expected count.
4. Choose **Verify HTML** and select the export. The app reports a match and its SHA-256 digest.

For a new report, start a draft in the evidence folder, add a JSON source and at least one claim per source, and save the definition. Use **Set title** to apply a new title before saving. Review the generated report and the relevance of the source values before sharing it.

## Follow a claim to its source

In the exported HTML, press **Tab** to move between source links and
**Enter** to follow a link to its entry under **Sources**. The entry lists
the record ID, payload SHA-256, and validation level. Use your browser's
Back command to return to the claim section.

[Back to the wiki home](Home)

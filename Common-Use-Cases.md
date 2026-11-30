# Common use cases

Use Narrate when a review audience needs an HTML report that points back to specific values in local JSON evidence.

## Share a stock-count summary

An operations analyst needs to share what was counted and where comparison data is missing. Open the included definition, keep its evidence file beside it, and export HTML. The sample shows **17 observed items** and an **Unknown** expected count. Use the report to explain which value is still needed before drawing a conclusion. [Build and verify a report](Build-and-Verify)

## Add a specific measurement to a quality review

A quality analyst has a JSON file with measurements and wants the report to cite a single value. Add the file as a source and give the claim a plain-language label. Enter the JSON Pointer to the value, such as `/result/count` for a count nested under `result`. Save the definition and preview it to check the claim. [Sources and claims](Sources-and-Claims)

## Check a report before distributing it

A report owner wants to confirm that an existing HTML file still matches the version prepared for review. Open the saved definition with its pinned evidence and choose **Verify HTML**. A match confirms that Narrate can regenerate the same HTML from those inputs. If the evidence changes, confirm which version you intend to report before creating a fresh export. [Build and verify a report](Build-and-Verify)

[Back to the wiki home](Home)

# Sources and claims

A definition stores the title and report metadata, relative source paths, their SHA-256 pins, and the claims to include. Keep the sources inside the definition directory, preserving the relative paths.

| Pointer | Selects |
|---|---|
| `/observed` | A top-level property named `observed`. |
| `/result/count` | The `count` property nested under `result`. |
| `/items/0/name` | The first item's `name` property. |

Start pointers with a slash. Inside a segment, encode a literal slash as `~1` and a literal tilde as `~0`. A claim can select a string, integer, Boolean, or null. Missing paths and null values appear as **Unknown**. To report multiple values, add separate claims instead of pointing at an entire array or object.

If a source digest mismatches, confirm which version is intended. Restore the original source for replay, or create a new definition with a pin for the updated evidence if the report should change.

[Back to the wiki home](Home)

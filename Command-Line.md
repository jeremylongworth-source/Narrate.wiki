# Command line

```powershell
python -B reportforge.py check examples/review/definition.json
python -B reportforge.py build examples/review/definition.json report.html
python -B reportforge.py verify examples/review/definition.json report.html
```

`check` reports the digest of the HTML that would be generated. `build` writes a new HTML file. `verify` regenerates the expected bytes and compares them with the supplied file. A manually edited export can fail replay even if it looks the same in a browser. Keep the original definition, evidence, and HTML if the report needs to be reproducible.

[Back to the wiki home](Home)

# PDF Active-Content Proof-of-Concept Files

This repository contains two benign PDF proof-of-concept files for demonstrating JavaScript execution in PDF viewers.

- `orwa_hidden_js_poc.pdf` opens an alert containing `OrwaGodfather`.
- `pdf_js_poc_obfuscated.pdf` opens an alert containing the document URL host.

These files only call `app.alert()` and do not download, execute, or modify any system resources. Open them only in an isolated test environment.

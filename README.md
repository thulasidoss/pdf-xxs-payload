# PDF Active-Content Proof-of-Concept Files

This repository contains benign PDF proof-of-concept files for demonstrating JavaScript execution and PDF viewer environment access.

- `orwa_hidden_js_poc.pdf` opens an alert containing `OrwaGodfather`.
- `pdf_js_poc_obfuscated.pdf` opens an alert containing the document URL host.
- `pdf_storage_probe.pdf` reports the document host, storage API availability, document/window availability, and PDF viewer details.
- `pdf_storage_probe-1.pdf` reports the same basic environment plus availability checks for `fetch`, `XMLHttpRequest`, `WebSocket`, `Image`, `self`, and `globalThis`.
- `pdf_storage_probe-2.pdf` reports the information from the basic and extended probes plus checks for Node.js-style and WebAssembly globals such as `require`, `process`, `module`, `Deno`, `Bun`, and `WebAssembly`.

These files only call `app.alert()` and do not download, execute, or modify any system resources. Open them only in an isolated test environment.

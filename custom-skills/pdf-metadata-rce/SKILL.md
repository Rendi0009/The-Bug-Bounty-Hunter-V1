---
name: pdf-metadata-rce
description: Use when testing file uploads in bounty hunting — inject payloads into PDF metadata fields (title, author, description, filename) where developers sanitize extensions but forget metadata, and work toward RCE.
---

# RCE via PDF metadata (file upload)

Tip shared by the user 6 Dec 2026 (DarkShadow). The core observation: in file upload, developers focus on **extension sanitization** and forget the **metadata** — title, author, description, filename, and other embedded fields. That is where the payload goes.

## Technique

1. Take a valid PDF and inject payloads into its metadata fields (Title, Author, Subject, Keywords, Description) — e.g. with `exiftool` — plus the filename itself.
2. Upload it and watch the response: trigger errors on purpose (malformed metadata, oversized fields, unexpected characters) — error messages leak parser details and handling paths.
3. Fuzz the metadata fields: command-injection sequences, template/SSTI syntax, XSS, path traversal, XXE-style entities where the parser supports them.
4. Test **blind** payloads too (out-of-band callbacks, e.g. Burp Collaborator) for cases where nothing is reflected.
5. Goal: the backend parses the metadata unsafely (shelling out to a parser, reflecting it into a page/command, or logging it into a vulnerable sink) → RCE.

## Why it works

The upload filter checks the extension (`.pdf` — allowed) and maybe the magic bytes, then hands the file to a parser (ImageMagick, exiftool, a PDF library, a thumbnailer). If that parser or any downstream handling trusts the metadata, the payload executes in a context the extension check never saw.

## Complements

Pairs with the `penetration-list` skill (`02_File_Upload` folder — upload payloads and disguised-shell material) and the `spa-api-recon` skill (map the upload endpoint first: which fields exist, what the response returns).

## Rules

- Only test in-scope targets, with your own accounts, under the program's rules. Uploads that execute code are high-impact — confirm scope first.
- Metadata payloads are still payloads: never include real credentials or data from other users; blind callbacks go to your own Collaborator/server only.
- A parser error or a reflected field is a lead, not a finding — prove execution (or the concrete impact) before reporting.

# Notara v1 Specification

This document preserves the historical Notara v1 specification.

## Status

This document defines version 1 of the Notara file format.

Notara v1 is a minimal, plain-text document format. This specification is
normative for Notara v1 readers and writers.

## Purpose

Notara is a minimal text document format for plain written content.

The format is designed to be readable without specialized software and easy to
create or inspect with any ordinary text editor.

## Goals

- Human-readable
- Easy to create with any text editor
- Stable and simple enough to implement without ambiguity

## Non-goals

Notara v1 does not define or support:

- Rich text
- Structured metadata
- Styling or layout
- Embedded media or attachments
- Compression
- Encryption
- Checksums
- Binary packaging

## Identifiers

- Format name: `Notara`
- Format version: `v1`
- Primary file extension: `.notara`
- Google Docs-compatible filename alias: `.notara.txt`
- Provisional media type: `text/notara; charset=utf-8`

The media type above is project-defined for Notara v1. It is not an
IANA-registered media type.

When a Notara v1 document is distributed using the `.notara.txt` filename
alias for Google Docs or Google Drive workflows, `text/plain; charset=utf-8`
may be used as a compatibility transport type. This transport choice does not
change the format semantics; the file body remains Notara v1 plain text.

## File Model

A Notara v1 file is plain UTF-8 text.

The entire contents of the file are the document body. The format does not use
headers, front matter, footers, delimiters, or embedded version markers.

No metadata fields are defined by the format. A consumer must treat the file
contents as document text only.

## Filename Interoperability

Notara v1 defines two standardized filename forms:

- `.notara` is the canonical native filename form.
- `.notara.txt` is the standardized Google Docs-compatible filename form.

Both filename forms contain identical Notara v1 content. Renaming a valid file
between `.notara` and `.notara.txt` is lossless and does not change the
document body, version, or validity.

No headers, wrappers, metadata fields, or conversion markers are added to a
file for compatibility with the `.notara.txt` alias.

## Normative Rules

The following requirements define a valid Notara v1 file.

### Encoding

- The file must be encoded as UTF-8.
- A UTF-8 byte order mark (BOM) must not be present.
- The NUL byte must not appear anywhere in the file.

### Structure

- The file body is the complete document.
- An empty file is valid.
- No required header is allowed or expected.
- No required metadata is allowed or expected.
- No markup syntax is defined.

### Filenames

- File validity is determined by the content rules in this specification, not
  by filename alone.
- A valid Notara v1 document body may be stored using either the `.notara` or
  `.notara.txt` filename form.
- The `.txt` extension by itself is not a standardized Notara v1 filename.

### Newlines

- Writers must use LF (`\n`) as the canonical line ending.
- Readers should accept both LF (`\n`) and CRLF (`\r\n`) line endings.

### Whitespace

- Spaces, tabs, and line breaks are part of the document content.
- Readers must preserve literal text content as plain text.
- Consumers must not infer styling, structure, or metadata from whitespace
  alone beyond the literal presence of line breaks and characters.

### Version Signaling

The Notara version is defined by the applicable specification document, not by
text embedded in the file itself.

## Valid Examples

These examples are valid Notara v1 documents.

### Empty Document

Files: `examples/archive/v1/empty.notara`, `examples/archive/v1/empty.notara.txt`

These files have zero bytes and represent an empty document body.

### Single-Line Document

Files: `examples/archive/v1/hello.notara`, `examples/archive/v1/hello.notara.txt`

```text
Hello from Notara.
```

### Multiline Document

Files: `examples/archive/v1/multiline.notara`,
`examples/archive/v1/multiline.notara.txt`

```text
Notara is plain text.

Each line is part of the document body.
Paragraph breaks are preserved exactly.
```

## Invalid Cases

The following inputs are invalid Notara v1 files:

- A file encoded as UTF-16
- A file containing arbitrary non-UTF-8 byte sequences
- A file with a UTF-8 BOM
- A file containing one or more NUL bytes

## Conformance

### Writer Conformance

A writer is conformant with Notara v1 if it:

- emits files using the `.notara` extension when producing native Notara
  documents
- emits files using the `.notara.txt` filename form when targeting Google
  Docs-compatible workflows
- encodes output as UTF-8
- does not write a BOM
- does not write NUL bytes
- uses LF line endings
- treats the entire file as document text

### Reader Conformance

A reader is conformant with Notara v1 if it:

- accepts valid UTF-8 Notara files
- recognizes both `.notara` and `.notara.txt` if it validates or filters by
  filename extension
- rejects files that contain a BOM
- rejects files that contain NUL bytes
- preserves the document body as plain text
- accepts both LF and CRLF input line endings
- does not assign different semantics based on whether an approved file uses
  `.notara` or `.notara.txt`

## Acceptance Scenarios

The following scenarios should be treated as acceptance criteria for Notara v1:

- `examples/archive/v1/empty.notara` is valid and represents an empty
  document.
- `examples/archive/v1/empty.notara.txt` is valid and represents an empty
  document.
- `examples/archive/v1/hello.notara` is valid and renders as exactly one line
  of text.
- `examples/archive/v1/hello.notara.txt` is valid and renders identically to
  `examples/archive/v1/hello.notara`.
- `examples/archive/v1/multiline.notara` is valid and preserves paragraph
  breaks exactly.
- `examples/archive/v1/multiline.notara.txt` is valid and preserves paragraph
  breaks exactly.
- Renaming a valid `.notara` file to `.notara.txt` does not change validity or
  body content.
- A UTF-8 file with LF line endings is valid.
- A UTF-8 file with CRLF line endings is accepted by readers.
- A file containing a BOM is invalid.
- A file containing a NUL byte is invalid.
- A file encoded as UTF-16 is invalid.
- A file containing arbitrary non-UTF-8 bytes is invalid.
- Consumers must not infer metadata, styling, or semantic structure from the
  text.
- Consumers must not infer metadata, styling, or document structure from the
  `.notara.txt` compatibility alias.
- Google Docs compatibility is a filename and transport interoperability rule;
  the Notara body format remains unchanged.

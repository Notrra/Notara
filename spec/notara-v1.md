# Notara v1 Specification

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
- Provisional media type: `text/notara; charset=utf-8`

The media type above is project-defined for Notara v1. It is not an
IANA-registered media type.

## File Model

A Notara v1 file is plain UTF-8 text.

The entire contents of the file are the document body. The format does not use
headers, front matter, footers, delimiters, or embedded version markers.

No metadata fields are defined by the format. A consumer must treat the file
contents as document text only.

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

File: `examples/empty.notara`

This file has zero bytes and represents an empty document body.

### Single-Line Document

File: `examples/hello.notara`

```text
Hello from Notara.
```

### Multiline Document

File: `examples/multiline.notara`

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

- emits files using the `.notara` extension when producing Notara documents
- encodes output as UTF-8
- does not write a BOM
- does not write NUL bytes
- uses LF line endings
- treats the entire file as document text

### Reader Conformance

A reader is conformant with Notara v1 if it:

- accepts valid UTF-8 Notara files
- rejects files that contain a BOM
- rejects files that contain NUL bytes
- preserves the document body as plain text
- accepts both LF and CRLF input line endings

## Acceptance Scenarios

The following scenarios should be treated as acceptance criteria for Notara v1:

- `examples/empty.notara` is valid and represents an empty document.
- `examples/hello.notara` is valid and renders as exactly one line of text.
- `examples/multiline.notara` is valid and preserves paragraph breaks exactly.
- A UTF-8 file with LF line endings is valid.
- A UTF-8 file with CRLF line endings is accepted by readers.
- A file containing a BOM is invalid.
- A file containing a NUL byte is invalid.
- A file encoded as UTF-16 is invalid.
- A file containing arbitrary non-UTF-8 bytes is invalid.
- Consumers must not infer metadata, styling, or semantic structure from the
  text.

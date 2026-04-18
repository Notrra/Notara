# Notara

Notara is an open, minimal plain-text document format standard.

Version 2 defines a deliberately small file type for plain written content:

- standardized extension: `.notara`
- encoding: UTF-8
- structure: the entire file is the document body
- metadata: none
- markup: none

Notara v2 is documentation-first. This repository defines the current format
and includes canonical example files.

## Current Specification

See [spec/notara-v2.md](spec/notara-v2.md) for the normative definition of the
current format.

## Current Examples

See the files in [examples/](examples/) for valid Notara v2 documents:

- `empty.notara`
- `hello.notara`
- `multiline.notara`

## Migration From v1

Renaming a v1 file from `*.notara.txt` to `*.notara` is byte-for-byte lossless.
Only the filename changes; the document body format does not.

## Archived v1

Notara v1 is preserved as a historical specification that standardized both
`.notara` and `.notara.txt`.

- Archived spec pointer: [spec/notara-v1.md](spec/notara-v1.md)
- Historical spec text: [spec/archive/notara-v1.md](spec/archive/notara-v1.md)
- Historical examples: [examples/archive/v1/](examples/archive/v1/)

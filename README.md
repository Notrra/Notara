# Notara

Notara is an open, minimal plain-text document format standard.

Version 1 defines a deliberately small file type for plain written content:

- primary extension: `.notara`
- Google Docs-compatible alias: `.notara.txt`
- encoding: UTF-8
- structure: the entire file is the document body
- metadata: none
- markup: none

Notara v1 is documentation-first. This repository defines the format and
includes canonical example files.

The `.notara.txt` alias exists for interoperability with tools that recognize
`.txt` but not custom plain-text extensions. See the specification for the
normative rules.

## Specification

See [spec/notara-v1.md](spec/notara-v1.md) for the normative format
definition.

## Examples

See the files in [examples/](examples/) for valid Notara v1 documents:

- `empty.notara`
- `empty.notara.txt`
- `hello.notara`
- `hello.notara.txt`
- `multiline.notara`
- `multiline.notara.txt`

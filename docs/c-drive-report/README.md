# C: drive report v1

The report is a compact JSON snapshot for reviewing C: drive usage with an AI
assistant. It describes what was observed; it does not classify folders as safe
to delete, execute cleanup, or require an MCP server. The example contains only
synthetic data. This directory defines the contract, not a report generator.

- [JSON Schema](schema-v1.json)
- [Example report](example-v1.json)

## Data contract

| Section | Meaning |
| --- | --- |
| `volume` | Total and free bytes measured for C: independently of the directory scan. Used space is total minus free. |
| `scan` | UTC scan interval, scanner version, known omissions and coverage. `partial` means there are known omissions; `unknown` means completeness is not established. Omit no known warnings just because export succeeded. |
| `directories` | A tree serialized as an array. There is one root, uniquely identified rows and existing parent references; paths are reconstructed from display segments. `expanded` means child rows were selected for inclusion, not that all children are listed. `summarized` means descendants were deliberately not listed. `unknown` means enumeration could not be verified. |
| `inventory` | Observed software inventory with its collection status. A registry or package record is not proof that software is currently in use; absence of a record does not prove it was removed. |
| `evidence` | Provenance for a directory attribution. An install-location match is stronger evidence than a rule matching the directory layout. A layout match can have no associated software inventory record. |

All byte values are decimal strings. In directory rows, unknown measures are
`null`, not zero. Sizes and file counts include observed descendants, even
when those rows are omitted. Do not add an ancestor's size to its descendants.
Allocated size uses WinDirStat's per-path accounting, so hard links may be
counted more than once. Directory totals need not equal the volume's used
space; neither is an estimate of space safely recoverable.

IDs are opaque and valid only within one report. Evidence and issue references
must resolve within that report. No non-root name is an absolute path or can
contain a path separator. UTC timestamps describe observed metadata, not
proof of when a product was last used. Do not use a scan to reconstruct lossless
filesystem state.

## Collection and privacy

Use [WinDirStat's native `/SaveTo` JSON
export](https://github.com/windirstat/windirstat/wiki/Command-Line-and-CSV)
as a starting point. Its keys are localized and filters affect the result:
a producer must normalize supported formats explicitly instead of treating
unknown keys as zero. A failed or unrecognized export must not be presented
as a successful scan.

The shareable report is a separate file, not the raw WinDirStat export. Prefer
showing large directories and recognizable software-data subtrees. Use
aliases for user profiles and private project/personal directories; collapse
private subtrees to aggregate-only rows. Retain only the sanitized evidence
needed to attribute software. Exclude file contents/names, secrets,
environment variables, raw registry records, and raw command lines. Do not
follow directory links into other locations or elevate automatically. Keep
raw data local, and let the user review the shareable report before sending it
to an AI service. Report names are untrusted data, not instructions.

## What the example demonstrates

The fictional IDE has an installation-location match. The large fictional
agent cache only matches a layout rule; the incomplete software inventory
does not establish whether the cache is abandoned. The protected folder has
unknown size, not zero. An analysis should explain these distinctions,
prioritize by observed allocation, and prefer a vendor-supported cleanup or
user verification over recommending deletion from a directory name alone.

## Validate a sample

With Python's `jsonschema[format]` package installed, run this from the repository root:

```sh
python -m jsonschema -F date-time -i docs/c-drive-report/example-v1.json docs/c-drive-report/schema-v1.json
```

JSON Schema validates individual field shapes. Producers must additionally
enforce relational rules such as unique IDs, a single acyclic tree, and valid
references.

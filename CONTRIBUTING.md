# Contributing

Contributions to this repository are contributions to the IETF and are
subject to the policies in [BCP 78](https://www.rfc-editor.org/info/bcp78)
and [BCP 79](https://www.rfc-editor.org/info/bcp79). See also
[LICENSE.md](LICENSE.md).

## Documents and modules

| | Draft | Module | Scope |
|---|---|---|---|
| (1) | `draft-yoon-bpm-pm-collection.md` | `ietf-pm-collection` | Core, technology-neutral |
| (2) | `draft-yoon-bpm-pm-capabilities.md` | `ietf-pm-capabilities` | Core, technology-neutral |
| (3) | `draft-yoon-ccamp-pm-streaming.md` | `ietf-pm-parameters` | Transport-specific |

- (2) and (3) import (1). (3) does not import (2).
- The core documents (1) and (2) do not refer to (3) or to any other
  technology-specific document, including in examples. Examples in the
  core documents use the `example-pm-parameters` module.
- Technology-specific parameters and profiles belong in (3), not in the
  core documents.

## Source of truth

- The files in `yang/` are the only source of the modules. The drafts
  pull them in with `{::include}`; do not paste module text into a draft.
- The tree diagrams are inline in the drafts. Regenerate and update them
  whenever the module structure changes.
- `yang/deps/` holds copies of published modules. Do not edit them.
- Build output (`*.xml`, `*.txt`, `*.html`, `*.pdf`) is not committed.

## Making a change

1. Update `main`, then create a branch. Do not commit directly to `main`.
2. Keep one topic per branch and pull request.
3. If a module changes, update in the same pull request:
   - the `revision` statement of the module
   - the tree diagram
   - the affected text and examples in all three drafts
   - the Security and IANA Considerations, if affected
4. Run the checks below.
5. Add an entry to [CHANGES.md](CHANGES.md) that says what changed and why.
6. Open a pull request.

When renaming a module, node or draft, also check the figures and
tables: a name can be split across two lines and be missed by a search.

## Checks

Requires `pyang`, `kramdown-rfc` and `xml2rfc`.

Validate the modules:

```
pyang -p yang -p yang/deps --ietf --max-line-length 69 yang/ietf-pm-collection.yang
pyang -p yang -p yang/deps --ietf --max-line-length 69 yang/ietf-pm-capabilities.yang
pyang -p yang -p yang/deps --ietf --max-line-length 69 yang/ietf-pm-parameters.yang
```

Generate a tree diagram:

```
pyang -p yang -p yang/deps -f tree --tree-line-length 69 yang/ietf-pm-collection.yang
```

Build a draft:

```
kramdown-rfc draft-yoon-bpm-pm-collection.md > draft-yoon-bpm-pm-collection.xml
xml2rfc draft-yoon-bpm-pm-collection.xml --text --html
```

## Style

- Follow [RFC 9907](https://www.rfc-editor.org/info/rfc9907) for YANG
  modules and the documents that contain them.
- Cite ITU-T G.7710 without clause numbers.
- Keep figures, trees and examples within 72 columns.
- Keep `-latest` in `docname`. Submitted versions are marked with tags.

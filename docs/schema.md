---
title: "Schema — lects.yml and codemap.yml, field by field"
---

# Schema — lects.yml and codemap.yml, field by field

## The identifier grammar

```
lect-id = anchor [ ":" stage ] [ "/" variety ] [ "~" script ] [ "@" ortho ]
```

Axes are **ordered** (`:` before `/` before `~` before `@`) and
all-lowercase.

- `anchor` — 2–3 lowercase letters, optionally hyphen-extended
  (`roa-opt`, `ine-bsl`): an ISO 639-1/2/3/5 or established Wiktionary
  code naming the most specific genealogical node the lect hangs from.
  A bare anchor is a legal lect and means the anchor's whole span.
- `stage` — 2–5 lowercase alphanumerics starting with a letter, from the
  anchor's registered stage set. Digits are admitted (v1.1) because the
  fields' own periodization names carry them — `sux:ur3` is Ur III;
  pure-letter tags remain the norm.
- `variety` — 2–8 lowercase alphanumerics starting with a letter, from
  the anchor's registered variety set (widened from 2–5 in the
  pre-v1.0.0 window — №R-41 — so IANA variant subtag names ride
  verbatim: `oc/lengadoc`, `oc/vivaraup`; the ortho slot's length
  rule, now shared).
- `script` — exactly 4 lowercase letters: an ISO 15924 code, lowercased,
  from the **global** `scripts:` table (not per-anchor). Claims the
  script of the text **as held** — see the scripts section below.
- `ortho` — 2–8 lowercase alphanumerics (starting with a letter) from
  the anchor's registered orthography set.

Identifiers sort by anchor lexicographically; **chronological order
within an anchor comes from the registry's `ord` fields, never from tag
spelling**.

## lects.yml

Top level: one `anchors:` mapping keyed by anchor code, and one global
`scripts:` mapping keyed by lowercased ISO 15924 code.

### Anchor fields

| Field | Meaning |
|---|---|
| `name` | Display name. |
| `kind` | `family` on ISO 639-5 / Wiktionary family codes; absent on languages. A family anchor is read genealogically as its **root lineage** — the clade viewed from its common ancestor (which is what its `pro` stage reconstructs). |
| `glottocode` | Crosswalk to Glottolog (`[a-z]{4}[0-9]{4}`), **not** an identity: the world tree beyond this registry is reachable through it. Stated only where verified; never guessed. |
| `band` | `[start, end]` in years; negative = BCE; `null` = open. A per-anchor recorded decision, always paired with `band_note`. Bands document and aid per-document assignment; they are never derivation inputs. |
| `band_note` | Names the convention the band follows ("ISO 639-2/MARC reference name", "approximate Egyptological convention", …). Required wherever `band` is stated. |
| `parent` | A descent edge (see below). |
| `note` | Free prose: cross-references, caveats, contact-language and subgrouping commentary that deliberately does not get edges. |
| `stages` / `varieties` / `orthos` | The registered tag sets, below. |

### Stage fields

| Field | Meaning |
|---|---|
| `name` | Display name. |
| `ord` | Integer, **unique within the anchor**: chronological display order. |
| `mode` | `attested` (default, omitted) or `reconstructed`. The one machine-load-bearing field: consumers' reconstruction predicates read it — never the tag spelling, never a code suffix. |
| `band`, `band_note` | As on anchors; stage bands may overlap where a tradition's grid is dialect × period rather than a single ladder (e.g. Neo-Assyrian beside Neo-Babylonian). |
| `wikt` / `iso` | Provenance crosswalks to the code that motivated the entry (`wikt: la-med`, `iso: och`). |
| `note` | Free prose. |

Successive stages of one ladder **share their seam year**: the closing
year of one band is the opening year of the next (`isl:old` [1100,
1350] → `isl:mid` [1350, 1550]; `enm:m1` … `enm:m4`; `ang:o1` …
`ang:o4`), so a ladder has no gaps and no off-by-one years its
convention never stated. Bands are closed intervals of approximate
conventional dates, so a claim dated exactly on a seam lies in both
bands and is decided by neither: a consumer inferring stages from
dates leaves it at the bare anchor, or decides it from its own
evidence (composition against manuscript date, the text's linguistic
profile), rather than reading into the band a precision its
`band_note` disclaims.

### Variety fields

`name`, `kind` (one of `register`, `sociolect`, `recension`, `dialect`),
optional `wikt`/`iso` crosswalks and `note`. Varieties carry the axis the
standards conflate with stage: Literary Chinese is `kind: register`; the
Church Slavonic recensions are `kind: recension`. A recension is a regional
written tradition — orthogonal to time, so never a stage — and by
construction post-canonical, so a dated witness combines both axes:
`chu:csl/srp`, `chu:csl/bul` (the convention is stated on `chu`'s note).
Where a script choice is
constitutive of a community (aljamiado traditions), it is modeled as a
variety, not an orthography.

### Orthography fields

`name`, optional `script:` scope and `note`. Orthography tags name
spelling reforms **within one script** (kyūjitai, the Bohorič alphabet)
and reuse IANA variant names where they exist (`bohoric`, `petr1708`).
The `script:` field names the script the reform lives in, resolved
against the global `scripts:` table (`bohoric: {script: latn}`,
`kyu: {script: jpan}`).

### The scripts table

A single **global** `scripts:` mapping — deliberately not per-anchor:
digraphia is open-ended, and which scripts a language is attested in is
a fact about collections, not about the registry. Keys are ISO 15924
codes lowercased; rows carry `name`, `iso15924` (the canonical
spelling — must match the key when lowercased) and optional `note`.

The `~` axis claims the script of the **text as held** — the surface a
reader of the document meets, machine-checkable against the bytes. It
never claims the artifact's original writing system: a
Latin-transliterated cuneiform tablet is `~latn`, and the tablet's Xsux
belongs in the consumer's own artifact field. (Why: measured catalogs
show the BCP 47 suffix convention carrying both claims with no way to
say which — `san-Latn` is usually a surface fact, `egy-Egyd` usually an
artifact fact. The axis is defined to say exactly one thing.) Where a
script choice is constitutive of a community (aljamiado traditions), it
stays a variety, not a script tag.

### The parent edge

`parent:` holds a lect id (bare anchor or staged lect) and means: **this
lineage continues from that one.** One edge kind covers every node pairing,
because a family anchor is identified with its root lineage —
`roa: {parent: lat}` (family→language), `gmw: {parent: gem}`
(family→family, i.e. subgrouping as descent of the root),
`lat: {parent: itc:pro}` (language→reconstructed lect).

- **Not stage succession.** Stages of one anchor are ordered by `ord`;
  they are never each other's parents. Where standards coded stages as
  separate languages (`ang`/`enm`/`en`), those *anchors* chain by parent.
- **Most-specific rule**: point to the most specific ancestor on record —
  attested lect over reconstructed proto over bare family anchor.
- **Precision policy**: default to the bare anchor; refine to a staged
  lect only where scholarship is settled; nuance goes in `note:`.
- **Walk rule**: a staged lect inherits its anchor's parent unless it
  declares its own — so a walk up from `roa` runs `lat → itc:pro →` (via
  `itc`) `→ ine` without every stage needing an edge.
- **Single-parent tree**: contact, creolization, and disputed
  subgroupings get `note:` prose and the Glottolog crosswalk, not edges.

## Editorial rules

The rules every addition to `lects.yml` follows.

**Ladders are whole.** When the registry carries any stage of a language — an anchor, a stage or a variety, historic or modern — it carries that language's whole historic ladder: every attested stage the field names, from the earliest record to the modern language, each with its band and band_note, a researched note (classification, descent, attestation, the periodization followed and whose it is) and its parent edge, whether or not any consumer yet holds text of that stage. A stage nobody holds is an empty rung, not a gap. Stages are minted at the grain the field names them — as separate anchors where ISO 639 codes them (ang → enm → en), as `stages:` of one anchor otherwise (egy:old … egy:dem); a code aliased onto a neighbouring anchor in codemap.yml does not count as a rung. Where the handbooks disagree on the periodization, the note names the convention followed. A dialect group, regional standard or literary koine that is not a period is a variety, not a rung.

## codemap.yml

Top level: one `map:` mapping from standard codes (ISO 639, Wiktionary —
including etymology-only and `-pro` codes) to lect ids.

**Identity is the default rule.** Any code not listed maps to itself as a
bare anchor; the file lists only non-identity mappings, so every line is a
decision. Bare-anchor targets need no registry entry; any target carrying
a stage, variety, script, or orthography must resolve against
`lects.yml` (scripts against the global table).

**Precedence for consumers**, highest first:

1. per-document assignment (a consumer's own overlay),
2. per-collection overrides (a consumer's knowledge about its holdings —
   e.g. that one dictionary's use of a code means the reconstruction),
3. this file's universal defaults,
4. identity.

Entries here state only what is true of the *code itself*, for any
consumer. Knowledge about particular collections never enters this file.

## Validation

`bin/validate` (standard-library Ruby) enforces: YAML well-formedness;
the identifier grammar everywhere; referential integrity (codemap targets
and parent edges resolve; stage/variety/ortho tags are defined on their
anchors, script tags and ortho `script:` scopes in the global table);
scripts-table shape (ISO-15924 keys, `iso15924` consistent with the key);
`ord` uniqueness per anchor; band sanity (`start ≤ end`); Glottocode
shape; parent-graph acyclicity. CI runs it on every push and pull
request.

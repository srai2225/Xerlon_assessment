# Part 2: Pull Request Analysis

**Repository:** [beetbox/beets](https://github.com/beetbox/beets) — a command-line music library manager and MusicBrainz auto-tagger.

**PRs selected:** [#3883 — Experimental "bare-ASCII" matching query](https://github.com/beetbox/beets/pull/3883) and [#3279 — Add parentwork plugin](https://github.com/beetbox/beets/pull/3279).

Both PRs add a **new, self-contained plugin** and touch no existing core logic, which makes their behaviour and their blast-radius easy to reason about. They were chosen as a deliberate contrast: #3883 adds a **query type** built on pure local string logic, while #3279 adds a **metadata fetcher** that performs recursive network calls to MusicBrainz. Together they exercise two different beets extension points — the query system and the import/command system — while sharing the same `BeetsPlugin` skeleton.

---

## PR #3883 — Experimental "bare-ASCII" matching query

### PR Summary

Beets stores metadata exactly as tagged, accents included — for example `Antonín Dvořák`. A normal search for `dvorak` therefore fails to match, because the stored value contains accented characters (`ř`, `á`) that the plain-ASCII query does not. This is awkward for two reasons: reproducing accents on a keyboard is fiddly, and the accents in the library (or on the original CD metadata) are sometimes simply wrong. This PR adds a `bareasc` plugin that provides an **accent-insensitive** ("bare ASCII") search. By prefixing a query with `#` (for example `beet ls '#dvorak'`), both the search term and the stored values are folded down to plain ASCII before comparison, so `dvorak`, `dvořák`, and even a mistyped `dvořäk` all match the same entry. It solves a real usability gap for libraries containing non-English or classical repertoire.

### Technical Changes

- **`beetsplug/bareasc.py`** — new file (85 lines); the entire plugin implementation.
- **`test/test_bareasc.py`** — new file (154 lines) with unit tests covering accented/unaccented/mistyped searches using `Dvořák` and `Brüggen` fixtures.
- **`docs/plugins/bareasc.rst`** — new documentation page describing the prefix, the `bareasc` command, configuration, and known limitations.
- **`docs/plugins/index.rst`** — registers the new plugin in the plugin listing.
- **`docs/changelog.rst`** — changelog entry announcing the new feature.

### Implementation Approach

The core is a small class, `BareascQuery`, which subclasses the existing `StringFieldQuery` from `beets.dbcore.query` and overrides a single method, `string_match(pattern, val)`. Inside it, both the search `pattern` and the stored `val` are passed through the `unidecode` library, which transliterates accented Unicode characters to their nearest plain-ASCII equivalent (`Dvořák` → `Dvorak`); the method then returns whether the transliterated pattern is a substring of the transliterated value. A "smartcase" touch makes the match case-insensitive whenever the pattern is entirely lowercase. The plugin wires this query into beets by implementing the `queries()` hook, which returns a mapping of `{prefix: BareascQuery}`. The prefix defaults to `#` and is configurable via a `bareasc:` config section. The PR also adds a convenience `beet bareasc` subcommand (via `commands()`), which behaves like `beet list` but prints each entry *after* the bare-ASCII transformation, letting the user see exactly what their data looks like when folded to ASCII — useful for debugging why a query does or does not match.

### Potential Impact

The change is fully opt-in: nothing happens unless the user enables the `bareasc` plugin, and it adds a new query prefix rather than altering existing search behaviour. The main things to be aware of are prefix handling and transliteration limits. The default `#` prefix is a comment character in some shells, so it must be quoted or escaped on the command line (documented in the PR). Transliteration is also lossy in language-specific ways  German `ü` folds to `u`, not `ue` — so bare-ASCII matching is a convenience, not a linguistically exact search. No core query, database, or import code is modified.

---

## PR #3279 — Add parentwork plugin

### PR Summary

Classical music has a hierarchy problem. A single recording  say, "Confutatis maledictis"  is really one movement of a larger composition, Mozart's *Requiem*. MusicBrainz models this relationship: a recording links to a "work," and that work can be linked as *part of* a parent work, which may itself have a parent, forming a chain up to a top-level composition. Out of the box, beets tags the immediate work but not the overarching one, which makes it hard to group every movement of a piece together. This PR adds a `parentwork` plugin that walks that chain to the **topmost parent work** and stores useful tags on the track  the parent work's title, its MusicBrainz ID, disambiguation, the parent composer and sort name, and the composition date. The result is that all movements of a large work share consistent parent-work metadata, making classical libraries far easier to browse and organise.

### Technical Changes

- **`beetsplug/parentwork.py`**  new file (201 lines); the full plugin plus its helper functions.
- **`docs/plugins/parentwork.rst`** — new documentation page explaining the fetched fields, configuration (`auto`, `force`), and usage.
- **`docs/plugins/index.rst`** — registers `parentwork` in the plugin listing and the "Metadata" category.
- Adds a runtime dependency on **`musicbrainzngs`** (the MusicBrainz API client) for the work-relationship lookups.

### Implementation Approach

The heart of the plugin is a recursive climb through MusicBrainz work relationships. `direct_parent_id()` queries a work by its MusicBrainz ID (requesting `work-rels` and `artist-rels`) and returns the ID of its immediate parent, along with the earliest composer end-date it finds. `work_parent_id()` then calls that helper in a loop, repeatedly stepping one level up until a work has no further parent, and returns the topmost work reached. `find_parentwork_info()` fetches the full record for that top work, and `get_info()` extracts the fields of interest (parent work title, ID, disambiguation, composer, composer sort name) into a dictionary. The orchestrating method `find_work()` ties it together: it skips items with no work ID, skips items already tagged unless `--force` is given, calls the fetch chain inside a `try/except` for `WebServiceError`, then writes all non-null fields onto the item and reports the changes. The plugin exposes two triggers — a manual `beet parentwork` command via `commands()`, and an automatic import-time hook via `imported()`, enabled by the `auto` config option.

### Potential Impact

Like #3883, the plugin is opt-in and adds new tag fields rather than changing existing ones. The most important consideration is that it performs **network I/O**: every processed track can trigger one or more MusicBrainz API calls, so large libraries are subject to MusicBrainz rate-limiting and network latency, and results depend on the completeness of MusicBrainz's work-relationship data. Web-service errors are caught so a single failure doesn't abort a run. When `auto` is enabled, the work happens during import, extending import time; otherwise it runs only on demand.

---

## Why these two PRs (selection rationale)

Both are small, additive, single-purpose plugins with clear boundaries, which makes them genuinely comprehensible end to end rather than partially understood. They share the same plugin scaffold (`BeetsPlugin`, `commands()`) yet demonstrate two different mechanisms: #3883 is local, synchronous string logic hooked into the **query** system, while #3279 is a recursive, network-bound **metadata fetcher** hooked into the **command and import** systems. Understanding one reinforces the shared architecture; contrasting them shows the range of beets' plugin model.

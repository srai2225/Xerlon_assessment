# Part 3: Prompt Preparation
**Selected Repo** (https://github.com/beetbox/beets)
**Selected PR:** (https://github.com/beetbox/beets/pull/3883)


## 3.1.1 Repository Context 

Beets is the media library management system for obsessive music geeks. Its main function is to take a collection of music files and turn it into a well defined searchable library. It catalogs your collection, automatically improving its metadata as it goes. It then provides a suite of tools for manipulating and accessing your music.
When you import music into beets, it tries to identify each album by matching it against the MusicBrainz, Discogs, and Beatport database, which is a large open catalogue of music metadata. Once it finds a match, it fills in and corrects the tags on your files, things like artist name, album title, track number, and release year, so that everything is consistent instead of being a mess of slightly different spellings and formats. It can also do audio transcoding, Check your library for duplicate tracks and albums or for albums that are missing tracks and mark them, Browse your music library graphically through a Web browser and play it in any browser that supports HTML5 audio and analyze music files metadata from the command line.

The indended user for beats are music collectors and enthusiasts with large libraries who care about having accurate, consistent metadata and full control over how their files are organised.It addresses the various problem of personal music-collection and metadata management.

Because the library lives in that database, you can search and filter it quickly from the terminal, for example listing every track by a particular artist. A big part of beets' design is that it is built to be extended: a lot of its features are shipped as optional plugins that live in the `beetsplug/` folder, so users only turn on what they need, and developers can add new behaviour without touching the core. The project is written almost entirely in Python.


## 3.1.2 Pull Request Description 


This pull request adds a new plugin called `bareasc` that gives beets an accent insensitive way to search a library. The reason it is needed comes down to how beets normally matches text. By default, a search compares the letters literally, so if a track is stored with accented characters, for example an artist saved as "dvořák" then searching for the plain ASCII spelling "dvorak" simply will not find it. That is inconvenient in practice, because accented characters are time consuming to type on most keyboards, and the accents in a library are sometimes not even present tp start with.

The changes are needed because accented characters are time-consuming to type on most keyboards, and the accents stored in a library are sometimes missing or inconsistent to start with. That makes it hard to find tracks whose canonical metadata contains accents. This mainly affects people with non-English, classical, or inconsistently tagged libraries.

Previously, a beets search compared letters literally, so a track stored as "dvořák" would not be found by searching the plain-ASCII spelling "dvorak", because the accented and unaccented characters are different. With the new behaviour, both the search term and the stored values are reduced to plain ASCII first, so the two forms match and results are shown accordingly. The prefix # is used to enable the search and thus without the prefix, functionality remain the same and unaffected.


## 3.1.3 Acceptance Criteria

 These are testable conditions that indicate a correct implementation.

- When the `bareasc` plugin is merged and enabled and a user runs a query prefixed with `#` (e.g `beet ls '#dvorak'`), items whose field value contains the accented equivalent (e.g. `Dvořák`) are returned.
- When the search term is written in all lowercase, the match should ignore capitalisation too (so #dvorak finds Dvořák); but if the search term includes any uppercase letters, capitalisation should be respected. This is the "smartcase" behaviour.
- The match prefix is read from configuration (`bareasc.prefix`) and defaults to `#`, changing it in config changes the prefix that triggers bare-ASCII matching.
- The two ways beets can resolve a query are matching in Python (string_match) or pushing the match into the SQLite query (col_clause) both should give the same results for the same search, so it doesn't matter which path handles it

-  Enabling the plugin does not alter the behaviour of any existing (non-prefixed) query.

## 3.1.4 Edge Cases

 Scenarios the implementation must handle correctly.

1. The # prefix clashes with the shell. In a lot of shells, # starts a comment, so if a user types beet ls #dvorak without quotes, the shell throws away everything from the # onward and beets never even sees the query. The plugin can't control the shell, but this needs to be called out clearly in the docs (quote it as '#dvorak'), and once the prefix does reach beets, the matching should work correctly.
2. The Python and SQL matching paths need to agree. beets can resolve a query two ways: in Python (string_match) or by handing it to SQLite (col_clause). Both need to give the same results for the same search  if, say, one handles capitalisation differently from the other, you'd get different matches depending on which path ran, which would be a real correctness problem.
3. We can face performance issue for large libraries Because bare ASCII matching runs values through unidecode before comparing, searching a big library could be slower than a plain query  especially on the Python path, where every value gets searched one by one. Where possible the matching should be pushed into SQLite (col_clause) so the database does the filtering, instead of pulling every row into Python and converting it there

## 3.1.5 Initial Prompt (300–500 words)

You are contributing to beets, an open source, MIT licensed music library manager that runs from the command line and is written almost entirely in Python. beets imports music, tags it against the MusicBrainz database, organises the files, and stores the collection in a local SQLite database that users search from the terminal (for example `beet ls artist:radiohead`). Most features are added as plugins that live in the `beetsplug/` package. A plugin subclasses `beets.plugins.BeetsPlugin` and can register new subcommands through `commands()` and new query types through `queries()`.

**Task**

Build a new plugin called `bareasc` that adds an accent insensitive search, which the project calls "bare ASCII" matching. Right now beets compares text literally, so searching for `dvorak` will not find a track stored as `Dvořák`. Your plugin should let a user put a configurable prefix (default `#`) in front of a query so that both the search term and the stored values are converted to plain ASCII with the `unidecode` library before they are compared. Once both sides are stripped of accents, the accented and unaccented spellings match.

**What to build**

Create `beetsplug/bareasc.py` with two classes.

A query class (for example `BareascQuery`) that subclasses `beets.dbcore.query.StringFieldQuery`. Override the string matching so both the pattern and the value go through `unidecode` before a substring check. Add "smartcase": if the pattern is all lowercase, lowercase the value too so the match ignores capitalisation, otherwise respect the case the user typed. The plugin should also work when beets pushes matching into SQLite, so provide a `col_clause` that produces a `unidecode(field) LIKE ?` clause, and make sure the Python and SQL results agree.

A plugin class that subclasses `BeetsPlugin`, reads a configurable prefix (default `#`), and registers the query through `queries()` as `{prefix: BareascQuery}`. It should also add a `bareasc` subcommand through `commands()` that behaves like the built in `list` command but prints every matching item or album converted to bare ASCII. Keep the common options working, including `-a` for albums and `-f` for a custom format.

**Acceptance criteria**

 `#dvorak` finds `Dvořák`, smartcase works, the prefix is configurable, the `bareasc` command mirrors `list` with ASCII output, and turning the plugin on does not change how normal searches behave.

**Edge cases**

 the `#` prefix needing quotes in the shell, lossy transliteration such as `ü` becoming `u` (documented as a known limit), agreement between the Python and SQL paths, empty or accent only patterns, and items that do not have the searched field, which should never crash.

**Testing**

Add tests in `test/test_bareasc.py` covering accented, unaccented, and mistyped searches (use values like `Dvořák` and `Brüggen`), the smartcase behaviour, and the `bareasc` command output. Add a documentation page at `docs/plugins/bareasc.rst`, list the plugin in `docs/plugins/index.rst`, and add a changelog entry. Match the style and conventions of the existing plugins.
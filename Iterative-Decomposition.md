[Authoring Specs with Agents](Authoring-Specs-with-Agents) explains why one-pass spec generation fails and why authoring one level at a time works. This page walks through the process as [PROCESS.md](https://github.com/smithyai/aasdd/blob/main/PROCESS.md) defines it — starting from a one-sentence idea and ending with a spec that passes the readiness gate.

The example builds a spec for a **document indexer**: a tool that scans a directory of files, extracts their content, and builds a searchable index. Every file shown is a valid v2 file; `aasdd verify` passes at every step.

## Step 1: Vision first

Before writing any ability, you need enough clarity to say what the system is for, what it deliberately will not do, and how anyone will know it worked. Not a requirements document — a paragraph and a few lines.

Create `spec.md`:

```markdown
## Document Indexer

**AASDD:** v2
**Version:** 0.1.0

Scans a directory of text files, extracts their content, and produces a searchable word-to-file index.

### Purpose

For anyone with a folder of notes, docs, or transcripts who needs to find the files that mention a word without opening them one by one. It produces an index once, for one directory, so it can sit behind a search box or a build step.

### Non-Goals

- Does not watch the directory for changes; every run indexes from scratch.
- Does not rank results; a word maps to the files that contain it, unordered.
- Does not read binary formats.

### Success Criteria

| Criterion                                                                        | Abilities | Scenarios |
| -------------------------------------------------------------------------------- | --------- | --------- |
| For any word in any indexed file, the index names every file that contains it.   | —         | —         |
| A directory with no indexable files is reported as such rather than indexed as empty. | —    | —         |

### Invariants

_Pending._
```

The version is `0.1.0` because nothing is established. Success criteria have no abilities or scenarios yet — the `—` cells say so explicitly, and the spec verifies as a conformant draft. The spec-level invariants are `_Pending._`: you don't know what must always hold about the whole system until you have thought through its abilities.

## Step 2: Root abilities as stubs

Derive the root abilities from the success criteria: one for each distinct thing the system does for someone outside it. Both criteria are served by one thing — indexing a directory. Create `abilities/index-documents/ability.md` as a stub:

```markdown
## IndexDocuments

Scans a directory of text files and produces a word-to-file index.

### Inputs

_Pending._

### Outputs

_Pending._

### Invariants

_Pending._

### Failure Modes

_Pending._
```

Name it in the Abilities column of both criteria. Now `aasdd verify` checks that every root ability serves a criterion and every criterion names one, and both hold.

At this point the directory is:

```
spec.md
abilities/
  index-documents/
    ability.md
```

## Step 3: Sketch the level

Look at the root's purpose: "Scans a directory of text files and produces a word-to-file index." Count the distinct responsibilities:

1. **Scan the directory** — walk the filesystem to find files
2. **Extract content** — read each file and get its text
3. **Build the index** — map words to files from the extracted text

Three responsibilities means three sub-abilities. This isn't a judgment call — the decomposition rule is direct: decompose when an ability's purpose spans more than one distinct responsibility.

Create the three sub-abilities as stubs (heading, purpose sentence, `_Pending._` in every required section), and write the parent's Composition — what the children are and what flows between them — before specifying any of them. The root's inputs and outputs are needed for the table, so give the root those two sections now and leave the rest pending:

```markdown
### Inputs

| Name             | Type | Description                     |
| ---------------- | ---- | ------------------------------- |
| `directory_path` | text | Path to the directory to index. |

### Outputs

| Name    | Type                                                          | Description                                |
| ------- | ------------------------------------------------------------- | ------------------------------------------ |
| `index` | [SearchIndex](../../concepts/index/concept.md#searchindex) | Maps words to the files that contain them. |

### Invariants

_Pending._

### Failure Modes

_Pending._

### Composition

| Step | Ability          | Consumes                              | Produces   |
| ---- | ---------------- | ------------------------------------- | ---------- |
| 1    | `ScanDirectory`  | `directory_path` from parent          | `files`    |
| 2    | `ExtractContent` | each `file` in `files` from step 1    | `content`  |
| 3    | `BuildIndex`     | every `content` from step 2           | `index`    |
```

**What you discovered:** You invented a type — `SearchIndex` — and linked it to a concept file that does not exist yet. That is fine for a moment, but `aasdd verify` will report the broken link, so create `concepts/index/concept.md` with a stub of the type before moving on. You also fixed the shape of the level: the index is built from all extracted content at once, not incrementally. That is a design decision, made visible by the table.

Then write the scenarios this level must satisfy, in `scenarios/`:

```markdown
## Indexes a Folder of Notes

A directory of three text files produces an index in which every word maps to the files that contain it.

> `IndexDocuments` → `ScanDirectory` → `ExtractContent` → `BuildIndex`

- `ScanDirectory` returns three files.
- `ExtractContent` is invoked once per file.
- `BuildIndex` returns an index whose entries cover every word in the three files.

### Example

A folder holds meeting notes from three weeks. Searching the index for "roadmap" names the two files that mention it, and nothing else.
```

Fill the Scenarios column of the criterion this exercises. The other criterion — a directory with nothing indexable — needs a failure scenario, and the failure does not exist yet. Leave that cell `—` for now; the gate will remind you.

**Review.** This is the point to stop and look, and it is the point a reviewer reads. Not the type tables: the Composition and the scenarios. Is the split right? Is "every word" the right promise, or should common words be dropped? That last question is a product choice the spec cannot settle on its own, so it becomes an open decision:

```markdown
## StopWords

### Context

`BuildIndex` maps every word in the extracted content to the files that contain it. Whether words like "the" and "and" belong in the index is a product choice.

### Requirement

The index must answer "which files mention this word" for every word a user would plausibly search for.

### Options

- Index every whitespace-delimited word; the index is larger and searches for common words return every file.
- Drop a fixed list of stop words; the list is a concept type the spec defines.
- Drop words that appear in every file; adaptive, but a word's presence in the index then depends on the corpus.

### Decision

_Open._
```

The reviewer closes it — say, option one, index everything — and the closed decision lands as an invariant on `BuildIndex` in the next step. Nothing was decided silently.

## Step 4: Specify the children

Now write each child's contract. Start with the first.

### ScanDirectory

```markdown
## ScanDirectory

Walks a directory and returns its files.

### Inputs

| Name             | Type | Description                    |
| ---------------- | ---- | ------------------------------ |
| `directory_path` | text | Path to the directory to scan. |

### Outputs

| Name    | Type                                                                   | Description                                        |
| ------- | ---------------------------------------------------------------------- | -------------------------------------------------- |
| `files` | list of [FilePath](../../../concepts/filesystem/concept.md#filepath) | Every file directly in the directory, in path order. |

### Invariants

- `files` contains only files directly in `directory_path`, not in subdirectories.
- `files` contains no directories.

### Failure Modes

| Failure             | Condition                                              | Effect                      |
| ------------------- | ------------------------------------------------------ | --------------------------- |
| `DirectoryNotFound` | `directory_path` does not exist or is not a directory. | Error propagated to caller. |
```

**What you discovered:** A second type, `FilePath`, and a question: should the scan be recursive? The purpose says "walks a directory" but doesn't say how deep. In v1 you would have decided this in your head and written the invariant. In v2 the honest move is the one you made for stop words: an open decision, `DirectoryDepth`, with the options (top level only; recursive; recursive with a depth limit as an input). The reviewer closes it as top level only, and the first invariant above is the closed decision written into the contract. The decision file stays as the record of why.

### ExtractContent

```markdown
## ExtractContent

Reads a file and extracts its text content.

### Inputs

| Name   | Type                                                         | Description       |
| ------ | ------------------------------------------------------------ | ----------------- |
| `file` | [FilePath](../../../concepts/filesystem/concept.md#filepath) | The file to read. |

### Outputs

| Name      | Type                                                                   | Description                    |
| --------- | ---------------------------------------------------------------------- | ------------------------------ |
| `content` | [ExtractedText](../../../concepts/filesystem/concept.md#extractedtext) | The text content of the file. |

### Invariants

- `content.source` equals `file`.
- `content.text` contains every whitespace-delimited word of the file, in order.

### Failure Modes

| Failure             | Condition                                | Effect                      |
| ------------------- | ---------------------------------------- | --------------------------- |
| `UnsupportedFormat` | The file extension is not `txt` or `md`. | Error propagated to caller. |
| `UnreadableFile`    | The file cannot be opened or read.       | Error propagated to caller. |
```

**What you discovered:** The first draft of the second invariant was "preserves all words," which is not checkable. Tightening it to "every whitespace-delimited word, in order" required deciding what a word is — and that decision is now in the contract rather than in someone's head. `UnsupportedFormat` names the formats; "a recognized text format" would have been another unstated value.

This ability might need decomposing further — it detects a format and parses it. But its behavior can still be stated in one sentence without ambiguity, and the contract is clear. **Don't decompose yet.** Stop when an ability's behavior can be stated without ambiguity in a sentence or two.

### BuildIndex

```markdown
## BuildIndex

Constructs a word-to-file index from extracted text.

### Inputs

| Name       | Type                                                                           | Description                        |
| ---------- | ------------------------------------------------------------------------------ | ---------------------------------- |
| `contents` | list of [ExtractedText](../../../concepts/filesystem/concept.md#extractedtext) | Text content extracted from files. |

### Outputs

| Name    | Type                                                             | Description                                |
| ------- | ---------------------------------------------------------------- | ------------------------------------------ |
| `index` | [SearchIndex](../../../concepts/index/concept.md#searchindex) | Maps words to the files that contain them. |

### Invariants

- Every whitespace-delimited word in any `contents` entry, lowercased, is the `word` of exactly one entry in `index.entries`.
- No file appears in a word's entry unless that word appears in that file's `text`.
- Words are lowercased before indexing; no other normalization is applied.

### Failure Modes

| Failure      | Condition            | Effect                      |
| ------------ | -------------------- | --------------------------- |
| `EmptyInput` | `contents` is empty. | Error propagated to caller. |
```

The third invariant is the `StopWords` decision, closed as "index everything," written into the contract. This ability is a leaf — its behavior is clear and self-contained.

## Step 5: Define the concept types

You invented types as you went: `SearchIndex`, `FilePath`, `ExtractedText`, and now `IndexEntry`. Group them into domains and define them. Two natural domains emerge: **filesystem** — files and paths; **index** — the search index.

```markdown
## Filesystem domain

Types representing the files that are scanned and the text extracted from them.

### FilePath

A reference to a file in the scanned directory.

#### Properties

| Name        | Type | Description                                 |
| ----------- | ---- | ------------------------------------------- |
| `path`      | text | The full path to the file.                  |
| `extension` | text | The file extension without the dot (`md`). |

### ExtractedText

Text content extracted from a single file.

#### Properties

| Name     | Type                  | Description                             |
| -------- | --------------------- | --------------------------------------- |
| `source` | [FilePath](#filepath) | The file this text was extracted from.  |
| `text`   | text                  | The raw text content of the file.       |
```

```markdown
## Index domain

Types representing the search index.

### SearchIndex

A mapping of words to the files that contain them.

#### Properties

| Name      | Type                              | Description                |
| --------- | --------------------------------- | -------------------------- |
| `entries` | list of [IndexEntry](#indexentry) | One entry per unique word. |

### IndexEntry

A single word and the files it appears in.

#### Properties

| Name    | Type                                                     | Description                     |
| ------- | -------------------------------------------------------- | ------------------------------- |
| `word`  | text                                                     | A lowercased word.              |
| `files` | list of [FilePath](../filesystem/concept.md#filepath) | The files containing this word. |
```

Types sharpen invariants. Invariants reveal gaps in types. This loop is the core of iterative decomposition, and `aasdd verify` runs after every turn of it: every link resolves, every type is defined, every folder is named after its heading.

## Step 6: Revisit the root

With the sub-abilities specified, look back at `IndexDocuments`. Its pending sections can be written now, and they are written at the orchestration level — things no child can know:

```markdown
### Invariants

- Every file `ScanDirectory` returns whose extension is `txt` or `md` appears in at least one entry of `index`.
- A file `ExtractContent` rejects with `UnsupportedFormat` is skipped; the run continues.

### Failure Modes

| Failure             | Condition                                                   | Effect                                          |
| ------------------- | ----------------------------------------------------------- | ----------------------------------------------- |
| `DirectoryNotFound` | `ScanDirectory` fails.                                      | Error propagated to caller; no index produced.  |
| `NoIndexableFiles`  | Every file in the directory is rejected as unsupported.     | Error propagated to caller; no index produced.  |
```

`NoIndexableFiles` only makes sense here — a child processes one file and cannot know the whole directory was unusable. The skipping rule is a root-level policy, and it was a question worth an open decision too; this walkthrough closes it inline.

Now the second success criterion has its failure mode. Write the scenario:

```markdown
## Nothing to Index

A directory whose files are all unsupported formats is reported as having nothing to index.

> `IndexDocuments` → `ScanDirectory` → `ExtractContent` — UnsupportedFormat → `IndexDocuments` — NoIndexableFiles → `IndexDocuments`

- `ScanDirectory` returns two files, both with the extension `pdf`.
- `ExtractContent` rejects each with `UnsupportedFormat`.
- `IndexDocuments` fails with `NoIndexableFiles`; `BuildIndex` is never invoked.
```

Fill the criterion's Scenarios column, write the spec-level invariants (they were pending), and write a scenario for `DirectoryNotFound` as well, because every root failure mode needs one.

One more thing the root needs: `directory_path` crosses the system boundary, so it requires a transport decision. This tool is invoked from a shell, so the decision is short:

```markdown
## Invocation

### Context

`IndexDocuments` takes `directory_path` from outside the system, which requires choosing how callers invoke the tool and pass the path.

### Requirement

A way for a caller to name a directory and receive the index, or the failure that prevented it.

### Decision

CLI — the tool is invoked as `index <directory>`, the path is a positional argument, the index is written to stdout as one line per entry, and a failure is written to stderr with a non-zero exit code.
```

## Step 7: The gate

Every leaf passes the stopping test — its behavior can be stated without ambiguity in a sentence or two. Every open decision is closed and written into a contract. Run `aasdd verify`; then set the version to `1.0.0` and run it again. At `1.0.0` the readiness conditions apply: no pending sections, no open decisions, every criterion with a scenario, every root failure mode in a trace, the Composition present on the one non-leaf ability. What it reports is what remains.

When it reports nothing, run the test-derivation dry run described in [Readiness and the Implementation Run](Readiness-and-the-Implementation-Run). An agent derives every test from the spec alone; every question it cannot answer becomes an open decision. When it has none, the spec is ready, and the implementation run needs no review.

## The pattern

Every step in this walkthrough followed the same loop:

1. **Sketch the level** — sub-abilities as stubs, and the Composition that says what flows between them.
2. **Trace it** — the scenarios the level must satisfy, including its failures.
3. **Review the shape** — against the scenarios and the Composition, closing the open decisions surfaced so far.
4. **Specify** — contracts for each child, concept types as they emerge, and an open decision for every choice the contract cannot make on its own.
5. **Recurse** into each child that spans more than one responsibility; stop where the behavior fits in a sentence or two.

Types emerge from ability contracts. Invariants sharpen when types are defined. Questions surface when you try to write precise conditions, and they land as open decisions rather than assumptions. The spec builds itself incrementally — each piece informs the next — and the gate tells you, mechanically, when it is done.

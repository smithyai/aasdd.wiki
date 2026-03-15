[Authoring Specs with Agents](Authoring-Specs-with-Agents) explains why one-pass spec generation fails and why iterative authoring works. This page walks through the process step by step — starting from a rough idea and ending with a fully decomposed ability tree.

The example builds a spec for a **document indexer**: a tool that scans a directory of files, extracts their content, and builds a searchable index.

## Step 1: Start with what you know

Before writing any spec files, you need enough clarity to state what the system does in one or two sentences. Not a formal requirements document — just enough to anchor the work.

> "A tool that takes a directory path, reads the files in it, and produces an index that maps words to the files that contain them."

That's enough. Create `spec.md`:

```markdown
# Document Indexer

**Version:** 0.1.0
**AASDD:** 1

## Summary

Scans a directory of text-based files, extracts their content, and produces a searchable word-to-file index.

## Invariants

_None._
```

The version is `0.1.0` because nothing is established yet. The spec-level invariants section is empty — you don't know what must always hold about the entire system until you've thought through the abilities.

At this point the directory is:

```
spec.md
```

## Step 2: Identify the root ability

The summary tells you what the system does as a whole. That's your root ability. Create `abilities/index-documents/ability.md`:

```markdown
# Index Documents

## Purpose

Scans a directory of text-based files and produces a word-to-file index.

### Inputs

| Name           | Type | Description                    |
| -------------- | ---- | ------------------------------ |
| directory_path | text | Path to the directory to index |

### Outputs

| Name  | Type        | Description                               |
| ----- | ----------- | ----------------------------------------- |
| index | SearchIndex | Maps words to the files that contain them |

### Invariants

- Every file in the directory that contains indexable content appears in at least one index entry.

### Failure Modes

| Failure Mode      | Condition                                         | System Response                   |
| ----------------- | ------------------------------------------------- | --------------------------------- |
| DirectoryNotFound | `directory_path` does not exist or is not a directory | Return error identifying the path |
```

Two things happened:

1. **You invented a type** — `SearchIndex`. You haven't defined it yet. That's fine. You know it needs to exist; its shape will become clear as you work through the abilities.

2. **You wrote one invariant and one failure mode.** Both are imperfect. The invariant says "indexable content" but what counts as indexable? The failure mode covers only one error case. These gaps are expected at this stage — the spec will tell you where they are as you continue.

## Step 3: Decompose

Look at the root ability's purpose: "Scans a directory of text-based files and produces a word-to-file index." Count the distinct responsibilities:

1. **Scan the directory** — walk the filesystem to find files
2. **Extract content** — read each file and get its text
3. **Build the index** — map words to files from the extracted text

Three responsibilities means three sub-abilities. This isn't a judgment call — the decomposition rule is direct: decompose when an ability's purpose spans more than one distinct responsibility.

Create the three sub-ability directories. Start with the first.

### Scan Directory

```markdown
# Scan Directory

## Purpose

Walks a directory and returns its list of files.

### Inputs

| Name           | Type | Description                   |
| -------------- | ---- | ----------------------------- |
| directory_path | text | Path to the directory to scan |

### Outputs

| Name  | Type             | Description                      |
| ----- | ---------------- | -------------------------------- |
| files | list of FilePath | All files found in the directory |

### Invariants

- The output list contains only files, not subdirectories.

### Failure Modes

| Failure Mode      | Condition                                             | System Response                   |
| ----------------- | ----------------------------------------------------- | --------------------------------- |
| DirectoryNotFound | `directory_path` does not exist or is not a directory | Return error identifying the path |
| EmptyDirectory    | `directory_path` contains no files                    | Return error indicating the directory is empty |
```

**What you discovered:** A second type — `FilePath`. It will appear in multiple abilities so it deserves a concept definition. Also, the `DirectoryNotFound` failure mode from the root ability actually belongs here — the root ability delegates directory scanning, so this sub-ability owns that failure.

**Question surfaced:** Should this scan subdirectories recursively? The purpose says "walks a directory" but doesn't specify depth. The spec just revealed a gap. Resolve it now.

You decide: non-recursive, top-level files only. Update the invariant:

```
- The output list contains only files directly in `directory_path`, not in subdirectories.
```

This is the iterative process working. You didn't plan this decision — it emerged from trying to write a precise invariant.

### Extract Content

```markdown
# Extract Content

## Purpose

Reads a file and extracts its text content.

### Inputs

| Name | Type     | Description      |
| ---- | -------- | ---------------- |
| file | FilePath | The file to read |

### Outputs

| Name    | Type          | Description                  |
| ------- | ------------- | ---------------------------- |
| content | ExtractedText | The text content of the file |

### Invariants

- The output `content` preserves all words from the file.

### Failure Modes

| Failure Mode      | Condition                                | System Response                              |
| ----------------- | ---------------------------------------- | -------------------------------------------- |
| UnsupportedFormat | File is not a recognized text format     | Return error identifying the file and format |
| UnreadableFile    | File cannot be opened or read            | Return error identifying the file            |
```

**What you discovered:** Three things:

1. Another new type: `ExtractedText`. It needs to hold the text of a file along with its source path — you'll need the path later for building the index.
2. The invariant "preserves all words" is imprecise — what counts as a "word"? This will need tightening when you define the types.
3. This ability might need decomposing further. It's doing two things: figuring out what format the file is in, and parsing it. But the purpose can still be stated in one sentence without ambiguity, and the contract is clear. **Don't decompose yet.** The rule is: stop when an ability's behavior can be stated without ambiguity in a sentence or two. If this gets more complex later (supporting many formats with different parsers), decompose then.

### Build Index

```markdown
# Build Index

## Purpose

Constructs a word-to-file index from a list of extracted text content.

### Inputs

| Name     | Type                  | Description                       |
| -------- | --------------------- | --------------------------------- |
| contents | list of ExtractedText | Text content extracted from files |

### Outputs

| Name  | Type        | Description                               |
| ----- | ----------- | ----------------------------------------- |
| index | SearchIndex | Maps words to the files that contain them |

### Invariants

- Every word appearing in any input `ExtractedText` maps to at least one file in the output `SearchIndex`.
- No file appears in a word's entry unless that word appears in the file's content.

### Failure Modes

| Failure Mode | Condition           | System Response                              |
| ------------ | ------------------- | -------------------------------------------- |
| EmptyInput   | `contents` is empty | Return error indicating no content to index  |
```

**What you discovered:** The invariants here are precise and testable. This ability is a leaf — its behavior is clear and self-contained.

Directory structure so far:

```
spec.md
abilities/
  index-documents/
    ability.md
    scan-directory/
      ability.md
    extract-content/
      ability.md
    build-index/
      ability.md
```

## Step 4: Define the concept types

You've invented types as you went: `SearchIndex`, `FilePath`, `ExtractedText`. Now group them into domains and define them.

Two natural domains emerge:
- **filesystem** — types about files and paths
- **index** — types about the search index

```markdown
# Filesystem domain

## FilePath

A reference to a file in the scanned directory.

### Properties

| Name      | Type | Description                            |
| --------- | ---- | -------------------------------------- |
| path      | text | The full path to the file              |
| extension | text | The file extension (e.g., "md", "txt") |

## ExtractedText

Text content extracted from a single file.

### Properties

| Name    | Type     | Description                               |
| ------- | -------- | ----------------------------------------- |
| source  | FilePath | The file this text was extracted from      |
| content | text     | The raw text content of the file           |
```

```markdown
# Index domain

## SearchIndex

A mapping of words to the files that contain them.

### Properties

| Name    | Type               | Description              |
| ------- | ------------------ | ------------------------ |
| entries | list of IndexEntry | One entry per unique word |

## IndexEntry

A single word and the files it appears in.

### Properties

| Name  | Type             | Description                |
| ----- | ---------------- | -------------------------- |
| word  | text             | A normalized word          |
| files | list of FilePath | Files containing this word |
```

**What you discovered:** Writing the types revealed two things:

1. `IndexEntry.word` says "normalized." That's a word-processing decision — lowercased? Stemmed? Stripped of punctuation? This needs an invariant on `build-index`. Go back and add it:

   ```
   - Words are normalized to lowercase before indexing.
   ```

2. `ExtractedText.content` is "raw text." But `extract-content`'s invariant says it "preserves all words." Now that you have the type, you can tighten it: "The output `content` contains every whitespace-delimited word from the source file."

Types sharpen invariants. Invariants reveal gaps in types. This loop is the core of iterative decomposition.

Directory structure:

```
spec.md
abilities/
  index-documents/
    ability.md
    scan-directory/
      ability.md
    extract-content/
      ability.md
    build-index/
      ability.md
concepts/
  filesystem/
    concept.md
  index/
    concept.md
```

## Step 5: Revisit the root

With the sub-abilities defined, look back at `index-documents/ability.md`. Three things need updating:

1. **Its `DirectoryNotFound` failure mode belongs on `scan-directory`**, where the directory access actually happens. Remove it from the root.

2. **Its invariant** "every file…that contains indexable content" can now be sharpened. You've defined what "indexable" means through `extract-content`'s failure modes — a file is indexable if it isn't `UnsupportedFormat`. Update accordingly.

3. **The root now delegates everything to its children.** Its purpose is orchestration: scan → extract → build. It doesn't do independent work, so it needs its own failure modes that only make sense at the orchestration level.

Updated root:

```markdown
# Index Documents

## Purpose

Scans a directory of text-based files and produces a word-to-file index.

### Inputs

| Name           | Type | Description                    |
| -------------- | ---- | ------------------------------ |
| directory_path | text | Path to the directory to index |

### Outputs

| Name  | Type        | Description                               |
| ----- | ----------- | ----------------------------------------- |
| index | SearchIndex | Maps words to the files that contain them |

### Invariants

- Every file in `directory_path` that is a recognized text format appears in at least one index entry.
- Files with unrecognized formats are skipped without failing the entire operation.

### Failure Modes

| Failure Mode     | Condition                                              | System Response                            |
| ---------------- | ------------------------------------------------------ | ------------------------------------------ |
| NoIndexableFiles | All files in the directory have unrecognized formats   | Return error indicating no indexable files |
```

**What changed:** The root now has its own failure mode (`NoIndexableFiles`) that only makes sense at the orchestration level — individual sub-abilities can't know this, because each one processes a single file. The invariant about skipping unrecognized formats is a root-level policy decision.

## Step 6: Know when to stop

Every leaf ability passes the stopping test: its behavior can be stated without ambiguity in a sentence or two.

- **scan-directory:** "Walk a directory and return its files." Clear.
- **extract-content:** "Read a file and return its text." Clear.
- **build-index:** "Map words to files from a list of extracted text." Clear.

If `extract-content` later grew to support PDF parsing, OCR, and format conversion, that one sentence would no longer be sufficient. At that point, decompose it — not before.

## The pattern

Every step in this walkthrough followed the same loop:

1. **Write the ability contract** — purpose, inputs, outputs.
2. **Try to write invariants and failure modes** — discover what's underspecified.
3. **Resolve the gap** — tighten the invariant, add a failure mode, define a type.
4. **Check the decomposition rule** — does the purpose span more than one responsibility?
5. **If yes, decompose and repeat from step 1** for each sub-ability.
6. **If no, it's a leaf.** Move on.

Types emerge from ability contracts. Invariants sharpen when types are defined. Gaps surface when you try to write precise conditions. The spec builds itself incrementally — each piece informs the next.

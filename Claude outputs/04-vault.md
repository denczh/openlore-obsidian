# 04 — The vault

**Status: draft.** How the kernel reads, indexes, edits and saves the notes of a saga.

The vault belongs to the people who write in it. Openlore is a careful second author:
it changes as little as possible, never blocks a person, and never loses what they
wrote.

```mermaid
flowchart LR
    notes[("Notes on disk")]
    subgraph kernel["kernel"]
        parser["parser<br/>text to note"]
        index["index<br/>in memory"]
        snap["snapshot<br/>fixed view"]
        tx["transaction<br/>planned changes"]
        editor["editor<br/>minimal text edits"]
        journal["journal"]
    end
    modules["modules"]
    notes -->|start and changes| parser --> index --> snap
    snap -->|answers queries| modules
    modules -->|planned changes| tx --> editor --> journal
    journal -->|replaces files| notes
```

## What is in a vault

| Path | Contents | Who writes |
|---|---|---|
| `pharos/`, `gens/`, and the other module folders | One note per entity | Its module, and people |
| `saga.md` | The saga's own data | Mythos, and the creator |
| `attachments/` | Images | Mythos, and people |
| `seminarium/` | The game master's raw ideas | Mythos, and people |
| `.openlore/` | Journal and lock. Never in Git | The kernel |
| Anything else | A person's own notes | People only |

Openlore does not index `seminarium/`, hidden folders or a person's own notes, and never
warns about them.

## Anatomy of a note

The names here are illustrative.

```markdown
---
id: inventarium/objects/north_gate
aliases:
  - "North gate"
detail: interactive
inventory: "[[inventarium/inventories/town_walls]]"
---
# North gate

Two oak leaves, reinforced with iron.

## Labels

| label | value |
|---|---|
| state | closed |

## History

| event | change |
|---|---|
| [[chronicon/events/the_siege_ends]] | state: open → closed |
```

| Part | Rule |
|---|---|
| Frontmatter | Flat properties only. One name has one type in the whole vault |
| `id` | The note's path without extension. It identifies the entity |
| Title | The real name, equal to the first alias |
| Description | The text between the title and the first section |
| Sections | Fixed English headings. Tables and lists that Openlore can read |

The type of an entity comes from its folder, never from a property. Links carry the path
from the root of the vault.

The **property dictionary** lists every property, column and section with its type. It
lives in `contracts` as data. From it come the parser's checks, the JSON Schema, and the
file that tells Obsidian how to show each property. A rules package can add properties to
its own sheets.

## Reading: accept everything, warn about the rest

The parser never fails on a note. It keeps what it understands, marks what it does not,
and records a **warning** with the note, the line and the reason.

| Case | What happens |
|---|---|
| Unknown property or section | Kept and ignored |
| Wrong type, broken link, `id` that does not match the path | Warning. The rest of the note works |
| A condition that cannot be read | Treated as a remark for the game master |
| Frontmatter that is not valid YAML | Warning. The note exists, without properties |

## Editing: touch only what changes

The kernel never rewrites a note. It finds the place, changes that piece of text, and
leaves every other byte as it was: order of properties, blank lines, comments, line
endings and unknown sections (`ADR 0009`).

| Edit | Effect on the text |
|---|---|
| Set or remove a property | That property |
| Add to or take from a list | That item |
| Add a row to a table | One new line |
| Change a cell | That cell |
| Add, change or remove a line of a list | That line, with the lines under it |
| Replace the text of a section | That section |
| Add a missing section | The section, in its usual order |

**Every edit is checked before it counts.** The kernel parses the edited text again and
compares. The intended value must have changed, and nothing else. If not, the edit is
refused.

**When the place is unclear, it does not guess.** Two sections with the same heading, or a
table with a broken header, make the edit fail with the line to fix. The event is not
written, and the game master decides.

New notes are written in one standard form, in UTF-8 with LF line endings.

## The index

On start, the kernel reads every note and builds an index in memory (`ADR 0010`):

- notes by `id`, type, property and label;
- links in both directions, so "what points here" is immediate;
- a hash of each file, to notice changes;
- warnings.

It keeps no copy on disk. The index is rebuilt on each start.

*Measured on a prototype parser (Linux, two cores, files already in the system's cache):*

| Notes | Time to build |
|---|---|
| 1,000 | 0.01 s |
| 10,000 | 0.09 s |
| 50,000 | 0.5 s |

Windows with an antivirus and cold files will be slower. The first version has to measure
it there. The goal is under 3 seconds for 10,000 notes.

**Following changes.** The kernel watches the folder and reads again the notes that change.
File watchers can miss events, so it also compares the whole vault when a session starts,
and compares the notes involved before every commit.

**Snapshots.** A query sees one fixed version of the vault from beginning to end, even if a
note changes meanwhile. Inside a transaction, the view also includes the changes already
planned.

## Transactions

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Checking: commit
    Checking --> Refused: wrong folder, unclear place or hand edit
    Checking --> Journaled: all valid
    Journaled --> Replacing
    Replacing --> Done: every file replaced
    Replacing --> Waiting: a file stays busy
    Waiting --> Replacing: retry, or next start
    Refused --> Planning: plan again
    Done --> [*]
```

1. **Check.** Each change is in the folder of its module, each edit passes its own check,
   and each file still has the hash it had when it was read.
2. **Journal.** The full new text of every file, with the old and new hashes, goes to
   `.openlore/journal/`. Once it is safely on disk, the event counts as accepted.
3. **Replace.** Each note is replaced in one step by its new version.
4. **Finish.** The journal is deleted and the index moves forward.

**After a crash**, the next start looks at the journal:

| Journal | File on disk | Action |
|---|---|---|
| Incomplete | Untouched | Delete the journal. Nothing had been written |
| Complete | Has the old hash | Replace it |
| Complete | Has the new hash | Already done |
| Complete | Has another hash | A person edited it since. Keep both texts and ask the game master |

No other commit starts while a journal is waiting. On Windows, a program that holds a file
open can stop it from being replaced, so the kernel retries for a short time before it
waits and says which file is busy.

## Living with Obsidian

Obsidian is a second program writing the same files. By default it saves about two seconds
after the last key, and a note open in a tab does not always show a change made from
outside. The plugin therefore takes part in each commit:

```mermaid
sequenceDiagram
    participant K as Kernel
    participant P as Plugin
    participant O as Obsidian
    K->>P: about to write these notes
    P->>O: save the ones open with unsaved text
    P-->>K: ready
    K->>K: check hashes, journal, replace
    K->>P: written
    P->>O: refresh the open tabs
```

If the save changed one of those notes, the hash no longer matches and the changes are
planned again on the new text. If the plugin does not answer in time, the commit goes on:
the hash check still protects everything already on disk. Keys pressed in the last instant
are the one thing that cannot be fully protected.

## Names and renames

- File names are lowercase ASCII with underscores. `contracts` holds the one function that
  turns a real name into a file name.
- Two names that differ only in case count as the same, because Windows treats them so.
  Names that Windows reserves, such as `con` or `aux`, get a final underscore.
- Renaming an entity changes its `id`, so every link to it has to change as well. It is a
  single kernel operation that updates the note, its links, its images and its folder of
  badges in one commit. It is the only operation that writes in the folders of several
  modules, and it can change nothing but the link (`ADR 0012`).
- If a person renames a note in Obsidian, Obsidian updates the links. The kernel notices
  that the `id` no longer matches and offers to correct it, with its images and badges.

Openlore never deletes an entity. In the world, things end through an event. Removing a
note is something only a person does.

## Save points in Git

Every event is on disk at once. Git adds points to come back to (`ADR 0011`).

| Moment | Save point |
|---|---|
| A session starts with changes not yet saved | "Preparation", so that play starts clean |
| A scene ends, if it is not inside another | Yes |
| A session ends | Yes |
| Before and after merging branches, applying a seed, renaming, changing rules packages or migrating | Yes |
| Openlore stops with changes not yet saved | Yes |

The message has a readable first line and then data that Openlore can read:

```
Scene: The siege ends

Openlore-Kind: scene
Openlore-Scene: chronicon/scenes/the_siege_ends
Openlore-Session: chronicon/sessions/session_012
Openlore-Now: 12500
```

- A save point includes what people edited by hand.
- **Going back during play is never a Git operation.** A mistake is corrected with another
  event. Save points are for recovery and for comparing.
- No save point is made while a journal is waiting.
- Automatic backups from other tools would mix with these. Mythos warns if it finds one
  active in the vault.

## Versions of the format

`saga.md` holds `format_version`.

| The vault is | Openlore |
|---|---|
| Of its own version | Works normally |
| Older | Opens it read-only and offers to migrate, with a save point before and after |
| Newer | Opens it read-only and says so |

## What has to be proved

Each of these becomes a test of the kernel.

1. Editing any note and undoing the edit gives back the same bytes.
2. An edit never changes a value that it was not asked to change, on notes generated at
   random and on real notes written by people.
3. Stopping the process at any step of a commit leaves, after the next start, all of the
   event or none of it.
4. A note changed by hand between reading and writing is never overwritten.
5. A change outside the folder of its module is refused.
6. The index after any series of changes equals one built from scratch.

## Open

- Whether large images use Git LFS.
- The transcription standard for each alphabet, needed by the file-name function.
- How Obsidian resolves links inside the preparation area of `seminarium/`.

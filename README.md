# Segments

Michael Crichton reportedly developed a method of plotting out stories using 3 x 5 inch index cards while at Harvard Medical School. Cards would be kept in his pocket and he would write ideas down on the cards as they occurred to him. At the end of a day, the filled cards would be placed in a shoebox and his pocket would be filled with a fresh batch of blank cards for the next day. When the shoebox was full, he would take the cards out of the box, lay them out on a large table, and arrange his plot elements by shuffling the cards around into the order he wanted to tell the story. Once he was satisified he had a good plotting sequence, he could return to the arranged cards to review them, to add new cards, such as to set up and pay off some element in the plot. After several days of stability, the stack of cards could be stored in their order, and the first card could be drawn out to write the first paragraph of the story.

Slavoj Žižek is a prolific writer of paperback philosophy. He describes his approach thusly:

>I have a very complicated ritual about writing. It’s psychologically impossible for me to sit down, so I have to trick myself. I elaborate a very simple strategy which, at least, with me, works. I put down ideas, but I put them down usually already in a relatively elaborate way, like the line of thought already written, full sentences, and so on.
>
>So, up to a certain point I’m telling myself: no, I’m not yet writing, I’m just putting down ideas. Then, at a certain point, I tell myself: everything is already there, now I just have to edit it. So that’s the idea, to split it into two: I put down notes, I edit it. Writing disappears.

Žižek also [mentioned](https://www.youtube.com/watch?v=AK_P2TGUlpg&t=5m13s) the approach of Hitchcock:

>And this is how true artists like Hitchcock, even if they are sometimes commercial, do it. You know how he was doing his films? He didn't begin with story. He had certain ideas -- this movement of the camera, this shot -- and then he invented a story to be able to use there all these formal movements and so on and so on.

There is a long, rich history of compiling catalogued databases of rearrangable elements.

Segments is a toolset applicable to writing, for collecting text segments together with various tags in a local SQLite database, with a GUI for entry, editing and browsing, and a script for imports.

![](segments_1.png)

## What is included

- `segments` (GUI)
    - Enter new segments quickly.
    - Browse existing segments and open them for editing.
    - Export all segments to a Markdown file.
    - Export a filtered Markdown file by selecting tags for projects and categories.
- `import_segments_from_md` (CLI)
    - Import a Markdown file (in the same form as the export format) into a SQLite database.
    - Create the database (and table) automatically if it does not exist.

## Setup

```bash
pip install --user dataset docopt ttkthemes
```

## Using `segments` (GUI)

The GUI can be launched by executing the `segments` script. It has various optional arguments (viewable using `--help`), to set the (ttkthemes) theme of the GUI, the filename of the database etc.

### How data is stored

Data is stored as one row per segment with columns like the following:

- `uuid4t8`: unique identifier
- `timestamp_utc`: timestamp in UTC
- `references`: perhaps used to provide a list of references, sources etc. for the current segment, such as authors, DOIs etc.
- `status`: perhaps used to express whether the segment has been moved elsewhere or incorporated somewhere
- `projects`: comma-separated list of tags for projects (such as specific books, stories etc.
- `categories`: comma-separated list of tags describing the current segment (e.g. dialogue, quotations, concepts)
- `content`: the actual content of the segment

### Tabs

- **Entry**
    - Main content editor
    - Radio buttons to autofill the most frequently-used tags for projects and categories in the relevant list of tags field
    - Metadata fields and autofill buttons for UUID4T8 and UTC timestamps
    - If a segment with the same `uuid4t8` already exists, the default intended behaviour is to update/overwrite that row (so reimporting the same file to the same database is intended to be idempotent).
- **Browse**
    - Scrollable table of existing database records
    - Open a record in the Entry tab for editing
- **Export**
    - Options to select the most frequently-used tags for projects and categories
    - If no tags are selected, everything is exported.
    - If any tags are selected, any records matching at least one selected tag is exported.

### Keyboard shortcuts

- `Ctrl` + `Enter`: save the current record

## Markdown export format

The export is a plain Markdown file consisting of repeated blocks like:

```Markdown
## segment 5a78b134

- timestamp: 2025-12-16T1929Z
- references: dinner conversation
- projects: Permission Impossible, science-adventure
- categories: phrasing
- status: draft

### content

Some text here.
```

A segment begins at a line starting with `## segment `. The content begins after the `### content` heading and continues until the next segment header or the end of the file.

## Using import_segments (CLI)

This script is intended to take a Markdown export file (in a format like that shown) and import it into a SQLite database, creating the database/table if needed. It has optional arguments (viewable using `--help`) which can be used to specify the database file, database table etc.

## Paths

Paths specified to arguments are resolved against the current working directory. Absolute paths can be used.

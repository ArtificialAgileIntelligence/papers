# Papers

A curated, machine-readable collection of research papers, key findings, and topic
hubs about Agile intelligence.

## Structure

```text
papers/<id>.md    — one file per paper     (type: paper)
findings/<id>.md  — one file per finding   (type: finding)
topics/<id>.md    — one file per topic hub (type: topic)
```

The file name is always `<id>.md`. Ids are stable kebab-case strings: **never rename
or reuse an existing `id`**.

## Frontmatter schema

Every entry is a Markdown file that starts with YAML frontmatter (`---` delimited).
All entries share three required fields:

| field   | type   | description                                        |
|---------|--------|----------------------------------------------------|
| `id`    | string | stable kebab-case id; equals the file name stem    |
| `type`  | string | `paper`, `finding`, or `topic`                     |
| `title` | string | human-readable title                               |

### Papers (`papers/<id>.md`, `type: paper`)

| field     | type          | description                                   |
|-----------|---------------|-----------------------------------------------|
| `authors` | list[string]  | author names, in publication order            |
| `year`    | int           | publication year                              |
| `venue`   | string        | journal/conference, volume/issue, pages/art.  |
| `doi`     | string        | DOI, without URL prefix                       |
| `links`   | list[map]     | external links, each `{label, url}`           |
| `tags`    | list[string]  | kebab-case tags                               |
| `topics`  | list[string]  | ids of topic hubs this paper belongs to       |
| `related` | list[string]  | ids of connected findings and papers          |

### Findings (`findings/<id>.md`, `type: finding`)

| field         | type         | description                                  |
|---------------|--------------|----------------------------------------------|
| `summary`     | string       | factual summary of the finding               |
| `supported_by`| list[string] | ids of papers that support this finding      |
| `topics`      | list[string] | ids of topic hubs this finding belongs to    |
| `related`     | list[string] | ids of connected findings and papers         |

### Topics (`topics/<id>.md`, `type: topic`)

| field      | type         | description                              |
|------------|--------------|------------------------------------------|
| `papers`   | list[string] | ids of papers in this topic              |
| `findings` | list[string] | ids of findings in this topic            |

## Linking conventions

- Cross-reference entries in the Markdown body with **relative** links, e.g.
  `../papers/russo-2021-agile-success-model.md` from a finding, or
  `verwijs-russo-2023-scrum-team-effectiveness.md` within `papers/`.
- Keep links **bidirectional**. If entry A lists entry B in a reference field, B must
  list A in the corresponding reverse field:

| A lists B in…            | B must list A in…                          |
|--------------------------|--------------------------------------------|
| `topics` (paper)         | `papers` (topic)                           |
| `topics` (finding)       | `findings` (topic)                         |
| `supported_by` (finding) | `related` (paper)                          |
| `related` (paper→paper, finding→finding, finding→paper) | `related` |
| `related` (paper→finding) | `supported_by` or `related` (finding)     |

- Keep entries factual: cite the paper, don't editorialize.
- Verify every external link you add (DOI resolves, publisher pages exist).

## Adding an entry

1. Pick a new kebab-case `id`; never reuse or rename an existing one.
2. Create `<dir>/<id>.md` with frontmatter matching the schema above.
3. Add relative Markdown links in the body to every connected entry.
4. Add the new id to the reverse fields of every entry it connects to
   (see the bidirectionality table above).
5. Verify all internal links resolve and all external links work.

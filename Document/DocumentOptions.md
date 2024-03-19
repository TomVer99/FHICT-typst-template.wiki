<!-- markdownlint-disable MD041 -->

### `title`

The title of the document. This is used in the metadata of the document and on the cover page.

```typst
title: "Document title"
```

The default value is `"Document Title"`.

---

### `subtitle`

The subtitle of the document. This is used on the cover page.

```typst
subtitle: "Document subtitle"
```

The default value is `"Document Subtitle"`.

---

### `subtitle-lines`

The amount of lines the subtitle should take up. This is used on the cover page. If the subtitle is too long, it will be split over multiple lines. The layout on the cover page will not automatically adjust to this, so you will have to adjust the layout yourself if you want the layout to look good.

```typst
subtitle-lines: 2
```

The default value is `1`.

---

### `authors`

The authors of the document. This is used in the metadata of the document and on the cover page. You can specify multiple authors, but specifying too many will cause the cover page to look bad. You can also choose to not specify any authors, in which case the metadata and cover page will not contain any author information.

Each author can have a name and an email address. The name is required, but the email address is optional. The email address will not be put in the metadata of the document, but it will be put on the cover page.

If you want you can mark any part of the name as sensitive. If the censor option is enabled, the sensitive parts will be censored in the generated document. If you choose to censor part of the author's name, you will need to specify the name as `content` in a specific way. You can not do this for the `email` field.

If you want to use the name of type `content` (in order to censor part of the name for example), you will need to specify the name as follows:

`name: (content: [` The name that will appear in doc (use the `sensitive` function here) `], string: "` The name that will appear in the metadata (do not use the `sensitive` function here) `")`

```typst
authors: (
(
    name: (content: [Tom #sensitive("V.")], string: "Tom V."),
    email: "Some email",
),
),
```

Or a more simple example (cant be censored) would be:

```typst
authors: (
(
    name: "Tom V.",
    email: "Some email",
),
),
```

Take note that if the `name` field is of type content `[xxx]` and the censor option is enabled, the entire name will be left out of the metadata even if no call is made to the `sensitive` function.

The email will never be included in the metadata.

The default value is `none`.

---

### `version-history`

The version history of the document. You can specify any number of versions, but specifying too many will cause the version history to flow over to the next page. You can also choose to not specify any versions, in which case the version history will not be included in the document.

```typst
version-history: (
    (
        version: "1.0",
        date: "2023-11-04",
        author: [Tom #sensitive("V.")],
        changes: "Initial version",
    ),
),
```

The default value is `none`.

---

### `glossary-terms`

The glossary terms of the document. You can specify any number of terms. The terms you specify will appear in the glossary of the document. These will be sorted alphabetically. Terms that are not used in the document will not appear in the glossary. If no terms are used in the document, but the glossary option is enabled, the glossary heading will appear but no content will be shown. If the glossary option is disabled, the glossary will not be included in the document.

```typst
glossary-terms:(
    (
        key: "fhict",
        short: "FHICT",
        long: "Fontys Hogeschool ICT",
        desc: [Fontys University of Applied Sciences],
    ),
    (
        key: "wip",
        short: "W.I.P.",
        long: "Work In Progress",
    ),
),
```

The default value is `none`.

---

### `glossary-front`

Specifies whether the glossary should be placed in the front of the document. If this is set to `false`, the glossary will be placed in the back of the document.

```typst
glossary-front: true
```

The default value is `false`.

---

### `bibliography-file`

The bibliography file of the document. This is used to generate the bibliography of the document. If no bibliography file is specified, the bibliography will not be included in the document. If no sources are used in the document, the bibliography will not be included in the document.

```typst
bibliography-file: "my-sources.bib",
```

Important: The bibliography file path is relative to the **Template** file, not the document file you are using the template in.

The default value is `none`.

---

### `citation-style`

The citation style of the document. This is used to generate the bibliography of the document.

```typst
citation-style: "ieee"
```

The default value is `"ieee"`.

---

### `toc-depth`

The depth of the table of contents. This is used to generate the table of contents of the document. The depth specifies how many levels of headings will be included in the table of contents.

```typst
toc-depth: 3
```

The default value is `3`.

---

### `disable-toc`

Specifies whether the table of contents should be disabled. If this is set to `true`, the table of contents will not be included in the document.

```typst
disable-toc: false
```

The default value is `false`.

---

### `disable-chapter-numbering`

Specifies whether the headings will be numbered. If this is set to `true`, the headings **in the entire document** will not be numbered.

```typst
disable-chapter-numbering: false
```

The default value is `false`.

---

### `pre-toc`

The pre-toc of the document. Here you can put any content you want to appear before the table of contents. This is useful if you want to use an abstract or a preface.

```typst
pre-toc: [
    = Summary
    This document will show all the features of the FHICT Template.

    In this `pre-toc` section you can do anything you want, but it will not be shown in the Table of Contents.

    = Im a Heading that comes before the Table of Contents
],
```

The default value is `none`.

---

### `appendix`

The appendix of the document. Here you can put any content you want to appear in the appendix. The heading numbering in the appendix is different from the rest of the document (A.A). The appendix will be placed at the end of the document, after the bibliography and glossary. Only level 1 headings in the appendix will show up in the table of contents.

```typst
appendix: [
    = Appendix
    Some content that will appear in the appendix.
],
```

The default value is `none`.

---

### `table-of-figures`

Specifies whether the table of figures should be included in the document. If this is set to `true`, the table of figures will be included in the document.

```typst
table-of-figures: true
```

The default value is `none` (setting it to `false` also disables it).

---

### `table-of-listings`

Specifies whether the table of listings should be included in the document. If this is set to `true`, the table of listings will be included in the document.

```typst
table-of-listings: true
```

The default value is `none` (setting it to `false` also disables it).

---

### `watermark`

The watermark of the document. This is used to generate the watermark of the document. If no watermark is specified, the watermark will not be included in the document.

```typst
watermark: "THIS IS A WATERMARK",
```

The default value is `none`.

---

### `censored`

Specifies whether the censor option should be enabled. If this is set to `1`, the censor option will be enabled.

```typst
censored: 1
```

The default value is `0`.

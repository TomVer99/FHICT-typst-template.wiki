<!-- markdownlint-disable MD041 -->

### `title`

The title of the document. This is used in the metadata of the document and on the cover page.

```typst
title: "Document title"
```

The default value is `"Document Title"`.

### `subtitle`

The subtitle of the document. This is used on the cover page.

```typst
subtitle: "Document subtitle"
```

The default value is `"Document Subtitle"`.

### `authors`

The authors of the document. This is used in the metadata of the document and on the cover page. You can specify multiple authors, but specifying too many will cause the cover page to look bad. You can also choose to not specify any authors, in which case the metadata and cover page will not contain any author information.

Each author can have a name and an email address. The name is required, but the email address is optional. The email address wil not be put in the metadata of the document, but it will be put on the cover page.

If you want you can mark any part of the name or email address as sensitive. If the censor option is enabled, the sensitive parts will be censored in the generated document.

```typst
authors: (
(
    name: [Tom #sensitive("V.")],
    email: [#sensitive("some.email@address")],
),
),
```

The default value is `none`.


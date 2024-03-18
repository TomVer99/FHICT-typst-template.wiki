<!-- markdownlint-disable MD041 -->

For the terms, the `glossarium` package is used. This package tracks all terms and when and where they are used.

By using the `glossary-terms` document option, you can add a list of terms to the document. This must be an array of elements, and each element must have specific properties. The properties are:

- `key`: What you want to use to reference the term.
- `short`: The short version of the term. This will always appear in the document.
- `long`: The long version of the term. This will appear the first time the term is used in the document.
- `desc`: An optional description of the term. This will appear in the glossary.

You can also define this in another file, and use the same glossary list for multiple documents. This is possible because only the terms that are used in a document are displayed in the glossary.

An example of how to use the glossary array:

```typst
#let term_list = (
  (
    key: "fhict",
    short: [FHICT],
    long: [Fontys Hogeschool ICT],
    desc: [Fontys University of Applied Sciences],
  ),
  (
    key: "wip",
    short: [W.I.P.],
    long: [Work In Progress],
  ),
  (
    key: "unused",
    short: [UNUSED],
    long: [Unused],
  )
)
```

This list does not have to be in the same document as the document options. You can also define this list in a separate file and then use it in the document options.

```typst
#import "./terms.typ": term_list
```

You can then use this list in the document options:

```typst
glossary-terms: term_list
```

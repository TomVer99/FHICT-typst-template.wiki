<!-- markdownlint-disable MD041 -->

[TOC]

## Purpose

The `#hlink` function is used to create a styled hyperlink.

## Parameters

| Name | Required? | Description |
| - | - | - |
| `url` | Yes | The URL to link to. |
| `content` | No | The text that is displayed. If not text is provided, the URL is used. |

## Example

```typst
#hlink("www.google.com", content: "Google")
```

The above example will produce the text "Google" that is a hyperlink to "www.google.com".

```typst
#hlink("www.google.com")
```

The above example will produce the text "www.google.com" that is a hyperlink to "www.google.com".

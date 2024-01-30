<!-- markdownlint-disable MD041 -->

## Purpose

The `sensitive` function is used to be able to hide sensitive information in generated files (such as PDFs). The text is replaced with a string of characters that is the same length as the original text, making it impossible to directly read or copy the text.

## Parameters

| Name | Required? | Description |
| - | - | - |
| `text` | Yes | The text that is displayed. |

## Example

```typst
#sensitive("This is sensitive information")
```

If the `censored` option is set to 0, the above example will produce the text "This is sensitive information". If the `censored` option is set to 1, the above example will produce the text "█████████████████████████████".

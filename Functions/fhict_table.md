<!-- markdownlint-disable MD041 -->

## Purpose

The `fhict_table` function is used to create a styled table.

## Parameters

| Name | Required? | Description |
| - | - | - |
| `columns` | Yes | The number of columns the table should have and the width of each column. |
| `content` | Yes | The content of the table. |
| `background_color_heading` | No | The background color of the heading row. |
| `background_color` | No | The background color of the table. |
| `text_color_heading` | No | The text color of the heading row. |
| `text_color` | No | The text color of the table. |
| `top_colored` | No | Whether the top border of the table should be colored. |
| `left_colored` | No | Whether the left border of the table should be colored. |

## Example

```typst
#fhict_table(
  columns: (auto, auto, auto, 1fr),
  content: (
    ("Header 1", "Header 2", "Header 3", "Header 4"),
    ("Cell 1", "Cell 2", "Cell 3", "Cell 4"),
    ("Cell 1", "Cell 2", "", "Cell 4"),
  ),
)
```

The above example will produce a table that looks like this (except with the colors of the theme):

| Header 1 | Header 2 | Header 3 | Header 4 |
| - | - | - | - |
| Cell 1 | Cell 2 | Cell 3 | Cell 4 |
| Cell 1 | Cell 2 | | Cell 4 |

```typst
#fhict_table(
  columns: (auto, auto, auto, 1fr),
  content: (
    ("Header 1", "Header 2", "Header 3", "Header 4"),
    ("Cell 1", "Cell 2", "Cell 3", "Cell 4"),
    ("Cell 1", "Cell 2", "", "Cell 4"),
  ),
  background_color_heading: rgb("4272f5"),
  text_color_heading: rgb("f5a142"),
  background_color: rgb("f54242"),
  text_color: rgb("42f5a1"),
)
```

The above example will produce a table that will have the same content as the previous example, but with different colors.

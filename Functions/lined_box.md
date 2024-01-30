<!-- markdownlint-disable MD041 -->

## Purpose

The `lined_box` function is used to create a simple styled lined box.

## Parameters

| Name | Required? | Description |
| - | - | - |
| `title` | Yes | The title of the lined box. |
| `content` | Yes | The content of the lined box. |
| `line-color` | No | The color of the lines in the lined box. |

## Example

```typst
#lined_box("lined_box", [
  This is a lined_box. This box can be used to indicate anything you want.
])
```

The above example will produce a lined box that has red lines.

```typst
#lined_box("lined_box, but black", [
  You can also change the color of the lines.
], line-color: black)
```

The above example will produce a lined box that has black lines.

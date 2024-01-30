<!-- markdownlint-disable MD041 -->

## Purpose

The `text_box` function is used to create a simple styled text box.

## Parameters

| Name | Required? | Description |
| - | - | - |
| `content` | Yes | The content of the text box. |
| `background-color` | No | The background color of the text box. |
| `stroke-color` | No | The color of the border of the text box. |
| `text-color` | No | The color of the text in the text box. |

## Example

```typst
#text_box[
  I am a grey box!
  You can use me for a less intrusive box.

  Put whatever you want in here. $I = V / R$
]
```

The above example will produce a text box that is grey and has a black border.

```typst
#text_box(background-color: fontys_purple_2,
stroke-color: fontys_purple_1, text-color: fontys_blue_1)[
  You can also customize the color of the background, stroke and text.
]
```

The above example will produce a text box that has the colors of the Fontys theme.

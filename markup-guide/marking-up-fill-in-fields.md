# Marking up fill-in fields (dots)

Use fill-in fields for blank spaces to be completed on a form, instead of typing a row of dots.
The dots adjust to the available space in the web view and PDF, including inside table cells.

Add fields in **Edit** mode using text markup. The keyword `fillin` must be lowercase.

## A blank to the end of the line

Put `{{fillin}}` at the end of a paragraph to fill the remaining line width:

```text
Name: {{fillin}}
```

![Rendered output: Name followed by dots reaching the end of the line.](../.gitbook/assets/fillin-full-width.png)

For a whole blank line, put `{{fillin}}` in a paragraph on its own. Inside a table-cell
paragraph, the dots extend to the cell's content edge. If a long label wraps, the field follows
it and fills the remaining space on its final line.

## Two blanks on the same line

Give each field an explicit width when another label or field follows it:

```text
Name: {{fillin{width 5em}}} Date: {{fillin{width 4em}}}
```

![Rendered output: Name and Date each followed by a separate dotted blank on the same line.](../.gitbook/assets/fillin-two-fields.png)

Here `em` measures the width relative to the text size. Increase or decrease the numbers to
suit the form. Choose widths that fit alongside the labels; otherwise the line may wrap.
For more structured layouts, such as several aligned columns of fields, use a
[table](marking-up-tables.md).

A field without a width fills the remaining line only when it is at the end of the paragraph.
Elsewhere it uses a short blank, so specify a width for fields within a sentence.

## Editing fields in tables

You can edit the surrounding table in the table editor. The fields appear as protected
placeholders and are preserved when you save. To add a field or change its width, use text
markup rather than typing dots into the table editor.

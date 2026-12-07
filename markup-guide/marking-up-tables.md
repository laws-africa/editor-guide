# Marking up tables

After working through this section, you should be able to:

* Mark up a table
* Mark up heading and content cells
* Mark up quoted content in a table cell
* Merge cells horizontally and vertically
* Mark the end of a table
* Set table and cell formatting with classes.

## Marking up a table <a href="#marking-up-a-footnote" id="marking-up-a-footnote"></a>

The pattern for tables is as follows:

* On a new line, the `TABLE` keyword
* Below it, indented, the `TR` (table row) keyword
* Below it, indented, either the `TH` (table heading) or `TC` (table content) keyword for each cell in the row
* Below each of those, indented, the content of the cell
* To mark the end of a table, unindent the text.

### Example

```
TABLE
    TR
        TH
            Heading 1
        TH
            Heading 2
    TR
        TC
            Content 1
        TC
            Content 2
            
Regular old text.
            
```

will look like this in View mode:

![](<../.gitbook/assets/image (203).png>)

## Marking up quoted content

The pattern for quoted content is as follows:

* On a new line inside a `TH` or `TC` block, the `QUOTE` keyword
* Optionally, `{startQuote “}` immediately after (no space after the keyword)
* Below it, indented, the keyword of the quoted element
* Below that, indented, the content of the quoted element
* To mark the end of the quote, unindent the text.

{% hint style="info" %}
The above is the same logic as for [Marking up the structure](marking-up-the-structure.md), with the addition of the `QUOTE` keyword being the only difference.
{% endhint %}

### Example

```
TABLE
    TR
        TH
            Heading 1

        TH
            Heading 2

    TR
        TC
        
            Something about section 21:

            QUOTE{startQuote “}

                SEC 21 - Head

                    Content of section 21—
                    
                    PARA (a)
                    
                        first paragraph:
                        
                        SUBPARA (i)
                        
                            first subparagraph;
                    
                        SUBPARA (ii)
                        
                            second subparagraph;
                    
                    PARA (b)
                    
                        second paragraph,
                        
                    wrap-up text of section 21.”
                    
            Some more text talking about section 21.


        TC
            Content 2

```

will look like this in View mode:

![](<../.gitbook/assets/image (195).png>)

## Merging cells horizontally

To merge cells horizontally, we use the `colspan` keyword, as follows:

* Immediately after either `TH` or `TC` (no space), `{colspan`&#x20;
* &#x20;The total number of cells to merge horizontally, e.g. `3`
* &#x20;The closing `}`.

### Example

```
TABLE

    TR
        TH{colspan 2}
            Spans both columns
            
    TR
        TC
            First cell's content
        
        TC
            Second cell's content
```

will look like this in View mode:

![](<../.gitbook/assets/image (162).png>)

{% hint style="info" %}
Note how the first row in Edit mode only has one `TH`.
{% endhint %}

## Merging cells vertically

To merge cells vertically, we use the `rowspan` keyword, as follows:

* Immediately after either `TH` or `TC` (no space), `{rowspan`&#x20;
* &#x20;The total number of cells to merge vertically, e.g. `3`
* &#x20;The closing `}`.

### Example

```
TABLE
    TR
        TH
            Heading 1
        TH
            Heading 2
    TR
        TC{rowspan 2}
            Rows 1 and 2, Column 1
        TC
            Row 1, Column 2
    TR
        TC
            Row 2, Column 2
    TR
        TC
            Row 3, Column 1
        TC
            Row 3, Column 2

```

will look like this in View mode:

![](<../.gitbook/assets/image (264).png>)

{% hint style="info" %}
Note how the third row in Edit mode only has one `TC`, which will be in the second column.

If `{rowspan 2}` had been applied to the second column in the second row instead, the third row's one `TC` would be in the first column in View mode, but unchanged in Edit mode.
{% endhint %}

## How to insert a table in Edit mode

1. Enter Edit mode.
2. Click **Insert** and then **Insert table**.
3. Click **Update**.

Laws.Africa will add a simple table with two rows and two columns.

## How to copy a table from a Word document

You can copy and paste a table from a Word document.

1. Highlight the table in the Word document.
2. Copy the table to the clipboard (with Ctrl+C or choosing **Copy** from the **Edit** menu).
3. In Laws.Africa, enter Edit mode.
4. Position the cursor at the start of the line where you would like to place the table.
5. Paste the table with Ctrl+V or by choosing **Paste** from your browser's **Edit** menu.
6. Adjust the table’s indentation to place it in the right part of the document.

Pasting a whole Word table in **Edit** mode carries over supported table and cell borders,
including gaps. Indigo draws the imported lines in the publication’s standard border style.
After you click **Update**, check the table in **View** mode, especially around merged cells.

## How to edit a table

![Table editor toolbar, with the Table Formatting gear button and selected-cell text size control](../.gitbook/assets/table-formatting-toolbar.jpg)

1. Click **Edit table** to enter table edit mode.
2. Insert or delete columns and rows using **Insert** and **Delete**.
3. Merge cells by highlighting them and clicking **Merge cells**.
4. Mark heading cells by highlighting them and clicking **Heading**.
5. Resize columns by dragging the border between them.
6. Adjust the formatting using the controls described below.
7. Click **Update** to apply your changes, or **Cancel** to discard them. Save the document when you have finished editing.

### Format the whole table

Click the **gear button** (**Table Formatting**) to open the table-wide settings. You do not need to select any cells.

* **Text size**: choose Default, Normal, Small, Extra small or Extra-extra small.
* **Alignment**: choose Default, Left, Centre, Right or Justify. Justify aligns text with both sides of the cell.
* **Remove cell padding**: remove the space between the cell contents and its edges throughout the table.
* **Remove cell borders** sets the table default to no borders. Borders you explicitly add to
  cells still apply. The editor shows dotted guides so you can find cells in a borderless table.
  Only actual borders appear in published HTML and PDFs.

Uncheck either checkbox to remove that table-wide setting. Padding and borders are separate settings; padding classes on individual cells remain in place.

### Format selected cells

Click inside a cell, or drag across cells to select several. Use the **A (font) dropdown** beside Bold, Italic and Underline to change the selected cells' text size. Use the alignment buttons to choose Default, Left, Centre, Right or Justify for those cells.

Cell controls are disabled when no cells are selected. If selected cells have different size settings, the size control shows **Mixed**. Choosing a size applies it to all selected cells. Alignment buttons show the setting shared by the selection; a mixed selection has no shared alignment highlighted.

A cell's own setting takes precedence over the table's setting. For example, you can make a table Small and its heading cells Normal. Paragraphs with their own formatting inside a cell keep that formatting when the table is saved.

### Change the borders of selected cells

1. Click **Edit table**. Click inside one cell or drag across several cells to select them.
2. Open **Borders** in the table toolbar and choose a command.
3. Click **Update** to apply your changes, then save the document when you finish editing.

* **Top border**, **Right border**, **Bottom border** and **Left border** add a line along
  that outside edge of the selection.
* **All borders** adds the outside borders and the dividers between selected cells.
* **No borders** removes the outside borders and the dividers between selected cells.
* **Reset to table default** clears the border settings on the selection so it follows the
  whole table’s border setting again.

Two neighbouring cells share one border. Changing that border from either cell changes the
same line. To add just a line under a heading in a borderless table, select the heading cells
and choose **Bottom border**.

### Default and Normal

**Default** removes the size or alignment setting from the table or selected cells, allowing the surrounding content and publication defaults to determine the result. It does not remove other formatting. For a cell, Default usually means following the table's setting.

**Normal** explicitly selects the document's normal text size, even inside a smaller table. Similarly, **Left** explicitly selects left alignment; use Default to follow the inherited alignment instead.

The exact sizes and defaults can differ between publications. See the [formatting reference](marking-up-formatting.md#text-size-and-alignment-classes) for the available classes, and the [Kenya Annual Supplement guide](../style-guides/kenya-annual-supplement.md) for its specific rules.

For help with broken tables or incorrect column counts, see [Table errors](../how-tos/mark-up/tables/table-errors.md).

## Formatting tables and cells

Add formatting classes immediately after `TABLE`, `TH` or `TC`, with a full stop before each class. Keep any `colspan` or `rowspan` attributes after the classes.

```
TABLE.akn--text-small.akn--text-justify
    TR
        TH.akn--text-normal{colspan 2}
            Fees
    TR
        TC
            Application fee
        TC.akn--text-right
            100.00
```

This table uses Small, justified text. Its heading uses Normal text, and the amount is right-aligned. Cells without their own setting follow the table. Repeating Small on a cell would keep the same size; it would not make the text smaller again.

To remove padding from every cell, use `TABLE.akn--no-padding`. To remove it from just one cell, use `TH.akn--no-padding` or `TC.akn--no-padding`.

Use `TABLE.akn--no-border` to make the table borderless by default. You can combine the
table’s border, padding, size and alignment classes.

```
TABLE.akn--no-border.akn--no-padding.akn--text-small
    TR
        TC
            Name:
        TC
            ........................................
```

For the complete list of sizes, alignments and inheritance rules, see [Marking up formatting](marking-up-formatting.md#text-size-and-alignment-classes). You can also apply these settings using the [table editor](#how-to-edit-a-table).

### Mark up individual cell borders

Add a class to a `TC` or `TH` to control a side. For example, `akn--border-bottom` adds a
bottom border and `akn--no-border-right` removes a right border. Use `top`, `right`, `bottom`
or `left` in the class name. Edges without an explicit setting follow the table default.

In this example, the table is borderless except for a line under the heading.

```
TABLE.akn--no-border
    TR
        TH.akn--border-bottom{colspan 2}
            Fees
    TR
        TC
            Application fee
        TC
            100.00
```

## Exercises

### Editing a table <a href="#exercise" id="exercise"></a>

Copy the table below into your document:

1. Enter Edit mode.
2. Copy the text below.
3. Paste the table into your document and click **Update**.

```
    TABLE
      TR
        TC
          Vegetables

        TC
          Fruits

      TR
        TC
          Cucumber

        TC
          Apples

      TR
        TC
          Carrots

        TC
          Pears

      TR
        TC
          Lettuce

        TC
          Oranges

      TR
        TC
          Tomatoes

        TC

```

It should look something like this:

| Vegetables | Fruits  |
| ---------- | ------- |
| Cucumber   | Apples  |
| Carrots    | Pears   |
| Lettuce    | Oranges |
| Tomatoes   |         |

Now make the header cells bold.

1. Click **Edit table**.
2. Highlight the header cells individually or as a group and click **Heading**.

A tomato is [actually a fruit](https://en.wikipedia.org/wiki/Tomato#Fruit_versus_vegetable). Put it under both columns by merging the two cells in the tomato row.

1. Select the Tomatoes cell and the one next to it by dragging the mouse.
2. Click **Merge cells**.

### Structuring a table

Copy the text below and paste it into a practise document, then see the instructions that follow.

```
Big Heading A

Heading 1, Heading 2, Heading 3

Subheading 1, Content 1, Content 2

Content 1, Content 2

```

1. Insert the `TABLE` keyword before row 1, and indent all the rows under it.
2. Insert the `TR` keyword before each row, and indent each row under it.
3. In the first row, insert the `TH` keyword before the Big Heading, have it span all three columns, and indent the text below it.
4. In the second row, insert the `TH` keyword before each Heading, and indent the text below it. You can delete the commas between the Headings.
5. In the third row, use `TH` for the Subheading, and have it span two rows.
6. Use `TC` for the remaining cells. You can delete the commas between them.

When you're done, it should look like this in View mode:

![](<../.gitbook/assets/image (269).png>)

and like this in Edit mode:

![](<../.gitbook/assets/image (70).png>)

### Quoted content

Copy the text below and paste it into a practise document, then see the instructions that follow.

```
TABLE
    TR
        TH{rowspan 2}
            Name of Act being amended

        TC
            Replace section 2 with the following:

            “2. New heading

            (1) New subsection 1.

            (2) New subsection 2.”.

    TR
        TC
            In section 3, replace paragraph (a) with the following:

            “(a) new text;”.

```

1. Insert `QUOTE{startQuote “}` before the start of both quotes (lines 9 and 19).
2. Indent each quote under its keyword.
3. Delete the repeated `“` at the start of each quote.
4. Model the first quote as section 2, including subsections (1) and (2), using the appropriate keywords and indentation.
5. Model the second quote as paragraph (a).

When you're done, it should look like this in View mode:

![](<../.gitbook/assets/image (53).png>)

and like this in Edit mode:

![](<../.gitbook/assets/image (209).png>)

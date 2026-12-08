# HTML Images and Tables

One day you've decided to build a cooking website. You wrote the paragraphs and took the photos of the dishes. Then you wonder, "Hey! How can I display my images?!" The `<img>` tag to the rescue.

You add an image like this:

```html
<img src="images/pasta.jpg" alt="A plate of creamy pasta">
```

`src` is short for **source** — where the image lives. `alt` is short for **alternative** — the text that stands in for the image. Makes sense, right?

---

## `src` — where the image is

The path to the image file. All the path rules from the Paths document apply here — relative, absolute, `./`, `../`, all of it.

---

## `alt` — the alternative text

The text that replaces the image. A screen reader reads it aloud, a broken image shows it in place of the picture, and search engines read it too.

**In other words: if the browser is not able to display the image, it will show this text.**

Describe what the image *communicates*, not what it looks like. "A plate of creamy pasta" tells you something. "Image" tells you nothing.

For a purely decorative image (such as background), use an empty `alt=""` — that tells a screen reader "skip this, it's just decoration."

---

## `height` and `width` — the size

Just a number, or a number with `px`:

```html
<img src="images/pasta.jpg" alt="A plate of creamy pasta" height="300">
```

`auto` (automatic) doesn't work here. It's a CSS value, not an HTML attribute value, and the browser ignores it. If you leave the attribute out entirely, the image keeps its natural size.

---

## `loading="lazy"` — load it later

Defers loading the image until it's about to come into view. Useful for images far down a long page, so the top of the page loads fast.

```html
<img src="images/pasta.jpg" alt="A plate of creamy pasta" loading="lazy">
```

---

Now you've successfully displayed your images. You've discovered the next challenge: "How can I display my dishes index-wise like a table?" We've a `<table>` tag for that.

The tag lives by its name — it creates a table. That's it.

---

## Rows and cells

A table is built from rows, and each row from cells. In HTML, a row is `<tr>` — **table row**. A cell is `<td>` — **table data**.

One row with three cells:

```html
<tr>
    <td>Apple</td>
    <td>Banana</td>
    <td>Mango</td>
</tr>
```

Which gives you:

| Apple | Banana | Mango |
| --- | --- | --- |

Create more `<tr>` blocks, and you've got more rows. That's the whole idea.

---

## `thead`, `tbody`, `tfoot`

A table can be divided into three parts:

- **`<thead>`** — the top section.
- **`<tbody>`** — the middle section.
- **`<tfoot>`** — the bottom section.

Each one holds `<tr>` rows. They're optional, but writing them makes the structure of your table clear.

---

## `th` — table header

A `<th>` is like `<td>`, but it's a **header** cell. It renders bold and centred by default, and it labels the cells around it.

Add `scope="col"` to a header and it helps screen readers work out which column the header belongs to. We'll explore that later.

---

## A short demo

```html
<table>
    <caption>Fruits</caption>

    <thead>
        <tr>
            <th scope="col">Fruit</th>
            <th scope="col">Color</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Apple</td>
            <td>Red</td>
        </tr>
        <tr>
            <td>Banana</td>
            <td>Yellow</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <td>Total fruits:</td>
            <td>2</td>
        </tr>
    </tfoot>
</table>
```

| Fruit | Color |
| --- | --- |
| Apple | Red |
| Banana | Yellow |
| **Total fruits** | **2** |

`<td>` and `<th>` are both **cells** — a cell is one single block in the grid. The only difference is that `<th>` is a header cell and `<td>` is a data cell.

---

## `rowspan` — one cell, more rows

You've created a table with two rows. You already know that one cell consumes one row. Suppose you want one cell to consume two rows instead. You can do that by using `rowspan`.

Take this table:

| Name | Language |
| --- | --- |
| Maya | HTML, CSS, JS |
| | TS, Express.js |

Maya's name should sit across both rows. Here's the HTML:

```html
<tr>
    <td rowspan="2">Maya</td>
    <td>HTML, CSS, JS</td>
</tr>
<tr>
    <td>TS, Express.js</td>
</tr>
```

And here's what happens to the grid:

```mermaid
graph TD
    subgraph After["After: rowspan=2 on the first cell"]
        B1["Maya<br/>(spans both rows)"] --- B2["HTML, CSS, JS"]
        B1 --- B3["TS, Express.js"]
    end

    subgraph Before["Before: 2 rows, 2 cells each"]
        A1["Maya"] --- A2["HTML, CSS, JS"]
        A3["Maya"] --- A4["TS, Express.js"]
    end
```

Notice the second row now has only **one** `<td>`. The name cell is already occupying its spot — you don't write it twice. That's the counting rule for `rowspan`: a cell with `rowspan="2"` in one row means the row below is missing one cell.

The best part: you can make one cell take more than two rows as well. Just put your desired number after the `=` sign.

> [!NOTE]
> You must not exceed the total number of rows in your table.

---

## `colspan` — one cell, more columns

The same idea, turned sideways. One cell that normally consumes one column can consume two instead, using `colspan`.

If you remember our short demo, the footer looked like this:

```html
<tfoot>
    <tr>
        <td>Total fruits:</td>
        <td>2</td>
    </tr>
</tfoot>
```

Which gives you:

| Fruit | Color |
| --- | --- |
| Apple | Red |
| Banana | Yellow |
| **Total fruits** | **2** |

Change that footer to this:

```html
<tfoot>
    <tr>
        <td colspan="2">2 fruits</td>
    </tr>
</tfoot>
```

And now the label spans both columns:

| Fruit | Color |
| --- | --- |
| Apple | Red |
| Banana | Yellow |

| 2 fruits ㅤㅤㅤㅤ |
| --- |

Notice the row now has only **one** `<td>` — the cell fills both columns. That's the counting rule for `colspan`: a cell with `colspan="2"` counts as two cells, so you write one fewer `<td>` in that row.

Like `rowspan`, put any number you need after the `=`, and don't exceed the total number of columns in your table.

---

## Wrapping up

`<img>` displays a picture from a path. `<table>` displays data in a grid of rows and cells. `rowspan` and `colspan` let a single cell stretch across more than one row or column — just remember to keep the count within the table's bounds.

That's the two tags. Now go build that cooking site.

# HTML Lists

Remember drawing bullets in the notebooks when we were kids?
How teachers used to say, "It's very important for your exams. Note that down in bullets."

Same instinct here — a list groups related things so they are easier to read than a paragraph would make them.

HTML gives you three kinds of list.

---

## Ordered lists — `<ol>`

Use when the **sequence matters**: steps, rankings, instructions.

```html
<ol>
    <li>A for Apple</li>
    <li>B for Banana</li>
    <li>C for Cherry</li>
</ol>
```

Renders as:

1. A for Apple
2. B for Banana
3. C for Cherry

`<ol>` is **ordered list**. Each item is an `<li>` — **list item**.

Change the marker with `type`:

```html
<ol type="i">
    <li>D for Date</li>
    <li>E for Elderberry</li>
    <li>F for Fig</li>
</ol>
```

Renders with lowercase roman numerals: i, ii, iii. Other values include `1` (default), `A`, `a`, `I`.

---

## Unordered lists — `<ul>`

Use when **sequence doesn't matter**: a set of items, a menu, features.

```html
<ul>
    <li>Honey never spoils — archaeologists have found edible honey in ancient Egyptian tombs.</li>
    <li>Bananas are berries, but strawberries are not.</li>
    <li>A single cloud can weigh more than a million kilograms.</li>
</ul>
```

Renders with disc bullets:

- Honey never spoils — archaeologists have found edible honey in ancient Egyptian tombs.
- Bananas are berries, but strawberries are not.
- A single cloud can weigh more than a million kilograms.

`<ul>` is **unordered list**. Same `<li>` items inside.

Change the bullet with `type`:

```html
<ul type="square">
    <li>Octopuses have three hearts.</li>
    <li>Sharks existed before trees did.</li>
</ul>
```

```html
<ul type="circle">
    <li>The Eiffel Tower grows taller in summer as the metal expands.</li>
    <li>Lightning strikes the Earth around 100 times every second.</li>
</ul>
```

Values are `disc` (default), `square`, and `circle`.

---

## Description lists — `<dl>`

Use when you have **terms and their definitions**, not a sequence.

```html
<dl>
    <dt>Photosynthesis</dt>
    <dd>The process by which plants convert sunlight into chemical energy.</dd>

    <dt>Gravity</dt>
    <dd>The force that pulls objects with mass toward one another.</dd>

    <dt>Photosynthesis</dt>
    <dd>It also produces the oxygen we breathe as a byproduct.</dd>
</dl>
```

Renders as:

**Photosynthesis**
    The process by which plants convert sunlight into chemical energy.
**Gravity**
    The force that pulls objects with mass toward one another.
**Photosynthesis**
    It also produces the oxygen we breathe as a byproduct.

Three elements here:

- `<dl>` — **description list**
- `<dt>` — **description term** (the word being defined)
- `<dd>` — **description details** (the definition)

The pairing rule: each `<dt>` is followed by one or more `<dd>`. A term can have multiple definitions, but a definition always follows a term. Get that pairing wrong and the structure breaks silently — it'll still render, but it won't mean anything.

(The repeated Photosynthesis above is deliberate — it shows the multiple-definitions case from the rule.)

---

## The nesting rule

All three list types share one rule: a list contains **`<li>` elements** (or `<dt>`/`<dd>` for descriptions), never bare text and never arbitrary tags.

```html
<!-- Wrong -->
<ul>
    Sparrow
    <li>Robin</li>
</ul>

<!-- Right -->
<ul>
    <li>Sparrow</li>
    <li>Robin</li>
</ul>
```

That's the mistake beginners make most. If it's in a list, it goes in an `<li>`.

---

## Summary

| Element | Stands for | Meaning |
| --- | --- | --- |
| `<ol>` | Ordered list | Sequence matters |
| `<ul>` | Unordered list | Sequence doesn't matter |
| `<li>` | List item | The content inside `<ol>` or `<ul>` |
| `<dl>` | Description list | Terms and definitions |
| `<dt>` | Description term | The word being defined |
| `<dd>` | Description details | The definition |
| `type` | — | Changes the marker on `<ol>`/`<ul>` (presentational; CSS can do it too) |

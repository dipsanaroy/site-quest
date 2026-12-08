# HTML Classes and Identifiers

Every element carries a tag — `<p>`, `<div>`, `<span>`. So far, that's how we've been classifying elements: by their tag.

But there's more. Elements can also carry a **class** and an **ID (identifier)**.

Think of them as additional labels. A tag says *what* an element is; a class or an ID says *which one* it is. We create them because they're useful — especially once CSS and JavaScript enter the picture.

---

## Class

Think of a class like a **name**. Many people can share the same name — there can be several Mayas in a room. The name groups them together. When you call out "Maya," you're addressing everyone who shares that name.

```html
<p class="maya">I am Maya.</p>
<p class="maya">I am also Maya.</p>
```

Two elements, one class. Both are Mayas.

---

## ID

Think of an ID like a **roll number**. Every student in a class has a different one. No two students share a roll number — that's what makes it useful for identifying exactly one person.

```html
<p id="roll-01">I am roll number 01.</p>
```

One element, one ID.

---

## Class vs ID

A class is a label you can stick on as many elements as you like. An ID is a label for exactly one element — one of its kind, on the whole page.

| | Class | ID |
| --- | --- | --- |
| How many elements can have it | Many | Only one |
| Reusable | Yes | No — unique to one element |
| Written as | `class="..."` | `id="..."` |

---

## Syntax

```html
<div class="box">
    I am a div, and I have the class "box".
</div>
<div class="box">
    I am another div with the same class "box".
</div>

<div id="special">
    I am a div, and I have the ID "special".
</div>
```

Both `<div>`s share the class `box`. Only one element can carry the ID `special` — if you added it to any other element, you'd be breaking the rule:

```html
<!-- Correct -->
<div id="unique"></div>
<div id="unique1"></div>

<!-- Wrong -->
<span id="unique"></div>
<div id="unique1"></div>
```

> [!IMPORTANT]
> Read it as one continuous body

We've seen how class and ID are written. But to see how they're *different*, we need something that treats them differently.

---

## Internal CSS

You've already met inline CSS — the `style` attribute attached directly to an element. Internal CSS does the same job, but from a single place: a `<style>` element inside `<head>`.

### Example

```html
<head>
    <style>
        .box {
            background-color: black;
        }
        #special {
            background-color: green;
        }
    </style>
</head>
```

**The rule is:**

- We target a **class** with a dot: `.box`
- And an **ID** with a hash: `#special`

Apply them to these elements:

```html
<div class="box">This div is black.</div>
<div class="box">This div is black too</div>
<span id="special">This span is green</span>
```

---

And once the `<style>` block sits inside `<head>`, every element with the class box turns black — while the single element with the ID special turns green:

```text
This div is black.
```

```text
This div is black too
```

![This span is green](https://img.shields.io/badge/This_span_is_green-green?style=flat-square)

---

> [!CAUTION]
> 💭 **Don't worry, we'll come back to it!**

---

## Summary

| Term | Meaning |
| --- | --- |
| `class` | A label that multiple elements can share |
| `id` | A unique label for a single element |
| `<style>` | Internal CSS — placed inside `<head>` |
| `.class` | How a class is targeted in CSS |
| `#id` | How an ID is targeted in CSS |

**The rule to remember:** a class is a group label; an ID is a name for one. And remember — a tag tells you *what* an element is, a class or ID tells you *which one*. That distinction is what CSS and JavaScript will use later.

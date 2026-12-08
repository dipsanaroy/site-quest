# Inline and Block Elements

Every element on a page takes up space. The question is *how much* — and the answer puts every element into one of two camps.

**A block element consumes a line of space.** It starts on a new line and stretches across the full width available to it, like a paragraph in a book.

**An inline element takes only as much space as it needs to fit.** It sits within the flow of text, like a word in a sentence.

That's the basic definition. Everything else in this doc builds on it.

---

## Containers

First let's clear one thing: **boxes and containers mean the *same*.**
They both mean that they contain something — text, code, images and many more.

---

## `<div>` and `<span>`

Inline and block elements are incomplete without `<div>` and `<span>`.

Think of them as official unlabelled boxes that can contain **anything.**

Neither has any meaning of its own. A `<div>` doesn't say "this is a paragraph" or "this is a header" — it just says "this is a box." Same for `<span>`.

```html
<div>I am a block container.</div>
<span>I am an inline container.</span>
```

They are the plain generic containers you reach for when no other element fits, but there is a difference:

- `<div>` is a **block** container.
- `<span>` is an **inline** container.

Let's understand it better with styling.

---

## Inline CSS

There is onw CSS property worth borrowing right now, because without it you can't *see* what `<div>` and `<span>` are doing.

**Inline CSS** means CSS attached directly to an element, on the spot, using the `style` attribute:

```html
<div style="background-color: black;">I'm a div</div>
<span style="background-color: black;">I'm a span</span>
```

Here, we are just changing the background color of the boxes to black. Put these two next to each other and look at what happens:

```text
I'm a div
```

![I'm a span](https://img.shields.io/badge/I'm_a_span-161b22?style=flat-square)

The `<div>`'s background stretches across the **whole width**. The `<span>`'s background covers only the **words**.

That's the whole difference, made visible. The `<div>` claimed the line; the `<span>` claimed only what it needed.

> [!CAUTION]
> 💭 **Now, don't waste your time understanding CSS. We will come back to it.**

---

## Nesting tags

You have already seen it happening. Elements inside elements:

```html
<p>This is a paragraph with a <strong>bold word</strong> inside it.</p>
```

> This is a paragraph with a **bold word** inside it.

That works because `<p>` is block and `<strong>` is inline. An inline element fits inside a block element naturally — it's just a word in the flow.

But the reverse doesn't work cleanly:

```html
<span>This is a span with a <div>block element</div> inside it.</span>
```

> This is a span with a
> block element
> inside it.

The `<div>` wants to claim its own line, but it's stuck inside an inline element. The browser still renders it, but the structure is broken — the inline element can't contain the block.

That's the nesting rule. You will see it holding true in every example from here on.

---

## Why learn all this?

Think about the difference between an artist and an average person. An artist has an arsenal of pencils with different kinds of shades — shades a normal person wouldn't even think to look for. Web development is the same: there's an endless arsenal of tools.

If you sit down and try to learn every single one, it won't make sense. You'll drown. The main thing is **insight** — enough experience to look at a problem and think, "I can use this tool here."

And you don't need to memorize everything. We have AI, search engines, documentation — you can look things up when you forget. The instinct that drives you and your ability to solve problems — that's what matters.

My goal here is to give you a taste of everything in between. A comprehensive understanding, along with the things that actually matter, so that you retain the important bit: *"oh, there's a thing like that."*

That's why, at the end of this doc, I'm going to list a lot of tools you probably haven't heard of. So in the future, you might think: *"wait, there was a tool for this."* And remember: they all follow the same pattern — opening tag, closing tag.

Suppose you are writing a blog and you put the time inside a paragraph tag. Then you find out there's a better option — the `<time>` element itself. I bet you didn't know that.

When I was exploring CSS, I found a lot of tricks — glassmorphism, parallax effects, and many more — that nobody taught me. And I realized you don't need to *learn* them either. They happen to you naturally when you are solving problems.

So here's the thing. If you know nothing about programming and you are trying to build a website, even with AI and every technology available, you still won't be able to build it. And if you have the knowledge of a full dictionary but no sense of how to build software, you won't be able to implement anything either. Trust me, I know a friend like that — he's like a book, but he can't build things.

The main thing is to develop a point somewhere in between: where you know how to build, and you know how to find what you don't know.

---

## Block elements

### The important ones

| Tag | What it does |
| --- | --- |
| `<div>` | Generic container |
| `<p>` | Paragraph |
| `<h1>`–`<h6>` | Headings |
| `<ul>` | Unordered list |
| `<ol>` | Ordered list |
| `<li>` | List item |
| `<table>` | Table |
| `<blockquote>` | Block quote |
| `<pre>` | Preformatted text |
| `<hr>` | Horizontal rule |
| `<form>` | Form |

### The others

| Tag | What it does |
| --- | --- |
| `<header>` | Page or section header |
| `<footer>` | Page or section footer |
| `<main>` | Main content |
| `<section>` | Thematic section |
| `<article>` | Self-contained content |
| `<nav>` | Navigation links |
| `<aside>` | Sidebar content |
| `<figure>` | Figure with caption |
| `<fieldset>` | Group of form fields |
| `<details>` | Expandable details |

The ones under "the others" are semantic tags — we'll explore the important ones properly soon.

---

## Inline elements

### The important ones

| Tag | What it does |
| --- | --- |
| `<span>` | Generic inline container |
| `<a>` | Link |
| `<img>` | Image |
| `<strong>` | Importance |
| `<em>` | Emphasis |
| `<b>` | Bold (visual) |
| `<i>` | Italic (visual) |
| `<u>` | Underline |
| `<s>` | Outdated text |
| `<br>` | Line break |
| `<code>` | Code |
| `<q>` | Inline quote |
| `<cite>` | Title of a work |
| `<mark>` | Highlighted text |
| `<small>` | Small print |
| `<sub>` | Subscript |
| `<sup>` | Superscript |
| `<time>` | Date/time |
| `<abbr>` | Abbreviation |
| `<dfn>` | Defining a term |

### The others

| Tag | What it does |
| --- | --- |
| `<kbd>` | Keyboard input |
| `<samp>` | Sample output |
| `<var>` | Variable |
| `<del>` | Deleted text |
| `<ins>` | Inserted text |
| `<label>` | Form label |
| `<select>` | Dropdown |
| `<option>` | Dropdown option |

Some of them are used in forms — we'll learn about them shortly.

---

## Summary

| Term | Meaning |
| --- | --- |
| Block element | Consumes a line — starts on a new line, stretches full width |
| Inline element | Takes only the space it needs — flows within text |
| `<div>` | Generic block container |
| `<span>` | Generic inline container |
| Inline CSS | CSS attached directly to an element via the `style` attribute |

**The rule to remember:** block elements claim the line; inline elements share it. And when you are not sure which tag exists for a job — there's probably one. The list above is your map. You don't need to memorize it; just remember it exists.

# HTML Entities

## What are entities?

An entity is a special code that starts with an ampersand (`&`) and ends with a semicolon (`;`). It stands in for a character you can't type directly, or a character the browser would otherwise misread.

HTML uses the less-than (`<`) and greater-than (`>`) signs as **delimiters** — the open (`<`) and close (`>`) brackets that mark where a tag begins and ends. So if you type a literal `<` in your content, the browser thinks a tag is starting. Entities let you say "no, I mean the actual character."

---

## Why do we even need them?

You might ask, "Why do you even need that!?"

Suppose one Sunday evening, you googled a doubt regarding a bug in your code. You opened a webpage that explains your doubt with lines of code. You lie on your bed and wonder, "Can I write code inside my code?"

You opened your laptop and start writing your boilerplate inside the body. Did it work? Of course it didn't. While you were on it, you also discovered problems with newlines and indentation. No matter how many spaces or enters you type, the browser registers them as one space.

The developers who built the foundations of today's web development were smarter. They developed something called **entities** to tackle that problem.

---

## The entities you'll use

| Entity | Character |
| --- | --- |
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |
| `&quot;` | `"` |
| `&copy;` | © |
| `&mdash;` | — |
| `&ndash;` | – |
| `&hellip;` | … |
| `&nbsp;` | a space that doesn't collapse and doesn't allow a line break |

---

## `<br>` — the line break tag

Think of it as an **unofficial newline**.

`<br>` is **not** an entity. It's a tag, and it inserts a line break within the current text.

```html
<p>Roses are red,<br>Violets are blue.</p>
```

**Renders:**

```text
Roses are red,
Violets are blue.
```

Use it when you actually need a break in a line — a poem, an address, a song lyric. Not for spacing between elements.

---

## `<code>` — writing code as text

`<code>` marks text as code. But the tag alone doesn't stop the browser from parsing what's inside it. To show actual code on the page, you escape the angle brackets with entities and wrap the whole thing in `<code>`:

```html
<code>
&lt;p&gt;Hello&lt;/p&gt;
</code>
```

That renders as the literal text `<p>Hello</p>`, instead of an actual paragraph.

---

## Hold on — don't flood your code yet

Before you go filling your page with `<br>` and `&nbsp;` to fake layout and indentation, wait. There's a better way for blocks of text.

---

## `<pre>` — preserving whitespace

That newline problem from earlier? `<pre>` is the answer.

`<pre>` stands for preformatted. It tells the browser: *don't touch my whitespace — render every space, tab, and newline exactly as I typed it.*

```html
<pre>
    Line one
    Line two
        Indented line
</pre>
```

> [!NOTE]
> It uses a monospace font, and your source indentation becomes visible output.

For code blocks, the standard pattern is:

```html
<pre><code>
&lt;p&gt;Hello&lt;/p&gt;
</code></pre>
```

`<pre>` preserves the whitespace, while `<code>` marks it as code.

**But** — `<pre>` only preserves whitespace. It doesn't stop nested tags from being parsed. Write an `<h1>` inside `<pre>`, and it still renders as a heading.

---

## Presentational tags

These tags change how text *looks*. Let's go through them one by one:

---

### `<i>` — *italic*, `<em>` — *emphasis*

`<i>` and `<em>` both render italic by default. The difference:

---

`<i>` is visual — italic for its own sake (a foreign word, a technical term, a title):

```html
<i>Honey never spoils.</i>
```

**Renders:**

> *Honey never spoils.*

---

`<em>` is **stress emphasis** — it changes how the sentence is read.

```html
I never said <em>he</em> stole the money.
```

**Renders:**

> I never said *he* stole the money.

(Someone else did.)

---

### `<b>`, `<strong>` — **bold**

Both `<b>` and `<strong>` render bold. The difference:

---

`<b>` is **visual** — bold for its own sake.

```html
<b>Sharks existed before trees.</b>
```

**Renders:**

> **Sharks existed before trees.**

---

`<strong>` is **importance** — it marks text the reader should take seriously:

```html
<strong>Warning: this file cannot be recovered.</strong>
```

---

### `<u>` — underline

```html
<u>The Eiffel Tower grows taller in summer.</u>
```

**Renders:**

> <ins>The Eiffel Tower grows taller in summer.</ins>

Used sparingly — on the web, underlined text usually means a link, so people will try to click it.

---

### `<s>`, `<del>`, `<strike>` — strikethrough

Three elements that all draw a line through text, but mean different things:

#### `<s>` — outdated

"This is no longer accurate, but I'm showing it anyway." An old price, a corrected fact.

```html
<s>₹ 500</s> ₹ 400
```

**Renders:**

~~₹ 500~~ ₹ 400

---

#### `<del>` — deletion

"This was here, and I removed it — here's the record." It pairs with `<ins>` (insertion):

```html
<p>The meeting is on <del>Monday</del> <ins>Tuesday</ins>.</p>
```

**Renders:**

> The meeting is on ~~Monday~~ <ins>Tuesday</ins>.

---

#### `<strike>` — obsolete

Works, but use `<s>` instead.

```html
<strike>Old text</strike>
```

**Renders:**

> ~~Old text~~

---

### `<del>`, `<ins>` — deletions and insertions

Both take two optional attributes:

- `cite` — means citation, simply source URL or link
- `datetime` — when the change happened, in a `YYYY-MM-DDThh:mm:ssTZD` format

> [!TIP]
> 😉 I got you: `[YEAR-MONTH-DAY] [Time] [hour:minute:second] [TimeZoneDesignation]`

```html
<del cite="changelog.html" datetime="2026-12-03T19:30:00Z">
  Old pricing: ₹ 500
</del>
<ins cite="changelog.html" datetime="2026-12-03T19:30:00Z">
  Added updated pricing details.
</ins>
```

**Renders:**

> ~~Old pricing: ₹ 500~~
> <ins>Added updated pricing details.</ins>

They are meant for tracking changes:

- `<del>` marks text that was removed.
- `<ins>` marks text that was added.

---

## Obsolete tags

You'll see these in old code. Don't write them in new code.

| Tag | Old Usage |
| --- | --- |
| `<font>` | Font size, styling, and color |
| `<center>` | Centers document |
| `<strike>` | Strike through texts |

We'll use CSS to replace them.

---

### `<cite>` element

`<cite>` is an element, and it marks the **title of a creative work** — a book, film, song, article, play. Browsers italicize `<cite>` by default.

```html
<p>As <cite>Refactoring</cite> explains, good code is code humans can read.</p>
```

Correct — *Refactoring* is the title of a book.

---

```html
<p><cite>Martin Fowler</cite> once said...</p>
```

Wrong — *Martin Fowler* is a person, not a work.

This is the classic misuse. `<cite>`does *not* mark the author's name; only the work's title goes in `<cite>`.

---

## Quotations

Think of it as telling the browser and screen readers that you are writing a quote.

You might be thinking of using `<i>` for highlighting quotes instead, but don't.

---

The `cite` **attribute** (citation) is a different thing: here it takes a **URL** pointing to the source.

> [!NOTE]
> It is **not** the `<cite>` element we covered earlier
> Cite does **not** point to a person's name.

---

### `<blockquote>`

`<blockquote>` is for a bunch of quotes. It indents them on the page.

```html
<blockquote cite="https://example.com/source">
    "Any fool can write code that a computer can understand.
    Good programmers write code that humans can understand."
</blockquote>
```

**Renders:**

<p align="center">
    "Any fool can write code that a computer can understand.
    Good programmers write code that humans can understand."
</p>

---

### `<q>`

`<q>` is for a single quote. The browser wraps it in inverted commas for you — you don't type them yourself.

```html
<p>
    As the docs put it, <q cite="https://example.com/source">
        code should be readable by humans first.
    </q>
</p>
```

**Renders:**

> As the docs put it, "code should be readable by humans first."

---

## Summary

| Entity / Tag | Meaning |
| --- | --- |
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |
| `&quot;` | `"` |
| `&copy;` | © |
| `&nbsp;` | non-breaking space |
| `<br>` | line break within text |
| `<code>` | marks text as code |
| `<pre>` | preserves whitespace |
| `<blockquote>` | block-level quote |
| `<q>` | inline quote |
| `<cite>` | title of a work |
| `<u>` | underline |
| `<b>` | bold |
| `<i>` | italic |
| `<s>` | no-longer-accurate text |
| `<del>` | deleted text |

### Key Points

1. Entities are how you write characters HTML would otherwise misread.
2. `<pre>` preserves whitespace;
3. `<code>` marks code.
4. Use `<br>` when you genuinely need a line break — but not too often.

# Learn the Basics

## Comments in Code

A **comment** is a note you write *for humans*, which the computer **completely ignores**. It's like writing in the margin of a textbook — you read it, but it doesn't change the story.

Purpose: explain code, leave reminders, or temporarily disable code.

---

## Types of Comments

1. **Single-line comment** — one line only.
2. **Multi-line (block) comment** — spans several lines.

---

### 1. HTML

**Syntax:** `<!-- your comment -->`

```html
<!-- This is a single-line comment -->

<!--
  This is a
  multi-line comment
-->
```

- HTML has **only one style** — it works for both single and multi-line.
- Starts with `<!--`, ends with `-->`.

---

### 2. CSS (Stylesheet)

**Syntax:** `/* your comment */`

```css
/* Single-line comment */

/*
  Multi-line
  comment
*/
```

- CSS also has **only one style** — works for both.
- Starts with `/*`, ends with `*/`.

---

### 3. JavaScript

**Single-line:** `//`

```javascript
// This is a single-line comment
```

**Multi-line:** `/* */`

```javascript
/*
  This is a
  multi-line comment
*/
```

- JavaScript has **both types**.

---

## Comments at a Glance

| Language | Single-line | Multi-line |
| ---------- | ------------- | ------------ |
| HTML | `<!-- -->` | `<!-- -->` (same) |
| CSS | `/* */` | `/* */` (same) |
| JavaScript | `//` | `/* */` |

HTML and CSS use one comment style for everything; JavaScript has two distinct styles.

---

## HTML Tag

An HTML **tag** is a keyword enclosed within angle brackets (`< >`). They tell the browser what kind of content we are defining.

**Syntax:**

```html
<tagname>
```

It is like putting a label on a box.

---

**Suppose you are writing a paragraph and I ask you, what is a paragraph?**

You'll say, "It is some bunch of text."

---

**That is correct! We can easily identify a paragraph, but our browsers can't.**

So, now you curiously ask, "Well in that case, how can I make my browser understand that I'm writing a paragraph."

---

**The answer is simple — we label them.**

For our use case we will use a paragraph tag.

**Syntax:**

```html
<p>
```

Here:

- `<` and `>` — enclose the tag name.
- `p` — represents a paragraph.

The browser quickly recognizes `p` as a standard HTML tag and understands that it represents a paragraph.

Now, you might be wondering, "I see the tag, but where is the paragraph."

Don't worry! The paragraph is not invisible 😂. We'll cover them shortly.

---

## Types of Tags

### 1. `Opening Tag`

Starts an element.

```html
<p>
```

Written with angle brackets around the tag name. Says "a paragraph begins here."

### 2. `Closing Tag`

Ends an element.

```html
</p>
```

Same as opening but with a **forward slash** `/`. Says "the paragraph ends here."

### 3. `Void Elements`

No closing tag needed.

```html
<br>
```

These don't wrap around content, so they stand alone.

They are also called self-closing or void tags. Don't worry, we'll discuss them later.

---

## HTML Element

**So far we know that a tag is a label for a box.**

*A spark of electricity runs through your veins.*

You ask, "A tag is label, but what is a box?"

**An HTML element is that box.**

Tags basically help us to label an HTML element. An HTML element generally consists of its opening tag, content, and closing tag.

Now, let's write our example paragraph:

```html
<p>Hello World!</p>
```

> It simply means that the text "Hello World!" is a paragraph.

Let's break it down:

| Part | Meaning |
| --- | --- |
| `<p>` | Opening tag |
| `Hello World!` | Content |
| `</p>` | Closing tag |
| Entire structure | HTML element |

**Remember:**

- A tag is the markup used to define an element.
- An element is the complete structure represented by that markup.

Not every element needs an opening and closing tag. Some elements are void elements.

---

## More Types of Tags

### 4. `Tags with Attributes`

Extra information inside the opening tag — think of them as extra settings inside of a tag.

```html
<html lang="en">
  ```

`lang="en"` is an **attribute** (name="value") that gives extra details about the tag.

---

### 5. `Standard HTML Tags`

These are predefined tags that are part of the HTML standard. Browsers already understand their purpose and provide their corresponding behavior.

Examples:

```html
<h1>Heading</h1>
<p>Paragraph</p>
<button>Click Me</button>
```

Each tag has its own predefined meaning.

### 6. `Custom HTML Tags`

Imagine creating your own label for a box. The label might make sense to you, but others won't automatically understand what it represents.

You can similarly write your own HTML tag:

```html
<hi>Hello World!</hi>
```

However, just because you can doesn't mean you should. As `hi` is NOT a standard HTML tag, the browser will NOT automatically understand it as a heading.

---

## What is an HTML Boilerplate?

Imagine walking into a stationery shop and asking the shopkeeper for a notebook. Instead, the shopkeeper hands you a loose bundle of papers. You politely remind him that you asked for a notebook, not just a bunch of papers. He replies, "But isn't a notebook just a bunch of pages stitched together with a cover?"

Quite an unpleasant experience, right?
You expect a notebook to have its pages, binding, and cover.

Similarly, every HTML document starts with a standard structure.

An **HTML boilerplate code** is that basic starting structure for every web page. You copy-paste it at the beginning of every HTML file, then fill in your own content.

> 💡 After creating index.html file in VS Code, type `!` and press `Enter` to get your HTML boilerplate.

---

## Boilerplate Code

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- meta means metadata -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Page</title>
</head>
<body>
    <!-- Your content goes here -->
</body>
</html>
```

Imagine writing a formal letter. You don't just write the message — you follow a structure:

| Letter Part | HTML Equivalent | Purpose |
| ------------- | ----------------- | --------- |
| "Dear Sir/Madam" | `<!DOCTYPE html>` | Announces what kind of document this is |
| The envelope | `<html>` | Wraps the entire document |
| Header (date, address) | `<head>` | Info *about* the letter, not shown in the message body |
| The actual message | `<body>` | The visible content the reader sees |

---

## Breakdown of Each Line

- **`<!DOCTYPE html>`** → Tells the browser "this is HTML5" (like labeling a box "Fragile")
- **`<html lang="en">`** → The root container; `lang="en"` says the page is in English
- **`<head>`** → Hidden setup info (title, character set, viewport)
- **`<meta charset="UTF-8">`** → Lets the page display special characters (é, ñ, 日本語)
- **`<meta name="viewport" ...>`** → Makes the page look right on phones
- **`<title>`** → The text shown on the browser tab
- **`<body>`** → Everything the user actually sees

Don't worry, you will develop a solid understanding as we go!

---

## Summary

1. A comment is a human readable note that the computer ignores
2. Elements generally have opening and closing tags, while void elements have no closing tag
3. The boilerplate is the skeleton.
4. Copy the boilerplate, then build inside `<body>`

# More HTML Elements

## Paragraph tag — `<p>`

A paragraph tag is used to define a paragraph of text.

**Example:**

```html
<p>
    HTML is used to structure content on a web page.
</p>

<p>
    CSS is used to style that content.
</p>
```

Each `<p>` element represents a separate paragraph. Browsers normally display paragraphs with some space between them.

**Remember:** Use `<p>` for paragraphs, not just to make text appear on a new line.

---

## Heading tags — `<h1>` to `<h6>`

HTML provides six levels of headings, from `<h1>` to `<h6>`.

They help organize content into a meaningful hierarchy where:

- `<h1>` represents the highest-level heading
- `<h6>` represents the lowest-level heading

**Example:**

```html
<h1>Learning Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>

<h4>HTML Elements</h4>

<h5>Text Elements</h5>

<h6>Paragraphs</h6>
```

Think of a book:

| HTML tag | Book analogy        |
| -------- | ------------------- |
| `<h1>`   | Book title          |
| `<h2>`   | Chapter             |
| `<h3>`   | Section             |
| `<h4>`   | Subsection          |
| `<h5>`   | Smaller subsection  |
| `<h6>`   | Further subdivision |

**Important points:**

- Use headings according to the structure of your content, not merely their visual size
- You can have multiple headings of the same level
- CSS controls how large or small a heading looks

---

## Understanding the attributes

| Attribute | Meaning                                                                        |
| --------- | ------------------------------------------------------------------------------ |
| `rel`     | Defines the relationship between the current document and the linked resource  |
| `href`    | Specifies the resource's location (URL or file path)                           |
| `src`     | Specifies the location of an external resource to load                         |

---

## Anchor tag — `<a>`

The anchor tag is used to create hyperlinks. A hyperlink allows users to navigate to another page, website, or location.

**Syntax:**

```html
<a href="destination">Link Text</a>
```

Here:

- `<a>` — defines an anchor element.
- `href` — specifies the destination URL.
- `Link Text` — the clickable text displayed to the user.

**Example:**

```html
<a href="https://www.google.com">Visit Google</a>
```

Clicking "Visit Google" takes the user to Google's website.

### Opening a link in a new tab

- **`target="_blank"`** → usually opens in a new tab
- **`target="blank"`** → opens in a tab/window named "blank," reusing it if it already exists
- **`rel="noopener"`** → for security and privacy, it's good practice to add when using `_blank`

**Example:**

```html
<a href="https://www.google.com"
    target="_blank"
    rel="noopener">
    Visit Google
</a>
```

If you want to know more about `rel="noopener"`, [click me](https://youtu.be/wWzlN096DvA).

### Linking to another file

```html
<a href="about.html">About Us</a>
```

This navigates to `about.html`, assuming the file is available at that relative path.

---

## Attaching an external CSS stylesheet

CSS is used to style HTML elements. Instead of writing all your CSS inside an HTML file, you can keep it in a separate `.css` file.

Suppose your project has this structure:

```text
my-project/
│
├── index.html
└── style.css
```

**Step 1: Create** `style.css`

**Step 2: Link it inside the HTML document** `<head>`

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

In this example:

- `rel="stylesheet"` tells the browser that the linked resource is a stylesheet.
- `href="style.css"` tells the browser where to find that stylesheet.

**Remember:** The `<link>` element is a void element. It doesn't require a closing tag.

---

## Attaching an external JavaScript file

JavaScript adds behavior and interactivity to a web page.

Like CSS, you can keep JavaScript in a separate file.

Suppose your project has this structure:

```text
my-project/
│
├── index.html
├── style.css
└── script.js
```

**Step 1: Create** `script.js`

**Step 2: Attach it to your HTML document.**

```html
<body>
    <h1>My First Web Page</h1>

    <script src="script.js"></script>
</body>
```

In this example:

- `<script>` defines a JavaScript script.
- `src="script.js"` tells the browser where to find the JavaScript file.

Unlike `<link>`, the `<script>` element has an opening and closing tag.

### About `defer`

You may also encounter this:

```html
<head>
    <script src="script.js" defer></script>
</head>
```

The `defer` attribute tells the browser to download the script while parsing HTML, but execute it after HTML parsing is complete.

This is useful when your JavaScript needs to access HTML elements that appear later in the document.

---

## Summary

| Element         | Purpose                                   | Important attributes    |
| --------------- | ----------------------------------------- | ----------------------- |
| `<p>`           | Defines a paragraph                       | —                       |
| `<h1>` – `<h6>` | Defines headings                          | —                       |
| `<a>`           | Creates hyperlinks                        | `href`, `target`, `rel` |
| `<link>`        | Connects external resources, commonly CSS | `rel`, `href`           |
| `<script>`      | Embeds or connects JavaScript             | `src`, `defer`          |

**One important distinction to remember:**

- `href` is commonly used by `<a>` and `<link>` to specify a destination or resource location.
- `src` is used by elements such as `<script>` and `<img>` to specify the resource to embed or load.

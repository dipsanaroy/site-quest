# Paths

A **path** is a string that tells a system *where* to find a resource — a file, a folder, a stylesheet, an image, a script, etc.

Think of a it as a **postal address separated by slashes** (`/`):

```text
your-state/your-city
```

---

A path is made up of **segments separated by slashes** (`/`):

```text
css/style.css
```

Here the `/` separates two segments: `css` (a folder) and `style.css` (a file inside it). Reading left to right, the path says: *enter the `css` folder, then pick `style.css`.*

---

```text
images/icons/arrow.svg
```

Three segments — `images`, `icons`, `arrow.svg` — each `/` marks a step deeper into the folder structure.

---

## Types of Paths

Paths come in two broad flavours: **Absolute and Relative.**

Think of **absolute path** as an **absolute address** —the full, unambiguous one— something like:

```text
Universe / Milky Way / Earth / Country / State / Home
```

Similarly, we can think of **relative path** as a **relative address** that depends upon *who's asking and where they are.*

**Suppose:**

- A **local friend** in your neighborhood asks for your address — you just say *"State, Home."* They already know the country and the galaxy; you don't need to repeat them.
- A **foreigner** asks — now you add the country: *"Country, State, Home."*
- Someone **in your own house** asks where the kitchen is — you just say *"the kitchen."* No address needed at all.

The address isn't wrong in any of these cases — it's just **resolved from a different starting point**. That's exactly how relative paths work: the same `../index.html` can mean different things depending on which document it appears in, and it's perfectly correct in each case.

**In a nutshell:**

| Kind | Meaning | Example |
| --- | --- | --- |
| **Absolute** | Starts from a fixed root (a filesystem root, a URL origin, etc.) | `/js/script.js`, `https://example.com/a/b` |
| **Relative** | Starts from *some other location* and is resolved against it | `./style.css`, `../index.html` |

The key idea for relative paths:

> **Paths are interpreted relative to a particular location.**

---

## Relative Paths

A relative path is a set of instructions that usually starts at your **current location** (the base URL of the document) and walks from there:

1. `./` — stay where you are
2. `../` — move one level up
3. `folder/` — move down into a folder

You chain these together to reach the target. That's the whole model: **start at the current file, step through folders, land on the file.**

For HTML resource references such as `href` and `src`, relative paths are normally resolved against the document's **base URL** (usually the HTML file's own URL). So the same path string can point to different files depending on *which* document it appears in.

Let's use this project structure throughout the rest of the document:

```text
my-project/
│
├── index.html
├── about.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    └── photo.jpg
```

### `./` — Current directory

`./` means "the directory the current document lives in." From `index.html`, linking to a sibling file:

```html
<a href="./about.html">About</a>
```

- Stay in the current directory.
- Find `about.html`.

To reach a file *inside* a subfolder, name the folder after `./`:

```html
<link rel="stylesheet" href="./css/style.css">
```

`./` can often be omitted — `css/style.css` and `./css/style.css` resolve to the same location, because a relative path with no leading marker is still relative to the current document. Being explicit with `./` makes the intent clearer.

> [!NOTE]
> Use `href` for `<link>` elements, not `src`. (`src` belongs on `<script>`, `<img>`, etc.)

### `../` — Parent directory

`../` moves one directory level upward. Say the current file lives inside a subfolder:

```text
my-project/
│
├── index.html
└── public/
    └── dashboard.html  <-- current file
```

From `dashboard.html`, `../` takes you up into `my-project/`, where `index.html` sits:

```html
<a href="../index.html">Home</a>
```

### Multiple `../` — Multiple levels upward

Each `../` moves up **exactly one** level, so you can repeat it to climb further. Consider:

```text
my-project/
│
├── index.html
│
└── assets/
    └── css/
        └── themes/
            └── dark.css
```

From the `themes` directory:

| Path | Destination |
| --- | --- |
| `./` | `themes/` |
| `../` | `css/` |
| `../../` | `assets/` |
| `../../../` | `my-project/` |

**Visualized:**

```mermaid
graph BT
    A["themes/<br/>(Current Directory)"]
    B["css/"]
    C["assets/"]
    D["my-project/"]

    A -- "../" --> B
    B -- "../../" --> C
    C -- "../../../" --> D

    style A fill:#2d6a4f,color:#fff,stroke:#1b4332,stroke-width:3px
    style B fill:#adb5bd,color:#000,stroke:#495057,stroke-width:2px
    style C fill:#adb5bd,color:#000,stroke:#495057,stroke-width:2px
    style D fill:#adb5bd,color:#000,stroke:#495057,stroke-width:2px

    linkStyle 0 stroke:#2d6a4f,stroke-width:3px
    linkStyle 1 stroke:#adb5bd,stroke-width:2px
    linkStyle 2 stroke:#adb5bd,stroke-width:2px
```

### `/` — URL's origin (absolute)

A leading `/` is **not** a relative path — it means "start from the root of the URL's origin" (or the configured base URL), which is usually *not* your project folder.

Let's understand this by the help on a script element:

```html
<script src="/js/script.js"></script>
```

If your site is hosted at:

`https://example.com/my-project/`

then `/js/script.js` points to:

`https://example.com/js/script.js`

It does **not** point to:

`https://example.com/my-project/js/script.js`

For that, we use a relative path:

```html
<script src="./js/script.js"></script>
```

(assuming the HTML document is at `/my-project/`).

### The rule to remember

> `./` stays here, every `../` moves one level up, and a leading `/` jumps to the URL origin.

---

## Base URL

Every document has a **base URL** — the location that all relative paths are resolved against.

By default it's the document's own URL, but you can override it with a `<base>` element in `<head>`:

```html
<base href="/my-project/">
```

With that in place, `./css/style.css` resolves to `/my-project/css/style.css` regardless of which page the link appears on. Useful when every page in a site needs to share the same root.

---

## GitHub Pages

**GitHub Pages** is a free platform for hosting websites (we'll explore it later). It serves your project from a subpath like `https://<user>.github.io/<repo>/`, which is exactly the kind of situation where absolute `/` paths break — `/js/script.js` would point to `https://<user>.github.io/js/script.js`, missing the `/<repo>/` segment.

Frankly speaking, it has a paths problem. You will also encounter the same nasty problem with relative `./` paths.

**To fix this, we use the `<base>` tag together with paths that have no leading `/`, `./`, or `../` for href and src attributes — like this:**

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <base href="/project-name/">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    ...
    <link rel="stylesheet" href="css/my-style.css">
</head>

<body>
    ...
    <script src="js/my-script.js"></script>
</body>
...
```

Later we can **comment out the `<base>` tag locally** like this:

```html
<!-- <base href="/project-name/"> -->
```

Now, you can peacefully work with a working absolute-path setup in development, while leaving it uncommented in your GitHub Pages build. This is a simple workaround that sidesteps the classic "works locally, breaks on GitHub Pages" problem without rewriting every link.

If it doesn't make sense to you now, simply think of me as an experienced guide who was stuck with this problem for hours until I figured it out.

It has been like this from a very long time. So, trust me. It is the only way! Unless they decide to change it in the future which is very unlikely to happen.

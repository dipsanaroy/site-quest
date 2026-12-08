# HTML Semantic Tags

We have finally built our imaginary cookie website. Now you are sitting idle. There is nothing to do, so you get bored. Then you think about writing a book.

*You write an index with chapters and page numbers.*

I ask, "Why do we not jump right to the content? Why write an index first?"
You say, "It helps the user navigate the book — what is where."

*You proceed to the introduction section.*

I ask, "Why are you writing this? We can go straight to baking cookies."
You say, "No — the reader needs to understand what a cookie is, its origin, its history."

*You make different paragraphs under headings.*

I ask, "Why not write it all in one go?"
You say, "It is easier for the reader to understand. It looks pleasant to the eye."

*After the headings and body, you write the citations.*

I ask, "Why provide references?"
You say, "So anyone can backtrack the information."

*You have now completed your book.*

The same applies to HTML. We could put everything under `<div>`s and `<span>`s, and the website would still work. But the developer who works on your code, your future self, or the machine reading it — none of them will clearly understand your intent. It is like a schoolkid who writes an essay with no structure.

## Definition

**Semantic tags** add *meaning* to your document. They tell the browser, the developer, and the machine what each part of the page *is*.

---

## What is the difference?

![Semantic HTML vs Non-Semantic HTML](./semantic-vs-nonsemantic.webp)

On the left, everything is a `<div>`. The layout works, but every box is identical — you can't tell the navigation from the footer without reading the content inside.

On the right, every box is labeled with its purpose. The structure is the same, but now the intent is visible at a glance.

---

## Why use semantic tags?

- **Improves accessibility** — screen readers can navigate by landmarks instead of guessing.
- **Enhances SEO** — search engines understand your structure better.
- **Makes code more readable and maintainable** — for you, and for anyone who touches it next.
- **Encourages clean structure** — the tags force you to decide what each section *is*.

---

## A typical page structure

Most websites follow the same skeleton:

```html
<nav>...</nav>

<header>
    <h1>...</h1>
</header>

<main>
    <section>
        <h2>...</h2>
        <p>...</p>
    </section>
</main>

<footer>...</footer>
```

---

## The common semantic tags

| Tag | Meaning / Usage |
| --- | --- |
| `<header>` | Intro section or title of a page/section |
| `<nav>` | Navigation links |
| `<main>` | Main content of the page |
| `<section>` | A logical grouping of related content |
| `<article>` | Self-contained content (blog, project) |
| `<aside>` | Side content, related or unrelated to main |
| `<footer>` | Bottom area (contact info, credits, etc.) |
| `<figure>` | Media content with a caption |
| `<figcaption>` | Caption for the media in `<figure>` |

You don't need all of them on every page. But when you find yourself reaching for a `<div>`, ask: *is there a tag that already means this?*

---

## The ones with nuance

### `<nav>`

The `<nav>` element is used to create a navigation bar. It is where you put the links that help users move around your website.

```html
<nav>
    <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">Recipes</a></li>
        <li><a href="#">About</a></li>
    </ul>
</nav>
```

For now, it will just render as a plain vertical list of links. It will make much more sense when we add CSS on top of it to turn it into a horizontal bar.

**Verdict:** *Essential* — every website needs a way to get from one page to another.

### `<aside>`

Content *indirectly* related to the main section.

```html
<aside>
    <h3>Connect with me</h3>
    <ul>
        <li><a href="#">LinkedIn</a></li>
        <li><a href="#">GitHub</a></li>
    </ul>
</aside>
```

Common uses: sidebars, author bios, related links.

**Verdict:** *Optional* — best for side info like social links or notices.

---

### `<figure>` + `<figcaption>`

Wraps an image or media with a descriptive caption.

```html
<figure>
    <img src="profile.jpg" alt="Doraemon profile picture">
    <figcaption>A glimpse of Doraemon 😸</figcaption>
</figure>
```

Common uses: profile pictures, charts, diagrams, screenshots.

**Verdict:** *Recommended* — makes image captions semantic and accessible.

---

### `<article>`

A self-contained, reusable block of content.

```html
<section id="projects">
    <h2>Recent Projects</h2>
    <article>
        <h3>Guess the number</h3>
        <p>A fun game using vanilla JavaScript.</p>
    </article>
    <article>
        <h3>Offline AI</h3>
        <p>Run Ollama locally — it's lightweight.</p>
    </article>
</section>
```

Common uses: blog posts, project cards, news articles.

**Verdict:** *Very useful* — great for project cards or blog components.

---

## Summary

| Tag | Ideal for | Use it? |
| --- | --- | --- |
| `<aside>` | Side content, social links | Optional |
| `<figure>` | Image/media with captions | Recommended |
| `<article>` | Projects, blogs, testimonials | Very useful |

**The point:** a `<div>` is a box. A `<nav>` is navigation. A `<main>` is the main content. They both take up space on the page — but only one tells everyone *what* that space is for.

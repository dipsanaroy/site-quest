# HTML Meta Tags

The meta keywords tag is an HTML tag placed in a page's code where you could list keywords related to that page. In the early days of the web, this tag was useful. But people quickly abused it by stuffing irrelevant keywords to trick search engines. Because of this spam, major search engines devalued it long ago.

**Its role in modern SEO is essentially zero for major search engines.** The only minor exceptions are: some internal site search systems might use it for categorization, or a few niche/regional search engines may still pay slight attention to it.

---

## Current Status

- **Google ignores it completely.** Google officially confirmed in 2009 that it does not use the meta keywords tag for ranking.
- **Bing also ignores it** as a positive ranking factor.

But it doesn't hurt either to provide a final polish that prettifies our webpage.

---

## Metadata

Metadata simply means additional information, e.g. number of pages in a book.

We use the `<meta>` tag to provide additional information (metadata) about an HTML document.

---

## Analogy

Just like we assign values to variables in Mathematics or programming, such as:

```math
x = 10
```

We also do the same with `<meta>` tags. However, the syntax is a little different.

**For example:**

```html
<meta name="author" content="John Doe">
```

**Simply means:**

```math
author = ``John\ Doe"
```

You get it, right!

```html
<meta name="author" content="John Doe">
        ↑               ↑
```

`name` signifies the variable name, whereas `content` signifies the value.

Rest of the things are just pure syntax:

- `meta` — tells the browser that we're providing metadata.
- `name` — identifies the type of information we're providing.
- `author` — specifies that the information is about the document's author.
- `content` — holds the actual value.
- `John Doe` — the value we're assigning to the author field.

In other words, we are telling the browser and other services:

*"The author of this document is John Doe."*

Different services, such as search engines and social media platforms, look for particular metadata fields to understand the document and use that information accordingly.

Let's explore them one by one.

---

## 1. Basic Information

These tags provide fundamental information about the document.

### Character Encoding

Imagine writing a letter using English, Bengali, Hindi, or other languages. For a computer to display those characters correctly, it needs to know which character encoding to use.

That's exactly what `charset` specifies. It tells the computer which language system to use when interpreting the characters in your document.

```html
<meta charset="UTF-8">
```

- `charset` — specifies the character encoding.
- `UTF-8` — the encoding format.

UTF-8 supports characters from virtually all writing systems, along with symbols and emojis.

Without an appropriate character encoding, some characters might appear as unexpected symbols or unreadable text.

### Viewport

Imagine opening a website on your laptop and then opening the same website on your mobile phone.

The available screen space is different. We want the browser to adjust the page's layout to the device's screen rather than treating every device as if it had a desktop-sized screen.

That's where the viewport meta tag comes in.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Let's break it down:

- `name="viewport"` — identifies the metadata as viewport configuration.
- `width=device-width` — sets the viewport width to match the device's screen width.
- `initial-scale=1.0` — sets the initial zoom level to 100%.

It's like telling the browser:

"*Whatever device you are using, start by displaying this webpage according to your screen's actual width, without applying additional zoom.*"

---

## 2. SEO (Search Engine Optimization)

Imagine publishing a book. You would probably provide its title, a short description, keywords, and the author's name.

This helps people understand what the book is about and who wrote it.

Websites also provide similar information through metadata. Search engines can use this information to better understand webpages.

Let's examine the different fields.

### Description

Suppose someone asks you what your website is about. Instead of explaining everything, you provide a short summary.

That's what the description metadata does.

**Syntax:**

```html
<meta name="description" content="A short description of the webpage.">
```

- `name="description"` — identifies the information as the webpage's description.
- `content` — contains the actual description.

**In other words:**

```math
description = ``A\ short\ description\ of\ the\ webpage."
```

Search engines may use this description when displaying your webpage in search results.

### Keywords

Imagine maintaining a library. Each book has certain topics associated with it, such as Mathematics, Physics, Programming, or History.

Keywords serve a similar purpose. They describe the topics associated with a webpage.

**Syntax:**

```html
<meta name="keywords" content="HTML, CSS, JavaScript, Web Development">
```

- `name="keywords"` — identifies the metadata as keywords.
- `content` — contains the keywords associated with the webpage.

**In other words:**

```js
keywords = { "HTML", "CSS", "JavaScript", "Web Development" };
```

This is largely a legacy SEO practice. Google does not use it for its web search ranking.

### Author

Suppose you write a book and want to identify yourself as its author.

You can provide that authorship information through the author metadata.

```html
<meta name="author" content="Your Name">
```

---

## 3. Theme Color

Imagine opening an application on your phone. The application has a dark theme, and you notice that the browser's surrounding interface also uses a matching dark color.

Websites can provide a preferred theme color for supported browser interfaces using the `theme-color` metadata.

```html
<meta name="theme-color" content="#0a0a0a">
```

- `name="theme-color"` — identifies the metadata as the preferred theme color.
- `content` — specifies the color value.

Here, `#0a0a0a` is a hexadecimal color code representing a very dark shade.

Think of it as telling the browser:

*"When displaying supported browser interface elements for this website, consider using this color."*

> [!NOTE]
> That it doesn't change the website's background color. That's handled through CSS.

---

## 4. Open Graph (Social Media Sharing)

Imagine sharing a newspaper article with a friend on a social media platform like WhatsApp.

Instead of receiving just a plain URL, your friend sees a preview containing:

- The article's title.
- A short description.
- A representative image.

This makes the shared link more informative.

Open Graph is a protocol that allows webpages to provide metadata specifically for social media and other platforms that generate link previews.

Unlike the SEO metadata we discussed earlier, Open Graph uses the `property` attribute instead of `name` to identify its metadata fields.

**Example:**

```html
<meta property="og:description" content="Explore web development through practical examples.">
        ↑                           ↑
```

**Roughly means:**

```math
description = ``Explore\ web\ development\ through\ practical\ examples."
```

Let's skim through each property.

### Title

Specifies the title that should appear in the shared link preview.

```html
<meta property="og:title" content="Learn Web Development">
```

- `property="og:title"` — identifies the Open Graph title field.
- `content` — contains the title to display.

### Description

Provides a short description of the webpage for the shared preview.

```html
<meta property="og:description" content="Explore web development through examples.">
```

- `property="og:description"` — identifies the Open Graph description field.
- `content` — contains the description.

### Type

Specifies the type of content being shared.

```html
<meta property="og:type" content="website">
```

- `property="og:type"` — identifies the content type field.
- `content="website"` — indicates that the shared content represents a website.

Other commonly used values include `article` for articles.

### Image

Imagine sharing a recipe online. You would probably prefer showing a picture of the prepared dish rather than an empty link.

This property specifies the image that should represent the webpage in the shared preview.

```html
<meta property="og:image" content="https://example.com/images/preview.png">
```

- `property="og:image"` — identifies the preview image field.
- `content` — specifies the image URL.

The URL should point to an image that the sharing platform can access. A full URL is safest here — if a relative path does not resolve correctly, the platform fetches the image independently.

> [!NOTE]
> `Absolute URL` path with image types —`JPEG` or `PNG`— is a *safer choice* for social previews.

### URL

Suppose the same webpage can be accessed through different URLs, perhaps because of tracking parameters or alternative paths.

You can specify the preferred URL that represents the webpage when shared.

```html
<meta property="og:url" content="https://example.com/">
```

- `property="og:url"` — identifies the canonical URL for the Open Graph representation.
- `content` — specifies the preferred webpage URL.

Think of it as providing the platform with the primary address it should associate with the shared content.

---

## 5. Twitter (X) Card Metadata

Twitter, now known as X, also supports metadata for generating link previews.

Although Open Graph already provides much of the information needed by social platforms, Twitter has its own metadata fields.

Let's examine them.

### Card Type

Specifies the type of preview card to generate.

```html
<meta name="twitter:card" content="summary_large_image">
```

- `name="twitter:card"` — identifies the Twitter card configuration.
- `content="summary_large_image"` — requests a preview card with a large image.

Another common value is `summary`, which produces a smaller square image preview:

```html
<meta name="twitter:card" content="summary">
```

### Title

Specifies the title displayed in the Twitter card.

```html
<meta name="twitter:title" content="Learn Web Development">
```

### Description

Provides a short description displayed in the card.

```html
<meta name="twitter:description" content="Explore web development through practical examples.">
```

### Image

Specifies the image displayed in the card.

```html
<meta name="twitter:image" content="https://example.com/images/preview.png">
```

As with `og:image`, a full URL is safest — the platform fetches the image independently.

> [!NOTE]
> `Absolute URL` path with image types —`JPEG` or `PNG`— is a *safer choice* for social previews.

### Player

The `player` value embeds a playable video or audio player directly in the card — useful for media content. It requires a few companion fields:

```html
<meta name="twitter:card" content="player">
<meta name="twitter:player" content="https://example.com/player.html">
<meta name="twitter:player:width" content="480">
<meta name="twitter:player:height" content="480">
```

`twitter:player` is the iframe URL (we'll learn this later on), and the width/height fields size the player.

These three fields work similarly to their Open Graph counterparts, but use Twitter-specific names.

---

## Summary

Here's a compact reference to help you remember what each metadata field does.

| Metadata              | Purpose                                |
| --------------------- | -------------------------------------- |
| `charset`             | Character encoding                     |
| `viewport`            | Screen and initial zoom configuration  |
| `description`         | Webpage summary for search engines     |
| `keywords`            | Associated webpage topics (legacy SEO) |
| `author`              | Document author's name                 |
| `theme-color`         | Preferred browser interface color      |
| `og:title`            | Social sharing title                   |
| `og:description`      | Social sharing description             |
| `og:type`             | Type of shared content                 |
| `og:image`            | Social sharing preview image           |
| `og:url`              | Preferred URL for shared content       |
| `twitter:card`        | Twitter/X preview card format          |
| `twitter:title`       | Twitter/X preview title                |
| `twitter:description` | Twitter/X preview description          |
| `twitter:image`       | Twitter/X preview image                |

**One important distinction to remember:**

- `name` identifies conventional metadata fields.
- `property` identifies Open Graph properties.
- `content` supplies the corresponding value.

And remember, metadata doesn't directly control everything that consumes it. Search engines and social platforms decide how to interpret and display the information you provide.

Just like sharing a box of chocolates with a bunch of friends, where the friends decide which one they pick.

That's the fundamental idea behind the metadata section of an HTML document.

---

## Polished Boilerplate

I feel you. It feels crammed with theory and logic.

Trust me, if you have patiently read so far, the next part is going to be super easy for you. This is the part where everything will click — and we will move at a faster pace from here.

Alright, let's walk through this thing like we are unpacking a backpack. Every pocket has a purpose. `...` marks where you supply your own value.

---

### Block 1: Basic

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>...</title>
```

**`charset="UTF-8"`** — This tells the browser "hey, this page might have special characters like é, ñ, or 日本語, so read them properly." Without it, those characters turn into garbage symbols.

**`viewport`** — This is the "make it look right on phones" tag. It tells the browser to match the page width to the device width instead of zooming out like it's a desktop page squeezed into a tiny screen.

**`<title>`** — The text on the browser tab. Simple.

---

### Block 2: Favicon

```html
<link rel="icon" href="assets/favicon.png" type="image/png">
```

The tiny image in the browser tab. That little logo next to your page title. It's like the cover art on a book spine — small, but it's how people recognize you in a sea of tabs.

---

### Block 3: Stylesheets

Attach your stylesheets.

```html
<link rel="stylesheet" href="css/style.css">
<link rel="stylesheet" href="css/dark-mode.css">
```

---

### Block 4: SEO

```html
<meta name="description" content="...">
<meta name="keywords" content="...">
<meta name="author" content="Dipsana Roy">
```

**`description`** — The little paragraph that shows up under your page title in Google results. This is what makes people click or scroll past. It's your elevator pitch.

**`keywords`** — As we discussed earlier, Google ignores this completely. It's harmless but useless for ranking. Like writing "please hire me" on your resume — nobody reads it, but it doesn't hurt.

**`author`** — Just credits who made the page. Nice for documentation, no SEO impact.

---

### Block 5: Theme Color

```html
<meta name="theme-color" content="#0a0a0a">
```

On mobile, this changes the color of the browser's address bar to match your site. You picked near-black (`#0a0a0a`), which means when someone opens your page on their phone, the top bar blends into your dark UI. It's like matching your belt to your shoes.

---

### Block 6: Open Graph

```html
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:type" content="website">
<meta property="og:image" content="assets/preview.png">
<meta property="og:url" content="...">
```

This is what controls how your link looks when someone shares it on Facebook, WhatsApp, or LinkedIn. Instead of a bare URL, you get a nice card with a title, description, and thumbnail image.

**`og:title`** — The bold headline on the card
**`og:description`** — The smaller text below it
**`og:type`** — Tells the platform "this is a website" (could be "article", "video", etc.)
**`og:image`** — The preview picture. This is the most important one — posts with images get way more clicks. (Use a full URL if the platform can't resolve your relative path.)
**`og:url`** — The canonical URL of the page

Think of it as dressing up your link before it goes to a party.

---

### Block 7: Twitter

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="...">
<meta name="twitter:description" content="...">
<meta name="twitter:image" content="assets/preview.png">
<meta name="twitter:card" content="player">
<meta name="twitter:player" content="https://example.com/player.html">
<meta name="twitter:player:width" content="480">
<meta name="twitter:player:height" content="480">
```

Same idea as Open Graph, but specifically for Twitter/X. Twitter used to have its own system before adopting Open Graph, so you still see these separate tags.

**`twitter:card`** — Tells Twitter what layout to use. `summary_large_image` means a big banner image with text below. Other options are `summary` (small square image) or `player` (for video/audio).

The rest mirror the Open Graph tags — title, description, image.

---

### The Big Picture

Your `<head>` is doing three jobs:

1. **Setting up the basics** — character encoding, viewport, title, favicon
2. **Loading your styles** — organized CSS files
3. **Controlling how you appear elsewhere** — Google search results, Facebook shares, Twitter cards

The `<body>` is what people see *on* your page. The `<head>` is what controls how they *find* and *share* your page. Both matter.

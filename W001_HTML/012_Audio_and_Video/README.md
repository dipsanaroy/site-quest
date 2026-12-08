# HTML Audio, Video, and Media Storage

Remember that imaginary cookie website we were building 🫶. You've added the images — but what about your videos and audio recordings?

Well, there are multiple ways of embedding audio and video. By now, you are familiarized with web lingo.

So, let's go through them like real developers.

---

## `<audio>` — embedding sound

The `<audio>` element embeds a sound file in your page.

**Easy Syntax:**

```html
<audio src="assets/audio/recipe-intro.mp3">
    Your browser doesn't support audio.
</audio>
```

The text between `<audio>` and `</audio>` is fallback content — it shows only if the browser doesn't support the element at all.

But, don't do this.

**Do this instead:**

```html
<audio controls>
    <source src="assets/audio/recipe-intro.mp3" type="audio/mpeg">
    <source src="assets/audio/recipe-intro.ogg" type="audio/ogg">
    Your browser doesn't support audio.
</audio>
```

**Why multiple `<source>` elements?**

Not every browser supports the same audio formats. Listing an MP3 and an OGG source gives you the widest coverage — the browser picks the first one it can play.

**Important attributes:**

| Attribute | What it does |
| --- | --- |
| `controls` | Shows the browser's play/pause/volume controls |
| `src` | The audio file path |
| `preload` | Gives browsers a hint how much to download before the user hits play: `none`, `metadata`, or `auto` |
| `loop` | Restarts from the beginning when it ends |
| `muted` | Starts silent |
| `autoplay` | Starts playing on its own — **avoid this**, browsers block it and it annoys users |

---

## `<video>` — embedding video

The `<video>` element works almost exactly like `<audio>`, with two additions.

**Easy Syntax:**

```html
<video src="assets/video/recipe-demo.mp4">
    Your browser doesn't support video.
</video>
```

**Safe Syntax:**

```html
<video controls width="640" height="360" poster="assets/img/recipe-thumb.avif">
    <source src="assets/video/recipe-demo.mp4" type="video/mp4">
    <source src="assets/video/recipe-demo.webm" type="video/webm">
    Your browser doesn't support video.
</video>
```

**The two video-only attributes:**

| Attribute | What it does |
| --- | --- |
| `poster` | An image shown before the video plays — the "thumbnail" |
| `width` / `height` | The display size in pixels |

Everything else — `controls`, `src`, `preload`, `loop`, `muted`, `autoplay` — works the same as audio.

---

## `<iframe>` — embedding another page

Imagine adding another webpage as a mini page in your website.

An `<iframe>` embeds an entire separate document inside your page. People usually use it to embed a video or a map.

```html
<iframe src="https://www.example.com" width="200" height="400"></iframe>
```

You can also point it at a local file:

```html
<iframe src="./embedded-page.html" width="600" height="400"></iframe>
```

> [!CAUTION]
> `<iframe>` loads an entirely separate page that's heavier than `<video>` or `<audio>`.

**Attributes worth knowing:**

| Attribute | What it does |
| --- | --- |
| `src` | The URL of the page or file to embed |
| `width` / `height` | The frame's size in pixels |
| `title` | Describes the frame for screen readers — always include this |
| `loading="lazy"` | Defers loading until the frame is near the viewport |
| `sandbox` | Browser applies maximum restrictions, e.g. pop-ups disabled |

### YouTube usage

After uploading your video to YouTube, open it on your laptop. When you right-click on your video, you'll notice an option to copy the embed code. Just copy-paste it and you're done. The downside is that sometimes browser extensions block it, but for most of your audience it will work.

It'll look something like this:

```html
<iframe width="1344" height="756" src="https://www.youtube.com/embed/FVzF85IjqOA" title="the pokémon center mockumentary (episodes 1-10)" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

You don't need to know all of that — just copy-paste.

> [!WARNING]
> Some sites refuse to load inside one. Use the embed URL instead of the normal URL:  
> ✅ <https://www.youtube.com/embed/QJ7jJvYXOcY>  
> ❌ <https://www.youtube.com/watch?v=QJ7jJvYXOcY>

---

## Media storage: the `assets` folder

You have already noticed that I put media files inside `assets`. That's not arbitrary — it's a best practice.

If you're a developer working on someone else's code with poor file management, it will be a nightmare to understand its underlying working. To avoid that, we use an `assets` folder.

**Here's what a clean structure looks like:**

```text
my-project/
├── index.html
├── about.html
└── assets/
    ├── img/
    │   ├── hero.avif
    │   ├── hero.webp
    │   └── icons/
    │       └── arrow.svg
    ├── audio/
    │   └── intro.mp3
    └── video/
        └── demo.mp4
```

You can break it down further — by type (`mp3`, `mp4`, `img`), by category, or by date (`2026/`, `2025/`). Anything you feel like categorizing.

**Example:**

```text
   ...
    └── video/
        └── mp4/
            └── intro.mp4
```

**How much structure you need depends on how many files you have:**

| Files | What you need |
| --- | --- |
| A few | A couple of folders |
| Many | Meaningful folders |
| Too many | Manifest — a file noting down each file's metadata (name, size, etc.) |
| Enormous amount | CDN (Content Delivery Network) |

> [!TIP]
> A CDN is a network of servers around the world that serve your files from the location closest to the user. It's how big sites keep media loading fast for everyone, everywhere.
>
> It's a separate chapter in itself — just know it exists.

---

## Summary

| Element | What it does |
| --- | --- |
| `<audio>` | Embeds sound; needs `controls` to show a player |
| `<video>` | Embeds video; adds `poster` and `width`/`height` |
| `<iframe>` | Embeds another page or a local file |
| `controls` | Shows the browser's playback UI |
| `poster` | Thumbnail image before a video plays |
| `<source>` | Alternative formats inside `<audio>`/`<video>` |
| `assets/` | Where media files belong — organized by type or category |

**Rules to remember:**

1. Always include `controls` unless you have a reason not to.
2. Don't autoplay.
3. Put media in `assets` — your future self, and anyone else reading your code, will thank you.

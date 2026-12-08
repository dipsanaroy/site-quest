# Image Formats

The `<img>` tag supports a lot of image formats. But don't just start embedding your favorite full-HD images in your website yet. There's a catch: the more the size, the more the time your website will take to load.

To solve this problem, we use special image formats like WebP, SVG, and AVIF. We don't need to know their internal working to use them — but we do need to know what they offer.

---

## AVIF

AVIF does all sorts of complex algorithms that heat up your CPU, but in terms of size reduction, it's the best. The problem is it's not universally compatible — older phones don't support AVIF.

---

## WebP

WebP is universally compatible, and it reduces size with lossless quality. The problem is it's not as efficient as AVIF in terms of size reduction.

---

## SVG in HTML

An SVG drawn directly in HTML:

```html
<svg height="100" width="100">
    <circle cx="50" cy="50" r="40" stroke="red" stroke-width="3" fill="blue" />
</svg>
```

It has attributes that are like settings — we don't need to know them. But some you can understand in the blink of an eye: `fill` means color, `cx` and `cy` mean position, `r` means radius.

This allows more customization when you work with one. Its only downside is that it clutters the HTML document. Trust me, people create crazy art with this one that you can't imagine — in those files you'll see thousands of numbers floating.

---

## SVG as a file

To solve the clutter, we use SVG as a file. Here's the same circle, now saved as an `.svg` file:

Inside the file, you need to attach `xmlns` and the namespace link:

```html
<svg xmlns="http://www.w3.org/2000/svg" height="100" width="100">
    <circle cx="50" cy="50" r="40" stroke="red" stroke-width="3" fill="blue" />
</svg>
```

Upon this transformation, SVG images become a great way to store icons in the tiniest size you can imagine, and it removes the clutter.

Here's how you embed it:

```html
<img src="./img.svg" alt="Blue circle with red borders">
```

But this also has a downside: you lose that flexibility of style change that you get in SVG HTML.

---

## Cloud converters

Web tools can convert images and reduce their size in a matter of a click. There are also offline alternatives, but I prefer the easy way.

### [CloudConvert](https://cloudconvert.com/)

Perfect image format conversions.

### [iLoveIMG](https://www.iloveimg.com/)

Compress images like JPG or PNG — they're exceptionally good with less lossy images, even with stubborn formats.

### [Squoosh](https://squoosh.app/)

All-rounder: comparison, private local conversion, and multiple formats.

---

## Summary

| Format | Strength | Weakness |
| --- | --- | --- |
| AVIF | Best size reduction | Older phones don't support it |
| WebP | Universally compatible | Less size reduction than AVIF |
| SVG in HTML | Fully customizable, styleable | Clutters the HTML document |
| SVG as a file | Compact icons, no clutter | Lose styling flexibility |

**The main point is to make you understand where and when to use these formats.** So next time, think once before you share your favorite image.

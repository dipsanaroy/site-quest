# Site Quest

![HTML](https://img.shields.io/badge/html-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)

A comprehensive, structured handbook for learning web development.

This repository is built as a permanent reference. It is not a collection of random snippets, but a carefully sequenced curriculum designed to take you from the absolute basics to modern, production-ready frameworks.

---

## The Goal

The web development ecosystem is massive. Trying to learn every tool, framework, and syntax rule all at once is a recipe for burnout.

The goal of this repository is to build **intuition**. We focus on the "why" and the "how" just as much as the syntax. By the end of each module, you will not just know *how* to write the code, but *why* it works the way it does.

---

## Folder Structure

```text
site-quest/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── STRUCTURE.md
├── CHANGELOG.md
└── W001_HTML/
```

Each `W00X_Module` folder contains the full curriculum for that topic, broken down into numbered practice folders (e.g., `001_Basics`, `002_Bookmark_Manager`).

---

## Getting Started

### 1. Download VS Code

You can write web code in any text editor, but VS Code is the industry standard.

- Download it from [code.visualstudio.com](https://code.visualstudio.com/).
- Install it like any other application.

---

### 2. Recommended Extensions

To make your life easier, install these extensions from the VS Code marketplace (click the Extensions icon on the left sidebar, or press `Ctrl+Shift+X` / `Cmd+Shift+X`):

---

#### 1. Live Preview (by Microsoft)

Allows you to preview your HTML files directly inside VS Code.

---

#### 2. markdownlint (by David Anson)

Keeps your README files clean and properly formatted.

---

#### 3. Markdown Preview (by Yiyi Wang)

For enhanced markdown reading.

---

#### 4. Path Intellisense (by Christian Kohler)

Autocompletes file paths when you type `src=` or `href=`.

---

#### 5. Tailwind CSS IntelliSense (by Tailwind Labs)

Autocomplete for Tailwind classes.

---

#### 6. ES7+ React/Redux/React-Native snippets (by dsznajder)

Boilerplate generation for React.

---

#### 7. EJS language support (by DigitalBrainstem)

Syntax highlighting for EJS templates.

---

#### 8. MongoDB for VS Code (by MongoDB)

Interact with your database directly in the editor.

---

### 3. Install Node.js

To run a local development server, download and install it from [nodejs.org](https://nodejs.org/).

---

### 4. Serving the Files

You can open an HTML file by just **double clicking** it.

But, modern browsers have strict security rules called **CORS** (**Cross-Origin Resource Sharing**) that prevents local files (like images) from loading.

---

To solve this and preview your HTML files quickly, use the **Live Preview** extension in VS Code.

To open it, you can either right-click the `html` file and select "Show Preview", or click **the "book glass looking" option** in the top-right corner while the file is open.

However, Live Preview can sometimes inject its own faulty styles or scripts into the page.

---

To see the exact, raw output of your code, you can run a local server. The easiest way is by using `npx`:

#### 1. Open the Terminal

You can open the integrated terminal in VS Code using the shortcut:

- **Windows/Linux:** `` Ctrl + ` ``
- **Mac:** `` Cmd + ` ``

---

#### 2. Run the Server

In the terminal, type the following command and press Enter:

```bash
npx serve .
```

*(The `.` tells it to serve the current folder).*

---

#### 3. View in Chrome

The terminal will give you a localhost URL (usually `http://localhost:3000`). Copy that link, open **Google Chrome**, and paste it into the address bar.

---

#### 4. Stop the Server

When you are done, go back to your VS Code terminal and press:

- **Windows/Linux:** `Ctrl + C`
- **Mac:** `Cmd + C`

This shuts down the local server.

---

## Use [Google Chrome](https://chromeenterprise.google/download/) for Development

While you can browse the web with any browser, you should use **Google Chrome** strictly while coding and testing your projects.

Chrome has the most robust set of developer tools, and it ensures that what you see locally is what the vast majority of users will see.

---

### Inspect Tool

To see how a page is built, right-click anywhere on a webpage and select **Inspect** (or press `Ctrl+Shift+I` / `Cmd+Option+I`).

If the Inspect tool is blocked from opening, you can try:

- `Ctrl+Shift+Insert` (or `Cmd+Option+Insert`)
- `F12`
- `Ctrl+Shift+C` (or `Cmd+Shift+C`) — Inspect Element

These are usually only needed on specific restricted sites.

> [!TIP]
> You will also find a lighthouse tool there that help you track down your website's performance, e.g loading time, responsiveness, etc.

---

### Screenshots Aren't Reliable

The Inspect tool lets you view and edit the HTML and CSS of *any* website live in your browser. You can change text, move elements, and alter colors instantly.

Because of this, **screenshots are never reliable proof of how a website works.** Anyone can open the Inspect tool on a major website, change the code locally on their own machine, take a screenshot, and make it look like the site says something completely different.

Never trust a screenshot of code. Always trust the actual source code and the browser's rendering of it.

---

## How to Follow the Tutorials

Each module is designed to be worked through sequentially. Inside every numbered folder, you will find:

1. A **`README.md`** file — Read this first for the theory and context.
2. **Practical files** — This is your hands-on practice. Depending on the module, these could be `.html`, `.css`, `.js`, or `.jsx` files.

**Type the code, do not just read it.**

> [!TIP]
> Read the theory, study the practical file, close it, and try to recreate it yourself. If you get stuck, the comments inside the code are there to guide you.

---

## License

This repository uses a dual-license approach:

- **Documentation** (All `.md` files) is licensed under **CC BY 4.0**. You may share and adapt the text, provided you give credit.
- **Code** (All `.html`, `.css`, `.js` files) is licensed under the **MIT License**. You may freely use, modify, and distribute the code, even commercially.

See the root `LICENSE` file for the exact text.

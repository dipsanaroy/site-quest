# HTML Forms

We have successfully built our cookie website structure — or have we? We're missing something. The users also need a way to submit their feedback. That's where forms come in.

But before we talk more about them, let's explore the `title` attribute.

---

## The `title` attribute

On certain websites, you might have seen suggestions pop up when you hover over an element with a mouse pointer. An easy way of doing that is with the `title` attribute.

```html
<p title="This is a tooltip">Hover over me.</p>
```

You can use it on any element — paragraphs, links, buttons, divs, and the ones I'll show you now. When the user hovers, the browser shows the text in a small tooltip.

Now, the forms.

---

## What is a form?

You have probably filled a lot of forms — applications, passports, bank forms, and many more. Think of HTML forms as their digital counterparts.

We use the `<form>` element to wrap a form. Whatever form fields we write, we write them *inside* it. Think of it as the element saying: "Hey, I'm a form."

```html
<form>
    ...
</form>
```

### Form Elements

Elements related to HTML forms are known as form elements (or form controls). We will explore them now.

---

## `<fieldset>` and `<legend>`

A long form can be grouped into sections — one section for personal info, another for feedback, and so on. That's what `<fieldset>` is for:

```html
<form>
    <fieldset>
        <legend>Personal Info</legend>
        ...
    </fieldset>

    <fieldset>
        <legend>Feedback</legend>
        ...
    </fieldset>
</form>
```

`<legend>` gives the fieldset its title.

> [!NOTE]
> A fieldset can have only one `<legend>`, and it must be the **first child** of the `<fieldset>`.

---

## Input fields

There are many types of input. We use `type` attribute to assign it.

**Example:**

```html
<input type="text">
```

Means this `<input> element` takes user input of text type, e.g. someone's name.

I'll show you a trick at the end so that you don't have to remember them all.

---

## Fundamentals

To make a good form, we must label its fields properly. Have you ever seen a form asking for your mobile number in the place of your name?

❌ **Wrong:**

Enter your *phone number:* `Write your name here`

✅ **Correct:**

Enter your name: `Write your name here`

---

## Base Rule: `label` + `input`

To achieve this, we **pair** the `<label> element` with the `<input>`.

The label says what the field is; the input is where the user types. They're linked by matching the **label's** `for` attribute with the **input's** `id`.

```html
<label for="name1">Enter your name:</label>
        ↑
<input id="name1" type="text">
        ↑
```

**That is, `for` and `id` must contain the same value:**

```math
for = ``name1" = id
```

That's the whole pattern — `label` with `for`, `input` with a matching `id`.

Let's go through different variations of the important ones.

> [!NOTE]
> **The same rule applies to all of them. We can apply these variations to any form element.**

---

## `<textarea>` — multi-line text

For longer text, `<textarea>` gives you a multi-line box.

**Recommended way:**

```html
<label for="comment">Enter your feedback:</label>
<textarea id="comment" name="comment"></textarea>
```

The `name` attribute is what the server receives when the form is submitted — it labels the field's *value*. You will see `name` on every input from here on.

**Visualize:**

Enter your feedback:

```text


```

> [!TIP]
> We can also pre-fill some text for user:
>
> ```html
> <label for="comment">How was the coffee?</label>
> <textarea id="comment" name="comment">The taste of the coffee was</textarea>
> ```
>
> **Renders:**
> Enter your feedback:
>
> ```text
> The taste of the coffee was
>
> ```

---

## `type="email"` — email input

```html
<label for="email">Enter your email:</label>
<input type="email" id="email" name="email" placeholder="you@example.com" autofocus>
```

**Where:**

- `placeholder` — shows a gray hint text inside before user types
- `autofocus` — focuses the field when page loads (will show text cursor here)

**Visualize:**

Enter your email: `ㅤyou@example.comㅤ`

> [!NOTE]
> `autofocus` should appear on **only one** element per page — usually the first field you want the user to fill.

---

## `type="tel"` — telephone input

```html
<label for="phone">Phone:</label>
<input type="tel" id="phone" name="phone">
```

There's also a **minimalist way** of writing this:

```html
<label>Phone:
    <input type="tel" name="phone">
</label>
```

We can nest form elements inside the label and drop the `for`/`id` pair.

The only downside is you have less control over the input's positioning, because it's now *inside* the label rather than beside it. We'll understand that when we work with CSS and JS.

Still, it's a good thing to know — it improves efficiency when possible.

**Visualize:**

Phone: `ㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤ`

---

## `type="radio"` — pick one

Radio buttons let the user pick **one** option from a group.

> [!IMPORTANT]
> To make them fall under the same group, `name` attributes must contain the same value.

**Example, two grouped inputs with the same `name`:**

```html
<input type="radio" id="yes" name="feedback" value="yes" checked>
<label for="yes">Yes</label>        ↑

<input type="radio" id="no" name="feedback" value="no">
<label for="no">No</label>         ↑
```

**Where:**

- `value` — the value sent to the server if this option is picked (used with JS)
- `checked` — this option is selected by default

**Renders:**

```text
(•) Yes    ( ) No
```

The dot means picked. Only one dot can be active per group.

As they share the same `name`, only one dot can be active.

---

## `type="checkbox"` — pick many

Checkboxes let the user pick **any number** of options:

```html
<input type="checkbox" id="newsletter" name="newsletter" value="yes" checked>
<label for="newsletter">Subscribe to newsletter</label>
```

Same attributes as radio — `value`, `checked`.

**With `checked`:**

[x] Subscribe to newsletter

**Without `checked`:**

[ ] Subscribe to newsletter

---

## `required` attribute

When a field becomes mandatory we use the `required` attribute, e.g. name and ID.

> [!IMPORTANT]
> By default, every field in a form is **optional**. A field only becomes mandatory if you add `required`.

**Example:**

```html
<label>
    <input type="checkbox" name="agreement" value="yes" required>
    I consent that my data will be stored for a week
</label>
```

😏 **Means the user has to check it or else the form won't submit.**

❌ **Cannot submit:**

[ ] I consent that my data will be stored for a week

✅ **Can submit:**

[x] I consent that my data will be stored for a week

---

## VS Code Trick

Type `input:` in VS Code, and it will suggest every input type — `week`, `time`, `tel`, `color`, `range`, and more. They all follow the exact same pattern you have just seen.

Every one of them is self-explanatory, and you don't need to remember all of them. Remember the artist with different shades of pencils? Same idea — you don't memorize the shades; you know they're in the box.

---

## `<select>` — dropdown

### Easy Way

```html
<label>
    Pick a fruit:
    <select>
        <option>Apple</option>
        <option>Banana</option>
        <option>Cherry</option>
    </select>
</label>
```

`<select>` is the wrapper while `option` contains the options:

Pick a fruit: `[ Apple ▾ ]`

### Recommended Way

```html
<label for="fruit">Pick a fruit:</label>
<select id="fruit" name="fruits">
    <option value="" selected disabled>-- Select Fruit --</option>
    <option value="apple">Apple</option>
    <option value="banana">Banana</option>
    <option value="cherry">Cherry</option>
</select>
```

The first `<option>` is just a placeholder — it's `selected` and `disabled`, so it shows by default but can't be chosen.

**Visualize:**

Pick a fruit: `[ -- Select Fruit -- ▾ ]`

---

## Form Submission Buttons

A form needs a way to submit. The `<button>` element to rescue, with three types:

| Type | What it does |
| --- | --- |
| `type="reset"` | Doesn't submit. Clears all fields back to their defaults |
| `type="submit"` | Submits the form |
| `type="button"` | Does nothing by default — you attach behavior with JS |

```html
<button type="submit">Submit</button>
<button type="reset">Re-enter details</button>
<button type="button">Save your progress</button>
```

The last one — `type="button"` — only becomes useful when JavaScript is involved. Handling that part is for later.

---

## `action` and `method` attributes

Set on the `<form>` element itself:

```html
<form action="/submit-feedback" method="post">
```

### `action`

The URL where the form data is submitted.

### `method`

How it's sent:

- `get`: autofill data
- `post`: submit data
- `dialog`: if used on a dialog box, close it

---

With no `action`, the form submits to the same page, and `post` is the safe default for anything containing user input.

We will come back to them when there's a server to send to.

---

## Quick Recap

| Concept | What it does |
| --- | --- |
| `title` | Shows a tooltip on hover |
| `<form>` | Wraps the form |
| `<fieldset>` / `<legend>` | Groups fields; one legend, first child |
| `<label for>` + `id` | Links a label to its input |
| `name` | Labels the value sent to the server |
| `placeholder` | Hint text inside the input |
| `autofocus` | Focuses one field on page load |
| `required` | Makes a field mandatory |
| `value` / `checked` | Default values and default selections |
| `<textarea>` | Multi-line text |
| `<select>` + `<option>` | Dropdown menu |
| `type="submit"` / `reset` / `button` | Form action buttons |

---

## Summary

1. Always pair a `<label>` with its input
2. Every field is optional unless you add `required`
3. VS Code suggestion will remind you every input type

---

Now, take a walk and let the information settle in.

Walking done?
Good, now skim through it once more!

Let's understand this topic completely with a practice exercise: [index.html](./index.html).

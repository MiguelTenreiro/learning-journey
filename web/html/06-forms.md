# Forms

[Back to index](../../README.md)

## Contents

- [Forms, Labels, and Inputs in HTML](#forms-labels-and-inputs-in-html)
- [Button Types in HTML](#button-types-in-html)
- [Client-Side Form Validation in HTML](#client-side-form-validation-in-html)
- [Form States in HTML](#form-states-in-html)
- [Why Inputs Need Associated Labels](#why-inputs-need-associated-labels)

## Forms, Labels, and Inputs in HTML

### The `<form>` element

Container for all form inputs. The `action` attribute specifies where the data is sent on submission:

```html
<form action="url-goes-here">
  <!-- inputs go here -->
</form>
```

---

### The `<input>` element

- Void element — **no closing tag**
- The `type` attribute defines what kind of data is expected

```html
<input type="text" />
```

#### Common `type` values

| Type | Purpose |
|---|---|
| `text` | Plain text input |
| `email` | Email address — includes basic format validation |
| `password` | Hidden text input |
| `checkbox` | Checkbox |
| `radio` | Radio button |
| `number` | Numeric input |
| `submit` | Submit button |

---

### The `<label>` element

Associates a text description with an input. Clicking the label focuses the input.

#### Implicit association — nest `<input>` inside `<label>`

```html
<form action="">
  <label>
    Full Name:
    <input type="text" />
  </label>
</form>
```

#### Explicit association — use `for` and `id`

The `for` value on `<label>` must match the `id` value on `<input>`:

```html
<form action="">
  <label for="email">Email Address:</label>
  <input type="email" id="email" />
</form>
```

---

### The `placeholder` attribute

Shows hint text inside the input before the user types. Disappears on focus:

```html
<form action="">
  <label for="email">Email Address:</label>
  <input type="email" id="email" placeholder="example@email.com" />
</form>
```

> Keep placeholder text short and representative of the expected format.

---

### Putting it all together

```html
<form action="/submit">
  <label>
    Full Name:
    <input type="text" placeholder="Jane Doe" />
  </label>

  <label for="email">Email Address:</label>
  <input type="email" id="email" placeholder="jane@example.com" />
</form>
```

---

### Implicit vs explicit association

| | Implicit | Explicit |
|---|---|---|
| **How** | Nest `<input>` inside `<label>` | Match `for` on label with `id` on input |
| **Extra attributes needed** | No | Yes — `for` and `id` |
| **When to use** | Simple, compact forms | When label and input are not nested |

## Button Types in HTML

### The `<button>` element

Used to perform an action when activated — submitting a form, showing a modal, toggling a menu, etc.:

```html
<button>Start Game</button>
```

---

### The `type` attribute

Controls the button's behaviour when clicked:

| Value | Behaviour |
|---|---|
| `button` | Does nothing by default — behaviour added via JavaScript |
| `submit` | Submits the form data to the server |
| `reset` | Clears all input data in the form |

---

### `type="button"` — general purpose

Does nothing on its own — use JavaScript to add interactivity:

```html
<button type="button">Show Alert</button>
```

---

### `type="submit"` — form submission

Sends the form data to the server when clicked:

```html
<form action="">
  <label for="email">Email address:</label>
  <input type="email" id="email" name="email" />
  <button type="submit">Submit form</button>
</form>
```

---

### `type="reset"` — clear form

Clears all user input in the form when clicked:

```html
<form action="">
  <label for="email">Email address:</label>
  <input type="email" id="email" name="email" />
  <button type="reset">Reset form</button>
  <button type="submit">Submit form</button>
</form>
```

> ⚠️ Reset buttons are generally not recommended — users can accidentally clear their data. Multiple buttons can also clutter the UI.

---

### Using `<input>` as a button

The `<input>` element can also create buttons using `type="button"`, `type="submit"`, or `type="reset"`. The button label is set with the `value` attribute:

```html
<input type="button" value="Start Game" />
<input type="submit" value="Submit form" />
<input type="reset" value="Reset form" />
```

---

### `<button>` vs `<input>` for buttons

| | `<input type="button">` | `<button>` |
|---|---|---|
| **Void element** | Yes — no closing tag, no children | No — has opening and closing tags |
| **Can contain children** | No — text only via `value` attribute | Yes — text, images, icons |
| **Flexibility** | Limited | More flexible |

```html
<!-- input — text only -->
<input type="button" value="Start Game" />

<!-- button — can contain icons and text -->
<button type="button">
  <img src="icon.svg" alt="" /> Start Game
</button>
```

> Prefer `<button>` over `<input>` for buttons — it is more flexible and easier to style.

## Client-Side Form Validation in HTML

### Key concepts

| Term | Definition |
|---|---|
| **Client-side** | Everything that happens on the user's device — layout, design, interactive features |
| **Server-side** | Everything that happens on the server — processing data, handling requests |
| **Client-side validation** | Checks user input before it is sent to the server |

> ⚠️ Client-side validation is not enough on its own — malicious users can bypass it. Always add server-side validation too.

---

### The `required` attribute

Prevents form submission if the field is empty:

```html
<form action="">
  <label for="email">Email Address (Required):</label>
  <input required type="email" name="email" id="email" />
  <button type="submit">Submit Form</button>
</form>
```

> Each browser displays its own style of alert message when validation fails.

---

### Built-in email validation

The `type="email"` input automatically checks for basic email format (e.g. requires `@`):

```html
<input required type="email" name="email" id="email" />
```

- Typing `abc` and submitting → browser alerts that `@` is missing
- Basic format only — additional validation must be added manually

---

### `minlength` and `maxlength` attributes

Set minimum and maximum character length for the input:

```html
<form action="">
  <label for="email">Email Address (Required):</label>
  <input
    required
    type="email"
    name="email"
    id="email"
    minlength="4"
    maxlength="64"
  />
  <button type="submit">Submit Form</button>
</form>
```

| Attribute | Purpose |
|---|---|
| `minlength` | Minimum number of characters required |
| `maxlength` | Maximum number of characters allowed |

> Submitting `b@m` (3 characters) with `minlength="4"` triggers an alert — too short.

---

### Common validation attributes — quick reference

| Attribute | Works on | Purpose |
|---|---|---|
| `required` | All inputs | Field must not be empty |
| `type="email"` | `<input>` | Enforces basic email format |
| `minlength` | Text-based inputs | Minimum character count |
| `maxlength` | Text-based inputs | Maximum character count |
| `min` | Number, date inputs | Minimum value |
| `max` | Number, date inputs | Maximum value |
| `pattern` | Text-based inputs | Custom regex validation |

## Form States in HTML

### The 4 main form states

| State | How it's triggered | Can be focused | User can edit |
|---|---|---|---|
| `default` | Page loads | Yes | Yes |
| `focused` | Click or `Tab` key | Yes | Yes |
| `disabled` | `disabled` attribute | No | No |
| `readonly` | `readonly` attribute | Yes | No |

---

### Default state

The input as it appears when first rendered on the page — blank and interactive:

```html
<input type="email" name="email" id="email" />
```

---

### Focused state

Active when the user clicks the input or selects it with the `Tab` key. Most browsers show a **blue highlighted border** by default:

```html
<input type="email" name="email" id="email" />
```

> Additional focus styles can be added with CSS.

---

### Disabled state

The input **cannot be focused or activated** by the user:

```html
<input disabled type="email" name="email" id="email" />
```

- User cannot click or tab into it
- Visually appears greyed out in most browsers
- Additional styles can be set with CSS

---

### Readonly state

The input **can be focused but not edited**. Use the `value` attribute to set the displayed value:

```html
<input
  readonly
  type="email"
  name="email"
  id="email"
  value="example@email.com"
/>
```

- User can see and copy the value
- User cannot change it

---

### `disabled` vs `readonly`

| | `disabled` | `readonly` |
|---|---|---|
| Can be focused | No | Yes |
| Can be edited | No | No |
| Value submitted with form | No | Yes |
| Visual indication | Greyed out | Normal appearance |

---

### Why form states matter

- Give users **clear feedback** about what they can and cannot interact with
- Help **prevent errors** by guiding users through the form
- Improve the overall **user experience** and accessibility

## Why Inputs Need Associated Labels

### What labels do

- Describe the **purpose of an input field** to all users
- Allow screen readers to **announce the label** when the input is focused
- Make forms **more user-friendly** for everyone
- Improve **form conversion rates**
- Help search engines **better understand page content** (SEO benefit)

> You are making content for **humans first** — labels must be clear and descriptive, not just present.

---

### How to associate a label with an input

The most common method — use the `for` attribute on `<label>` matching the `id` on `<input>`:

```html
<form>
  <label for="name">Your Name</label>
  <input type="text" id="name" />
</form>
```

> When the input is focused, the screen reader announces **"Your Name"** — the user immediately understands what to enter.

---

### Two ways to associate labels

#### Explicit association — `for` + `id`

```html
<label for="email">Email Address</label>
<input type="email" id="email" />
```

#### Implicit association — nest input inside label

```html
<label>
  Email Address
  <input type="email" />
</label>
```

---

### What happens without a label

```html
<!-- ⚠️ no label — screen reader has no context -->
<input type="text" />

<!-- ⚠️ placeholder only — disappears when user starts typing -->
<input type="text" placeholder="Your name" />
```

> `placeholder` text is **not a substitute** for a label — it disappears on input and is not reliably announced by all screen readers.

---

### Why labels matter

| Benefit | Who it helps |
|---|---|
| Screen readers announce the field's purpose | Blind and visually impaired users |
| Clicking the label focuses the input | All users — larger click target |
| Clear field descriptions reduce errors | Users with cognitive disabilities |
| Better page understanding for search engines | SEO |

---

### Quick checklist

- [ ] Every `<input>` has an associated `<label>`
- [ ] `for` value on `<label>` matches `id` value on `<input>`
- [ ] Label text is **clear and descriptive**
- [ ] `placeholder` is used as a hint only — never as a replacement for a label

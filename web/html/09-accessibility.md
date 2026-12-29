# Accessibility

[Back to index](../../README.md)

## Contents

- [What Is Accessibility?](#what-is-accessibility)
- [Screen Readers](#screen-readers)
- [Large Text and Braille Keyboards](#large-text-and-braille-keyboards)
- [Alternative Pointing Devices](#alternative-pointing-devices)
- [Screen Magnifiers](#screen-magnifiers)
- [Voice Recognition Software](#voice-recognition-software)
- [Accessibility Auditing Tools](#accessibility-auditing-tools)
- [Heading Structure and Accessibility](#heading-structure-and-accessibility)

## What Is Accessibility?

### Definition

Creating products and services that **everyone can use** — including people with disabilities.

In web development: making websites that everyone can **understand and interact with**.

---

### Disabilities that can affect online experience

- **Visual** — blindness, low vision, colour blindness
- **Auditory** — deafness
- **Motor** — difficulty using keyboards, mice, or touchscreens
- **Cognitive** — attention disorders, memory issues
- **Communication** — difficulty speaking or understanding spoken language
- **Neurological** — sensitivity to flashing lights

---

### WCAG — Web Content Accessibility Guidelines

Developed by the **World Wide Web Consortium (W3C)** — an international set of standards for accessible web content.

Built on four core principles: **POUR**

| Letter | Principle | What it means | Example |
|---|---|---|---|
| **P** | Perceivable | Users can perceive all information | Provide `alt` text for images |
| **O** | Operable | Users can interact with the interface | All functionality works with keyboard, not just mouse |
| **U** | Understandable | Users can understand the content | Use simple language, avoid complex sentences |
| **R** | Robust | Works across browsers and assistive technologies | Use semantic HTML |

> If your content fails **any one** of these principles, not everyone will be able to use your website.

---

### How to check your accessibility

Visit the W3C Quick Reference for a full list of criteria and techniques:

```
https://www.w3.org/WAI/WCAG21/quickref/
```

---

### How semantic HTML helps accessibility

- Screen readers rely on semantic elements to **describe and navigate** content
- Semantic HTML ensures compatibility with a **wide range of browsers and assistive technologies**
- Supports the **Robust** principle of WCAG

---

### Why accessibility matters

- Promotes **equality** — ensures everyone can access and engage with your content
- Creates a **better user experience** for all users
- Is an **essential** part of professional web development

## Screen Readers

### What is a screen reader

- Assistive technology programs that help **blind and visually impaired** people use computers and mobile devices
- Also used by people with **dyslexia** and **cognitive disabilities**

---

### What screen readers do

> Common misconception: screen readers are just text-to-speech devices — they are much more.

| Feature | Description |
|---|---|
| **Text-to-speech** | Reads on-screen text aloud |
| **Braille output** | Renders text to a braille display instead of speech |
| **Navigation aids** | Helps users move through page structure (headings, links, landmarks) |
| **Web browsing assistance** | Interprets HTML structure to describe page content |

---

### Why screen readers matter

- Enable access to **education, work, and social media**
- Ensure **digital inclusion** for people who would otherwise be excluded
- Allow full participation in society

---

### Screen readers by platform

| Platform | Built-in screen reader | How to enable | Other options |
|---|---|---|---|
| **macOS** | VoiceOver | `Cmd` + `F5` | — |
| **iOS** | VoiceOver | Settings → Accessibility | — |
| **Windows** | Narrator | `Win` + `Ctrl` + `Enter` | NVDA (free, open-source), JAWS (paid) |
| **Linux** | Orca (desktop) | — | Speakup (terminal) |
| **Android** | TalkBack | Settings → Special Function → Accessibility → TalkBack | Ella, Select to Speak |

---

### The developer's responsibility

- Many developers do **not design with screen reader accessibility in mind** — a major challenge for users
- Every developer should learn how to make their web software **accessible for all users**
- Good accessibility demonstrates **empathy and a commitment to inclusivity**

---

### How to support screen readers in HTML

- Use **semantic HTML** — screen readers rely on element meaning to navigate content
- Always include `alt` text on images
- Use proper **heading hierarchy** (`h1` → `h2` → `h3`)
- Associate `<label>` with every `<input>`
- Ensure all functionality works with **keyboard navigation**

## Large Text and Braille Keyboards

### Who uses them

People with **visual disabilities** — from low vision to complete blindness.

---

### Large Text Keyboards (Large Print Keyboards)

Designed for users with **low vision** who can still see but struggle with standard key sizes:

| Feature | Purpose |
|---|---|
| Larger letters, numbers, and symbols | Easier to see individual keys |
| Enhanced contrast | Improves visibility (e.g. yellow keys with black text) |
| Backlit keys | Adjustable brightness for different lighting conditions |

#### Common examples

- **Yellow keys with black bold text** — high contrast for low vision users
- **Black keys with white text + backlit** — adjustable for different environments

---

### Braille Keyboards

Designed for users with **more severe visual disabilities**, including people who are blind.

#### What is Braille

- A **tactile reading and writing system**
- Uses **raised dots** arranged in specific patterns to represent letters, numbers, and punctuation
- Read by feeling the patterns with fingertips

#### How braille keyboards work

- Keys have **raised dot patterns** representing letters, numbers, and symbols
- Users identify keys by **touch** rather than sight
- Provides a completely **tactile experience**

---

### Combined keyboards

Some keyboards combine **both approaches** — large print fonts and braille dot patterns:

- Useful for people with visual disabilities who are **also learning braille**
- Serves a wider range of visual impairment levels

---

### Summary

| Keyboard type | Best for | Key feature |
|---|---|---|
| Large print | Low vision | Larger text, high contrast, backlit |
| Braille | Blind / severe visual impairment | Raised dot patterns on keys |
| Combined | Both / braille learners | Large text + braille dots |

---

### Why this matters for developers

- Accessible websites must work well with **alternative input methods**
- Ensure your UI is navigable by **keyboard alone** — not just mouse
- Clear, readable text and good colour contrast supports users of large print keyboards

## Alternative Pointing Devices

### What are they

Input devices that serve as alternatives to the traditional mouse — essential for improving **computer accessibility** for people with disabilities, forelimb impairments, and limited mobility.

---

### Trackball

A **stationary pointing device** with a large movable ball in a socket. The user moves the ball with their fingers, thumb, or palm to control the cursor — the device itself stays in place.

| Feature | Benefit |
|---|---|
| No surface movement required | Ideal for users with **mobility issues** |
| High precision control | Good for detailed work |
| Small footprint | Ideal for **limited desk space** |

> Some traditional mice have a trackball on the top or side — a good starting point for gradually switching.

---

### Joystick

A **lever-based pointing device** that pivots up, down, left, and right — primarily designed for games and industrial applications (machinery, cranes, flight simulators).

| Feature | Benefit |
|---|---|
| Large, deliberate movements | Beneficial for users with **tremors or unsteady hands** |
| Reduces repetitive motion | Ideal for users with **arthritis or carpal tunnel syndrome** |
| Precise directional control | Great for flight simulators, driving games, industrial machinery |

---

### Touchpad

A **flat, touch-sensitive surface** built into laptops and some keyboards. Users slide fingers across the surface to control the cursor.

| Feature | Benefit |
|---|---|
| Forelimb stays almost stationary | Ideal for users with **low arm or hand movement** |
| No arm movement needed | Suitable for **arthritis and joint pain** |
| Multi-touch gesture support | Pinch-to-zoom, two-finger scroll, tap-to-click, three-finger swipe |
| Built-in click buttons | Emulates right-click and left-click of a traditional mouse |

---

### Comparison

| Device | Movement style | Best for |
|---|---|---|
| **Trackball** | Finger/thumb rolls the ball | Mobility issues, limited desk space, high precision |
| **Joystick** | Lever pushed in a direction | Tremors, arthritis, directional control applications |
| **Touchpad** | Finger slides across surface | Low arm mobility, arthritis, general laptop use |

---

### Why this matters for developers

- Ensure all interactive elements are **reachable and usable without a mouse**
- Support **keyboard navigation** as a baseline
- Avoid interactions that require precise mouse movements — these can be difficult for alternative device users
- Test your UI with different input methods where possible

## Screen Magnifiers

### What are they

Tools that **enlarge text, graphics, and other elements** on a screen to help people with **low vision and visual impairments** access digital content.

- Most allow enlargement of **200% or more**
- Offer **customisable zoom percentages** and other settings
- Users navigate the magnified view with a **pointing device or keyboard**

---

### What screen magnifiers help with

| Use case | How magnifiers help |
|---|---|
| **Reading text** | Enlarges small fonts in documents, emails, and articles |
| **Web browsing** | Makes buttons, links, and interactive elements easier to locate and click |
| **Filling out forms** | Improves visibility of fields and labels |
| **General online activity** | Enables full participation without eye strain |

---

### Developer considerations for magnifier users

- Use **scalable fonts** so the page can be resized without breaking the layout
- Implement **responsive design** so the UI adapts to different screen sizes
- Use **high-contrast colour schemes** and allow customisable colours
- Keep the **navbar non-sticky and minimal** so it doesn't block content when magnified
- Use **real HTML text** instead of images of text
- Place **feedback and error messages directly next to** the element that triggered them

---

### Built-in magnifiers by platform

| Platform | Magnifier | How to enable |
|---|---|---|
| **macOS** | Zoom | Settings → Accessibility → Zoom → toggle keyboard shortcuts |
| **iOS** | Zoom | Settings → Accessibility → Zoom |
| **Android** | Magnification | Settings → Special Function → Accessibility → Magnification |
| **Windows** | Magnifier | Settings → Ease of Access → Magnifier |
| **Linux** | Zoom or Magnifier | Varies by distribution |

---

### Third-party screen magnifiers

| Tool | Platform |
|---|---|
| ZoomText | Windows |
| ClaroView | macOS, Windows |
| iZoom | Windows |
| Zoomify | macOS |
| LunarPlus | Windows |
| Loupe | macOS |

---

### Why this matters for developers

Screen magnifiers are widely used — designing with scalability, contrast, and responsive layout in mind ensures your content is accessible to users who depend on them.

## Voice Recognition Software

### What is it

Software that lets users **control computers and devices using their voice** instead of traditional input devices like keyboards and mice.

#### What you can do with it

- Write emails and documents
- Browse the web
- Control smart home devices
- Issue commands to the operating system

---

### Who uses it

#### People with disabilities

| Group | Condition |
|---|---|
| Visual impairments | Low vision, blindness |
| Mobility impairments | Limited use of hands/arms, arthritis, carpal tunnel syndrome |
| Injury recovery | Hand or arm injuries |
| Cognitive disorders | Memory issues, attention deficit disorders |
| Elderly users | Find voice commands easier than physical input |

#### Other users (no disability)

- Law enforcement
- Gamers
- Drivers
- Busy professionals

---

### Why voice recognition matters for accessibility

- **Eliminates the need for physical interaction** with a device
- Gives people with disabilities **significant independence and control** over their environment
- Enables full participation in digital life — work, communication, browsing

---

### Voice recognition software by platform

| Platform | Built-in tool |
|---|---|
| **macOS / iOS** | Voice Control |
| **Android** | Voice Access |
| **Windows** | Windows Speech Recognition (called Voice Access in recent versions) |

#### Third-party options

| Tool | Platform |
|---|---|
| **Dragon by Nuance** | Windows — one of the most popular professional tools |

---

### Why this matters for developers

- Ensure your web content is **navigable and operable by voice commands**
- Use **semantic HTML** and proper labels so voice tools can identify and interact with elements correctly
- Avoid interactions that require precise clicking — voice users often navigate by **element names and labels**

## Accessibility Auditing Tools

### What are they

Applications that **automatically detect accessibility issues** in websites, web apps, and mobile apps — helping developers meet accessibility standards.

> ⚠️ Automated tools typically find only about **one third** of all possible accessibility issues. Manual testing — preferably by people with disabilities — is always required.

---

### Google Lighthouse

A popular web metrics checker built into **Chrome DevTools** or available online.

#### What it checks
- Accessibility
- SEO
- Best practices
- Performance

#### How to use (DevTools version)
1. Open DevTools — press `F12`
2. Switch to the **Lighthouse** tab
3. Select the metrics to check
4. Choose the target device
5. Click **Analyse page load**
6. Review the accessibility score and list of issues

#### Web version
```
https://pagespeed.web.dev
```
> More reliable metrics, but does **not support local websites**.

---

### WAVE

A reliable accessibility checker available as a **Chrome extension** or **web tool**.

#### How to use
1. Enter the URL of your website
2. A comprehensive report is generated automatically

#### What it reports
- Accessibility features implemented
- ARIA usage
- Colour contrast issues

---

### IBM Equal Accessibility Checker

A robust tool for scanning websites and generating **detailed accessibility reports**.

Available as a **Chrome extension** or **Firefox add-on**.

#### How to use (Chrome extension)
1. Download from the Chrome Web Store
2. Open DevTools — press `F12`
3. Go to the **Accessibility Checker** tab in the Elements panel
4. Click **Scan**
5. Review the generated report
6. Export as spreadsheet or HTML via **Export XLS**

---

### Tool comparison

| Tool | Available as | Supports local sites | Export report |
|---|---|---|---|
| Google Lighthouse | DevTools tab, web | Yes (DevTools only) | No |
| WAVE | Chrome extension, web | No | No |
| IBM Equal Accessibility Checker | Chrome extension, Firefox add-on | Yes | Yes (XLS, HTML) |

---

### Key reminder

> A **perfect score** from any automated tool does **not** mean your content is fully accessible. Always complement automated testing with **manual testing by real users**, including people with disabilities.

## Heading Structure and Accessibility

### Why heading structure matters

- Creates a **visual hierarchy** for all users to navigate and understand a page
- Allows **screen reader users** to list all headings and jump directly to sections they need
- Reduces **cognitive load** for users with partial sight or cognitive disabilities
- Helps everyone find information quickly
- Well-formed headings can also improve **SEO**

---

### How screen readers use headings

Screen readers can **list all headings on a page** — users jump directly to the section they need without reading through all content. This makes correct heading order critical.

```html
<h1>I am an h1 heading</h1>
<h2>I am an h2 heading</h2>
<h3>I am an h3 heading</h3>
<h4>I am an h4 heading</h4>
<h5>I am an h5 heading</h5>
<h6>I am an h6 heading</h6>
```

---

### Best practices

- Use headings in a **logical hierarchy** — `h1` → `h2` → `h3`, and so on
- **Never skip levels** — don't jump from `h1` to `h3` or `h2` to `h4`
- Use **clear and descriptive text** that summarises the content that follows
- **Never use a heading in isolation** — content must follow every heading
- Use **actual heading elements** — don't style regular text to look like a heading
- Each page should have **one `h1`** representing the main topic or title

---

### Correct structure example

```html
<!-- page title -->
<h1>What is HTML</h1>

<!-- first section -->
<section>
  <h2>Introduction to HTML</h2>
  <p>HTML stands for HyperText Markup Language. It is the standard language for creating web pages.</p>
</section>

<!-- second section -->
<section>
  <h2>History of HTML</h2>
  <p>HTML began to take shape in the early 90s.</p>

  <h3>Origins</h3>
  <p>HTML was created by Tim Berners-Lee in 1991.</p>
</section>
```

---

### Common mistakes to avoid

| ❌ Incorrect | ✅ Correct |
|---|---|
| Skipping from `h1` to `h3` | Always use `h2` between `h1` and `h3` |
| Multiple `h1` elements on one page | One `h1` per page only |
| Vague heading text like "Section 1" | Descriptive text like "History of HTML" |
| Using bold/large text instead of headings | Use actual `<h2>`, `<h3>` elements |
| Heading with no content below it | Always follow a heading with content |

# Images, Audio, Video and Embeds

[Back to index](../../README.md)

## Contents

- [HTML Audio and Video Elements](#html-audio-and-video-elements)
- [Optimizing Media Assets](#optimizing-media-assets)
- [Image Licenses](#image-licenses)
- [SVGs — Scalable Vector Graphics](#svgs--scalable-vector-graphics)
- [Replaced Elements in HTML](#replaced-elements-in-html)
- [Embedding Videos and Content with `<iframe>`](#embedding-videos-and-content-with-iframe)

## HTML Audio and Video Elements

### Supported formats

| Element | Supported formats |
|---|---|
| `<audio>` | `mp3`, `wav`, `ogg` |
| `<video>` | `mp4`, `ogg`, `webm` |

---

### The `<audio>` element

#### Basic usage
Without any attributes, nothing is visible on the page:

```html
<audio src="audio.mp3"></audio>
```

#### With `controls` (recommended)
Displays the built-in playback controls (play, pause, volume):

```html
<audio src="audio.mp3" controls></audio>
```

> Note: Some browsers (e.g. Safari) may not display a volume control by default.

---

### Audio attributes

| Attribute | Type | Purpose |
|---|---|---|
| `src` | — | Location of the audio file |
| `controls` | boolean | Shows built-in playback controls |
| `loop` | boolean | Replays audio continuously |
| `muted` | boolean | Starts audio in a muted state |

#### Full example

```html
<audio src="audio.mp3" controls loop muted></audio>
```

---

### Multiple source formats

Different browsers support different formats. Use `<source>` elements inside `<audio>` — the browser picks the first one it can play:

```html
<audio controls>
  <source src="audio.ogg" type="audio/ogg" />
  <source src="audio.wav" type="audio/wav" />
  <source src="audio.mp3" type="audio/mpeg" />
</audio>
```

---

### The `<video>` element

Supports all the same attributes as `<audio>`, plus two extras:

| Attribute | Type | Purpose |
|---|---|---|
| `src` | — | Location of the video file |
| `controls` | boolean | Shows built-in playback controls |
| `loop` | boolean | Replays video continuously |
| `muted` | boolean | Starts video muted |
| `autoplay` | boolean | Plays video automatically on load |
| `width` | — | Sets the width of the video player |
| `poster` | — | Image displayed while the video is loading (video only) |

#### Full example

```html
<video
  src="video.mp4"
  controls
  loop
  muted
  autoplay
  poster="thumbnail.jpg"
  width="400"
></video>
```

---

### Multiple source formats for video

Same approach as audio — browser picks the first compatible format:

```html
<video controls width="400" poster="thumbnail.jpg">
  <source src="video.mp4" type="video/mp4" />
  <source src="video.webm" type="video/webm" />
  Your browser does not support the video tag.
</video>
```

> The fallback text (`Your browser does not support the video tag.`) is displayed only if the browser cannot play any of the provided formats.

## Optimizing Media Assets

### The 3 things to consider

| Factor | Goal |
|---|---|
| **Size** | Match image dimensions to how they are displayed |
| **Format** | Use modern, optimised file formats |
| **Compression** | Reduce file size with compression algorithms |

---

### 1. Size

- Always **scale images to the size they will be displayed** — no larger
- Serving a 1920×1080 image styled at 640×480 forces users to download unnecessary data
- Smaller resolution = smaller file size = faster load times

```
Display size:  640×480 px  ✅ serve at 640×480
Actual image: 1920×1080 px ⚠️ wasteful — users download 6× more data than needed
```

---

### 2. Format

| Format | Notes |
|---|---|
| `PNG` | Common but not ideal — large file sizes |
| `JPG` | Common but not ideal — lossy compression |
| `WEBP` | Modern, optimised — preferred over PNG/JPG |
| `AVIF` | Modern, highly optimised — best for most use cases |

> Unless you need to support older browsers, prefer **WEBP** or **AVIF**.

---

### 3. Compression

#### Lossless compression
- Original data can be **perfectly reconstructed** after compression
- No quality loss
- Example format: `PNG`
- Example tool: `pngcrush`

```
PNG → pngcrush → smaller PNG, identical quality ✅
```

#### Lossy compression
- Some image data is **permanently discarded** on each save or re-compression
- Results in degraded quality over time
- Example format: `JPG`

```
JPG → re-save → JPG with slightly lower quality ⚠️
JPG → re-save again → JPG with even lower quality ⚠️⚠️
```

---

### Quick checklist

- [ ] Image dimensions match the display size
- [ ] Using WEBP or AVIF instead of PNG/JPG where possible
- [ ] Compression applied to reduce file size
- [ ] Avoided re-saving lossy formats (JPG) multiple times

## Image Licenses

### Why licenses matter

- Images are **intellectual property** protected by copyright
- Copyright belongs to the creator (or publisher) by default
- Using an image without permission can have legal consequences

---

### The 3 ways to legally use a copyrighted image

1. Obtain **written permission** from the copyright holder
2. **Purchase a license** from the copyright holder
3. Use it under **fair use**

#### Fair use
Use must be both **limited** and **transformative**:

```
✅ Commenting on or reviewing the image
✅ Creating a parody of the image
⚠️ Simply displaying it on your site does not qualify
```

---

### Types of image licenses

#### All rights reserved (default)
- The creator holds **all copyright**
- Cannot be used without permission or purchase

#### Permissive licenses
- Images are available for use, but **rules apply** — always read the license
- Examples: **Creative Commons**, **BSD**
- Restrictions may include:
  - Making your website open source
  - Not modifying the image

#### Public domain
- **No copyright** — free to use without any restrictions
- Images released under **Creative Commons 0 (CC0)** are considered public domain

---

### License types — quick reference

| License type | Can use freely | Modifications allowed | Restrictions |
|---|---|---|---|
| All rights reserved | No | No | Permission or purchase required |
| Permissive (e.g. CC) | Yes | Depends on license | Read the license |
| Public domain / CC0 | Yes | Yes | None |

---

### Where to find free-to-use images

- **Pixabay** — free images, mostly CC0
- **Unsplash** — free high-quality images
- **Search engines** — filter results by license type

> Always verify the license of any image before using it on your website.

## SVGs — Scalable Vector Graphics

### Raster vs Vector images

| | Raster (PNG, JPG) | Vector (SVG) |
|---|---|---|
| **Based on** | Pixels | Paths and equations |
| **Scales well** | No — becomes pixelated | Yes — perfect at any size |
| **File editable as code** | No | Yes — stored in XML |
| **Colour changeable programmatically** | No | Yes |

---

### What is an SVG

- Stands for **Scalable Vector Graphic**
- Tracks data as **paths, points, lines, and curves** — not pixels
- Scales to **any size without quality loss**
- Stored in **XML** — can be used directly in HTML and edited with code

---

### SVG directly in HTML

```html
<svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="50" r="45" stroke="black" stroke-width="4" fill="yellow" />
  <circle cx="35" cy="40" r="5" fill="black" />
  <circle cx="65" cy="40" r="5" fill="black" />
  <path d="M35 65 Q50 80 65 65" stroke="black" stroke-width="4" fill="transparent" />
</svg>
```

#### Key SVG elements

| Element | Purpose |
|---|---|
| `<svg>` | Container for the whole drawing — sets up the drawing area |
| `<circle>` | Draws a circle — used for faces, eyes, dots, etc. |
| `<path>` | Draws lines and curves — used for complex shapes like smiles or icons |

#### Common attributes

| Attribute | Purpose |
|---|---|
| `width` / `height` | Dimensions of the SVG canvas |
| `viewBox` | Defines the coordinate system for the drawing |
| `fill` | Fill colour of the shape |
| `stroke` | Border/outline colour |
| `stroke-width` | Thickness of the outline |
| `cx` / `cy` | Centre point of a circle |
| `r` | Radius of a circle |

---

### SVG icon examples

```html
<!-- Star -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="gold" xmlns="http://www.w3.org/2000/svg">
  <path d="M12 2L14.9 8.6L22 9.3L17 14.1L18.3 21.2L12 17.8L5.7 21.2L7 14.1L2 9.3L9.1 8.6L12 2Z"/>
</svg>

<!-- Heart -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="crimson" xmlns="http://www.w3.org/2000/svg">
  <path d="M12 21.35L10.55 20.03C5.4 15.36 2 12.28 2 8.5C2 6 4 4 6.5 4C8 4 9.5 4.8 10.5 6.09C11.5 4.8 13 4 14.5 4C17 4 19 6 19 8.5C19 12.28 15.6 15.36 10.45 20.04L12 21.35Z"/>
</svg>

<!-- Checkmark -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="green" xmlns="http://www.w3.org/2000/svg">
  <path d="M20.29 5.71L9 17L3.71 11.71L5.12 10.29L9 14.17L18.88 4.29L20.29 5.71Z"/>
</svg>
```

> To change the colour of any SVG, update the `fill` attribute to any named colour: `red`, `blue`, `green`, etc.

---

### When to use SVGs

- **Icons** — custom bullet points, social media icons, UI icons (e.g. Font Awesome uses SVG)
- **Logos** — scale perfectly at any viewport size
- **Responsive layouts** — adapt to any screen size without quality loss

> Tip: open any `.svg` file in a text editor — you can edit the code directly to change colours, shapes, and sizes.

## Replaced Elements in HTML

### What is a replaced element

- An element whose **content is determined by an external resource**, not by CSS
- CSS can control **position and layout** of the element
- CSS **cannot modify the content** inside the element

---

### Common replaced elements

| Element | What it embeds |
|---|---|
| `<img>` | An external image file |
| `<iframe>` | An external website, video, or map |
| `<video>` | An external video file |
| `<embed>` | An external resource (e.g. PDF, Flash) |

---

### `<img>` — image element

CSS can position or filter the image, but cannot modify the image itself:

```html
<img src="example-img-url" alt="Descriptive text goes here" />
```

---

### `<iframe>` — inline frame element

Embeds an external site, video, or map. CSS can reposition the frame, but cannot style the content inside it.

> If the embedded site has an `<h1>`, your CSS cannot change its size, font, or colour.

#### Embedding a YouTube video

```html
<iframe
  width="400"
  height="200"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Video title"
  allowfullscreen
></iframe>
```

#### Embedding a map

```html
<iframe
  title="Map of Greenwich, London"
  width="300"
  height="200"
  src="https://www.openstreetmap.org/export/embed.html?bbox=..."
></iframe>
```

---

### Conditionally replaced elements

Some elements behave as replaced elements only under **specific circumstances**:

```html
<!-- ✅ replaced element — embeds an image as a clickable input -->
<input type="image" src="example-img-url" alt="Descriptive text" />

<!-- ⚠️ not a replaced element — content is generated by the browser -->
<input type="text" />
<input type="email" />
```

---

### What CSS can and cannot do with replaced elements

| | CSS can | CSS cannot |
|---|---|---|
| `<img>` | Position, resize, apply filters | Modify the image itself |
| `<iframe>` | Position, resize | Style content inside the frame |
| `<video>` | Position, resize | Modify the video content |

## Embedding Videos and Content with `<iframe>`

### What is `<iframe>`

- Stands for **inline frame**
- An inline element used to **embed external HTML content** directly in a page
- Can embed: videos, maps, other web pages, or raw HTML

---

### Key attributes

| Attribute | Purpose |
|---|---|
| `src` | URL of the page or content to embed |
| `srcdoc` | Embed raw HTML directly (instead of a URL) |
| `width` | Width of the iframe in pixels |
| `height` | Height of the iframe in pixels |
| `title` | Describes the iframe content — important for accessibility |
| `allowfullscreen` | Boolean — allows the user to go fullscreen |
| `allow` | Defines an allowlist of features the iframe can use |
| `referrerpolicy` | Controls how much referrer info is sent with requests |

---

### Embedding a YouTube video

```html
<iframe
  width="400"
  height="400"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Learn JavaScript - Full Course for Beginners (YouTube video)"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen
></iframe>
```

> Videos can come from any source — not just YouTube or Vimeo.

---

### The `allow` attribute (allowlist)

Defines what the embedded page is permitted to do. Items are separated by semicolons or spaces.

```html
allow="accelerometer; autoplay; clipboard-write; encrypted-media"
```

| Value | Permits |
|---|---|
| `autoplay` | Automatically play media |
| `clipboard-write` | Write items to the user's clipboard |
| `fullscreen` | Enter fullscreen mode |
| `accelerometer` | Access device motion sensors |

---

### Embedding a map

```html
<iframe
  width="425"
  height="350"
  src="https://www.openstreetmap.org/export/embed.html?bbox=..."
  title="Map of Lagos area, Nigeria"
  style="border: 1px solid black"
></iframe>

<br />
<small>
  <a href="https://www.openstreetmap.org/#map=11/6.4501/3.3210">View Larger Map</a>
</small>
```

---

### Embedding raw HTML with `srcdoc`

Use `srcdoc` instead of `src` to embed HTML directly:

```html
<iframe srcdoc="<p>Hello from inside the iframe!</p>" title="Embedded HTML"></iframe>
```

---

### Best practices

- Always include a `title` attribute — required for **accessibility**
- Use `allowfullscreen` for video embeds
- Keep the `allow` allowlist as **minimal as needed**
- Prefer `srcdoc` over `src` when embedding raw HTML

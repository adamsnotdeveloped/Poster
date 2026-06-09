# Poster Animated Font Weight — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create an HTML page that displays the poster SVG with smooth, continuous oscillation of font weight on the `#lorem` text element.

**Architecture:** Single `index.html` file containing the inline SVG, `@font-face` to load the variable font, and JS using `requestAnimationFrame` to animate `font-variation-settings` on `#lorem`.

**Tech Stack:** HTML5, CSS3 (`@font-face`, variable fonts), vanilla JS (`requestAnimationFrame`)

---

### Task 1: Create index.html with font loading and inline SVG

**Files:**
- Create: `index.html`

This single task creates the complete file. All content is combined here because the SVG must be inline (approach 1 from design).

- [ ] **Step 1: Create `index.html` with document shell, @font-face, and inline SVG**

```html
<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Poster — Animated Font Weight</title>
<style>
  @font-face {
    font-family: 'Acumin Variable Concept';
    src: url('Acumin-Variable-Concept.ttf') format('truetype');
    font-weight: 100 900;
  }

  body {
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background: #fff;
  }

  svg {
    max-width: 100%;
    height: auto;
    display: block;
  }
</style>
</head>
<body>
<!-- full SVG content from poster.svg goes here -->
<script>
// animation logic goes here
</script>
</body>
</html>
```

- [ ] **Step 2: Copy full poster.svg content (all 1667 lines) into the body, replacing the comment**

Copy the SVG from `poster.svg` starting at line 2 (`<svg id="Livello_1" ...>`) through line 1667 (`</svg>`). Remove the XML declaration line from `poster.svg` (it's not needed in HTML5). The SVG element and its children go directly after `<body>`.

Expected result: the SVG renders identically to opening `poster.svg` directly.

- [ ] **Step 3: Add the animation JavaScript**

Replace the `<script>// animation logic goes here</script>` with:

```html
<script>
  const lorem = document.querySelector('#lorem');
  if (!lorem) {
    console.warn('Element #lorem not found');
  } else {
    const PERIOD = 10000; // 10 seconds in ms
    const MIN_WGHT = 100;
    const MAX_WGHT = 900;
    const RANGE = MAX_WGHT - MIN_WGHT;

    function animate(time) {
      const t = time / PERIOD;
      const wght = MIN_WGHT + RANGE * (0.5 + 0.5 * Math.sin(t * 2 * Math.PI));
      lorem.style.fontVariationSettings = "'wght' " + wght;
      requestAnimationFrame(animate);
    }

    requestAnimationFrame(animate);
  }
</script>
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add animated font weight page with inline SVG"
```

## Verification

Open `index.html` in a browser that supports variable fonts (Chrome, Firefox, Safari 17+). The "Lorem Ipsum" text should smoothly oscillate between thin (weight 100) and bold (weight 900), completing a full cycle every 10 seconds.

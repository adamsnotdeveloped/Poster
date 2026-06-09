# Sottotitolo Italic (slnt) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add continuous `slnt` (italic) oscillation from 0 to 12 on the `#sottotitolo` text element, driven by the existing `requestAnimationFrame` loop.

**Architecture:** A single file (`index.html`) already contains the SVG markup, font loading, and animation JS for `#lorem` font-weight. We add `slnt` oscillation to `#sottotitolo` in the same `animate()` function. Since inline `fontVariationSettings` overrides all axes, we must preserve `wght` and `wdth`.

**Tech Stack:** HTML, CSS, vanilla JS, SVG, Acumin Variable Concept (`slnt` axis: 0–12)

---

### Task 1: Add slnt oscillation to the animation loop

**Files:**
- Modify: `index.html:1700-1718` (animation script block)

- [ ] **Step 1: Read the current animation script**

```bash
sed -n '1700,1719p' index.html
```

Expected: see the existing `animate()` function targeting `#lorem` font-weight.

- [ ] **Step 2: Modify the animate function**

Current code (lines 1700-1718):
```html
<script>
  const lorem = document.querySelector('#lorem');
  if (!lorem) {
    console.warn('Element #lorem not found');
  } else {
    const PERIOD = 10000;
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

Replace with:
```html
<script>
  const lorem = document.querySelector('#lorem');
  const sottotitolo = document.querySelector('#sottotitolo');
  if (!lorem || !sottotitolo) {
    console.warn('Required SVG elements not found');
  } else {
    const PERIOD = 10000;
    const MIN_WGHT = 100;
    const MAX_WGHT = 900;
    const RANGE = MAX_WGHT - MIN_WGHT;

    function animate(time) {
      const t = time / PERIOD;
      const wght = MIN_WGHT + RANGE * (0.5 + 0.5 * Math.sin(t * 2 * Math.PI));
      const slant = 6 + 6 * Math.sin(t * 2 * Math.PI);
      lorem.style.fontVariationSettings = "'wght' " + wght;
      sottotitolo.style.fontVariationSettings = "'slnt' " + slant + ", 'wght' 194, 'wdth' 100";
      requestAnimationFrame(animate);
    }

    requestAnimationFrame(animate);
  }
</script>
```

- [ ] **Step 3: Verify the change**

Open `index.html` in a browser. Confirm:
- All letters in `#sottotitolo` ("The irony of design: a text that means absolutely nothing.") smoothly slant from regular (0) to full italic (12) and back
- `#lorem` font-weight still animates (100 → 900 → 100)
- No console errors

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add sottotitolo italic slnt oscillation"
```

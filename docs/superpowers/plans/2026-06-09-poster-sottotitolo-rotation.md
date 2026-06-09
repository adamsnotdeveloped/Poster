# Sottotitolo Rotation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add continuous -10° to +10° angle oscillation to the `#sottotitolo` text element, driven by the existing `requestAnimationFrame` loop.

**Architecture:** A single file (`index.html`) already contains the SVG markup, font loading, and animation JS. We add 2 lines to the existing `animate()` function to compute the angle and update the `transform` attribute on `#sottotitolo`.

**Tech Stack:** HTML, CSS, vanilla JS, SVG

---

### Task 1: Add sottotitolo rotation to the animation loop

**Files:**
- Modify: `index.html:1700-1718` (animation script block)

- [ ] **Step 1: Read the current animation script**

```bash
sed -n '1700,1719p' index.html
```

Expected: see the existing `animate()` function targeting `#lorem`.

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
    const BASE_TRANSFORM = 'translate(72.39 587.63)';

    function animate(time) {
      const t = time / PERIOD;
      const wght = MIN_WGHT + RANGE * (0.5 + 0.5 * Math.sin(t * 2 * Math.PI));
      const angle = 10 * Math.sin(t * 2 * Math.PI);
      lorem.style.fontVariationSettings = "'wght' " + wght;
      sottotitolo.setAttribute('transform', BASE_TRANSFORM + ' rotate(' + angle + ')');
      requestAnimationFrame(animate);
    }

    requestAnimationFrame(animate);
  }
</script>
```

- [ ] **Step 3: Verify the change**

Open `index.html` in a browser. Confirm:
- `#sottotitolo` text ("The irony of design: a text that means absolutely nothing.") oscillates smoothly between -10° and +10°
- `#lorem` font-weight still animates (100 → 900 → 100)
- No console errors

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add sottotitolo rotation oscillation"
```

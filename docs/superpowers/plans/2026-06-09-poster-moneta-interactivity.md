# Moneta Illustration Interactivity Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) for syntax checking.

**Goal:** Add SPACE key random color change and mouse hover parallax rotation to the `#moneta` SVG illustration.

**Architecture:** Add event listeners in the existing `<script>` block. Color: select all `.cls-4` paths inside `#moneta` and set `fill`. Rotation: compute angle from mouse position relative to element center, apply `transform`.

**Tech Stack:** HTML, vanilla JS, SVG

---

### Task 1: Add SPACE key color change

**Files:**
- Modify: `index.html` (script block, lines 1700+)

- [ ] **Step 1: Read current script block**

```bash
sed -n '1700,1740p' index.html
```

- [ ] **Step 2: Add SPACE listener**

After the `requestAnimationFrame(animate)` call, add:

```js
    const monetaPaths = document.querySelectorAll('#moneta .cls-4');
    document.addEventListener('keydown', function(e) {
      if (e.key === ' ') {
        e.preventDefault();
        const color = '#' + Math.floor(Math.random() * 16777215).toString(16).padStart(6, '0');
        for (const p of monetaPaths) {
          p.style.fill = color;
        }
      }
    });
```

- [ ] **Step 3: Verify**

Open `index.html`. Click on the page to focus, press SPACE. The moneta paths should change to a random color each press. No console errors.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add SPACE key random color change to moneta"
```

### Task 2: Add hover parallax rotation

**Files:**
- Modify: `index.html` (script block, same location)

- [ ] **Step 1: Read current script block**

```bash
sed -n '1700,1740p' index.html
```

- [ ] **Step 2: Add hover rotation listener**

After the SPACE listener, add:

```js
    const moneta = document.querySelector('#moneta');
    moneta.style.transition = 'transform 0.3s ease';
    moneta.addEventListener('mousemove', function(e) {
      const rect = moneta.getBoundingClientRect();
      const cx = rect.left + rect.width / 2;
      const cy = rect.top + rect.height / 2;
      const dx = (e.clientX - cx) / rect.width;
      const dy = (e.clientY - cy) / rect.height;
      const angle = dx * -10 + dy * 5;
      moneta.style.transform = 'rotate(' + angle + 'deg)';
    });
    moneta.addEventListener('mouseleave', function() {
      moneta.style.transform = 'rotate(0deg)';
    });
```

- [ ] **Step 3: Verify**

Open `index.html`. Hover over the moneta illustration — it should tilt following the mouse. Move away — it smoothly returns to 0. SPACE still changes colors. No console errors.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add mouse hover parallax rotation to moneta"
```

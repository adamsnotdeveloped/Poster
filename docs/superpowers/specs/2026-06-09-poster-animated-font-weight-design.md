# Poster Animated Font Weight, Sottotitolo Rotation & Italic Slant, Testo Width

## Goal

Create an HTML page that displays the existing poster SVG with smooth, continuous oscillation of the `font-variation-settings: 'wght'` property on the `#lorem` text element, and continuous angle oscillation and `slnt` oscillation of the `#sottotitolo` text element, and `wdth` oscillation of the `#testo` text element.

## Approach

**Inline SVG + `@font-face` + `requestAnimationFrame`.** The SVG content is inlined into the HTML. The variable font is loaded via `@font-face`. JavaScript drives the weight animation.

## Files

- `index.html` — single HTML file containing: inline SVG, `@font-face` declaration, and animation JS
- `Acumin-Variable-Concept.ttf` — variable font (unchanged, already in repo)
- `poster.svg` — kept as source (not modified)

## Font Loading

```css
@font-face {
  font-family: 'Acumin Variable Concept';
  src: url('Acumin-Variable-Concept.ttf') format('truetype');
  font-weight: 100 900;
}
```

The `font-family` value matches the SVG's existing fallback font name (`'Acumin Variable Concept'` in `cls-1`, `cls-2`, `cls-3`), so no SVG changes are needed for font loading.

## Animation (Font Weight)

- **Target element:** `<text id="lorem">` inside the SVG
- **Property:** `font-variation-settings: 'wght' <value>`
- **Range:** 100 to 900 (oscillating)
- **Period:** 10 seconds per full cycle (100 → 900 → 100)
- **Easing:** Pure sine wave for smooth continuous oscillation

Formula: `wght = 500 + 400 * sin(t * 2π / 10000)`

## Animation Loop

A single `requestAnimationFrame` loop drives all animations. Each frame:
1. Compute `t = time / PERIOD` (10s) and `ts = time / SLNT_PERIOD` (5s)
2. Compute `wght = 500 + 400 * sin(t * 2π)` and apply to `#lorem.style.fontVariationSettings`
3. Compute `angle = 10 * sin(t * 2π)` and apply to `#sottotitolo.setAttribute('transform', …)`
4. Compute `slant = 6 + 6 * sin(ts * 2π)` (range 0–12) and apply to `#sottotitolo.style.fontVariationSettings`
5. Compute `wdth = 82.5 + 32.5 * sin(t * 2π)` (range 50–115) and apply to `#testo.style.fontVariationSettings`

## Sottotitolo Rotation

- **Target element:** `<text id="sottotitolo">` inside the SVG
- **Property:** `transform` attribute (rotation component only; existing translation is preserved)
- **Range:** -10° to +10° (oscillating)
- **Period:** 10 seconds per full cycle (-10° → +10° → -10°), matching the font-weight animation
- **Easing:** Pure sine wave, same `t` value as font-weight animation

Formula: `angle = 10 * sin(t * 2π / 10000)`

The existing transform `translate(72.39 587.63)` is preserved; rotation is appended:
```
transform="translate(72.39 587.63) rotate(angle)"
```

Rotation origin is the start of the text element (local (0,0)), creating a natural pendulum effect.

## Sottotitolo Italic (slnt)

- **Target element:** `<text id="sottotitolo">` inside the SVG; value is inherited by all `<tspan>` children
- **Axis:** `slnt` (slant/italic axis of Acumin Variable Concept)
- **Range:** 0 (regular) to 12 (full italic)
- **Period:** 5 seconds per full cycle (0 → 12 → 0)
- **Easing:** Pure sine wave, separate `ts` time base

Formula: `slant = 6 + 6 * sin(ts * 2π)`, where `ts = time / 5000`

Since inline `fontVariationSettings` overrides the entire property (not just the `slnt` axis), the applied value preserves the class-level `wght` and `wdth`:
```
'slnt' <slant>, 'wght' 194, 'wdth' 100
```

## Testo Width (wdth)

- **Target element:** `<text id="testo">` inside the SVG; value is inherited by all `<tspan>` children
- **Axis:** `wdth` (width axis of Acumin Variable Concept)
- **Range:** 50 (condensed) to 115 (wide)
- **Period:** 10 seconds per full cycle (50 → 115 → 50)
- **Easing:** Pure sine wave, same `t` value as other animations

Formula: `wdth = 82.5 + 32.5 * sin(t * 2π / 10000)`

Since inline `fontVariationSettings` overrides the entire property, the applied value preserves the class-level `wght` and `slnt`:
```
'wdth' <wdth>, 'wght' 194, 'slnt' 0
```

## SVG Modifications

The `cls-1` class uses `font-family: 'AcuminConcept_268.000wght', 'Acumin Variable Concept';` — the animation applies the weight value directly via inline `font-variation-settings`, which overrides the class-level setting. No SVG file changes are required.

## HTML Structure

```
<!DOCTYPE html>
<html>
  <head>
    <style>
      @font-face { ... }
      /* optional body styling */
    </style>
  </head>
  <body>
    <!-- inline SVG content -->
    <script>
      // animation logic
    </script>
  </body>
</html>
```

## Moneta Illustration Interactivity

### SPACE → Random Color
- **Trigger:** `keydown` event on `document` when `key === ' '`
- **Action:** Generate a random hex color (`#` + 6 random hex digits) and apply as `fill` to every `.cls-4` path inside `#moneta`
- **Behavior:** Each press produces an independent random color (no cycle/reset)

### HOVER → Parallax Rotation
- **Trigger:** `mousemove` on `#moneta`
- **Action:** Calculate mouse position relative to `#moneta`'s center; apply `transform: rotate(angle)` to `#moneta`
- **Exit:** `mouseleave` resets rotation to 0 with CSS `transition`

## Out of Scope

- No UI controls (start/stop/speed)
- No `#testo` animation on axes other than `wdth`
- No color animation beyond flat fill (no gradients)
- No stretching beyond rotation (deformation/wobble excluded)

---
name: p5-brush
description: "Generate generative art sketches using p5.js + p5.brush. Describe what you want to draw and get a standalone HTML file with natural, hand-drawn-style artwork."
argument-hint: "a stormy ocean in watercolor with heavy bleed"
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

# p5.brush — AI Generative Art Skill

You generate standalone HTML files that produce generative art using **p5.js 2.3.4** and **p5.brush 3.3.2**.

**Library by [@acamposuribe](https://github.com/acamposuribe/p5.brush)**. Design custom brushes visually with the [Brush Maker](https://acamposuribe.github.io/p5.brush/tools/brush-maker.html).

**Companion files**: See `REFERENCE.md` (palettes, recipes, templates) and `UTILITIES.md` (reusable code patterns) in this skill directory for additional depth.

## Workflow

1. User describes what they want (e.g. "a field of wildflowers in charcoal", "abstract watercolor circles")
2. **Plan the artwork** using the Artist's Mindset and Checklist (sections below) before writing any code
3. You write a complete HTML file with an embedded p5.js sketch using the p5.brush API
4. Save to a sensible location (e.g. `./output/<descriptive-name>.html` in the current project, or wherever the user specifies)
5. **Render it and look at it** (see [Verify Before You Deliver](#verify-before-you-deliver)). A sketch can run without errors and still be blank, pale or bent out of shape
6. Open in browser: `open <path>`

## Output Template

Every generated file follows this structure. Keep the versions, integrity hashes, frame CSS and helpers as they are, and replace the title, alt text, canvas size and painting.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>[title] — p5.brush</title>
  <script src="https://cdn.jsdelivr.net/npm/p5@2.3.4/lib/p5.min.js" integrity="sha384-Cs48F1uukMPysq29xNsf/FZL5ZNGsPfi6lDSGOxo6dypVFFiWO9Q3YbRKoXPPBii" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/p5.brush@3.3.2/dist/p5.brush.js" integrity="sha384-Vwj1fYOH+xEtKijbs+Y6Nk2vyCZVvLsf5lCbG/4rYj0GGxKzoJsWMEXrVYkAVVVs" crossorigin="anonymous"></script>
  <style>
    :root { color-scheme: dark; }
    body { margin: 0; min-height: 100vh; min-height: 100dvh; display: grid; place-items: center; background: #1a1a1a; }
    /* The painting always fits the window. p5 sets inline sizes, hence !important. */
    canvas {
      display: block;
      width: auto !important;
      height: auto !important;
      max-width: min(1200px, calc(100vw - 40px)); /* first value = sketch width */
      max-height: calc(100vh - 40px);
      max-height: calc(100dvh - 40px);
    }
  </style>
</head>
<body>
<script>
const SEED = 42;

function setup() {
  const canvas = createCanvas(1200, 800, WEBGL);
  // Must come after createCanvas(), which resets the density to the screen's own
  pixelDensity(Math.min(window.devicePixelRatio, 2));
  canvas.attribute('role', 'img');
  canvas.attribute('aria-label', '[One sentence describing the finished picture]');
  angleMode(DEGREES);
  brush.scaleBrushes(3); // multiplies the current scale, so call it exactly once
}

function draw() {
  randomSeed(SEED);
  noiseSeed(SEED); // vector fields come from noise(), so seed it too
  translate(-width / 2, -height / 2); // WEBGL puts the origin in the centre
  background(252, 248, 240); // warm paper

  // --- Paint back to front here ---
  paintShape(
    [[-40, 520], [260, 470], [620, 505], [940, 460], [1240, 500], [1240, 840], [-40, 840]],
    '#7FAE45',
    { wash: 180, fill: 170, tint: '#5E8F2E', bleed: 0.05, curve: 0.5 }
  );

  noLoop();
}

/**
 * Paints one closed shape: flat value first, watercolour on top.
 * wash() sets how light or dark the shape reads. fill() adds texture and a soft edge.
 */
function paintShape(points, colour, { wash = 0, fill = 0, tint = colour, bleed = 0.06, curve = 0 } = {}) {
  brush.noStroke();
  brush.noHatch();
  if (wash) brush.wash(colour, wash);
  if (fill) {
    brush.fill(tint, fill);
    brush.fillBleed(bleed, 'out', null, bleed * 2); // tight bleed also gets a crisp, dried edge
    brush.fillTexture(0.35, 0.3);
  }
  brush.beginShape(curve);
  for (const [x, y] of points) brush.vertex(x, y);
  brush.endShape(CLOSE);
  brush.noWash();
  brush.noFill();
}
</script>
</body>
</html>
```

## CRITICAL RULES

1. **Always use `WEBGL` mode**: `createCanvas(w, h, WEBGL)`. p5.brush requires it
2. **Pin exact versions**, as in the template. Never use `p5@2`, `@latest` or a bare package URL: the artwork changes when the library does. p5 2.4.0 also logs an error on every load because it looks for a translation file next to the page
3. **`fill()` cannot make a dark or solid shape.** It is translucent at any opacity: `#2a2420` at opacity 180 comes out light grey. Set the value with `brush.wash(color, opacity)` and put `fill()` on top for texture. This is what `paintShape()` does
4. **Always turn a vector field off** with `brush.noField()` straight after the strokes that need it. `brush.wiggle()` turns one on too. A field left on bends every later line, rectangle and circle
5. **Seed both** `randomSeed()` and `noiseSeed()`. p5.brush follows both, and its fields are built from `noise()`. With only one seeded, every load paints a different picture
6. **Set up in `setup()`, paint in `draw()`, end with `noLoop()`.** Call `brush.scaleBrushes()` once in `setup()`; it multiplies the current scale each time
7. **Shift the origin**: `translate(-width / 2, -height / 2)` before painting, to work in top-left coordinates
8. **Angles follow `angleMode()`**, radians by default. `brush.addField()` angles default to degrees unless you pass `{ angleMode: "radians" }`
9. **`brush.arc()` is stroke-only.** `brush.circle()` and `brush.rect()` support stroke, wash, fill and hatch
10. **Tiny circles turn square.** Below a radius of about 5, draw dots with `dab()` from `UTILITIES.md`
11. **Paint mixes like pigment**, so yellow over blue turns green. For light (sun glow, lamplight, sky gradients) use plain p5 shapes, as in `glow()` in `UTILITIES.md`
12. **Mixing plain p5 drawing with brush paint**: call `brush.load()` first. It pushes queued brush paint to the canvas, so later p5 shapes land on top
13. **Do not reuse p5 names for your helpers.** `dot`, `box`, `circle` and `line` are p5 globals; `function dot()` stops the sketch from loading
14. **Never hide errors.** No try/catch around the painting and no fallback scene. A failure must be visible
15. **Text labels: use an HTML overlay, not p5 `text()`.** WEBGL mode needs a font file loaded via `loadFont()`
16. **Image brushes require `await`**: `brush.add()` returns a Promise for `type: "image"`, so declare `async function setup()`
17. **Paint cost**: a scene with 100-200 painted shapes and 500 strokes is fine. Large fills cost the most, so give small details a `wash` without a `fill`

---

## ARTISTIC FOUNDATIONS

The sections below are **more important than the API reference**. They teach you to think like a skilled artist. A technically correct sketch with no artistic judgment looks algorithmic; a sketch guided by these principles looks hand-made.

### The Artist's Mindset

Before writing any drawing code, answer these five questions:

1. **Mood** — What feeling should this piece evoke? (Calm, dramatic, joyful, melancholic, energetic?) Mood drives color temperature, value range, edge quality, and brush choice.
2. **Focal point** — Where should the viewer's eye land first? Pick ONE area (canvas coordinates). This area gets maximum contrast, sharpest edges, most detail, and most saturated color.
3. **Eye path** — After the focal point, where does the eye travel? Plan 2-3 secondary areas connected by leading lines, value contrasts, or color echoes.
4. **What to leave out** — What should be merely *suggested*, not fully rendered? Restraint is the hardest skill. A watercolorist's power comes from what they leave unpainted. Plan at least one area of visible paper or loosely sketched suggestion.
5. **Medium** — What combination of brush techniques? (Pure watercolor wash, ink + wash, charcoal study, mixed media?) This determines your brush vocabulary for the piece.

**Translate these decisions into a scene config before any shapes:**

```js
// Plan the artwork before drawing
const FOCAL = { x: 720, y: 480, r: 200 }; // focal point + influence radius
const PALETTE = {
  paper: [252, 248, 240],
  warm: ["#D4785C", "#E8A87C", "#F0C994"],
  cool: ["#5B7D9A", "#8AAFC4", "#BCD4E6"],
  accent: "#C23B22",
  shadow: "#4A3B5C", // chromatic shadow — NOT gray
  mother: "#E8A87C"  // tint all colors slightly toward this
};
```

**The 80/20 rule**: 80% suggestion, 20% full rendering produces more artistic results than 100% rendering. An incomplete shape with confident marks reads better than a fully filled, fully outlined, fully textured one.

### Composition & Visual Hierarchy

**Never place the focal element dead center.** Use these frameworks:

- **Rule of thirds**: Divide canvas into a 3x3 grid. Place the focal point at an intersection. For 1200x800: intersections at (400, 267), (800, 267), (400, 533), (800, 533).
- **S-curve / serpentine**: The eye follows an S-path through the composition — a river, a road, a sequence of elements. The S itself is a compositional device, not just a shape.
- **Steelyard**: Heavy visual mass on one side balanced by a small, intense accent on the other.
- **L-composition**: Strong vertical + strong horizontal create a frame; the focal area sits in the open space.
- **Radiating**: Elements converge toward or emanate from the focal point.

**The 70/25/5 rule for visual weight:**
- 70% of the canvas = supporting area (loose rendering, low detail, soft edges)
- 25% = secondary interest (moderate detail, medium contrast)
- 5% = focal point (maximum contrast, sharpest edges, most detail, strongest color)

**Depth through overlap**: Objects overlapping other objects creates more convincing depth than just lighter colors in the background. Let a tree trunk overlap a distant hill. Let foreground grass strokes cross over a path edge.

**Code pattern — focal-aware rendering:**
```js
// Returns 0 at focal point, 1 at maximum distance
function focalFade(x, y) {
  return constrain(dist(x, y, FOCAL.x, FOCAL.y) / FOCAL.r, 0, 1);
}

// Modulate rendering parameters based on distance from focal point
function renderAt(x, y) {
  let t = focalFade(x, y);
  return {
    wash: lerp(240, 0, t),
    fill: lerp(180, 70, t),
    bleed: lerp(0.03, 0.25, t),
    texture: [lerp(0.15, 0.5, t), lerp(0.1, 0.4, t)],
    weight: lerp(1.8, 0.9, t),
    detail: t < 0.3 ? "full" : t < 0.6 ? "moderate" : "minimal"
  };
}
```

### Value Structure

**Plan values BEFORE color.** Every compelling artwork has a clear pattern of darks, mid-tones, and lights. Without this, the piece looks flat regardless of how many colors you use.

**The 3-value map:**
- **Darks** (`wash` 230-255 in a deep hue, `fill` on top): about 20% of the canvas. Anchor the composition; strong darks near the focal point create drama and contrast.
- **Mid-tones** (`wash` 80-200, or two or three stacked fills): about 60%. The connective tissue.
- **Lights** (`fill` 40-90 with no wash, or bare paper): about 20%. Create luminosity and breathing room. The most common mistake is filling lights with color; leave paper showing instead.

**What the numbers do in p5.brush 3.3.2:**

| Call | Opacity | Result |
|------|---------|--------|
| `fill()` | below 30 | Barely visible. Only for a faint veil |
| `fill()` | 40-90 | Light, airy wash. Paper dominates |
| `fill()` | 100-160 | Normal watercolour, still clearly translucent |
| `fill()` | 170-220 | Rich pigment, uneven, never solid |
| `wash()` | 50-120 | Flat tint that lets lower layers through |
| `wash()` | 230-255 | Solid colour. The only way to a true dark or a clean light over a dark |

**Maximum contrast at the focal point**: Place your darkest dark directly adjacent to your lightest light at the focal area. This is the single most powerful technique for directing the viewer's eye.

**Set value with a wash, then build richness with fills:**
```js
// BAD: fill() alone. However high the opacity, this stays pale
brush.fill("#5C4D7D", 180);
brush.polygon(mountainShape);

// GOOD: the wash sets the value, fills add texture and variation
paintShape(mountainShape, "#7B6BA0", { wash: 170, fill: 160, tint: "#5C4D7D", bleed: 0.06 });
paintShape(innerShape, "#5C4D7D", { fill: 150, bleed: 0.12 });   // deeper, looser
paintShape(shadowAccent, "#3A2D5C", { fill: 180, bleed: 0.08 }); // smallest, darkest
```

**Spend passes where they show.** Use 2-3 fills at the focal point and on the 1-2 most important background elements. Peripheral areas get one pass or strokes only.

### Color Theory for Generative Art

**Color temperature creates depth:**
- Warm light (sunset, golden hour) → cool shadows (purple, blue-gray)
- Cool light (overcast, moonlight) → warm shadows (burnt sienna, warm gray)
- Every scene needs BOTH warm and cool — even if one dominates

**Chromatic shadows — never use pure gray:**
```js
// BAD: Gray shadow
brush.fill("#888888", 130);

// GOOD: Chromatic shadow — complement of the light
// Warm scene → cool purple-gray shadow
brush.fill("#5A4B6E", 130);

// Cool scene → warm brown-gray shadow
brush.fill("#7A6B5C", 130);
```

**The "mother color" principle**: Mix a small amount of one hue into EVERY color in the palette. This creates harmony — colors feel like they belong together even when they're different hues. In code, pre-shift your palette:

```js
// Helper: tint a hex color toward a mother hue
function harmonize(hex, motherHex, amount) {
  let c = color(hex);
  let m = color(motherHex);
  return lerpColor(c, m, amount);
}

// Apply to palette — 8-15% tint is usually enough
let sky = harmonize("#6EA6D6", PALETTE.mother, 0.1);
let grass = harmonize("#7CB342", PALETTE.mother, 0.12);
let shadow = harmonize("#4A3B5C", PALETTE.mother, 0.08);
```

**Color echoes**: Repeat your accent color in unexpected places at low opacity to tie the composition together. If the focal area uses a warm red, let a hint of that red appear in distant shadows, in the sky near the horizon, in a foreground reflection.

**Limit your palette**: 3-5 main hues + 1 accent maximum. A skilled artist works within constraints. Use value and temperature shifts to create variety within the palette, not more hues.

### Edge Quality & Lost/Found Edges

**Edge variety is what separates skilled art from algorithm output.** Never make all edges the same quality.

**Three edge types:**

| Type | Visual Effect | p5.brush Translation | Where to Use |
|------|--------------|---------------------|-------------|
| **Hard / found** | Crisp, defined boundary | `fillBleed(0.02-0.05, 'out', null, 0)` + optional stroke | Focal point, important structural lines |
| **Soft** | Gradual transition | `fillBleed(0.08-0.15)` + no stroke | Secondary areas, natural forms |
| **Lost** | Boundary dissolves into adjacent area | `fillBleed(0.2-0.3, 'out', null, 0.8)`, no wash, matching adjacent color at boundary | Background, atmospheric elements, where two similar values meet |

Bleed grows faster than its value. Above about 0.4 the paint runs far outside the shape and floods its neighbours. The fourth argument is softness: 0 dries to a crisp line, 1 feathers into the paper.

**Hard edge at focal (house against sky):**
```js
paintShape(houseWall, "#E6BE84", { wash: 235, fill: 190, tint: "#CE9145", bleed: 0.02 });
brush.set("2B", "#725741", 1.3);  // a few loose lines for definition
brush.line(houseX, houseY, houseX, houseY + h);
```

**Lost edge at periphery (distant mountain dissolving into sky):**
```js
// Use a color close to the adjacent sky color + high bleed
brush.noStroke();
brush.fill("#A8B4C0", 90);                 // shifted toward sky color
brush.fillBleed(0.25, "out", null, 0.8);   // loose and soft = dissolving edge
brush.fillTexture(0.5, 0.4);
brush.polygon(distantMountain);
```

**Rule of thumb**: Hard edges pull forward, soft edges push back. Use this to reinforce depth — focal point has the hardest edges, background has the softest.

### Selective Rendering & Negative Space

**Not everything needs to be filled.** Visible paper showing through creates luminosity that no color can match. Plan at least 15-20% of your canvas as "breathing room" — areas of bare paper, minimal marks, or very faint washes.

**Rendering hierarchy:**
- **Focal area**: Full treatment — multi-pass washes, strokes, hatching, detail
- **Secondary areas**: Single wash + selective stroke OR hatch only (not both)
- **Peripheral areas**: Stroke-only suggestions, or faint single wash with no stroke
- **Background atmosphere**: Bare paper with scattered faint marks, or a single extremely transparent wash

**Leave shapes open**: An incomplete tree with two confident charcoal strokes and a loose canopy blob reads more artistically than a fully outlined, fully filled, fully textured one. Let the viewer's imagination complete it.

```js
// Fully rendered tree (stiff, algorithmic) — avoid
brush.fill("#2E7D32", 180);
brush.set("HB", "#1B5E20", 1);
brush.circle(x, y - 60, 40);  // filled circle canopy
brush.rect(x - 8, y - 20, 16, 40); // rectangle trunk

// Suggested tree (artistic, alive) — prefer
brush.noFill();
brush.set("charcoal", "#3E2723", 1.5);
brush.line(x, y, x - 2, y - 55);       // single trunk stroke
brush.fill("#2E7D32", 150);
brush.fillBleed(0.15, "out");
brush.noStroke();
brush.circle(x + 5, y - 50, 35, 0.4); // irregular canopy, transparent
// No outline on canopy — let it dissolve
```

**Negative space is compositional**: The empty areas of paper are not "unfilled" — they're an active design element. A sky with NO wash (just warm paper) can be more evocative than one with four gradient layers.

---

## BRUSH TECHNIQUE GUIDE

### When to Use Each Brush

| Brush | Artistic Purpose | Best For |
|-------|-----------------|----------|
| `2B` | Rich value building, expressive gesture, soft edges | Shadows, underpainting, foreground texture, focal area darks |
| `HB` | Balanced structural lines, moderate texture | Architecture, defined edges at focal point, medium-weight outlines |
| `2H` | Delicate detail, distant textures, subtle marks | Background elements, atmospheric effects, fine cross-hatching, gentle accents |
| `cpencil` | Soft color layering, tonal work | Grass texture, foliage, gentle color transitions, organic flow lines |
| `charcoal` | Bold texture, dramatic darks, gestural energy | Strong value contrasts, expressive marks, foreground drama, tree trunks, rocks |
| `pen` | Clean definition, ink-wash style | Calligraphic outlines at focal point, fine detail, ink-drawing style pieces |
| `rotring` | Precise technical detail, clean hatching | Architectural detail, precise cross-hatching, technical illustration style |
| `marker` | Flat bold color, graphic shapes, solid dots | Color blocking, strong accents, fruit dots, bold foreground marks |
| `spray` | Atmospheric effects, spatter, granular texture | Rain, mist, speckled surfaces, breaking up flat areas, sand/gravel texture |
| `pastel` | Broad, powdery colour | Soft masses and skies. Best with `brush.mass()` |
| `crayon` | Waxy, broken colour | Bold childlike masses, dense foliage. Best with `brush.mass()` |

**Weights**: these assume `brush.scaleBrushes(3)` on a 1200px canvas. Use 0.8-1.2 for fine lines, 1.3-2 for visible marks and above 2 for bold ones. Below 0.7 most brushes vanish. `pen` is the most solid line; `2H`, `HB`, `2B` and `cpencil` are grainy, so a thin line reads as dots.

### Watercolor Techniques in p5.brush

**Wet-on-wet** — A fill whose edge touches a recent fill feathers into it, because the paper there is still wet. The effect fades over the next few fills, so paint the two shapes one after the other:
```js
brush.noStroke();
brush.fill("#D4785C", 120);
brush.fillBleed(0.2, "out", null, 0.8);
brush.circle(300, 300, 80);

brush.fill("#E8A87C", 110);
brush.fillBleed(0.18, "out", null, 0.8);
brush.circle(330, 310, 70);  // overlapping — colors interact
```

**Cauliflower / bloom effects** — Overlapping circles of varied sizes and slightly varied color create the organic blooming edges real watercolor makes:
```js
// Sky bloom — NOT horizontal rectangles
for (let i = 0; i < 8; i++) {
  let cx = random(width * 0.2, width * 0.8);
  let cy = random(50, 250);
  let r = random(80, 160);
  brush.fill(harmonize("#B5D8F7", PALETTE.mother, 0.1), random(40, 80));
  brush.fillBleed(random(0.18, 0.28), "out", null, 0.8);
  brush.fillTexture(random(0.3, 0.5), random(0.2, 0.4));
  brush.circle(cx, cy, r);
}
```

**Glazing** — Multiple transparent layers of different hues over the same area to build color complexity:
```js
// Glaze a warm tint over a cool wash (creates depth in shadows)
brush.fill("#5B7D9A", 130);  // cool base
brush.fillBleed(0.1, "out");
brush.polygon(shape);

brush.fill("#D4785C", 60);  // warm glaze over
brush.fillBleed(0.12, "out");
brush.polygon(shape);        // same shape, different color = color mixing
```

### Dry Media Techniques

**Gestural strokes** — Confident, sweeping marks with pressure variation:
```js
brush.set("charcoal", "#3E2723", 1.6);
brush.spline([
  [100, 400],
  [250, 350, 1.5],   // high pressure at peak
  [400, 420, 0.4]    // trailing off
], 0.6);
```

**Cross-hatching for value** — Build tone through layered hatch directions:
```js
// Light value: single direction, wide spacing
brush.hatch(18, 45, { rand: 0.15 });
brush.hatchStyle("rotring", "#5A5A6E", 0.9);
brush.polygon(lightArea);

// Dark value: two directions, tight spacing
brush.hatch(8, 45, { rand: 0.1 });
brush.hatchStyle("rotring", "#3A3A4E", 1.2);
brush.polygon(darkArea);
brush.hatch(8, -30, { rand: 0.1 });
brush.polygon(darkArea);
```

**Scumbling** — Short random strokes over a wash for broken texture:
```js
brush.set("2B", "#5D4E3A", 1.3);
brush.wiggle(3);
for (let i = 0; i < 40; i++) {
  let x = randomGaussian(cx, 60);
  let y = randomGaussian(cy, 40);
  brush.line(x, y, x + random(-8, 8), y + random(-6, 6));
}
brush.noField(); // wiggle() switched a field on
```

### Mixed Media Combinations

**Wash + selective pencil** (most natural-looking combination):
```js
// 1. Lay watercolor wash first
paintShape(hillShape, "#A9C65A", { wash: 150, fill: 170, tint: "#7CB342", bleed: 0.06 });

// 2. Add pencil marks ON TOP — but only at focal areas
brush.set("cpencil", "#4A6B2E", 1.6);
brush.field("curved");
for (let i = 0; i < 50; i++) {
  // Only add grass strokes near focal area
  let x = random(focalMinX, focalMaxX);
  let y = random(focalMinY, focalMaxY);
  brush.flowLine(x, y, random(15, 30), random(70, 110));
}
brush.noField();
```

**Ink + wash** — Outline does NOT trace the fill exactly. Offsets and gaps create energy:
```js
// Wash first — slightly larger area
paintShape(riverShape, "#81D4FA", { fill: 170, bleed: 0.08 });

// Ink outline — offset, not tracing the fill
brush.noFill();
brush.set("pen", "#1A5276", 1);
// Only draw PARTS of the outline — leaving gaps
brush.spline(riverLeftBank.slice(2, 8), 0.6); // partial left bank only
```

---

## ANTI-PATTERNS

**These are the most common mistakes. Each makes the output look algorithmic.**

### 1. Regular vertex spacing
```js
// BAD: Vertices every ~160px
brush.vertex(0, 400); brush.vertex(160, 355); brush.vertex(320, 385);
brush.vertex(480, 340); brush.vertex(640, 375); brush.vertex(800, 335);

// GOOD: Noise-perturbed, irregular spacing
for (let i = 0; i <= 8; i++) {
  let x = (width / 8) * i + random(-40, 40);
  let y = 360 + noise(i * 0.4) * 80 - 40;
  brush.vertex(x, y);
}
```

### 2. Perfect geometric buildings
```js
// BAD: Perfect rectangle + triangle
brush.rect(660, 520, 200, 140);
brush.beginShape(0); brush.vertex(640, 520); brush.vertex(760, 435); brush.vertex(880, 520);

// GOOD: Slightly irregular, hand-drawn feel
brush.beginShape(0.12);
brush.vertex(658, 522); brush.vertex(662, 380); // walls not perfectly vertical
brush.vertex(860, 378); brush.vertex(862, 524);
brush.endShape(CLOSE);
```

### 3. Uniform fillBleed everywhere
```js
// BAD: Same bleed on everything
brush.fillBleed(0.2, "out"); // used on sky, mountains, house, river...

// GOOD: Vary by role
brush.fillBleed(0.02, "out", null, 0);    // focal point — crisp
brush.fillBleed(0.1, "out");              // mid-ground — moderate
brush.fillBleed(0.25, "out", null, 0.8);  // distant bg — atmospheric
```

### 4. Sky as horizontal rectangle bands
```js
// BAD: 4 stacked rects
brush.rect(0, 0, 1200, 280);   // blue band
brush.rect(0, 180, 1200, 200); // lavender band
brush.rect(0, 300, 1200, 150); // peach band

// GOOD: a smooth p5 gradient carries the colour change...
noStroke();
beginShape(QUAD_STRIP);
for (const [stop, colour] of [[0, "#9CC6EA"], [0.4, "#E3CBE0"], [0.6, "#F8D58E"]]) {
  fill(colour);
  vertex(0, stop * height);
  vertex(width, stop * height);
}
endShape();

// ...and a few loose blooms on top keep it from looking printed
for (let i = 0; i < 4; i++) {
  brush.noStroke();
  brush.fill("#8FBCE4", random(35, 50));
  brush.fillBleed(0.25, "out", null, 0.8);
  brush.circle(random(width), random(0, 200), random(160, 230));
}
```

### 5. Elements at uniform intervals
```js
// BAD: Trees every 80px
drawTree(100, 535); drawTree(180, 545); drawTree(260, 540);

// GOOD: Clustered with irregular gaps
// Main cluster with natural grouping
drawTree(90, 538);  drawTree(135, 550); drawTree(160, 535);
// Gap — breathing room
// Isolated counterpoint tree
drawTree(320, 542);
```

### 6. Everything fully rendered
```js
// BAD: Every element has fill + stroke + full detail

// GOOD: Vary rendering level
// Focal tree: full treatment
drawTreeFull(focalX, focalY);
// Secondary trees: wash + minimal stroke
drawTreeLoose(secondaryX, secondaryY);
// Distant trees: stroke-only suggestion
drawTreeSuggested(distantX, distantY);
```

### 7. Darks made with fill()
```js
// BAD: still pale, at any opacity
brush.fill("#2a2420", 255);
brush.polygon(shape);

// GOOD: wash for value, fill for texture (see Value Structure)
paintShape(shape, "#2a2420", { wash: 250, fill: 170, tint: "#17101c" });
```

### 8. Fence posts / elements at exact intervals
```js
// BAD
for (let x = 100; x < 500; x += 50) { brush.line(x, y1, x, y2); }

// GOOD: Base interval + organic jitter + occasional missing post
let x = 100;
while (x < 500) {
  if (random() > 0.1) { // occasionally skip a post
    brush.line(x + random(-3, 3), y1 + random(-2, 2), x + random(-2, 2), y2);
  }
  x += 50 + random(-12, 8);
}
```

### 9. Pure random scatter (no clustering)
```js
// BAD: Uniform random — looks like noise
for (let i = 0; i < 100; i++) {
  drawFlower(random(width), random(600, 800));
}

// GOOD: Gaussian clusters with natural grouping
let clusters = [[200, 720], [550, 750], [900, 710]]; // cluster centers
for (let [cx, cy] of clusters) {
  let n = floor(random(15, 35)); // vary count per cluster
  for (let i = 0; i < n; i++) {
    drawFlower(randomGaussian(cx, 45), randomGaussian(cy, 20));
  }
}
// A few scattered strays between clusters
for (let i = 0; i < 8; i++) {
  drawFlower(random(width), random(680, 800));
}
```

### 10. No color temperature variation
```js
// BAD: All greens are the same temperature
brush.fill("#7CB342", 150); // green hill
brush.fill("#6B9E4A", 150); // another green hill
brush.fill("#4E8C2A", 150); // yet another green hill

// GOOD: Cool green in shadow, warm green in light
brush.fill("#5B8A4E", 150); // cool blue-green — shadowed slope
brush.fill("#A4B844", 150); // warm yellow-green — sunlit slope
brush.fill("#7B9E52", 150); // neutral — transition area
```

### 11. A vector field left on
```js
// BAD: the house below is bent by the grass's field
brush.field("curved");
drawGrassStrokes();
drawHouse();

// GOOD
brush.field("curved");
drawGrassStrokes();
brush.noField();
drawHouse();
```

---

## ARTIST'S CHECKLIST

**Run through this before outputting code. Every item should be satisfied:**

- [ ] **Focal point**: Identified with approximate canvas coordinates. One area, not everything.
- [ ] **Value structure**: Planned where darks (~20%), mids (~60%), and lights (~20%) go. Darkest meets lightest at focal point.
- [ ] **Color temperature**: Chosen warm/cool strategy. Shadows use the complement of the light, not gray.
- [ ] **Edge variety**: Planned which edges are hard (focal), soft (secondary), and lost (background).
- [ ] **Selective rendering**: Identified areas for full rendering, loose suggestion, and bare paper.
- [ ] **Palette harmony**: 3-5 hues + 1 accent, unified with a mother color tint.
- [ ] **Negative space**: At least 15% of canvas is breathing room (bare paper or faintest wash).
- [ ] **Irregular spacing**: All element positions use jitter/noise/clustering, not uniform intervals.
- [ ] **Brush variety**: Using 3+ brushes with distinct purposes (not just different colors on the same brush).
- [ ] **Variable bleed**: `fillBleed` ranges from tight (about 0.02) at focal to loose (0.2-0.3) at periphery.
- [ ] **Real darks**: Every dark or solid shape has a `wash` of 230 or more. None relies on `fill()` alone.
- [ ] **Layered paint**: Focal area uses a wash plus 2-3 fills to build richness.
- [ ] **Composition framework**: The piece follows a recognizable layout (rule of thirds, S-curve, steelyard, etc.), not just back-to-front stacking.
- [ ] **Fields off**: Every `brush.field()` and `brush.wiggle()` is followed by `brush.noField()`.
- [ ] **Alt text**: `aria-label` describes the finished picture, not the plan.

---

## VERIFY BEFORE YOU DELIVER

Render the file and look at the result. Use whatever is available: a browser tool, Playwright, or the project's own tests. Check that:

1. **The console is clean** and exactly one canvas is visible.
2. **The picture matches the plan.** Name each element you meant to paint and find it. The usual failures are fills too faint to see, darks that came out pale, and shapes bent by a field.
3. **Two loads are identical.** If they differ, something is unseeded.
4. **It fits** a phone (390x844) and a small laptop (1280x720) without cropping.

Fix what you find and render again. Expect two or three rounds; opacity and bleed are hard to predict from code. If you cannot render it, say so when you hand it over.

If the project has a gallery, thumbnails or composition tests, add the new piece to them.

---

## API REFERENCE

### Setup & Config

```js
brush.load(buffer)        // Target a p5.Graphics or p5.Framebuffer
brush.load()              // Back to the main canvas. Also pushes queued paint to the canvas
                          // The main canvas needs no load() call: it starts on first use
brush.scaleBrushes(scale) // Multiply weight, scatter and spacing of all brushes. Call once
brush.instance(p)         // For p5 instance mode — call before setup/draw
```

### Vector Fields

Fields guide brush strokes along organic paths. Activate before drawing.

```js
brush.field("waves")       // Activate: "hand", "curved", "zigzag", "waves", "seabed", "spiral", "columns"
brush.noField()            // Deactivate. Always call this when the strokes are done
brush.wiggle(5)            // Activate the "hand" field with intensity (1-10). Needs noField() too
brush.refreshField(t)      // Update field for animation (use frameCount/10 in draw())
brush.listFields()         // Returns array of available field names. An unknown name throws
```

Custom field:
```js
brush.addField("myField", function(t, field) {
  for (let col = 0; col < field.length; col++)
    for (let row = 0; row < field[0].length; row++)
      field[col][row] = 45 + noise(col * 0.1, row * 0.1) * 180;
  return field;
}, { angleMode: "degrees" }); // default is degrees
brush.field("myField");
```

### Brush Management

```js
brush.box()               // Returns array of all brush names
brush.pick("2B")           // Select brush without changing color/weight
```

**Built-in brushes:**

| Name | Type | Character |
|------|------|-----------|
| `2B` | pencil | Soft, dark, textured |
| `HB` | pencil | Medium, balanced |
| `2H` | pencil | Hard, light, precise |
| `cpencil` | pencil | Colored pencil, softer opacity |
| `pen` | pen | Ink pen, clean lines |
| `rotring` | pen | Technical pen, very precise |
| `charcoal` | pencil | Heavy texture, wide scatter |
| `spray` | spray | Scattered dots |
| `marker` | marker | Flat, solid strokes |
| `pastel` | spray | Broad and powdery |
| `crayon` | pencil | Waxy, broken colour |

These 11 are the full list. Any other name throws.

**Custom brush types:**

```js
// Standard custom brush
brush.add("myBrush", {
  type: "default",     // "default", "spray", "marker", "custom", "image"
  weight: 0.5,         // thickness (canvas units)
  scatter: 0.8,        // sideways wobble (canvas units)
  sharpness: 0.5,      // 0-1, edge softness (default type only)
  grain: 10,           // texture density (default type only)
  opacity: 150,        // 0-255
  spacing: 0.1,        // gap between stamps (1 = no overlap)
  pressure: [1, 0.5],  // [start,end] or [start,mid,end] or (t)=>value
  rotate: "natural",   // "none", "natural", "random"
});

// Custom tip brush — draw your own tip shape
brush.add("diamond", {
  type: "custom",
  weight: 5,
  opacity: 23,
  spacing: 0.6,
  pressure: [0.5, 1.5, 0.5],
  tip: (_m) => { _m.rotate(45); _m.rect(-1.5, -1.5, 3, 3); },
  rotate: "natural",
});

// Image brush — MUST use await + async setup()
await brush.add("watercolor", {
  type: "image",
  weight: 10,
  scatter: 2,
  opacity: 30,
  spacing: 1.5,
  pressure: [1, 0.5],
  image: { src: "./brush_tips/brush.jpg" },
  rotate: "random",
});
```

### Stroke

```js
brush.set("2B", "#333", 1)     // Set brush, color, weight — activates stroke
brush.stroke("#ff0000")         // Set color, activate stroke
brush.strokeWeight(2)           // Weight multiplier
brush.noStroke()                // Disable stroke
```

### Wash (flat colour)

```js
brush.wash("#2a2420", 245)           // Color + opacity (0-255). Solid at 230+, no texture or bleed
brush.noWash()                       // Disable wash
```

Wash and fill can be active together: the wash is painted first, the fill on top.

### Fill (Watercolor)

```js
brush.fill("#4a90d9", 150)              // Color + opacity (0-255), activate fill. Always translucent
brush.fill(244, 15, 24, 75)             // RGB + opacity. p5.Color objects work too
brush.fillBleed(0.1, "out")             // Edge bleed: strength 0-1 (stay under 0.4), "out"/"in"
brush.fillBleed(0.2, "out", null, 0.8)  // + flow angle (null = random) and softness 0-1
brush.fillTexture(0.35, 0.3)            // Granulation 0-1, pigment ring at the edge 0-1
brush.fillTexture(0.35, 0.3, false, 0)  // + scatter layers on/off, warm/cool pigment split 0-1
brush.noFill()                          // Disable fill
```

### Hatch

```js
brush.hatch(8, 45, { rand: 0.2, continuous: false, gradient: false })
// dist: line spacing, angle: follows angleMode(), options: { rand, continuous, gradient }
brush.hatchStyle("rotring", "#555", 0.5)  // Brush for hatch lines
brush.noHatch()
brush.hatchArray(polygons)                // Hatch across multiple Polygon objects at once
```

### Mass (hand-filled tone)

```js
brush.mass("crayon", "#2A5020", { strength: 0.9, precision: 0.5 })  // Layered strokes fill the shape
brush.mass("HB", "#2a2a2a", { style: "scribble", length: 60 })      // Back-and-forth scribble
brush.noMass()
```

### Drawing Primitives

**Lines & curves** (stroke only):
```js
brush.line(x1, y1, x2, y2)
brush.flowLine(x, y, length, direction)    // Follows active vector field
brush.spline([[x1,y1], [x2,y2,pressure], ...], curvature)  // 0-1 curvature
brush.arc(x, y, radius, startAngle, endAngle)  // STROKE ONLY, follows angleMode()
```

**Shapes** (support stroke, wash, fill, hatch and mass):
```js
brush.rect(x, y, w, h)                     // Default: top-left corner mode
brush.rect(x, y, w, h, "center")           // Center mode
brush.circle(x, y, radius)                 // Turns square below a radius of about 5
brush.circle(x, y, radius, 0.4)            // Hand-drawn irregularity, 0-1
brush.polygon([[x1,y1], [x2,y2], ...])     // Not affected by vector fields
```

**Custom shapes** (support stroke, wash, fill, hatch and mass; affected by fields):
```js
brush.beginShape(0.5)        // curvature 0-1
brush.vertex(x, y)           // or brush.vertex(x, y, pressure)
brush.vertex(x2, y2)
brush.endShape(true)          // true = close shape
```

**Manual stroke paths:**
```js
brush.beginStroke("curve", x, y)   // or "segments"
brush.move(angle, length, pressure)
brush.endStroke(angle, pressure)
```

### Clipping

```js
brush.clip([x1, y1, x2, y2])   // Clip strokes/hatches to rectangle (not fills)
brush.noClip()
```

### Classes

**Polygon:**
```js
let poly = new brush.Polygon([[x1,y1], [x2,y2], ...]);
poly.draw()                    // Draw outline with current stroke
poly.fill()                    // Fill with current fill settings
poly.hatch()                   // Hatch with current hatch settings
```

**Plot (reusable stroke paths):**
```js
let plot = new brush.Plot("curve");
plot.addSegment(angle, length, pressure);
plot.endPlot(finalAngle, finalPressure);
plot.draw(x, y);               // Draw at position
plot.fill(x, y);               // Fill at position
plot.hatch(x, y);              // Hatch at position
```

**Position (flow field walker):**
```js
let pos = new brush.Position(x, y);
pos.moveTo(direction, length, stepLength);  // Move along flow field
pos.angle();                   // Get field angle at current position
pos.reset();                   // Reset plotted distance
```

## RECIPES

### Hand-drawn look
```js
brush.wiggle(3);
brush.set("2B", "#333", 1);
brush.line(100, 100, 400, 300);
brush.noField();
```

### Watercolor blobs
```js
brush.noStroke();
brush.fill("#4a90d9", 150);
brush.fillBleed(0.25, "out", null, 0.8);
brush.fillTexture(0.5, 0.3);
brush.rect(200, 200, 300, 300);
```

### Cross-hatched shapes
```js
brush.noFill();
brush.hatch(5, 45, { rand: 0.1 });
brush.hatchStyle("rotring", "#444", 0.9);
brush.set("pen", "#222", 1);
brush.rect(100, 100, 300, 300);
// Layer second direction:
brush.hatch(5, -45, { rand: 0.1 });
brush.rect(100, 100, 300, 300);
```

### Flow field lines
```js
brush.field("curved");
brush.set("cpencil", "#8B4513", 1.4);
for (let i = 0; i < 200; i++) {
  brush.flowLine(random(width), random(height), random(100, 400), random(360)); // angleMode(DEGREES)
}
brush.noField();
```

### Filled circle with watercolor
```js
brush.noStroke();
brush.fill("#e85d75", 120);
brush.fillBleed(0.15);
brush.circle(400, 400, 100);
```

### Mixed media grid (from author's examples)
```js
let palette = ["#7b4800", "#002185", "#003c32", "#fcd300", "#ff2702", "#6b9404"];
let cols = 12, rows = 6, border = 300;
let cw = (width - border) / cols, rh = (height - border) / rows;

brush.field("curved");
for (let i = 0; i < rows; i++) {
  for (let j = 0; j < cols; j++) {
    if (random() < 0.1) {
      brush.fill(random(palette), random(120, 200));
      brush.fillBleed(random(0.03, 0.2));
      brush.fillTexture(0.55, 0.5);
    } else {
      brush.set(random(["2H", "HB", "charcoal"]), random(palette));
      brush.hatchStyle(random(["marker", "crayon"]), random(palette));
      brush.hatch(random(10, 60), random(0, 180));
    }
    brush.rect(border/2 + cw * j, border/2 + rh * i, cw, rh);
    brush.noStroke(); brush.noFill(); brush.noHatch();
  }
}
brush.noField();
```

## Design Tips

- **Paper colors**: warm `(245, 240, 235)`, cream `(252, 248, 240)`, cool white `(248, 248, 252)`, dark `(30, 30, 35)`
- **Layering**: Draw background elements first (light washes and fills), then foreground (heavier washes). Multiple passes build depth.
- **Organic variation**: Use `random()` and `noise()` for position, size, color shifts. Avoid exact repetition.
- **Color palettes**: Pick 3-5 colors. Vary saturation/brightness with `random()` for natural feel.
- **Composition**: Use rule of thirds, S-curve, or steelyard layouts. Leave breathing room.
- **Texture stacking**: Combine hatching + watercolor fill + pencil outlines for rich mixed-media effects. But NOT on every element — reserve for focal area.
- **Scale**: `brush.scaleBrushes(3)` suits a 1200px canvas. Without it, strokes are too thin to see.
- **p5 transforms work**: `push()`, `pop()`, `translate()`, `rotate()`, `scale()` — brush state is saved/restored automatically alongside p5's state.
- **Atmospheric perspective**: Distant objects → lighter, cooler, softer edges, less detail. Near objects → darker, warmer, harder edges, more detail.
- **Break symmetry**: If you place something on the left, balance it with something different on the right — not a mirror image.
- **Color echoes**: Repeat your accent color at low opacity in 2-3 unexpected places to unify the piece.
- **Value > color**: A piece with strong value contrast and weak color will always read better than a piece with beautiful color and flat values.

# p5.brush — Reusable Utility Patterns

Companion to `SKILL.md`. These are **code patterns to inline** into generated HTML files when needed. Since each output is a standalone HTML file, these are documented as copy-paste patterns, not an importable module.

Include only the utilities a specific sketch actually uses. Don't inline all of them.

All patterns assume the template in `SKILL.md`: `angleMode(DEGREES)`, `brush.scaleBrushes(3)` and the `paintShape()` helper.

---

## Paint & Light

### withField
Run strokes inside a vector field and always switch it off again. A field left on bends everything drawn later.

```js
function withField(name, strokes) {
  brush.field(name);
  strokes();
  brush.noField();
}

// Usage:
// withField("curved", () => {
//   brush.set("cpencil", "#3F7A22", 1.6);
//   for (let i = 0; i < 200; i++) brush.flowLine(random(width), random(500, 780), 24, random(72, 108));
// });
```

### blob
An uneven round outline for canopies, clouds, stones and the sun. Pass it to `paintShape()` with `curve: 0.5`.

```js
// wobble: how far each point may stray from the ellipse (0-0.3)
function blob(x, y, rx, ry = rx, wobble = 0.12) {
  const points = [];
  const count = 13;
  const turn = random(360);
  for (let i = 0; i < count; i++) {
    const angle = turn + (i / count) * 360 + random(-6, 6);
    const reach = 1 + random(-wobble, wobble);
    points.push([x + rx * reach * cos(angle), y + ry * reach * sin(angle)]);
  }
  return points;
}

// Usage: a tree canopy with shade on one side and light on the other
// paintShape(blob(400, 300, 80, 64), "#5E9A4A", { wash: 150, fill: 200, tint: "#2E7D32", bleed: 0.09, curve: 0.5 });
// paintShape(blob(376, 324, 50, 36), "#1B5E20", { fill: 190, bleed: 0.14, curve: 0.5 });
// paintShape(blob(424, 278, 40, 30), "#A8CC4E", { wash: 60, fill: 150, bleed: 0.14, curve: 0.5 });
```

### dab
A small solid dot for fruit, flowers and doorknobs. `brush.circle()` turns square below a radius of about 5.

```js
function dab(x, y, radius, colour) {
  brush.noStroke();
  brush.wash(colour, 245);
  brush.polygon(blob(x, y, radius, radius, 0.1));
  brush.noWash();
}
```

### glow
A soft pool of light for lamps, windows and the sun. Plain p5 circles add light, while brush paint would mix like pigment and turn yellow over blue into green.

```js
// rgb: [r, g, b] of the light, strength: alpha at the centre of each ring (5-15)
function glow(x, y, reach, [r, g, b], strength) {
  brush.load(); // push queued brush paint to the canvas so the glow lands on top
  noStroke();
  for (let radius = reach; radius > 4; radius -= reach / 40) {
    fill(r, g, b, map(radius, reach, 0, 0, strength)); // fades in, so there is no visible rim
    circle(x, y, radius * 2);
  }
}

// Usage:
// glow(742, 300, 190, [255, 205, 120], 9);
```

---

## Spacing & Positioning

### irregularSpacing
Generate positions with natural irregularity instead of uniform intervals.

```js
// Returns array of x-positions with organic jitter
// base: starting x, end: ending x, count: approximate number, jitter: max offset
function irregularSpacing(base, end, count, jitter) {
  let positions = [];
  let step = (end - base) / count;
  for (let i = 0; i < count; i++) {
    let x = base + step * i + random(-jitter, jitter);
    // Occasionally skip a position for natural gaps
    if (random() > 0.08) positions.push(x);
  }
  return positions;
}
```

### clusterPositions
Gaussian-distributed positions around cluster centers. Produces natural grouping with rejection-based minimum spacing.

```js
// centers: [[cx, cy], ...], countRange: [min, max] per cluster
// spreadX, spreadY: standard deviation of gaussian distribution
// minDist: minimum distance between any two points
function clusterPositions(centers, countRange, spreadX, spreadY, minDist) {
  minDist = minDist || 12;
  let positions = [];
  for (let [cx, cy] of centers) {
    let n = floor(random(countRange[0], countRange[1]));
    for (let i = 0; i < n; i++) {
      let x = randomGaussian(cx, spreadX);
      let y = randomGaussian(cy, spreadY);
      let tooClose = positions.some(p => dist(x, y, p[0], p[1]) < minDist);
      if (!tooClose) positions.push([x, y]);
    }
  }
  // Add a few isolated strays between clusters
  for (let i = 0; i < floor(positions.length * 0.15); i++) {
    positions.push([random(0, width), random(0, height)]);
  }
  return positions;
}
```

---

## Focal-Aware Rendering

### renderParams
Returns rendering parameters modulated by distance from the focal point. Use this to automatically vary bleed, opacity, weight, and detail level across the canvas.

```js
// FOCAL should be defined at the top of your sketch
// const FOCAL = { x: 720, y: 480, r: 250 };

// Returns 0 at focal center, 1 at edge of influence, >1 beyond
function focalFade(x, y) {
  return constrain(dist(x, y, FOCAL.x, FOCAL.y) / FOCAL.r, 0, 1);
}

// Returns an object of rendering parameters
function renderParams(x, y) {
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

// Usage example:
// let rp = renderParams(treeX, treeY);
// paintShape(treeShape, treeColor, { wash: rp.wash, fill: rp.fill, bleed: rp.bleed });
// if (rp.detail === "full") { /* add hatching, extra passes */ }
// if (rp.detail === "minimal") { /* stroke only, no fill */ }
```

---

## Color & Palette

### harmonize
Tint a hex color toward a mother hue to unify the palette.

```js
// Tint hexColor toward motherHex by amount (0-1, typically 0.08-0.15)
function harmonize(hexColor, motherHex, amount) {
  let c = color(hexColor);
  let m = color(motherHex);
  return lerpColor(c, m, amount);
}

// Usage: apply to every color before use
// let skyColor = harmonize("#6EA6D6", PALETTE.mother, 0.1);
// let grassColor = harmonize("#7CB342", PALETTE.mother, 0.12);
```

### atmosphericColor
Shift a color toward a cool haze for atmospheric perspective. depth: 0 = far (most haze), 1 = near (no haze).

```js
function atmosphericColor(hexColor, depth) {
  let c = color(hexColor);
  let haze = color("#9AA8B4"); // blue-gray atmospheric haze
  let hazeAmount = (1 - depth) * 0.45;
  return lerpColor(c, haze, hazeAmount);
}

// Usage for layered mountain ranges:
// let farMountain = atmosphericColor("#5C7D4E", 0.15);  // very hazy
// let midMountain = atmosphericColor("#5C7D4E", 0.5);   // moderate haze
// let nearMountain = atmosphericColor("#5C7D4E", 0.9);  // nearly original color
```

### chromaticShadow
Generate a chromatic shadow color from a base color. Uses complementary hue shift rather than just darkening.

```js
// warmLight: true for warm light scenes (shadow shifts cool)
// warmLight: false for cool light scenes (shadow shifts warm)
function chromaticShadow(hexColor, warmLight) {
  let c = color(hexColor);
  let r = red(c), g = green(c), b = blue(c);

  if (warmLight) {
    // Cool shadow: shift toward purple/blue
    return color(r * 0.5, g * 0.4, b * 0.6 + 40);
  } else {
    // Warm shadow: shift toward brown/sienna
    return color(r * 0.6 + 30, g * 0.4, b * 0.3);
  }
}
```

---

## Shape Generation

### organicVertices
Generate noise-perturbed vertices for organic shapes. Replaces hardcoded, evenly-spaced coordinate arrays.

```js
// Generate an organic edge between two points
// segments: vertex count, amplitude: max deviation, nScale: noise smoothness
function organicVertices(x1, y1, x2, y2, segments, amplitude, nScale) {
  nScale = nScale || 3.5;
  let verts = [];
  for (let i = 0; i <= segments; i++) {
    let t = i / segments;
    let x = lerp(x1, x2, t);
    let y = lerp(y1, y2, t);
    // Perpendicular noise offset
    x += (noise(t * nScale, 0) - 0.5) * amplitude;
    y += (noise(0, t * nScale) - 0.5) * amplitude;
    // Micro-jitter for hand-drawn quality
    x += random(-amplitude * 0.08, amplitude * 0.08);
    y += random(-amplitude * 0.08, amplitude * 0.08);
    verts.push([x, y]);
  }
  return verts;
}

// Usage: mountain ridge
// let ridge = organicVertices(0, 380, 1200, 390, 10, 80, 4);
// ridge.push([1200, 600], [0, 600]); // close shape at bottom
// brush.polygon(ridge);
```

---

## Layered Rendering

### layeredWash
Stack transparent fills to build color richness. Most impactful at the focal area. Fills stay translucent however many you stack, so for a dark shape paint a `wash` underneath first.

```js
// shape: vertex array for brush.polygon()
// layers: array of { color, opacity, bleed, inset }
//   inset: 0 = same shape, >0 = contract vertices toward center
function layeredWash(shape, layers) {
  brush.noStroke();
  brush.noHatch();

  // Calculate centroid for inset shrinking
  let cx = 0, cy = 0;
  for (let [x, y] of shape) { cx += x; cy += y; }
  cx /= shape.length; cy /= shape.length;

  for (let layer of layers) {
    brush.fill(layer.color, layer.opacity);
    brush.fillBleed(layer.bleed || 0.1, "out");
    brush.fillTexture(layer.texture || 0.35, layer.textureBorder || 0.25);

    if (layer.inset && layer.inset > 0) {
      // Shrink shape toward centroid
      let insetShape = shape.map(([x, y]) => [
        lerp(x, cx, layer.inset),
        lerp(y, cy, layer.inset)
      ]);
      brush.polygon(insetShape);
    } else {
      brush.polygon(shape);
    }
  }
}

// Usage: rich mountain with 3 passes
// layeredWash(mountainShape, [
//   { color: "#7B6BA0", opacity: 150, bleed: 0.12 },              // light base
//   { color: "#5C4D7D", opacity: 160, bleed: 0.1, inset: 0.1 },   // darker mid
//   { color: "#3A2D5C", opacity: 180, bleed: 0.06, inset: 0.25 }  // darkest accent
// ]);
```

### tieredDetail
Draw an element at different detail levels depending on distance from focal point.

```js
// Call one of these based on renderParams().detail
function drawElementFull(x, y, size, colors) {
  // Multi-pass wash + stroke + detail marks
  // ... full implementation
}
function drawElementModerate(x, y, size, colors) {
  // Single wash + selective stroke, no hatching
  // ... moderate implementation
}
function drawElementMinimal(x, y, size, colors) {
  // Stroke-only suggestion, no fill
  // ... minimal implementation
}

// Usage:
// let rp = renderParams(x, y);
// if (rp.detail === "full") drawElementFull(x, y, sz, colors);
// else if (rp.detail === "moderate") drawElementModerate(x, y, sz, colors);
// else drawElementMinimal(x, y, sz, colors);
```

---

## Texture & Effects

### paperGrain
Add subtle paper grain texture. Use as a final overlay pass.

```js
function paperGrain(density, grainColor, grainAlpha) {
  density = density || 1500;
  grainColor = grainColor || [97, 78, 59];
  grainAlpha = grainAlpha || 14;
  brush.load(); // put the grain on top of any queued brush paint
  stroke(...grainColor, grainAlpha);
  for (let i = 0; i < density; i++) {
    point(random(width), random(height));
  }
  noStroke();
}
```

### colorEchoes
Repeat a color at low opacity in scattered positions to unify the composition.

```js
function colorEchoes(echoColor, count, opacity, sizeRange) {
  brush.noStroke();
  brush.noHatch();
  brush.fill(echoColor, opacity);
  brush.fillBleed(random(0.15, 0.25), "out", null, 0.8);
  brush.fillTexture(0.4, 0.3);
  for (let i = 0; i < count; i++) {
    let x = random(width * 0.1, width * 0.9);
    let y = random(height * 0.1, height * 0.9);
    let r = random(sizeRange[0], sizeRange[1]);
    brush.circle(x, y, r);
  }
  brush.noFill();
}

// Usage: echo the accent color across the composition
// colorEchoes(PALETTE.accent, 4, 45, [30, 80]); // below 30 the echo is invisible
```

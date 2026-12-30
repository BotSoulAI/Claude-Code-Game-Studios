# Procedural PBR Textures (Curve-Driven Texture Synthesis)

An engine-agnostic guide to replacing heavy bitmap PBR texture packs with compact, deterministic procedural texture graphs and curve-driven generators—ideal for H5/WebGL games, mini-games, and tight bundle budgets.

> **Attribution & License Note:** The conceptual approach in this guide (node/curve-driven procedural PBR synthesis replacing static bitmap packs, synthesized at startup or baked to compact caches) is inspired by [`xirtus/Mapsynth`](https://github.com/xirtus/Mapsynth) (licensed under **MPL-2.0**). **No source code, shaders, or assets were copied** from `xirtus/Mapsynth`. All patterns and pseudocode below are clean-room, engine-agnostic examples.

---

## 1. Why Procedural Curves Beat Bitmap PBR Packs

A single 1024×1024 PBR material stored as uncompressed PNG/JPEG textures (albedo, normal, roughness, metalness, ambient occlusion) easily consumes **3–12 MB** per material. Ten materials can blow past an entire H5/WebGL or mini-game initial download budget.

By contrast, a **procedural recipe** (noise parameters + value/remap curves + blend operators) stores the *instructions* to build the material in **< 2 KB of JSON**, while generating resolution-independent maps on demand:

| Attribute | Static Bitmap PBR Pack | Procedural Curve Recipe |
|-----------|------------------------|-------------------------|
| Initial download size | 3–12 MB per material | 0.5–3 KB per material |
| Resolution flexibility | Fixed at export size | Scalable (256 / 512 / 1024) per device tier |
| Variations (wear, dirt, tint) | Extra texture sets | Adjust seed or curve control points |
| Startup CPU/GPU cost | Decode only | Synthesis pass (mitigated via caching/baking) |

---

## 2. Synthesis-at-Startup vs. Caching vs. Offline Baking

Choose the right lifecycle strategy based on target hardware and first-frame budget:

1. **Pure Startup Synthesis (Best for tiny H5 demos & jams)**
   - Generate textures into offscreen `<canvas>` or GPU render targets during the loading screen.
   - Zero network overhead, instant seed variations.
   - **Rule of thumb:** Keep total startup synthesis under **150 ms** on mid-range mobile devices.

2. **Startup Synthesis + IndexedDB / Cache API (Best for repeat-play web games)**
   - Hash `(recipeVersion, seed, resolution)` as a cache key.
   - First load synthesizes and writes compressed blobs/ImageBitmaps to IndexedDB; subsequent visits load directly from local cache.

3. **Build-Time / Offline Baking (Best for complex multi-layer graphs or WebGL1 fallbacks)**
   - Keep the procedural recipe as the single source of truth in version control (`assets/data/materials/*.json`).
   - Run a build script to bake PNG/KTX2/WebP atlases for low-end devices or strict offline mini-game packages while retaining procedural variation in your editor.

---

## 3. Practical H5 / WebGL Bundle-Size Budgets

| Tier | Total Initial Material Budget | Suggested Strategy |
|------|-------------------------------|--------------------|
| **Ultra-lean mini-game (< 4 MB total)** | < 100 KB recipes | Procedural Canvas 2D / WebGL noise + 256×256 or 512×512 startup maps |
| **Standard H5 / WebGL (5–20 MB total)** | < 500 KB recipes + optional hero atlases | Procedural terrain/architecture/props; bake only unique decals or character faces |
| **Desktop / Engine (Godot / Unity / Unreal)** | Flexible | Procedural graph recipes baked into mipmapped engine textures or shader uniforms |

**Performance tips:**
- Derive **normal**, **roughness**, and **AO** from a single shared **height field** so you only evaluate expensive noise octaves once.
- Pack scalar channels into a single RGBA **ORM** texture (`R = AO`, `G = Roughness`, `B = Metalness`, `A = Height/Mask`) to cut texture fetches and memory by 3×.
- Defer high-resolution regeneration to `requestIdleCallback` or staggered frame slices if synthesizing more than 4–6 materials.

---

## 4. Clean-Room Implementation Patterns

### A. Curve Remapping (Shared Core Building Block)

A smooth S-curve or piecewise control-point curve turns raw `[0, 1]` noise into crisp stone cracks, weathered wood rings, or painted metal transitions:

```ts
export function remapCurve(x: number, points: Array<[number, number]>): number {
  const t = Math.max(0, Math.min(1, x));
  for (let i = 0; i < points.length - 1; i++) {
    const [x0, y0] = points[i];
    const [x1, y1] = points[i + 1];
    if (t >= x0 && t <= x1) {
      const u = (t - x0) / Math.max(1e-6, x1 - x0);
      const smooth = u * u * (3 - 2 * u); // cubic Hermite
      return y0 + (y1 - y0) * smooth;
    }
  }
  return points[points.length - 1][1];
}
```

### B. Height-to-Normal (Canvas 2D / CPU)

```ts
export function heightToNormalRGBA(
  height: Float32Array,
  size: number,
  strength = 2.0
): Uint8ClampedArray {
  const out = new Uint8ClampedArray(size * size * 4);
  const idx = (x: number, y: number) =>
    ((y + size) % size) * size + ((x + size) % size); // seamless tiling

  for (let y = 0; y < size; y++) {
    for (let x = 0; x < size; x++) {
      const hL = height[idx(x - 1, y)];
      const hR = height[idx(x + 1, y)];
      const hD = height[idx(x, y - 1)];
      const hU = height[idx(x, y + 1)];
      let nx = (hL - hR) * strength;
      let ny = (hD - hU) * strength;
      let nz = 1.0;
      const invLen = 1.0 / Math.hypot(nx, ny, nz);
      nx *= invLen; ny *= invLen; nz *= invLen;
      const o = (y * size + x) * 4;
      out[o]     = Math.round((nx * 0.5 + 0.5) * 255);
      out[o + 1] = Math.round((ny * 0.5 + 0.5) * 255);
      out[o + 2] = Math.round((nz * 0.5 + 0.5) * 255);
      out[o + 3] = 255;
    }
  }
  return out;
}
```

### C. Tileable GLSL Fragment Pattern (Height + Curve + ORM)

```glsl
precision mediump float;
varying vec2 vUv;
uniform float uSeed;
uniform float uRoughMin;
uniform float uRoughMax;

float hash21(vec2 p) {
  p = fract(p * vec2(123.34, 456.21) + uSeed);
  p += dot(p, p + 45.32);
  return fract(p.x * p.y);
}

// Seamless value noise on period P
float tileNoise(vec2 uv, float period) {
  vec2 p = uv * period;
  vec2 i = floor(p);
  vec2 f = fract(p);
  vec2 u = f * f * (3.0 - 2.0 * f);
  float a = hash21(mod(i, period));
  float b = hash21(mod(i + vec2(1.0, 0.0), period));
  float c = hash21(mod(i + vec2(0.0, 1.0), period));
  float d = hash21(mod(i + vec2(1.0, 1.0), period));
  return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
}

void main() {
  float h = 0.6 * tileNoise(vUv, 4.0)
          + 0.3 * tileNoise(vUv, 8.0)
          + 0.1 * tileNoise(vUv, 16.0);
  // Remap curve for crisp crevices
  float carved = smoothstep(0.25, 0.78, h);
  float ao = mix(0.45, 1.0, carved);
  float rough = mix(uRoughMax, uRoughMin, carved);
  gl_FragColor = vec4(ao, rough, 0.0, carved); // Packed ORM + Height
}
```

---

## 5. Checklist When Adding Procedural PBR to a Project

1. Store material recipes as data JSON under `assets/data/materials/` (data-driven, never hardcoded).
2. Verify seamless tiling by checking a 2×2 repeat preview in headless browser QA.
3. Measure actual startup synthesis time on a throttled CPU profile before adding more octaves.
4. Capture retained comparison screenshots in `production/qa/evidence/`.
5. Cache or bake any material whose startup cost exceeds ~25 ms.

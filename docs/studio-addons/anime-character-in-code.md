# Anime Character in Code (Parametric Stylized Character Pipeline)

An engine-agnostic guide to building stylized anime characters entirely in code using measured parameter tables, procedural geometry, curve-shader eyes, spring-physics secondary motion, and parametric gait states—with migration notes for **Three.js / WebGL**.

> **Attribution & License Note:** This methodology guide is inspired by the public **MIT-licensed** concepts demonstrated in [`andrewtdiz/anime-pilot`](https://github.com/andrewtdiz/anime-pilot). **No source code, model files, or `prompt/` reference images were copied** from the repository. All tables, formulas, and examples below are clean-room, engine-agnostic guidance.

---

## 1. Workflow Overview: Measurements Before Meshes

Instead of hand-sculpting a single rigid mesh or chasing inconsistent proportions, treat a stylized character as a **typed parameter table** derived from design sheets:

1. **Measure ratios from your own orthographic concept/turnaround** (front + side).
2. **Express every dimension in head units (`H`)** so the entire rig scales cleanly.
3. **Generate procedural body, hair, and garment shells** from those numbers.
4. **Render eyes and facial marks with analytical curve shaders** (crisp at any zoom).
5. **Add spring chains** for hair strands, ribbons, sleeves, and coat hems.
6. **Drive locomotion with parametric gait states** instead of large baked animation clips.

---

## 2. Numeric Parameter Table Pattern

Store proportions in an external JSON/data file (e.g., `assets/data/characters/<id>.json`) rather than hardcoding magic numbers:

```json
{
  "headHeightMeters": 0.22,
  "ratiosInHeads": {
    "totalHeight": 6.5,
    "shoulderWidth": 1.65,
    "hipWidth": 1.25,
    "torsoLength": 2.15,
    "armLength": 2.35,
    "legLength": 3.25
  },
  "face": {
    "eyeSpacingRatio": 0.36,
    "eyeHeightRatio": 0.44,
    "eyeWidth": 0.23,
    "eyeAspect": 0.72,
    "chinTaper": 0.58
  },
  "springs": {
    "hairStiffness": 180.0,
    "hairDamping": 14.0,
    "coatStiffness": 95.0,
    "coatDamping": 10.5
  }
}
```

Tip: keep **symmetric constraints** in the schema and override only explicit asymmetries (e.g., side bangs, satchel strap).

---

## 3. Procedural Body, Hair, and Cloth Geometry

### Body Shells
- Build torso, pelvis, and limbs from **lofted super-ellipses / tapered capsules** sampled along a spline spine.
- Keep ring vertex counts low (**8–16 radial segments** for limbs, **16–24** for head/torso) so silhouettes read cleanly under cel/toon shading and stay well within mobile WebGL vertex budgets.
- Bake soft **inverted-hull outline** normals (or vertex-weighted outline width) to avoid cracks at hard seams.

### Hair Clusters
- Represent bangs, side locks, and back volume as **ribbon/tube strips** swept along 3–5 control points with:
  - Width profile `w(t) = w0 * sin(pi * t)^0.6` (fuller middle, sharp tapered tip)
  - Optional outward crest curve for classic anime silhouette readability from 3/4 view.
- Group strands into a **base cap mesh** (prevents scalp gaps) plus **6–12 dynamic secondary locks**.

### Layered Cloth & Coat Hems
- Offset skirt/coat shells outward along the torso normal by a fixed clearance (`+0.015–0.03` head units) to avoid z-fighting.
- Split lower hems into **radial panels** driven by spring angles rather than full cloth simulation.

---

## 4. Analytical Curve-Shader Eyes

Bitmap eye textures blur on close-ups and resist live expression swaps. Drawing eyes procedurally in UV space with signed-distance/curve math stays razor sharp at any resolution:

- **Sclera mask**: upper lid arc + lower lid arc (both parameterized by `blink`, `smile`, `surprise`).
- **Iris & pupil**: eccentric ellipse centered at `vUv - eyeCenter - lookOffset`, with vertical gradient + radial rim highlight.
- **Specular catchlights**: 1–2 soft circles driven by `uLightDir` plus an animated micro-jitter (`sin(time * 3.1) * 0.008`) to keep characters feeling alive.
- **Expression morphs**: blend just 5 scalar uniforms (`uBlink`, `uBrowTilt`, `uPupilScale`, `uUpperArc`, `uLowerArc`) for dozens of readable anime expressions.

```glsl
// Minimal SDF catchlight + iris ring concept
float dIris = length((uv - irisCenter) * vec2(1.0, 1.15));
float irisMask = 1.0 - smoothstep(irisRadius - 0.01, irisRadius + 0.01, dIris);
float pupilMask = 1.0 - smoothstep(pupilRadius - 0.008, pupilRadius + 0.008, dIris);
float rim = smoothstep(irisRadius * 0.65, irisRadius, dIris) * irisMask;
```

---

## 5. Spring Physics for Hair & Coat Secondary Motion

Use a simple **damped harmonic spring** per bone/chain node updated with fixed or clamped `dt` (`Math.min(dt, 0.05)` to prevent tab-switch explosions):

```ts
export interface SpringNode {
  angle: number;
  velocity: number;
}

export function stepSpring(
  node: SpringNode,
  targetAngle: number,
  stiffness: number,
  damping: number,
  dt: number
): number {
  const safeDt = Math.min(Math.max(dt, 0), 0.05);
  const force = (targetAngle - node.angle) * stiffness;
  const drag = -node.velocity * damping;
  node.velocity += (force + drag) * safeDt;
  node.angle += node.velocity * safeDt;
  return node.angle;
}
```

- Feed `targetAngle` from character velocity (`-speed * dragScale`), turning angular velocity, and optional subtle wind sway.
- Clamp final angles (`[-0.45, +0.45]` rad) so hair and coat hems never clip deeply into the torso or legs.

---

## 6. Parametric Gait States

Replace bulky animation clip libraries with a phase-driven state machine blending `idle`, `walk`, and `run` by normalized speed `s ∈ [0, 1]`:

- **Stride phase**: `phi += (baseFreq + speed * freqGain) * dt`
- **Leg swing**: `hipPitch = lerp(0, amp * sin(phi), s)` (opposite leg uses `phi + Math.PI`)
- **Knee bend**: `kneePitch = max(0, cos(phi)) * kneeAmp * s`
- **Hip bob**: `pelvisY = baseY + Math.abs(Math.sin(phi)) * bobAmp * s` (plus gentle breathing `sin(time * 1.8) * 0.008` in idle)
- **Counter-rotation**: slight yaw between pelvis and shoulders gives stylized characters convincing weight with zero baked keyframes.

---

## 7. Migrating Clay Engine Concepts → Three.js / WebGL

| Concept | Clay Engine / General Idea | Three.js / WebGL Mapping |
|---------|---------------------------|--------------------------|
| Procedural lofted shells | Custom vertex/index builders | `THREE.BufferGeometry` with `Float32Array` position/normal/uv buffers (or `LatheGeometry` / `TubeGeometry` for simple parts) |
| Cel/toon shading + rim | Stepped diffuse ramp + view rim | `THREE.MeshToonMaterial` with a 3–4 texel nearest-filtered `DataTexture` gradient map, or custom `ShaderMaterial` |
| Inverted-hull outline | Back-face extruded copy | Clone mesh with `side: THREE.BackSide` and vertex shader pushing along smoothed normal |
| Analytical eye shader | Fragment-space curve drawing | Dedicated `THREE.ShaderMaterial` on curved eye quads (`depthWrite: false`, tiny normal offset to prevent z-fighting) |
| Spring secondary motion | Per-node damped angle chain | Update `THREE.Group` / `THREE.Bone` rotations in the fixed-timestep loop (`stepSpring`) |
| Parametric gait rig | Hierarchical bone transforms | Nested `THREE.Group` pivots (`root -> pelvis -> torso -> head/arms`, `pelvis -> legs`) driven by `phi` |

**WebGL / H5 checklist:**
- Dispose unused `BufferGeometry` / `Material` / `Texture` instances when swapping characters.
- Test silhouette readability from gameplay camera distance and capture retained screenshots in `production/qa/evidence/`.
- Profile draw calls: merge static opaque body parts per material or share uniforms across toon shaders.

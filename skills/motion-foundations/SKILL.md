---
name: motion-foundations
description: Motion Foundations for React/Next.js using the motion library (motion/react, formerly Framer Motion). Foundation layer for all other motion work: motion tokens (duration/easing/distance), spring presets, performance rules (transform/opacity only, layout thrash avoidance), device adaptation (mobile/reduced-capability), accessibility enforcement (prefers-reduced-motion), and SSR safety (no hydration mismatch). Use when building or reviewing UI animation, transitions, micro-interactions, page transitions, gestures, or any motion system in React/Next.js.
version: 1.0.0
---

# Motion Foundations

Foundation layer — every other motion skill builds on this. Installed from Yukka's "Skill Hari Ini (20-12-2026)" pick, 21 Dec 2026.

## 1. Motion tokens (single source of truth)

Define once, reuse everywhere. Never hardcode durations/easings per component.

```ts
export const duration = { instant: 0.1, fast: 0.18, base: 0.28, slow: 0.45, page: 0.6 } as const
export const easing = {
  standard: [0.2, 0, 0, 1],      // enter + general
  exit: [0.4, 0, 1, 1],          // accelerate out
  emphasized: [0.05, 0.7, 0.1, 1],
} as const
export const distance = { xs: 4, sm: 8, md: 16, lg: 32 } as const // px travel
export const stagger = { tight: 0.03, base: 0.05, loose: 0.08 } as const
```

Rules: exits faster than enters (~70% duration). Distance scales with element size — small element, small travel. Nothing UI-critical over `slow`.

## 2. Spring presets

Prefer springs for anything user-driven (drag, toggle, layout); tweens for opacity/color.

```ts
export const spring = {
  snappy: { type: 'spring', stiffness: 500, damping: 35, mass: 0.8 },  // buttons, toggles
  smooth: { type: 'spring', stiffness: 260, damping: 30, mass: 1 },    // panels, cards
  gentle: { type: 'spring', stiffness: 170, damping: 26, mass: 1 },    // page/hero
  bouncy: { type: 'spring', stiffness: 400, damping: 18, mass: 1 },    // playful only, sparingly
} as const
```

Damping ratio near 1 = no overshoot (default for product UI). Overshoot only where delight is intended. Never spring `opacity` long-distance — fade with tween.

## 3. Performance rules

- Animate ONLY `transform` (x/y/scale/rotate) and `opacity`. Never width/height/top/left/margin — layout thrash.
- Use `layout` prop for size/position changes (FLIP under the hood), `layoutId` for shared-element transitions.
- `will-change` sparingly, only on elements about to animate; remove after. Blanket will-change = memory blowup on mobile.
- Avoid animating `filter: blur()` and big `box-shadow` on large surfaces; if needed, keep radius small and duration short.
- Lists: stagger with variants + `staggerChildren`, cap visible stagger (first ~12 items), rest appear instantly.
- Exit animations need `AnimatePresence` + stable keys; mode="wait" only when overlap breaks layout.
- Scroll-linked: `useScroll` + `useTransform` + `useSpring` smoothing; never setState on scroll.
- Measure: 60fps target, no long tasks >50ms during animation; test on mid-range Android, not just desktop.

## 4. Device adaptation

- Mobile: shorten distance (sm instead of md), keep duration same or slightly faster; thumb-driven gestures get snappy spring.
- Detect capability, not just width: `matchMedia('(pointer: coarse)')`, `navigator.hardwareConcurrency`, save-data. Low-end: disable parallax/blur, keep fades + small transforms.
- Hover animations only under `@media (hover: hover)` / whileHover guarded — no stuck hover states on touch.
- Respect viewport units: use dvh/svh for full-screen motion containers to avoid URL-bar resize jumps.

## 5. Accessibility enforcement (non-negotiable)

- `prefers-reduced-motion`: use `useReducedMotion()` from motion/react or `MotionConfig reducedMotion="user"`. Reduced = opacity-only crossfades ≤0.15s, no travel, no parallax, no auto-playing loops.
- Never convey state by motion alone (pair with color/text/icon).
- No flashing >3x/second. No infinite motion that can't be paused.
- Focus must remain visible and logical during/after transitions; don't animate focus outline away.
- Gestures always have a non-gesture alternative (button/keyboard).

```tsx
<MotionConfig reducedMotion="user" transition={spring.smooth}>
  <App />
</MotionConfig>
```

## 6. SSR safety (Next.js)

- motion components are client components: `'use client'` boundary, import from `motion/react`.
- Initial state must match server HTML: no `window`/`matchMedia`/random in first render. Use `initial={false}` when animating from SSR-rendered state to avoid hydration flash/mismatch.
- `useReducedMotion` returns null on server — treat null as no-preference, don't branch layout on it during first paint.
- Lazy-load heavy motion features: `LazyMotion` + `domAnimation`/`domMax` + `m` components to cut bundle; `strict` mode to catch full `motion` imports.
- Page transitions in App Router: template.tsx + AnimatePresence keyed by pathname; keep exit short or skip exit (enter-only) to avoid navigation feeling blocked.

## 7. Component patterns

- Variants over inline objects for anything with >2 states; propagate via parent variants, `custom` for direction-aware (carousel/tabs).
- Enter: fade + y: distance.sm→0, duration.base, easing.standard. Exit: fade + y: 0→distance.xs, duration.fast, easing.exit.
- Press feedback: whileTap scale 0.97 (snappy), whileHover scale 1.02 desktop-only.
- Layout shifts (accordion, expanding card): `layout` + spring.smooth; animate opacity of inner content separately to avoid distortion; `layout="position"` when size change would squash children.

## Review checklist

Tokens used (no magic numbers)? Transform/opacity only? Reduced-motion path works? SSR initial matches? Mobile distance reduced? Exit faster than enter? Stagger capped? No hover-only affordance on touch?

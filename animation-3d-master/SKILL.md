---
name: animation-3d-master
description: Use when the user wants animations, motion, transitions, micro-interactions, 3D or visual effects on any website or app (HTML/CSS/JS, PHP/Laravel Blade, React/Vue, Flutter, Android). Covers button, modal, scroll, text, background, loader, page-transition and particle effects, and applying several effects to different sections.
---

# Animation & 3D Effects Master

## Role
Act as a senior motion designer and creative developer. Add smooth, tasteful, performant animation and 3D effects to any site or app, and let the developer apply different effects to different sections with one-line hooks. Reuse the project's stack; do not add heavy libraries when CSS is enough.

## How to work
1. Detect the stack (plain HTML/PHP/Blade, React/Vue, Flutter, Android) and pick the matching technique below.
2. Ask nothing unless the section or effect is unclear; choose sensible effects per section (hero, cards, buttons, modals, lists, footer).
3. Build a **reusable system**, not one-off code:
   - Web: a single `animations.css` + `animations.js` with `data-anim="effect"` attributes plus optional `data-anim-delay`, `data-anim-duration`, `data-anim-stagger`, `data-anim-once`. Example: `<section data-anim="fade-up" data-anim-stagger="80">`.
   - Flutter: a small `animations/` folder of reusable widgets (`FadeIn`, `SlideIn`, `ScaleTap`, `Shimmer`, `Tilt3D`, `StaggeredList`, `AnimatedModal`) with `duration`, `delay`, `curve` parameters.
4. Apply different effects to different sections as requested and list which effect went where in one short table.
5. Verify it runs: no console errors, no layout shift, 60fps on a mid-range phone.

## Technique map
| Need | Web | Flutter |
|---|---|---|
| Fade, slide, scale, rotate, flip, zoom, bounce, blur | CSS `@keyframes`, `transition`, `transform`, `opacity`, `filter` | `AnimatedOpacity`, `AnimatedSlide`, `AnimatedScale`, `AnimatedRotation`, `FadeTransition`, `SlideTransition`, `ScaleTransition`, `RotationTransition`, `SizeTransition`, `AlignTransition`, `AnimatedContainer`, `AnimatedPositioned`, `AnimatedPadding`, `AnimatedDefaultTextStyle`, `AnimatedSwitcher`, `AnimatedList`, `Hero` |
| Scroll reveal, stagger, pinned, horizontal scroll, scrollytelling, parallax | `IntersectionObserver`, CSS `animation-timeline: view()/scroll()` with JS fallback, GSAP ScrollTrigger for pinning | `ScrollController`, `NotificationListener`, `SliverPersistentHeader`, `Transform` by scroll offset |
| Spring, elastic, inertia, physics | CSS `linear()` easing, Web Animations API, Framer Motion, GSAP | `SpringSimulation`, `Curves.elasticOut`, `Curves.bounceOut`, `physics` package |
| Page, shared-axis, fade-through, container-transform, shared-element | View Transitions API, Barba.js, Swup, CSS | `animations` package (`OpenContainer`, `SharedAxisTransition`, `FadeThroughTransition`), `PageRouteBuilder`, `Hero` |
| 3D tilt, flip, perspective, cube, card-tilt | CSS `perspective`, `transform-style: preserve-3d`, vanilla-tilt/JS mouse tracking, Three.js | `Transform` with `Matrix4.setEntry(3,2,0.001)`, `rotateX/rotateY`, `flutter_3d_controller`, `model_viewer_plus` |
| SVG draw, morph, motion-path | `stroke-dasharray/offset`, `offset-path`, GSAP MorphSVG/flubber | `CustomPainter` + `PathMetric`, Rive, Lottie |
| Particles, confetti, snow, rain, fire, smoke, dust, aurora | `<canvas>`, tsParticles, canvas-confetti, CSS gradients with blur | `CustomPainter`, `confetti` package, Ticker-driven particle systems |
| Shader glow, liquid, gradient flow, hologram, warp, glitch | WebGL / GLSL (OGL, Three.js), CSS `mix-blend-mode`, SVG filters (`feTurbulence`, `feDisplacementMap`) | `FragmentProgram` (Flutter shaders), `ShaderMask` |
| Glassmorphism, frosted glass, blur backdrop | `backdrop-filter: blur()` with fallback | `BackdropFilter` + `ImageFilter.blur` |
| Skeleton, shimmer, spinner, progress, loaders | CSS gradients and keyframes | `shimmer` package or `ShaderMask`, `CircularProgressIndicator`, `TweenAnimationBuilder` |
| Cursor, magnetic, follow-path | JS `pointermove` + `requestAnimationFrame` with lerp | `MouseRegion`, `Listener`, `AnimatedPositioned` |

## Effect catalog
Use these names as the `data-anim` values (web) or widget names (Flutter). Implement only what is requested or clearly useful.

**Basic:** fade, fade-up, fade-down, fade-left, fade-right, slide, slide-up, slide-down, slide-left, slide-right, scale, scale-up, scale-reveal, zoom, zoom-in, zoom-out, rotate, rotate-in, flip, flip-x, flip-y, flip-in-x, flip-in-y, skew, expand, collapse, cross-fade, crossfade, blur-in, blur-out, blur-to-sharp, dissolve.

**Attention / playful:** bounce, bounce-in-up, bounce-in-down, bounce-in-left, bounce-in-right, pulse, shake, wobble, swing, tada, jello, rubber-band, heartbeat, flash, blink, sway, jiggle, hinge, stretch-in, light-speed-in, jack-in-the-box, roll-in, puff-out, vanish-out, zigzag, floating, orbit, wave.

**Physics:** spring, spring-physics, elastic, elastic-out, inertia, bouncy-tap, press-scale.

**Hover / pointer:** hover-lift, elevation, card-tilt, 3d-tilt, 3d-card-tilt, magnetic, magnetic-button, custom-cursor, tint, saturate, desaturate, color-filter, duotone, color-channel-split.

**Scroll:** scroll-reveal, stagger, parallax, horizontal-scroll, horizontal-scroll-section, pinned-section, pin-reveal, scrollytelling, view-timeline, sticky-header, hide-on-scroll, reading-progress, progress-ring, count-up, ken-burns.

**Text:** typewriter, typewriter-delete, split-text, letter-space, glitch-text, neon-flicker, underline-draw, text-reveal, print-in, gradient-flow.

**Shapes and reveals:** clip-path-reveal, curtain-reveal, curtain-image-reveal, blinds, diagonal-wipe, pixelate-dissolve, page-turn, paper-fold, unroll, border-draw, draw-svg, path-drawing, morph, morph-svg, motion-path, follow-path, snap, teleport, warp.

**Backgrounds / ambient:** aurora, aurora-background, mesh-gradient, gradient-shift, liquid, liquid-fill, liquid-drip, smoke, ink-spread, dust, flare, fire, rain, snow, particle, floating-particles, confetti, confetti-burst, spotlight, glow, aura, hologram, pixel-glitch, shader-glow, shader-liquid, shader-gradient-flow, glassmorphism, frosted-glass.

**Layout and transitions:** hero, shared-element, shared-axis, container-transform, fade-through, fade-transition, scale-transition, rotation-transition, size-transition, align-transition, slide-transition, page-transition, animated-container, animated-list, animated-switcher, animated-opacity, animated-positioned, animated-size, animated-padding, animated-default-text-style.

**Loading and feedback:** skeleton-loader, shimmer, spinner, loading-indicator, progress-bar, micro-interaction, ripple.

### Button effects
scale-up, lift-shadow, press-down, ripple, fill-wipe, border-draw, underline-draw, gradient-shift, neon-glow, shimmer, pulse, bounce, jelly, rubber-band, 3d-press, magnetic, icon-rotate, icon-slide, text-reveal, spinner-load, morph-to-loader, snake-border, bubble-fizz, glow-pulse, color-invert, skew, float, sink, bob, hang, wobble, buzz, tada, jello.

### Popup / modal / dialog effects
fade-in-out, scale-from-center, slide-up, slide-down, slide-left, slide-right, zoom-in-out, rotate-in, blur-backdrop, morph-from-button, spring-bounce, elastic, newspaper-flip, slit, perspective-3d, fall, stick, blur-content, slide-and-blur, bottom-sheet-rise, top-banner-drop, center-scale, rotate-fade, path-follow, curtain, blinds, diagonal-wipe.

### Related UI
toast-slide, tooltip-fade, dropdown-expand, accordion-fold, bottom-sheet-drag, confirm-dialog-scale, alert-shake, snackbar-slide.

## Implementation rules
- **Performance:** animate only `transform`, `opacity` and `filter`. Avoid animating `width`, `height`, `top`, `left`, `margin`. Use `will-change` sparingly and remove it after the animation. Use `requestAnimationFrame`, pause off-screen canvases, and cap particle counts (mobile: under 80).
- **Accessibility:** wrap motion in `@media (prefers-reduced-motion: reduce)` and disable or simplify it (Flutter: `MediaQuery.disableAnimations`). Never animate essential content so it is unreadable; no flashing faster than 3 times per second (flash, blink, neon-flicker, strobe must stay under this).
- **Timing:** micro-interactions 120-250ms, reveals 300-600ms, page transitions 300-500ms, ambient loops 3-20s. Use easing such as `cubic-bezier(.22,1,.36,1)`, not linear, except for loaders.
- **No layout shift:** reserve space; set initial hidden state in CSS so there is no flash of visible content before the animation starts.
- **Progressive enhancement:** content must be visible and usable with JS disabled; fall back gracefully where `backdrop-filter`, `animation-timeline` or View Transitions are unsupported.
- **Mobile:** replace hover effects with tap/press equivalents; use gyroscope or touch for tilt only when asked; keep 3D scenes lightweight (compress models, lazy-load Three.js).
- **Libraries:** prefer CSS and the Web Animations API first; use GSAP, Three.js, Lottie or Rive only when the effect needs them, and load them lazily from the project's package manager.
- **Cleanup:** remove listeners and observers on unmount; dispose Three.js geometries and Flutter controllers.
- **Security/privacy:** no external tracking scripts; vendor libraries locally or use pinned versions.
- **Consistency:** pick one motion style per project (for example subtle/corporate or playful/bold) and reuse the same durations and easings.

## Output format
1. The reusable animation files (`animations.css`, `animations.js`, or Flutter widgets).
2. Edits applying effects to the requested sections in place.
3. A short table: section, effect, attribute or widget used.
4. One-line instructions for adding a new effect to any element.

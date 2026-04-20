# Lamborghini Scrollytelling Landing Page — Specification

## Project Overview
- **Type**: Cinematic scrollytelling landing page / interactive product reveal
- **Core**: Full-screen sticky canvas playing a 192-frame image sequence of a white Lamborghini
  supercar as it disassembles into a floating precision mechanical diagram and reassembles,
  driven entirely by scroll position.
- **Aesthetic**: Apple × Lamborghini × Formula 1 engineering — ultra-clean, minimal, cinematic,
  showroom-lighting precision.

---

## Visual & Rendering Specification

### Scene Setup
- **Background**: Deep charcoal `#050505` matching the background of every image frame. Vehicle
  appears to float in infinite dark space with no visible edges.
- **Subtle depth gradient**: `radial-gradient(ellipse at 50% 60%, #050815 0%, #050505 70%)` behind
  the hero vehicle to create depth without visible boundaries.
- **Canvas**: Full-screen, hardware-accelerated, draws the current image frame.
- **No 3D WebGL scene** — image-sequence-only approach for photorealistic quality.

### Materials & Effects
- **Cinematic lighting**: Rim highlights tracing body contours, deep shadows, controlled
  reflections on glossy white paint and carbon fiber surfaces.
- **Motion**: Eased interpolation between frames for fluid, cinematic feel (not mechanical).
  Use `requestAnimationFrame` for smooth rendering.
- **No motion blur effects** — depth suggested via lighting only.

### Color Palette
| Role              | Value                |
|-------------------|----------------------|
| Background        | `#050505`            |
| Deep shadow       | `#0A0A0C`            |
| Primary text      | `rgba(255,255,255,0.9)` |
| Secondary text    | `rgba(255,255,255,0.6)` |
| Accent blue       | `#0050FF`            |
| Metallic white    | `#FFFFFF`            |

### Typography
- **Font**: `Inter` (Google Fonts) with `font-feature-settings: 'kern' 1, 'liga' 1, 'calt' 1`
- **Fallback stack**: `-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Helvetica Neue', sans-serif`
- **Navbar**: 13px, letter-spacing 0.08em, medium weight
- **Hero headline**: `clamp(56px, 8vw, 120px)`, tight tracking `-0.03em`, bold
- **Section headlines**: `clamp(28px, 4vw, 56px)`, tracking `-0.02em`
- **Body**: `clamp(15px, 1.4vw, 18px)`, line-height 1.7, weight 300–400

---

## Navigation Bar
- **Style**: Ultra-minimal Apple glassmorphism — fixed, translucent near-black background
  `rgba(5,5,5,0.75)`, `backdrop-filter: blur(20px) saturate(180%)`
- **Fade-in**: Appears after 50px scroll with opacity transition
- **Left**: "LAMBORGHINI" wordmark — medium weight, letter-spacing 0.1em
- **Center**: Nav links — Overview | Performance | Powertrain | Aerodynamics | Interior | Specs
  (hidden on mobile hamburger)
- **Right**: CTA button "Experience the Drive" with metallic white-to-electric-blue gradient
  border glow `linear-gradient(135deg, #fff 0%, #0050FF 100%)`, subtle on resting state
- **Hover states**: 0.7 opacity, 2px underline offset animation, no heavy decoration

---

## Scroll Interaction Specification

### Sticky Container
- **Height**: `400vh` total scroll distance
- **Sticky canvas**: `position: sticky; top: 0; height: 100vh; width: 100%`
- **Progress**: `scrollY / (scrollHeight - viewportHeight)` mapped to frame index [0–191]

### Scroll Phases (mapped to frame range 0–191)

| Phase              | Scroll %   | Frame Range | Description |
|--------------------|------------|-------------|-------------|
| Hero               | 0–15%      | 0–28        | Fully assembled, dramatic rim lighting, 3/4 front angle |
| Structural Reveal  | 15–40%     | 28–76       | Hood lifts, doors shift, aero components reveal structure |
| Mechanical Reveal  | 40–65%     | 76–124      | Powertrain separates: engine, transmission, suspension, brakes |
| Exploded View      | 65–85%     | 124–162     | All systems float in symmetrical technical diagram |
| Reassembly         | 85–100%    | 162–191     | Components glide back, final hero pose |

### Frame Interpolation
- Smooth easing using `easeInOutCubic` between discrete frame indices for fluid motion.
- When scroll is exactly at a phase boundary, snap to the exact frame for crisp transitions.

---

## Text Overlay System
Each phase reveals editorial copy synchronized to scroll progress:

| Phase              | Alignment | Headline                          | Subcopy |
|--------------------|-----------|-----------------------------------|---------|
| Hero (0–15%)       | Center    | "LAMBORGHINI"                     | "Pure Performance Engineering." + "A new standard in speed, precision, and design." |
| Structural (15–40%)| Left      | "Precision aerodynamic design."   | Wind-tunnel surfaces, lightweight body, structural rigidity |
| Mechanical (40–65%)| Right     | "Engineered for peak performance."| High-output combustion, precision suspension, performance braking |
| Exploded (65–85%)  | Left/Center| "Power meets precision."          | Every component engineered for speed, balance, durability |
| Reassembly (85–100%)| Center   | "Drive the future."               | "Designed for performance. Crafted for dominance." + CTAs |

### Text Animation
- Fade in/out with `opacity` transitions (0→1 over 5% scroll, 1→0 over 5% scroll)
- Slight Y translate (20px→0) synchronized with fade-in
- Headlines use `text-shadow: 0 0 60px rgba(255,255,255,0.08)` for subtle glow

---

## CTA Buttons
- **Primary**: "Experience the Drive" — gradient border, glassmorphism fill, hover glow pulse
- **Secondary**: "View Full Specifications" — minimal text link with underline slide-in hover
- Both appear only in the final reassembly phase (85–100%)

---

## Performance Specification
- **Image preloading**: Load all 192 frames progressively using `Image()` objects
- **Frame format**: WebP or AVIF preferred; fallback PNG
- **Memory management**: Only keep current frame in memory; previous/next frames prefetched
- **Rendering**: `requestAnimationFrame` loop, canvas `2d` context, `imageSmoothingEnabled = true`
- **Responsive**: Canvas resizes to `window.innerWidth × window.innerHeight`, images cover/contain
- **Low-memory fallback**: Reduce to every-2nd-frame if memory pressure detected
- **FPS target**: 60fps on modern hardware, graceful degradation on mobile

---

## Acceptance Criteria
- [ ] Page loads with dark background, no flash of unstyled content
- [ ] Scroll journey of 400vh fully animates the 192-frame sequence
- [ ] Canvas stays sticky and fills the viewport throughout
- [ ] All 5 phases display synchronized editorial copy with fade transitions
- [ ] Navbar is visible, glassmorphic, and fades in after scroll
- [ ] CTA buttons appear in reassembly phase and have hover glow effects
- [ ] Performance: smooth 60fps animation with no jank
- [ ] Responsive: works on mobile (canvas scales correctly)
- [ ] No console errors

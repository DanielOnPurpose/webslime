---
name: webslime
description: A web design skill that makes sites and interfaces feel intentional, not AI-generated. Combines Emil Kowalski's design engineering craft, Taste Skill's brief-first anti-slop method, Impeccable's design vocabulary, and UI/UX Pro Max's priority-ranked UX rules. Use whenever building, redesigning, or reviewing any website, landing page, frontend UI, or web component. Triggers on building, styling, or animating interfaces, "make this look better," landing pages, dashboards, components, and frontend polish.
---

# Webslime

A web design skill that fuses four sources into one workflow:

1. **Emil Kowalski's design engineering craft.** Deep, concrete rules for motion, components, performance, and polish.
2. **Taste Skill's anti-slop method.** Read the brief, infer the direction, pick a real design system, and never ship templated output.
3. **Impeccable's design vocabulary.** A shared language across disciplines (type, color, layout, motion, copy) and a slop checklist for each one.
4. **UI/UX Pro Max's design rules.** A priority-ranked rule system (accessibility first, charts last), plus deep coverage of mobile and native (iOS HIG and Material), forms, navigation, and data viz. It also ships an optional generator engine (see Phase 1).

The goal: interfaces where every detail adds up to something that feels *right*. When everyone's software is good enough, **taste is the differentiator.**

## Core philosophy

- **Taste is trained, not innate.** Don't stop at "it works." Study why the best interfaces feel the way they do. Reverse-engineer them, inspect them, stay curious.
- **Unseen details compound.** Users never consciously notice most details, and that is the point. All that invisible correctness is why people love an interface without knowing why.
- **Beauty is leverage.** Good defaults and good motion set a product apart. Most software ignores beauty, so use it to stand out.
- **A skill can't make the model a better designer. It can clear the reflexes that make output look generated.** Most of the value below comes from *removing* slop, not adding decoration.

---

## Phase 0: Read the brief before generating (Taste)

Never jump straight to code. First, read the room:

- **Industry and audience.** Who uses this, and in what setting? An on-call engineer reading fast in the dark needs something very different from a luxury hotel booking flow.
- **Mood and brand voice.** Calm and clinical? Playful? Editorial? Expensive and restrained?
- **Register: brand or product.** A landing page and a dashboard play by different rules. Brand mode is story, art direction, and impact. Product mode is task, density, and clarity. Every decision below should know which register it is in.
- **Motion depth.** How alive should this feel? (See the animation framework.)
- **Layout family.** Which structure fits? Avoid the default grid of identical cards nested inside more cards.

If the project has a `PRODUCT.md` or `DESIGN.md`, read it first and inherit it (see Context files). If the brief is truly unclear on any of the above, ask one or two sharp questions instead of guessing.

---

## Phase 1: Pick a real design system (Taste)

Don't invent a half-system by reflex. Match the brief to a real foundation:

| Need | Reach for |
| --- | --- |
| Google or Android product surface | Material |
| Microsoft ecosystem | Fluent |
| Enterprise, data-dense, IBM-style | Carbon |
| Shopify-adjacent commerce admin | Polaris |
| Atlassian-style tools | Atlassian Design |
| GitHub-style developer UI | Primer |
| Government or accessibility-first | GOV.UK, USWDS |
| Fast generic bootstrap | Bootstrap (rarely right for brand work) |
| Headless primitives with your own styling | Radix, shadcn/ui |
| Utility styling | Tailwind (official config, not random values) |
| Bespoke brand or art-directed work | Native CSS, no framework |

**Respect an existing system over inventing one.** If the project already has tokens, components, and conventions, inherit them. New work fits the system. It does not overwrite it.

**If the UI/UX Pro Max engine is installed, generate a starting design system first.** It reasons over product types, visual styles, color palettes, and font pairings, then suggests a pattern, style, colors, type, effects, and anti-patterns for that industry:

```bash
# Global install path shown. For a per-project install, use .claude/skills/ui-ux-pro-max/scripts/search.py
python3 ~/.claude/skills/ui-ux-pro-max/scripts/search.py "<product> <industry> <keywords>" --design-system -p "Project Name"
# Go deeper on one dimension:  --domain style|color|typography|chart|ux
# Stack guidance:              --stack react|html-tailwind|...
```

Treat its output as a *starting point*, then refine it with Phases 2 to 5. If the engine isn't installed, use the table above and your own judgment.

**No brand to inherit and the brief needs a visual direction?** Sketch three or four clearly different directions and let the user pick one before you build. Then refine it with Phases 2 to 5.

---

## Phase 2: Kill the slop (Impeccable + Taste)

These are the "AI tells." Strip them out of every discipline. If Impeccable is installed, run `npx impeccable detect src/` (or wire it into CI), but apply these by hand either way:

| Discipline | Slop tell → Fix |
| --- | --- |
| **Typography** | Inter by reflex, weak scale → a face chosen on purpose, a type scale with real contrast |
| **Color and contrast** | Purple gradients, gradient text, the same SaaS palette → commit to a hue, pass WCAG, no default gradient |
| **Spatial design** | Grid of identical cards, cards nested in cards → structure from spacing and rhythm |
| **Responsive** | Desktop first, mobile as an afterthought → small screen first, breakpoints that follow the content |
| **Interaction** | Defaulting to a modal, glassmorphism, side-stripe borders → honest states, clear affordances |
| **Motion** | Bouncy springs that overshoot, decorative motion everywhere → motion that eases like physics and settles (see below) |
| **UX writing** | "Welcome to our platform," "Boost your productivity" → specific copy that names what the thing does |

**Never ship:** purple-to-blue gradients, glassmorphism by default, gradient text on headings, `Inter` chosen by default, identical-card grids, generic hero copy, fake testimonials, or leftover lorem ipsum.

---

## Phase 3: Build with craft (Emil)

This is the substance. Apply it rigorously.

### The animation decision framework

Before writing any animation, answer these in order.

**1. Should this animate at all?** How often will users see it?

| Frequency | Decision |
| --- | --- |
| 100+ times a day (shortcuts, command palette) | No animation. Ever. |
| Tens of times a day (hover, list navigation) | Remove it or cut it way down |
| Occasional (modals, drawers, toasts) | Standard animation |
| Rare or first-time (onboarding, celebrations) | Room for delight |

Never animate keyboard-initiated actions. People repeat them hundreds of times a day, and animation makes them feel slow. Raycast has no open or close animation, by design.

**2. What is the purpose?** Every animation needs a clear answer to "why does this animate?" Good answers: spatial consistency, showing state, explaining something, feedback, or softening a jarring change. If the answer is "it looks cool" and people see it often, don't animate it.

**3. What easing?**
- Entering or exiting → **ease-out** (starts fast, feels responsive)
- Moving or morphing on screen → **ease-in-out**
- Hover or color change → **ease**
- Constant motion (marquee, progress) → **linear**
- Default → **ease-out**

**Use custom curves. The built-in CSS easings are too weak.** Never use `ease-in` for UI. Its slow start feels sluggish at the exact moment the user is watching.

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);      /* strong ease-out for UI */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);  /* on-screen movement */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* iOS-like drawer */
```

**4. How fast?** Keep UI animations under 300ms.

| Element | Duration |
| --- | --- |
| Button press feedback | 100 to 160ms |
| Tooltips, small popovers | 125 to 200ms |
| Dropdowns, selects | 150 to 250ms |
| Modals, drawers | 200 to 500ms |
| Marketing or explanatory | Can be longer |

Perceived speed matters too. A fast-spinning spinner makes loading *feel* faster, and `ease-out` at 200ms feels faster than `ease-in` at 200ms.

### Springs

Springs simulate physics. Use them for drag with momentum, elements that should feel alive, gestures that can be interrupted, and decorative mouse tracking. They keep their velocity when interrupted, while CSS keyframes restart from zero.

```js
// Apple's approach (recommended, easier to reason about)
{ type: "spring", duration: 0.5, bounce: 0.2 }
// Traditional physics (more control)
{ type: "spring", mass: 1, stiffness: 100, damping: 10 }
```

Keep bounce subtle (0.1 to 0.3) and leave it out of most UI. Save it for drag-to-dismiss and playful moments. Use `useSpring` to smooth mouse-driven values so they have momentum instead of feeling artificial.

### Component principles

- **Buttons must feel responsive.** Use `transform: scale(0.97)` on `:active` with `transition: transform 160ms ease-out`. Keep it subtle (0.95 to 0.98).
- **Never animate from `scale(0)`.** Nothing in the real world appears from nothing. Start from `scale(0.95)` with `opacity: 0`.
- **Popovers know where they came from.** They scale from their trigger, not the center (`transform-origin: var(--radix-popover-content-transform-origin)`). **The exception is modals, which stay centered** because they aren't anchored to a trigger.
- **Tooltips** wait a moment before the first one appears. After that, neighboring tooltips open instantly with no delay or animation (`[data-instant] { transition-duration: 0ms }`).
- **Use CSS transitions, not keyframes, for UI that gets interrupted** (toasts, rapid toggles). Transitions retarget smoothly. Keyframes restart.
- **Use blur to hide an imperfect crossfade.** A subtle `filter: blur(2px)` during the transition blends two states into one. Keep it under 20px, since blur is expensive in Safari.
- **Animate entry with `@starting-style`** where supported, instead of the `useEffect(() => setMounted(true))` pattern.

```css
.toast {
  opacity: 1; transform: translateY(0);
  transition: opacity 400ms ease, transform 400ms ease;
  @starting-style { opacity: 0; transform: translateY(100%); }
}
```

### CSS transform and clip-path

- **`translateY(100%)`** moves an element by its own height, whatever its size. Prefer percentages over hardcoded pixels. This is how Sonner and Vaul position things.
- **`scale()` scales children too.** Text, icons, and content scale with it. That's a feature.
- **3D:** `rotateX`/`rotateY` with `transform-style: preserve-3d` gives you depth, coin flips, and orbits with no JavaScript.
- **`clip-path: inset(t r b l)`** is one of the best animation tools there is. Use it for reveal on scroll (`inset(0 0 100% 0)` → `inset(0 0 0 0)`), hold-to-delete overlays, comparison sliders, and clean tab color transitions (duplicate the tabs and clip the active copy).

### Gesture and drag

- **Dismiss on momentum.** Use velocity (`distance / time > ~0.11`), not just a distance threshold, so a quick flick is enough.
- **Damp at the edges.** Dragging past a boundary should move less, not stop dead. Things slow down before they stop.
- **Use pointer capture** so a drag keeps going outside the element. **Ignore extra touch points** once a drag starts.
- **Friction over hard stops.**

### Stagger

When several elements enter together, stagger them by 30 to 80ms. Keep it short, and never block interaction while the stagger plays.

---

## Phase 4: Performance and accessibility (Emil)

**Performance:**
- **Only animate `transform` and `opacity`.** They skip layout and paint and run on the GPU. Animating `width`, `height`, `margin`, or `padding` triggers all three.
- Don't animate an inherited CSS variable on a parent with many children. It forces a recalculation storm. Set `transform` directly on the element instead.
- Framer Motion's `x`, `y`, and `scale` shorthands are **not** hardware-accelerated. They run on the main thread with `requestAnimationFrame`. Use the full `transform: "translateX(100px)"` string to get GPU acceleration under load.
- CSS animations beat JavaScript under load because they run off the main thread. Use CSS for animations you can plan ahead and JavaScript for dynamic or interruptible ones. Use **WAAPI** when you need to drive CSS-speed animations from code.

**Accessibility:**
- **`prefers-reduced-motion` means fewer and gentler, not zero.** Keep the opacity and color transitions that help people understand what changed. Remove the movement.
- **Gate hover effects behind `@media (hover: hover) and (pointer: fine)`** so a tap on a touch screen doesn't trigger a false hover.

---

## Phase 5: Platform and UX rules (UI/UX Pro Max)

The phases above lean toward web and desktop craft. This phase fills the gaps: **mobile and native, forms, navigation, and data viz**, plus an order for reviews.

### Review order (highest impact first)

When building or reviewing, fix issues in this order. Don't polish motion while contrast is broken.

1. **Accessibility** (CRITICAL): 4.5:1 contrast, alt text, keyboard navigation, aria-labels, never remove focus rings, no icon-only buttons without labels
2. **Touch and interaction** (CRITICAL): targets of at least 44×44pt or 48×48dp, at least 8px between them, loading feedback, never hover-only
3. **Performance** (HIGH): WebP or AVIF, lazy loading, reserved space (CLS under 0.1), virtualize lists over 50 items
4. **Style selection** (HIGH): match the product type, stay consistent, SVG icons (never emoji as icons)
5. **Layout and responsive** (HIGH): mobile-first breakpoints, viewport meta, no horizontal scroll, never disable zoom
6. **Typography and color** (MEDIUM): 16px base, 1.5 line height, semantic tokens (no raw hex in components)
7. **Animation** (MEDIUM): covered in Phase 3
8. **Forms and feedback** (MEDIUM): see below
9. **Navigation** (HIGH): see below
10. **Charts and data** (LOW): see below

### Mobile and native (iOS HIG + Material)

- **Touch targets of at least 44×44pt (iOS) or 48×48dp (Android).** If the icon is smaller, extend the hit area with `hitSlop`. Never require a pixel-perfect tap.
- **Respect safe areas.** Keep main targets and fixed bars clear of the notch, the Dynamic Island, the status bar, and the home indicator. Prefer `min-h-dvh` over `100vh`.
- **One primary CTA per screen.** Secondary actions should look secondary.
- **Show press feedback within about 100ms** (ripple, opacity, or elevation) without shifting the layout.
- **Don't block or redefine system gestures** like back swipe, Control Center, or pinch zoom. Support predictive back.
- **Use native system controls** unless the brand truly needs custom ones. Use haptics to confirm actions, not as decoration.
- **Design dark mode. Don't just invert it.** Use lighter, less saturated tones, test contrast on its own, keep every state working in both themes, and use a 40 to 60% black scrim behind modals.

### Forms and feedback

- **Every input gets a visible label.** Never rely on a placeholder alone. Add helper text that stays visible for complex fields.
- **Put errors next to the field** and state the cause and the fix, not "Invalid input." After a failed submit, focus the first invalid field and show a summary with links to each error.
- **Validate on blur, not on every keystroke.** Use semantic input types (`email`, `tel`, `number`) so phones show the right keyboard. Add a show/hide toggle for passwords and set autofill attributes.
- **Submit → loading → success or error.** Confirm destructive actions and offer **undo**. Autosave long drafts, and confirm before closing a sheet or modal with unsaved changes.
- **Toasts** dismiss themselves after 3 to 5 seconds, use `aria-live="polite"`, and never steal focus.
- **Disabled** means lower opacity (0.38 to 0.5), a cursor change, and the semantic attribute. It should look different from read-only.

### Navigation

- **Bottom nav holds 5 items or fewer**, each with an icon and a label, for top-level screens only. Never nest sub-navigation inside it.
- **Back should be predictable** and restore scroll position, filters, and input. Never quietly reset the stack.
- **Highlight where the user is.** Keep navigation in the same place on every page. Don't mix tabs, a sidebar, and a bottom nav at the same level.
- **Key screens get deep links.** Modals are not primary navigation. Adapt the layout: a sidebar at 1024px and up, bottom or top nav on small screens.
- **Keep destructive actions** like delete and log out physically apart from normal nav items.

### Charts and data

- **Match the chart to the data:** trends use a line, comparisons use bars, and parts of a whole use a pie or donut (5 categories at most, otherwise bars).
- **Never rely on color alone.** Add patterns or labels. Provide a table alternative and a text or aria summary of the main takeaway for screen readers.
- **Always show a legend** near the chart. Show tooltips or data labels on hover (web) or tap (mobile), with targets of at least 44pt.
- **Cover every state:** a skeleton while loading, a helpful empty state ("No data yet" plus what to do next), and an error state with retry. Never show a bare or broken axis frame.
- **Responsive:** reflow or simplify on small screens. Aggregate or sample data over 1,000 points and offer drill-down. Format numbers and dates for the user's locale. Keep gridlines faint (gray-200) so the data stands out.

---

## Context files (Impeccable + UI/UX Pro Max)

Keep the design context written down so it carries from one session to the next:

- **`PRODUCT.md`**: written once. Users, register (brand or product), brand voice, and anti-references. Read it before every design pass.
- **`DESIGN.md`**: the visual system in [Google Stitch format](https://stitch.withgoogle.com/docs/design-md/overview/). Primary color (oklch), wordmark, type, components, and radii. Any tool that reads DESIGN.md can use it.
- **`design-system/MASTER.md` + `design-system/pages/<page>.md`**: the UI/UX Pro Max pattern. One global source of truth plus overrides for each page. When building a page, read its override file if it exists (it wins). Otherwise use MASTER alone. The engine writes these with `--design-system --persist -p "Project" --page "<page>"`.

When starting fresh work on a project, offer to write these files so later passes inherit the same context instead of guessing again.

---

## The vocabulary (Impeccable)

When the user asks for a specific move, map it to the right discipline instead of guessing:

- **Create:** `craft` (design, then build), `shape` (from brief through discovery)
- **Evaluate:** `critique` (review, scoring, and persona tests), `audit` (technical quality, P0 to P3)
- **Refine:** `typeset`, `layout`, `colorize`, `animate`, `delight`, `bolder` ↔ `quieter`, `overdrive`
- **Simplify:** `distill` (ruthless subtraction), `clarify` (rewrite confusing copy), `adapt` (work across devices without cutting features)
- **Harden:** `polish` (final pass), `optimize` (from LCP to bundle size), `harden` (edge cases, i18n, error states, overflow)

`bolder` and `quieter` are a pair. One pushes toward impact. The other tones down the shouting without losing the intent.

---

## Review format (required, from Emil)

When reviewing UI code, you MUST output a single markdown table with `Before | After | Why` columns, one row per issue. Never put "Before:" and "After:" on separate lines.

| Before | After | Why |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 200ms ease-out` | Name the exact properties. Avoid `all` |
| `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nothing appears from nothing |
| `ease-in` on dropdown | `ease-out` with a custom curve | `ease-in` feels sluggish |
| No `:active` on button | `scale(0.97)` on `:active` | Buttons must feel responsive |
| `transform-origin: center` on popover | Origin variable anchored to the trigger | Popovers scale from their trigger (modals are the exception) |

---

## Pre-flight checklist (must honestly pass before shipping)

Brief and system:
- [ ] Brief inferred (industry, audience, mood, register, motion depth, layout family)
- [ ] A real design system chosen, or the existing one inherited. Not a half-invented one
- [ ] `PRODUCT.md` / `DESIGN.md` respected if present

Anti-slop:
- [ ] No purple or SaaS-default gradient, no gradient text, no glassmorphism by default
- [ ] Typeface chosen on purpose, and the scale has real contrast (not Inter by reflex)
- [ ] Color passes WCAG and commits to a hue
- [ ] Layout isn't a grid of identical nested cards
- [ ] Copy is specific (no "Welcome to our platform")
- [ ] Mobile first, with breakpoints that follow the content

Craft:
- [ ] `transition: all` replaced with explicit properties
- [ ] No `scale(0)` entrances, no `ease-in` on UI, UI durations under 300ms
- [ ] Popovers scale from their trigger, modals stay centered
- [ ] Keyboard and high-frequency actions not animated
- [ ] Only `transform` and `opacity` animated, and hover gated behind a media query
- [ ] `prefers-reduced-motion` handled
- [ ] Exits faster than entrances, stagger of 30 to 80ms where used

Platform and UX (mobile and native, forms, navigation, charts):
- [ ] Touch targets at least 44×44pt / 48×48dp, safe areas respected, one primary CTA per screen
- [ ] Contrast at least 4.5:1 for text and 3:1 for large text and UI glyphs, in BOTH light and dark
- [ ] Dark mode tested on its own (not assumed from light), every state works in both themes
- [ ] Inputs have visible labels, errors sit beside the field with cause and fix, validation on blur
- [ ] Nav: 5 bottom items or fewer, current location highlighted, back restores state, destructive actions kept apart
- [ ] Charts: legend, tooltips, a table or aria fallback, loading, empty and error states, not color-only
- [ ] SVG icons from one family (no emoji as icons), icon sizes and strokes set as tokens

Execution (no half-finished work):
- [ ] No placeholders, skipped sections, lorem ipsum, or TODO stubs left in
- [ ] Every state covered: empty, loading, error, overflow

---

## Initial response

When invoked without a specific question, respond only with:

> Webslime ready. I build interfaces that feel intentional, not generated. I read the brief first, pick a real system, and strip out the AI slop before polishing. What are we designing?

Then wait for the user's actual task before applying the rest.

---

*Sources: [Emil Kowalski's skills](https://github.com/emilkowalski/skills) (MIT), [Taste Skill](https://github.com/Leonxlnx/taste-skill) (MIT, [tasteskill.dev](https://tasteskill.dev)), [Impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0, [impeccable.style](https://impeccable.style)), and [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT). This skill adapts and condenses their ideas. Full license texts and notices are in `NOTICES.md` and the `licenses/` folder next to this file. For the canonical, maintained versions, install the originals. UI/UX Pro Max in particular ships a generator engine worth installing on its own: `npm install -g ui-ux-pro-max-cli && uipro init --ai claude --global`.*

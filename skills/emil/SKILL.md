---
name: emil
description: Routes to the right Emil Kowalski skill. Use when building, animating, reviewing, or polishing UI; for color, type, surfaces, forms, or marketing pages; before a UI launch; for naming a UI concept; or when the user names Emil.
---

Every `emil-*` skill except `emil-design-eng` comes from Emil's course and installs separately through `tools/install-course-skills`. Every other skill ships with this repo.

Find each skill below in this order, and read the first SKILL.md that exists in full:

1. A course skill: `~/.claude/skills/<name>/SKILL.md` or `~/.codex/skills/<name>/SKILL.md`.
2. Its free version, the same name without `emil-`: `emil-animate` falls back to `../animate/SKILL.md`.
3. Neither exists: skip it.

`emil-design-eng` and names without `emil-` are at `../<name>/SKILL.md` from this file.

For a whole app or product, run the playbook at `../poteto-mode/playbooks/autopilot-design.md`. For a single task, pick every skill whose entry matches it. If two entries both match and you can't choose, or you need their order, read **emil-ask-emil**.

## Foundation

- **emil-design-foundations.** The layout or hierarchy is wrong: spacing, alignment, button hierarchy, empty states, microcopy.
- **emil-typography.** The text itself: fonts, type scales, line length, wrapping, truncation.
- **emil-color.** Picking or auditing color values: OKLCH palettes, scales, dark-mode values, contrast.

## Build

- **emil-animate.** Web motion, new or wrong: whether to animate, easing, duration, springs, enter and exit.
- **emil-animate-expo.** Any motion in React Native or Expo: gestures, haptics.
- **emil-gestures.** Web drag, swipe, fling, hold, and sheet interactions that track the finger 1:1 and stay interruptible.
- **emil-choreograph.** Several elements moving together: staggers, sequences, hero entrances, view swaps.
- **emil-apple-design.** Apple-style fluid UI: springs, gestures, materials, typography.
- **emil-surfaces.** Shadows, borders, gradients, elevation, and their dark-mode versions.
- **emil-component-design.** The props API of a reusable React component.
- **emil-forms-and-inputs.** Forms, inputs, buttons, validation, submit behavior.
- **emil-marketing-pages.** Landing pages, blogs, docs sites, changelogs.
- **emil-mobile-native.** A web app that must feel installed on a phone: 100vh, input zoom, tap highlights, the notch, the software keyboard, PWAs.
- **emil-ui-research.** Before building, how the best products and open-source components solve a UI question, measured and turned into one recommendation.
- **emil-prototype.** Several versions of a UI piece to flip between, before the design is decided.
- **emil-get-creative.** Only a mood or vibe, no spec: research the visual language, then build a generator.
- **emil-build-a-tool.** Re-prompting keeps missing an artifact: build the small tool that produces it.
- **emil-ask-sonner.** Setting up or troubleshooting Sonner toasts.
- **emil-pick-ui-library.** Choosing a library for a frontend job.
- **write-swift.** Writing, reviewing, or migrating Swift.
- **emil-design-system-setup.** A design system agents can build from: DESIGN.md, component metadata, lint rules, a validator.

## Review and fix

- **emil-design-eng.** The general taste reference for UI craft.
- **emil-ui-polish.** The layout is right but feels unfinished: rendering, states, hit areas, layout shift. Fixes it.
- **emil-ui-review.** Findings on a UI diff or generated component, ranked by harm. Reports only.
- **emil-interaction-details.** It works but feels off in the hand: tooltip delays, drag thresholds, velocity, hover intent, timers.
- **emil-interrupt-ui.** Motion that jumps, restarts, or blocks when interrupted halfway.
- **emil-fix-layout-shift.** Content that jumps on load or after a click.
- **emil-review-animations.** Reviewing a diff or file of animation code.
- **emil-remove-animations.** The interface has too much motion. Only subtracts.
- **emil-ask-lapse.** Seeing what an animation does frame by frame with Lapse.
- **animation-performance.** Motion that drops frames.
- **emil-performance.** Slow UI beyond motion: long lists, loading, fonts and images, re-renders, layout shift.
- **emil-touch-and-accessibility.** Someone is locked out: tap targets, focus, keyboard, screen readers, reduced motion.
- **emil-unslop-design.** A screen that looks AI-generated or generic.
- **emil-break-ui.** Stress-testing one component with worst-case data.

## Audit

- **emil-improve-animations.** Auditing a whole codebase's motion. Read-only.
- **emil-find-animation-opportunities.** Finding places that don't animate but should. Read-only.
- **emil-design-system-review.** What an existing design system is missing before agents can build from it.
- **emil-kitchen-sink.** The whole design system rendered on one page.
- **emil-prep-for-prod.** Sweeping the whole app before a launch, then fixing what a diff can fix.

## Vocabulary

- **emil-animation-vocabulary.** The name of a motion effect.
- **emil-design-vocabulary.** The name of something you can see, or the right word between near-synonyms.
- **emil-engineering-vocabulary.** The name of a frontend behavior or pattern.

## Beyond the interface

- **emil-unslop-code.** Code that reads as AI-generated.
- **emil-unslop-writing.** Prose that reads as AI-written.
- **emil-learn-taste.** Turning the user's design corrections from a session into rules.
- **emil-package-my-work.** Short videos of UI and motion work.
- **emil-writing-skills.** Writing a SKILL.md, or fixing one agents ignore.
- **emil-borrow-a-brain.** Turning someone's published work into a skill that answers as they would.
- **emil-product-thinking.** Whether a product idea deserves building, tested by interview.

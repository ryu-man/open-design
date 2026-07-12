---
name: terminal-design-system
description: Apply the Monochrome Intelligence Terminal design system to dense operational interfaces.
user-invocable: true
---

# Terminal Design System

## What is inside

Read `README.md`, `DESIGN.md`, `colors_and_type.css`, and the focused `preview/` cards before designing. Use `ui_kits/app/` as the applied shell reference and `system/kit.dark.html` for component posture.

## Source context

The system is extracted from `context/input-DESIGN.md`; no live source or repository was available.

## When to use this skill

Use it for telemetry, agent consoles, execution logs, monitoring, scanners, and other interfaces where live data is the primary visual signal.

## How to use

Load `colors_and_type.css`. Start with `--ink-000`, use `--text-muted` for dormant telemetry, and reserve `--signal-peak` for the current truth. Use zero-radius panels, 1px rules, 4px spacing increments, tabular numerals, and terse uppercase machine language. Pair every semantic tint with a sign or state word.

## Design system highlights

Geist Mono with system fallbacks; 42px display-xl; 4px base / 8px rhythm; 48px command header; 36px panel header; 28px ticker rail; no shadows, decorative imagery, emoji, icon libraries, saturated accents, or invented metrics.

## Provenance

Formalized by Open Design from candidate fb84a3ca-2474-4fe1-8836-c137273ccb48.

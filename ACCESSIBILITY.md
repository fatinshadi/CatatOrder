# Accessibility — CatatOrder

CatatOrder aims to meet **WCAG 2.2 Level AA**. If something is hard to use, please tell me at [GitHub issues/contact — placeholder] and I will try to fix it.

## What was checked

- **Structure**: one `<h1>`, logical heading order (h1 → h2 → h3 in dialogs), `<nav>`, `<main>`, `<footer>` landmarks, all sections labelled with `aria-labelledby`.
- **Skip link**: "Skip to main content" is the first focusable element and becomes visible on focus.
- **Keyboard**: all actions are real `<button>`/`<a>` elements, reachable and operable with Tab / Shift+Tab / Enter / Space. Dialogs trap Tab, close with Esc, move focus in on open, and return focus to the triggering button. The skip link works with Enter.
- **Focus visibility**: 3px purple outline with 2px offset on every focusable element, in light and dark mode. No outlines removed.
- **Screen readers**: icon-only buttons (dark mode, GitHub, LinkedIn, +/−, thumbnail remove) have `aria-label`s. Decorative sparkles and SVGs are `aria-hidden`. Paid/Unpaid tags use `aria-pressed` plus a full spoken label ("Order 12, paid. Press to mark unpaid"). Attachment images have alt text ("Payment proof 1 for order 12"). Quantity inputs are labelled "Quantity of [product]". Dashboard count-up animations hide intermediate values from assistive tech and announce only the final value. Order saves and status changes are announced via a polite live region; validation errors use `role="alert"` and move focus to the first error.
- **Dialogs**: `role="dialog"` + `aria-modal="true"` + `aria-labelledby` pointing at each dialog's own title.
- **Colour contrast** (verified against WCAG ratios): body text 8.9:1 light / 9.5:1 dark; muted text 4.9:1 / 5.6:1; accent purple 4.5:1+ / 7:1; borders and icons ≥3:1. Amber is used only for the Unpaid tag with 6:1+ text contrast. Paid/Unpaid always carry text, never colour alone. `prefers-contrast: more` strengthens greys further.
- **Motion**: all animation, the twinkling background and count-up effects are disabled under `prefers-reduced-motion: reduce`.
- **Size/layout**: tap targets ≥44×44px; the viewport is zoomable (no `user-scalable=no`); all text uses rem/clamp units; no horizontal scrolling at 320px; long words and totals use `overflow-wrap: anywhere` so text-spacing overrides don't clip.
- **Forms**: every input has a visible `<label>` linked with `for`/`id`; required fields are marked with "(required)" text, not just an asterisk; errors are plain text next to the form and linked via `aria-describedby`.

## Known gaps

- The file inputs ("Attach proof", "Restore backup") are hidden and triggered by button clicks — works with keyboard and most screen readers, but the OS picker itself is outside the app's control.
- The "Terms" and "Accessibility" dialogs link to contact details that are placeholders until real links are added.
- Automated contrast checks were done on the main colour pairs by hand calculation, not with a full audit tool; a targeted run with axe or Lighthouse is recommended before final submission.
- The service worker page (offline mode) was not separately tested with a screen reader.

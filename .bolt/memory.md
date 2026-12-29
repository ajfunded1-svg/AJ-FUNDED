# Project memory

## Product intent & audience

- "AJ-FUNDED" — a static single-page site exported from Claude; owner wants it preserved exactly, no modifications.
- Audience appears to include English and Arabic speakers (bilingual EN/عربي toggle).
- Site structure: home page linking to Mentorship and Premium Channel pages; contact via Telegram/Instagram buttons — suggests a trading/funding mentorship or education brand.

## Brand personality & voice

- Not yet inferred; original content is authoritative and must not be altered.

## Visual design & UX direction

- Self-contained `index.html`: all HTML, CSS, JS inline; no build step.
- Features: EN/Arabic language toggle, automatic dark mode, top-menu page navigation, Telegram/Instagram contact buttons.

## Decisions, constraints & rationale

- Hard constraint: no redesign, rewrite, refactor, or modification of any original source files (HTML, CSS, JS, fonts, colors, layout, content).
- Added only a minimal `package.json` support file so the Bolt preview server could launch; website itself untouched.
- No auth or secrets present in this static site.

## Open questions & assumptions

- Assumption: site is final as-is; user may later want to publish/deploy unchanged.
- Unknown: whether future edits will be allowed (currently prohibited) — clarify before any changes.
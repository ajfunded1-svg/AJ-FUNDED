# Project memory

## Product intent & audience

- "AJ-FUNDED" — a static single-page site (originally exported from Claude); trading/funding mentorship or education brand.
- Audience includes English and Arabic speakers (bilingual EN/عربي toggle).
- Site structure: home page linking to Mentorship and Premium Channel pages; contact via Telegram/Instagram buttons.

## Brand personality & voice

- Original content is authoritative for tone/wording; edits are made minimally and only where the user requests.

## Visual design & UX direction

- Self-contained `index.html`: all HTML, CSS, JS inline; no build step.
- Features: EN/Arabic language toggle, automatic dark mode, top-menu page navigation, Telegram/Instagram contact buttons.
- Pricing UI pattern: old price shown struck-through next to the discounted price, in both languages.

## Decisions, constraints & rationale

- Earlier hard constraint "no modifications" was lifted for this edit; the user requested (and received) a price change — future targeted edits appear allowed, but keep changes minimal and preserve everything else.
- Mentorship price updated from $1,000 to $600 (user's 40% discount), with the old $1,000 shown struck-through in both EN and Arabic versions.
- Premium Channel price remains $150/month — user confirmed no other changes.
- Added only a minimal `package.json` support file for the Bolt preview server; nothing else added.

## Open questions & assumptions

- Assumption: user may later want to publish/deploy the site; deployment target unknown.
- Whether further pricing/content edits are coming is unknown — await explicit requests.
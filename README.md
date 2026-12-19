# Glass Event App — UI Design

Mobile UI design for an events app (discover events, book and keep tickets). It goes from grey wireframes to a dark, frosted-glass visual direction.

**Live screens:** https://saheriqbaldev-prog.github.io/event-app-ui/

| Home | Discover | Event detail | Saved tickets |
|---|---|---|---|
| ![Home](screenshots/glass-v2-main.webp) | ![Discover](screenshots/glass-v2-discover.webp) | ![Event](screenshots/glass-v2-event.webp) | ![Saved](screenshots/glass-v2-saved.webp) |

## What's inside

- `v2/` — the glass visual direction: Home, Discover, Event detail, Saved tickets, Profile, plus the two wireframes
- `v1/` — the first pass: Home and Profile in solid dark, with wireframes
- `index.html` — a gallery page that shows every screen side by side

Each screen is a 390 × 844 phone artboard. The `_runtime/` folder only makes the screens run in a browser; it is not part of the design.

## Run locally

The screens need a local web server (some browsers block their scripts on `file://`):

```
npx serve .
```

Then open http://localhost:3000.

Designed by Saher Iqbal.

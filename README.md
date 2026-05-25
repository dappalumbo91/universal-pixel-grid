# Universal Pixel Grid System

**A clean, mathematical first-principles approach to web layouts.**

Locked directly to the device's native real pixel grid. Exact pixel math for positioning. Automatic live re-synchronization on any change (resize, rotate, zoom, orientation). No more fighting the viewport abstraction as the default.

## The Core Idea

Modern web development splits reality into two grids:
- The device's actual pixel grid (what the hardware and browser already know)
- The abstract, resizable viewport the browser hands to the page

This forces endless Flexbox, Grid, percentages, media queries, and JavaScript hacks even for simple tasks like centering a div. In 2026 this feels unnecessary.

**The Universal Pixel Grid** treats the device's real pixel coordinates as the single source of truth. Every element is positioned with simple, exact math:

```js
left = (screenWidth - elementWidth) / 2
top  = (screenHeight - elementHeight) / 2
```

The system automatically re-syncs when anything changes. Layouts become deterministic, pixel-perfect, and trivially understandable by both humans and AI vision models.

## Why This Matters

- **For developers**: Replaces years of specialized CSS knowledge with clean, auditable math. AI coding tools can generate layouts instantly instead of wrestling abstractions.
- **For users**: Rock-solid, consistent layouts across every device with zero calibration weirdness.
- **For AI**: Screenshots become structured data (known coordinates + size + explicit z-depth). Huge win for local vision models and agentic systems.
- **Philosophy**: Strip away accidental complexity. Design on the real display grid, not a pretend viewport.

## Live Prototype

Open `index.html` in any browser (desktop or mobile). 

- Resize the window or rotate your device
- Watch every element instantly re-calculate using pure pixel mathematics
- Click **Add Element** to see new components positioned with the same system
- Try the **Full Screen Demo** button for the purest experience

The demo uses a self-contained HTML + Tailwind + vanilla JS implementation. No build step required.

## Current Status

This is a working proof-of-concept (v0.1). It demonstrates:
- Exact mathematical positioning on a universal pixel grid surface
- Live metrics showing device screen, DPR, effective pixels, and viewport
- Automatic re-sync via ResizeObserver + orientationchange + window resize
- Explicit depth/layer ordering (z-index)
- Easy extension (add elements with pixel math)

It approximates the vision in pure client-side code today. A native browser implementation or lightweight framework would make this even more powerful.

## Next Steps & Ideas

- Turn into a small JS library / Web Components (`<pixel-grid>`, `<pixel-layer>`)
- Framework integrations (React, Svelte, etc.)
- Explore native CSS / browser proposal angles
- Add sub-pixel precision, snapping, or fluid-inspired spacing rules
- GitHub Pages live demo
- Deeper integration with local AI systems for automatic layout generation

## Philosophy Alignment

This system favors zero unnecessary abstraction layers, exact mathematical traceability, and device-native truth — principles that echo rigorous, parameter-free modeling in other domains.

---

Built as a rapid prototype in collaboration with Grok. 

**Repo created:** May 2026

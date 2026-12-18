# Media credits

Every photo, video or other third-party file used on this site is listed here with its source, author and licence.

## Brand assets (owned by The Lock)

| File | Source | Author | Licence |
|---|---|---|---|
| `assets/img/logo.webp`, `assets/img/logo-mark.webp`, `assets/img/logo-mark.png`, `assets/img/favicon.png` | The Lock's own logo (previously embedded in `index.html`; originals: `TheLockLogo.png`, `TLockLogo.png`) | The Lock | Owned by The Lock |
| `assets/img/og-image.jpg` | Made for this site from The Lock's logo and business details. Contains no stock media. | AAA Digital Labs | Owned by The Lock |

## Stock photos

**Status: not yet downloaded.** Pexels blocks automated downloads from the build environment, so each file below has to be downloaded by hand from its page.

Before you download each one:

1. Open the page and check that the photo shows what the "Shows" column says.
2. Check that it is marked **Free** under the Pexels licence (https://www.pexels.com/license/).
3. Check that it has **no visible brand names or logos** and **no identifiable people**.
4. Note the photographer's name. It is shown on the page and goes in the "Author" column.

Then save the original into `assets/originals/` under the name given, and convert it to the WebP sizes listed. "800 + 1600" means two files: `<name>-800.webp` and `<name>-1600.webp`. Images should be under 250 KB each.

Rows marked **PICK** had no clean, suitable match in search: the results were rusty, antique or off-topic. Choose one from the search link instead.

| Slot | Save as | Sizes | Page | Shows | Author |
|---|---|---|---|---|---|
| Hero (desktop + mobile) | `assets/img/hero-1600.webp`, `assets/img/hero-800.webp` | 1600×1067, 800×1067 (portrait crop) | https://www.pexels.com/photo/metal-handle-on-wooden-door-5428358/ (alternative: https://www.pexels.com/photo/close-up-of-the-handle-of-a-door-10719647/) | Metal handle on a wooden front door | [fill in] |
| Product: Door locks | `assets/img/products/door-locks.webp` | 800×600 | https://www.pexels.com/photo/keys-inserted-in-the-lock-of-a-door-7641991/ | Silver handle with keys in the lock | [fill in] |
| Product: Glass | `assets/img/products/glass.webp` | 800×600 | https://www.pexels.com/photo/glass-door-and-wall-of-a-building-11128438/ | Glass door and glass wall | [fill in] |
| Product: Hinges | `assets/img/products/hinges.webp` | 800×600 | **PICK** from https://www.pexels.com/search/door%20hinge/ (clean, not rusty) | Door hinge close-up | [fill in] |
| Product: Door hooks | `assets/img/products/door-hooks.webp` | 800×600 | **PICK** from https://www.pexels.com/search/door%20hook/ or https://www.pexels.com/search/door%20stop/ | Door hook / door holder | [fill in] |
| Product: Related items | `assets/img/products/related-items.webp` | 800×600 | https://www.pexels.com/photo/metal-screws-and-bolts-9966689/ | Metal screws and bolts | [fill in] |
| Gallery 1 (large) | `assets/img/gallery/lever-handle-*.webp` | 800 + 1600 | https://www.pexels.com/photo/antique-brass-door-handle-on-frosted-glass-door-37596022/ | Brass handle on a frosted glass door | [fill in] |
| Gallery 2 | `assets/img/gallery/door-lock-*.webp` | 800 + 1600 | https://www.pexels.com/photo/silver-door-knob-and-deadbolt-285669/ | Door knob and deadbolt | [fill in] |
| Gallery 3 | `assets/img/gallery/keys-cylinder-*.webp` | 800 + 1600 | https://www.pexels.com/photo/lock-barrel-28119421/ | Lock cylinder and key (macro) | [fill in] |
| Gallery 4 | `assets/img/gallery/hinge-*.webp` | 800 + 1600 | **PICK** from https://www.pexels.com/search/hinges/ | Door hinge | [fill in] |
| Gallery 5 | `assets/img/gallery/door-stopper-*.webp` | 800 + 1600 | **PICK** from https://www.pexels.com/search/door%20stop/ | Door stopper | [fill in] |
| Gallery 6 | `assets/img/gallery/glass-door-*.webp` | 800 + 1600 | https://www.pexels.com/photo/modern-glass-building-entrance-with-double-doors-33903294/ | Glass double doors | [fill in] |
| Gallery 7 | `assets/img/gallery/window-handle-*.webp` | 800 + 1600 | **PICK** from https://www.pexels.com/search/window%20handle/ | Window handle | [fill in] |
| Gallery 8 | `assets/img/gallery/bolts-screws-*.webp` | 800 + 1600 | https://www.pexels.com/photo/close-up-of-assorted-metal-screws-and-bolts-28700640/ | Assorted screws and bolts | [fill in] |
| Gallery 9 | `assets/img/gallery/window-glass-*.webp` | 800 + 1600 | https://www.pexels.com/photo/clear-glass-designed-house-1701402/ | House with large glass windows | [fill in] |

Gallery images are square crops (1:1). The 1600 version is used in the lightbox and can keep the original aspect ratio.

If a photo differs from the "Shows" column, update its `alt` text in `index.html` to match what it really shows.

## Video

None yet. The hero uses a still photo. A hero video can be added later (MP4 H.264, 720p–1080p, under 6 MB, 10–20 s, no audio). It would only play on large screens, and never when reduced motion is on.

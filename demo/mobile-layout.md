# Mobile layout fix

*2026-12-12T02:17:57Z by Showboat 0.6.1*
<!-- showboat-id: 6d14aed3-7fac-444b-87e7-a739966b63c2 -->

## Problem

The site had no mobile breakpoint. At 390px wide the home page rendered both social icons at their intrinsic 256×256 size, producing 465px of scroll width. On the supplychain.fail article the hard-coded 800px image produced 824px of scroll width. Both pages scrolled horizontally, and the article used justified text in a narrow column.

## Fix

- Added a 640px breakpoint in `_layouts/default.html`.
- Mobile social icons render at 56×56; desktop keeps the existing 256×256 treatment.
- The home hero is a flex column on mobile with `min-height: 100svh`, so it stays centred without clipping.
- Article images are capped at `max-width: 100%`; the hard-coded `width="800"` attribute was removed from the supplychain post.
- Mobile article text is left-aligned instead of justified.
- Nav, page spacing, misc rows and footnotes were tightened for small screens.

## Before (live site)

Captured from https://yann.software at a 390×844 viewport.

```bash {image}
![Before: home page at 390px](screenshots/mobile-layout-before-home-mobile.png)
```

![Before: home page at 390px](0c9ac05f-2026-12-12.png)

```bash {image}
![Before: article at 390px](screenshots/mobile-layout-before-article-mobile.png)
```

![Before: article at 390px](8b72f711-2026-12-12.png)

```bash {image}
![Before: misc list at 390px](screenshots/mobile-layout-before-misc-mobile.png)
```

![Before: misc list at 390px](45afefc6-2026-12-12.png)

## After

Captured from the local Jekyll build at http://127.0.0.1:4101. Desktop keeps the existing large icon treatment.

```bash {image}
![After: home page at 390px](screenshots/mobile-layout-after-home-mobile.png)
```

![After: home page at 390px](5ddc21c6-2026-12-12.png)

```bash {image}
![After: misc list at 390px](screenshots/mobile-layout-after-misc-mobile.png)
```

![After: misc list at 390px](896be424-2026-12-12.png)

```bash {image}
![After: article at 390px](screenshots/mobile-layout-after-article-mobile.png)
```

![After: article at 390px](abd5ce00-2026-12-12.png)

```bash {image}
![After: home page at 1440px](screenshots/mobile-layout-after-home-desktop.png)
```

![After: home page at 1440px](50a3e8ac-2026-12-12.png)

```bash {image}
![After: article at 1440px](screenshots/mobile-layout-after-article-desktop.png)
```

![After: article at 1440px](573bee78-2026-12-12.png)

## Verification

Measured with Playwright against the live site and the local build.

Before (live, 390px viewport):

| Page | Scroll width | Viewport | Overflow |
| --- | ---: | ---: | --- |
| `/` | 465px | 390px | Yes |
| `/misc/supplychain.fail/` | 824px | 390px | Yes |

After (local build):

| Width | `/` | `/misc/` | `/misc/supplychain.fail/` |
| ---: | --- | --- | --- |
| 320px | No overflow | No overflow | No overflow |
| 390px | No overflow | No overflow | No overflow |
| 768px | No overflow | No overflow | No overflow |
| 1440px | No overflow | No overflow | No overflow |

At 320px and 390px the social icons render at 56×56. At 768px and 1440px they keep the original 256×256 size. Article images render at 284px (320px viewport), 354px (390px), 720px (768px) and 800px (1440px), never exceeding the content width.

Build check:

```bash
BUNDLE_PATH=/home/yann/git/y-a-n-n.github.io/vendor/bundle BUNDLE_FROZEN=true bundle exec jekyll build
```

Result: build completed successfully.

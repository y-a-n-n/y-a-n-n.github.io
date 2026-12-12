# Mobile layout manual testing

## Scope

Verify that the home page, misc list and article layout work on narrow mobile screens without horizontal scrolling, while the desktop layout keeps its existing large social icons.

## Setup

```bash
bundle exec jekyll serve --port 4101
```

If port 4101 is busy, choose another port and use that in the URLs below.

## Mobile checks

1. Open Chrome DevTools and enable the device toolbar.
2. Select a 390×844 viewport (for example, iPhone 12/13/14).
3. Visit each page and confirm:
   - there is no horizontal scrollbar
   - the LinkedIn and GitHub icons are about 56×56 and fully visible
   - the home page hero stays vertically centred
   - the article image fits inside the page padding
   - article text is left-aligned rather than justified
   - the nav does not overlap the page heading

| Page | URL |
| --- | --- |
| Home | <http://127.0.0.1:4101/> |
| Misc | <http://127.0.0.1:4101/misc/> |
| Article | <http://127.0.0.1:4101/misc/supplychain.fail/> |

4. Repeat at 320px wide. Everything should still fit, with no horizontal scrolling.
5. Rotate to a short landscape viewport (for example, 844×390) and confirm the home page still scrolls cleanly and the contact text remains visible.

## Desktop checks

1. Set the viewport to 1440×900.
2. Visit the home page and confirm the social icons keep their existing large 256×256 appearance.
3. Visit the article and confirm the text is still justified and the images are centred.

## Quick automated check

With Playwright installed:

```bash
python3 - <<'PY'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    for width in (320, 390, 768, 1440):
        context = browser.new_context(viewport={"width": width, "height": 844})
        page = context.new_page()
        for path in ("/", "/misc/", "/misc/supplychain.fail/"):
            page.goto("http://127.0.0.1:4101" + path, wait_until="networkidle")
            overflow = page.evaluate(
                "document.documentElement.scrollWidth > document.documentElement.clientWidth"
            )
            print(width, path, "overflow" if overflow else "ok")
        context.close()
    browser.close()
PY
```

Expected: every line ends in `ok`.

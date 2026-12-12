# Fix broken supplychain.fail link

*2026-12-12T05:17:52Z by Showboat 0.6.1*
<!-- showboat-id: b22b9145-5a57-4257-940f-d2ee095618e3 -->

## Problem

The **Site** link in the supplychain.fail article used a relative URL: `Site: [supplychain.fail](supplychain.fail)`.

On the published article this resolved to `/misc/supplychain.fail/supplychain.fail`, which returned a GitHub Pages 404 instead of opening supplychain.fail.

## Fix

Updated the link to the absolute URL: `Site: [supplychain.fail](https://supplychain.fail/)`.

## Verification

- Before: `https://yann.software/misc/supplychain.fail/supplychain.fail` returned HTTP 404.
- After: the rendered href is `https://supplychain.fail/`, which returns HTTP 200.
- Clicking the link in the local build navigates to `https://supplychain.fail/`.
- `bundle exec jekyll build` succeeds.

## Before

The relative link led to a 404 page.

```bash {image}
![Before: broken link destination returns 404](screenshots/supplychain-link-before-404.png)
```

![Before: broken link destination returns 404](de589f28-2026-12-12.png)

## After

The Links section in the local build points at the absolute URL.

```bash {image}
![After: Links section with the fixed URL](screenshots/supplychain-link-after-article-links.png)
```

![After: Links section with the fixed URL](4e2f8f36-2026-12-12.png)

Clicking the link opens the supplychain.fail site.

```bash {image}
![After: supplychain.fail opens successfully](screenshots/supplychain-link-after-destination.png)
```

![After: supplychain.fail opens successfully](49af3a03-2026-12-12.png)

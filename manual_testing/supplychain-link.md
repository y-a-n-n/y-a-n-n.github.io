# supplychain.fail link manual testing

## Setup

```bash
bundle exec jekyll serve --port 4102
```

If port 4102 is busy, choose another port and use that in the URLs below.

## Verification

1. Open <http://127.0.0.1:4102/misc/supplychain.fail/>.
2. Scroll to the **Links** section.
3. Confirm the **Site** link points at `https://supplychain.fail/`.
   - Right-click the link and choose **Copy link address**, or inspect it in DevTools.
4. Click the link and confirm it opens <https://supplychain.fail/> instead of a 404 page.

## Automated check

```bash
python3 - <<'PY'
import urllib.request

url = "https://supplychain.fail/"
with urllib.request.urlopen(url) as response:
    print(response.status, response.geturl())
PY
```

Expected: `200 https://supplychain.fail/`.

---
name: browser-testing
description: Test and automate local web applications with Playwright. Use for checking frontend behavior, debugging UI, taking screenshots, and inspecting console or network. Prefer when a local dev server or static site needs verification.
---

# Browser Testing

Write Python Playwright scripts to drive and test web UIs.

## Choosing an approach

- **Static HTML**: Read the HTML to find selectors; write a Playwright script against file:// or a simple server.
- **Dynamic app, server not running**: Start the dev server (e.g. `npm run dev`), then run your script against the URL.
- **Dynamic app, server running**: Navigate, wait for load (e.g. `networkidle`), then inspect DOM or screenshot and implement actions from discovered selectors.

## Reconnaissance then action

1. Open the page and wait: `page.goto(url)` then `page.wait_for_load_state('networkidle')`.
2. Inspect: `page.screenshot()`, `page.content()`, or `page.locator(...).all()`.
3. Choose stable selectors (text, role, data attributes, IDs).
4. Implement clicks, typing, and assertions using those selectors.

## Pitfall

Do not inspect the DOM before the page has finished loading. Always wait for `networkidle` (or equivalent) on dynamic apps before taking screenshots or reading content.

## Playwright usage

- Use `sync_playwright()` for synchronous scripts.
- Prefer Chromium in headless mode for CI.
- Close the browser when done.
- Use `page.wait_for_selector()` or `page.wait_for_timeout()` where needed.
- Prefer `text=`, `role=`, or stable CSS/IDs over brittle layout selectors.

## Example skeleton

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto('http://localhost:5173')
    page.wait_for_load_state('networkidle')
    # ... automation
    browser.close()
```

---
sidebar_position: 19
---

# Upgrading to 1.0

Every breaking change from 0.20 to 1.0 in one place. 0.21, 0.22 and 1.0 each remove what the release before them
deprecated, and change some behavior without a warning.
[CHANGELOG.md](https://github.com/rubycdp/cuprite/blob/main/CHANGELOG.md) has the full list of each release.

Cuprite hands you Ferrum objects, `page.driver.browser` and `page.driver.current_page`, so read Ferrum's
[Upgrading to 1.0](/docs/ferrum/upgrading) too for what you call on them.

## Step by step

Go through the releases one at a time:

1. Upgrade to the next release: 0.21, then 0.22.
2. Run your suite and fix every deprecation warning, Cuprite's and Ferrum's, they name the line that made the call.
3. Read that release's part of [Changes without a warning](#changes-without-a-warning) and check your code against it.

Then upgrade to 1.0, it removes what 0.22 deprecated.

## Removed APIs

`page.driver.current_page` below is the Ferrum page of the window Capybara is switched to. Up to 0.21 the same
methods were on `page.driver.browser`.

| Removed | Use instead | Gone in |
|---|---|---|
| `Driver#body` | `html` | 0.21 |
| `Driver#back`, `Driver#forward` | `go_back`, `go_forward` | 0.21 |
| `Driver#window_handle`, `Browser#window_handle` | `current_window_handle` | 0.21 |
| `Driver#render` | `save_screenshot` | 0.21 |
| `Driver#render_base64` | `page.driver.current_page.screenshot` or `pdf` | 0.21 |
| `Driver#zoom_factor=`, `Driver#paper_size=` | `save_screenshot(path, scale:, paper_width:, paper_height:)` | 0.21 |
| `Driver#resize`, `Driver#resize_window` | `page.current_window.resize_to` | 0.21 |
| `Driver#authorize`, `Driver#basic_authorize` | `page.driver.current_page.network.authorize` | 0.21 |
| `Driver#headers`, `headers=`, `add_headers`, `add_header` | `page.driver.current_page.headers` | 0.21 |
| `Driver#cookies`, `set_cookie`, `remove_cookie`, `clear_cookies` | `page.driver.current_page.cookies` | 0.21 |
| `Driver#network_traffic`, `clear_network_traffic`, `wait_for_network_idle`, `clear_memory_cache` | `page.driver.current_page.network`, see [Network](/docs/cuprite/network) | 0.21 |
| `Driver#click` | `page.driver.current_page.mouse.click` | 0.21 |
| `Driver#scroll_to` | `page.scroll_to` | 0.21 |
| `Driver#wait_for_reload` | `page.driver.current_page.await_navigation(watch:)` | 0.21 |
| `Driver#timeout`, `timeout=`, `device_pixel_ratio`, `viewport_size` | the same methods on `page.driver.browser` | 0.21 |
| `Driver#set_proxy` | the `:proxy` option, see [Proxy](/docs/cuprite/proxy) | 0.21 |
| `Driver#restart`, `Node#browser` | `page.driver.browser.restart`, `page.driver.browser` | 0.21 |
| `Browser#visit`, `Browser#status_code` | `go_to`, `network.status` | 0.21 |
| `Node#send_key` | `send_keys` | 0.21 |
| `Node#parents` | Capybara's `ancestor` | 0.21 |
| `Node#property`, `Node#description` | `node.native.node.property`, `node.native.node.description` | 0.21 |
| `Node#attributes` | nothing | 0.21 |
| String patterns for `url_blacklist`, `url_whitelist` | Regexps | 0.21 |
| `CUPRITE_MODAL_WAIT` | nothing, dialogs are found as soon as they're answered | 0.21 |
| `CUPRITE_TRIGGER_CLICK_WAIT` | `FERRUM_NAVIGATION_WAIT` | 0.21 |
| `CUPRITE_DEBUG` | `CUPRITE_LOG=*` | 0.22 |
| `Capybara::Cuprite::Browser`, `Browser::Extensions` | `page.driver.browser`, a plain `Ferrum::Browser` | 0.22 |
| `Capybara::Cuprite::Page` | `page.driver.current_page`, a plain `Ferrum::Page` | 0.22 |
| `url_blocklist`, `url_allowlist`, their aliases and setters on `page.driver.browser` | the same methods on `page.driver` | 1.0 |
| `raise_on_unhandled_modal=` on `page.driver.browser` | `page.driver.raise_on_unhandled_modal=` | 1.0 |

## Changes without a warning

### 0.21

- Text inputs and textareas are filled with real key presses like Selenium. Values over 30 characters type the first 4
  and last 3 characters and set the rest from JavaScript. Number fields are typed the same way.
- `set` with an Array on a field without `multiple` raises `ArgumentError`.
- `Node#send_keys` focuses an element without focus instead of clicking it, so a checkbox isn't toggled and the keys go
  to the end of a filled field.
- `go_back`, `go_forward` and `refresh` no longer raise when the page doesn't load in time.
- `:url_blacklist` and `:url_whitelist` set together raise `ArgumentError`.
- `browser.options` is Ferrum's alone, Cuprite's options are no longer on it, and `browser.default_user_agent` is
  Chrome's even with `emulate:`.

### 0.22

- `page.driver.browser` is a plain `Ferrum::Browser` and its `page` is always the first window. Use
  `page.driver.current_page` for the window Capybara is switched to.
- `page.driver.browser.go_to` no longer raises `PendingConnectionsError`, `visit` does.
- `browser.resize` and `browser.set_viewport` don't keep `:mobile` and `:scale_factor`, use Capybara's
  `resize_to`.
- A browser that dies fails the test it died in with `Ferrum::DeadBrowserError`, and `reset!` restarts it before the
  next test.
- `UnhandledModalError` is raised from Capybara's calls only, Ferrum calls such as `current_page.evaluate` don't raise
  it.
- `Capybara::Cuprite::PendingConnectionsError` subclasses `Ferrum::StatusError` instead of
  `Ferrum::PendingConnectionsError`.
- The `:extensions` option is deprecated in Ferrum, pass your scripts as `:init_scripts`.

### 1.0

- Ruby 3.3 or newer is required.
- Ferrum 1.0 is required, it removes what Ferrum 0.22 deprecated, such as the `:extensions` option.

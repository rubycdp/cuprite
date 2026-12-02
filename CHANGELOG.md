## [Unreleased](https://github.com/rubycdp/cuprite/compare/v0.22...main) ##

### Added
- [Upgrading to 1.0](docs/19-upgrading.md) lists every breaking change since 0.20

### Changed
- Requires Ferrum 1.0, see its [changelog](https://github.com/rubycdp/ferrum/blob/main/CHANGELOG.md)

### Fixed

### Removed
- Ruby 3.2 support, Cuprite requires Ruby 3.3 or newer
- `url_blocklist=`, `url_allowlist=`, their aliases, their readers and `raise_on_unhandled_modal=` on `driver.browser`,
  deprecated in 0.22, use them on `driver`


## [0.22](https://github.com/rubycdp/cuprite/compare/v0.21...v0.22) - (Dec 1, 2026) ##

### Changed
- Requires Ferrum 0.22, see its [changelog](https://github.com/rubycdp/ferrum/blob/main/CHANGELOG.md)
- Cuprite adds its JavaScript through Ferrum's `:init_scripts`. Ferrum deprecates `:extensions`, pass your scripts as
  `:init_scripts`
- Ferrum's `ExecutionContextDestroyedError` and `ForeignObjectError`, which replace `NodeNotFoundError` for a command
  cut off by a navigation and for a node from another page or world, raise `ObsoleteNode` from node commands and make
  Capybara find the element again
- Breaking: `driver.browser` is a plain `Ferrum::Browser`, whose `page` is the first window. `driver.current_page` is
  the window Capybara switched to. Cuprite sets every page up through Ferrum's `on_page` [#399]
- Breaking: `browser.go_to` no longer raises `PendingConnectionsError`, `visit` does, and `browser.resize` and
  `browser.set_viewport` don't keep `:mobile` and `:scale_factor` [#399]
- A browser that died is restarted by `reset!` before the next test, not by the command that found it dead, so the test
  it died in fails with `Ferrum::DeadBrowserError` [#399]
- `UnhandledModalError` is raised from Capybara's calls (`visit`, finders, node actions, `evaluate_script`,
  `execute_script`), Ferrum calls don't raise it [#399]
- Cuprite reaches Ferrum through its public API only, Ferrum's `new_window:`, `close_target` and `on_page` replace the
  internals it patched or called [#397, #398, #399]

### Deprecated
- `url_blocklist=`, `url_allowlist=`, their aliases, their readers and `raise_on_unhandled_modal=` on `driver.browser`,
  will be removed in 1.0. They moved to `driver` and warn on the browser [#399]

### Removed
- `CUPRITE_DEBUG`, deprecated in 0.21, use `CUPRITE_LOG=*` [#396]
- `Capybara::Cuprite::PendingConnectionsError` no longer subclasses `Ferrum::PendingConnectionsError`, rescue Cuprite's
  error or `Ferrum::StatusError` [#396]
- `Capybara::Cuprite::Browser`, `Browser::Extensions` and `Capybara::Cuprite::Page`, use Ferrum's `driver.browser` and
  `driver.current_page`, and the driver for the URL lists and `raise_on_unhandled_modal` [#399]


## [0.21](https://github.com/rubycdp/cuprite/compare/v0.20.1...v0.21) - (Nov 25, 2026) ##

### Added
- `Node#style` reads computed styles in one call, Capybara no longer falls back to its own script after
  `NotImplementedError`
- `open_new_window(:window)` opens a window instead of a tab, an unknown kind raises `ArgumentError`
- `browser.go_to` takes the keywords of Ferrum's `go_to`, like `referrer:` and `timeout:`, it accepted only the URL
- `:url_blocklist` and `:url_allowlist` driver options as aliases for `:url_blacklist` and `:url_whitelist` [#330]
- `clear:` set option like Selenium's: `:none` appends, `:backspace` deletes with Backspace, an Array of keys is pressed
  first. Options Cuprite doesn't support warn again

### Changed
- Text inputs and textareas are filled with real key presses like Selenium, values over 30 characters type the first 4
  and last 3 and set the rest from JS. `minlength` validates, `\n` submits a single-input form, and `rapid:` is supported
- `CUPRITE_DEBUG` is renamed to `CUPRITE_LOG`, which takes `FERRUM_LOG` values and passes them on, `CUPRITE_DEBUG` is
  deprecated and acts as `CUPRITE_LOG=*`. `FERRUM_DEBUG` is deprecated in Ferrum 0.21
- `trigger("click")` watches for a navigation as long as real clicks, Ferrum's `FERRUM_NAVIGATION_WAIT`
- Clicks, hovers and drags find their point with Ferrum's `node.pinpoint` instead of `find_position`, deprecated in
  Ferrum 0.21, and a click passes an offset only when Capybara gives `x` and `y` [rubycdp/ferrum#726]
- Calls Ferrum's `go_to` and `node.scroll` instead of `goto` and `scroll_into_view`, deprecated in Ferrum 0.21, and
  `page.goto`/`page.go` warn through Ferrum's deprecation instead of being Cuprite's own aliases [rubycdp/ferrum#717]
- `Driver#current_url` and `Driver#title` read Ferrum's `url` and `title` of the window, not `current_url` and
  `current_title` deprecated in Ferrum 0.21 [rubycdp/ferrum#687]
- `:js_errors` is handled by Cuprite instead of being passed to Ferrum, which deprecates it. Behavior is the same
  [rubycdp/ferrum#688]
- `:pending_connection_errors` is handled by Cuprite instead of being passed to Ferrum, which deprecates it. `visit`
  raises `Capybara::Cuprite::PendingConnectionsError`, a subclass of Ferrum's, and rescuing Ferrum's warns
  [rubycdp/ferrum#689]
- Dialogs are handled with Ferrum's `on(:dialog)` instead of the raw CDP event, so Ferrum's default handler no longer
  accepts them first and loses dismissals and prompt responses [rubycdp/ferrum#703]
- A closed window is removed from Ferrum's context, which returns a copy of its targets, so `close_window` no longer
  leaves it listed until Chrome reports it destroyed [rubycdp/ferrum#707]
- `find_css` and `find_xpath` answer Capybara's finder hints in the call that finds the nodes, so Capybara no longer
  asks each node for its visibility and text. As with Selenium, a lazily filtered result keeps the answers [#347]
- Cuprite's own options are kept in `Browser::Settings` instead of reopening `Ferrum::Browser::Options`, so
  `browser.options` is Ferrum's alone and `browser.default_user_agent` is Chrome's even with `emulate:`
- `trigger("click")` waits for the navigation it starts with Ferrum's `await_navigation`, not `wait_for_navigation!`
  deprecated in Ferrum 0.21. `go_back`, `go_forward` and `refresh` no longer raise when the page doesn't load in time
  [rubycdp/ferrum#716]
- `:url_blacklist` and `:url_whitelist` driver options set together raise `ArgumentError` like the setters, the
  blacklist won

### Fixed
- An empty `url_blacklist=` unblocks the current page, it kept blocking until the next page
- `url_blacklist=` and `url_whitelist=` raise before saving the list when the other one is set, so new windows no
  longer get the list that raised
- `set` with an Array on a field without `multiple` raises `ArgumentError` like Selenium, it typed the Array as text
- Number fields are typed with real key presses like text fields, so `clear:` and `rapid:` apply, their value was set
  from JS with no key events
- `value` of a multiple select includes the selected options in an `<optgroup>`, it returned only the others
- `Node#send_keys` focuses an element without focus instead of clicking it, so a checkbox isn't toggled and a link isn't
  followed, and the keys go to the end of a filled field instead of where the click put the caret
- Setting a text field to a value ending in `\n` no longer fails now and then with `Ferrum::NoExecutionContextError`
  when the form submits and the page navigates away before the field refocuses
- `response_headers` are looked up case-insensitively as with rack_test, `["Content-Type"]` returned `nil`
- A click on a node the page removes before the hit test raises `ObsoleteNode`, which Capybara retries, instead of
  `Ferrum::JavaScriptError: node.getRootNode(...).elementFromPoint is not a function` [#359]
- `Driver#reset!` and `Driver#quit` don't launch Chrome when no browser has started, so a failed launch doesn't
  launch again during teardown
- The `:emulate` device user agent is set with Ferrum's `network.emulate`, so clearing its other overrides keeps the
  device user agent instead of falling back to Chrome's

### Removed
- Methods deprecated in 0.20, see its Deprecated section for replacements
- String patterns for `url_blacklist`/`url_whitelist`, deprecated in 0.15, raise `ArgumentError`, pass regexps
- `CUPRITE_MODAL_WAIT`, `accept_*`/`dismiss_*` find the dialog as soon as it's answered instead of checking for it on
  an interval
- `CUPRITE_TRIGGER_CLICK_WAIT`, use Ferrum's `FERRUM_NAVIGATION_WAIT`, which real clicks use too


## [0.20.1](https://github.com/rubycdp/cuprite/compare/v0.20...v0.20.1) - (Nov 8, 2026) ##

### Fixed
- `scroll_to` with an element or a location waits for the scroll like `scroll_to(x, y)` and `scroll_by` already do,
  instead of making Ferrum warn that the script returns a promise [#362]


## [0.20](https://github.com/rubycdp/cuprite/compare/v0.19...v0.20) - (Oct 30, 2026) ##

### Changed
- Node helpers on `Capybara::Cuprite::Browser` (`value`, `set`, `select`, `visible_text`, `drag`, etc.) are private, use
  Capybara's node API or `node.native.node` for Ferrum's
- `Browser#find` is private, `Browser#active_element` and `Browser#within_window` are removed, use Capybara's
  `active_element` and `within_window`
- `Driver#find`, `Driver#screen_size`, `Driver#within_window`, `Node#find` and `Node#command` are private
- Ferrum's `base_url` follows `Capybara.app_host` (or Capybara's server) and the visited page, so
  `page.driver.browser.cookies` doesn't need `domain:`. A `:base_url` option is replaced on `visit` and restored on
  `reset!`
- Requires Ferrum 0.20.1, see its [changelog](https://github.com/rubycdp/ferrum/blob/main/CHANGELOG.md).
  `page.driver.browser.evaluate_on_new_document` applies to the current page only and is gone after `reset!`, use the
  `:extensions` option or `browser.add_extension`. Scripts passed to `evaluate_script` and `execute_script` may warn
  about what changes in Ferrum 0.21, set `FERRUM_JS_API=new` to run them that way now

### Deprecated
- Deprecated methods print a warning and will be removed in 0.21
- `Driver#body`, use `Driver#html` instead
- `Driver#back` and `Driver#forward`, use `Driver#go_back` and `Driver#go_forward` instead
- `Driver#window_handle` and `Browser#window_handle`, use `current_window_handle` instead
- `Driver#render`, use `Driver#save_screenshot` instead
- `Driver#render_base64`, use `page.driver.browser.screenshot` or `page.driver.browser.pdf` instead
- `Driver#zoom_factor=` and `Driver#paper_size=`, pass `scale:`, `paper_width:` and `paper_height:` to
  `save_screenshot` instead
- `Driver#resize` and `Driver#resize_window`, use `page.current_window.resize_to` instead
- `Driver#authorize` and `Driver#basic_authorize`, use `page.driver.browser.network.authorize` instead
- `Driver#headers`, `headers=`, `add_headers` and `add_header`, use `page.driver.browser.headers` instead
- `Driver#cookies`, `set_cookie`, `remove_cookie` and `clear_cookies`, use `page.driver.browser.cookies` instead
- `Driver#network_traffic`, `clear_network_traffic`, `wait_for_network_idle` and `clear_memory_cache`, use
  `page.driver.browser.network` instead. `network.traffic` includes blocked requests
- `Driver#click`, use `page.driver.browser.mouse.click` instead
- `Driver#scroll_to`, use `page.scroll_to` instead
- `Driver#wait_for_reload`, `timeout`, `timeout=`, `device_pixel_ratio` and `viewport_size`, use the same methods on
  `page.driver.browser` instead
- `Driver#set_proxy`, pass the `:proxy` option to the driver instead
- `Driver#restart` and `Node#browser`, use `page.driver.browser.restart` and `page.driver.browser` instead
- `Browser#visit` and `Browser#status_code`, use `goto` and `network.status` instead
- `Node#send_key`, use `Node#send_keys` instead
- `Node#parents`, use Capybara's `ancestor` instead
- `Node#property`, use `node.native.node.property` instead
- `Node#attributes`
- `Node#description`, use `node.native.node.description` instead

### Fixed
- `Node#drag_to` with `drop_modifiers:` holds the modifiers while moving to the target and sends keydown and keyup for
  them, like Selenium does. They used to be set only on mouseup [rubycdp/ferrum#581]
- Resizing the window reset hover and pointer overrides passed with `--blink-settings`, so `@media (hover: hover)`
  stopped matching on headless Linux [#282, rubycdp/ferrum#664]

### Removed
- Ruby 3.1 support, Cuprite requires Ruby 3.2 or newer
- `format: :pdf` in `Driver#save_screenshot`, broken since Ferrum 0.6. A `.pdf` path renders a PDF
- `Driver#source`, it always raised `NotImplementedError`. Use `page.html` or `page.source` instead
- `Capybara::Cuprite::Cookie`, it was never loaded. `Driver#cookies` returns `Ferrum::Cookies::Cookie` objects
- `Page#frame_name`, it was unused
- `Page#reset_modals` and `Browser#reset_modals`, they were unused
- `Browser#switch_to_frame`, `find_modal`, `accept_confirm`, `dismiss_confirm`, `accept_prompt` and `dismiss_prompt`,
  they were internal delegates to `Page`
- `Browser#browser_error`, it was used only in specs
- `Node#as_json` and `Node#to_json`, they were unused
- `Driver#pause`, use `binding.irb` with `headless: false`, or `Driver#debug`


## [0.19](https://github.com/rubycdp/cuprite/compare/v0.18...v0.19) - (Oct 16, 2026) ##

### Added
- `:emulate` driver option to emulate a device listed in Chrome DevTools with its user agent, e.g.
  `emulate: :iphone_14`, along with `:mobile` and `:scale_factor` options it sets, kept across window resizes [#216]
- `Node#drag_to` accepts `x:` and `y:` to drop at an offset from the target, measured from its center or top left like
  `click`, so drop targets that tell the upper half from the lower one can be driven [#325]

### Changed
- Ferrum is bumped to `~> 0.19.1`
- `--disable-web-security` is added to the browser options, since Ferrum dropped it from its defaults. Tests keep
  reaching into cross-origin frames, e.g. `current_url` within a frame from another origin [rubycdp/ferrum#472]
- Change `Node#send_keys` to avoid triggering `click` on an already focused element. `send_keys(:tab)` without an
  element no longer clicks the middle of the page first, so Tab moves focus from the start of the page, and Capybara's
  `#active_element` and `focused:` specs run in the suite [#327]

### Fixed
- `Node#drag_to` fired `dragleave` right before `drop` on an HTML5 drop target, which browsers never do, so libraries such
  as Pragmatic drag and drop dropped onto nothing. A drag now ends with `drop` if the target accepted it, otherwise
  with `dragleave` [#325]
- `window_size: nil` raised `Ferrum::BrowserError: Invalid parameters` on every page instead of leaving the window
  size to Chrome, so `start-maximized` couldn't be used [#278]
- `Driver#reset!` kept the page it had cached when the browser failed to reset, so every later example raised
  `Session with given id not found` or `Browser is dead or given window is closed` instead of starting on a fresh
  page [#274], [rubycdp/ferrum#641]
- `Node#visible?` reported an open popover or modal dialog as hidden when an ancestor had `opacity: 0` [#328]
- `Driver#window_handles` listed the web workers a page spawned as windows, so `window_opened_by` raised
  `opened 2 windows instead of 1` [#326]
- `Node#select_option` and `Node#unselect_option` didn't fire the `input` event on the select [#223]
- `Node#trigger` silently dispatched nothing for events other than mouse, focus and `submit`, such as `input`,
  `change` or custom events [#197]
- `Node#set` with an empty string cleared a text field without firing the `input` event [#164]
- Finders with `exact_text: true` raised `InvalidSelector` because Capybara appended an empty `[]` predicate to the
  XPath [#256]

## [0.18](https://github.com/rubycdp/cuprite/compare/v0.17...v0.18) - (Sep 3, 2026) ##

### Added
- Support time inputs [#245]
- Add initial support for shadow_root [#234]
- Support `Capybara::Cuprite::Node#rect` [#276]
- Extend `Node#set` with the `datetime-local` input type [#295]
- Support HTML5 drag-and-drop and drag modifier keys in `Node#drag_to` [#315]
- Support `Element#drop` for files and strings [#316]
- Add `:raise_on_unhandled_modal` browser option to raise instead of warn on an unhandled modal [#320]

### Changed
- Bump Ferrum dependency to `~> 0.18.0`

### Fixed
- Ensure the node has focus before setting value [#280]
- Raise `ObsoleteNode` instead of silently acting on a node that got disconnected from the DOM between being found and being used [#239]
- `Capybara::Cuprite::Node#send_keys` ignores empty or nil keys instead of raising, matching the Selenium and rack_test drivers [#313]
- `Driver#switch_to_frame` accepts a `Capybara::Cuprite::Node` instead of only a wrapped `Capybara::Node::Element` [#312]
- Report `tag_name` as `"ShadowRoot"` for shadow root nodes [#318]
- Treat non-summary descendants of a closed `<details>` element as non-visible [#317]
- `switch_to_window` sends `Target.activateTarget` so Chrome reactivates the window's renderer immediately instead of leaving it backgrounded, which could stall the next input command for several seconds [#321]
- `Node#set` fires `input` and `change` events for a `color` input, since its value can only be set via JavaScript and never gets them naturally [#229]
- Generate a `FocusEvent` (not a generic `Event`) for focus-related events (`blur`, `focus`, `focusin`, `focusout`), matching real browser behavior [#272]

### Removed


## [0.17](https://github.com/rubycdp/cuprite/compare/v0.16...v0.17) - (May 11, 2025) ##

### Added

### Changed
- `:inspector` option is retired

### Fixed
- Correctly open devtools page when calling `debug` [#296, #297]

### Removed


## [0.16](https://github.com/rubycdp/cuprite/compare/0.16) - (May 10, 2025) ##

### Added

### Changed
- `wait_for_network_idle` doesn't raise error, instead simply returns `nil`

### Fixed
- Assigning broken unicode to a node directly from JS can lead to `JSON::ParserError: incomplete surrogate pair at ...` error

### Removed


## [0.15.1](https://github.com/rubycdp/cuprite/compare/v0.15...0.15.1) - (Jun 15, 2024) ##

### Added
- Support for `Driver#send_keys`, the `:focused` filter, and `Driver#active_element` [#261]

### Changed
- `@window_size` attribute is moved from Ferrum, viewport size is still inherited [#253]
- Compatibility with latest Ferrum. Browser instance is not passed everywhere now [#254]
  - `Cuprite::Browser` methods are located in `Options`.
    - `#window_size`
    - `#url_blacklist`
    - `#url_whitelist`
    - `#timeout`
  - `Page#new` arguments are changed to `client, context_id:, target_id:`
  - `Target#attached?` renamed to `Target#connected?`
  - Ferrum doesn't restart browser automatically, Cuprite does
  - `Browser#close_window` removes target id asap from the target list

### Fixed
- Detect whether element is in the viewport and clickable before click [#251]
- Remember parentNode in case onChange callback mutates DOM [#227]
- Correctly open devtools page when calling `debug` [#252]

### Removed


## [0.15](https://github.com/rubycdp/cuprite/compare/v0.14.3...0.15) - (Nov 4, 2023) ##

### Added
- `url_blocklist | url_allowlist` aliases for `whitelist | blacklist`
- Support steps option for dragging [#182]

### Changed
- Drop support for Ruby 2.6 [#173]
- Support for `whitelist | blacklist` through Ferrum [#173]

### Fixed
- `Capybara::Cuprite::Driver` support custom `:save_path` option, not only `Capybara.save_path` [#217]
- Send correct inputType when typing [#244]
- Send instance of KeyboardEvent on keyup/keydown/keypress [#246]

### Removed


## [0.14.3](https://github.com/rubycdp/cuprite/compare/v0.14.2...v0.14.3) - (Nov 12, 2022) ##

### Added

### Changed
- Compatibility with latest Ferrum
- `Cuprite::Browser#timeout=` passes value to a page
- Use `Ferrum::Browser::Options` instead of hash
- Don't call `browser.network.authorize` if there are no credentials

### Fixed
- Expand `Capybara.save_path`

### Removed


## [0.14.2](https://github.com/rubycdp/cuprite/compare/v0.14.1...v0.14.2) - (Oct 5, 2022) ##

### Added

### Changed

### Fixed
- Files in gemspec

### Removed


## [0.14.1](https://github.com/rubycdp/cuprite/compare/v0.14...v0.14.1) - (Oct 5, 2022) ##

### Added

### Changed

### Fixed
- Use `Ferrum::Utils` instead of `Ferrum`

### Removed


## [0.14](https://github.com/rubycdp/cuprite/compare/v0.13...v0.14) - (Oct 5, 2022) ##

### Added
- Implement Browser#drag and #drag_by

### Changed
- Drop Capybara 2 support
- Refactoring: delegate methods to browser
- Bump Ruby to 2.6
- Add rubocop
- Compatibility with latest Ferrum

### Fixed
- Fix ruby warning

### Removed


## [0.13](https://github.com/rubycdp/cuprite/compare/v0.12...v0.13) - (Mar 11, 2021) ##

### Added

### Changed
- Compatibility with latest Ferrum

### Fixed
- Fix cannot read property 'parentNode' of null

### Removed


## [0.12](https://github.com/rubycdp/cuprite/compare/v0.11...v0.12) - (Feb 24, 2021) ##

### Added

### Changed
- Compatibility with latest Ferrum

### Fixed
- Fix setting input type color
- `Ferrum::NodeNotFoundError` should be treated by capybara

### Removed


## [0.11](https://github.com/rubycdp/cuprite/compare/v0.10...v0.11) - (Jul 29, 2020) ##

### Added
- `Capybara::Cuprite::Driver#wait_for_reload` wait until the whole page is reloaded or raise a timeout error.

### Changed
- Compatibility with latest Ferrum

### Fixed

### Removed


## [0.10](https://github.com/rubycdp/cuprite/compare/v0.9...v0.10) - (Apr 7, 2020) ##

### Added
- Ability to pass binding to debug method `page.driver.debug(binding)`
- Support for click delay and offset position

### Changed
- Update README

### Fixed
- Command line being slow after debugging with `page.driver.debug` and exiting it

### Removed


## [0.9](https://github.com/rubycdp/cuprite/compare/v0.8...v0.9) - (Jan 28, 2020) ##

### Added
- `Capybara::Cuprite::Driver.wait_for_network_idle` natively waits for network idle and if
  there are no active connections returns or raises `TimeoutError` error.
- CUPRITE_DEBUG env should turn debug mode on as FERRUM_DEBUG
- Set value for input type range

### Changed
- No monkey-patching for `Capybara::Cuprite::Page`

### Fixed
- LocalJumpError in on(:request) callback

### Removed


## [0.8](https://github.com/rubycdp/cuprite/compare/v0.7.1...v0.8) - (Oct 29, 2019) ##

### Added
- Use Ferrum contexts to work with pages.
- `Capybara::Cuprite::Browser`
  - `#page`
  - `#reset`
  - `#quit`
  - `#window_handle`
  - `#window_handles`
  - `#switch_to_window`
  - `#close_window`
- `Capybara::Cuprite::Page`
  - `#title`
  - `#active_frame`
  - `TRIGGER_CLICK_WAIT`
- Accept modals by default with warning

### Changed

### Fixed
- `Capybara::Cuprite::Page#find_modal` use browser timeout

### Removed


## [0.7.1](https://github.com/rubycdp/cuprite/compare/v0.7.0...v0.7.1) - (Sep 20, 2019) ##

### Added

### Changed

### Fixed
- `url_whitelist`, `url_blacklist`, `status_code`, `network_traffic`, `clear_network_traffic`, `response_headers`,
  `clear_memory_cache`, `basic_authorize` fixed to use dedicated network namespace to work with network

### Removed


## [0.7.0](https://github.com/rubycdp/cuprite/compare/907c9ec...v0.7.0) - (Sep 12, 2019) ##

### Added

### Changed
- Separate `Ferrum` and `Cuprite`

### Fixed

### Removed

## [Initial commit](https://github.com/rubycdp/cuprite/commit/907c9ec) - (Jul 18, 2018) ##

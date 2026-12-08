---
sidebar_position: 3
---

# Docker

There are two ways to run Cuprite's browser with Docker:

- **Our images**, `ghcr.io/rubycdp/chrome` and `ghcr.io/rubycdp/chromium`: Chrome runs in its own container and
  Cuprite connects to it. Use these unless you need Chrome inside your app's container.
- **Chrome in your own container**, next to your tests, see [below](#chrome-in-your-own-container).

## Our images (recommended)

Both images are built for amd64 and arm64. `chromium` ships Debian's Chromium, `chrome` ships Google Chrome. Every
connection gets its own Chrome with a fresh profile, which is stopped as soon as the connection closes. Nothing else
talks to your browser, so the viewport, the download folder and `reset` between tests behave exactly as with a local
Chrome. Process reaping, crashpad, fonts and flags are taken care of.

```yaml
services:
  chrome:
    image: ghcr.io/rubycdp/chromium
    environment:
      CONCURRENT: 4
    volumes:
      - .:/app

  app:
    build: .
    volumes:
      - .:/app
    environment:
      CHROME_URL: http://chrome:3000
    depends_on:
      chrome:
        condition: service_healthy
```

```ruby
Capybara.register_driver(:cuprite) do |app|
  Capybara::Cuprite::Driver.new(app, url: ENV.fetch("CHROME_URL"))
end

Capybara.server_host = "0.0.0.0"
Capybara.server_port = 3001
Capybara.app_host = "http://app:3001"
```

Chrome has to reach your app, so bind the server to `0.0.0.0` and point `app_host` at the app's name on the compose
network. When the app runs on your machine instead, use `host.docker.internal`, which needs
`extra_hosts: ["host.docker.internal:host-gateway"]` on Linux.

Things to know with Cuprite:

- Cuprite keeps one connection per test process and calls `reset` between tests, so every parallel worker gets its
  own Chrome. Set `CONCURRENT` to at least your number of workers.
- Mount the directories that uploads come from and downloads go to at the same absolute path in both containers, and
  `attach_file` and downloads work unchanged. Screenshots need no mount.
- `window_size:` and `browser_options:` only apply to a Chrome that Cuprite starts itself, so `"no-sandbox"` isn't
  needed. Pass the window size and flags in the URL instead, e.g.
  `http://chrome:3000?launch={"defaultViewport":{"width":1400,"height":1400}}`.
- WebMock and VCR need to allow the `chrome` host, because the browser's address is fetched with `Net::HTTP`.
- Open [http://localhost:3000](http://localhost:3000) while tests run to watch a page live in DevTools, pause the test
  to look at one.

:::warning
There is no authentication, and anyone who can connect can pass Chrome flags that run commands in the container. Never
publish the port beyond localhost or a private network.
:::

Ferrum's [Docker](/docs/ferrum/docker) page has all the settings, launch options and endpoints.

### Why not browserless

Most remote Chrome bugs reported to Cuprite and Ferrum come from browserless being too clever, not from Chrome or
CDP. Our images were built to make them impossible:

- **Your browser is left alone.** browserless keeps its own Puppeteer connection to your Chrome, which resets the
  viewport to 800x600 ([ferrum#592](https://github.com/rubycdp/ferrum/issues/592)) and sets its own download folder
  ([#279](https://github.com/rubycdp/cuprite/issues/279)), so `window_size:` and downloads break in ways that are hard
  to trace. In our images nothing besides Cuprite talks to Chrome.
- **Tests are isolated.** browserless opens a startup window whose context can't be cleaned, so cookies and storage
  leak from one test to the next ([ferrum#578](https://github.com/rubycdp/ferrum/issues/578),
  [ferrum#540](https://github.com/rubycdp/ferrum/issues/540)). Our images start Chrome without it, and `reset` really
  resets.
- **No surprise timeouts.** browserless v2 kills sessions after 30 seconds by default
  ([ferrum#501](https://github.com/rubycdp/ferrum/issues/501)), which ends long tests and debugging sessions. Our
  images have no session timeout unless you set `TIMEOUT`.
- **Connecting just works.** browserless v2 reports `0.0.0.0` as the WebSocket host
  ([ferrum#501](https://github.com/rubycdp/ferrum/issues/501)), leaves `User-Agent` out of `/json/version`
  ([#300](https://github.com/rubycdp/cuprite/issues/300)), loses `?token=` on the way
  ([ferrum#216](https://github.com/rubycdp/ferrum/issues/216)) and needs a `/chrome` path. Our images return the
  session's own metadata and an address you can reach, with the query kept.
- **Errors are real errors.** When a limit is hit, browserless writes a raw `HTTP 408` onto a socket that is already a
  WebSocket ([ferrum#538](https://github.com/rubycdp/ferrum/issues/538)). Our images answer `429` with `Retry-After`
  before the connection is upgraded.
- **Nothing piles up.** With browserless, `quit` doesn't end the session
  ([ferrum#418](https://github.com/rubycdp/ferrum/issues/418)) and orphaned and zombie Chrome processes accumulate
  ([ferrum#505](https://github.com/rubycdp/ferrum/issues/505), [ferrum#364](https://github.com/rubycdp/ferrum/issues/364)).
  Our images stop each Chrome with its whole process tree when the connection closes.
- **Smaller and native everywhere.** About 1 GB instead of 3 GB, under 500 MB compressed, and both images run natively
  on amd64 and arm64, while browserless's `chrome` image is amd64 only
  ([ferrum#270](https://github.com/rubycdp/ferrum/issues/270)).
- **Same defaults as locally.** The default flags are Ferrum's, not Puppeteer's, so a test behaves the same against
  the container as against a Chrome on your machine.

### Coming from browserless

Usually you swap the image and connect to `/`. Port 3000, the `CONCURRENT`, `QUEUED`, `TIMEOUT` and `EXTERNAL`
variables and the `launch` and `timeout` query parameters work the same. What you won't find:

- the REST APIs (`/screenshot`, `/pdf`, `/function` and the rest), since Cuprite does all of that over CDP;
- tokens, so keep the port private;
- the `/chrome` and `/chromium` paths, since an image has one browser;
- `/workspace`, `DATA_DIR` and `DOWNLOAD_DIR`, since files go through mounts.

The full comparison is on Ferrum's [Docker](/docs/ferrum/docker#coming-from-browserless) page.

## Chrome in your own container

If Chrome or Chromium cannot use its sandbox inside a container, for example,
because it runs as `root`, enable Ferrum's container mode:

```ruby
Capybara::Cuprite::Driver.new(app, dockerize: true)
```

It disables the browser's sandbox, so do not use it merely
because Docker is involved. Prefer running the browser as a non-root user with
a working sandbox when possible.

See Ferrum's [Docker](/docs/ferrum/docker#running-chrome-yourself) page for details about init
processes, Kubernetes and cleaning up zombie processes.

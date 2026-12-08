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

### Coming from browserless

Usually you swap the image and connect to `/`, and the bugs browserless brings with it go away:

- Its own Puppeteer connection resets the viewport to 800x600 and sets its own download folder
  ([#279](https://github.com/rubycdp/cuprite/issues/279)). Our images leave your browser alone.
- The startup window's context can't be cleaned, so cookies and storage leak from one test to the next. Our images
  start Chrome without it, and `reset` really isolates tests.
- v2 kills sessions after 30 seconds by default. Our images have no session timeout unless you set `TIMEOUT`.
- v2 leaves `User-Agent` out of `/json/version` ([#300](https://github.com/rubycdp/cuprite/issues/300)) and reports
  `0.0.0.0` as the WebSocket host. Our images return the session's real metadata and an address you can reach.
- There are no REST APIs, tokens, `/chrome` paths or `/workspace`: Cuprite does everything over CDP, and files go
  through mounts.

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

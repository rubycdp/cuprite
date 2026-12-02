---
sidebar_position: 3
---

# Docker

If Chrome or Chromium cannot use its sandbox inside a container, for example,
because it runs as `root`, enable Ferrum's container mode:

```ruby
Capybara::Cuprite::Driver.new(app, dockerize: true)
```

It disables the browser's sandbox, so do not use it merely
because Docker is involved. Prefer running the browser as a non-root user with
a working sandbox when possible.

## Remote browser

You can run Chrome in a separate container and connect to it with the `:url`
option, Cuprite won't spawn a browser process then:

```ruby
Capybara.server_host = "0.0.0.0"
Capybara.app_host = "http://#{Socket.gethostname}:#{Capybara.server_port}"

Capybara.register_driver(:cuprite) do |app|
  Capybara::Cuprite::Driver.new(app, url: "http://chrome:3333")
end
```

See Ferrum's [Docker](/docs/ferrum/docker) page for details about init
processes, Kubernetes and cleaning up zombie processes.

### Hosted Chrome over WebSocket

A hosted browser service can supply a browser-level CDP WebSocket URL.
Set `BROWSER_CDP_URL` to the complete `wss://` URL, including its path and any
query parameters. Keep it in an environment variable or CI secret.

The [Cloudbrowser connection guide](https://cloudbrowser.tv/docs/connections)
shows one way to create a hosted CDP link.

Use a browser reserved for the test run. Cuprite can reuse tabs already open
in the remote browser.

If the application is already deployed to a test environment, set
`TEST_APP_URL` to its origin and disable Capybara's local app server:

```ruby
require "capybara/cuprite"

Capybara.register_driver(:remote_cuprite) do |app|
  Capybara::Cuprite::Driver.new(app, ws_url: ENV.fetch("BROWSER_CDP_URL"))
end

Capybara.run_server = false
Capybara.app_host = ENV.fetch("TEST_APP_URL")
session = Capybara::Session.new(:remote_cuprite)

begin
  session.visit("/")
  puts session.title
ensure
  session.driver.quit
end
```

Chrome makes the request to the test application from the browser's network.
Use an address it can reach. An address such as `127.0.0.1` points to the
browser's own host in this setup.

Calling `session.driver.quit` disconnects from the remote browser. Use the
browser service's lifecycle controls to stop a browser you provisioned when
the test is done.

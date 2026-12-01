---
sidebar_position: 18
---

# Downloads

Files are saved to `Capybara.save_path`, or to the `:save_path` driver option
if given. `page.driver.current_page.downloads` is Ferrum's
[downloads](/docs/ferrum/downloads) object for the current page.

#### await_download(timeout: 5) { ... }

Runs the block and waits until the download it starts is finished. Returns a
`Ferrum::Download`, or `nil` if it doesn't finish within 5 seconds, pass
`timeout:` to change it. `await_download!` raises `Ferrum::TimeoutError` instead.

```ruby
download = page.driver.current_page.await_download { click_link "Export" }
download.completed? # => true
download.suggested_filename # => "export.csv"
File.read(download.path)
```

A `Ferrum::Download` also has `url`, `state`, `canceled?`, `received_bytes`,
`total_bytes` and `to_h` for the raw event params.

#### files : `Array<Ferrum::Download>`

Returns the downloads started on the current page since the last reset,
finished or not.

```ruby
page.driver.current_page.downloads.files.last.path
# => "/path/to/save_path/export.csv"
```

The list is cleared at the end of every test, files on disk are not removed.

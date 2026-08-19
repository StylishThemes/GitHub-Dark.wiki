## Custom Images

### Setting it up

In the style's configuration (Stylus &rarr; gear icon):

1. Set **Background** to `Custom`.
2. Set **Custom Background** to a complete CSS `background-image` value, i.e. the URL wrapped in `url(...)`:

   ```css
   url(https://github.com/user-attachments/assets/00000000-0000-0000-0000-000000000000)
   ```

   A bare URL or a bare base64 string will **not** work, the `url(...)` wrapper is required.

### Content Security Policy

GitHub sends a [Content Security Policy](https://developer.mozilla.org/docs/Web/HTTP/Guides/CSP) header which restricts where images may be loaded from. Images hosted anywhere else are silently dropped, including `github.io` pages, image hosts like Imgur or Flickr, and your own server.

Hosts that work:

* `data:` URIs
* `github.com` itself, which includes uploaded attachments
* any `*.githubusercontent.com` host, which includes `raw.githubusercontent.com`

### Methods that work

1. **Upload the image to GitHub**
   * Drag & drop the image into any comment box, for example a new issue in your own repository. There is no need to submit the comment.
   * Wait for the upload to finish, then copy the URL out of the resulting markdown:

     ```md
     ![bg](https://github.com/user-attachments/assets/00000000-0000-0000-0000-000000000000)
     ```

   * Use it as `url(https://github.com/user-attachments/assets/00000000-0000-0000-0000-000000000000)`.

2. **Commit the image to a public repository** and use its `raw.githubusercontent.com` URL:

   ```css
   url(https://raw.githubusercontent.com/user/repo/branch/image.png)
   ```

3. **Inline the image as a data URI**
   * Optimize it first with a tool like [tinyPNG](https://tinypng.com/), then base64-encode it with a tool like [base64-image.de](https://www.base64-image.de/).
   * Use the full data URI, wrapped:

     ```css
     url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUg...)
     ```

   * Keep it small, the entire data URI is stored inside the style.

### Tiling and placement

**Background image type** switches between a tiled image and one scaled to the window, **Background image attachment** switches between scrolling with the page and staying fixed.

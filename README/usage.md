Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-giphy
```

Then give the shortcode the ID of a GIF, the letters and digits that end its address on GIPHY:

```go-html-template
{{< giphy Cu0Iqwal4cPyU >}}

{{< giphy id=Cu0Iqwal4cPyU alt="Gandalf runs" slug=gandalf height=200 >}}
```

- `alt` describes the GIF to those who cannot see it.
- `slug` is the name of the file on the site.
- `width` and `height` set its size. Without either, it is at most 300 pixels high.
- `class` is that of the figure and the image, `center` by default.

The build downloads the GIF, unless it lies next to the page as `Cu0Iqwal4cPyU.webp`, or with a name before the ID, as in `gandalf-Cu0Iqwal4cPyU.webp`.

Slugs may also be in the site's data, in `data/giphy.yaml`, by ID. [The example site](exampleSite/data/giphy.yaml) has some.

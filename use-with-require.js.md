Use with [require.js](http://requirejs.org/)

```html
<img id="preview" alt="imageClipper preview">
```

```js
<script src="/path/to/require.js"></script>
<script>
    define(function() {
        var ImageClipper = require('./dist/imageClipper.js');
        var clipper = new ImageClipper();
        clipper.loadImageFromUrl('/path/to/image.jpg', function() {
            this.crop(x, y, width, height)
            .toDataURL(function(dataUrl) {
                console.log('cropped!');
                preview.src = dataUrl;
            });
        });
    });
</script>
```
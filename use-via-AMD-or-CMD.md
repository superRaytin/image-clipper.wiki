Use via AMD, such as [require.js](http://requirejs.org/)

```html
<img id="preview" alt="imageClipper preview">
```

```js
<script src="/path/to/require.js"></script>
<script>
    define(function() {
        var imageClipper = require('./dist/imageClipper.js');
        imageClipper('/path/to/image.jpg', function() {
            this.crop(x, y, width, height)
            .toDataURL(function(dataUrl) {
                console.log('cropped!');
                preview.src = dataUrl;
            });
        });
    });
</script>
```

Use via CMD, such as [sea.js](http://seajs.org/)

```js
<script src="/path/to/sea.js"></script>
<script>
    seajs.use('./dist/imageClipper.js', function(imageClipper){
        imageClipper('/path/to/image.jpg', function() {
            this.crop(x, y, width, height)
            .toDataURL(function(dataUrl) {
                console.log('cropped!');
                preview.src = dataUrl;
            });
        });
    })
</script>
```
## **clicktag** _[klɪktaeg]_: URL to be opened on click.

For HTML5 ADs clicktag has to be passed to the AD via iframe URL.
The Ad will use location.search or something similar to read this value by its key.

One AD may have more than one clicktags and fields where to click.
To support each field the iframe URL has to have one separate key for each URL.
The key has to be counted up starting by 2.

Example of an iframe with clicktags:

```
<iframe src="https://my.domain.com/index.html?
    clicktag=http%3A%2F%2Fwww.adserver.com%2Fclick%3F...&
    clicktag2=http%3A%2F%2Fwww.adserver.com%2Fclick%3F...&
    frameId=leaderframe">
</iframe>
```

The AD has to use a script like [this](https://github.com/Unitadtechnologystandards/HTML5Lib/blob/master/src/creative/Clicktag.js) to get those values and set it as href or window.open var

## FAQ


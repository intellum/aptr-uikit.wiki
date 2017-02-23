# RangeSlider
The rangeSlider component is used to slide between different sets of values.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/RangeSliderExampleScreenshot.png)

### Props
The props needed for this component are listed and explained below:

* ``onChange`` - This prop must be a ``function``.

* ``step`` - This prop must be a ``number``.

* ``min`` - This prop must be a ``number``.

* ``max`` - This prop must be a ``number``.

* ``defaultValue`` - This prop must be a ``number``.

### Example
```javascript
<RangeSlider
    onChange={(value) => console.log('range slider value:', value)}
    step={1}
    min={1}
    max={100}
    defaultValue={30}
```

### Related
* [RangeSlider](https://github.com/appitierre/aptr-uikit/wiki/Progress-Bar)


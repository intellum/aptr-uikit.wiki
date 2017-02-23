# StarRating

The Star Rating component consists of flatButtons. It's best use would be if you were creating a voting system.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/StarRatingExampleScreenshot.png)

### Props
The props needed for this component are listed and explained below:

* ``total`` - This prop must be a ``number``

* ``value`` - This prop must be a ``number``

* ``onChange`` - This prop must be a ``function``

### Example
```javascript
<StarRating
    total={5} 
    value={this.state.starValue} 
    onChange={this.onStarRatingChanged}
/>

// ...React Component
getInitialState: function() {
    return {
        value: 3
    }
},
```
### Related
* [FlatButton](https://github.com/appitierre/aptr-uikit/wiki/Flat-Button)
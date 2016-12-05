# SearchBar
The search bar component allows the user to query results by typing inside the input field. The component consists of one secondary button and a input element.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/SearchBarExampleScreenshot.png)

### Props
The props needed for this component are listed and explained below:

* ``onClick`` - This prop must be a ``function``

* ``onChange`` - This prop must be a ``function``. Remember that the onChange always passes up the `event.target.value`.

### Example
```javascript
<SearchBar 
    onClick={this.onClick} 
    onChange={this.onChange} 
/>

// ...React Component
onClick: function() {
    console.log('this search button has been clicked');
},

onChange: function(value) {
    this.setState({
        searchText: value
    })
},
```

### Related
* [Button](https://github.com/appitierre/aptr-uikit/wiki/Button)
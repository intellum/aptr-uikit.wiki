# CssBorderSelector
The Css Border Selector component consists of 5 button elements. As the title of the component suggests this would be best used as a selector for borders. You have the ability to select all the borders by clicking the middle button, or alternatively you could be creative and individually select what sides you want to be borderd.  
### Props
The props needed for this component are listed and explained below:

* ``top`` - This prop must be a ``boolean``. The true or false would tell the top selector of the component whether it is selected or not.

* ``bottom`` - This prop must be a _booleane_. The true or false would tell the bottom selector of the component whether it is selected or not.

* ``right`` - This prop must be a _booleane_. The true or false would tell the right selector of the component whether it is selected or not.

* ``left`` - This prop must be a _booleane_. The true or false would tell the left selector of the component whether it is selected or not.

* ``onChange`` - This prop must be a _function_. The onChange function gets triggered every time a selectors state changes. Inside the component, the function passes back the ``boolean`` value of each selector.
     
### Example
```javascript
var topValue = this.state.topValue;
var rightValue = this.state.rightValue;
var bottomValue = this.state.bottomValue;
var leftValue = this.state.leftValue;
<CSSSelector
    top={topValue}
    right={rightValue}
    bottom={bottomValue}
    left={leftValue}
    onChange={}
/>

// ...React Component
onChange: function(top, right, bottom, left) {
    this.setState({
        top: top,
        right: right,
        bottom: bottom,
        left: left
    });
}

```

### Related
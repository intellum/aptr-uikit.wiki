# CSSBorderSelector

### Props
The props needed for this component are listed and explained below:

**top** - This prop must be a _booleane_. The true or false would tell the top selector of the component whether it is selected or not.

**bottom** - This prop must be a _booleane_. The true or false would tell the bottom selector of the component whether it is selected or not.

**right** - This prop must be a _booleane_. The true or false would tell the right selector of the component whether it is selected or not.

**left** - This prop must be a _booleane_. The true or false would tell the left selector of the component whether it is selected or not.

**onChange** - This prop must be a _function_. The onChange function gets triggered every time a different selectors state changes. Inside the component, the function passes back the booleane value of each selector so try to make use of this!
     
### Example
```javascript
<CSSSelector
    top={}
    right={}
    bottom={}
    left={}
    onChange={}
/>
```

### Related
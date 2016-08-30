# ButtonGroup
This component is useful for grouping a series of buttons together on a single line. 

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/ButtonGroup.png)

### Props
The props needed for this component are listed and explained below:
* ``className`` - This prop must be a ``string``.
* ``buttonType`` - This prop must be a ``string``.
* ``value`` - This prop must be a ``string``.
* ``buttons`` - This prop must be a ``object``.
* ``onChange`` - This prop must be a ``function``

### Example
```javascript
<ButtonGroup 
    onChange={this.onChange} 
    buttonType="primary" 
    value="menu"
    className="group-view" 
    buttons={
        [{"_icon": "menu", "_value": "menu"}, 
         {"_icon": "trash", "_value": "trash"}, 
         {"_icon": "check", "_value": "check"} 
        ]} 
/>
// ...React Component
onChange: function() {
    console.log("this component has been changed")
}
```
### Related
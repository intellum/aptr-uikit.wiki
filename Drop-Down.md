# DropDown
A dropDown component is used to select between different choices in a form styled way.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/DropDownExampleScreenshot.png)

### Props
The props needed for this component are listed and explained below:

* ``icon`` - This prop must be a ``string``.

* ``text`` - This prop must be a ``string``.

* ``component`` -  This prop must be a ``component``. The dropDown component passes the component, a closeDropDown function which you can use as a prop to close the dropdown in your own component.

### Example
```javascript
<DropDown
	icon="menu"
	text="Click here to open dropdown" 
	component={
		<DropDownItems/>
	}
/>
```

### Related
* [SelectOption](https://github.com/appitierre/aptr-uikit/wiki/Select-Option)
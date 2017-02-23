# Toggle
This ui element displays to the user an on or off looking choice.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/ToggleExampleScreenshot.png)

### Props
The props needed for this component are listed and explained below:

* ``initialValue`` - This prop must be a ``boolean``.

* ``toggleId`` - This prop must be a ``string``.

* ``onChange`` - This prop must be a ``function``.

### Example
```javascript
<Toggle 
    initialValue={false}
    toggleId="toggle-id"
    onChange={this.onChange}
/>

// ...React Component
onChange: function() {
    console.log("This component has been changed");
}
```

### Related
* [CheckListItem](https://github.com/appitierre/aptr-uikit/wiki/Check-List-Item)
# Folder
The folder component allows is a styled component, to display to the user that your items are separated out into different items.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/Folder.png)

### Props
The props needed for this component are listed and explained below:

* ``folder`` - This prop must be a ``string``.
* ``key`` - This prop must be a ``number``.
* ``icon`` - This prop must be a ``string``.

### Example
```javascript
var Folders = [
    {
        text: "Maths",
        _color: "red",
        className: "maths-folder" 
    },
        text: "Maths",
        _color: "red",
        className: "maths-folder"
    {
    }
];

// ...React Component
return _.map(Folders, function(tag, index) {
    return (
        <Folder
            folder={tag}
            key={index}
            icon="tag"  
        />
    ) 
}, this)
```

### Related
* [FlatButton](https://github.com/appitierre/aptr-uikit/wiki/Flat-Button)
* [Card](https://github.com/appitierre/aptr-uikit/wiki/Card)
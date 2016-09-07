# SelectOption
The select option component allows the user to select a value from a series of options.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/SelectOption.png)

### Props
The props needed for this component are listed and explained below:

* ``className`` - This prop must be a ``string``.

* ``value`` - This prop must be a ``string``.

* ``options`` - This prop must be a ``array of objects`` with the given keys shown in the example.

### Example
```javascript
<SelectOption
    className="options"
    value="Ascending"
    options={[
        {
            text: 'Ascending',
            _value: 'Ascending',
            index: 0,
            onClick: this.onClick
       },
       {
           text: 'Descending',
           _value: 'Descending',
           index: 1,
           onClick: this.onClick
       },
       {
          text: 'Recent',
          _value: 'Recent',
          index: 2,
          onClick: this.onClick
       },
       {
         text: 'Oldest',
         _value: 'Oldest',
         index: 3,
         onClick: this.onClick
       }
    ]}
/>
```
### Related

* [Button](https://github.com/appitierre/aptr-uikit/wiki/Button)
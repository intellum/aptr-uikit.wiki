# Pagination
The pagination component is used to navigate through pages quickly and easily.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/Pagination.png)

### Props
The props needed for this component are listed and explained below:

* ``currentPage`` - This prop must be a ``number``

* ``totalPages`` - This prop must be a ``number``

* ``buttonType`` - This prop must be a ``string``

* ``className`` - This prop must be a ``string``

### Example
```javascript
<Pagination 
    currentPage={1}
    totalPages={0}
    buttonType="secondary"
    className="course"
/>

```

### Related
* [Button](https://github.com/appitierre/aptr-uikit/wiki/Button)
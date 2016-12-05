# CollectionItem
A collection item Similarly too a list item takes in a range of different elements. A Collection element usually consist of a content item and an action item underneath. 

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/CollectionItemExampleScreenshot.png)

### Props
* ``className`` - This prop must be a ``string``.
* ``contentComponent`` - This prop must be a ``component``.
* ``actionsComponent`` - This prop must be a ``component``.

### Example
```javascript
<CollectionItem 
    className="course-collection-item" 
    contentComponent={<CollectionItemContent 
       title="The Title" 
       body="this body this body this body this body" 
    />} 
   actionsComponent={<CollectionItemAction />} 
/>
```
### Related
* [Button](https://github.com/appitierre/aptr-uikit/wiki/Button)
* [CheckListItem](https://github.com/appitierre/aptr-uikit/wiki/Check-List-Item)
* [List](https://github.com/appitierre/aptr-uikit/wiki/List)
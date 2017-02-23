# Card
The card component displays content and items inside of it, and looks similar to a playing card.

![](https://github.com/appitierre/aptr-uikit/blob/master/src/images/CardExampleScreenshot1.png)
 
### Props

There are no props needed for this component, you pass in what you want to render inside the actionBar as a child of the component. Look at example for a better understanding.

### Example
```javascript
<Card className="asset review">
    <Button 
        type="primary" 
        text="for card component" 
        onClick={this.onClick}/>
    <div>
        card component
    </div>
</Card
```
### Related
* [Button](https://github.com/appitierre/aptr-uikit/wiki/Button)
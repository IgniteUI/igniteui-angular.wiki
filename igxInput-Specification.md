`igxInput` directive should be used to add inputs in your markup.

## User Stories 
### Developer

As a developer I want to be able to provide a way to type text, numbers or mixed-format types.

```html
<input type="text" igxInput [(ngModel)]="user.name"/>
```

### End user
The input should provide a way to type in different values.

##Acceptance criteria 
1. Have input that is focusable.
2. Have input that provides a way to type characters.
3. Handle events like blur and focus.

## Functionality
### End User Experience 
The igxInput should always provide capability to type in characters.

### API
* Methods
 * `placeholder()` - Get input placeholder.
* Methods Internal 
 * `filled()` - Used to configure form group CSS class.
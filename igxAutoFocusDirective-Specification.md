## Overview
`IgxAutoFocus` should focus the element it is applied on.

```html
 <input type="text" [igxAutoFocus]="true" />
```

## User Stories
### Developer
As a developer I want to be able to force auto focus to any given element.

### End User
The focus goes to the element where directive is applied.

## API

### Inputs
| Name | Type | Description |
| :--- |:--- | :--- |
| igxAutoFocus | boolean | Determines whether the element should be auto focusable

### Accessors
| Name | Type | Description |
| :--- |:--- | :--- |
| focused | boolean | Returns whether the element is focused or not.
| nativeElement | ElementRef | Returns the nativeElement of the element where the directive was applied.

### Methods
| Name | Type | Description |
| :--- |:--- | :--- |
| trigger | void | Triggers the focus of the element.
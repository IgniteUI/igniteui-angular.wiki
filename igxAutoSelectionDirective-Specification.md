## Overview
`IgxAutoSelection` should select the element it is applied on.

```html
<input type="text" [igxAutoSelect]="true" />
```

## User Stories
### Developer
As a developer I want to be able to force auto text range selection to any focused element with text content.

### End User
As an end user I would like to be able to make text selection of given element with text content when it is focused.

### Integration scenarios
To trigger auto selection of igxGrid cell text value when we are in an edit mode.

## API

### Inputs
| Name | Type | Description |
| :--- |:--- | :--- |
| igxAutoSelect | boolean | Determines whether the element should be auto selectable.

### Accessors
| Name | Type | Description |
| :--- |:--- | :--- |
| selected | boolean | Returns whether the element is selected or not.
| nativeElement | ElementRef | Returns the nativeElement of the element where the directive was applied.

### Methods
| Name | Type | Description |
| :--- |:--- | :--- |
| trigger | void | Triggers the selection of the element.
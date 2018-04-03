## Overview
`IgxAutoSelection` should select the element it is applied on.

```html
<input type="text" [igxAutoSelect]="true" />
```

## User Stories
### Developer
As a developer I want:
* to be able to force auto selection to any given element.
* to be able to set the direction of the selection from back to front or vice versa.

```html
<input type="text" [igxAutoSelect]="true" [selectionDirection]="direction" />
```

### End User
The selection goes to the element where directive is applied.

## API

### Inputs
| Name | Type | Description |
| :--- |:--- | :--- |
| igxAutoSelect | boolean | Determines whether the element should be auto selectable.
| selectionDirection | selectionDirectionEnum | Determines from where to start to selection.

### Accessors
| Name | Type | Description |
| :--- |:--- | :--- |
| selected | boolean | Returns whether the element is selected or not.
| nativeElement | ElementRef | Returns the nativeElement of the element where the directive was applied.

### Methods
| Name | Type | Description |
| :--- |:--- | :--- |
| trigger | void | Triggers the selection of the element.
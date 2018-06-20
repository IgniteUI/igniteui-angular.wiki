# Combo Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Test Scenarios](#test-scenarios)
4. [Functionality](#functionality)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

## Revision History

| Version | User             | Date           | Notes                                     |
|--------:|------------------|----------------|-------------------------------------------|
| 0.1     | Viktor Slavov    | May 8, 2018    | Initial Draft                             |
| 0.2     | Plamena Miteva   | May 10, 2018   | Test Scenarios                            |
| 0.3     | Nikolay Alipiev  | May 11, 2018   | Features and API                          |
| 0.4     | Nikolay Alipiev  | May 11, 2018   | Features and API after first review       |
| 0.5     | Nikolay Alipiev  | June 6, 2018   | Features and API Update                   |
| 0.6     | Nikolay Alipiev  | June 20, 2018  | Features and API Update                   |

## <a name='overview'>1. Overview</a>

### Objectives
The `igx-combo` provides a powerful input, combining features of the basic HTML `input`, `select` and the IgniteUI for Angular `igx-drop-down` controls

## <a name='user-stories'>2. User Stories</a>

#### As an end user, I want to:
* have an input that allows me to select a single item from a dropdown menu
* have an input that allows me to select multiple items from a dropdown menu:
    - where each item marked as selected has a distinct visual
    - where each item marked as selected has a distinct visual style as well as a checkbox
* have an input that allows me to type in a value if I cannot find it in the listed options
* to be able to easily empty the input after I have selected an item
* to be able to easily empty the input after I have selected multiple items
* have my browser quickly load lots of list items
* be able to easily and quickly navigate through the list of items
* be able to start typing in the input and have the suggested options filtered accordingly
* be able to have the suggestions dropdown pop up by using my keyboard
* be able to select and confirm one option from the dropdown by using my keyboard
* be able to select and confirm multiple options from the dropdown by using my keyboard
* be able to clear any selected options from the dropdown by using my keyboard
* be able to close the dropdown without selecting anything
* be able to close the dropdown without selecting anything by using my keyboard


### Developer Stories

#### As a developer, I want to
* get/set the selection type of the input (single/multiple) - only multiple selection mode with checkboxes
* get/set whether the field is required (required: true/false)
* get/set the value(s) that are selected (single/multiple/clear)
* get/set the editing state of the input (read-only: true/false)
* bind the control to an array of primitive values (string, number)
* bind the control to an array of objects and:
    - be able to specify which property should be used for the text value
    - be able to specify which property should be used for the value
* bind the control to a remote set of data 
* specify a template for the way data should be visualized inside the dropdown
* alter the data to which the control is bound during runtime
* filter the data of the dropdown during runtime
* be notified, when the value of the input has changed
* be notified, when the dropdown of the input is shown
* be notified, when the user fires keyboard events inside of the input's dropdown

## <a name='test-scenarios'>3. Test Scenarios</a>

### Automation
* Dropdown menu popup gets displayed when 
    - dropdown button is pressed
    - The combo itself is pressed
    - Down Arrow key is pressed
* When opened the dropdown popup can be closed by 
    - pressing the dropdown button
    - The textbox is pressed
    - when focus is in the search input - Up Arrow key
    - pressing ESC or Enter key
* The dropdown can be closed without selecting anything
* onDropdownOpened is fired on opening the dropdown list
* onDropdownClosed is fired on closing the dropdown list
* Pressing Home key scrolls up to the first item of the dropdown list
* Pressing End key scrolls down to the last item of the dropdown list
* Combo list gets filtered on every stroke while typing in the textbox
* Clearing the filter textbox restores the initial combo dropdown list 
* onFilterChange event is triggered on every user modification of the input value
* Dropdown list appearance can be customized by applying igComboBoxTemplate
* Combo's input text box is read-only and user is not able to type in
* Combo displays a default value or throws an exception when the required property is set to true and input value is not provided (?)
* When grouping is enabled, the dropdown displays correctly all groups and their items
* When suggestions are enabled whenever the user modifies the input value, the combo automatically completes the user input with the first text match
* When suggestions are enabled and the first text match does not begin with the current user input, the combo does not display any suggestions
* When custom values are enabled, combo shows a 'Press enter to add' info icon on typing in the text input (?)
* When custom values are enabled, pressing Enter key preserves the new item in the dropdown list (?)
* Pressing clear button while typing dismisses the input text
* Typing custom value that matches an item from the list selects it (will we allow duplicates?) 
* In case the typed custom value matches an already selected item, the component will remove the corresponding tag(?)
* All selected items are appended to the input textbox separated by comma
* Deselected item is removed from the textbox
* A dropdown list item can be selected by    
    - navigating with the up and down keys and pressing Enter key 
    - checking its check box
* User can deselect an item by      
    - navigating with the up and down keys and pressing Space key 
    - unchecking the item's check box
* The SelectAll option selects/deselects all dropdown list items when checked/unchecked
* When items are grouped user is able to select only list items, not the group headdings
* When using key navigation to move up and down the items list the current item is focused and movement starts from the last selected item if any or from the first item in the list if no list item is selected
* onSelectionChange event is triggered when an item is being selected or deselected
* Selected items and their checkboxes are highlighted in the dropdown list
* Clear button should empty the input
* Combo can be bound to an array of primitive data
* Combo can be bound to an array of objects
* Combo can be bound to a remote service
* Combo can be bound to an asynchronous pipe
* Combo can be bound to a streaming of data
* Combo can be rendered when no data is provided
* The data can be changed at runtime
* Combo applies all appropriate classes on initialization
* "igx-combo__item--selected" class will be applied to all selected items
* "igx-combo__item--disabled" class will be applied to all disabled items 
* "igx-combo__item--focused" class will be applied to the focused item
* "igx-combo__item--hovered" class will be applied to hovered item(?)
* "igx-combo__group-header" class will be applied to all group headings when items are filtered
* Vertical scrollbar is not visible when the items fit inside the dropdown
* Vertical scrollbar is visible when the items does not fit inside the dropdown 
* Items are added to the textbox in the order they are selected
* Selecting an item using the ‘selectItems’ method will add the item to the selected collection or will override the selection according to its’ second parameter
* The dropdown can be closed without selecting anything
* Escape key should clear the textbox input and close the dropdown list
* The SPACE key is not allowed inside the filtering box
* When no results are filtered, the 'Select All' checkbox should not be visible
* When no results are filtered for a group, the group header should not be visible
* After adding a custom value, the 'Select All' checkbox should appear checked

### Manual
* Browser loads the combo dropdown list with a big number of items in a timely manner
* Scrolling the combo dropdown list with a big number of items is fast

## <a name='functionality'>4. Functionality</a>

4.1. End User Experience

Users are provided with an input field that has a dropdown with possible values. 
The user can open the dropdown using the keyboard or by clicking the dropdown button or the textbox itself.
The user can choose a value from the dropdown (using either mouse or keyboard).
The user can type into the filtering input and the dropdown will display only the appropriate matching values. 
Depending on the setup of the control, the user can also enter custom values. 
The user can select a single value or multiple values.
Values can be cleared.

4.2. Developer Experience

Adding a combo-box:

```html
<igx-combo #myCombo [data]="localData"></igx-combo>
```
4.3 Features
* Data Binding
  * Local Data
  * Remote Data
* Value Binding
* Custom Value
* Allow Adding Custom Value
* Virtual Drop Down Items
* Multiple Selection with checkboxes (the only state)
  * Selected items are separated with comma
  * Selected items cannot be edited
  * Selected items can be deselected only from checkboxes
  * The search input is placed at the top of the drop down
  * Select All at the top of all items
* Filtering
* Grouping
* Templates - item, header, footer, group, empty, add new item, action failure
* Cascading Combos
* Forms support - Template Driven and Reactive Forms

4.4. Keyboard Interaction
* Navigate through open drop down items - Arrow Up, Arrow Down, Home, End
* Select an item - Space ()
* Open/Close Drop Down - Arrow Up, Arrow Down, Ecs, Enter

4.5 API
### Properties

1. `IgxComboComponent`

| Name                     | Description                                       | Type                        |
|--------------------------|---------------------------------------------------|-----------------------------|
|  `data`                  | combo data source                                 | any                         |
|  `value`                 | combo value                                       | string                      |
|  `allowCustomValue`      | enable/disables combo custom value                | boolean                     |
|  `valueKey`              | combo value data source property                  | string                      |
|  `displayKey`            | combo dispaly data source property                | string                      |
|  `groupKey`              | combo item group                                  | string                      |
|  `width `                | defines combo width                               | string                      |
|  `heigth`                | defines combo height                              | string                      |
|  `itemsMaxHeight `       | defines drop down height                          | string                      |
|  `itemsMaxWidth `        | defines drop down width                           | string                      |
|  `itemHeight `           | defines drop down item height                     | string                      |
|  `placeholder `          | defines the "empty value" text                    | string                      |
|  `searchPlaceholder `    | defines the placeholder text for search input     | string                      |
|  `collapsed`             | gets drop down state                              | boolean                     |
|  `disabled`              | defines whether the control is active or not      | boolean                     |
|  `ariaLabelledBy`        | defines label ID related to combo                 | boolean                     |

* *Note:* the combo items inside of the combo drop down have a minimum height of `2 rem`
### Methods

| Name             | Description                 | Return type          | Parameters                  |
|----------------- |-----------------------------|----------------------|-----------------------------|
| `open`           | Opens drop down             | `void`               | `None`                      |
| `close`          | Closes drop down            | `void`               | `None`                      |
| `toggle`         | Toggles drop down           | `void`               | `None`                      |
| `selectedItems`  | Get current selection state | `Array<any>`         | `None`                      |
| `selectItems`    | Select defined items        | `void`               | items: `Array<any>`, clearCurrentSelection: `boolean` |
| `deselectItems`  | Deselect defined items      | `void`               | items: `Array<any>`         |
| `selectAllItems` | Select all (filtered) items | `void`               | ignoreFilter?: `boolean` - if `true` selects **all** values |
| `deselectAllItems` | Deselect (filtered) all items | `void`           | ignoreFilter?: `boolean` - if `true` deselects **all** values |

### Events
| Name                | Description                                                             | Cancelable   | Parameters                              |
|------------------   |-------------------------------------------------------------------------|------------- |-----------------------------------------|
| `onSelectionChange` | Emitted when item selection is changing, before the selection completes | true         | { oldSelection: `Array<any>`, newSelection: `Array<any>`, event: Event } |
| `onSearchInput`     | Emitted when an the search input's input event is triggered             | false        | { searchValue: `string` }               |
| `onAddition`        | Emitted when an item is being added to the data collection              | false        | { oldCollection: `Array<any>`, addedItem: `<any>`, newCollection: `Array<any>` }|
| `dropDownOpening`   | Emitted before the dropdown is opened                                   | false        | { event: Event }                        |
| `dropDownOpened`    | Emitted after the dropdown is opened                                    | false        | { event: Event }                        |
| `dropDownClosing`   | Emitted before the dropdown is closed                                   | false        | { event: Event }                        |
| `dropDownClosed`    | Emitted after the dropdown is closed                                    | false        | { event: Event }                        |

## <a name='aria-support'>5. ARIA Support</a>
The following components gets the corresponding aria attributes:

The igxCombo component without text or label should be given a meaningful label via aria-label or aria-labelledby.

The igxCombo component has role="listbox" and options inside select have role="option".

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>

Following the Material Design Guidelines the following setting were omitted, to allow easy configuration of the feature:

  - Drop down items inside of the combo have a minimum height of `2 rem`

Due to limitations imposed by different browsers, be aware of the following:

  - In Firefox and IE, the combo input displays a cursor even though input is disabled
  - Hitting the *Backspace* key while on a disabled input in IE functions as the browser's *Back* navigation button
###TBD

## <a name='references'>7. References</a>
[igxCombo Component Issue](https://github.com/IgniteUI/igniteui-angular/issues/1260)
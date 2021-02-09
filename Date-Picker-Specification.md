# Date Picker Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**

**Developer Name**

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Stefan Ivanov | Date: 

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Platform Architect Name | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Names of Developers and Designers  | Date              |                                           |

## <a name='overview'>1. Overview</a>

Provide an Angular native date picker widget that uses the `igx-calendar` and lets users input or select a date value. The display and input formats are customizable.

If the input field is editable, the user can type a date or select one from the calendar that appears in a dropdown below the input field.

Here is the basic definition of an `igx-date-picker`:
```html
<igx-date-picker [(ngModel)]="date">
    <label igxLabel>Date</label>
</igx-date-picker>
```

The default user experience includes a read-only input that holds a single date in the following format - `MM/dd/yyyy`. Clicking on the input will result in a dropdown pop-up that will hold a calendar from which an end-user may select a value.

### Objectives

- Selecting a date from the calendar
- Dropdown and dialog modes for the calendar
- Typing, pasting, dragging, and dropping a date string (in a pre-defined format) into the editor
- Support for min and max dates
- Model binding and custom validation
- Customizable formats for the mask in and outside of edit mode
- Keyboard navigation in the editor with specified key combinations for expanding and collapsing of the calendar (dropdown mode)
- Ability to change the orientation of the calendar's header - horizontal or vertical (dialog mode)
- Keyboard navigation in the calendar
- Highlight of today's date, customizable week start, customizable previous' and next month's visible days, customizable amount of months' views, week numbers
- Customizable positioning and open/close animation of the calendar
- ARIA support

### Changing the label

```html
<igx-date-picker>
    <label igxLabel>Custom Label</label>
</igx-date-picker>
```

### Setting prefixes and suffixes

The `igxPrefix` and `igxSuffix` directives may be used to determine where the templated element will be placed.

Here is an example with the `igx-icon`:
```html
<igx-date-picker #picker>
    <igx-icon igxSuffix (click)="picker.open()">
        calendar_view_day
    </igx-icon>
</igx-date-picker>
```

You can add multiple instances of the `igxPrefix` and `igxSuffix` directives which will stack one after the other. For example, these could be used to provide the end-user with the ability to spin a date portion with two buttons. Also, having projected icons like this will not affect the default toggle icon.

```html
<igx-date-picker #picker>
    <igx-icon (click)="picker.increment(DatePart.Days)" igxSuffix>expand_more</igx-icon>
    <igx-icon (click)="picker.decrement(DatePart.Days)" igxSuffix>expand_less</igx-icon>
</igx-date-picker>
```

Additionally, the `IgxPickerToggleComponent` can be used as wrapper around a projected element which adds a default click handler to it. It should also be mentioned that this acts as an override to the default toggle icon and as such cannot be stacked.
```html
<igx-date-picker>
    <igx-picker-toggle igxPrefix>
       <igx-icon>calendar_view_day</igx-icon>
    </igx-picker-toggle>
</igx-date-picker>
```

### Acceptance criteria

All user stories must be satisfied.

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - Story 1: I want to be able to implement a shortcut for the current day.
 - Story 2: I want to be able to show and hide leading and trailing days from the previous and the following month visually identifying them as such.
 - Story 3: I want to be able to set the starting/first day of the week and the date format based on their locale.
 - Story 4: I want to have a mechanism for canceling the closing of the date picker dropdown/dialog.
 - Story 5: I want to have a default template that does not require any additional configuration.
 - Story 6: I want to be able to bind `ngModel` to the date picker.
 - Story 7: I want to be able to provide custom formatting functionality.
 - Story 8: I want to be able to set a label in the editor.
 - Story 9: I want to be able to set a placeholder in the editor.

**End-user stories:**

 - Story 1: I want to be able to visually identify what day it is today – a day of the week, date of the month.
 - Story 2: I want to be able to visually differentiate the selected date.
 - Story 3: I want to be able to visually differentiate business, weekend, and disabled days.
 - Story 4: I want to be able to navigate to upcoming and past months and years in different ways. (scroll, swipe, arrows, keyboard).
 - Story 5: I want to be able to navigate the calendar with the keyboard.
 - Story 6: I want to be able to edit dates in the editor (dropdown mode).
 - Story 7: I want to be informed if the dates I've entered are valid and within range (if such is specified).

## <a name='functionality'>3. Functionality</a>

- Date input or selection
    - If the picker is in a dropdown mode, selecting a date from its calendar will automatically fill in the input field with the corresponding value after which the dropdown is collapsed. If the picker is in a dialog mode, the user will have to press the confirmation button (by default `OK`) which will then fill in the value in the editor. Pressing the `CANCEL` (by default) button will revert any selection made. Both of these buttons will result in the dialog hiding when pressed.
- Calendar
    - Year/Month/Day navigation 
    - Today’s Date Highlight
    - leading/trailing month days (configurable)
    - First day of the week configuration support 
- Custom date display format
    - The `IgxDatePicker` makes use of [IgxDateTimeEditor](https://github.com/IgniteUI/igniteui-angular/wiki/DateTime-Editor-Specification) which allows passing in of display format based on Angular [DatePipe](https://angular.io/api/common/DatePipe)'s standards.
    - Custom formatting can be applied using the `inputFormat` property.
- Date Validation (min/max check) 
    - Min and max values can be set which can additionally configure the validity of the picker. Additionally, the calendar will display all dates that are outside of the min-max range as grayed out and they will not be selectable from its UI. If a date that is outside of the specified range is written in the editable editor, the picker will become invalid after blurring (by default).

3.1. End-User Experience

A user can select a date from the calendar, be it in dropdown or dialog mode. In dialog mode the input will always be read-only and clicking anywhere on it will open the dialog. In dropdown mode, a user will be able to type, copy/paste, drag/drop values in the editor. Opening of the dropdown menu is achieved through a key combination or by clicking on the toggle icon.

3.2. Developer Experience

By default, the date picker will be in a dialog state with a read-only input. Templating of icons and placeholders is achieved through content projection.

3.3. Globalization/Localization

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
|<kbd>Alt</kbd> + <kbd>&darr;</kbd> | Opens the drop-down calendar and focuses it |
|<kbd>Alt</kbd> + <kbd>&uarr;</kbd> | Closes the drop-down and focuses the last focused input field |
|<kbd>Esc</kbd> | Closes the drop-down and focuses the last focused input field |

* For keyboard navigation inside of an editable editor please refer to [IgxDateTimeEditorDirective specification](https://github.com/IgniteUI/igniteui-angular/wiki/DateTime-Editor-Specification#keyboard-navigation)

### Validation
Validation should work as expected in both scenarios - dropdown mode with an editable input and dialog mode with a read-only input.

3.5. API

### Options

| Name | Description | Type |
|:-----|:------------|:----|
| id | `attr.id` of the picker. | string |
| mode | Sets whether `IgxDatePickerComponent` is in dialog or dropdown mode. | InteractionMode |
| value | The value of the editor. | Date |
| minValue | The minimum value required for the picker to remain valid. | Date \| string |
| maxValue | The maximum value required for the editor to remain valid. | Date \| string |
| displayFormat | The display value of the editor. | string |
| inputFormat | The format that the editor will use to display the date/time. | string |
| formatOptions | The calendar's format options for the day view. | IFormatOptions | 
| specialDates | Dates that will be marked as special in the calendar. | DateRangeDescriptor[] |
| disabledDates | Dates that will be disabled in the calendar. | DateRangeDescriptor[] |
| formatViews | Determines if `day`, `month` and `year` will be rendered in the calendar. `locale` and `formatOptions` are taken into account as well, if present. | IFormatViews |
| displayMonthsCount | Sets the number of displayed month views. Default is `2`. | number |
| hideOutsideDays | Sets whether dates that are not part of the current month will be displayed. Default is `false`. | boolean |
| showWeekNumbers | Shows or hides week numbers. | number |
| tabindex | The editor's tabindex. | number |
| weekStart| Sets the start day of the week. | number |
| locale | Locale settings used in displayFormat. | string |
| overlaySettings | Changes the default overlay settings used by the `IgxDatePickerComponent`. | OverlaySettings |
| placeholder | Sets the placeholder text for empty input. | string |
| disabled | Disables or enables the picker. | boolean |
| outlet | The container used for the pop up element. | IgxOverlayOutletDirective \| ElementRef |
| type | Determines how the picker will be styled. | IgxInputGroupType |
| spinLoop | Determines if the currently spun date segment should loop over. | boolean |
| cancelButtonLabel | The label of the `cancel` button. No button is rendered if there is no label provided. | string |
| todayButtonLabel | The label of the `select today` button. No button is rendered if there is no label provided. | string |
| headerOrientation | Determines whether the calendar's header renders in `vertical` or `horizontal` state. Applies only in `dialog` mode. | HeaderOrientation |

### Methods

| Name | Description | Return type |
|:-----|:------------|:----|
| select | Accepts a Date object and selects the corresponding date from the calendar. | void |
| deselect | Deselects the calendar's date. | void |
| selectToday | Selects today in the calendar. | void |
| clear | Clears the picker's input. | void |
| open | Opens the calendar. | void |
| close | Closes the calendar. | void |
| toggle | Toggles the calendar between opened and closed states. | void |
| increment | Accepts a `DatePart` and increments it by one. If no value is provided, it defaults to the part at the position of the cursor. | void |
| decrement | Accepts a `DatePart` and decrements it by one. If no value is provided, it defaults to the part at the position of the cursor. | void |

### Events

| Name | Description | Emitted with |
|:-----|:------------|:----|
| selecting | Fired before the picker finishes a selection, cancelable. | IBaseCancelableBrowserEventArgs |
| selected | Fired when the selected date value has changed. | Date |
| opening | Fired when the calendar has started opening, cancelable. | IBaseCancelableBrowserEventArgs |
| opened | Fired after the calendar has opened. | IBaseEventArgs |
| closing | Fired when the calendar has started closing, cancelable. | IBaseCancelableBrowserEventArgs |
| closed | Fired after the calendar has closed. | IBaseEventArgs |
| valueChange | Emitted when the picker's value changes. | Date |
| validationFailed | Emitted when the picker enters an invalid state. | IDatePickerValidationFailedEventArgs |

#### API Reference:
 - [`IBaseEventArgs`](https://www.infragistics.com/products/ignite-ui-angular/docs/typescript/latest/interfaces/ibaseeventargs.html)
 - [`CancelableBrowserEventArgs`](https://www.infragistics.com/products/ignite-ui-angular/docs/typescript/latest/interfaces/cancelablebrowsereventargs.html)
 - [`DatePart`](https://www.infragistics.com/products/ignite-ui-angular/docs/typescript/latest/enums/datepart.html)

## <a name='test-scenarios'>4. Test Scenarios</a>

**Interaction**

* Scenario 1: Toggle icon should open/close the dropdown and keep the current selection.
* Scenario 2: `Alt` + `ArrowDown`/`ArrowUp` keys should open/close the dropdown.
* Scenario 3: `Space` key opens the dropdown; `Enter` key closes it and the input accepts current selection.
* Scenario 4: `Escape` key closes the dropdown discarding the selected date in the calendar.
* Scenario 5: Selecting a date from the dropdown closes the calendar and the input accepts the current selection.
* Scenario 6: Clear button should reset the date value.
* Scenario 7: User is able to navigate through date parts using the arrow keys.
* Scenario 8: User is able to navigate through date parts using the mouse wheel.
* Scenario 9: Setting `spinLoop` to false should stop looping the drop down over the min/max date value.
* Scenario 10: Setting `spinLoop` to false should not accept values from the drop-down before/over the min/max values when they are set.
* Scenario 11: Changing a date part should not affect hours, minutes, seconds, and milliseconds of the selected date.

**Rendering**

* Scenario 1: All input properties are initialized with their default values.
* Scenario 2: Should be able to change the mode at runtime.
* Scenario 3: Today's date is highlighted.
* Scenario 4: Focusing in dropdown mode selects the text in the input.
* Scenario 5: When disabled the `disabled` class is applied to the input.
* Scenario 6: When in dialog mode a modal overlay with the calendar is shown/hidden on opening/closing.
* Scenario 7: When in dropdown mode an overlay with dropdown is shown/hidden on opening/closing.
* Scenario 8: When in dropdown mode the dropdown opens below the input by default if there is enough space and above otherwise.
* Scenario 9: All ARIA attributes should be applied correctly.

**API**

* Scenario 1: The picker should update its value properly when bound with `ngModel`.
* Scenario 2: The `open()` method opens the dropdown and triggers the opening and opened events.
* Scenario 3: The `close()` method closes the dropdown and triggers closing and closed events.
* Scenario 4: The `toggle()` method toggles the calendar and triggers the opening and closing events.
* Scenario 5: The `select()` method selects a date from the calendar and fires selecting and selected events.
* Scenario 6: The `deselect()` method removes selection from the calendar.
* Scenario 7: The `clear()` method sets the value to null, emits `valueChange`, and sets the value to null.
* Scenario 8: the `selectToday()` method selects the current day from the calendar.
* Scenario 9: the `increment()` method increments a `DatePart` by one and `valueChange` is emitted.
* Scenario 10: the `decrement()` method decrements a `DatePart` by one and `valueChange` is emitted.
* Scenario 11: Entering an invalid date does not trigger selection events but triggers.
* Scenario 12: Entering an invalid date or selecting a date outside of a specified min/max range triggers `validationFailed`.
* Scenario 13: Selecting event is cancelable.
* Scenario 14: Opening and closing events are cancelable.
* Scenario 15: If set, `minValue` and `maxValue` should determine the picker's valid state.

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

The `IgxDatePickerComponent` is decorated with the following properties:

> Input ARIA

- `role` is `combobox`
- `aria-haspopup` is `dialog`
- `aria-expanded` - which shows if the calendar container is visible
- `aria-labelledby` - which relates to a specified label
- `aria-autocomplete` is `off` to prevent the browser from remembering previous inputs (when editable)
- the default toggle icon has two variants for `aria-label`:
	- in `dialog` mode it has a prompt text such as `Choose Date` if there is no selected date; selecting any date from the calendar will change that to `Change Date` as well as the currently chosen date which is in the picker's specified format
	- in `dropdown` mode it holds the `Choose Date` prompt and after selecting a date from the calendar will change to `Change Date`; it should also be excluded from the `TAB` sequence
- `aria-required` is `true` if the picker has been marked as required

> Dialog ARIA
  - role="dialog"
  - trap the focus inside the dialog (until ECS) (implement that in the overlay).

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**

### Contents
1. [Overview](#overview)
    * [1.1 Objectives](#objectives)

2. [Features](#features)
    * [2.1 Changing the label](#change-label)
    * [2.2 Changing the default icon](#change-def-icon)

3. [User Scenarios](#user-scenarios)
    * [3.1 As an end user](#as-an-end-user)
    * [3.2 As a developer](#as-a-developer)
    * [3.3 Acceptance criteria](#acceptance-criteria)

4. [Test Scenarios](#test-scenarios)
    * [4.1 Interaction Tests](#interaction-tests)
    * [4.2 API Tests](#api-tests)
    * [4.3 Rendering Tests](#rendering-tests)

5. [Functionality](#functionality)
    * [4.1 Developer Experience](#developer-experience)
    * [4.2 End User Experience](#end-user-experience)
    * [4.3 Keyboard Navigation](#keyboard-navigation)
    * [4.4 Validation](#validation)

6. [API](#api)
    * [5.1 Options](#options-api)
    * [5.2 Methods](#methods-api)
    * [5.3 Events](#events-api)

7. [ARIA support](#aria-support)

8. [Assumptions and Limitations](#assumptions-and-limitations)

## <a name='#revision-history'>Revision History</a>
|Version|User|Date|Notes
|:---|:---|:---|:---|
| | | | |

- [ ] Konstantin Dinev | Date:
- [ ] Radoslav Mirchev | Date:
- [ ] Stefan Ivanov | Date:

## <a id='objectives'>1. Objectives</a>
Provide an Angular native time picker widget, which allows the user to select time portion of the day from a dropdown/dialog, which is then reflected in the input field. Additionally, if the input field is editable, the user can type or edit time in it. The display and input formats of the component are customizable.

Here is the basic definition of an `igx-time-picker`:
```html
<igx-time-picker [(ngModel)]="time">
</igx-time-picker>
```

The default user experience includes a readonly input that holds time in the following format: `hh:mm a.`. Clicking on the input will open a dropdown holding a calendar with time portions from which an end user may select a value.

## <a id='features'>2. Features</a>

- Selecting time portion from the calendar.
- Support dropdown and dialog modes.
- Typing, pasting, dragging and dropping a time string (in a pre-defined format) into the editor with an immediate effect in the calendar.
- Support for min and max value.
- Model binding and custom validation.
- Customizable formats for the mask in and outside of edit mode.
- Keyboard navigation in the editor with specified key combinations for expanding and collapsing of the calendar (dropdown mode).
- Keyboard navigation in the calendar.
- Keyboard/mouse navigation through each time portion in the editor and the calendar.
- Customizable positioning and open/close animation of the calendar.
- Expanding/collapsing of the picker's calendar upon events.
- ARIA support

### <a id='change-label'>2.1 Setting the label</a>

```html
<igx-time-picker>
    <label igxLabel>Custom Label</label>
</igx-time-picker>
```

### <a id='change-def-icon'>2.2 Templating the default icon</a>

The `igxPrefix` and `igxSuffix` directives may be used to determine where the templated icon will be placed.

```html
<igx-time-picker #picker>
    <igx-icon igxSuffix (click)="picker.open()">
        access_time
    </igx-icon>
</igx-time-picker>
```

You can add multiple instances of the `igxPrefix` and `igxSuffix` directives which will stack one after the other. For example these could be used to provide the end user with the ability to spin a time portion with two buttons. Also, having projected icons like this will not affect the default toggle icon.

```html
<igx-time-picker #picker>
    <igx-icon (click)="picker.increment(DatePart.Minutes, 2)" igxSuffix>expand_more</igx-icon>
    <igx-icon (click)="picker.decrement(DatePart.Minutes, 2)" igxSuffix>expand_less</igx-icon>
</igx-time-picker>
```

Additionally, the `IgxPickerToggleComponent` can be used as wrapper around a projected element. This adds a default click handler to it. It should also be mentioned that this acts as an override to the default toggle icon and as such it can not be stacked.
```html
<igx-time-picker>
    <igx-picker-toggle igxPrefix>
       <igx-icon>access_time</igx-icon>
    </igx-picker-toggle>
</igx-time-picker>
```

## <a id='user-scenarios'>3. User Scenarios</a>

### <a id='as-an-end-user'>3.1 As an end user</a>
#### P0
- **Story 1**: I want to be able to select the time from a dropdown/dialog with scrollable time portions.
- **Story 2**: I want to be able to navigate each portion of the time separately i.e. hours by scrolling through or using the keyboard arrow keys in the input or in the dropdown/dialog
- **Story 3**: I want to be able to edit time in the editor (dropdown mode).
- **Story 4**: I want to be able to visually differentiate when an user interaction is allowed or not.
- **Story 5**: I want to be able to discard any changes via a CANCEL button or click outside the drop-down (identical behavior to hitting the ESC key)
- **Story 6**: I want to be informed if the time I've entered is valid and within range (if such is specified).

### <a id='as-a-developer'>3.2 As a developer</a>
#### P0
- **Story 1**: I want to be able to change component's mode.
- **Story 2**: I want to be able to set the default time format.
- **Story 3**: I want to be able to set the time format based on users' locale.
- **Story 4**: I want to have support for 12H/24H with 12-hour clock format AM/PM accordingly.
- **Story 5**: I want to be able to set whether the seconds, minutes and hour spinning will wrap around
- **Story 6**: I want to be able to set the time span by which hour and minute items will be changed
- **Story 7**: I want to be able to set a time range to limit the user selection.
- **Story 8**: I want to be able to customize the handling in case time outside possible time range is selected.
- **Story 9**: I want to be able to bind `ngModel` to the time picker.
- **Story 10**: I want to have a mechanism for canceling the closing of the date picker dropdown/dialog.
- **Story 11**: I want to be able to provide custom formatting functionality.
- **Story 12**: I want to be able to set a label in the editor.
- **Story 13**: I want to have a default template which does not require any additional configuration.
- **Story 14**: I want to be able to customize the buttons in the time picker dropdown.

### <a id='acceptance-criteria'>3.3 Acceptance criteria</a>
All user stories must be satisfied.

## <a id='test-scenarios'>4. Test Scenarios</a>

### <a id='interaction-tests'>4.1 Interaction tests</a>
* Toggle icon should open/close the dropdown and keep current selection.
* `Alt` + `ArrowDown` keys should open the dropdown; outside click closes it and the input accepts current selection.
* `Space` key opens the dropdown; `Enter` key closes it and the input accepts current selection.
* `Escape` key closes the dropdown discarding the selected time in the calendar.
* While dropdown is open clicking on input closes the calendar and accepts current selection.
* Clear button should reset the time value.
* User is able to increase and decrease each time portion in the input, depending on the current caret position, using:
    * arrows
    * mouse wheel
* User is able to increase and decrease each time portion in the dropdown, depending on the current caret position, using:
    * arrows
    * mouse wheel
* User can navigate through time portions with arrow keys.
If in dropdown mode the values in the input should change accordingly.
* Setting isSpinLoop to false should stop looping the drop down over "00:00" for the hours and "00" - "60" for the minutes.
* Setting isSpinLoop to false should not accept values from the drop down before/over the min/max values when they are set.
* Setting isSpinLoop to false should prevent scrolling with mouse/arrows the input before/over the min/max values if they are set. If they are not set it should break at "00:00" for the hours and "00" - "60" for the minutes.
* Setting invalid time should trigger a onValidationFailed event.
* Should spin over time portions with the itemsDelta value
* When setting the itemsDelta to an invalid value, it should default to `{hours: 1, minutes: 1, seconds: 1}`
* Setting the time to time after midnight should not change the date.

### <a id='api-tests'>4.2 API tests</a>
* All ControlValueAccessor interface methods are correctly implemented
* The open() method opens the dropdown and triggers opening and opened events
* The close() method closes the dropdown and triggers closing and closed events
* Increment() and decrement() methods should change date parts correctly
* Opening and closing events are cancelable

### <a id='rendering-tests'>4.3 Rendering tests</a>
* All input properties are initialized with their default values
* Should be able to change the dropdown mode at runtime.
* Selected times is highlighted
* When disabled the 'disabled' class is applied to the input
* Time portions outside the range of the min and max values will be grayed out by applying a disabled theme.
* When in dialog mode, the selected time should be displayed in dialog header
* All aria attributes should be applied correctly

## <a id='functionality'>5. Functionality</a>
- Time input or selection
    - To select time from calendar the user will have to press confirmation button (by default `OK`), the `enter` key or outside click which will then fill in the value in the editor. Pressing the `CANCEL` (by default) button or `escape` key will revert any selection made. Both will result in the dialog closed.
- Calendar
    - Each time portion navigation 
    - Selected time highlight (incl. header)
- Custom date display format
    - The `IgxTimePicker` makes use of [IgxDateTimeEditor](https://github.com/IgniteUI/igniteui-angular/wiki/DateTime-Editor-Specification) which allows passing in of display format based on Angular [DatePipe](https://angular.io/api/common/DatePipe)'s standards.
    - Custom formatting can be applied using the `inputFormat` property.
- Date Validation (min/max check) 
    - Min and max values can be set which can additionally configure the validity of the picker. Additionally, the calendar will display all time parts that are outside of the min-max range as grayed out and they will not be selectable from its UI. If a time span which is outside of the specified range is written in the editable editor, the picker will become invalid after blurring (by default).

### <a id='developer-experience'>5.1 Developer Experience</a>
By default the time picker will be in a dropdown mode with an editable input. Templating of icons and placeholders is achieved through content projection.

### <a id='end-user-experience'>5.2 End user Experience</a>
A user can select time from the calendar, be it in dropdown or dialog mode. In dialog mode the input will always be readonly and clicking anywhere on it will open the dialog. In dropdown mode a user will be able to type, copy/paste, drag/drop values in the editor. Opening of the dropdown menu is achieved through a key combination or by clicking on the toggle icon.
The user can navigate each time portion separately (depending on the current caret position) in the calendar or the input (dropdown mode only) with arrow keys or mouse wheel.

### <a id='keyboard-navigation'>5.3 Keyboard Navigation</a>
* `Space` - Opens the drop-down calendar and focuses it
* `Alt + Down Arrow` - Opens the drop-down calendar and focuses it
* `Esc` - Closes the drop-down and accepts the selected value
* `Enter` - Closes the drop-down and accepts the selected value
* For keyboard navigation inside of an editable editor please refer to [IgxDateTimeEditorDirective specification](https://github.com/IgniteUI/igniteui-angular/wiki/DateTime-Editor-Specification)

## <a id="validation">5.4 Validation</a>
Validation should work as expected in both scenarios - dropdown mode with an editable input and dialog mode with a readonly input.

## <a id='api'>6. API </a>

### <a id='options-api'>6.1 Options </a>
| Name | Type | Description |
|:-----|:----|:------------|
| cancelButtonLabel    | string  | Sets the text of the cancel button label.
| disabled | boolean | Disables or enables the picker.
| displayFormat | string | The display value of the editor. |
| id       | string  | Sets the value of the id attribute.
| inputFormat | string | The format that the editor will use to display the date/time. |
| isSpinLoop | boolean | Sets whether the time spinning will wrap around. Default is `true`.|
| itemsDelta | object | Sets the delta by which hour and minute items would be changed. |
| mode |  InteractionMode | Sets whether `IgxTimePickerComponent` is in dialog or dropdown mode. |
| okButtonLabel    | string  | Sets the text of the ok button label.
| outlet | IgxOverlayOutletDirective | ElementRef | The container used for the pop up element.
| overlaySettings | OverlaySettings | Changes the default overlay settings used by the `IgxTimePickerComponent`. |
| placeholder | string | Sets the placeholder text for an empty input.
| value | Date | The value of the time picker. |
| headerPosition  | headerPosition | Sets dialog calendar's header orientation. Default is `horizontal`.|

### <a id='methods-api'>6.2 Methods </a>
| Name | Type | Description |
|:-----|:----|:------------|
| open | void | Opens the calendar. |
| close | void | Closes the calendar. |
| toggle | void | Toggles the calendar between opened and closed state. |
| select | void	| Accepts a Date object and selects the corresponding time from the calendar.
| increment | void | Increments a given `DatePart` by a given threshold. |
| decrement | void | Decrements a given `DatePart` by a given threshold. |
| scrollHourIntoView | void | Scrolls a hour item into view.|
| scrollMinuteIntoView | void | Scrolls a minute item into view.|
| scrollSecondIntoView | void | Scrolls a second item into view.|
| scrollAmPmIntoView | void | Scrolls between AM and PM item into view |

### <a id='events-api'>6.3 Events </a>
| Name | Emitted with | Description |
|:-----|:----|:------------|
| opening | IBaseCancelableBrowserEventArgs | Fired when the calendar has started opening, cancelable. |
| opened | IBaseEventArgs | Fired after the calendar has opened. |
| closing | IBaseCancelableBrowserEventArgs | Fired when the calendar has started closing, cancelable. |
| closed | IBaseEventArgs | Fired after the calendar has closed. |
| selecting	| IBaseCancelableBrowserEventArgs	| Fired before the picker finishes a selection, cancelable.
| selected	| Date	| Fired when the selected time value has changed.

#### API Reference:
 - [`IBaseEventArgs`](https://www.infragistics.com/products/ignite-ui-angular/docs/typescript/latest/interfaces/ibaseeventargs.html)
 - [`CancelableBrowserEventArgs`](https://www.infragistics.com/products/ignite-ui-angular/docs/typescript/latest/interfaces/cancelablebrowsereventargs.html)
 - [`DatePart`](https://www.infragistics.com/products/ignite-ui-angular/docs/typescript/latest/enums/datepart.html)

## <a id='aria-support'>7. ARIA Support</a>
The `IgxTimePickerComponent` is decorated with the following properties:

- `role` is `combobox`.
- `aria-haspopup` is `dialog`.
- `aria-expanded` - indicates expanded state of the dropdown.
- `aria-labelledby` - which relates to a specified label
- `autocomplete` is `off` to prevent the browser from remembering previous inputs
- the default toggle icon has two variants for `aria-label`:
	- in `dialog` mode it has a prompt text such as `Choose Time` if there is no selected date; selecting any time portion from the calendar will change that to `Change Time` as well as the currently chosen time which is in the picker's specified format
	- in `dropdown` mode it holds the `Choose Time` prompt and after selecting time from the calendar will change to `Change Time`; it should also be excluded from the `TAB` sequence
- `aria-required` - indicates whether the picker is required.

## <a id='assumptions-and-limitations'>8. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |
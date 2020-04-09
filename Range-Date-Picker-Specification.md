Range Date Picker Specification

### Contents
1. [Overview](#overview)

    [Objectives](#objectives)

2. [User Scenarios](#user-scenarios)

    [As an end user](#as-an-end-user)
    
    [As a developer](#as-a-developer)

    [Acceptance criteria](#acceptance-criteria)

3. [Functionality](#functionality)

    [3.1. Developer Experience](#developer-experience)
    
    [3.2. End User Experience](#end-user-experience)
    
    [3.3. Keyboard Navigation](#keyboard-navigation)
    
    [3.4. API](#api)
    
    * [Options](#options-api)
    * [Methods](#methods-api)
    * [Events](#events-api)

4. [ARIA support](#aria-support)

5. [Assumptions and Limitations](#assumptions-and-limitations)


## <a id="overview">1. Overview</a>
|GitHub|Milestone|Issue#|Name
|:---|:---|:---|:---|
|igniteui-angular||#390|DateRangePicker - new component - research|

## <a id='objectives'>Objectives</a>
Provides an Angular native range date picker widget that allows a user to select a range of date values. The `IgxDateRange` has a default template that allows a user to select the start and end of a range from the calendar that appears in a dialog or dropdown menu, the input field in this case is readonly. Additionally, start and end input fields can be projected by making use of `IgxDateTimeEditorDirective` which adds editing functionality in the editors.

Here is the basic definition of an igx-date-range:
```ts
<igx-date-range [(ngModel)]="range">
</igx-date-range>
```

`DateRange` is the value that contains `startDate` and `endDate`. This configuration will produce the default behavior shown above.

Without writing any additional code, one will get the following default experience:
![Date range picker is shown in one input group](https://i.ibb.co/JBXZLsy/Default.png)


Here is how the dialog/drop-down looks like, they will contain a single confirmation button to close the dialog/drop-down, leaving the most recent range specified as selected. If the user clicks outside the dialog/drop-down, we mimic the same behavior as for clicking the button. Drop-down closing is also possible via the input calendar icon that serves to open the drop-down as well. Selecting a range should update the input group contents in real-time. Selecting the start of the range will fill in the corresponding input field, without affecting the end field. If start and end are selected, deselecting start will clear the end field as well, while deselecting end will only clear the end field. The inputs will be cleared if there is no selection in the calendar. It is also worth mentioning that the `IgxDateRange` will flip start and end dates in its input(s) to match the corresponding range in the calendar. The aforementioned behaviors apply as soon as the calendar opens.

Additionally, by default, a placeholder text will be present in the empty fields. This placeholder text will be one of two things - the specified by the user input format (if none is specified, it shows the default input format) or if the user provides a label, it uses it as a placeholder.

![](https://i.ibb.co/s6CXGJR/Horizontal.png) 

One can customize the date range picker to show as two separate inputs separated by a "to" label that is localized, additionally this label is templatable.
```html
<igx-date-range>
    <igx-date-start>
        <input igxInput igxDateTimeEditor type="text" [(ngModel)]="startDate">
    </igx-date-start>
 
    <igx-date-end>
        <input igxInput igxDateTimeEditor type="text" [(ngModel)]="endDate">
    </igx-date-end>
</igx-date-range>
``` 
![Date range picker is shown with two input groups connected via a label](https://i.ibb.co/dWjLthR/Two-inputs.png)


Validation should also work as expected for the two variants: one input and two inputs separated by a label.

![Validation when default scenario is used](https://i.ibb.co/b3F8Vkp/One-Input-Validation.png)
![Validation for two input groups connected via a label](https://i.ibb.co/NZ3p8hh/Two-Input-Validation.png)

## Features

### Change label:

```ts
<igx-date-range [mode]="'dropdown'">
    <label igxLabel>Email</label>
</igx-date-range>
```

### Change default icon

Change calendar icon, with 2 directives (igxDateRangePrefixIcon, igxDateRangeSuffixIcon). Defining either will remove the default icon:
```html
<igx-date-range #range>
    <igx-icon *igxDateRangeSuffixIcon>
        calendar_view_day
    </igx-icon>
</igx-date-range>
```

```html
<igx-date-range>
    <igx-date-start>
        <igx-icon *igxDateRangeSuffixIcon>
            calendar_view_day
        </igx-icon>
        <input igxInput igxDateTimeEditor type="text" [(ngModel)]="startDate">
    </igx-date-start>
 
    <igx-date-end>
        <input igxInput igxDateTimeEditor type="text" [(ngModel)]="endDate">
    </igx-date-end>
</igx-date-range>
```

### Additional prefixes and suffixes

#### Outside the start and end dates

You can add multiple instances of `igx-prefix` without `*igxDateRangePrefixIcon` and if you do they will stack after the default prefix. Respectively, you can add multiple instances of `igx-suffix` without `*igxDateRangeSuffixIcon` and they will stack at the end of the input field. With two input fields, they will be applied to the first input by default.
```html
<igx-date-range #range>
    <igx-prefix>
        <igx-icon>
           calendar_view_day
        </igx-icon>
    </igx-prefix>
</igx-date-range>
```

If you want prefixes/suffixes to be inside the inputs you should define them in the corresponding input groups.
```html
<igx-date-range>
    <igx-date-start>
        <igx-icon *igxDateRangeSuffixIcon></igx-icon> <!-- Remove default icon -->
        <input igxInput igxDateTimeEditor type="text" [(ngModel)]="startDate">
        <igx-suffix>
            <igx-icon *igxDateRangeSuffixIcon>
                calendar_view_day
            </igx-icon>
        </igx-suffix>
    </igx-date-start>
 
    <igx-date-end>
        <input igxInput igxDateTimeEditor type="text" [(ngModel)]="endDate">
        <igx-suffix>
            <igx-icon *igxDateRangeSuffixIcon>
                calendar_view_day
            </igx-icon>
        </igx-suffix>
    </igx-date-end>
</igx-date-range>
```
***

## <a id='user-scenarios'>2. User Scenarios</a>
The date picker widgets support the following use scenarios: 

- Highlight todays’ date 
- Allow fast navigating to the date today 
- Selecting a range between the currently selected date and today
- Indicate selected date range and have it displayed(in text/input) 
- Allow expand/collapse of the date picker calendar upon events (e.g., range selected) 
- Allow date range setting programmatically
- Multiple months displayed (default 2)
- Calendar can display leading and trailing days from the previous and the following month
- Calendar supports first day of the week customization (e.g. Sunday or Monday)
- Calendar allows navigation to other months/years
- Date display format is customizable

### <a id='as-an-end-user'>As an end user</a>
#### P0
- **Story 1**: I want to be able to visually identify what day it is today – day of the week, date of the month. 
- **Story 2**: I want to be able to visually differentiate the selected date range.
- **Story 3**: I want to be able to visually differentiate business, weekend and disabled days. 
- **Story 4**: I want to be able to navigate to upcoming and past months and years in different ways. (scroll, swipe, arrows, keyboard) 
- **Story 5**: I want to make it possible for the user to select a range of days upon click/tap on dates.
- **Story 6**: I want to be able to navigate the calendar with the keyboard.
- **Story 7**: I want to be able to edit dates in the editor (dropdown mode).
- **Story 8**: I want to be informed if the dates I've entered are valid and within range. 

### <a id='as-a-developer'>As a developer</a>
#### P0
- **Story 2**: I want to implement a shortcut for the current day.
- **Story 3**: I want be able to show and hide leading and trailing days from the previous and the following month visually identifying them as such.
- **Story 4**: I want to set the starting/first day of the week and the date format based on their locale.
- **Story 6**: I want to have a mechanism for canceling the closing of the date picker dropdown. ??????
- **Story 7**: I want to have a default template which does not require any additional configuration.
- **Story 8**: I want to be able to bind ngModel to the range date picker.
- **Story 9**: I want to be able to project `igx-suffix` without any additional setup.
- **Story 10**: I want to be able to provide my own date editors and bind them to `ngModel`.
- **Story 11**: I want to be able to choose between 1 or 2 editors for `IgxDateRange`.
- **Story 12**: I want to be able to provide custom formatting functionality.

### <a id='acceptance-criteria'>Acceptance criteria</a>
All user stories must be satisfied.

## <a id='functionality'>Functionality</a>
- Date input or selection
- Calendar 
    - Year/Month/Day navigation 
    - Today’s Date Highlight
    - leading/trailing month days (configurable) 
    - First day of the week configuration support 
- Custom date display format 
    - `IgxDateRange` makes use of [IgxDateTimeEditor](https://github.com/IgniteUI/igniteui-angular/wiki/DateTime-Editor-Specification) which allows passing in of display format based on Angular [DatePipe](https://angular.io/api/common/DatePipe)'s standards. 
    - Custom formatting logic using the `formatter` input can also be applied.
- Custom date input format
    - Valid masks for the day part are: d and dd, for the month part - M and MM and for the year part - y, yy and yyyy.
-  Date Validation (min/max check) – min and max day are settable. Days before the min and after he max value could not be selected in the calendar. If manually inputted, the value is reverted to the set min/max. 
- When `Today` button is clicked, if there is no selection, `igx-date-range` will add today's date to the input, start input if two inputs are enabled.
- When `Today` button is clicked, if there is selection, `igx-date-range` will do a range selection until it reaches today.
- `Today` button will update the start input (with two inputs enabled) if there is no selected start date.
- `Today` button will update the end input (with two inputs enabled) if there is a selected start date.
- If there's an already selected date range, `igx-date-range` will clear the previous selection and let the new date be in the start input (with two inputs enabled).
- `Today` button will update the mask of its single input by setting its value to be `START_VALUE - <empty>` if there is no selected start date.
- `Today` button will update the mask of its single input by setting its value to be `START_VALUE - END_VALUE` if there is a selected start date.
- If there's an already selected date range, `igx-date-range` sill clear the previous selection and let the new date be in the first part of its single input - `NEW_START_VALUE - <empty>`.

### <a id='developer-experience'>3.1 Developer Experience</a>
The range date picker's inputs will be readonly and changing the selected range will be possible only via the calendar.

### <a id='end-user-experience'>3.2 End user Experience</a>
The user can select a date range from the calendar after opening the dropdown/dialog by clicking anywhere on either of the inputs.

### <a id='keyboard-navigation'>3.3 Keyboard Navigation</a>

* `Alt + Down Arrow` - Open the drop-down calendar and focus the calendar
* `Alt + Up Arrow` - Close the drop-down and focus the input field
* `Esc` - Close the drop-down and focus the input field

### <a id='api'>3.4 API</a>

## <a id='api'>4. API </a>

### <a id='options-api'>4.1 Options </a>
| Name | Type | Description |
|:-----|:----|:------------|
| mode |  InteractionMode | |
| value | DateRange | The value of the range editor. |
| displayFormat | string | The display value of the editor. |
| inputFormat | string | The format that the editor will use to display the date/time. |
| formatter | (val: DateRange) => string| |
| monthsViewNumber | number | |
| hideOutsideDays | boolean| |
| weekStart| number| |
| locale | string | Locale settings used in displayFormat | 
| todayButtonText | string | |
| doneButtonText | string | |
| overlaySettings | OverlaySettings | |


### <a id='methods-api'>4.2 Methods </a>
| Name | Type | Description |
|:-----|:----|:------------|
| selectRange(DateRange) | void | Accepts `DateRange` object and select that range |
| selectRange(StartDate, DaysFromNow) | void | Accepts `StartDate` and the count for the next  object and select that range |
| open | void | Opens the calendar |
| close | void | Closes the calendar |
| toggle | void | Toggles the calendar |


### <a id='events-api'>4.3 Events </a>
| Name | Type | Description |
|:-----|:----|:------------|
| rangeSelected| EventEmitter<DateRange>| Fired шхен range has changed. |
| onOpened | EventEmitter<IBaseEventArgs> | |
| onClosed | EventEmitter<IBaseEventArgs> | |

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='samples'>6. Samples</a>

https://www.infragistics.com/products/ignite-ui-angular/angular/components/date_picker.html
https://ibb.co/1K877VX


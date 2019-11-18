Range Date Picker Specification

### Contents
[Revision History](#revision-history)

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

6. [References](#references)
    
## <a name='#revision-history'>Revision History</a>
|Version|User|Date|Notes
|:---|:---|:---|:---|
|0.1|Stefan Ivanov|30.10.2019|initial draft|

- [ ] Radoslav Mirchev | Date: 
- [ ] Konstantin Dinev | Date:

## <a id="overview">1. Overview</a>
|GitHub|Milestone|Issue#|Name
|:---|:---|:---|:---|
|igniteui-angular||#390|DatePicker - new component - research|

## <a id='objectives'>Objectives</a>
Provide an Angular native range date picker widget that extends the igx-datePicker and lets users input or select a range of date values. The display format could be customized but the date values are always in UTC ISO 8601 format.

The user may only select the start and end of the date range from the calendar that appears in a dropdown below the input field.

## <a id='user-scenarios'>2. User Scenarios</a>
The date picker widgets supports the following use scenarios: 

- Highlight todays’ date 
- Allow fast navigating to the date today 
- Indicate selected date range and have it displayed(in text/input) 
- Allow expand/collapse of the date picker calendar upon events (e.g., date pick) 
- Allow date range setting programmatically
- Multiple months displayed 
- Vertical display 
- Calendar can display leading and trailing days from the previous and the following month
- Calendar supports first day of the week customization (e.g. Sunday or Monday)
- Calendar allows navigation to other months/years  
- Date display format is customizable
- Input Field integration 
- Allow Hide/Show input label.
- Allow customization of input label.

### <a id='as-an-end-user'>As an end user</a>
- **Story 1**: I want to be able to visually identify what day it is today – day of the week, date of the month. 
- **Story 2**: I want to be able to visually differentiate the selected date range.
- **Story 3**: I want to be able to visually differentiate business, weekend and disabled days. 
- **Story 4**: I want to be able to navigate to upcoming and past months and years in different ways.(scroll, swipe, arrows, keyboard) 
- **Story 5**: I want to make possible for the user to select a range of days upon click/tap on dates.
- **Story 6**: I want to be able to navigate the calendar with the keyboard.
- **Story 7**: I want to be able to close the date picker dropdown by discarding my current state upon clicking on the CLOSE button or outside of the drop-down (behavior is identical to hitting the ESC key).

### <a id='as-a-developer'>As a developer</a>
- **Story 1**: I want to be able to implement a range date picker in my application. 
- **Story 2**: I want to implement a shortcut for the current day.  
- **Story 3**: I want be able to show and hide leading and trailing days from the previous and the following month visually identifying them as such. 
- **Story 4**: I want to set the starting/first day of the week and the date format based on their locale.
- **Story 5**: I want to have a min width for the dropdown so that is doesn't get squeezed and distorted if the input is too narrow.
- **Story 6**: I want to be able to customize the buttons in the date picker drop-down e.g. remove the CLOSE button or add a third one.
- **Story 7**: I want to have a mechanism for canceling the closing of the date picker dropdown.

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
    - List of date pattern is used: 
    - **Y**: year field without century and without leading zero Sample display value: **9** for 2009-06-21 
    - **YY**: year field without century and with leading zero Sample display value: **09** for 2009-06-21 
    - **YYYY**: year field with leading zeros Sample display value: **2009** for 2009-06-21 
    - **M**: month field as digit without leading zero Sample display value: **7** for 2009-07-21 
    - **MM**: month field as digit with leading zero Sample display value: **07** for 2009-07-21 
    - **MMM**: month field as short month name (up to 4 letters) Sample display value: **Aug** for 2017-08-21 

    - |Short month name|Full month name|
      |:---|:---|
      |Jan|January|
      |Feb |February |
      |Mar |March |
      |Apr |April |
      |May |May |
      |Jun |June |
      |Jul |July |
      |Aug |August |
      |Sept |September |
      |Oct |October |
      |Nov |November |
      |Dec |December |
    
    - **MMMM**: month field as long month name Sample display value: **August** for 2017-08-21 
    - **D**: day of month field without leading zero Sample display value: **5** for 2017-08-05 
    - **DD**: day of month field with leading zero Sample display value: **05** for 2017-08-05 
    - **DDD**: day of the week as short name Sample display value: **Thu** for 2017-06-22 

    - |Short weekday name |Full weekday name|
      |:---|:---|
      |Mon |Monday |
      |Tue |Tuesday |
      |Wed |Wednesday |
      |Thu |Thursday |
      |Fri |Friday |
      |Sat |Saturday |
      |Sun |Sunday |

     -  **DDDD**: day of the week as long name Sample display value: **Friday** for 2017-06-23 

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
The range date picker will only be readonly and changing the selected range will be possible only via the dropdown.

### <a id='end-user-experience'>3.2 End user Experience</a>
The user can select a date range from calendar after opening the dropdown by clicking anywhere on the input.

### <a id='keyboard-navigation'>3.3 Keyboard Navigation</a>

* `Alt + Down Arrow` - Open the drop-down calendar and focus the calendar
* `Alt + Up Arrow` - Close the drop-down and focus the input field
* `Esc` - Close the drop-down and focus the input field

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>6. References</a>
 - [Angular Material Datepicker](https://material.angular.io/components/datepicker/overview)
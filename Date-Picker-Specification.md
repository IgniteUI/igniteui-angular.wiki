Date Picker Specification

### Contents
[Revision History](#revision-history)

1. [Overview](#overview)
    [Objectives](#objectives)

2. [User Scenarios](#user-scenarios)\
    [2.1. As an end user](#as-an-end-user)    
    [2.2. As a developer](#as-a-developer)  
    [2.3. Acceptance criteria](#acceptance-criteria)

3. [Functionality](#functionality)\
    [3.1. Developer Experience](#developer-experience)   
    [3.2. End User Experience](#end-user-experience)   
    [3.3. Keyboard Navigation](#keyboard-navigation)   
    [3.4. API](#api)   
    >[a. Options](#options-api)\
    >[b. Methods](#methods-api)\
    >[c. Events](#events-api)

4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)
    
## <a name='#revision-history'>Revision History</a>
|Version|User|Date|Notes
|:---|:---|:---|:---|
|0.1|St.Dimitrov|23.06.2017|initial draft|
|0.1|St.Bozalieva|23.06.2017||
|0.2|Svetla Boykova|13.11.2018|editing and dropdown support|
|0.2|Stefan Ivanov|22.11.2018||
|0.3|Stefan Ivanov|07.05.2019|adding dropdown buttons|
|0.4|Ivaylo Ganchev|09.12.2019|adding input focus details|

- [x] Borislav Kulov | Date: 07.05.2019
- [ ] Konstantin Dinev | Date:

## <a id="overview">1. Overview</a>
|GitHub|Milestone|Issue#|Name
|:---|:---|:---|:---|
|igniteui-angular||#390|DatePicker - new component - research|

## <a id='objectives'>Objectives</a>
Provide an Angular native date picker widget that extends the igx-calendar and lets users input or select a date value. The display format could be customized but the date value is always in UTC ISO 8601 format.

If the input field is editable, the user can type date or select one from the calendar that appears in a dropdown below the input field.

## <a id='user-scenarios'>2. User Scenarios</a>
The date picker widgets supports the following use scenarios: 

- Highlight todays’ date 
- Allow fast navigating to the date today 
- Indicate selected date and have it displayed(in text/input) 
- Allow expand/collapse of the date picker calendar upon events (e.g., date pick) 
- Allow date setting programmatically 
- Allow only single date selection 
- Multiple months displayed 
- Vertical display 
- Calendar could displays leading and trailing days from the previous and the following month
- Calendar supports first day of the week customization (e.g. Sunday or Monday) 
- Calendar shows in header the selected day (only for single selection)  
- Calendar allows navigation to other months/years  
- Date display format is customizable 
- Display date is spin-able by a delta of 1. Upon selection of a day, month or year keys UP/DOWN and PageUP/PageDown allow incrementing/decrementing the selected date element 
- Input Field integration 
- Allow Hide/Show input label.
- Allow customization of input label.

**View shown as a drop down from a date picker input**
![](https://i.ibb.co/kX0K8L4/15th.png)

**Views with header for placing in the page content**
![](https://image.ibb.co/geC2aV/Horizontal.png)
![](https://image.ibb.co/dpfYhA/Vertical.png)

### <a id='as-an-end-user'>As an end user</a>
- **Story 1**: I want to be able to visually identify what day it is today – day of the week, date of the month. 
- **Story 2**: I want to be able to visually differentiate the current day.
- **Story 3**: I want to be able to visually differentiate business, weekend and disabled days. 
- **Story 4**: I want to be able to navigate to upcoming and past months and years in different ways.(scroll, swipe, arrows, keyboard) 
- **Story 5**: I want to make possible for the user to select a single, multiple days or range of days upon click/tap on dates. Editable date picker allows only for a single date selection and if the use case requires range selection, two editable date pickers should be used.
- **Story 6**: I want to edit date in a text input when the date picker is editable.
- **Story 7**: I want to clear the entered value in the input using clear button when the date picker is editable. 
- **Story 8**: I want to either type in a date inside the input or select it from the dropdown when the date picker is editable
- **Story 9**: I want to be able to navigate the calendar with the keyboard

![](https://i.ibb.co/kX0K8L4/15th.png)
![](https://i.ibb.co/QHcB1Q2/22nd.png)
![](https://i.ibb.co/xmv7Wpr/23rd.png)

- **Story 10**: I want to be able to iterate the date portion inside the input with the up (increase) and down (decrease) arrow keys.

![](https://i.ibb.co/GcQMHcQ/Iterating-Dates.png)

- **Story 11**: I want to be able to close the date picker dropdown by discarding my current state upon clicking on the CLOSE button or outside of the drop-down (behavior is identical to hitting the ESC key).

![](https://i.ibb.co/kX0K8L4/15th.png)

- **Story 12**: I want to be able to select the current date upon clicking on the TODAY button, which will also close the drop-down.

![](https://i.ibb.co/kX0K8L4/15th.png)

### <a id='as-a-developer'>As a developer</a>
- **Story 1**: I want to be able to implement a date picker in my application. 
- **Story 2**: I want to specify whether the date picker is editable and shows a dropdown or read-only that prompts a modal dialog.
- **Story 3**: I want to implement a shortcut for the current day.  
- **Story 4**: I want be able to show and hide leading and trailing days from the previous and the following month visually identifying them as such. 
- **Story 5**: I want to set the starting/first day of the week and the date format based on their locale.
- **Story 6**: I want to have a min width for the dropdown when the date picker is editable so that is doesn't get squeezed and distorted if the input is too narrow
- **Story 7**: I want to be able to customize the buttons in the date picker drop-down e.g. remove the CLOSE button or add a third one
- **Story 8**: I want to have a mechanism for canceling the closing of the date picker dropdown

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

### <a id='developer-experience'>3.1 Developer Experience</a>
The develop will be able to specify if the date picker is editable or readonly.

### <a id='end-user-experience'>3.2 End user Experience</a>
If the date picker is editable, when the user clicks on the input - he will be able to type date. He can select a date from calendar if he clicks on the calendar icon on the right. He can also delete the text input value using clear button.

On user interaction with the calendar, the input should always be focused (with modal dialog or dropdown), except in case of dropdown with outside click, when the component shouldn't do anything. This will allow to click on another focusable element.

### <a id='keyboard-navigation'>3.3 Keyboard Navigation</a>

* `Alt + Down Arrow` - Open the drop-down calendar and focus the calendar
* `Alt + Up Arrow` - Close the drop-down and focus the input field
* `Esc` - Close the drop-down and focus the input field
* `Down Arrow` - In edit mode pressing down arrow should decrement the current part of the edited date but only if that part is numeric
* `Up Arrow` - In edit mode pressing up arrow should increment the current part of the edited date but only if that part is numeric

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>6. References</a>
 - [Angular Material Datepicker](https://material.angular.io/components/datepicker/overview)
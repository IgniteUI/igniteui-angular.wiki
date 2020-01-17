Date Editor Specification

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

## Revision History

| Version | User             | Date           | Notes                                     |
|--------:|------------------|----------------|-------------------------------------------|
| 0.1     | Nikolay Alipiev  | January 14, 2020 | Initial Draft + Keyboard section |
| 0.2     | Nikolay Alipiev  | January 16, 2020 | Min and Max values |
| 0.3     | Nikolay Alipiev  | January 17, 2020 | Validation required |
| 0.4     | Nikolay Alipiev  | January 17, 2020 | Validation - preventing invalid input |


## <a id="overview">1. Overview</a>
|GitHub|Milestone|Issue#|Name
|:---|:---|:---|:---|
|igniteui-angular||[#6271](https://github.com/IgniteUI/igniteui-angular/issues/6271)|Separate date and time editing functionalities from igxDatePicker and igxTimePicker into a new directive|

## <a id='objectives'>Objectives</a>


## <a id='user-scenarios'>2. User Scenarios</a>
The date editor directive supports the following user scenarios: 


### <a id='as-an-end-user'>As an end user</a>
- **Story 1**: 

### <a id='as-a-developer'>As a developer</a>
- **Story 1**: 

### <a id='acceptance-criteria'>Acceptance criteria</a>
All user stories must be satisfied.

## <a id='functionality'>Functionality</a>
- Date input or selection 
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

- Date Validation - prevent invalid input [issue](https://github.com/IgniteUI/igniteui-angular/issues/5657)

-  Date Validation (min/max check) – min and max day are settable. If manually inputted, the value is reverted to the set min/max. There is already an [issue](https://github.com/IgniteUI/igniteui-angular/issues/6286) about that.

- Date Validation (required) - [issue](https://github.com/IgniteUI/igniteui-angular/issues/6471)


### <a id='developer-experience'>3.1 Developer Experience</a>


### <a id='end-user-experience'>3.2 End user Experience</a>


### <a id='keyboard-navigation'>3.3 Keyboard Navigation</a>

* Navigation through different date editor sections should happen using the Arrow Left/Right keys, similar to the HTML [input type date](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/date) functionality.

| Key combination | Effect |
|--|--|
| Left Arrow | Move one character to the left |
| Right Arrow | Move one character to the left |
| CTRL/COMMAND + Left Arrow | Move to the beginning |
| CTRL/COMMAND + Right Arrow | Move to the end |
| ALT/OPTION + Left Arrow | Move to the beginning of the date/time section to the left of the current one |
| ALT/OPTION + Right Arrow | Move to the beginning of the date/time section to the right of the current one |
| Down Arrow | Pressing down arrow on a date/time section should decrement that part of the edited date |
| Up Arrow | Pressing up arrow on a date/time section should increment that part of the edited date |

 Note that in the igxMask directive similar navigation can happen using the CTRL + Arrow Left/Right keys and ALT + Arrow Left/Right keys ([demo](https://www.infragistics.com/products/ignite-ui-angular/angular/components/mask.html)).

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

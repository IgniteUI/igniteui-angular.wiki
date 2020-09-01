# ￼Month Picker Specification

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
|0.1|Stefan Ivanov|17.01.2019||
|0.2|Zdravko Kolev|01.09.2020|onSelection update|

## <a id="overview">1. Overview</a>
|GitHub|Milestone|Issue#|Name
|:---|:---|:---|:---|
|igniteui-angular||[#3126](https://github.com/IgniteUI/igniteui-angular/issues/3126)|MonthPicker - new component - feature request|

## <a id='objectives'>Objectives</a>
Provide an Angular native month and year picker showing similar interface to the igx-calendar but just for the month and year, which lets users select a month/year value. The display format could be customized but the date value is always in local time format.

## <a id='user-scenarios'>2. User Scenarios</a>
The month picker supports the following use scenarios: 

- Indicate selected month and year
- Allow selection for month/year to be set programmatically 
- Allow only single selection 
- Allows navigation to years  
- Display format is customizable 
- Year is spin-able in year view with the keys UP/DOWN and PageUP/PageDown allow incrementing/decrementing
- Year is spin-able in month view when the year is in focus with the keys LEFT/RIGHT and PageUP/PageDown allow incrementing/decrementing

![](https://i.ibb.co/njCcHJ0/Month.png)
![](https://i.ibb.co/bRm9H25/Year.png)

### <a id='as-an-end-user'>As an end user</a> 
- **Story 1**: I want to be able to select a month and a year 
- **Story 2**: I want to be able to navigate to the upcoming and past months and years in different ways (scroll, swipe, arrows, keyboard) 
- **Story 3**: I want to be able to navigate the calendar with the keyboard


### <a id='as-a-developer'>As a developer</a>
- **Story 1**: I want to be able to implement a month picker in my application. 
- **Story 2**: I want to be able to set the month/year date format. 


### <a id='acceptance-criteria'>Acceptance criteria</a>
All user stories must be satisfied.

## <a id='functionality'>Functionality</a>
- Calendar 
    - Year/Month navigation 

- Custom date display format 
    - List of date pattern is used: 
    - **Y**: year field without century and without leading zero Sample display value: **9** for 2009-06-** 
    - **YY**: year field without century and with leading zero Sample display value: **09** for 2009-06-**
    - **YYYY**: year field with leading zeros Sample display value: **2009** for 2009-06-**
    - **M**: month field as digit without leading zero Sample display value: **7** for 2009-07-**
    - **MM**: month field as digit with leading zero Sample display value: **07** for 2009-07-**
    - **MMM**: month field as short month name (up to 4 letters) Sample display value: **Aug** for 2017-08-** 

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
    
    - **MMMM**: month field as long month name Sample display value: **August** for 2017-08-** 

### <a id='developer-experience'>3.1 Developer Experience</a>
The developer should be able to attach the month picker to a trigger such as an input or an icon.

### <a id='end-user-experience'>3.2 End user Experience</a>
The user should be able to select month and year from the calendar interface that we provide.

### <a id='keyboard-navigation'>3.3 Keyboard Navigation</a>

Replicate the interactions from the [Date Picker](https://github.com/IgniteUI/igniteui-angular/wiki/igx-datePicker-Specification) calendar interface for the year header and month/year navigation.

Right/Left arrows can be used for keyboard navigation through the **months**. In order to navigate through the **years** use `PageUp` and `PageDown` keys.

### <a id='api'>3.4 API</a>
#### <a id='events-api'>Events <a/>
`OnSelection` - Emits an event when a date is selected from the month view. The event **will NOT** be emitted on
- Year change through mouse click interaction (by using the navigation buttons)
- Year change through *dacade view* interaction
- Year change with **PageUp** и **PageDn** keys

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>6. References</a>
 - [Angular Material Datepicker](https://material.angular.io/components/datepicker/overview)
 - [Ignite UI for Angular Calendar](https://www.infragistics.com/products/ignite-ui-angular/angular/components/calendar.html)
 - [Calendar Views Specification](https://github.com/IgniteUI/igniteui-angular/wiki/Calendar-Views-Specification)
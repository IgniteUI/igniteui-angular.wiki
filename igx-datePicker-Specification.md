# ￼igx-datePicker Specification

### Contents
[Revision History](#revision-history)

1. [Overview](#overview)

    [Objectives](#objectives)

2. [User Stories](#user-stories)

    [Acceptance criteria](#acceptance-criteria)

3. [Functionality](#functionality)

    [3.1. Developer Experience](#developer-experience)
    
    [3.2. End User Experience](#end-user-experience)
    
    [3.3. Navigation](#navigation)
    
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
|0.1|St.Dimitrov|23.06.2017|initial draft|
||St.Bozalieva|23.06.2017||

## <a id="overview">1. Overview</a>
|GitHub|Milestone|Issue#|Name
|:---|:---|:---|:---|
|igniteui-angular||#390|DatePicker - new component - research|

<a id='objectives'>Objectives</a>
Provide an Angular native JS blocks date picker widget that extends the igx-calendar and lets users input or select a date value. The display format could be customized but the date value is always in UTC ISO 8601 format.
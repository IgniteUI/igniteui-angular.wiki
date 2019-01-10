# Excel Style Filtering Specification 

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
4. [Functionality](#functionality)
    1. [End User Exprience](#end-user-experience)
    2. [Developer Exprience](#developer-experience)
    3. [Globalization/Localization](#globalization)
    4. [User Interface](#user-interface)
    5. [Navigation](#navigation)
    6. [API](#api)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [Test Scenarios](#test-scenarios)
8. [References](#references)

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Danail Marinovv | Jan 10, 2019      | Initial draft           |



## <a name='overview'>2. Overview</a>
The Excel Style Filtering allow users to execute filtering based on the experience of the Excel style filtering plus some general improvements. The Excel style filtering reads and modifies the collection of igxGrid filtering conditions, and reacts to changes in the filtering conditions. Each filter reacts when filtering condition/s has been set externally for its corresponding column. The Excel style filtering exposes to the end user a subset of filtering operations that can be applied to the whole grid following the experience that Excel user got used to. The greatest advantage of ESF is that it its UX and UI elements are familiar to all active Excel users.


## <a name='user-stories'>3. User Stories</a>
> As an end user I want to filter the data (simple filter - contains).
> As an end user I want to filter data on one or more data containers.
> As an end user I want to choose the filtering condition.
> As an end user I want to put multiple filtering conditions in a single column.
> As an end user I want to have overall experience very similar to Excel filtering.
> As an end user I want to be able to perform filtering by using one of the unique values in the column (similar to ESF).
> As an end user I want to be able to drag the modal window containing the ESF UI components.
> As an end user I want to be able to search in all unique values within a column.
> As an end user I want to be able to perform ascending and descending sorting on column for filtered and unfiltered values.


## **As a developer...**

### 1. I should be able to apply ...


## **As an end user**

### 1. I want to be able to 


### Acceptance criteria 


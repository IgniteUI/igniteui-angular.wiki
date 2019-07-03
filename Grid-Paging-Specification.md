# Grid Paging Specification

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
4. [Functionality](#functionality)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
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
| 0.1       | Danail Marinov  | July 3, 2019      | Initial draft           |


- [ ] Stefan Ivanov | Date:
- [ ] Simeon Simeonoff | Date:
- [ ] Konstantin Dinev | Date:


## <a name='overview'>2. Overview</a>
The Grid Paging Component is used to:
- inform the user on which Grid page he is currently on
- allow navigation to the previous/next and first/last pages of the Grid content
- to inform the user how many records are being displayed per page and to let him select number of records to be displayed per page


## <a name='user-stories'>3. User Stories</a>

* As an end user:
- I want to see how many records are currently being displayed per page
- I want to be able to select the number of records displayed per page
- I want to see on which Grid page I am currently on
- I want to know what is the total number of pages according to the number of records displayed
- I want to be able to navigate to the first/last Grid page through a button icon
- I want to be able to navigate to the next/previous Grid page through a button icon

* As a developer:
- I want to be able to set the number of records shown per page
- I want to be able to set Grid Paging display density 
- I want to be able to enable/disable Pager buttons and Dropdown
- I want to be able to apply theme on the Paging according to the Grid theme


## <a name='Functionality'>4. Functionality</a>
The Grid Paging is attached to the Grid bottom and 


### 4.2 Display density for Comfortable, Cozy and Compact.
**Zeplin file:**
zpl://project?pid=5ce53acf5f66941e1fafe414
https://zpl.io/V0LY9Xm

Comfortable

<a href="https://ibb.co/fXHgG2n"><img src="https://i.ibb.co/fXHgG2n/Comfortable.png" alt="Comfortable" border="0"></a>  


Cozy

<a href="https://ibb.co/tYD8j98"><img src="https://i.ibb.co/tYD8j98/Cozy.png" alt="Cozy" border="0"></a>


Compact

<a href="https://ibb.co/88DqgVc"><img src="https://i.ibb.co/88DqgVc/Compact.png" alt="Compact" border="0"></a>




### 4.3 No results found when searching in the ESF list:

<a href="https://ibb.co/mDNb2M5"><img src="https://i.ibb.co/mDNb2M5/No-results.png" alt="No-results" border="0"></a>


### Acceptance criteria 

## <a name='aria-support'>5. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='test-scenarios'>7. Test Scenarios</a>
### Automation
* Clicking 'Ascending' - sorts the grid properly, clicking 'Descending' - sorts the grid correctly and deselects 'Descending' button.
* After opening filter dialog on a sorted column, the correct button should be toggled.
* Clicking 'Move left/right' should correctly move the column.
* Clicking 'Pin/Unpin' column should correctly pin/unpin the column.
* Clicking 'Hide column' should hide the column.
* After entering value in first input, the grid shouldn't be filtered, 'And' operator should be selected and clear button should become inactive.
* If two values with And operator are entered, there shouldn’t be a selection in the list.
* If two values with Or operator are entered and one of them has operator different from ‘equals’, there shouldn’t be a selection in the list.
* If two values with Or operator are entered and they are in the list below, they should be selected.
* Changing And/Or operator should reflect in the selection of the list.
* Changing operator should reflect in the selection of the list.
* If three or more values are selected and we enter a new one in the input, the selection should be cleared and the grid should be filtered.
* Deselecting all values and then selecting two should populate the inputs.
* Selecting ‘all filters’ item should clear the filter.
* When dialog is closed and the filter has been changed the filter icon should be updated.
* Selecting 'Contains', 'Does not contain', etc, from the menu should open another filter dialog and populates the correct operator.

### Manual
* Applying filter through API should correctly update filter dialog.
* Clearing filter through API clears UI too.



## <a name='references'>8. References</a>
> [Filtering Row](https://github.com/IgniteUI/igniteui-angular/wiki/Filtering-Row)

> [Per-column Filtering](https://github.com/IgniteUI/igniteui-angular/wiki/Filtering-per-column)
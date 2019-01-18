# Excel Style Filtering Specification 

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
| 0.1       | Danail Marinovv | Jan 10, 2019      | Initial draft           |
| 0.2       | Danail Marinovv | Jan 18, 2019      | Update           |


## <a name='overview'>2. Overview</a>
The Excel Style Filtering allow users to execute filtering based on the experience of the Excel style filtering plus some general UX improvements. The Excel style filtering reads and modifies the collection of igxGrid filtering conditions, and reacts to changes in the filtering conditions. Each filter reacts when filtering condition/s has been set externally for its corresponding column. The Excel style filtering exposes to the end user a subset of filtering operations that can be applied to the whole grid following the experience that Excel user got used to.


## <a name='user-stories'>3. User Stories</a>
* As an end user I want to filter the data (simple filter - contains).
* As an end user I want to filter data on one or more data containers.
* As an end user I want to choose the filtering condition.
* As an end user I want to put multiple filtering conditions in a single column.
* As an end user I want to have overall experience very similar to Excel filtering.
* As an end user I want to be able to perform filtering by using one of the unique values in the column (similar to Excel Filtering).
* As an end user I want to be able to drag the modal window containing the ESF UI components.
* As an end user I want to be able to search in all unique values within a column.
* As an end user I want to be able to perform ascending and descending sorting on a column for filtered and unfiltered values.

## <a name='Functionality'>4. Functionality</a>

### 4.1 End user experience
4.1.1 Initially, there are no filters applied on the grid columns. As it is shown on the design example below, there are several types of columns(not all combinations are covered in the example): filterable and sortable, not filterable and not sortable and just sortable. 

<a href="https://ibb.co/9gKMgLj"><img src="https://i.ibb.co/9gKMgLj/1.jpg" alt="1" border="0"></a>


4.1.2 The Excel style filtering is opened by selecting the filter action icon which trigger dialog window. There is indication on the header cell showing that filtering is applied on it plus the name of the column on the header of the dialog. In the dialog window are placed UI controls for:
- sorting with predefined Ascending sorting
- pinning column 
- hiding column
- option for adding custom filter base on the type of column (numeric, text etc)
- inactive search bar plus list of all column values for quick filtering (by selecting them)
- Close and Clear all (disabled until adding filter) buttons

Initially, the dialog window is sticked to the column filtering was applied on. The dialog window is draggable along the grid area. The "drag" icon indicates that the dialog window is draggable but it is not an action icon because dragging can be performed at on-click everywhere on the modal header. Sorting action in the header is also accessible despite that dialog box is opened.

<a href="https://ibb.co/s3HVpf4"><img src="https://i.ibb.co/s3HVpf4/Add-filter.png" alt="Add-filter" border="0"></a>


4.1.3 Selection of adding custom filter opens another dialog window where the user can custom filters. The first filter condition is predefined based on the previous user's selection (similar to Excel UX) and the focus is put on the value input. Filters can be fully edited and removed, as well as new filter input can be added. The predefined value of the And/Or selector depends on the type of condition selected in the previous step.

<a href="https://ibb.co/hm1gLJX"><img src="https://i.ibb.co/hm1gLJX/3-Define-first-filter.png" alt="3-Define-first-filter" border="0"></a>


---




If, I as an end user, want to change the predefined condition, I can do it by manual selection of the condition inside the input or I can press Shift+tab to put focus on the condition selector and then trigger the dropdown with Enter.

<a href="https://ibb.co/cwMKnZQ"><img src="https://i.ibb.co/cwMKnZQ/2-2.png" alt="2-2" border="0"></a>

As an end user, instead of typing value, I can also select from list with the column unique values or choose "Select all".

<a href="https://ibb.co/W2X9GM7"><img src="https://i.ibb.co/W2X9GM7/3-1.png" alt="3-1" border="0"></a>



4.1.3 After typing at least one symbol, the And/Or selector, the second input and the Clear filters button go from disabled to inactive. Plus that, all the grid data is filtered live according to the typed value. The predefined value of the And/Or selector is And.

<a href="https://ibb.co/FDfJPw8"><img src="https://i.ibb.co/FDfJPw8/3.jpg" alt="3" border="0"></a>



4.1.4 I, as an end user, can move to And/Or selector, after I complete my input value in the first input. 

<a href="https://ibb.co/z4yP2H6"><img src="https://i.ibb.co/z4yP2H6/4.jpg" alt="4" border="0"></a>


4.1.5 I, as an end user, can fill in the second input as well as to define its condition.

<a href="https://ibb.co/zFWvvqF"><img src="https://i.ibb.co/zFWvvqF/5.jpg" alt="5" border="0"></a>

If I, as an end user, select more than two values from the list, the second input and the And/Or selector go to disabled, because in ESF more than two filter conditions cannot be displayed, but still the filters are applied on the grid data. 

<a href="https://ibb.co/LrLPVfx"><img src="https://i.ibb.co/LrLPVfx/3-2.png" alt="3-2" border="0"></a>


4.1.6 When the modal is being closed, a notification appears indicating that there are filters applied and their total number. The grid data stays filtered.

<a href="https://ibb.co/LxjJMdw"><img src="https://i.ibb.co/LxjJMdw/6.jpg" alt="6" border="0"></a>


4.1.7 The list of unique values may include also "Blank cells"

<a href="https://ibb.co/jGnQdkN"><img src="https://i.ibb.co/jGnQdkN/2-2.jpg" alt="2-2" border="0"></a>


4.1.8 Complex filtering through the API that cannot be displayed with the existing UI components

<a href="https://ibb.co/s5hPdvh"><img src="https://i.ibb.co/s5hPdvh/complex-filters.png" alt="complex-filters" border="0"></a>

If I, as a developer, apply complex filters through the API and they cannot be displayed with the existing UI, I can see an info message. All the UI components are removed from the modal window except for the Close and Clear all buttons which remain active. Despite that complex filters are not displayed, the grid data is filtered according to the applied filters.


### Acceptance criteria 

## <a name='aria-support'>5. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='test-scenarios'>7. Test Scenarios</a>
### Automation
* After entering value in first input, the grid should be filtered, 'And' operator should be selected and if the value is in the list below, it should be selected.
* If two values with And operator are entered, there shouldn’t be a selection in the list.
* If two values with Or operator are entered and one of them has operator different from ‘equals’, there shouldn’t be a selection in the list.
* If two values with Or operator are entered and they are in the list below, they should be selected.
* Changing And/Or operator should reflect in the selection of the list.
* Changing operator should reflect in the selection of the list.
* After selecting a third value in the list, the inputs should be cleared.
* If three or more values are selected and we enter a new one in the input, the selection should be cleared and the grid should be filtered.
* Deselecting all values and then selecting two should populate the inputs.
* Selecting ‘all filters’ item should clear the filter.
* When dialog is closed and the filter has been changed the filter icon should be updated.

### Manual
* Applying filter through API should correctly update filter dialog.
* Clearing filter through API clears UI too.



## <a name='references'>8. References</a>
> [Filtering Row](https://github.com/IgniteUI/igniteui-angular/wiki/Filtering-Row)

> [Per-column Filtering](https://github.com/IgniteUI/igniteui-angular/wiki/Filtering-per-column)
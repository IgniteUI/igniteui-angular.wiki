# Slider Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
4. [Functionality](#functionality)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
    3. [Globalization/Localization](#globalization)
    4. [User Interface](#user-interface)
    5. [Navigation](#navigation)
    6. [API](#api)

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Danail Marinov  | Apr 17, 2019      | Initial draft           |



## <a name='overview'>2. Overview</a>
Slider component allows users to make selections from a range of values. They offer range of values from which the user can select a single value. Changes applied through a slider are immediate. Usually slider bars have icons, inputs or titles on their both sides. Sliders indicate the current state of the settings they control.


### 2.1 Types
**- continuous slider** - allows users to select a value along a subjective range
**- discrete slider** - can be adjusted to a specific value by referencing its value indicator




## <a name='user-stories'>3. User Stories</a>
* As an end user I want to filter the data (simple filter - contains).
* As an end user I want to filter data on one or more data containers.
* As an end user I want to choose the filtering condition.
* As an end user I want to put multiple filtering conditions in a single column.
* As an end user I want to have overall experience very similar to Excel filtering.
* As an end user I want to be able to perform filtering by using one of the unique values in the column (similar to Excel Filtering).
* As an end user I want to be able to drag the dialogue window containing the ESF UI components.
* As an end user I want to be able to search in all unique values within a column.
* As an end user I want to be able to perform ascending and descending sorting on a column for filtered and unfiltered values.
* As an end user I want to be able to move columns within the grid.
* As an end user I want to be able to hide columns from the grid.

## <a name='Functionality'>4. Functionality</a>

### 4.1 End user experience
4.1.1 Initially, there are no filters applied on the grid columns. As it is shown on the design example below, there are several types of columns(not all combinations are covered in the example): filterable and sortable, not filterable and not sortable and just sortable. Hiding/unhinding column combobox is placed in the toolbar.

<a href="https://ibb.co/WPQn6Cy"><img src="https://i.ibb.co/WPQn6Cy/1-Idle.png" alt="1-Idle" border="0"></a>
## 1. Overview
Grid's default styling follows Google's material design guidelines. Current grid version does not have hierarchical and tree grid features.

### Objectives
Provide Ignite UI for Angular igx-grid component that supports the following features:
 - Sorting

 - Filtering

 - Editing

 - Paging

 - Virtualization - Row and column

 - Grouping

 - Multi-column headers

 - Templates

 - Row and Cell Selection

 - Collapsible column groups

 - Column hiding

 - Column pinning

 - Column moving

 - Column summary

 - Data-binding

 - Export to excel

## 2. User Stories

### Developer
> Story 1: As a citizen developer, I want to implement a sortable grid control in my application, so that I give users the option to sort the column values alphabetically and in ascending/descending order. The scope of the sorting should be a single column since due to the fewer columns at hand there is no immediate need for multi-column sorting. 

> Story 2: As a citizen developer, I want to be able to freeze a column (which will move it left until it becomes the leftmost) and the header rows and these will always stay visible in grid layout when the user scrolls. 

> Story 3: As a citizen developer, I want to implement an editable grid control in my application, so that end users can update cell values or a read-only grid so that end users could not change its data. 

> Story 4: As a citizen developer, I want to be able to insert column templates in the grid to deliver custom content to the users. 

> Story 5: As a citizen developer, I want to implement a grid control in my application that supports multi selection, so that the end users may select multiple rows in the grid. 

> Story 6: As a citizen developer, I want to implement a grid control in my application, so that I can visualize effectively (with paging or horizontal/vertical scroll) large sets of data. 

> Story 7: As a citizen develop, I want to be able to have filterable columns in the grid so that users could see only data sets they are interested in (using combo dropdown menus in the row header) or search for a particular cell text in an outside global search and get filter down results based on the search value. 

> Story 8: As a citizen developer, I want to implement a grid with column hiding so that the users may choose which columns are visible in the grid at a given moment by making the necessary selections in a dropdown menu listing all available columns. 

> Story 9: As a citizen developer, I want to have column cells merge (i.e. only visual) when neighboring rows cells have identical values so that the grid is easier for reading by users. 


> Story 10: As a citizen developer, I want to implement a grid supporting fixed and continuous virtualization, so that I can load large data sets in the grid without affecting its performance. 

> Story 11: As a citizen developer, I want to implement a responsive grid in my application that gives the end user best readability and UX for his/her device screen (devices with screen width below a breakpoint get a list-like grid layout). 

> Story 12: As a citizen developer, I want to implement total summaries. 

### End user


> Story 1: As an end user, I want the grid to be responsive, so that I can get: 
- grid layout on desktop environment 
- grid layout with hidden columns on tablet-size touch environment 
- list-like grid layout on phone-size touch environment 


> Story 2: As an end user, I want the grid to be touch-friendly, so that I can scroll, navigate, sort and filter the grid on touch-only environment. 


> Story 3: As an end user, I want to get a pop up modal window when I edit a cell (enter/change values) with confirm/cancel buttons in it, so that I can edit the grid easier on small-screen devices where cell height or row width may be too narrow to enter data directly in grid. 


> Story 4: As an end user, I expect that the row height for the grid is uniform and sufficient to allow easy and unambiguous selection. 


> Story 5: As an end user, I expect ultimate performance and instantaneous record loading capabilities that make scrolling as smooth as in a native application with local data. 


> Story 6: As an end user, I expect to be able to hide particular columns that I am not interested in and in case, I later need information for something that I have hidden, to be able to show again the column. 


> Story 7: As an end user, I expect that if multiple selection is enabled, I would get a select button allowing me to select accumulatively multiple items at a time. If I want to discard the current selection, I have to be in the normal mode and click anywhere to select a new item. This behavior is similar to some native apps working with list items and tiles. 


> Story 8: As an end user, I expect to have a sorting indicator per column that tells me if the records in that column have been sorted or not and in what fashion (ascending or descending). 


> Story 9: As an end user, I expect that the frozen columns are styled accordingly e.g. by dropping a shadow over the rest of the grid, indicating that upon scrolling horizontally they will stay attached to the left edge of the grid. 


> Story 10: As an end user, I expect that row headers have a distinctive visual treatment that helps me distinguish them from the rows with data records. 


> Story 11: As an end user, I expect that charts, such as a sparkline, can be rendered within the grid if necessary and they take in account the available cell area. 


> Story 12: As an end user, I expect styling capabilities allowing me to set the cell background color and the cell content font color to a custom color provided via its hex encoded string. 


> Story 13: As an end user, I expect, to see an icon in the column header that indicates column summaries option. 


> Story 14: As an end user, I expect, to toggle on and off specific summaries of single column. 


> Story 15: As an end user I expect, the summary of the column on to be a function of all column values, even if paging is applied. 


> Story 16: As an end user, I expect a summary of a column show a label and a value. Positioned right below the column in a grid footer (above the pager?). The footer should be defined as another part of the grid. 


> Story 17: As an end user I expect, if I have more than one type of summary per column. They are positioned on different rows or on the same row as long as there is one summary per column depending on my needs. 


> Story 18: As an end user I expect, If I have one type of summary pre each column to have them positioned in one row.e.g., 5 column having average Summary. 


> Story 19: As an end user I expect, relevant options for summaries for each column. e.g., Min or max summaries are not relevant for a Product Name column. 


> Story 20: As an end user, I expect to identify when there is no summary for that column . 


> Story 21: As an end user, I expect, that if a column is moving the summaries move accordingly. 


> Story 22: As an end user, I expect the summary of the column to be re-calculated on applied filter or not depending on my needs. 


> Story 23: As an end user In case of filtered summary, I expect the label to change (filtered summary) and to update the rest of the column summaries. 


> Story 24: As an end user, I do not expect sorting to change my summaries values or position. 


> Story 25: As an end user, I expect that adding or deleting a row(s) will automatically update the total summaries. 


> Story 26: As an end user I expect, that editing a cell will automatically update the total summaries. 


> Story 27: As an end user I expect, that hiding a column will hide its total summaries as well. 





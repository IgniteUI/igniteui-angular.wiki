# Revision history

| Version   | User                | Date         | Notes         |
| --------: | ------------------- | ------------ | ------------- |
| 0.1       | Zdravko Kolev       | May 23, 2018 | Initial implementation  |
| 0.2       | Zdravko Kolev       | May 28, 2018 | Adding test scenarious for events and feature integration |

# [Topic In Progress]

Multi-column headers allow grouping columns by placing them under a common header. The groups can be grouped further under one common header, and so on. The feature must be tested with other features which affect the columns’ loading, size, position and visibility.  


## Test Scenarios

### Automation
* Verify a single multi-column header is rendered properly when grid's width is:
  * defined in pixels;
  * defined in percentages;
  * not defined;
* Verify multi-column headers are rendered properly when:
  * Grid width is defined in pixels;
  * Grid width is defined in percentages;
  * Grid width is not defined;
  * `columnWidth` option is defined;
  * Header template height is set.
* Verify correct rendering when columns are defined in the component template.
* Verify correct rendering when columns features are set on `initColumns` event:

```typescript
   public initColumns(event: IgxColumnComponent) {
        const column: IgxColumnComponent = event;
        if (column.field === "Name") {
            column.filterable = true;
            column.sortable = true;
        ...
```

* Verify correct rendering when `autoGenerate` option is set (using initColumns to enable MCH).
* Verify Grid's multi-column events are fired correctly (if collapsible column groups features is present).
  * Events `groupCollapsed` and `groupExpanded`
* Verify correct rendering of header elements on horizontal scrolling. 
* Verify correct rendering of header elements on keyboard navigation (left arrow press in order to scroll the grid).
* Verify correct Grid headers rendering with the following configuration: 
  * One header without child headers.
  * Each parent to have one child.
  * Grouped column without child/s.
  * One parent with Four childs.
  * One parent header with Two child headers and two grandchilds for each child.
* Headers' caption text should be correctly visible:
  * On initialization.
  * Correctly aligned (centered) with well distinguished header and cell borders.
  * On horizontal scrolling. Headers cells shouldnt overlap each other or replate the header cell text.
* Аutomation scenarios for combinations with Multi-column headers and the following features:
  * Column Virtualization:
     * Verify correct rendering of header elements on horizontal scrolling. 
     * Verify correct rendering of header elements on keyboard navigation (left arrow press in order to scroll the grid)., 
  * Column Pinning (Only column groups can be pinned):
     * Verify correct pinning of first and second root headers
     * Verify horizontal scrollbar is working correctly on pin/unpinned columns. Check header alignment and content.
  * Column Moving (Column groups can be moved or individual columns, but the moving is only within the same level):
     * Verify correct rendering of headers on moving of the third Grouped column in front of the first one.
     * Verify correct rendering of headers on moving of the first individual column in front of the fourth column (which is Grouped column).
     * Verify correct rendering of headers on moving of the first child column (within Grouped column) to be after the second child column (wich is within the same Grouped column; Same level).
  * Column Hiding:
     * Verify column hiding of Individual column, Grouped column and Child column.
     * Verify when 2 of 2 child columns are hidden, the Grouped column would be hidden as well.
     * Verify when 1 of 2 child columns are hidden, the Grouped column would be visible and displayed correctly.
     * Verify when Grouped column is hidden, all childs would be hidden as well.
  * Sorting:
     * Verify sorting of Individual column, Grouped column and Child column. Data should be changed accordingly.
  * Filtering:
     * Verify filtering of Individual column, Grouped column and Child column. Data should be changed accordingly.
  * Summaries:
     * Summaries should be rendered for each column (if enabled), individual, grouped or child.

### Manual
* Grid loads in a timely manner with a big number of multi column headers/nested columns.
* Scrolling of the grid is working flawless in a timely manner with big number of multi-column headers.
* [TO DO] Add manual scenarios for combinations with Multi-column headers and the following features - Column Virtualization, Column Pinning, Column Moving, Column Hiding, Sorting, Filtering and Summaries.
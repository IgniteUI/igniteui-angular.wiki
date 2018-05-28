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
* Verify correct rendering whether Grid's height is defined or not.
* Verify correct rendering when `autoGenerate` option is defined or not.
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
* Verify correct multi-column header rendering when `rowHeight` is set.
* [TBD] Verify Grid's multi-column events are fired correctly.
* Verify Group header's height is correct when defines.
* Verify correct rendering of header elements on horizontal and vertical scrolling.
* Grid headers are rendered with the following configuration: 
   * One header without child headers.
   * One parent header with Two child headers (first does not have any childs and the second one has Two childs)
   * One parent with Four childs.
   * Two more regular headers without any childs.
* Headers caption text should be visible.
* Headers' caption text should be correctly aligned (centered) with well distinguished header cell borders.
* [TO DO] Add automation scenarios for combinations with Multi-column headers and the following features - Column Virtualization, Column Pinning, Column Moving, Column Hiding, Sorting, Filtering and Summaries.

### Manual
* Grid loads in a timely manner with a big number of multi column headers/nested columns.
* Scrolling of the grid is working flawless in a timely manner with big number of multi column headers.
* [TO DO] Add manual scenarios for combinations with Multi-column headers and the following features - Column Virtualization, Column Pinning, Column Moving, Column Hiding, Sorting, Filtering and Summaries.
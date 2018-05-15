Multi-column headers allow grouping columns by placing them under a common header. The groups can be grouped further under one common header, and so on. The feature must be tested with other features which affect the columns’ loading, size, position and visibility.  


## Test Scenarios

### Automation
* Grid headers are rendered with the following configuration: 
   * 1 header without child headers.
   * 1 parent header with 2 child headers (first does not have any childs and the second one has 2 childs)
   * 1 parent with 4 childs.
   * 2 more regular headers without any childs.
* Headers' caption text should be correctly aligned (centered) with well distinguished header cell borders.

### Manual
* Grid loads in a timely manner with a big number of multi column headers/nested columns.
* Scrolling of the grid is working flawless in a timely manner with big number of multi column headers.
* [TO DO] Add manual scenarios for combinations with Multi-column headers and the following features - Column Virtualization, Column Pinning, Column Moving, Column Hiding, Sorting, Filtering and Summaries.
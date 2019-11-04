## TOC
- [Revision history](#revision-history)
- [Overview](#overview)
    - [Objectives](#objectives)
- [User Stories](#user-stories)
    - [Developer](#developer)
- [API](#api)
- [ARIA Support](#aria-support)
- [Test Scenarios](#test-scenarios)
    - [Automation](#automation)
    - [Manual](#manual)


## Revision history

| Version   | User                | Date         | Notes         |
| --------: | ------------------- | ------------ | ------------- |
| 0.1       | Stefan Ivanov       | Feb 21, 2019 | Spec and design initial creation |
| 1         | Zdravko Kolev       | Nov 04, 2019 | API update |



## Overview
Collapsible multi-column headers make it possible to collapse all nested headers under the current one and layout the body cells of the underlying columns according to a template provided by the developer. 

## Objectives

## User Stories

### As an end user, I want to

* be able to expand and collapse grouped columns through their multicolumn headers to show more relevant or hide less critical information in the grid

### User Interface

**Expanded State**
![Expanded state](https://i.ibb.co/TryHpb2/Collapsible-MCH-expanded.png)

**Collapsing Address multi-column header**
![Collapsing the MCH for the first column group](https://i.ibb.co/LkvzdBK/Collapsible-MCH-partial.png)

### Developer Stories

#### As a developer, I want to

* Be able to set a group column as collapsible
* Be able to set the initial state of a group column to `expanded` or not.
* Be able to define a template for the layout that is used when a multi-column header is collapsed
   * this template should make it possible to combine different types of data
   * this template may additionally modify the data e.g. 12 Jan 2019 -> 1/12/19
   * this template may create a template for a single cell or define a layout of cells
* Have the grid header reduce its height automatically as headers are collapsed when the necessary height to render the headers decreases
![Collapsing all MCH in the grid](https://i.ibb.co/Nnz3cWG/Collapsible-MCH-full.png)

## API

Inputs

|Name|Description|Type|Default value|
|:--|:--|:--|:--|
|collapsible|Used to identify that certain column is collapsible|boolean|false|
|?expanded|used to identify whether the column would be expanded on `collapse` action|boolean|true|
|?openOnGroupCollapsed|used to identify whether the column would be expanded on `collapse` action|boolean|true|
## ARIA support

WAI-ARIA Support
In 2014 the W3C finalized their [WAI-ARIA specification](https://www.w3.org/TR/wai-aria/) which defined how to design Web content and Web applications to be more accessible to users with disabilities. The Grid has been designed so that it follows these guidelines.

The list below provides details about what changes have been made to the Grid Columns to support WAI-ARIA. Please note that no special settings are needed to leverage these changes, as they are all enabled by default.

- ? `tabindex` attribute allows access to the elements through the use of TAB and SHIFT + TAB keys.
- ? `aria-describedby` set attributes with a value set to the id of the corresponding grid and column field that belongs to. Format `gridID_columnField`.

## [In progress] Test Scenarios

### Automation

### Manual
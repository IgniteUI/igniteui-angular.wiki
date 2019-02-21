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

* be able to define a template for the layout that is used when a multi-column header is collapsed
   * this template should make it possible to combine different types of data
   * this template may additionally modify the data e.g. 12 Jan 2019 -> 1/12/19
   * this template may create a template for a single cell or define a layout of cells
* have the grid header reduce its height automatically as headers are collapsed when the necessary height to render the headers decreases
![Collapsing all MCH in the grid](https://i.ibb.co/Nnz3cWG/Collapsible-MCH-full.png)

### Integration scenarios

## API

## ARIA support

## Scenarios not covered

## Test Scenarios

### Automation

### Manual
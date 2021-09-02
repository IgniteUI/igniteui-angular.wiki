# igxPivotGrid Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**
Grinders

**Developer Name**

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager Name | Date: 

### Signed off by
- [ ] Product Owner Name | Date: 
- [ ] Platform Architect Name | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Names of Developers and Designers  | Date              |                                           |

## <a name='overview'>1. Overview</a>

 The `igxPivotGrid` is a data presentation control for displaying data in a [pivot table](https://en.wikipedia.org/wiki/Pivot_table). It enables users to perform complex analysis on the supplied data. 

### Objectives

Main purpose is to transform and display a flat array of data into a complex grouped structure with aggregated values based on the main 3 dimensions: `rows`, `columns` and `values`, which the user may specify depending on his/her business needs.


### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1. Should allow binding to a flat array of data and displaying pivot data described by the specified `rows`, `columns` and `values`.
2. Should allow setting custom transformation strategy in case user receives an already processed data collection and just needs to display it.
3. Should allow changing the specified `rows`, `columns`, `values` runtime via the UI, via the API or configuration.
4. Should allow specifying global `filters` as well that can allow filtering unique values for the related row/column fields in an excel style like fashion.
...

## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**

 - Story 1: As a developer, I want to…, so that I can…  [prototype](www.example.com)
 - Story 2: As a developer, I want to…, so that I can…  [prototype](www.example.com)
 - Story 3: As a developer, I want to…, so that I can…  [prototype](www.example.com)

**End-user stories:**

 - Story 1: As an end-user, I want to…, so that I can…  [prototype](www.example.com)
 - Story 2: As an end-user, I want to…, so that I can…  [prototype](www.example.com)
 - Story 3: As an end-user, I want to…, so that I can…  [prototype](www.example.com)

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**

The `igxPivotGrid` inherits the igxBaseGrid and as such inherits most of its functionality and features. 

However the following features will not be supported as they do not make sense in the context of a pivot table:


- Defining your own columns - With pivot data columns are generated runtime based on the specified pivot configuration, hence you cannot define your own custom columns.
- CRUD - Pivot tables are meant to display aggregated information. Not to update the underlying data and as such CRUD does not make sense for them.
- Grouping - Pivot tables already display grouped and aggregated information. Further grouping of columns would not make sense.
- Row Pinning - you cannot pin individual rows as they are typically part of a aggregation group and would not make sense outside of it.
- Summaries - the pivot data already shows aggregated information, so summaries also do not make sense in its context. 
- Paging - doesn't seem to be a common use case for pivot data.

Also for the columns in the pivot grid the following features are not supported:
- Hiding - if you wish you can instead remove the column from your pivot grid configuration.


### Pipes

- For the data rows
    - Filter pipe

        To support `filters` applied in excel-style like fashion on the unique values of a `row` field, which should exclude the unselected records from the result.
    - Pivot Transformation pipe

        Pipe that applies grouping and aggregation based on the specified rows/columns/values. Details [here](https://github.com/IgniteUI/igniteui-angular/wiki/%5BDraft%5D-igxPivotPipe-Specification)
    - Sorting pipe

        To allow sorting the aggregation values per column.


- For the columns:

    - Filter pipe
            To support `filters` applied in excel-style like fashion on the unique values of a `column` field, which should exclude the unselected column fields from the result.
    - Column data pipe
        Pipe that should generate the full column collection based on the `columns` settings (including any hierarchies as column groups).

3.1. End-User Experience 
> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

3.2. Developer Experience 

User needs to be able to define the main 3 dimensions : `rows`, `columns`, `values` for the aggregation. It should be possible to define a more complex hierarchy for the row/column dimensions and also it should be possible to set  aggregation (predefined or custom) for the values.

This can be done via a `pivotConfiguration` input property for the `igxPivotGrid` with the following interface:

Example:

```
export interface IPivotConfiguration {
    rows: IPivotDimension[] | null;
    columns: IPivotDimension[] | null;
    values: IPivotValue[] | null;
}

export interface IPivotDimension {
    name: string;
    // allow defining a hierarchy when multiple sub groups need to be extracted from single value
    childLevels: IPivotDimension[];
    // field name which to use to extract value or function that extract the value.
    member: string | ((data: any) => any);
}

export interface IPivotValue {
    name: string;
    // aggregate function - can use one of the predefined like IgxNumberSummaryOperand.sum(data) etc.
    aggregate: (data: any[]) => any;
}
```




3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
|    |           |

3.5. API

### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
|  |  |  |  |  |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
|  |  |  |  |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**

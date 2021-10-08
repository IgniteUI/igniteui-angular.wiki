# Pivot Pipes Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)

### Owned by
**Grinders**

**Developer Name**

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager Name | Date: 

### Signed off by
- [ ] Product Owner Name | Date: 
- [ ] Platform Architect Name | Date: 

## Revision History

| Version | Users          | Date        | Notes              |
| ------: | -------------- | ----------- | ------------------ |
|       1 | Deyan Kamburov | 25 Aug 2021 | Initial spec draft |
|       2 | Deyan Kamburov | 2 Sept 2021 | Update draft new requirements  |

## <a name='overview'>1. Overview</a>
Pivot table is a new table build by grouping and aggregating specific values.
Pivoting through data structures requires declaring four basis elements: rows, columns, values and filters.

### Objectives
In order to achieve pivot view, the flat data must go through the following three pipes:
* Filter pipe - filters out the data 
* Row pipe - groups and aggregate the row values 
* Column pipe - groups and aggregate the column values, based on the result of the row pipe
The combination of these pipes generates pivot view, where the data is grouped and aggregated accordingly.

### Acceptance criteria 

1. The combination of the three should allow transforming flat data into pivot data.
2. Row pipe should allow declaring multiple rows, aggregations,
3. Column pipe should allow declaring multiple columns, aggregations,
4. Filter pipe should allow filtering out some rows from the original data and they shouldn't be part of the final result.
5. Final output the of data should be in a format understandable for a basic grid


## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - Story 1: As a developer, I want to pass rows, columns, values and filters parameters so that I can transform flat data into pivot data
 - Story 2: As a developer, I want to use the three pipes so that I can create pivot view from a flat data
 - Story 3: As a developer, I want to be have a flexible way to declare values parameter, so that I can have different kind of aggregations
 - Story 4: As a developer, I want to be have a flexible way to declare hierarchies and be able to have additional total field in rows and columns.

## <a name='functionality'>3. Functionality</a>

In order to achieve proper pivot view, these pipes should be used in specific order: First - filter, then row and at the end column pipe. Also row and column pipe takes aggregations parameter. It makes no sense to have do pivoting without aggregations(called also values and measures).

### Filter Pipe
The filtering UI should be excel style filtering. The pipe should allow `FilteringExpressionsTree` to be used as parameter. The filtering expression tree should be build be the pivot data selector and used in filter pivot pipe to filter out the unselected records, before starting to grouping and aggregating by rows and columns.
### Row Pipe
Starting from the rows we need to group their values and create a row for each of their unique values, if there is more than one row we need to do a subgroup of its values and create a sub row of it. 
This pipe allows declaring 
* hierarchies, when there are multiple subgroups need to be collapsed and presented as a single value
* aggregations of the values

### Column Pipe
The approach in the second step is similar, but it is in horizontal matter. We need to take the values for the columns and group them. Each unique value is a column in the pivot view. There could be more than one columns and this requires creating a subgroup of these columns.
This pipe allows declaring 
* hierarchies, when there are multiple subgroups need to be collapsed and presented as a single value
* aggregations of the values

>In most of the cases aggregations in row and column pipes will be the same

Here's an example.
The following flat json data:
```
[
    { "ProductCategory": "Clothing", "UnitPrice": 12.81, "SellerName": "Stanley", "Country": "Bulgaria", "Date": "01/01/2021", "UnitsSold": 282 },
    { "ProductCategory": "Clothing", "UnitPrice": 49.57, "SellerName": "Elisa", "Country": "USA", "Date": "01/05/2019", "UnitsSold": 296 },
    { "ProductCategory": "Bikes", "UnitPrice": 3.56, "SellerName": "Lydia", "Country": "Uruguay", "Date": "01/06/2020", "UnitsSold": 68 },
    { "ProductCategory": "Accessories", "UnitPrice": 85.58, "SellerName": "David", "Country": "USA", "Date": "04/07/2021", "UnitsSold": 293 },
    { "ProductCategory": "Components", "UnitPrice": 18.13, "SellerName": "John", "Country": "USA", "Date": "12/08/2021", "UnitsSold": 240 },
    { "ProductCategory": "Clothing", "UnitPrice": 68.33, "SellerName": "Larry", "Country": "Uruguay", "Date": "05/12/2020", "UnitsSold": 456 },
    { "ProductCategory": "Clothing", "UnitPrice": 16.05, "SellerName": "Walter", "Country": "Bulgaria", "Date": "02/19/2020", "UnitsSold": 492 }
]
```
The data can be presented in the following simple table:
| ProductCategory | UnitPrice | SellerName | Country  | Date       | UnitsSold |
| --------------- | --------- | ---------- | -------- | ---------- | --------- |
| Clothing        | 12.81     | Stanley    | Bulgaria | 01/01/2021 | 282       |
| Clothing        | 49.57     | Elisa      | USA      | 01/05/2019 | 296       |
| Bikes           | 3.56      | Lydia      | Uruguay  | 01/06/2020 | 68        |
| Accessories     | 85.58     | David      | USA      | 04/07/2021 | 293       |
| Components      | 18.13     | John       | USA      | 12/08/2021 | 240       |
| Clothing        | 68.33     | Larry      | Uruguay  | 05/12/2020 | 456       |
| Clothing        | 16.05     | Walter     | Bulgaria | 02/19/2020 | 492       |


The filter is not a required parameter in order to achieve pivoting and will be ignored for the purpose of this example. If we use `UnitsSold` to be the values parameter(the aggregation is sum of `UnitsSold`), then `Country` to be the columns parameter and `ProductCategory` for rows.

Expected data should look like this:
| ProductCategories | Bulgaria | USA | Uruguay |
| ----------------- | -------- | --- | ------- |
| Clothing          | 774      | 296 | 456     |
| Bikes             |          |     | 68      |
| Accessories       |          | 293 |         |
| Components        |          | 240 |         |

Note that the columns Bulgaria, USA, Uruguay were values in the original data and now are defined as columns.

3.1. Developer Experience 

`IgxPivotRowPipe`, `IgxPivotColumnPipe` and `IgxPivotFilterPipe` definition and parameters
```
export class IgxPivotRowPipe implements PipeTransform {
    public transform(collection: any[],
        rows: IPivotDimension [],
        expansionStates: Map<any, boolean>,
        values?: IPivotValue[],
        pivotKeys: IPivotKeys = {aggregations: 'aggregations', records: 'records', children: 'children', level: 'level'}
    )
...
}

export class IgxPivotColumnPipe implements PipeTransform {
    public transform(collection: any[],
        columns: IPivotDimension [],
        values?: IPivotValue[],
        pivotKeys: IPivotKeys = {aggregations: 'aggregations', records: 'records', children: 'children', level: 'level'}
    )
...
}

export class IgxPivotFilterPipe implements PipeTransform {
    public transform(collection: any[], expressionsTree: IFilteringExpressionsTree,
        filterStrategy: IFilteringStrategy,
        advancedExpressionsTree: IFilteringExpressionsTree) {
...
}
export interface IPivotDimension {
    // allow defining a hierarchy when multiple sub groups need to be extracted from single member.
    childLevels: IPivotDimension[];
    // field name which to use to extract value or function that extract the value.
    member: string | ((data: any) => any);
    // Enables/Disables a particular dimension from pivot structure.
    enabled: boolean;
    // additional field name when using member as a function
    fieldName?: string;
}

export interface IPivotValue {
    name: string;
    // aggregate function - can use one of the predefined like IgxNumberSummaryOperand.sum(data) etc.
    aggregate: (data: any[]) => any;
    // Enables/Disables a particular value from pivot aggregation.
    enabled: boolean;
    // Allow conditionally styling of the IgxPivotGrid cells 
    styles?: any;
    // Enables a data type specific template of the cells
    dataType?: string;
    // Applies display format to cell values.
    formatter?: (value: any, rowData?: any) => any;
}

```


## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
The pivot pipes work only with flat data to achieve pivot data.

## <a name='references'>6. References</a>
* https://www.infragistics.com/products/ignite-ui-angular/angular/components/treegrid/groupby
* https://en.wikipedia.org/wiki/Pivot_table
* https://www.igniteui.com/help/igpivotgrid-overview

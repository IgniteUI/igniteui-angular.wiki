# igxPivotPipe Specification 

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

## <a name='overview'>1. Overview</a>
Pivot table is a new table build by grouping and aggregating specific values.
Pivoting through data structures requires declaring four basis elements: rows, columns, values and filters. These are the pivot parameters of the igxPivotPipe, as they determine the pivot view.

### Objectives
igxPivotPipe transforms flat data into a data format suitable for igxTreeGrid and in the same way matching the pivoting parameters. For example it takes column values and transforms them into columns.

### Acceptance criteria 

1. igxPivotPipe should allow transforming flat data into pivot data.
2. igxPivotPipe should allow declaring multiple rows, columns, values and filters
3. igxPivotPipe should output the data in a format understandable for igxTreeGrid


## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - Story 1: As a developer, I want to pass rows, columns, values and filters parameters so that I can transform flat data into pivot data
 - Story 2: As a developer, I want to use igxPivotPipe so that I can create pivot view from igxTreeGrid
 - Story 3: As a developer, I want to be have a flexible way to declare values parameter, so that I can have different kind of aggregations

## <a name='functionality'>3. Functionality</a>

Rows, columns and values are required and pivoting makes no sense without declaring these parameters.

igxPivotPipe works only with flat data.
Starting from the rows we need to group their values and create a row for each of their values, if there is more than one row we need to do a subgroup of its values and create a sub row of it. 
https://www.infragistics.com/products/ignite-ui-angular/angular/components/treegrid/groupby

![image](https://user-images.githubusercontent.com/1182001/130997987-7291956e-216c-407b-a8cc-268bc334f0ee.png)

This part is completely identical with the IgxTreeGridGroupingPipe functionality.
The approach in the second step is similar, but it is in horizontal matter. We need to take the values for the columns and group them. Each unique value is a column in the pivot view. There could be more than one columns and this requires creating a subgroup of these columns.
At this point the bare bone skeleton of the pivot view is created, but no data is showing into the cells. Based on the groups from step 1 and step 2 we need to aggregate the values from the fields that are selected for values.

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

Expected result from igxPivot for the following example:
```
[
    {
        "UnitsSold": 1526,
        "Groups": "Clothing (4)",
        "_Igx_Hidden_Data_": {
            "ProductCategory": "Clothing"
        },
        "Bulgaria": 774,
        "USA": 296,
        "Uruguay": 456
    },
    {
        "UnitsSold": 68,
        "Groups": "Bikes (1)",
        "_Igx_Hidden_Data_": {
            "ProductCategory": "Bikes"
        },
        "Uruguay": 68
    },
    {
        "UnitsSold": 293,
        "Groups": "Accessories (1)",
        "_Igx_Hidden_Data_": {
            "ProductCategory": "Accessories"
        },
        "USA": 293
    },
    {
        "UnitsSold": 240,
        "Groups": "Components (1)",
        "_Igx_Hidden_Data_": {
            "ProductCategory": "Components"
        },
        "USA": 240
    }
]
```

Using this result from igxPivotPipe and defining the column groups and columns in a proper way igxTreeGrid demonstrates the pivot view:
![image](https://user-images.githubusercontent.com/1182001/130984462-060af028-a92b-4331-9850-a6c9ca0c81e7.png)


3.1. Developer Experience 

igxPivotPipe definition and parameters
```
export class IgxPivotPipe extends IgxTreeGridGroupingPipe implements PipeTransform {
    public transform(collection: any[],
        rows: IGroupingExpression[],
        groupKey: string,
        childDataKey: string,
        grid: IgxTreeGridComponent,
        values?: ITreeGridAggregation[],
        columns?: IGroupingExpression[],
        filter?: FilteringExpressionsTree
    )
```

Declaration of an aggregation:
```
[{
    field: 'UnitsSold',
    aggregate: (parent: ITreeGridRecord, children: any[]) => children.map((c) => c.UnitsSold).reduce((sum, n) => sum + n, 0)
}]
```

3.2. API

### Options

| Name         | Description                                                                                    | Type                     | Default value | Valid values |
| ------------ | ---------------------------------------------------------------------------------------------- | ------------------------ | ------------- | ------------ |
| collection   | The flat data                                                                                  | any[]                    |               |              |
| rows         | Grouping expression to define the rows in the pivot view                                       | IGroupingExpression[]    |               |              |
| groupKey     | The grouping field, this is the property to store the groups information from rows perspective | string                   |               |              |
| childDataKey | The childDataKey property of the igxTreeGrid, used to access children                          | string                   |               |              |
| grid         | The treegrid component                                                                         | IgxTreeGridComponent     |               |              |
| values       | The aggregations on the values                                                                 | ITreeGridAggregation[]   |               |              |
| columns      | The field, whose values are transformed into columns                                           | IGroupingExpression[]    |               |              |
| filter       | A filter to remove specific values                                                             | FilteringExpressionsTree |               |              |

 > MK: The igPivotGrid also has dimension options to define the full columns/rows hierarchy: https://www.igniteui.com/help/api/2021.1/ui.igPivotDataSelector#options:dataSourceOptions.flatDataOptions.metadata.cube.dimensions
It determines what possible options for columns/rows appear in the data selector and the hierarchy of column/row elements that can be expanded to show more granular aggregation information.
 For example, it can show 1 level with just ProductCategory:
 http://jsfiddle.net/mhu1L7d0/1/
 But it could also be configured to show further hierarchy with individual country sales for each product for example:
 http://jsfiddle.net/mhu1L7d0/3/
 Same for the columns. They can have just one level, or could describe a hierarchy, sometimes with custom fields (i.e. “All Sellers” does not exist as 
 field but is defined as root level of the hierarchy).
 For the pipe rows it may be possible to describe an array of group expressions and have the order of group expressions determine the hierarchy and you 
 could also define custom groups with a custom group comparer (if for example you want to show a “All Categories” as root as such a field does not exist 
 out of the box in the data). We should check if the grid allows setting multiple group expressions for the same field but with different comparers to 
 make sure this can be supported.
 For the columns, IMO they should also allow setting a more complex object (not just string) if we need to define a more complex or custom hierarchy in 
 them as well. Perhaps they can also be IGroupingExpression[] similar to the rows and also support setting a custom comparer.


## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>

## <a name='references'>6. References</a>
* https://www.infragistics.com/products/ignite-ui-angular/angular/components/treegrid/groupby
* https://en.wikipedia.org/wiki/Pivot_table
* https://www.igniteui.com/help/igpivotgrid-overview

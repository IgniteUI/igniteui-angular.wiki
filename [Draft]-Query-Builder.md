# Query Builder Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**CodeX**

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

### Objectives
Query Builder provides means for operating with complex filters by creating or editing conditions and grouping them using AND/OR logic. The set of operands depends on the type of data that the filter is applied on. It outputs an object which could be serialized to JSON.

### Acceptance criteria 

1. Have query builder that shows filtering options.
2. The query builder should load predetermined filter expressions.
3. The filter expressions must be set/edit by user interaction.
4. The query builder must support adding/removing conditions and group filters.
5. The filter operands must correspond to the type of data being filtered.
6. The query builder must show whether AND or OR logic is applied to a group.
7. The query builder must output an object representing the currently applied expression.

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

* As a developer, I want to be able to define the initial state of the Query Builder expressions tree.
* As a developer, I want to be able to clear the applied filtering expression programmatically.
* As a developer, I want to be able to specify the operands applicable for a field corresponding to the type of data of that field.
* As a developer, I want to have preset option for the type of filters that I can apply on data (numeric, string, boolean).
* As a developer, I want to create custom filtering conditions.
* As a developer, I want to be able to set display density for the Query Builder.
* As a developer, I want to change the title and show/hide the legend, so that I can customize the header of the component

**End-user stories:**

 * As an end user, I want to be able to create groups of filters (expression). I want to be able to add interactively group of filters having predefined logical operation (AND, OR).
* As an end user, I want to be able to edit a filter condition: specifying field, filtering operand and value for each filter. All this should be achieved interactively.
* As an end user, I want to be able to choose the type of operand based on the field type.
* As an end user, I want to be provided with a convenient end-user interface for creating and editing complex filtering expressions that contain multiple filters, spreading across and combining different data fields.
* As an end user, I want to be able to interactively select the logical operation (AND, OR) that will define the connection between filters and filter expressions.
* As an end user, I want to be able to add or remove filters interactively.
* As an end user, I want to be able to add or remove group of filters interactively.
* As an end user, I want to be able to group filters interactively.
* As an end user, I want to be able to ungroup filters that have been grouped before.
<!-- * As an end user, I want to be able to reorder filters and group of filters through drag and drop. -->
* As an end user, I want to have always exposed the name of the field on which the filter is applied on, the name of the filter operand applied and the typed filter value.
* As an end user, I want to have always exposed the logical operation (AND, OR) applied for group of filters.
* As an end user, I want to be able to perform selection on condition and group of conditions.
* As an end user, I want to have exposed color code indication about the logical operation (AND, OR) applied for group of filters.
* As an end user, I want to be be able to insert filter or group of filters after selected filter or group of filters.
* As an end user, I want to be able to select multiple filter conditions.
* As an end user, I want to have exposed contextual menu having meaningful actions when more than one filtering conditions are selected.
* As an end user, I want to be able to clear all created filters.
* As an end user, I want to be able to apply all created filters. 
* As an end user, I want to be able to quickly remove a filter condition using a clear icon in the filter chip.

## <a name='functionality'>3. Functionality</a>


3.1. End-User Experience 
> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

3.2. Developer Experience 

The simple Query Builder component could be defined like this: 

```html
<igx-query-builder [displayDensity]="this.density"
    [fields]="this.fields">
</igx-query-builder>
```

The developer could customize the header by specifying a different title and/or hiding the legend using the IgxQueryBuilderHeaderComponent.

```html
<igx-query-builder [fields]="this.fields">
    <!-- Custom header -->
    <igx-query-builder-header [title]="'Custom title'"
        [showLegend]="false">
    </igx-query-builder-header>
</igx-query-builder>
```

### Fields

The developer can define the fields to be filtered as well as their data type, label, filtering operands. If not specified, default filtering operands are set based on the data type.

This can be done via the `fields` property with the following interface:

```typescript

export interface FieldType {
    /** The name of the data field */
    field: string;
    /** The displayed text for the field. If not set, the field is used. */
    header?: string;
    /** The field data type */
    dataType: DataType;
    /** Provides filtering operations. If not set, default ones are used based on data type */
    filters: IgxFilteringOperand;
    /** Sets the format pipe arguments for the field */
    pipeArgs: IFieldPipeArgs;
    /** The default time format */
    defaultTimeFormat: string;
    /** The default date time format */
    defaultDateTimeFormat: string;
    /** Applies custom formatter to the displayed values */
    formatter(value: any, rowData?: any): any;
}
```
### Expressions Tree

The developer can set the initial expressions tree, or get the one modified by the user, by the expressionsTree property with the following interface:

```typescript
export interface IExpressionTree {
    filteringOperands: (IExpressionTree | IExpression)[];
    operator: FilteringLogic;
    fieldName?: string;
}

export declare interface IExpression {
    fieldName: string;
    condition: IFilteringOperation;
    searchVal?: any;
    ignoreCase?: boolean;
}

export interface IFilteringOperation {
    name: string;
    isUnary: boolean;
    iconName: string;
    hidden?: boolean;
    logic: (value: any, searchVal?: any, ignoreCase?: boolean) => boolean;
}
```

3.3. Globalization/Localization 

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
|  Tab/Shift+Tab  | Navigates through buttons for adding new groups or conditions, buttons and fields of a condition in edit mode and chips of already set conditions and their corresponding remove, edit and add buttons. |
| Enter/Space | Enters edit mode for a field. Selects specified value for a field. Applies the action of an active button. Selects/Deselects a chip. |
| Arrow Up/Down | Navigates up/down through the dropdown menu items. |
| Esc | Closes the drop down menu. |

3.5. API

### IgxQueryBuilderComponent

#### Options

|Name|Description|Type|
|--|--|--|
| fields  | An array of fields to be filtered. Contains information about  label, field, type, operands. | FieldType[] |
| expressionTree | Gets/Sets the displayed expressions tree. | IExpressionTree |
| disabled | Disables the user interactions with the component. | boolean |
| locale | Locale settings for the component. If this locale is not set, its value to be determined based on the global Angular application LOCALE_ID. | string |
| displayDensity  | Gets\Sets the display density. | DisplayDensity \| string |

#### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
|?getTreeToGQL

#### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| expressionTreeChange | Emitted when condition, field, operand, value is changed. | no | - |

### IgxQueryBuilderHeaderComponent

#### Options

|Name|Description|Type|
|--|--|--|
| title | Sets the title displayed in the header. | string |
| showLegend | Determines whether the legend items are displayed or not. Defaults to true. | boolean |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

* role="region" - set on the component level
* aria-label="queryBuilder" - set on the component level

* role="group" - container for the inputs which are defining a condition
* aria-label (inputs) - provides text representation of the selected values

* role="combobox" - set on the inputs for selecting a field and a condition
* aria-haspopup="listbox"
* aria-expanded
* aria-owns

* role="button" - set to items for adding new group or condition

* role="option" - set for the chip of the already defined condition
* aria-selected - set to true when a chip is selected

* role="group" - set for the group of buttons for creating a group and deleting condition displayed when multiple chips are selected
* aria-label="New Group Delete Filters"


> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**

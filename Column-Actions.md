# Column Actions Component Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


## Revision History
## <a name='overview'>1. Overview</a>
Pinned Column are visible all the time. Horizontal scrolling is applied to the rest of the columns.

| Version | User             | Date             | Notes                                     |
|--------:|------------------|------------------|-------------------------------------------|
| 0.1     | Stamen Stoychev  | July 1, 2020     | Initial draft                             |

### Objectives
Allow users to create a simple dropdown component containing a list of grid columns with checkboxes controlling one of their boolean properties.

## <a name='user-stories'>2. User Stories</a>


Developer:

 - Story 1: As a developer, I want to display a dropdown that contains columns and let the end-user **hide** them on check.
 - Story 2: As a developer, I want to display a dropdown that contains columns and let the end-user **pin** them on check.

End user:


### Acceptance criteria 

1. A generic component that ngFor-s a list of items (columns) with checkboxes.
2. A filter field on top of the list that hides items that don't meet the criteria the end user typed in
3. Check all/uncheck all buttons at the bottom.
4. Two predefined directives that provide the specific onCheck/Check All/Uncheck All and the list of columns to display.

## <a name='functionality'>3. Functionality</a>


3.1. End User Experience

[Pin/Unpin All Prototype](https://www.sketch.com/s/cc2e4afa-04df-4ac4-bf6b-a37e4849c11d)

3.2. Developer Experience


3.3. Globalization/Localization

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

![screenshot-2018-3-7 the best fastest angular data grid in the world](https://user-images.githubusercontent.com/23053821/37152315-9c5ae2b0-22e1-11e8-80d5-4f4b237e91e4.png)

3.5. Navigation

3.6. API

### Inputs

1. `IgxGridColumnComponent`

### Properties

1. `IgxGridComponent`

   | Name            | Description                                       | Type                        |
   |-----------------|---------------------------------------------------|-----------------------------|
   | pinnedColumns   | (Get) The collection of *visible* pinned columns. | `Array<IgxColumnComponent>` |

### Methods

1. `IgxGridComponent`

   | Name        | Description                | Return type                                     | Parameters           |
   |-------------|----------------------------|-------------------------------------------------|----------------------|
   | pinColumn   | Pin the specified column   | `bool` - whether the pin is successful or not   | columnName: `string` |


### Outputs
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| onColumnPinning | Emitted when pinning is requested, before the execution completes. Users may edit the arguments.insertAtIndex property to change the position of the column in the pinned area. | | column: `IgxGridColumnComponent`, insertAtIndex: `number` |

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
| Assumptions | Limitation Notes|
|--|--|
| Column Pinning is only available in grids with horizontal scrollbars | Pinning only makes sense when the grid can be scrolled horizontally |

## <a name='references'>6. References</a>
> **Specify all referenced external sources, incl. competitors’ links. Remove before publishing outside Infragistics**

## <a name='test-pan'>Test Plan Overview</a>

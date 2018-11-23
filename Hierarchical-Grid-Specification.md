# Hierarchical Grid Specification 

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
4. [Functionality](#functionality)
    1. [End User Exprience](#end-user-experience)
    2. [Developer Exprience](#developer-experience)
    3. [Globalization/Localization](#globalization)
    4. [User Interface](#user-interface)
    5. [Navigation](#navigation)
    6. [API](#api)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes         |
| --------: | --------------- | ----------------- | ------------- |
| 0.1       | Stamen Stoychev | November 11, 2018 | Initial draft |


## <a name='overview'>2. Overview</a>

> **Define the high-level goals**

## <a name='user-stories'>3. User Stories</a>


> **Elaborate more on the multi-facetted use cases**

**Developer:**

Should be able to apply all grid options such as filtering, group by, column pinning etc. on every grid o every level.
Should be able to configure grids initial expand/collapse state.


**End user:**

**1. All grids are collapsed initially, even if there is selected cell from the top level grid**

<a href="https://ibb.co/ntWO2A"><img src="https://thumb.ibb.co/ntWO2A/1.png" alt="1" border="0"></a>

As an end user, I want to have option to expand/collapse every row that have nests another grid. In addition, as an end user I want to be able to expand/collapse all rows that belongs to a grid with one interaction (collapse all/expand all). If a row does not include an up/down arrow in the first its left cell, then it does not include any nested child grids. 
Cell selection does not trigger expand/collapse for that row. 



**2. Focus on a cell from a second or other level grid**

If, I, as an end user, expand at least one row that has nested other grid(s) within, then the "Expand all" icon which was at the idle state, switches to "Collapse all", because already we have one expanded row. Then, if I select "Collapse all" action, all rows from that grid get collapsed. 
If, I as an end user, expand or collapse one row, it would reflect the action icon (up/down arrow) in the first left cell of the row. 
If, I as an end user, select a cell from one of nested grids, then:

<a href="https://ibb.co/gpRUsA"><img src="https://thumb.ibb.co/gpRUsA/2.png" alt="2" border="0"></a>

- a blue line on the left side of the row from the top parent grid appears to indicate which row nests the grid containing the focused cell


<a href="https://ibb.co/chOsCA"><img src="https://thumb.ibb.co/chOsCA/3.png" alt="3" border="0"></a> 
<a href="https://ibb.co/gHLdkV"><img src="https://thumb.ibb.co/gHLdkV/4.png" alt="4" border="0"></a>

- if the focused cell belongs to a grid nested on second level or deeper, then all parent grids plus the row from top parent grid, get blue line on left; in that way the user can track all parent levels of the selected cell

If I, as an end user, have no cell selection, then a blue line does not appear on left. Selection of a cell is a separate interaction and is independent from expand/collapse interaction.

<a href="https://ibb.co/g5Tg5V"><img src="https://thumb.ibb.co/g5Tg5V/4-1.png" alt="4-1" border="0"></a>


### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1. `IgxHierarchicalGrid` should be able to bind to and display hierarchical data in a "grid of grids"-style view
2. Each layout should expose the same configuration options as a stand-alone `IgxGrid`
3. Multiple layouts per parent can be defined for seperate child properties for that record
4. Layouts are displayed after their parent row is "expanded"
5. Layout states are preserved during scrolling
6. Users may enable features for each layout seperately and all features for igxGrid are available for child layouts
...

## <a name='functionality'>4. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


### <a name='end-user-experience'>4.1. End User Experience</a>

### <a name='developer-experience'>4.2. Developer Experience</a>

`IgxHierarchicalGrid` follows the design guildelines of `IgxGrid` and has similar API and UI.

#### Initialization

Initializing an IgxHierarchicalGrid is done through a tag of its own.

```html
<igx-hierarchical-grid #grid1 [data]="localData" [autoGenerate]="true">
</igx-hierarchical-grid>
```

Hierarchical row islands are initialized through a component without a template, so that Angular's rendering pipe does not try to create child grids before they are expanded.

```html
<igx-row-island [key]="'childData'" [autoGenerate]="true" [rowSelectable]='true'>
</igx-row-island>
```

Where the `IgxRowIsland` component extends the `IgxGridBaseComponent` so that it exposes all its inputs and outputs. The property of the parent record that holds the array the layout binds to is required and passed through the `key` input.

***Note:*** ideally the component `IgxRowIsland` extends from does not contain a `data` input so that it doesn't have to hide it. The input `data` may come as an interface implemented by `IgxGrid`, `IgxTreeGrid` and `IgxHierarchicalGrid` seperately but while the `IgxRowIsland` extends `IgxGridBaseComponent`. Further modifications may be needed for `IgxGroupBy` to be inherited properly.

Multiple islands per row are supported and are displayed in the order they are specified. Each island should have an unique `key`. The last island from those using duplicate keys is initialized while the rest are ignored.

A simplified diagram of the classes used to create a hierarchical grid follows:

![Hierarchical Grid Diagram](https://github.com/IgniteUI/igniteui-angular/wiki/images/hierarchical-grid-diagram.png)


#### Row Islands Auto Generation

Row islands may be auto generated. This is controlled through the `autoGenerateIslands` hierarchical grid input. When it is enabled, the grid will pre-process the data searching for properties with values of type `Array` and create `IgxRowIsland`-s with the most basic options - `key`, `autoGenerate` = `true`, `width` = 100% and no `height` (so that the default no-height process is invoked). If layouts are also defined, auto generated ones should not duplicate. Auto generation works in depth.

#### Using IgxRowIsland and IgxHierarchicalGrid Instances

The top-most instance is of type `IgxHierarchicalGrid`. It spawns a number of instances of type `IgxRowIsland` equal to those defined or found through auto-generation. Each `IgxRowIsland` instance has an unique identifier that is the path of keys required to reach it. `IgxRowIsland` extends `IgxHierarchicalGrid` with an additional property key which is its unique identifier within the context of that hierarchical grid.

`IgxHierarchicalGrid` exposes two methods for obtaining child islands

#### Hierarchical Grid Pipes


### <a name='globalization'>4.3. Globalization/Localization</a>

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

### <a name='user-interface'>4.4. User Interface</a>

> **Include a diagram linking the elements with the visual representation of the feature**

### <a name='navigation'>4.5. Navigation</a>

Each layout participates in the same navigation sequence in the order displayed so that pressing <kbd>TAB</kbd> while the focus is on the last cell of an expanded row moves the focus inside its first child and vice versa. The tabbing sequence always prefers going deeper than continuing through the same level.

Apart from key combinations "inherited" from the `IgxGrid`, `IgxHierarchicalGrid` also supports the following keyboard interactions for expanding and collapsing records.

| Feature                | Key combination                   |
| ---------------------- | --------------------------------- |
| Expand record (cell)   | <kbd>ALT</kbd> + <kbd>RIGHT</kbd> |
| Collapse record (cell) | <kbd>ALT</kbd> + <kbd>LEFT</kbd>  |

### <a name='api'>4.6. API</a>

#### Inputs

- `IgxHierarchicalGridBase`

    |Name|Description|Type|Default value|Valid values|
    |--|--|--|--|--|
    | autoGenerateIslands | Row islands are created for each property of `Array` type. Auto-generated islands are created with the most basic configuration. |  boolean | false | true, false |
    | expandChildren | If the  | boolean | false | true|false |

- `IgxHierarchicalGrid` extends `IgxHierarchicalGridBase`

    |Name|Description|Type|Default value|Valid values|
    |--|--|--|--|--|
    | autoGenerateIslands | Row islands are created for each property of `Array` type. Auto-generated islands are created with the most basic configuration. |  boolean | false | true, false |
    | expandChildren | If the  | boolean | false | true|false |

- IgxRowIsland extends `

    |Name|Description|Type|Default value|Valid values|
    |--|--|--|--|--|
    | key | The property to read for this island's data | string | null | n/a |

#### Methods

- IgxHierarchicalGrid

    |Name|Description|Return type|Parameters|
    |--|--|--|--|
    | getChild |  |  |  |
    | getChildren |  |  |  |
    | getLayout |  |  |  |
    | getLayouts |  |  |  |

- IgxRowIsland

    |Name|Description|Return type|Parameters|
    |--|--|--|--|
    |  |  |  |  |

#### Outputs

- IgxHierarchicalGrid

    |Name|Description|Cancelable|Parameters|
    |--|--|--|--|
    |  |  |  |  |

- IgxRowIsland

    |Name|Description|Cancelable|Parameters|
    |--|--|--|--|
    |  |  |  |  |

## <a name='aria-support'>5. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**

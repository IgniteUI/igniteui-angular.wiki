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

Developer:

 - Story 1: As a citizen developer, I want…, so that I can…  
 - Story 2: As a citizen developer, I want…, so that I can…  
 - Story 3: As a citizen developer, I want…, so that I can…

End user:

 - Story 1: As an end user, I want…, so that I can…
 - Story 2: As an end user, I want…, so that I can…
 - Story 3: As an end user, I want…, so that I can…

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

Initializing an IgxHierarchicalGrid is done through a tag of its own.

```html
<igx-hierarchical-grid #grid1 [data]="localData" [autoGenerate]="true">
</igx-hierarchical-grid>
```

Layouts are initialized through a component without a template, so that Angular's rendering pipe does not try to create child grids before they are expanded.

```html
<igx-layout [key]="'childData'" [autoGenerate]="true" [rowSelectable]='true'>
</igx-layout>
```

Where the IgxLayout component extends the `IgxGridComponent` so that it exposes all its inputs and outputs. The property of the parent record that holds the array the layout binds to is required and passed through the `key` input.

***Note:*** ideally if we expose the `data` input we will want that the child layout is bound to that even if it doesn't make much hierarchical sense (or we should figure out a different way)

***TODO:*** Each layout must have an unique identifier which is created 

Multiple layouts per row are supported and are displayed in the order they are specified in the order specified. Each layout should have an unique key. The last layout with the same key is initialized when duplicates are found.


auto-generate

### <a name='globalization'>4.3. Globalization/Localization</a>

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

### <a name='user-interface'>4.4. User Interface</a>

> **Include a diagram linking the elements with the visual representation of the feature**

### <a name='navigation'>4.5. Navigation</a>

Each layout participates in the same navigation sequence in the order displayed so that pressing TAB

### <a name='api'>4.6. API</a>

#### Inputs

- IgxHierarchicalGrid

    |Name|Description|Type|Default value|Valid values|
    |--|--|--|--|--|
    |  |  |  |  |  |

- IgxChildLayout

    |Name|Description|Type|Default value|Valid values|
    |--|--|--|--|--|
    |  |  |  |  |  |

#### Methods

- IgxHierarchicalGrid

    |Name|Description|Return type|Parameters|
    |--|--|--|--|
    |  |  |  |  |

- IgxChildLayout

    |Name|Description|Return type|Parameters|
    |--|--|--|--|
    |  |  |  |  |

#### Outputs

- IgxHierarchicalGrid

    |Name|Description|Cancelable|Parameters|
    |--|--|--|--|
    |  |  |  |  |

- IgxChildLayout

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

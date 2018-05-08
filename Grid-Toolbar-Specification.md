# Grid Toolbar Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


### Objectives
Provides a centralized location (toolbar) for grid-related UI controls.

## <a name='user-stories'>2. User Stories</a>

As a developer, I want to:

- enable the igxGridToolbar and have it positioned above the grid column/multicolumn headers, so that the user would know that the interactions apply to all below the toolbar.
- have the width of the toolbar equal to the width of the grid(+scrolls)
- have the toolbar not scrollable but the content may wrap.
- have right aligned buttons according to the features enabled on the grid (column hiding, advanced filtering, exporting to excel, exporting to CSV...)
- be able to set H/ material 64dp card header height
- be able to specify a title which will be left aligned
- be able to access all textual content of the toolbar's controls(buttons) and be able to change(localize) it

As an end user, I want to:

- interact with the UI in the toolbar area and control/configure the associated grid features. 

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End User Experience 

3.2. Developer Experience 

- enabling the toolbar and setting a title
```html
<igxGrid [showToolbar]="true" toolbarTitle="Some title">
</igxGrid>
```
- enabling exporting button
```html
<igxGrid [showToolbar]="true" [showToolbarExport]="true">
</igxGrid>
```


3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface

> **Include a diagram linking the elements with the visual representation of the feature**

3.5. Navigation

3.6. API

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

## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>6. References</a>
> https://material.io/guidelines/components/data-tables.html#data-tables-specs

# Tabs Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**: CodeX

**Developer Name**: Diyan Dimitrov

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [x] Stefan Ivanov | Date: 

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Names of Developers and Designers  | Date              |                                           |

## <a name='overview'>1. Overview</a>

`igx-tabs` component is used to organize or switch between similar data sets. It contains `igx-tab-item` components. The `igx-tab-item` component is a wrapper for `igx-tab-content` and `igx-tab-header` components that will represent respectively the container for the data and the tab header. The `igx-tab-header` may contain a label and/or icon or other custom content. The `igxTabHeaderIcon` and `igxTabHeaderLabel` directives are exposed for styling the tab header icon and label. Tabs component places the tabs at the top and allows scrolling when there are multiple tab items. 

Tabs are ordered in a single row above their associated content. 

```html
<igx-tabs>
  <igx-tab-item>
    <igx-tab-header>
        <igx-icon igxTabHeaderIcon>folder</igx-icon>
        <span igxTabHeaderLabel>Tab 1</span>
    </igx-tab-header>
    <igx-tab-content>
        <h1>Tab 1 Content</h1>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
    </igx-tab-content>
  </igx-tab-item>
  <igx-tab-item>
    <igx-tab-header>
        <igx-icon igxTabHeaderIcon>folder</igx-icon>
        <span igxTabHeaderLabel>Tab 2</span>
    </igx-tab-header>
    <igx-tab-content>
        <h1>Tab 2 Content</h1>
        <p>Lorem ipsum dolor sit amet...</p>
    </igx-tab-content>
  </igx-tab-item>
</igx-tabs>
```

The `igx-tabs` component could also be used as a tab strip integrated with routing. In this scenario tab contents are not defined. The component is not tied to any particular router. The following code snippet demonstrates an integration with the Angular router:

```html
<igx-tabs>
    <igx-tab-item
        routerLinkActive
        #rla1="routerLinkActive"
        [selected]="rla1.isActive"
    >
        <igx-tab-header
            routerLink="/tabs-routing/view1"
        >
            <igx-icon igxTabHeaderIcon>folder</igx-icon>
            <span igxTabHeaderLabel>Tab 1</span>
        </igx-tab-header>
    </igx-tab-item>

    <igx-tab-item
        routerLinkActive
        #rla2="routerLinkActive"
        [selected]="rla2.isActive"
    >
        <igx-tab-header
            routerLink="/tabs-routing/view2"
        >
            <igx-icon igxTabHeaderIcon>folder</igx-icon>
            <span igxTabHeaderLabel>Tab 2</span>
        </igx-tab-header>
    </igx-tab-item>
</igx-tabs>

<router-outlet></router-outlet>
```


### Objectives

- Selecting a tab header and viewing its content
- Differentiation between tab items states (active, inactive, disabled)
- Start (default), end, center and justify tab alignments
- _Horizontal/Vertical tabs (Not supported)_
- Templatable tab header - modifying by including icon/label, setting icon position (on application level), prefix/suffix support
- Setting the number of tab items
- Scrolling when there are multiple tab items
- Keyboard navigation between tab items
- _Customizing the animation for the transition of the content of the tabs (Not supported)_
- Wrapping long labels in tab header to a second line
- Closing/Hiding tabs (on application level)

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1. The tabs component should calculate its layout based on the Material guidelines.
2. The tabs should be scrollable in the container through buttons.
<!-- This is currently not supported -->
<!-- or "More" tab should be provided to list the not visible tabs and the possibility to select a specific tab. -->
3. The developer should be able to determine whether the tab item is disabled.
4. The developer should be able to customize the tab item by icon and label or custom template.
5. The developer should be able to set random HTML content in a group.
6. The developer should be able to specify explicitly the selected tab item through code.
6. The end-user should be able to select a tab item.
7. The tabs and their content should synchronize their states: selected/disabled.

## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**

 - Story 1: As a developer, I want to display multiple tab items with their associated contents in a tabs component.
 - Story 2: As a developer, I want to customize each tab header with a label, an icon, or both.
 - Story 3: As a developer, I want to have the option to set the currently selected tab item through code.
 - Story 4: As a developer, I want to be able to choose between 4 modes of tab header alignments:
   * Start - the size of the tab headers depends on their content (label, icon, both), all tabs have equal padding and are aligned to **start**. 
   * End - the size of the tab headers depends on their content (label, icon, both), all tabs have equal padding and are aligned to **end**.
   * Center - the size of the tab headers depends on their content (label, icon, both), all tabs have equal padding and are aligned to **center**.
   * Justify - all tab headers are equal in size and fit the width of the tabs component.

   If the alignment is not **justify** and the tab headers don't fit in the available width for the tabs container it can be scrolled (left and right scroll buttons/left and right swipe/mousewheel) to show the tabs that are not in view.

 - Story 5: As a developer, I want to have the option to disable and enable the animation of the transition of the tabs' contents.
 - Story 6: As a developer, I want to template the tab header with a suffix icon to let the user "Close" that tab (closing tab is application logic).
 - Story 7: As a developer, I want to be able to disable certain tabs.
 - Story 8: As a developer, I want to be able to set the number of displayed tab items.
 - Story 9: As a developer, I want to wrap long labels in the tab header to a second line. In case the text is too long it will overflow and it will not be fully visible (three points at the end).
 <!-- This is currently not supported -->
 <!-- 
 - Story 6: As a developer, I want to have two options when the tabs overflow of their container:
   * have scrollable tabs
   * have a dropdown icon that shows the hidden content
 - Story 7: As a developer, I want to hide tabs programmatically.
 - Story 9: As a developer, I want to be able to change the tab highlight position.
 - Story 10: As a developer, I want to be able to change the orientation of the tabs to horizontal or vertical.
 - Story 11: As a developer, I want to be able to change the icon position in the tab header - above/before/after the label.
 - Story 12: As a developer, I want to set the active tab indication line to be positioned either at the top or at the bottom of the tab header item. -->

**End-user stories:**

 - Story 1: As an end-user, I want to navigate between the tab items upon tab header click.
 - Story 2: As an end-user, I want to navigate by scrolling to tabs that are out of view when they are too many to fit the parent container. 
 - Story 3: As an end-user, I want to have customized tab headers e.g. with a label, an icon, both, close button.
 - Story 4: As an end-user, I want to be able to visually differentiate active, inactive, and disabled tabs.
 - _Story 5: As an end-user, I want to be able to view tabs in a horizontal or vertical direction.(Not supported)_
 - Story 6: As an end-user, I want to be able to close tabs removing their header from the parent container (application logic).

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**

3.1. End-User Experience 

The default dimensions of the tabs are as follows:

Width minimum and maximum (inclusive of padding)

    Maximum (whichever fits and is smaller): 360dp or (the value of view size minus 56dp)
    Minimum: 160dp for larger views, 90dp for smaller views

Height

    48dp when content is only icon, only text, or horizontal stack of text and icon
    72dp when content is icon and text stacked vertically

Alignment

    Centered, start, or end
![](https://i.ibb.co/GMBgvx9/alignment-tabs.png)

    Justify

![](https://i.ibb.co/ry0tBhk/Fluid-Tab-Type-text-only-with-all-states.png)


**Scrollable Tabs**:
As the tab headers overflow the tabs container, a designated area appears at the start and at the end of the tabs container. This visually pushes the first tab thus causing a "jump" in case of resizing. The area at the start displays a disabled arrow, and at the end, it has an arrow pointing to the end. After a scroll, the first area is populated with an arrow pointing at the start. 

In case of a selection of a partially visible tabs item, the tabs pre-scroll so that the latter is seen fully visible. 

The scroll's range is done in pixels.

Icons

![](https://i.ibb.co/Gdc29wR/Tabs-icon-only.png)

Text and icon stacked vertically

![](https://i.ibb.co/PjVd0sB/Tabs-text-and-icon-stacked-vertically.png)

Content-fit Type - text and icon stacked horizontally

![](https://i.ibb.co/mNBQ9Dz/Content-fit-Tab-Type-text-and-icon-stacked-horizontally.png)

Tabs with a suffix - close button

![](https://i.ibb.co/N3Qtrwh/Tabs-suffix-close-button.png)

_Active tab indication line positioned at the top (Not supported)_

![](https://i.ibb.co/D5pX6fL/Tabs-indication-line-at-the-top.png)

Wrapped long label to a second line

![](https://i.ibb.co/7GTV2xT/Tabs-second-line-text.png)

_Vertical orientation (Not supported)_

![](https://i.ibb.co/WnRsDQF/Tabs-vertical-orientation.png)

_A dropdown (show more) button that shows the hidden content (Not supported)_

![](https://i.ibb.co/HLZLpqS/Tabs-dropdown-icon.png)

3.2. Developer Experience 

- The developer should be able to add multiple tab items. 
- The developer should be able to specify the tab header alignment (start, end, center, justify).  
- The developer should be able to set enable/disable state to tabs items.
- Tabs component should provide its current selected tab item and its index.

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

Tabs with Automatic Activation
https://www.w3.org/TR/wai-aria-practices-1.1/examples/tabs/tabs-1/tabs.html

|Keys|Description|
|----|-----------|
| Tab | When the focus moves into the tab list, places focus on the active tab element. When the tab list contains the focus, moves focus to the next element in the tab sequence, which is the tab content element|
| Right Arrow | Moves focus to the next tab. If focus is on the last tab, moves focus to the first tab. Activates the newly focused tab.|
|Left Arrow| Moves focus to the previous tab. If focus is on the first tab, moves focus to the last tab. Activates the newly focused tab.|
|Home| 	Moves focus to the first tab and activates it.|
|End |	Moves focus to the last tab and activates it.|

3.5. API

### IgxTabsComponent

#### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
| `selectedIndex` | Gets/sets the index of the selected tab. | `number` |  | 
| `selectedItem` | Gets the selected tab item component. | `IgxTabItemDirective` |  |  
| `tabAlignment` | Gets/sets the tab header alignment. By default, the it is `start` and the tab item width is sized to its content in the range of min/max width and is start aligned. When `justify` is set, all tabs have equal size to fit the view port. | `IgxTabsAlignment` | `start` | `start \| end \| center \| justify` |
| `disableAnimation` | Enables/disables the animation for transition of the contents of the tabs. | `boolean` | `false` |

#### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| `selectedIndexChange` | Emitted when the selected index changes. | no | index: number |
| `selectedIndexChanging` | Emitted when the selected index is about to change. | yes | { owner: IgxTabsDirective, cancel: boolean, oldIndex: number, newIndex: number } |
| `selectedItemChange` | Emitted when the selected tab item changes. | no | { owner: IgxTabsDirective, oldItem: IgxTabItemDirective, newItem: IgxTabItemDirective } |

### IgxTabItemComponent

#### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
| `selected` | Gets/sets whether the tab item is selected. | boolean | `false` |  |
| `disabled` | Gets/sets whether the tab item is disabled. | boolean | `false` |  |

### IgxTabHeaderComponent
_(No public API)_

### IgxTabContentComponent
_(No public API)_

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

- Roles:
	- Tabs has `tabs` role.
	- Tab content has `tabpanel` role.
	- Tab header has `tab` role.
    - Tab headers container has `tablist` role.
- Attributes: 
	- Include `aria-controls` on the tab header to link it to its content.
    - Include `aria-labelledby` on the tab content to link it to its header.
	- Include `aria-selected` on the tab header.

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
- https://material.io/guidelines/components/tabs.html 
- https://material.angular.io/components/tabs/overview 

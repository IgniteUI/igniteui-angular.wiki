# Splitter Specification 

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
4. [Functionality](#functionality)
    1. [User Interface](#user-interface)
    2. [Developer exprerience](#dev)
    4. [API](#api)
5. [Acceptance criteria](#acceptance)
6. [Accessibility](#accessibility)
7. [Internationalization](#i18n)
8. [Assumptions and Limitations](#assumptions-and-limitations)
9. [Test Scenarios](#test-scenarios)
10. [References](#references)

- [ ] Konstantin Dinev | Date:
- [x] Radoslav Mirchev | Date: 09-Apr-2020
- [ ] Stefan Ivanov | Date:

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Stefan Ivanov   | Mar 11, 2020      | Initial draft           |
| 0.2       | Damyan Petev    | Apr 13, 2020      | API revision, ARIA      |


## <a name='revision-history'>2. Overview</a>
The Splitter component provides a framework for a simple layout splitting the view horizontally or vertically into multiple smaller areas called panes.

## <a name='user-stories'>3. User Stories</a>

### <a name='end-user-stories'>End User Stories</a>
As an end-user I want to:
* see two or more content areas side by side with a divider between them e.g. a design surface and its corresponding code view
* resize the panes by dragging the splitter element
* focus the splitter element via the keyboard
* use the keyboard to resize the split panes
* scroll the content if it doesn't fit in the pane in horizontal, vertical, or in both directions
* collapse and expand panes

### <a name='developer-stories'>Developer Stories</a>
As a developer I want to:
* provide arbitrary content that is rendered in a splitter's pane
* create a splitter that lays out panes horizontally or vertically determined by an orientation property
* have the vertical splitter layout to respect the right-to-left support that certain cultures may require
* define a default size for each pane
* define a min and max values for the width and height of a pane
* specify a pane as not resizable, which would not allow the user to drag its handle
* specify if a pane is not collapsible, which would remove the collapse buttons for the user (P2)
* nest a splitter in another splitter's pane
* have right-to-left support out of the box

## <a name='functionality'>4. Functionality</a>

### <a name='user-interface'>User Interface</a>

**Design Hands-Off:**

A splitter with a vertical orientation and two panes, where the right one contains scrollable content and shows a scroll bar. On both sides of the drag handle for the splitter separator, there are icons for collapsing the pane to the right/left.
![Splitter with design to the left and code view to the right](https://i.ibb.co/7gn6p94/Dark-Panels.png)
![Splitter with the left pane collapsed](https://i.ibb.co/vjYgQW2/Dark-Collapsed.png)
![Light theme of a collapsed splitter](https://i.ibb.co/RPKWdCH/light.png)

On hover over the splitter, its indicator changes for the dark theme from grays 800 without alpha channel to grays 500 without alpha channel and for light theme from grays 200 without alpha channel to white. If the user hovers above the expand/collapse icons and their extended target area then only the icon fill color will change in a similar fashion, the splitter drag indication will remain in its normal state.

The splitter and its icons will have an extended target area that will make it easier for interacting with them e.g. if the splitter is 4px wide the interactive area will extend 4px to the left and 4 px to the right. The mouse cursor will change accordingly to indicate resize for the whole splitter except for the expand/collapse icons over which a hand cursor will be shown.

## <a name='dev'> Developer exprerience </a>

### Initialization

Initializing an `igxSplitter` is done through a tag of its own `igx-splitter`. Inside it multiple panes can be defined via the `igx-splitter-pane` tag. The content of the pane is templatable and will be rendered in its own resizable containers. 

```html
  <igx-splitter>
        <igx-splitter-pane>
            ...
        </igx-splitter-pane>
        <igx-splitter-pane>
            ...
        </igx-splitter-pane>
    </igx-splitter>
```
More than two splitter panes can be defined under a single igx-splitter.

You can nest splitter components to create a more complex layout inside a splitter pane. For example:

```html
  <igx-splitter>
        <igx-splitter-pane>
            <igx-splitter>
                 <igx-splitter-pane>
                    ...
                </igx-splitter-pane>
                <igx-splitter-pane>
                    ...
                </igx-splitter-pane>
            </igx-splitter>
        </igx-splitter-pane>
        ...
    </igx-splitter>
```

The splitter can be vertical or horizontal, which is defined by the `type` Input. The default is `Vertical`.

The splitter is initially collapsible and the default value of the `nonCollapsible` Input is `false`. You can make the splitter component nonCollapsible by setting the `nonCollapsible` Input to `true`:

```html
    <igx-splitter [nonCollapsible]='true'>
        <igx-splitter-pane>
            ...
        </igx-splitter-pane>
    </igx-splitter>
```

The splitter can be vertical or horizontal, which is defined by the `type` Input. The default is `Vertical`.

## <a name='api'> API </a>

### Inputs

- `igxSplitter`

    | Name | Description | Type
    |----|----|----|
    | type | The `igxSplitter` type - can be Horizontal (default) or Vertical. | SplitterType |
    | nonCollapsible | The `igxSplitter` nonCollapsible input - can be false (default) or true. | boolean |

- `igxSplitterPane`

    | Name | Description | Type
    |----|----|----|
    | size | Gets/Sets the size of the pane. | string |
    | minSize | Gets/Sets the minimum allowed size of the current pane. Resizing beyond it is not allowed. | string |
    | maxSize | Gets/Sets the maximum allowed size of the current pane. Resizing beyond it is not allowed. | string |
    | resizable | Sets/Gets if the pane allows resizing. Disabling this will cause the cursor style to no longer change on hover (P2) | boolean |
    | collapsible (P2) | Sets/Gets if the pane can be collapsed. If disabled, buttons on the splitter bar are no longer available. | boolean |
    | collapsed | Sets/Gets if the pane is collapsed | boolean |

### Methods

- `igxSplitterPane`

    | Name | Description | Return type | Parameters |
    |----|----|----|----|
    | toggle | Toggles pane visibility. | void | - |


### Outputs

- `igxSplitter`
    | Name | Description | Cancelable | Arguments |
    |----|----|----|----|
    | resizeStart | Emits when pane resizing starts. |   false   |    ISplitterBarResizeEventArgs |
    | resizing | Emits while panes are being resized. |   false   |    ISplitterBarResizeEventArgs |
    | resizeEnd | Emits when pane resizing ends. |   false   |    ISplitterBarResizeEventArgs |

- `igxSplitterPane`

    | Name | Description | Cancelable | Arguments |
    |----|----|----|----|
    | onToggle | Emits when pane visibility is toggled |   false   |    IgxSplitterPaneComponent |



## <a name='acceptance'>5. Acceptance criteria </a>

A

## <a name='accessibility'>6. Accessibility </a>

### <a name='keyboard'>6.1 Keyboard Navigation </a>

| Key           | Result                                                                     |
| ------------- | -------------------------------------------------------------------------- |
| Arrow up      | Move the splitter element 10 px up                                         |
| Arrow down    | Move the splitter element 10 px down                                       |
| Arrow left    | Move the splitter element 10 px left                                       |
| Arrow right   | Move the splitter element 10 px right                                      |
| Ctrl + Arrow  | Expand/Collapse a pane with regard to the direction indicated by the arrow |


### <a name='aria'>6.2 ARIA Support </a>
https://www.w3.org/TR/wai-aria-1.1/#separator

https://www.w3.org/TR/wai-aria-practices-1.1/#windowsplitter

https://github.com/w3c/aria-practices/issues/129

The splitter bar has:
- role=separator
- tabindex (focusable) only if resizable/collapsible
- aria-orientation=horizontal(default)|vertical
- [?] Potentially `aria-value<now|min|max>` if those are at all feasible
- [?] May consider giving panes a label to be used as `aria-labelledby` for the bar

> Note:
> https://www.w3.org/WAI/ARIA/1.0/examples/splitter/splitter appears outdated/broken and the pattern design update per the issue above is not finalized, so will ignore further options for now (e.g. expanded state no longer in newer patter).

## <a name='i18n'>7. Internationalization </a>

### <a name='rtl'>7.1 RTL Support </a>

A

## <a name='assumptions-and-limitations'>8. Assumptions and Limitations </a>

A

## <a name='test-scenarios'>9. Test Scenarios </a>

### Automation

#### Initial view

* Should allow defining a vertical/horizontal splitter with panes.
* Should allow defining nested splitters.


#### Interaction

* Should allow resizing the panes using the spliiter bar via drag.
* Should allow collapsing/expading panes via the splitter bar buttons.


#### Keyboard Navigation/Interaction

While focus is on the splitter bar:

* Should allow moving the splitter bar left/right/up/down via the arrow keys in order to resize the related panes.
* Should allow expanding/collapsing panes using CTRL+ arrow keys.


#### API <-> UI updates

* Should allow defining minSize/maxSize limit for a pane.
* Should prevent resize if pane is set to not be resizable.
* Should allow toggling a pane via the `togglePane` API method.
* Should emit `onPaneToggle` when pane is toggled.

#### Localization

* S
### Manual

* S

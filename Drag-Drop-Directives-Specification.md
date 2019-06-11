# IgxDrag/IgxDrop Directives Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
    * 3.1. [IgxDrag](#functionality-drag)
    * 3.2. [IgxDrop](#functionality-drop)
4. [API](#api)
    * 4.1. [IgxDrag](#api-drag)
    * 4.2. [IgxDrop](#api-drop)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [Test Scenarios](#testing)
    * 6.1. [Manual](#testing-manual)
    * 6.2. [Automation](#testing-automation)

## <a name='overview'>1. Overview</a>

`IgxDrag` provides a way to move an element by click and dragging it around. In combination with `IgxDrop` directive that specifies where element can be put it allows an element to be moved from one place to another.

## <a name='user-stories'>2. User Stories</a>
> **Elaborate more on the multi-faceted use cases**

As a developer, I want to:

* easily define an element can be dragged by using a directive on any element.
* easily define a drop area where a dragged element can be dropped on any element.
* an option to choose if element that can be dragged can move freely or it should stay at one place.
* have a preview element after dragging begins representing the original element and the original element to be kept in the DOM.
* easily use a custom preview element that is created from the drag directive after dragging starts.
* dynamically update the custom preview based on my provided template.
* hide the original element or easily use a placeholder for it after dragging starts.
* have elements inside dragged elements that should not trigger dragging and can be interacted with.
* be able to listen to events when the drag has started/ended, when clicked or when the preview element is being created.
* be able to listen to events when element has been dropped onto a drop area.
* provide specific data that the `igxDrag` carries so when a specific element is dropped it can be distinguished.

As an end user, I want to:

* be able to drag an element from one area to another area.
* be able to use either mouse or touch interaction to drag an element.
* have a clear indication when the dragging has started.
* have the dragged element in sync with the cursor when dragging.
* have elements that can be dragged around freely updating their position.
* have elements that can be dragged keep their original position until dragged onto a specific drop area.
* have smooth transition animations if dragged elements keep their original position or have specific new ones that don't align with the exact drop location

## <a name='functionality'>3. Functionality</a>

### <a name='functionality-drag'>3.1 IgxDrag</a>

### <a name='functionality-drop'>3.2 IgxDrop</a>

## <a name='api'>4. API</a>

### <a name='api-drag'>4.1. IgxDrag</a>

#### Inputs

| Name | Description | Type | Default value |
|------|-------------|------|---------------|
|  |  |  |  |

#### Outputs

| Name | Description | Cancelable | Parameters |
|------|-------------|------------|------------|
|  |  |  |  |

### <a name='api-drop'>4.2. IgxDrop</a>

#### Inputs

| Name | Description | Type | Default value |
|------|-------------|------|---------------|
|  |  |  |  |

#### Outputs

| Name | Description | Cancelable | Parameters |
|------|-------------|------------|------------|

|  |  |  |  |
## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
| Assumptions | Limitation Notes |
|-------------|------------------|
| | |

## <a name='testing'>6. Test Scenarios</a>

### <a name='testing-manual'>6.1. Manual</a>

### <a name='testing-automation'>6.2. Automation</a>


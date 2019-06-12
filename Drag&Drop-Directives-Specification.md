# IgxDrag/IgxDrop Directives Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
    * 3.1. [Drag](#functionality-drag)
    * 3.2. [Drop](#functionality-drop)
4. [API](#api)
    * 4.1. [IgxDrag](#api-drag)
    * 4.2. [IgxDrop](#api-drop)
    * 4.3. [IgxDragGhost](#api-ghost)
    * 4.4. [IgxDragPlaceholder](#apit-placeholder)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [Test Scenarios](#testing)
    * 6.1. [Manual](#testing-manual)
    * 6.2. [Automation](#testing-automation)

## <a name='overview'>1. Overview</a>

`IgxDrag` provides a way to move an element by click and dragging it around. In combination with `igxDrop` directive that specifies where element can be put it allows an element to be moved from one place to another.

## <a name='user-stories'>2. User Stories</a>
> **Elaborate more on the multi-faceted use cases**

As a developer, I want to:

* easily define an element can be dragged by using a directive on any element.
* easily define a drop area where a dragged element can be dropped on any element.
* specify if element that can be dragged and moved freely.
* specify if a ghost element should be rendered after dragging begins representing the original element and the original element should keep its original position.
* easily use a custom ghost element that is created from the drag directive after dragging starts.
* provide a way to set where the default/custom ghost should be rendered (what it's parent element should be).
* ? dynamically update the custom ghost based on my provided template
* hide the original element or easily use a placeholder for it after dragging starts.
* have elements inside dragged elements that should not trigger dragging and can be interacted with.
* be able to listen to events when the drag has started/ended, when clicked or when the preview element is being created.
* be able to listen to events when element has been dropped onto a drop area.
* provide specific data that the `igxDrag` carries so when a specific element is dropped it can be distinguished.
* set new position in the DOM for the `igxDrag` instanced element and have animation that transitions to that new location.
* have ability to customize the animations applied to the `igxDrag` element when interacting with it


As an end user, I want to:

* drag an element around freely and it keeping its position on release.
* drag an element around and it rendering a ghost element that is placed under the pointer when dragging around.
* drag an element from one area to another area by both possible ways of dragging.
* use either mouse or touch interaction to drag an element.
* have a clear indication when the dragging has started.
* be able to click the draggable elements.
* have some room of error when clicking on an element so it doesn't start dragging immediately.
* have smooth transition animations if dragged elements keep their original position or have specific new ones that don't align with the exact drop location

## <a name='functionality'>3. Functionality</a>

### <a name='functionality-drag'>3.1 Drag</a>

The `igxDrag` directive can be instantiated on any type of element. It can be used on its own without depending on the `igxDrop`. It should provide enough functionality so the user could determine where it has been released and so implements a custom logic.

Specific data can be stored inside the `igxDrag` for various purposes like identifying it among other draggable elements and etc. It can be specified by assigning it on the initialization tag `[igxDrag]` or by using the `data` input where it is stored:

```html
<div [igxDrag]="myData">Drag me!</div>
```

By default the dragging would not start immediately in order to provide some room for error as well as not interrupt if the user wants to click the element instead. By default the default tolerance is `5px` in any direction and if it is exceeded then the dragging would start. This can be configured using the `dragTolerance` input.

#### Default Dragging

The default dragging logic for the `igxDrag` provides basic dragging ability which means that it can freely move an element around by click and hold and when released it will keep its position where it was dragged.

#### Dragging with ghost element

If the `renderGhost` input is set to `true` the base element the `igxDrag` directive is initialized will keep its position and a ghost will be rendered under the user pointer once the dragging starts. While still holding and moving the ghost created will move along the user pointer instead of the base element.

* *Customizing the ghost*

    The ghost element by default is a copy of the base element the `igxDrag` is used on. It can be customized by providing a custom template using the `*igxDragGhost` directly on the desired element or using `igxDragGhost` onto a `<ng-template>` element. It can be done the following way:

    ```html
    <div [igxDrag]="'Dolphin'">
        Drag me!
        <div *igxDragGhost>I can fly!</div>
    </div>
    ```

    or 

    ```html
    <div [igxDrag]="'Dolphin'">
        Drag me!
        <ng-template igxDragGhost>
            <div>I can fly!</div>
        </ng-template>
    </div>
    ```

* *Customizing the base*

    Since when using a ghost element leaves us with the base element being still rendered at its original location we can hide it by setting the `hideBase` input or by completely replacing it by a placeholder.
    The base placeholder can be specified via a template the same way as the ghost by using the `*igxDragPlaceholder`:


    ```html
    <div [igxDrag]="'Dolphin'">
        Drag me!
        <div *igxDragPlaceholder>Pewww!</div>
    </div>
    ```

    or 

    ```html
    <div [igxDrag]="'Dolphin'">
        Drag me!
        <ng-template igxDragPlaceholder>
            <div>Pewww!</div>
        </ng-template>
    </div>
    ```

#### Animations

### <a name='functionality-drop'>3.2 Drop</a>

## <a name='api'>4. API</a>

### <a name='api-drag'>4.1. IgxDrag</a>

#### Inputs

| Name | Description | Type | Default value |
|------|-------------|------|---------------|
| `data` | Sets information to be stored in the directive. | any | undefined |
| `dragTolerance` | The amount of pixes the user need to move before the dragging starts and the preview is rendered. | number | 5 |
| `renderGhost` | Sets if the when the dragging of the element start a ghost should be rendered under the pointer and the original element kept where it is positioned. | boolean | false |
| `hideBase` | Sets if the base element when a drag ghost is created should hide. Will working only in conjunction with the `renderGhost` input. | boolean| false |

#### Outputs

| Name | Description | Cancelable | Parameters |
|------|-------------|------------|------------|
| `onDragStart` | Event triggered when the dragging starts. | true | owner, originalEvent, startX, startY, pageX, pageY |
| `onDragEnd` | Event triggered when dragging ends and the element is released. | false | owner, originalEvent, startX, startY, pageX, pageY, dropped, dropTarget |
| `onGhostCreated` | Event triggered right before the ghost element is created | false | owner, originalEvent, ghostDirective |
| `onGhostDestroyed` | Event triggered right before the ghost element is destroyed | false | owner, originalEvent, ghostDirective |

### <a name='api-drop'>4.2 IgxDrop</a>

#### Inputs

| Name | Description | Type | Default value |
|------|-------------|------|---------------|
| `data` | Sets information to be stored in the directive. | any | undefined |

#### Outputs

| Name | Description | Cancelable | Parameters |
|------|-------------|------------|------------|
| `onDragEnter` | Event triggered once an `IgxDrag` instanced element enters the boundaries of the drop area. Similar to *MouseEnter*. | false | originalEvent, owner, dragRef, startX, startY, pageX, pageY, offsetX, offsetY |
| `onDragOver` | Event triggered when an `IgxDrag` instanced element moves inside the boundaries of the drop area similar to *MouseOver*. | false | originalEvent, owner, dragRef, startX, startY, pageX, pageY, offsetX, offsetY |
| `onDragLeave` | Event triggered once an `IgxDrag` instanced element leaves the boundaries of the drop area. Similar to *MouseLeave*.  | false | originalEvent, owner, dragRef, startX, startY, pageX, pageY, offsetX, offsetY |
| `onDragDrop` | Event triggered once an `IgxDrag` instanced element inside the drop area is released. | false | originalEvent, owner, dragRef, startX, startY, pageX, pageY, offsetX, offsetY |

#### <a name='api-ghost'>4.3 IgxDragGhost</a>

#### Inputs

| Name | Description | Type | Default value |
|------|-------------|------|---------------|
| `host` | Set the parent element of the ghost to which it will be attached to. | HTMLElement, ElementRef | null |

#### Properties

| Name | Description | Type |
|------|-------------|------|
| `elementRef` | Contains the reference to the ghost element when rendered. | ElementRef |

#### Outputs

| Name | Description | Cancelable | Parameters |
|------|-------------|------------|------------|
| `onCreate` | Event triggered after it has been created | false | owner, dragRef, originalEvent |
| `onDestroy` | Event triggered right before being destroyed | false |  owner, dragRef, originalEvent |

#### <a name='api-placeholder'>4.4 IgxDragPlaceholder</a>

#### Inputs

| Name | Description | Type | Default value |
|------|-------------|------|---------------|
| - | - | - | - |

#### Properties

| Name | Description | Type |
|------|-------------|------|
| `elementRef` | Contains the reference to the placeholder element when rendered. | ElementRef |

#### Outputs

| Name | Description | Cancelable | Parameters |
|------|-------------|------------|------------|
| `onCreate` | Triggered after it has been created | false | owner, dragRef, originalEvent |
| `onDestroy` | Triggered right before being destroyed | false | owner, dragRef, originalEvent |


## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>
| Assumptions  | Limitation Notes |
|--------------|------------------|
| Drag/Drop on iOS 11.0 and earlier | Due to missing implementation of vital document functions that the `IgxDrag` uses in iOS 11.0 and the combination of `IgxDrag` with `IgxDrop` would not work. `IgxDrag` on its own should still work. |

## <a name='testing'>6. Test Scenarios</a>

### <a name='testing-manual'>6.1. Manual</a>

### <a name='testing-automation'>6.2. Automation</a>

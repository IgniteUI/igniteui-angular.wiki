# Action Strip Component Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)
7. [Test plan](#test-plan)

## Revision History

| Version | User             | Date              | Notes                                     |
|--------:|------------------|-------------------|-------------------------------------------|
| 0.1     | Konstantin Dinev | March 23, 2020    | Initial Draft                             |
| 0.2     | Stefan Ivanov    | April 02, 2020    | Adding stories and design                 |

## <a name='overview'>1. Overview</a>

### Objectives
The `igx-action-strip` provide templatable area for one or more actions.

## <a name='user-stories'>2. User Stories</a>

### End-User Stories

#### As an end-user, I want to:
* be able to trigger contextual actions upon hovering and arbitrary element e.g. a list item, a grid row or cell
* be able to show a menu/drop-down with actions from a "more" action when the number of actions is too large
* have a clear visual indication about the context that actions are shown for

### Developer Stories

#### As a developer, I want to
* show contextual actions upon user hovering/selecting and arbitrary element
* define a horizontal or vertical layout of the actions and the strip
* have my action strip layout respect display densities i.e. for comfortable 24px till action strip border and 12px between actions; for cosy 16px till action strip border and 8px between actions; for compact 12px till action strip border and 4px between actions
* show a single action that opens a dropdown with all actions defined for the strip

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience

For the end-user, the action strip should be a container, overlaying its parent container, and displaying action buttons with action applicable to the parent component the strip is instantiated or shown for.
![Action strip in icons and dropdown mode and display densities](https://i.ibb.co/qDNC5h8/Action-Strip.png)

3.2. Developer Experience

Creating an action strip component is as easy as:

```html
<igx-action-strip #actionstrip>
  <igx-icon (click)="doSomeAction()"></igx-icon>
</igx-action-strip>
```

The action strip should be some predefined actions for the major components we anticipate the strip to be used with. Example would be the grid and editing, or pi. This is how the action strip would be defined for a particular cell. In this case the action strip will be always visible.

```html
<igx-grid *ngFor="let group of groups"
          #grid1
          class="group-grid"
          [cellSelection]="'none'"
          [data]="group.Participants"
          showToolbar="true"
          [toolbarTitle]="group.Name">

  <igx-column #column1 field="Team" header="Отбор" width="20%">
    <ng-template igxCell let-value>
      <igx-avatar igxListThumbnail
                  [src]="value.TeamAvatar"
                  [initials]="value.TeamName"
                  roundShape="true">
      </igx-avatar>
      <span>{{ value.TeamName }}</span>

      <igx-action-strip #actionstrip>
        <igx-icon (click)="doSomeAction(column1)"></igx-icon>
        <igx-grid-pinning-actions [grid]="grid1"></igx-grid-pinning-actions>
      </igx-action-strip>
    </ng-template>
  </igx-column>
</igx-grid>
```

If we want to instantiate the action strip on a row, then we would have to reference it in the column template. We need to define what events it would be shown and hidden on, and also need to pass the context of the particular column and row the action strip is active for. In this case the action strip will be shown on hovering a cell in the particular row, and hidden on moving the mouse outside the cell.

```html
<igx-grid *ngFor="let group of groups"
          #grid1
          class="group-grid"
          [cellSelection]="'none'"
          [data]="group.Participants"
          showToolbar="true"
          [toolbarTitle]="group.Name">

  <igx-column field="Team" header="Отбор" width="20%">
    <ng-template igxCell let-value let-cell>
      <div (mouseover)="actionstrip.show(cell)"  (mouseout)="actionstrip.hide()">
        <igx-avatar igxListThumbnail
                    [src]="value.TeamAvatar"
                    [initials]="value.TeamName"
                    roundShape="true">
        </igx-avatar>
        <span>{{ value.TeamName }}</span>
      </div>
    </ng-template>
  </igx-column>

  <igx-action-strip #actionstrip>
    <igx-icon (click)="doSomeAction()"></igx-icon>
    <igx-grid-editing-actions [grid]="grid1"></igx-grid-editing-actions>
    <igx-grid-pinning-actions [grid]="grid1"></igx-grid-pinning-actions>
  </igx-action-strip>
</igx-grid>
```

3.3. Integration scenarios

### Grid context

#### Grid Cell context
* Edit cell
* Pin/Unpin row
* Edit row
* Delete row
* Pin/Unpin column
* Show/Hide column

#### Grid Row context
* Pin/Unpin row
* Edit row
* Delete row

### List Item context
* Edit item
* Move item
* Delete item

3.4. Keyboard Interaction


3.5. API
### Properties

1. `X`

   | Name            | Description                                       | Type                        | Default value |
   |-----------------|---------------------------------------------------|-----------------------------|---------------|
   | | | | |

### Methods

1. `X`

   | Name     | Description                | Return type                                       | Parameters           |
   |----------|----------------------------|---------------------------------------------------|----------------------|
   | | | | |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| | | | |

3.6. Samples

1. Create a sample 

## <a name='aria-support'>4. ARIA Support</a>
The component gets the corresponding aria attributes
*  attribute

## <a name='references'>5. References</a>
[igxGrid Row Pinning Feature](https://github.com/IgniteUI/igniteui-angular/wiki/Row-Pinning)
[igxActionStrip Issue](https://github.com/IgniteUI/igniteui-angular/issues/6941)

## <a name='test-plan'>6. Test plan</a>

### Base tests:

1. Should be able to 

### Integration scenarios:

1. Dropdown: 
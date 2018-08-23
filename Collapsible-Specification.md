## Overview
The `IgxCollapsibleComponent` provides a way to display information in a toggleable way - 
 - compact *summary* view containing title and description and
 - expanded *detail* view containing additional content in addition to the *summary* header.

## Objectives


## User Stories 
### Developer
As a developer I want:

### End user
As an end user I want:

## Acceptance criteria 
N/A

## Functionality
The `IgxCollapsibleComponent` allows full configuration of the content shown in the control.
### API
#### IgxCollapsible
##### Properties 
| Name | Type | Description | Default |
|:-- |:-- |:-- |:-- |
| `id` | `string` | The unique id of the control | `igx-collapsible-0` |
| `cssClass` | `string` | If the controll applies a css class. Set to \`\` to omit | `igx-collapsible` |

##### Input
|Name |Type | Description | Default |
|:---|:--|:--|:--|
| `collapsed` | `boolean` | Should the contents of the control be hidden | `true` |
| `disabled` | `boolean` | Should the control respond to user interraction | `false` |
| `headerButtons`* | `boolean` | Should the expand/collapse icon be displayed  | `true` |
| `animationSettings` | `{ openAnimation: AnimationMetadata, closeAnimation: AnimationMetadata }` | What animations should be played when expand/collapse is triggered | `{ openAnimation: slideIn, closeAnimation: slideOut }` | 
| `ariaLabelledBy`| `string` | Aria Support. Id of control that labels component | `""` |

##### Outputs
|Name |Emits | Description |
|:--|:--|:--|
| `onCollapsed` | `{}` | Emitted when `collapse()` finishes |
| `onExpanded` | `{}` | Emitted when `expanded()` finishes |

##### Methods
|Name |Signature | Description |
|:---|:--|:--|
| `collapse` | `() => void` | Collapses the control |
| `expand` | `() => void` | Exands the control |
| `toggle` | `() => void` | Toggles the control |

#### Directives
| Name | Selector | Description |
|:-- |:-- |:-- |
| `IgxCollapsibleBody`* | `igx-collapsible-body` | Marks the content of the component |
| `IgxCollapsibleHeader`* | `igx-collapsible-header` | Marks the header of the component | 

#### IgxCollapsibleHeader
##### Properties
| Name | Type | Description | Default |
|:-- |:-- |:-- |:-- |
| `id` | `string` | The unique id of the control | `igx-collapsible-0` |
| `collapsbile` | `IgxCollapsibleComponent` | The control the header belongs to | N/A |

##### Inputs
|Name |Type | Description | Default |
|:---|:--|:--|:--|
| `ariaLabelledBy`| `string` | Aria Support. Id of control that labels component | `collapsible.id` |

##### Outputs
|Name |Emits | Description |
|:--|:--|:--|
| `onInterraction` | `{ event: Event }` | Emitted on user interraction with the component header |

#### Directives
| Name | Selector | Description |
|:-- |:-- |:-- |
| `IgxCollapsibleTitle`* | `igx-collapsible-title` | Marks the title of the component header |
| `IgxCollapsibleDescription`* | `igx-collapsible-description` | Marks the description of the component header |

### End User Experience 


### Developer Experience


### User Interface 


## ARIA support
## Known Issues and Limitations
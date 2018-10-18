# Advanced Filter Dialog Specification 

### Contents

1. [User Stories](#user-stories)
2. [Functionality](#functionality)
3. [Test Scenarios](#test-scenarios)


### Objectives

Advanced Filter Dialog provides means for creating and editing complex filtering logic. 

## <a name='user-stories'>1. User Stories</a>



### 1.1. Developer

* As a developer, I want to be able to open/close the Advanced Filter Dialog programmatically.

* As a developer, I want to be able to define the initial state of the Advanced Filter Dialog expressions tree.
 
* As a developer, I want to be able to clear the applied filtering expression programmatically.


 
### 1.2. End user

* As an end user, I want to be provided with a convenient end-user interface for creating and editing complex filtering expressions that contain multiple filter conditions.

* As an end user, I want to be able to add or remove filter conditions interactively.

* As an end user, I want to be able to edit a filter condition. I want to be able to specify column field, filtering condition and filter value for each condition. All this should be achieved interactively.

* As an end user, I want to be able to group conditions interactively. I want to be able to clear a group interactively.
* As an end user, I want to be able to interactively select the logical operation (AND, OR) that will combine the conditions into groups.
* As an end user, I want to be able to view the applied filtering expression in a readable format.
* As an end user, I want to be able to clear the applied filtering expression.


## <a name='functionality'>2. Functionality</a>

### 2.1. End User Experience 

The user journey starts from Idle state where no filter are applied on the Advanced filter dialog. Note that below is presented only the dialog window.

**1. Idle state**
<a href="https://ibb.co/myRQff"><img src="https://thumb.ibb.co/myRQff/Step-1.png" alt="Step-1" border="0"></a>
When entering the advanced filter dialogue (AFD) by default:
- the selected filter type is Single filter; if the user wants to change this, he has to edit the Filter type selector by Shift+tab or navigates using mouse
- the dropdown for Column selection is focused and first Column is selected; the type of values that belong to the selected column define the condition types in the next input; at least one column have to be selected; 

The selected column(s) name(s) have to appear in the placeholder after selection.

**2. Select condition**
<a href="https://ibb.co/hHzHvf"><img src="https://thumb.ibb.co/hHzHvf/2-Condition-selector.png" alt="2-Condition-selector" border="0"></a>
After confirming column(s) selection, the user moves by clicking TAB to the next input where first he has to select condition type from the dropdown menu. 

**3. Type input value**
<a href="https://ibb.co/dnE6o0"><img src="https://thumb.ibb.co/dnE6o0/3-Input-value.png" alt="3-Input-value" border="0"></a>
After confirming condition selection, the focus moves on the input value. When the user starts typing, after the first character typed, a selected chip appears below in the chip area. This selected chip indicates Condition type, the typed value so far and the column(s), on which this condition will apply. When typing, the chip extends/shrinks because of adding/erasing characters. 
In addition, the input goes to focus state. After the first character typed, X icon appears in the right end of the input which is used to remove the typed value.

**4. Add second single filter**
<a href="https://ibb.co/e7xUaf"><img src="https://thumb.ibb.co/e7xUaf/4-Add-second-filter.png" alt="4-Add-second-filter" border="0"></a>
<a href="https://ibb.co/m1YwML"><img src="https://thumb.ibb.co/m1YwML/5-Condition-selector.png" alt="5-Condition-selector" border="0"></a> <a href="https://ibb.co/iZ6i1L"><img src="https://thumb.ibb.co/iZ6i1L/6-Input-value.png" alt="6-Input-value" border="0"></a>
After finishing and confirmation of the input value, the focus moves again on the columns selector dropdown. The scenario from now on is the same. The only difference is that the second filter-chip appears together with AND/OR selector which connects both chips. Initially 

**5. 

### 2.2. Developer Experience 


### 2.3. User Interface

### 2.4. API

### Inputs
 

   | Name            | Description                                       | Type                        |
   |-----------------|---------------------------------------------------|-----------------------------|
   |                 |                                                   |                             |


### Methods

   | Name        | Description                | Return type                                     | Parameters           |
   |-------------|----------------------------|-------------------------------------------------|----------------------|
   |             |                            |                                                 |                      |

### Outputs

|Name             | Description               | Cancelable                                      | Arguments            |
|-----------------|---------------------------|-------------------------------------------------|----------------------|
|                 |                           |                                                 |                      |



## <a name='user-stories'>3. Test Scenarios </a>









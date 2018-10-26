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
When entering the advanced filter dialogue (AFD) by default:
- the selected filter type is SINGLE FILTER; if the user wants to change this, he has to edit the Filter type selector by Shift+tab or navigates using mouse
<a href="https://ibb.co/eEtfiA"><img src="https://thumb.ibb.co/eEtfiA/4.jpg" alt="4" border="0"></a>

- the dropdown for Column selection is focused and first Column is selected; the type of value that belongs to the selected column define the condition types in the next input (e.g. boolean, number etc); at least one column have to be selected; 

The selected column(s) name(s) have to appear in the placeholder after selection.
<a href="https://ibb.co/j3DhVq"><img src="https://thumb.ibb.co/j3DhVq/1.jpg" alt="1" border="0"></a>


**2. Select condition**
After confirming column(s) selection, the user moves by clicking TAB to the next input where first he has to select condition type from the dropdown menu. 
<a href="https://ibb.co/mBio3A"><img src="https://thumb.ibb.co/mBio3A/2.jpg" alt="2" border="0"></a>


**3. Type input value**
After confirming condition selection, the focus moves on the input value. When the user starts typing, after the first character typed, a chip in Selected state appears below in the chip area. This selected chip indicates Condition type, the Typed Value so far and the selected Column(s), on which this condition will apply. When typing, the chip extends/shrinks because of adding/erasing characters. 
After the first character typed, X icon appears in the right end of the input which is used to remove the typed value.
<a href="https://ibb.co/bHRY3A"><img src="https://thumb.ibb.co/bHRY3A/3.jpg" alt="3" border="0"></a>


**4. Add second single filter**
After finishing and confirmation of the input value, the focus moves again on the columns selector dropdown. The scenario from now on is the same. The only difference is that the second filter-chip appears together with AND/OR selector which connects both chips. Initially, the selector is set on AND, but if the user wants to change it, he can go manually or by SHIFT+TAB and change it from AND to OR.
<a href="https://ibb.co/cp2vGV"><img src="https://thumb.ibb.co/cp2vGV/5.jpg" alt="5" border="0"></a> - adding second chip



**5. Selection of Filter type (Single filter or filter expression)**
By default, single filter is being selected for filter type, but if the user wants to change it, he can navigate using with the keyboard or mouse and change it. There are two filter types - single filter and expression. In the dropdown menu are presented three options - create NEW SINGLE FILTER, START EXPRESSION and END EXPRESSION. If I, as an end user, select to add new expression filter, then I have to select START NEW EXPRESSION which will move one level deeper in the "tree view". There I, as an end user, can add more filter expressions (which would basically create multi-level filter expression) and/or add single filters. 
<a href="https://ibb.co/eEtfiA"><img src="https://thumb.ibb.co/eEtfiA/4.jpg" alt="4" border="0"></a>


**6. Selection of AND/OR condition type**
By default, AND is the selected condition type, but if the user wants to change it, he can use the keyboard or mouse to navigate and change it.
<a href="https://ibb.co/cp2vGV"><img src="https://thumb.ibb.co/cp2vGV/5.jpg" alt="5" border="0"></a>


**7. Actions within AFD**
We can see several new actions within AFD compared to Filtering row: 
- when I, as an end user, have built a multi-level "tree" filter, I have the option to collapse/expand different levels;
- I, as an end user, have the option to ungroup expression filter that contains other single filters and/or expression filters. If the user selects to ungroup an expression, then the child elements of the ungrouped expression moves one level up. Ungrouping items can be performed only in expanded view of an expression filter. If there are too many filters and/or filter expressions hidden in collapsed view which cannot be displayed horizontally within the viewport of the AFD, then an ... (indicating view more) appears. It just indicates that there are filters that are not displayed and it is not action icon;
- if the user selects more than one single filters in one and the same level, then a Snackbar (https://material.io/design/components/snackbars.html) appears asking the user whether he wants to group the selected filters. A single filter can be moved within or taken out of a group manually with drag & drop. Expression filter have to contain at least two single filters chips;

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









# Advanced Filter Dialog Specification 

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
4. [Functionality](#functionality)
    1. [User Interface](#user-interface)
    2. [Globalization/Localization](#globalization)
    3. [Navigation](#navigation)
    4. [API](#api)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [Test Scenarios](#test-scenarios)
8. [References](#references)

- [ ] Konstantin Dinev | Date:
- [ ] Radloslav Mirchev | Date:
- [ ] Stefan Ivanov | Date:

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Danail Marinov  | Oct 5, 2018      | Initial draft           |
| 0.2       | Danail Marinov  | Aug 1, 2019      | Update                  |

## <a name='revision-history'>2. Overview</a>
Advanced Filter Dialog provides means for creating and editing complex filtering logic. Through the Advanced Filtering (AF) can be created complex filters and group of filters holding operands. The set of operands depend on the type of the values in the column that filter is applied on.

## <a name='user-stories'>3. User Stories</a>

### <a name='end-user-stories'>End User Stories</a>
* As an end user, I want to be able to create groups of filters (expression) that are applied on selected grid columns. I want to be able to add interactively group of filters having predefined logical operation (AND, OR).
* As an end user, I want to be able to edit a filter condition: specifying column field, filtering operand and value for each filter. All this should be achieved interactively.
* As an end user, I want to be able to choose the type of operand based on the grid column type.
* As an end user, I want to be provided with a convenient end-user interface for creating and editing complex filtering expressions that contain multiple filters, spreading across and combining different data columns.
* As an end user, I want to be able to interactively select the logical operation (AND, OR) that will define the connection between filters and filter expressions.
* As an end user, I want to be able to add or remove filters interactively.
* As an end user, I want to be able to add or remove group of filters interactively.
* As an end user, I want to be able to group filters interactively. 
* As an end user, I want to be able to ungroup existing groups interactively.
* As an end user, I want to be able to ungroup filters have been grouped in expression (group of filters).
* As an end user, I want to be able to reorder filters and group of filters through drag and drop.
* As an end user, I want to have always exposed the name of the column on which the filter is applied on, the name of the filter operand applied and the typed filter value.
* As an end user, I want to have always exposed the logical operation (AND, OR) applied for group of filters.
* As an end user, I want to be able to perform selection on condition and group of conditions.
* As an end user, I want to be have exposed color code indication about the logical operation (AND, OR) applied for group of filters.
* As an end user, I want to be be able to insert filter or group of filters after selected filter or group of filters.
* As an end user, I want to be able to select multiple filter conditions. 
* As an end user, I want to have exposed contextual menu having meaningful actions when more than one filtering conditions are selected.
* As an end user, I want to be able to trigger Advanced Filtering Dialog from the grid toolbar.
* As an end user, I want to be able to clear all created filters within the Advanced Filtering. 
* As an end user, I want to be able to apply all created filters within the Advanced Filtering. 
* As an end user, I want to be able to close the Advanced Filtering Dialog discarding the created filters through Cancel button. 
* As an end user, I want to be able to quickly remove a filter condition using a clear icon in the filter chip.

### <a name='developer-stories'>Developer Stories</a>
* As a developer, I want to be able to open/close the Advanced Filter Dialog programmatically.
* As a developer, I want to be able to define the initial state of the Advanced Filter Dialog expressions tree.
* As a developer, I want to be able to clear the applied filtering expression programmatically.
* As a developer, I want to be able to specify the operands applicable for a grid column corresponding to the type of data of that column.
* As a developer I want to be able to programmatically set filtering conditions that override the default ones.
* As a developer I want to have preset option for the type of filters that I can apply on data (numeric, string, boolean).
* As a developer I want to create custom filtering conditions.
* As a developer I want to be able to set display density for the Advanced Filtering.


## <a name='functionality'>4. Functionality</a>

### End User Experience 
1. Advanced Filtering can be triggered from the action icon placed in the grid Toolbar.

<a href="https://ibb.co/GRzmxsW"><img src="https://i.ibb.co/GRzmxsW/1-AF.png" alt="1-AF" border="0"></a>



2. After triggering, the AF modal pops up over the grid. The AF modal is draggable along the grid area, not resizable and may exceed grid width. If, I, as an end user, click outside of the AF modal, it will still keep changes made so far.

<a href="https://ibb.co/hW0jYbn"><img src="https://i.ibb.co/hW0jYbn/2-AF.png" alt="2-AF" border="0"></a>



3. Initially, the AF dialog is empty and lets users create group of filter conditions connected with "And" or "Or".

<a href="https://ibb.co/m91NC0q"><img src="https://i.ibb.co/m91NC0q/FIlter-Tree-Initial-State.png" alt="FIlter-Tree-Initial-State" border="0"></a>



4. Starting "And" or "Or" group of conditions will show on left a vertical line that indicates the "And" or "Or" condition between the filters through a color code. In order to have valid filter condition, I, as an end user, have to define on which column to apply the filter and what is the operand, as well as to type value. Typing value completes creating valid filter conditions, so that I, as an end user, will be able to confirm filter creation through the Confirmation action icon after the third input (the Value input). After completing the filter, the action buttons below the filtering condition would go from Disabled to Inactive mode. 

<a href="https://ibb.co/fXg1kqc"><img src="https://i.ibb.co/fXg1kqc/FIlter-Tree-Initial-Condition-creation.png" alt="FIlter-Tree-Initial-Condition-creation" border="0"></a>



5. After completing a filter condition, I, as an end user, have to confirm it which makes the filter condition go from Edit in View mode. While Edit mode of the filter is represented as a set of three inputs (for Column, Operand, Value), View mode is shown through a complex chip component that is holding the properties about the filter that has been defined - selected column, operand, value.
After having at least one completed filter condition, the action buttons in the bottom the AF dialog (Clear, Cancel, Apply) goes from Disabled to Inactive. 

<a href="https://ibb.co/6JvgN54"><img src="https://i.ibb.co/6JvgN54/FIlter-Tree-Initial-Condition.png" alt="FIlter-Tree-Initial-Condition" border="0"></a>




6. I, as an end user, may add nested group of conditions instead of single filter conditions. Then, I, as an end user, have to select whether to add "And" or "Or" group. This action creates nested group with indent and color line on its left that indicates the connection between the filters in it (connected with "And" or "Or" condition). In addition, the length of that line marks the included filter conditions.
End Group action ends the current group of conditions. Group of conditions has to have at least two single filter conditions.

<a href="https://ibb.co/d2w2fhn"><img src="https://i.ibb.co/d2w2fhn/FIlter-Tree-Group-of-Condition.png" alt="FIlter-Tree-Group-of-Condition" border="0"></a>



7. If, I, as an end user, select a filter chip, it goes from view to selected state. If the filter chip is NOT the last one in the filter tree, then Edit and Insert/Add Filter action icons are displayed. If the filter chip is the last one in the filter tree, then only Edit action icon is displayed. 

<a href="https://ibb.co/mcP49Fv"><img src="https://i.ibb.co/mcP49Fv/FIlter-Tree-Selected-Filters.png" alt="FIlter-Tree-Selected-Filters" border="0"></a>

8. Selecting Edit turns the filter into Edit Mode and the current filter data is displayed within the inputs.

<a href="https://ibb.co/yYbfwZr"><img src="https://i.ibb.co/yYbfwZr/Filter-Tree-Edit-Filter.png" alt="Filter-Tree-Edit-Filter" border="0"></a>


9. Mouseover on filter chip displays Edit and Insert/Add Filter action icons, if the filter chip is NOT the last one in the filter tree. If the filter chip is the last one in the filter tree, then only Edit action icon is displayed. 

<a href="https://ibb.co/dthtp3k"><img src="https://i.ibb.co/dthtp3k/FIlter-Tree-Chip-on-hover.png" alt="FIlter-Tree-Chip-on-hover" border="0"></a>



10. If selected, Insert/Add Filter action inserts a row below the filter containing actions to insert single filter, "And" group or "Or" group. These actions can be hidden by the close Action icon.

<a href="https://ibb.co/Z8G2BKW"><img src="https://i.ibb.co/Z8G2BKW/FIlter-Tree-Insert-Filter.png" alt="FIlter-Tree-Insert-Filter" border="0"></a>



9. If, I, as an end user, select more than one filter conditions, then contextual menu appears with options to create "And" or "Or" group of filters with the selected filters or to delete all of them. 

<a href="https://ibb.co/DYSPGKG"><img src="https://i.ibb.co/DYSPGKG/FIlter-Tree-More-than-one-selected-conditions.png" alt="FIlter-Tree-More-than-one-selected-conditions" border="0"></a>


Single filter conditions can be grouped with other single filters or groups of filters from different level. Then, all nested single filters are getting selected.

<a href="https://ibb.co/cxbRVZY"><img src="https://i.ibb.co/cxbRVZY/FIlter-Tree-SELECTED-GROUP-OF-CONDITIONS.png" alt="FIlter-Tree-SELECTED-GROUP-OF-CONDITIONS" border="0"></a>



10. I, as an end user, can perform selection of a whole group of filters by selecting the color line of that filter group. Then contextual menu appears with available actions to change the "And"/"Or" condition, Ungroup the filters in the group or to Delete the whole group of conditions. 
When a group of filters is selected, all nested filters get selected, too.

<a href="https://ibb.co/F0tC0Wx"><img src="https://i.ibb.co/F0tC0Wx/FIlter-Tree-Group-Actions.png" alt="FIlter-Tree-Group-Actions" border="0"></a>


As an end user, I can also select more than one groups of filters which will trigger action menu like in p. 9

<a href="https://ibb.co/SJ5HZqQ"><img src="https://i.ibb.co/SJ5HZqQ/FIlter-Tree-SELECTED-GROUP-OF-CONDITIONS.png" alt="FIlter-Tree-SELECTED-GROUP-OF-CONDITIONS" border="0"></a>

--------

**1. Idle state**
When entering the advanced filter dialogue (AFD) by default:
- the selected filter type is SINGLE FILTER; if the user wants to change this, he has to edit the Filter type selector by Shift+tab or navigates using mouse; obviously, if the user has not started expression, the option for closing expression would not be available.

<a href="https://ibb.co/D8RZzcw"><img src="https://i.ibb.co/NmyMtDW/4.png" alt="4" border="0"></a>

- the dropdown for Column selection is focused and first Column is selected; the type of value that belongs to the selected column define the condition types in the next input (e.g. boolean, number etc); at least one column have to be selected; 

The selected column(s) name(s) have to appear in the placeholder after selection.

<a href="https://ibb.co/1RMQJFk"><img src="https://i.ibb.co/GC9p3zq/1.png" alt="1" border="0"></a>


**2. Select condition**
After confirming column(s) selection, the user moves by clicking TAB to the next input where first he has to select condition type from the dropdown menu. 

<a href="https://ibb.co/6s4JbJn"><img src="https://i.ibb.co/zfSHbHn/2.png" alt="2" border="0"></a>


**3. Type input value**
After confirming condition selection, the focus moves on the input value. When the user starts typing, after the first character typed, a chip in Selected state appears below in the chip area. This selected chip indicates Condition type, the Typed Value so far and the selected Column(s), on which this condition will apply. When typing, the chip extends/shrinks because of adding/erasing characters. While editing, the filter chip is in Focused and Selected state.
After the first character typed, X icon appears in the right end of the input which is used to remove the typed value. 

<a href="https://ibb.co/qYbk2dz"><img src="https://i.ibb.co/XxmSGb9/3.png" alt="3" border="0"></a>


**4. Add second single filter**
After finishing and confirmation of the input value, the focus moves again on the columns selector dropdown. The scenario from now on is the same. The only difference is that the second filter-chip appears together with AND/OR selector which connects both chips. Initially, the selector is set on AND, but if the user wants to change it, he can go manually or by SHIFT+TAB and change it from AND to OR.

Adding second chip:

<a href="https://ibb.co/1JBdBzN"><img src="https://i.ibb.co/k6z9zmT/5.png" alt="5" border="0"></a> 


The second chip appears only after selection of Column(s), Condition and typing at least one symbol:

<a href="https://ibb.co/6DjDGDc"><img src="https://i.ibb.co/7rsrBrx/7.png" alt="7" border="0"></a> 



**5. Selection of Filter type (Single filter or filter expression)**
By default, single filter is being selected for filter type, but if the user wants to change it, he can navigate using with the keyboard or mouse and change it. There are two filter types - single filter and expression. In the dropdown menu are presented three options - create NEW SINGLE FILTER, START EXPRESSION and END EXPRESSION. If I, as an end user, select to add new expression filter, then I have to select START NEW EXPRESSION which will move one level deeper in the "tree view". There I, as an end user, can add more filter expressions (which would basically create multi-level filter expression) and/or add single filters;

<a href="https://ibb.co/D8RZzcw"><img src="https://i.ibb.co/NmyMtDW/4.png" alt="4" border="0"></a>


**6. Selection of AND/OR condition type**
By default, AND is the selected condition type, but if the user wants to change it, he can use the keyboard or mouse to navigate and change it;

<a href="https://ibb.co/h7wHRb3"><img src="https://i.ibb.co/WxjFWZm/9.png" alt="9" border="0"></a>


**7. Actions within AFD**
We can see several new actions within AFD compared to Filtering row: 
- when I, as an end user, have built a multi-level "tree" filter, I have the option to collapse/expand different levels;
- I, as an end user, have the option to ungroup expression filter that contains other single filters and/or expression filters. If the user selects to ungroup an expression, then the child elements (filters) of the ungrouped expression go level up. Ungrouping and removing filters can be performed only in expanded view of an expression filter. If there are too many filters and/or filter expressions hidden in collapsed view which cannot be displayed horizontally within the viewport of the AFD, then horizontal scroll appears.
On the image below is shown also Focused chip:

<a href="https://ibb.co/NrqcB5N"><img src="https://i.ibb.co/r3hDrYp/10.png" alt="10" border="0"></a>



**8.Grouping filters**
If the user selects more than one single filters in one and the same level, then a Snackbar (https://material.io/design/components/snackbars.html) appears asking the user whether he wants to group the selected filters. If the user groups filters, they form an expression where all filters are on one and the same level. Inside that expression, more filters can be grouped into expressions. A single filter can be moved within or taken out of a group manually with drag & drop. Expression filter have to contain at least two single filters chips or a single chip and expression.

<a href="https://ibb.co/8cLqwV6"><img src="https://i.ibb.co/k1sjTFQ/11.png" alt="11" border="0"></a>


**9.Editing a chip**
If the user decides to edit a chip that has already been added, he has to select it by the mouse or navigate using keyboard and confirm his selection clicking ENTER. Then, the current selection of columns, condition and value of the chip are being displayed in the inputs. The input for columns selection is focused;
<a href="https://ibb.co/HBhMQrR"><img src="https://i.ibb.co/vVXr8Jf/12.png" alt="12" border="0"></a>


**10.Collapsed view of multi-level expressions**
Here are shown the collapsed state for one and two-level expressions, as well as the cases when horizontal scroll appears.
- one level collapsed
<a href="https://ibb.co/JBqfQ6b"><img src="https://i.ibb.co/cgwGLfp/13.png" alt="13" border="0"></a>

- two level collapsed
<a href="https://ibb.co/k8z8Sqj"><img src="https://i.ibb.co/QNhNKYL/14.png" alt="14" border="0"></a>

- two level collapsed and horizontal scroll appears
<a href="https://ibb.co/fM7w4nB"><img src="https://i.ibb.co/kKFCQ9k/15.png" alt="15" border="0"></a>


**11.Selection of Expand/Collapse icon**
Here is shown when Expand/Collapse action is selected. Expand/Collapse action can be triggered by clicking manually (using the mouse) or, after putting focus on using keyboard and clicking ENTER. When Expand/Collapse action is focused and selected, the whole vertical line of that expression, become focused and selected.

<a href="https://ibb.co/Dw5J5dR"><img src="https://i.ibb.co/tY8G8RJ/16.png" alt="16" border="0"></a>


**12.Focus on ungroup action**
Here is shown when the Ungroup action is focused and selected. It can be triggered by clicking manually (using the mouse) or, after putting focus on (using the keyboard) and clicking ENTER. When Ungroup action is focused and selected, the whole vertical line of that expression, become focused and selected.

<a href="https://ibb.co/hRLhMjP"><img src="https://i.ibb.co/N6tQ3P8/17.png" alt="17" border="0"></a>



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









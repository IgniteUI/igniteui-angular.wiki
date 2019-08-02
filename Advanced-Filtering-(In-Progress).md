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
- [ ] Simeon Simeonoff | Date:

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Danail Marinov  | Oct 5, 2018      | Initial draft           |
| 0.2       | Danail Marinov  | Aug 1, 2019      | Update                  |

## <a name='revision-history'>2. Overview</a>
Advanced Filter Dialog provides means for creating and editing complex filtering logic. Through the Advanced Filtering (AF) can be created complex filters and group of filters holding operands. The set of operands depend on the type of the values in the column that filter is applied on.

## <a name='user-stories'>3. User Stories</a>
### <a name='end-user-stories'>End User Stories</a>
* As an end user, I want to be able to add single filter or group of filters (expression) that are applied on selected grid column. I want to be able to add interactively group of filters having predefined logical operation (AND, OR).
* As an end user, I want to be able to edit a filter condition, I want to be able to specify column field, filtering operand and value for each filter. All this should be achieved interactively.
* As an end user, I want to be able to choose the type of operand based on the grid column type.
* As an end user, I want to be provided with a convenient end-user interface for creating and editing complex filtering expressions that contain multiple filters.
* As an end user, I want to be able to interactively select the logical operation (AND, OR) that will define the connection between filters and filter expressions.
* As an end user, I want to be able to add or remove filters and group of filters interactively.
* As an end user, I want to be able to group filters interactively. I want to be able to clear a group interactively.
* As an end user, I want to be able to view the applied filtering expression in a readable format.
* As an end user, I want to be able to ungroup filters that are grouped in expression (group of filters).
* As an end user, I want to be able to reorder filters and group of filters through drag and drop.
* As an end user, I want to have always exposed the name of the column on which the filter is applied on, the name of the filter operand applied and the typed filter value.
* As an end user, I want to have always exposed the logical operation (AND, OR) applied for group of filters.
* As an end user, I want to be able to perform selection on condition and group of conditions.
* As an end user, I want to be have exposed color code indication about the logical operation (AND, OR) applied for group of filters.
* As an end user, I want to be be able to insert filter or group of filters after selected filter or group of filters.
* As an end user, I want to have exposed contextual menu having meaningful actions for more than one selected filter.




### <a name='developer-stories'>Developer Stories</a>
* As a developer, I want to be able to open/close the Advanced Filter Dialog programmatically.
* As a developer, I want to be able to define the initial state of the Advanced Filter Dialog expressions tree.
* As a developer, I want to be able to clear the applied filtering expression programmatically.

## <a name='functionality'>4. Functionality</a>
###<a name='end-user-experience'>4.1 End User Experience</a>
###<a name='developer-experience'>4.2 Developer Experience</a>








 
### 1.2. End user

* As an end user, I want to be provided with a convenient end-user interface for creating and editing complex filtering expressions that contain multiple filter conditions.

* As an end user, I want to be able to add or remove filter conditions interactively.

* As an end user, I want to be able to edit a filter condition. I want to be able to specify column field, filtering condition and filter value for each condition. All this should be achieved interactively.

* As an end user, I want to be able to group conditions interactively. I want to be able to clear a group interactively.
* As an end user, I want to be able to interactively select the logical operation (AND, OR) that will define the connection between filters and filter expressions.
* As an end user, I want to be able to view the applied filtering expression in a readable format.
* As an end user, I want to be able to clear the applied filtering expression.


## <a name='functionality'>2. Functionality</a>

### 2.1. End User Experience 

The user journey starts from Idle state where no filter are applied on the Advanced filter dialog. Note that below is presented only the dialog window.


**Before applying advanced filtering**
<a href="https://ibb.co/SfFtrJR"><img src="https://i.ibb.co/g4kSV6z/No-filtering-applied.png" alt="No-filtering-applied" border="0"></a>

The button triggering the advanced is placed in the Toolbar and if there are no filters applied, then button background color is Gray.200.



**After applying advanced filtering**
<a href="https://ibb.co/80Zpnrj"><img src="https://i.ibb.co/qdQfLNR/Filtering-applied.png" alt="Filtering-applied" border="0"></a>

After applying advanced filtering and then closing the filtering dialogue, the toolbar button background changes to Secondary.500. In that way it would get users' attention indicating that changes had been performed.



**Advanced filtering dialogue**
<a href="https://ibb.co/1QMmprf"><img src="https://i.ibb.co/9ghrfb9/dialogue.png" alt="dialogue" border="0"></a>

The Advanced filtering dialogue opens above the grid and adds an overlay of grays.700 above the grid. 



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









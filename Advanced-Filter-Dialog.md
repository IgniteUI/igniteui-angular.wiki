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
* As an end user, I want to be able to interactively select the logical operation (AND, OR) that will define the connection between filters and filter expressions.
* As an end user, I want to be able to view the applied filtering expression in a readable format.
* As an end user, I want to be able to clear the applied filtering expression.


## <a name='functionality'>2. Functionality</a>

### 2.1. End User Experience 

The user journey starts from Idle state where no filter are applied on the Advanced filter dialog. Note that below is presented only the dialog window.


**Before applying advanced filtering**
<a href="https://ibb.co/SfFtrJR"><img src="https://i.ibb.co/g4kSV6z/No-filtering-applied.png" alt="No-filtering-applied" border="0"></a><br /><a target='_blank' href='https://movieplotholes.com/prince-of-persia-the-sands-of-time'>summary of prince of persia</a><br />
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

<a href="https://ibb.co/eEtfiA"><img src="https://thumb.ibb.co/eEtfiA/4.jpg" alt="4" border="0"></a>

- the dropdown for Column selection is focused and first Column is selected; the type of value that belongs to the selected column define the condition types in the next input (e.g. boolean, number etc); at least one column have to be selected; 

The selected column(s) name(s) have to appear in the placeholder after selection.

<a href="https://ibb.co/j3DhVq"><img src="https://thumb.ibb.co/j3DhVq/1.jpg" alt="1" border="0"></a>


**2. Select condition**
After confirming column(s) selection, the user moves by clicking TAB to the next input where first he has to select condition type from the dropdown menu. 

<a href="https://ibb.co/mBio3A"><img src="https://thumb.ibb.co/mBio3A/2.jpg" alt="2" border="0"></a>


**3. Type input value**
After confirming condition selection, the focus moves on the input value. When the user starts typing, after the first character typed, a chip in Selected state appears below in the chip area. This selected chip indicates Condition type, the Typed Value so far and the selected Column(s), on which this condition will apply. When typing, the chip extends/shrinks because of adding/erasing characters. While editing, the filter chip is in Focused and Selected state.
After the first character typed, X icon appears in the right end of the input which is used to remove the typed value. 

<a href="https://ibb.co/nhd9GV"><img src="https://thumb.ibb.co/nhd9GV/3.jpg" alt="3" border="0"></a>


**4. Add second single filter**
After finishing and confirmation of the input value, the focus moves again on the columns selector dropdown. The scenario from now on is the same. The only difference is that the second filter-chip appears together with AND/OR selector which connects both chips. Initially, the selector is set on AND, but if the user wants to change it, he can go manually or by SHIFT+TAB and change it from AND to OR.

<a href="https://ibb.co/ieWJAq"><img src="https://thumb.ibb.co/ieWJAq/5.jpg" alt="5" border="0"></a> - adding second chip

<a href="https://ibb.co/eS5TAq"><img src="https://thumb.ibb.co/eS5TAq/7.jpg" alt="7" border="0"></a> - the second chip appears only after selection of Column(s), Condition and typing at least one symbol.



**5. Selection of Filter type (Single filter or filter expression)**
By default, single filter is being selected for filter type, but if the user wants to change it, he can navigate using with the keyboard or mouse and change it. There are two filter types - single filter and expression. In the dropdown menu are presented three options - create NEW SINGLE FILTER, START EXPRESSION and END EXPRESSION. If I, as an end user, select to add new expression filter, then I have to select START NEW EXPRESSION which will move one level deeper in the "tree view". There I, as an end user, can add more filter expressions (which would basically create multi-level filter expression) and/or add single filters;

<a href="https://ibb.co/n7RqOA"><img src="https://thumb.ibb.co/n7RqOA/4.jpg" alt="4" border="0"></a>


**6. Selection of AND/OR condition type**
By default, AND is the selected condition type, but if the user wants to change it, he can use the keyboard or mouse to navigate and change it;
<a href="https://ibb.co/h1ojYA"><img src="https://thumb.ibb.co/h1ojYA/9.jpg" alt="9" border="0"></a>

**7. Actions within AFD**
We can see several new actions within AFD compared to Filtering row: 
- when I, as an end user, have built a multi-level "tree" filter, I have the option to collapse/expand different levels;
- I, as an end user, have the option to ungroup expression filter that contains other single filters and/or expression filters. If the user selects to ungroup an expression, then the child elements (filters) of the ungrouped expression go level up. Ungrouping and removing filters can be performed only in expanded view of an expression filter. If there are too many filters and/or filter expressions hidden in collapsed view which cannot be displayed horizontally within the viewport of the AFD, then horizontal scroll appears.
On the image below is shown also Focused chip:

<a href="https://ibb.co/fSWz0q"><img src="https://thumb.ibb.co/fSWz0q/10.jpg" alt="10" border="0"></a>


**8.Grouping filters**
If the user selects more than one single filters in one and the same level, then a Snackbar (https://material.io/design/components/snackbars.html) appears asking the user whether he wants to group the selected filters. If the user groups filters, they form an expression where all filters are on one and the same level. Inside that expression, more filters can be grouped into expressions. A single filter can be moved within or taken out of a group manually with drag & drop. Expression filter have to contain at least two single filters chips or a single chip and expression.

<a href="https://ibb.co/c6aEYA"><img src="https://thumb.ibb.co/c6aEYA/11.jpg" alt="11" border="0"></a>

**9.Editing a chip**
If the user decides to edit a chip that has already been added, he has to select it by the mouse or navigate using keyboard and confirm his selection clicking ENTER. Then, the current selection of columns, condition and value of the chip are being displayed in the inputs. The input for columns selection is focused;
<a href="https://ibb.co/mWUPYA"><img src="https://thumb.ibb.co/mWUPYA/12.jpg" alt="12" border="0"></a>


**10.Collapsed view of multi-level expressions**
Here are shown the collapsed state for one and two-level expressions, as well as the cases when horizontal scroll appears.
- one level collapsed
<a href="https://ibb.co/b8GtRV"><img src="https://thumb.ibb.co/b8GtRV/13.jpg" alt="13" border="0"></a>

- two level collapsed
<a href="https://ibb.co/c3Hp0q"><img src="https://thumb.ibb.co/c3Hp0q/14.jpg" alt="14" border="0"></a>

- two level collapsed and horizontal scroll appears
<a href="https://ibb.co/dBexmV"><img src="https://thumb.ibb.co/dBexmV/15.jpg" alt="15" border="0"></a>



**11.Selection of Expand/Collapse icon**
Here is shown when Expand/Collapse action is selected. Expand/Collapse action can be triggered by clicking manually (using the mouse) or, after putting focus on using keyboard and clicking ENTER. When Expand/Collapse action is focused and selected, the whole vertical line of that expression, become focused and selected.

<a href="https://ibb.co/mFbz0q"><img src="https://thumb.ibb.co/mFbz0q/16.jpg" alt="16" border="0"></a>



**12.Focus on ungroup action**
Here is shown when the Ungroup action is focused and selected. It can be triggered by clicking manually (using the mouse) or, after putting focus on (using the keyboard) and clicking ENTER. When Ungroup action is focused and selected, the whole vertical line of that expression, become focused and selected.

<a href="https://ibb.co/fe0sLq"><img src="https://thumb.ibb.co/fe0sLq/17.jpg" alt="17" border="0"></a>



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








